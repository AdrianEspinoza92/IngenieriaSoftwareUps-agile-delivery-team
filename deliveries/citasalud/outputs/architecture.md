# Arquitectura — citasalud
Fecha: 2026-06-20 | Version: 1.0

---

## Vision general

CitaSalud es un sistema de agendamiento de citas para una clinica pequeña: una medico, una recepcionista y una base de pacientes de escala moderada. El problema central que resuelve la arquitectura es triple: eliminar la barrera telefonica que impide a los pacientes agendar fuera del horario laboral (R-01, R-09; personas.md: J.), garantizar que dos reservas simultaneas nunca ocupen la misma franja (R-02; US-05), y enviar recordatorios automaticos por WhatsApp sin intervencion manual de la recepcionista (R-03; US-08).

La restriccion de escala es determinante: no hay carga de miles de usuarios concurrentes, no hay multiples sucursales, no hay integracion con sistemas de historia clinica. La prioridad declarada en mvp-canvas.md es "valor rapido, costos bajos, tecnologia que el equipo pueda mantener". Esto orienta la arquitectura hacia un **monolito modular** desplegado en un unico servidor o PaaS de bajo costo, con una unica base de datos relacional que garantiza las transacciones ACID necesarias para el bloqueo atomico de franjas, y con un worker asincrono interno para delegar el envio de mensajes WhatsApp sin bloquear el flujo de reserva.

Las dos fuerzas que imponen decision arquitectonica no trivial son: (a) el bloqueo atomico de franjas (US-05, US-02), que requiere transacciones con aislamiento serializable o SELECT FOR UPDATE en la base de datos, y (b) la actualizacion en tiempo real de la agenda de la medico (US-12, US-14), que requiere un mecanismo de push desde servidor al cliente sin que el equipo asuma la complejidad operativa de WebSockets en produccion. Ambas fuerzas tienen ADR propio.

---

## Diagrama de componentes

```mermaid
graph TD
    subgraph Clientes["Clientes (navegador / celular)"]
        CP["Vista Paciente\nReserva · Disponibilidad\n(SPA responsive)"]
        CM["Vista Medico\nAgenda · Bloqueos\n(SPA responsive)"]
        CR["Vista Recepcionista\nAgenda · Gestion\n(SPA responsive)"]
    end

    subgraph Monolito["Monolito modular (servidor HTTP)"]
        direction TB
        MA["Modulo Agendamiento\nUS-01 · US-02 · US-04\nUS-06 · US-07"]
        MI["Modulo Integridad\nBloqueo atomico\nUS-05 · US-13"]
        MN["Modulo Notificaciones\nProgramacion y envio\nUS-03 · US-08"]
        MW["Modulo Webhook\nRecepcion cancelaciones\nUS-09 · US-10"]
        MAU["Modulo Auth\nCedula+FechaNac / Usuario+Pass\nUS-01 · US-11"]
        SSE["Endpoint SSE\nActualizaciones en tiempo real\nUS-12 · US-14 · US-06"]
    end

    subgraph Datos["Capa de datos"]
        BD[("Base de datos\nPostgreSQL\nTransacciones ACID")]
        WQ["Cola de tareas\n(tabla jobs en BD)\nRecordatorios pendientes"]
    end

    subgraph Externos["Servicios externos"]
        WA["WhatsApp Business API\nEnvio de mensajes\nUS-03 · US-08 · US-09"]
    end

    CP -->|HTTPS| MA
    CP -->|HTTPS| MAU
    CM -->|HTTPS| MAU
    CM -->|HTTPS| MI
    CM <-->|SSE| SSE
    CR -->|HTTPS| MA
    CR <-->|SSE| SSE

    MA --> BD
    MI --> BD
    MN --> BD
    MW --> BD
    MAU --> BD
    SSE --> BD

    MN -->|HTTP async| WA
    MW <--|webhook HTTPS| WA
    WQ --> MN

    BD --- WQ
```

---

## Componentes principales

### 1. Modulo Agendamiento
- **Responsabilidad:** Expone el flujo de consulta de disponibilidad (anonima) y de reserva de cita (autenticada). Llama al Modulo Integridad para el bloqueo atomico antes de confirmar. Encola la notificacion de confirmacion (US-03) y el recordatorio de 24 h (US-08) en la cola de tareas.
- **Tecnologia propuesta:** Controladores HTTP dentro del monolito; sin estado propio (stateless).
- **Historias que sirve:** US-01, US-02, US-04, US-06, US-07, US-15.

### 2. Modulo Integridad (bloqueo atomico)
- **Responsabilidad:** Ejecuta la transaccion de reserva con SELECT FOR UPDATE sobre la tabla de franjas para garantizar que ningun doble agendamiento sea posible aunque dos solicitudes lleguen simultaneamente. Gestiona tambien la creacion y eliminacion de bloqueos de la medico.
- **Tecnologia propuesta:** Transacciones PostgreSQL con nivel de aislamiento READ COMMITTED + bloqueo de fila explicito (SELECT FOR UPDATE). No se necesita aislamiento SERIALIZABLE para este caso; el bloqueo de fila es suficiente y mas eficiente.
- **Historias que sirve:** US-05, US-13, US-14.

