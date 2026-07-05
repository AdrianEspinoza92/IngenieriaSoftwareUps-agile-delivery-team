# ADR-0004 · Server-Sent Events (SSE) para actualizaciones en tiempo real
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

Dos historias del MVP requieren que la interfaz del cliente refleje cambios del estado de la agenda sin que el usuario recargue la pagina:

- **US-12** (EPIC-04): "Dado que la medico tiene la vista de agenda abierta en su celular, cuando un paciente confirma una nueva cita para el dia actual, entonces la cita aparece en la agenda de la medico en menos de 10 segundos sin que ella recargue la pagina." Origen: user-stories: US-04; requisitos: R-04.
- **US-14** (EPIC-04): "Dado que la recepcionista consulta la agenda mientras la medico aplica un bloqueo, cuando el bloqueo se confirma, entonces la agenda de la recepcionista refleja las franjas bloqueadas sin necesidad de recargar la pagina." Origen: user-stories: US-05; requisitos: R-07.
- **US-06** (EPIC-02): la vista de seleccion de franjas del paciente debe actualizar el estado de las franjas a "ocupada" en menos de 5 segundos si otra reserva se confirma mientras el paciente navega la pantalla.

El requisito R-07 del inbox refuerza: "La medico debe poder bloquear franjas de su agenda y dichos bloqueos deben reflejarse de inmediato para todos."

La fuerza es clara: necesitamos un mecanismo de actualizacion del servidor al cliente (push) sin recarga de pagina. La pregunta es cual mecanismo elegir dado el contexto de equipo pequeno y monolito modular.

## Decision

Se usa **Server-Sent Events (SSE)** para enviar actualizaciones del servidor al cliente.

SSE es un protocolo HTTP estandar (W3C): el servidor mantiene una conexion HTTP abierta de tipo `text/event-stream` y puede empujar eventos con nombre y datos JSON al cliente. El cliente escucha con la API nativa `EventSource` del navegador, que maneja reconexion automatica sin codigo adicional.

Cuando ocurre un cambio de agenda (nueva reserva, cancelacion, nuevo bloqueo, eliminacion de bloqueo), el Modulo correspondiente del monolito emite el evento a todas las conexiones SSE activas. Las vistas de medico, recepcionista y paciente suscritas a ese stream reciben el evento y actualizan la interfaz sin recarga.

## Alternativas consideradas

- **Polling por intervalo (setInterval en el cliente)** — El cliente consulta al servidor cada N segundos si hubo cambios. Simple de implementar, sin estado de conexion en el servidor. Se descarta como solucion principal porque: (a) la latencia de actualizacion depende del intervalo (con 5 segundos de intervalo cumple US-12 y US-06, pero genera trafico innecesario cuando no hay cambios), y (b) con muchas ventanas abiertas simultaneamente, el trafico de polling se acumula innecesariamente para la escala de esta clinica. Se acepta como fallback si SSE no puede implementarse en un entorno especifico.

- **WebSockets** — Protocolo bidireccional de baja latencia, ideal para aplicaciones de alta frecuencia de mensajes (chat, juegos, trading). Para el caso de citasalud, el flujo de actualizaciones es unidireccional: el servidor notifica al cliente, el cliente no necesita enviar datos por el canal de tiempo real (las acciones del usuario van por peticiones HTTP normales). WebSockets es infraestructura mas compleja: requiere gestion de conexiones persistentes, manejo de reconexion, y algunos PaaS de bajo costo tienen limitaciones o cobros adicionales por conexiones WebSocket activas. La complejidad no esta justificada por una fuerza del inbox.

- **Long polling** — El cliente hace una peticion HTTP que el servidor mantiene abierta hasta que hay un cambio o expira un timeout. Tecnicamente equivalente a SSE en muchos casos, pero mas complejo de implementar correctamente en el servidor (manejo de timeouts, reconexiones) y sin soporte nativo en el navegador como SSE. Se descarta.

## Consecuencias

**Ganamos:**
- Implementacion directa sobre HTTP sin protocolo adicional ni libreria de transporte: el servidor es un endpoint HTTP estandar con respuesta de tipo `text/event-stream`.
- El navegador gestiona la reconexion automaticamente con `EventSource` (reintenta si la conexion cae).
- Compatible con todos los navegadores modernos en celular (iOS Safari, Android Chrome), que es el dispositivo primario de la Dra. S. (R-08; mvp-canvas.md: "accesible desde el celular").
- No requiere infraestructura adicional: el endpoint SSE vive dentro del mismo monolito.
- Cumple el criterio temporal de US-12 y US-06 (actualizacion en menos de 10 segundos / menos de 5 segundos): los eventos se emiten en el momento del cambio, sin esperar un intervalo de polling.

**Aceptamos:**
- SSE solo fluye del servidor al cliente. Si en el futuro se necesita comunicacion bidireccional de alta frecuencia (mensajeria en tiempo real entre medico y paciente, por ejemplo), habria que evaluar WebSockets. Esa necesidad no existe en el inbox actual.
- Cada cliente conectado mantiene una conexion HTTP abierta. Para la escala de esta clinica (1 medico + 1 recepcionista + pocos pacientes con la vista de disponibilidad abierta simultaneamente), el numero de conexiones es bajo y no representa un problema de recursos.
- Algunos proxies o balanceadores de carga pueden cerrar conexiones HTTP de larga duracion por inactividad. Se mitiga con eventos de heartbeat (el servidor envia un comentario SSE vacio cada 30 segundos para mantener la conexion activa).
