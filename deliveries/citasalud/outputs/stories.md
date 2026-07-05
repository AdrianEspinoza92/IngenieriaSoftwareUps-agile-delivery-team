# Historias refinadas — citasalud
Generado: 2026-06-20 | Epicas: 5 | Historias: 16

---

## EPIC-01 · Agendamiento online 24/7

### US-01 · Reservar cita online eligiendo medico, fecha y franja disponible · EPIC-01 · 5 pts

**Como** paciente, **quiero** reservar una cita en linea en cualquier momento del dia eligiendo medico, fecha y franja horaria disponible, autenticandome con mi numero de cedula y fecha de nacimiento, **para** no tener que llamar durante mi horario de almuerzo ni acumular intentos fallidos.

Criterios de aceptacion:
- Dado un paciente que ingresa su cedula y fecha de nacimiento validos, cuando el sistema los verifica, entonces accede al flujo de agendamiento sin necesidad de contrasena.
- Dado un paciente autenticado, cuando selecciona medico, fecha y franja libre y confirma la reserva, entonces la cita queda registrada en el sistema y la franja desaparece de la disponibilidad publica de forma inmediata.
- Dado que el paciente completa el flujo de reserva, cuando el sistema registra la cita, entonces el paciente recibe un mensaje de WhatsApp con medico, fecha y hora de la cita en menos de 60 segundos.

**Origen:** user-stories: US-01; requisitos: R-01; mvp-canvas: Funcionalidad minima 1
**Supuestos:** autenticacion del paciente por cedula + fecha de nacimiento (OQ-05 resuelto como supuesto MVP). Canal primario de notificacion es WhatsApp Business (OQ-01: costo ~$0.05/conversacion asumible; OQ-02: pacientes sin WhatsApp fuera del scope MVP).

---

### US-02 · Consultar disponibilidad de turnos sin llamar por telefono · EPIC-01 · 3 pts

**Como** paciente, **quiero** ver la disponibilidad de franjas horarias directamente en el sistema sin necesidad de autenticacion previa, **para** no tener que llamar a la clinica para saber si hay turnos disponibles.

Criterios de aceptacion:
- Dado un visitante que abre la pagina de disponibilidad sin autenticarse, cuando selecciona un medico y una fecha, entonces el sistema muestra las franjas libres y ocupadas de ese dia.
- Dado que una franja acaba de ser reservada por otro paciente, cuando el visitante consulta la disponibilidad, entonces esa franja aparece como ocupada en menos de 5 segundos desde la confirmacion.

**Origen:** requisitos: R-06; personas: dolor llamadas-de-consulta (M.)
**Supuestos:** la disponibilidad base de la medico ya existe en el sistema configurada por el administrador en el setup inicial (OQ-04 resuelto como supuesto MVP fuera del scope de estas historias).

---

### US-03 · Recibir confirmacion de la cita por WhatsApp al momento de reservar · EPIC-01 · 3 pts

**Como** paciente, **quiero** recibir un mensaje de WhatsApp con los datos de mi cita inmediatamente despues de confirmarla, **para** tener constancia de la reserva y poder verificar que quedo registrada correctamente.

Criterios de aceptacion:
- Dado que el paciente confirma una reserva exitosa, cuando el sistema la registra, entonces se envia un mensaje de WhatsApp al numero del paciente con: nombre de la medico, fecha, hora y un identificador de la cita, en menos de 60 segundos.
- Dado que la API de WhatsApp Business no esta disponible en el momento del envio (supuesto OQ-01: costo ~$0.05 USD/conversacion asumible), cuando ocurre el fallo, entonces el sistema registra el error internamente y la cita queda guardada de todas formas.

**Dependencias:** US-01
**Origen:** user-stories: US-01; requisitos: R-01; mvp-canvas: Funcionalidad minima 1
**Supuestos:** API de WhatsApp Business disponible (OQ-01). Pacientes sin WhatsApp pueden cancelar llamando, fuera del scope MVP (OQ-02).

---

### US-04 · Acceder al sistema de agendamiento desde el celular sin degradacion de experiencia · EPIC-01 · 2 pts

**Como** paciente, **quiero** usar el sistema de reservas desde mi telefono movil con una interfaz que se adapte a la pantalla del celular, **para** poder agendar citas desde cualquier lugar sin necesitar una computadora.

Criterios de aceptacion:
- Dado un paciente que abre el sistema en un telefono con pantalla de 360 px de ancho, cuando navega por las pantallas de disponibilidad y reserva, entonces todos los elementos de interfaz son visibles y operables sin desplazamiento horizontal.
- Dado que el sistema esta disponible 24 horas al dia, cuando el paciente accede a las 23:00 de un dia cualquiera, entonces puede consultar disponibilidad y completar una reserva.

