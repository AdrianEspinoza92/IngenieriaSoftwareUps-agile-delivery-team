# ADR-0005 · Autenticacion minima: cedula y fecha de nacimiento para pacientes, usuario y contrasena para staff
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

El backlog.json registra OQ-05 como una pregunta abierta que se resolvio como supuesto antes de refinar las historias: "Mecanismo de autenticacion e identidad para pacientes, recepcionista y medico. Bloquea el refinamiento de historias de EPIC-01 y EPIC-04."

Las historias refinadas ya incorporan la decision:

- **US-01** (EPIC-01): "autenticandome con mi numero de cedula y fecha de nacimiento" — paciente se autentica sin contrasena.
- **US-11** (EPIC-04): "autenticandome con usuario y contrasena" — medico y recepcionista se autentican con credenciales propias.

El inbox no especifica ningun mecanismo de autenticacion (ausente en requisitos.md, user-stories.md y mvp-canvas.md). La decision se tomo como supuesto de MVP para desbloquear el refinamiento. Este ADR la registra formalmente y justifica por que es la opcion correcta para este contexto.

La fuerza central es reducir la friccion de acceso para los pacientes: J. (personas.md) tiene 58 anos, llama por telefono porque no puede agendar de otra forma, y el sistema debe ser mas facil de usar que el telefono. Obligar al paciente a crear una cuenta con contrasena introduce una barrera que puede hacer el sistema menos accesible que el flujo de llamada telefonica que se quiere reemplazar.

## Decision

Se adopta un esquema de autenticacion diferenciado por rol:

**Pacientes:** autenticacion por **cedula de identidad + fecha de nacimiento**. No se requiere registro previo con contrasena. El sistema verifica que la combinacion cedula+fecha de nacimiento coincida con un registro existente en la base de datos (poblado en el setup inicial o por la recepcionista al dar de alta nuevos pacientes). No se emite contrasena.

**Medico y recepcionista (staff):** autenticacion por **usuario + contrasena**, con hashing bcrypt. Las credenciales se crean en el setup inicial del sistema. La sesion se gestiona con un JWT de corta duracion (24 horas) firmado con clave del servidor.

En ambos casos se emite un token de sesion que el cliente guarda en memoria o cookie segura para las peticiones subsiguientes.

## Alternativas consideradas

- **Registro con correo electronico y contrasena para todos los roles** — Estandar en aplicaciones web. Para el staff (medico, recepcionista) es apropiado. Para pacientes, requiere que cada paciente cree una cuenta antes de poder agendar. Dado el perfil de J. (personas.md: adulto mayor que solo puede llamar en horario de almuerzo, con dificultad para agendar digitalmente), agregar un paso de registro con correo y contrasena introduce friccion adicional. Ademas, la clinica ya tiene datos de cedula y fecha de nacimiento de sus pacientes; la autenticacion por esos datos reutiliza informacion existente sin flujo de onboarding.

- **OTP por WhatsApp o SMS al numero del paciente** — El paciente recibe un codigo de un solo uso en su WhatsApp y lo introduce para autenticarse. Mas seguro que cedula+fecha de nacimiento, pero introduce dependencia de la API de WhatsApp en el flujo de autenticacion (el camino critico de reserva). Si WhatsApp falla, el paciente no puede autenticarse. Para el MVP, la prioridad es reducir dependencias en el camino critico. Se puede considerar en segunda fase si el equipo evalua el riesgo de suplantacion como significativo para esta clinica.

- **Autenticacion sin estado (sin sesion): cedula+fecha en cada peticion** — El paciente envia sus datos en cada peticion HTTP. Simplifica la implementacion pero expone los datos de identidad en cada peticion y no permite implementar logica de sesion (como mantener el estado del flujo de reserva en progreso). Descartado.

- **OAuth2 / login con Google o Facebook** — Apropiado para aplicaciones consumer de gran escala. Introduce dependencia de un proveedor externo y puede excluir a pacientes sin cuenta de Google o Facebook. Fuera del perfil de la clinica y sus pacientes.

## Consecuencias

**Ganamos:**
- Friccion minima para los pacientes: conocen su cedula y fecha de nacimiento; no necesitan recordar una contrasena ni completar un flujo de registro.
- El staff (medico, recepcionista) tiene credenciales propias, lo que permite auditar quien hizo que cambio en la agenda.
- No se introduce un sistema de recuperacion de contrasena para pacientes (que seria necesario con un esquema de usuario+contrasena y que añadiria complejidad de implementacion y de soporte).

**Aceptamos:**
- La combinacion cedula+fecha de nacimiento no es un mecanismo de autenticacion fuerte. Cualquier persona que conozca esos datos puede agendar en nombre de un paciente. Para el contexto de una clinica pequeña con pacientes recurrentes, el riesgo de fraude por suplantacion es bajo y aceptado como supuesto de MVP. Si el equipo o la clinica considera este riesgo inaceptable, el mecanismo puede endurecerse con OTP en segunda fase sin cambio arquitectonico (solo se agrega un paso al flujo de autenticacion del paciente).
- Los datos de cedula y fecha de nacimiento de los pacientes deben estar pre-cargados en el sistema (poblados en el setup inicial por la recepcionista). Si un paciente nuevo quiere agendar y no esta en el sistema, no podra autenticarse. Este flujo de alta de nuevos pacientes es una pregunta abierta (OQ-04 relacionado) que debe resolverse en el setup del sistema pero esta fuera del scope de las historias del MVP.
