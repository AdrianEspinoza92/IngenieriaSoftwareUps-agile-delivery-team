# ADR-0003 · Notificaciones WhatsApp asincronas con cola en base de datos
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

Tres historias del MVP dependen de la integracion con WhatsApp Business API:

- **US-03** (EPIC-01): el paciente recibe confirmacion por WhatsApp en menos de 60 segundos al reservar.
- **US-08** (EPIC-03): el sistema envia recordatorio automatico 24 horas antes de la cita, sin intervencion de la recepcionista.
- **US-09** (EPIC-03): el paciente puede cancelar respondiendo al recordatorio; el sistema recibe el webhook de WhatsApp.

El requisito R-03 lo enmarca: "El sistema debe enviar recordatorios automaticos a los pacientes sin intervencion manual de la recepcionista."

El mvp-canvas.md identifica como riesgo el costo de la API (~$0.05 USD/conversacion) y asume su viabilidad para el volumen de una clinica pequena. OQ-01 del backlog.json registra ese supuesto como resuelto para el MVP.

La fuerza que obliga a decidir es: si la llamada a la API de WhatsApp se hace de forma sincrona dentro del flujo de reserva, un fallo o latencia de la API bloquea la respuesta al paciente y puede dejar la cita sin confirmacion o incluso dar la impresion de que la reserva fallo. Ademas, el recordatorio de 24 h no puede ser sincrono: necesita ejecutarse en un momento futuro especifico.

## Decision

Las notificaciones se envian de forma **asincrona mediante una cola de trabajos implementada como una tabla `jobs` en la misma base de datos PostgreSQL**.

El flujo es:

1. Cuando se confirma una reserva, el Modulo Agendamiento inserta dos filas en `jobs` dentro de la misma transaccion de reserva: (a) `tipo=confirmacion, ejecutar_en=ahora`, y (b) `tipo=recordatorio, ejecutar_en=cita_hora - 24h`.
2. Un worker en background (hilo o proceso separado dentro del monolito) consulta la tabla `jobs` cada minuto buscando trabajos cuyo `ejecutar_en <= now()` y que no esten ya procesados.
3. El worker llama a la WhatsApp Business API. Si falla, reintenta con backoff exponencial hasta 3 intentos. Si los 3 fallan, marca el job como `fallido` y registra el error. La cita queda guardada independientemente del resultado de la notificacion.
4. Cuando se cancela una cita (por cualquier via), el job de recordatorio pendiente se marca como `cancelado` en la tabla `jobs` para que el worker no lo procese.

El receptor de cancelaciones por WhatsApp es un endpoint HTTP separado (Modulo Webhook) que recibe el evento de respuesta de la API de WhatsApp, verifica la firma HMAC, identifica la cita por numero de telefono y delega la cancelacion al Modulo Agendamiento.

## Alternativas consideradas

- **Notificacion sincrona en el flujo de reserva** — El servidor llama a la API de WhatsApp y espera la respuesta antes de confirmar la reserva al paciente. Si la API esta lenta o caida, el usuario espera o recibe un error. La cita puede quedar registrada pero el usuario no saberlo. Esto viola el criterio de aceptacion de US-03 ("si la API falla, la cita queda guardada de todas formas") e introduce una dependencia de disponibilidad de un tercero en el camino critico de la reserva. Descartado.

- **Cola de mensajes externa (RabbitMQ, Redis Pub/Sub, Amazon SQS)** — Introduce un tercer servicio de infraestructura a operar, monitorear y pagar. Para el volumen de una clinica pequeña (decenas de recordatorios diarios, no miles), la tabla `jobs` en PostgreSQL es suficiente y elimina esa dependencia operativa. El mvp-canvas.md prioriza "costos bajos, tecnologia que el equipo pueda mantener". Descartado para el MVP; puede considerarse si el volumen crece significativamente.

- **Cron externo o scheduler en PaaS** — Plataformas como Railway o Render permiten tareas programadas. Es una alternativa valida pero introduce logica de programacion fuera del proceso del monolito, complica la cancelacion de recordatorios (habria que sincronizar el scheduler externo con el estado interno de la BD), y no garantiza la atomicidad entre la insercion del job y la confirmacion de la reserva. La tabla `jobs` en la misma transaccion de reserva da esa garantia.

## Consecuencias

**Ganamos:**
- El flujo de reserva del paciente no se ve afectado por la disponibilidad o latencia de la API de WhatsApp. La reserva se confirma inmediatamente; la notificacion llega en segundos, no en el camino critico.
- La cancelacion del recordatorio al cancelar una cita es atomica: se hace en la misma transaccion de cancelacion de la cita, sin condiciones de carrera.
- No hay infraestructura adicional: la cola vive en la misma PostgreSQL que ya es obligatoria.
- Reintentos y registro de fallos sin dependencia de un broker externo.

**Aceptamos:**
- El worker de background debe estar activo para que los recordatorios se envien. Si el proceso del monolito cae, los recordatorios pendientes no se envian hasta que el proceso se reinicie. Para la escala de una clinica con pocas decenas de citas por dia, la ventana de inactividad de un reinicio de PaaS (segundos a minutos) es aceptable. Se mitiga con alertas de monitoreo basico.
- La granularidad de ejecucion del worker (cada minuto) introduce una imprecision de hasta 60 segundos en el envio del recordatorio de "exactamente 24 h antes". El criterio de aceptacion de US-08 dice "exactamente 24 horas antes"; se acepta una tolerancia de hasta 1 minuto como satisfactoria para el caso de uso (recordatorio de cita medica), que el equipo debe validar con la Dra. S. y M. antes de cerrar la historia.