**Dependencias:** US-01, US-02
**Origen:** requisitos: R-08; requisitos: R-09; personas: J. (paciente recurrente)
**Supuestos:** la disponibilidad base ya esta configurada en el sistema al momento de este flujo (OQ-04).

---

## EPIC-02 · Integridad de agenda (cero dobles reservas)

### US-05 · Bloqueo atomico de franja al confirmar reserva para impedir concurrencia · EPIC-02 · 5 pts

**Como** recepcionista, **quiero** que el sistema impida que dos reservas simultaneas tomen la misma franja mediante un bloqueo atomico a nivel de base de datos, **para** que las dobles reservas dejen de ocurrir aunque dos pacientes intenten agendar al mismo tiempo.

Criterios de aceptacion:
- Dado que dos solicitudes de reserva llegan al sistema para la misma franja en el mismo instante, cuando la primera se confirma, entonces la segunda recibe un mensaje de conflicto y la franja queda asignada unicamente a la primera.
- Dado que existe una cita activa en una franja horaria, cuando cualquier actor del sistema intenta crear otra cita en ese mismo horario, entonces el sistema rechaza la operacion con codigo de error de conflicto y no modifica la cita existente.

**Dependencias:** US-01
**Origen:** user-stories: US-02; requisitos: R-02; mvp-canvas: Funcionalidad minima 2
**Supuestos:** la recepcionista opera unicamente en este sistema desde el dia 1, sin uso paralelo del cuaderno ni del Excel (OQ-03 resuelto como supuesto de adopcion total).

---

### US-06 · Mostrar franjas ocupadas como no disponibles en tiempo real para el paciente · EPIC-02 · 3 pts

**Como** paciente, **quiero** ver en la pantalla de seleccion de horario unicamente las franjas que estan libres en el momento exacto en que estoy agendando, **para** no poder seleccionar un horario ya tomado y evitar la frustracion de un rechazo al final del proceso.

Criterios de aceptacion:
- Dado que el paciente visualiza la pantalla de seleccion de franjas, cuando una franja es reservada por otro paciente mientras el primero sigue en la pantalla, entonces esa franja cambia su estado a ocupada en la interfaz sin necesidad de recargar la pagina.
- Dado que todas las franjas de un dia estan ocupadas, cuando el paciente selecciona ese dia, entonces el sistema no muestra ninguna franja disponible y sugiere elegir otro dia.

**Dependencias:** US-02, US-05
**Origen:** user-stories: US-02; requisitos: R-02

---

### US-07 · Rechazar intento de reserva en franja ya tomada con mensaje explicativo · EPIC-02 · 2 pts

**Como** paciente, **quiero** recibir un mensaje claro cuando la franja que intento reservar ya fue tomada durante mi proceso de agendamiento, **para** entender que debo elegir otra franja sin confundirme sobre el estado de mi solicitud.

Criterios de aceptacion:
- Dado que un paciente intenta confirmar una reserva en una franja que fue tomada mientras completaba el formulario, cuando el sistema detecta el conflicto, entonces muestra el mensaje 'Esta franja ya fue reservada. Por favor elige otro horario.' y no crea ninguna cita.
- Dado que el sistema rechaza la reserva por conflicto, cuando muestra el mensaje de error, entonces el paciente permanece en el paso de seleccion de franja con la disponibilidad actualizada para que elija otro horario sin perder sus datos previos.

**Dependencias:** US-05, US-06
**Origen:** user-stories: US-02

---

## EPIC-03 · Recordatorios automaticos y cancelacion por WhatsApp

### US-08 · Enviar recordatorio automatico por WhatsApp 24 horas antes de la cita · EPIC-03 · 5 pts

**Como** paciente, **quiero** recibir un mensaje de WhatsApp con fecha, hora y nombre de la medico exactamente 24 horas antes de mi cita, sin que la recepcionista deba hacer nada, **para** no olvidar la cita ni generar una inasistencia sin previo aviso.

Criterios de aceptacion:
- Dado que existe una cita confirmada para manana a las 10:00, cuando el reloj del sistema marca las 10:00 del dia anterior, entonces el sistema envia automaticamente un mensaje de WhatsApp al paciente con: nombre de la medico, fecha, hora y la opcion de cancelar respondiendo al mensaje.
- Dado que el recordatorio se programa al confirmar la cita, cuando la cita es cancelada antes de que se envie el recordatorio, entonces el sistema cancela el envio pendiente y no envia el mensaje.
- Dado que el recordatorio se envia correctamente, cuando el sistema obtiene confirmacion de entrega de WhatsApp, entonces registra el estado del recordatorio como 'enviado' en la base de datos.

