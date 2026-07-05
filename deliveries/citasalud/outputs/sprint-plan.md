# Sprint 1 — El paciente puede reservar una cita online desde su celular en cualquier momento, recibe confirmacion por WhatsApp de inmediato y el sistema garantiza cero dobles reservas.

**Fecha:** 2026-06-20
**Capacidad:** 20 pts · **Comprometido:** 18 pts

---

## Sprint Goal

Al final del sprint, un paciente puede reservar una cita online desde su celular en cualquier momento del dia, recibe confirmacion por WhatsApp de inmediato y el sistema garantiza que no se produciran dobles reservas.

---

## Historias comprometidas

| Historia | Titulo | Epica | Pts | Prioridad |
|----------|--------|-------|-----|-----------|
| US-01 | Reservar cita online eligiendo medico, fecha y franja disponible | EPIC-01 | 5 | 1 |
| US-02 | Consultar disponibilidad de turnos sin llamar por telefono | EPIC-01 | 3 | 2 |
| US-03 | Recibir confirmacion de la cita por WhatsApp al momento de reservar | EPIC-01 | 3 | 3 |
| US-04 | Acceder al sistema de agendamiento desde el celular sin degradacion de experiencia | EPIC-01 | 2 | 4 |
| US-05 | Bloqueo atomico de franja al confirmar reserva para impedir concurrencia | EPIC-02 | 5 | 5 |

**Total comprometido:** 18 pts de 20 disponibles

---

## Historias en el backlog (no entran en este sprint)

| Historia | Titulo | Epica | Pts | Razon |
|----------|--------|-------|-----|-------|
| US-06 | Mostrar franjas ocupadas como no disponibles en tiempo real para el paciente | EPIC-02 | 3 | Capacidad agotada (18+3=21 > 20); entra en Sprint 2 una vez US-02 y US-05 esten entregadas |
| US-07 | Rechazar intento de reserva en franja ya tomada con mensaje explicativo | EPIC-02 | 2 | Depende de US-06, que no entra en este sprint |
| US-08 | Enviar recordatorio automatico por WhatsApp 24 horas antes de la cita | EPIC-03 | 5 | Capacidad agotada; depende de US-01 y US-03 (se habilita en Sprint 2) |
| US-09 | Cancelar la cita respondiendo al mensaje de recordatorio de WhatsApp | EPIC-03 | 5 | Depende de US-08, que no entra en este sprint |
| US-10 | Liberar la franja automaticamente cuando el paciente cancela via WhatsApp | EPIC-03 | 3 | Depende de US-09 y US-05; US-09 no entra en este sprint |
| US-11 | Ver agenda diaria completa desde el celular con estado de cada cita | EPIC-04 | 3 | Capacidad agotada; depende de US-01 y US-05 (se habilita en Sprint 2) |
| US-12 | Recibir actualizaciones en tiempo real de nuevas citas y cancelaciones en la agenda de la medico | EPIC-04 | 3 | Depende de US-11, que no entra en este sprint |
| US-13 | Bloquear un rango de fechas u horas para impedir reservas de pacientes | EPIC-04 | 5 | Depende de US-11, que no entra en este sprint |
| US-14 | Ver reflejo inmediato de bloqueos en la disponibilidad publica | EPIC-04 | 2 | Depende de US-13 y US-06; ninguna de las dos entra en este sprint |
| US-15 | Ingresar motivo de consulta (campo opcional) al completar el agendamiento | EPIC-05 | 2 | Prioridad baja (segunda fase segun mvp-canvas); capacidad agotada |
| US-16 | Ver el motivo de consulta junto al nombre del paciente en la agenda de la medico | EPIC-05 | 2 | Prioridad baja (segunda fase); depende de US-11 y US-15, ninguna entra en este sprint |

---

## Riesgos y dependencias

- **Cadena de dependencias critica:** US-03 y US-05 dependen de US-01. Si US-01 se bloquea (integracion con autenticacion por cedula o con la capa de datos de disponibilidad), US-03 y US-05 se bloquean en cascada. El equipo debe priorizar el desbloqueo de US-01 desde el primer dia del sprint.
- **API de WhatsApp Business (OQ-01):** US-03 requiere la API de WhatsApp Business. El costo de ~$0.05 USD/conversacion esta asumido como viable, pero si la cuenta aun no esta activada al inicio del sprint, US-03 puede completar el flujo con el envio mockeado y la activacion real puede hacerse antes de la demo. El equipo debe confirmar el estado de la cuenta antes del inicio del sprint.
- **Cobertura de WhatsApp en la base de pacientes (OQ-02):** US-03 asume que el paciente tiene numero de WhatsApp. Si durante el sprint se detecta que una porcion de la base no usa WhatsApp, se debe registrar como impedimento y escalar al Product Owner antes del Sprint Review.
- **Disponibilidad base de la medico no configurada (OQ-04):** US-01, US-02 y US-04 dependen de que existan franjas configuradas para mostrar y reservar. Si la disponibilidad base no esta definida al inicio del sprint, las historias son incompletas. El equipo debe acordar con el PO una configuracion inicial de disponibilidad de ejemplo para el entorno de pruebas antes del primer dia del sprint.
- **Autenticacion por cedula y fecha de nacimiento (OQ-05):** US-01 asume autenticacion con cedula y fecha de nacimiento. Este mecanismo no esta en los requisitos originales del inbox; se resolvio como supuesto en la refinacion. Si el PO lo cambia, US-01 debe ser re-estimada antes de comprometerse en el sprint.
- **Prueba de concurrencia para US-05:** El bloqueo atomico debe verificarse con una prueba de carga que simule dos reservas simultaneas en la misma franja. El equipo debe incluir esta prueba en el criterio de Done de US-05 o el gate la rechazara.
- **Riesgo de uso dual del sistema (OQ-03):** Si la recepcionista continua usando el cuaderno o el Excel en paralelo durante el sprint, las pruebas de integridad de US-05 pueden arrojar falsos negativos. El equipo debe alertar al PO si detecta uso paralelo.

---

## Definition of Done del sprint

- Todas las historias pasan sus criterios de aceptacion (Gherkin verificado manualmente o con prueba automatizada)
- El codigo tiene pruebas automatizadas para los criterios marcados como criticos en los acceptance_criteria
- El bloqueo atomico (US-05) fue verificado con una prueba de concurrencia que simule dos reservas simultaneas sobre la misma franja
- Las notificaciones WhatsApp de confirmacion (US-03) tienen manejo de fallo documentado: la cita se guarda aunque la API falle y el error queda registrado internamente
- Las historias de interfaz movil (US-04) fueron verificadas en un dispositivo fisico o emulador con pantalla de 360 px de ancho
- La disponibilidad publica refleja las franjas reservadas en menos de 5 segundos (criterio de US-02)
- No hay preguntas abiertas bloqueantes pendientes de respuesta al cierre del sprint