### 3. Modulo Notificaciones
- **Responsabilidad:** Procesa la cola interna de mensajes pendientes (confirmaciones inmediatas y recordatorios de 24 h). Llama a la WhatsApp Business API de forma asincrona. Si la API falla, reintenta con backoff exponencial hasta 3 veces; si persiste el fallo, registra el error sin cancelar la cita.
- **Tecnologia propuesta:** Worker en background (proceso o hilo dentro del monolito) que lee la tabla `jobs` cada minuto. La cola es una tabla en la misma base de datos PostgreSQL; no se necesita un broker externo (RabbitMQ, Redis) para la escala de esta clinica.
- **Historias que sirve:** US-03, US-08, US-10.

### 4. Modulo Webhook (receptor de cancelaciones WhatsApp)
- **Responsabilidad:** Recibe los eventos de respuesta de pacientes desde la WhatsApp Business API (webhook HTTPS). Identifica la cita por numero de telefono, procesa la palabra clave CANCELAR, delega la cancelacion al Modulo Agendamiento y libera la franja.
- **Tecnologia propuesta:** Endpoint HTTP publico con verificacion de firma HMAC que exige la API de WhatsApp Business.
- **Historias que sirve:** US-09, US-10.

### 5. Modulo Auth
- **Responsabilidad:** Autentica pacientes por cedula + fecha de nacimiento (sin contrasena); autentica medico y recepcionista por usuario + contrasena con hashing seguro. Emite tokens de sesion de corta duracion.
- **Tecnologia propuesta:** Hashing bcrypt para contrasenas. Sesion stateless con JWT de corta duracion (24 h) firmado con clave secreta del servidor.
- **Historias que sirve:** US-01 (paciente), US-11, US-13 (medico y recepcionista).

### 6. Endpoint SSE (Server-Sent Events)
- **Responsabilidad:** Emite eventos del servidor al cliente cuando cambia el estado de la agenda (nueva reserva, cancelacion, nuevo bloqueo). El cliente mantiene una conexion HTTP de larga duracion y recibe actualizaciones sin recargar.
- **Tecnologia propuesta:** SSE sobre HTTP/1.1 o HTTP/2. No requiere infraestructura adicional: es un endpoint HTTP convencional con respuesta de tipo `text/event-stream`.
- **Historias que sirve:** US-06, US-12, US-14.

### 7. Base de datos PostgreSQL
- **Responsabilidad:** Almacena pacientes, disponibilidad base, citas, bloqueos, cola de trabajos (jobs) y log de notificaciones. Unica fuente de verdad del sistema.
- **Tecnologia propuesta:** PostgreSQL 15+. Desplegable en cualquier PaaS de bajo costo (Railway, Render, Supabase free tier).
- **Historias que sirve:** todas.

---

## Decisiones registradas

| ADR | Titulo | Estado |
|-----|--------|--------|
| ADR-0001 | Monolito modular en lugar de microservicios | aceptado |
| ADR-0002 | PostgreSQL con SELECT FOR UPDATE para bloqueo atomico de franjas | aceptado |
| ADR-0003 | Notificaciones WhatsApp asincronas con cola en base de datos | aceptado |
| ADR-0004 | Server-Sent Events (SSE) para actualizaciones en tiempo real | aceptado |
| ADR-0005 | Autenticacion minima: cedula+fecha de nacimiento para pacientes, usuario+contrasena para staff | aceptado |
| ADR-0006 | Frontend SPA responsive unico para los tres roles | aceptado |

---

## Que NO esta en esta arquitectura (open questions y decisiones pospuestas)

1. **Configuracion de disponibilidad base de la medico (OQ-04):** El mvp-canvas.md asume que la Dra. S. define su disponibilidad una sola vez en el setup inicial por un administrador. No se diseno un modulo de administracion de disponibilidad base porque ninguna historia del MVP lo especifica como flujo interactivo. Cuando el equipo defina ese requisito, se agrega como modulo de configuracion dentro del mismo monolito.

2. **Canal alternativo a WhatsApp (OQ-02):** El mvp-canvas.md acepta como supuesto que los pacientes usan WhatsApp. Si en la segunda fase se decide agregar SMS o correo electronico como canal alternativo, el Modulo Notificaciones puede extenderse sin cambio arquitectonico: se agrega un proveedor de SMS/email al mismo worker.

3. **Infraestructura de alta disponibilidad:** Con una clinica de escala pequeña (R-09 exige disponibilidad 24 h, no SLA del 99.9 %), una instancia unica con reinicio automatico (PaaS) es suficiente. No hay ADR de replicacion o failover porque ningun requisito del inbox lo exige.

4. **Panel de estadisticas para el dueno de la clinica:** El mvp-canvas.md lo marca explicitamente fuera de alcance: "no hay entrevista de primera mano de ese rol; construir para el sin evidencia directa violaria la regla de cero invencion". No hay componente de reporteria en esta arquitectura.

5. **Gestion de multiples medicos o especialidades:** Fuera de alcance segun mvp-canvas.md. La arquitectura no impide agregarlo (la tabla de medicos puede tener multiples filas), pero no se disenan flujos ni UI para ello en el MVP.

6. **Integracion con historia clinica (HIS) o pagos online:** Fuera de alcance segun mvp-canvas.md. No hay componentes de integracion con sistemas externos de salud ni pasarelas de pago.