**Dependencias:** US-01, US-03
**Origen:** user-stories: US-03; requisitos: R-03; mvp-canvas: Funcionalidad minima 3
**Supuestos:** API de WhatsApp Business disponible a ~$0.05/conversacion (OQ-01). Canal primario es WhatsApp; pacientes sin WhatsApp fuera del scope MVP (OQ-02).

---

### US-09 · Cancelar la cita respondiendo al mensaje de recordatorio de WhatsApp · EPIC-03 · 5 pts

**Como** paciente, **quiero** poder cancelar mi cita respondiendo con una palabra clave al mensaje de recordatorio de WhatsApp, sin necesidad de entrar al sistema, **para** que la clinica sepa con anticipacion que no ire y pueda asignar esa franja a otro paciente.

Criterios de aceptacion:
- Dado que el paciente recibe el mensaje de recordatorio de WhatsApp, cuando responde con la palabra clave 'CANCELAR' (en cualquier combinacion de mayusculas/minusculas), entonces el sistema recibe el webhook de WhatsApp Business, identifica la cita asociada al numero de telefono y la marca como cancelada.
- Dado que el paciente envia 'CANCELAR' y el sistema procesa la cancelacion, cuando la cancelacion es exitosa, entonces el sistema responde al paciente con un mensaje de confirmacion que incluye la fecha y hora de la cita cancelada.

**Dependencias:** US-08
**Origen:** user-stories: US-03
**Supuestos:** la integracion de webhook de WhatsApp Business es parte del scope tecnico de EPIC-03 (OQ-01).

---

### US-10 · Liberar la franja automaticamente cuando el paciente cancela via WhatsApp · EPIC-03 · 3 pts

**Como** recepcionista, **quiero** que al procesar la cancelacion por WhatsApp la franja quede libre en la agenda de forma inmediata y automatica, **para** que otro paciente pueda agendar en ese horario sin mi intervencion manual.

Criterios de aceptacion:
- Dado que el sistema recibe y procesa la cancelacion de una cita via WhatsApp, cuando la cancelacion es registrada, entonces la franja horaria queda disponible en la vista publica de disponibilidad en menos de 10 segundos.
- Dado que la franja queda libre tras una cancelacion via WhatsApp, cuando la recepcionista consulta la agenda en ese momento, entonces la franja aparece como disponible y puede ser tomada por otro paciente.

**Dependencias:** US-09, US-05
**Origen:** user-stories: US-03; requisitos: R-03

---

## EPIC-04 · Agenda digital movil para la medico

### US-11 · Ver agenda diaria completa desde el celular con estado de cada cita · EPIC-04 · 3 pts

**Como** medico, **quiero** consultar mi agenda del dia desde el celular con el nombre del paciente, hora y estado de cada cita (confirmada o cancelada), autenticandome con usuario y contrasena, **para** no tener que llamar a recepcion para saber cuantos pacientes tengo al dia siguiente.

Criterios de aceptacion:
- Dado que la medico ingresa sus credenciales de usuario y contrasena validas, cuando accede a la vista de agenda desde un celular, entonces ve la lista de citas del dia ordenadas por hora con: nombre del paciente, hora de la cita y estado (confirmada/cancelada).
- Dado que la medico accede a su agenda desde un celular con pantalla de 360 px, cuando navega por la lista de citas, entonces todos los elementos son legibles y operables sin desplazamiento horizontal.

**Dependencias:** US-01, US-05
**Origen:** user-stories: US-04; requisitos: R-04; mvp-canvas: Funcionalidad minima 4
**Supuestos:** autenticacion de la medico con usuario + contrasena simple (OQ-05). Disponibilidad base configurada en setup inicial por administrador, fuera del scope MVP (OQ-04).

---

### US-12 · Recibir actualizaciones en tiempo real de nuevas citas y cancelaciones en la agenda de la medico · EPIC-04 · 3 pts

**Como** medico, **quiero** que mi vista de agenda se actualice automaticamente cuando se agrega o cancela una cita, sin tener que recargar la pagina manualmente, **para** siempre tener la informacion vigente sin depender de que alguien me avise.

Criterios de aceptacion:
- Dado que la medico tiene la vista de agenda abierta en su celular, cuando un paciente confirma una nueva cita para el dia actual, entonces la cita aparece en la agenda de la medico en menos de 10 segundos sin que ella recargue la pagina.
- Dado que la medico tiene la vista de agenda abierta en su celular, cuando se registra la cancelacion de una cita del dia, entonces esa cita cambia su estado a cancelada en la agenda en menos de 10 segundos sin recarga manual.

**Dependencias:** US-11
**Origen:** user-stories: US-04; requisitos: R-04

---

### US-13 · Bloquear un rango de fechas u horas para impedir reservas de pacientes · EPIC-04 · 5 pts

**Como** medico, **quiero** seleccionar un rango de fechas u horas desde mi celular y marcarlo como bloqueado para que los pacientes no puedan agendar en ese periodo, **para** poder gestionar congresos, vacaciones o imprevistos sin que el sistema permita citas en esos momentos.

Criterios de aceptacion:
- Dado que la medico esta autenticada y accede a la opcion de bloqueo, cuando selecciona un rango de fechas (fecha inicio, fecha fin) y confirma el bloqueo, entonces el sistema registra el bloqueo y esas franjas dejan de aparecer como disponibles para los pacientes de forma inmediata.
- Dado que la medico crea un bloqueo para los proximos 5 dias, cuando un paciente intenta agendar en cualquiera de esas fechas, entonces el sistema no muestra ninguna franja disponible en ese rango.
- Dado que la medico quiere bloquear horas especificas de un dia (ejemplo: de 14:00 a 16:00), cuando selecciona el rango horario y confirma, entonces solo esas horas quedan bloqueadas y el resto del dia permanece disponible.

**Dependencias:** US-11
**Origen:** user-stories: US-05; requisitos: R-07; mvp-canvas: Funcionalidad minima 5

---

### US-14 · Ver reflejo inmediato de bloqueos en la disponibilidad publica · EPIC-04 · 2 pts

**Como** recepcionista, **quiero** que cuando la medico activa un bloqueo, esas franjas desaparezcan inmediatamente de la disponibilidad visible para los pacientes, **para** que no haya reservas erroneas en periodos donde la medico no estara disponible.

Criterios de aceptacion:
- Dado que la medico acaba de confirmar un bloqueo para una franja o rango de fechas, cuando un paciente consulta la disponibilidad en esa franja en los siguientes 10 segundos, entonces la franja ya no aparece como disponible.
- Dado que la recepcionista consulta la agenda mientras la medico aplica un bloqueo, cuando el bloqueo se confirma, entonces la agenda de la recepcionista refleja las franjas bloqueadas sin necesidad de recargar la pagina.

**Dependencias:** US-13, US-06
**Origen:** user-stories: US-05; requisitos: R-07

---

## EPIC-05 · Motivo de consulta al agendar

### US-15 · Ingresar motivo de consulta (campo opcional) al completar el agendamiento · EPIC-05 · 2 pts

**Como** paciente, **quiero** poder escribir el motivo de mi visita en un campo de texto opcional de hasta 200 caracteres al momento de finalizar el agendamiento, **para** que la medico pueda prepararse para mi consulta y aprovechar mejor el tiempo de la cita.

Criterios de aceptacion:
- Dado que el paciente llega al paso de confirmacion del agendamiento, cuando visualiza el formulario, entonces el campo 'Motivo de consulta' aparece como opcional (no es obligatorio para completar la reserva).
- Dado que el paciente escribe un motivo de mas de 200 caracteres, cuando intenta confirmar la reserva, entonces el sistema muestra un mensaje indicando que el motivo no puede superar 200 caracteres y no permite continuar hasta corregirlo.
- Dado que el paciente deja el campo de motivo en blanco, cuando confirma la reserva, entonces la cita se registra correctamente sin motivo y sin ningun error.

**Dependencias:** US-01
**Origen:** user-stories: US-06; requisitos: R-05

---

### US-16 · Ver el motivo de consulta junto al nombre del paciente en la agenda de la medico · EPIC-05 · 2 pts

**Como** medico, **quiero** ver el motivo de consulta registrado por el paciente junto a su nombre y horario en la vista de mi agenda, **para** poder revisar los casos antes de que lleguen y no perder tiempo de consulta averiguando informacion basica.

Criterios de aceptacion:
- Dado que un paciente agendo una cita e ingreso un motivo de consulta, cuando la medico abre la vista de agenda y localiza esa cita, entonces puede ver el motivo de consulta debajo del nombre del paciente en la misma tarjeta de cita.
- Dado que un paciente agendo sin ingresar motivo, cuando la medico revisa esa cita en su agenda, entonces el campo de motivo no aparece o muestra 'Sin motivo registrado', sin generar error ni espacio en blanco confuso.

**Dependencias:** US-11, US-15
**Origen:** user-stories: US-06; requisitos: R-05
