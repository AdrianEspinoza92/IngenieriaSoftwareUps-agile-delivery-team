# Epicas — CitaSalud

> Generado el 2026-06-20 · Product Owner · Fuentes: inbox/mvp-canvas.md, inbox/user-stories.md, inbox/requisitos.md, inbox/personas.md, inbox/evidence-map.json

---

## Resumen de priorización

| # | ID | Titulo | Prioridad | Razon clave |
|---|---|---|---|---|
| 1 | EPIC-01 | Agendamiento online 24/7 | Alta | Es el output central del MVP; desbloquea a J. (barrera telefonica) y a M. (carga de llamadas); sin el, las demas epicas no tienen razon de existir. |
| 2 | EPIC-02 | Integridad de agenda (cero dobles reservas) | Alta | El error que mas cuesta en reputacion (~2/semana); riesgo transversal que invalida todo el sistema si no se resuelve desde el inicio. |
| 3 | EPIC-03 | Recordatorios automaticos y cancelacion por WhatsApp | Alta | Ataca directamente la metrica de impacto (inasistencias <= 8 %); libera ~1,5 h/dia de M. y cierra el loop para la Dra. S. |
| 4 | EPIC-04 | Agenda digital movil para la medico | Media | Lado de la oferta: sin que la Dra. S. vea y controle su agenda, el sistema es inutil para ella, pero depende de EPIC-01 y EPIC-02 para tener datos reales. |
| 5 | EPIC-05 | Motivo de consulta al agendar | Baja | Valor adicional para la Dra. S. (segunda fase segun mvp-canvas); el mvp-canvas lo marca explicitamente fuera del nucleo MVP; no ataca el cuello de botella principal. |

---

## EPIC-01 — Agendamiento online 24/7

**Descripcion de valor:** Permite a los pacientes reservar citas en cualquier momento del dia desde un dispositivo movil, eliminando la barrera telefonica que impide a J. agendar fuera de su horario laboral y reduciendo el volumen de llamadas que saturan a M.

**Personas impactadas:** J. (paciente recurrente), M. (recepcionista)

**Origen:**
- `mvp-canvas.md`: Funcionalidad minima 1 — "Agendamiento online 24/7 con seleccion de franja y confirmacion por WhatsApp. (R-01, R-06)"
- `mvp-canvas.md`: Propuesta de valor — "permite a los pacientes reservar en linea las 24 h"
- `requisitos.md`: R-01 — "El sistema debe permitir que los pacientes reserven citas en linea, fuera del horario de atencion telefonica de la clinica."
- `requisitos.md`: R-06 — "El sistema debe exponer la disponibilidad de turnos de forma que los pacientes puedan consultarla sin necesidad de llamar por telefono."
- `requisitos.md`: R-08 — accesibilidad movil (no funcional)
- `requisitos.md`: R-09 — disponibilidad 24 h (no funcional)
- `user-stories.md`: US-01
- `personas.md`: dolor `cita-telefonica-horario-limitado` (J.), dolor `llamadas-de-consulta` (M.)
- `evidence-map.json`: pains `cita-telefonica-horario-limitado`, `llamadas-de-consulta`

**Prioridad: Alta**
Justificacion: Es el output principal del MVP (cadena output→outcome→impact en `mvp-canvas.md`); sin el agendamiento online las demas epicas no tienen utilidad.

**Historias candidatas:**
1. EPIC-01-US-01 — Reservar cita online eligiendo fecha y franja disponible (US-01)
2. EPIC-01-US-02 — Consultar disponibilidad de turnos sin llamar por telefono (R-06)
3. EPIC-01-US-03 — Recibir confirmacion de la cita por WhatsApp al momento de reservar (US-01, R-01)
4. EPIC-01-US-04 — Acceder al sistema desde celular sin degradacion de experiencia (R-08)

---

## EPIC-02 — Integridad de agenda (cero dobles reservas)

**Descripcion de valor:** Garantiza que dos pacientes no puedan ocupar la misma franja horaria, eliminando el error que ocurre ~2 veces por semana por desincronizacion entre cuaderno y Excel, y que daña la reputacion de la clinica.

**Personas impactadas:** M. (recepcionista), J. (paciente)

**Origen:**
- `mvp-canvas.md`: Funcionalidad minima 2 — "Validacion de disponibilidad en tiempo real: cero dobles reservas. (R-02)"
- `requisitos.md`: R-02 — "El sistema debe validar la disponibilidad en tiempo real e impedir que se asigne una misma franja horaria a mas de un paciente."
- `user-stories.md`: US-02
- `personas.md`: dolor `dobles-reservas` (M.), dolor `cita-perdida` (J.)
- `evidence-map.json`: pains `dobles-reservas`, `cita-perdida`

**Prioridad: Alta**
Justificacion: El riesgo de dobles reservas es transversal; si no se bloquea desde el inicio, todo agendamiento online introduce el mismo error que ya existe con papel y Excel.

**Historias candidatas:**
1. EPIC-02-US-01 — Bloqueo atomico de franja al confirmar reserva para impedir concurrencia (US-02, R-02)
2. EPIC-02-US-02 — Mostrar franjas ocupadas como no disponibles en tiempo real para el paciente (US-02, R-02)
3. EPIC-02-US-03 — Rechazar intento de reserva en franja ya tomada con mensaje explicativo (US-02)

---

## EPIC-03 — Recordatorios automaticos y cancelacion por WhatsApp

**Descripcion de valor:** Envia recordatorios automaticos por WhatsApp 24 horas antes de cada cita y permite al paciente cancelar desde el mismo mensaje, reduciendo las inasistencias sin aviso y liberando a M. de las ~1,5 horas diarias de llamadas de recordatorio.

**Personas impactadas:** J. (paciente), M. (recepcionista), Dra. S. (medico)

**Origen:**
- `mvp-canvas.md`: Funcionalidad minima 3 — "Recordatorio automatico por WhatsApp 24 h antes, con opcion de cancelar desde el mensaje. (R-03)"
- `mvp-canvas.md`: Resultado esperado — "La recepcionista deja de hacer rondas de llamadas de recordatorio (~1,5 h/dia liberadas). Los no-shows con aviso previo permiten reasignar la franja antes de que sea tiempo muerto."
- `mvp-canvas.md`: Metrica de exito — "Tasa de inasistencia sin aviso previo <= 8 % al tercer mes"
- `requisitos.md`: R-03 — "El sistema debe enviar recordatorios automaticos a los pacientes (por WhatsApp o canal equivalente) antes de la cita, sin intervencion manual de la recepcionista."
- `user-stories.md`: US-03
- `personas.md`: dolor `recordatorios-manuales` (M.), dolor `recordatorio-inconsistente` (J.), dolor `no-shows-sin-aviso` (Dra. S.)
- `evidence-map.json`: pains `recordatorios-manuales`, `recordatorio-inconsistente`, `no-shows-sin-aviso`

**Prioridad: Alta**
Justificacion: Ataca la metrica de impacto central del MVP (inasistencias <= 8 %) y libera a M. de la tarea de mayor carga diaria; los tres dolores que resuelve aparecen en las tres personas primarias.

**Historias candidatas:**
1. EPIC-03-US-01 — Enviar recordatorio automatico por WhatsApp 24 h antes de la cita (US-03, R-03)
2. EPIC-03-US-02 — Permitir cancelacion de la cita respondiendo al mensaje de WhatsApp (US-03)
3. EPIC-03-US-03 — Liberar la franja automaticamente cuando el paciente cancela via WhatsApp (US-03)

---

## EPIC-04 — Agenda digital movil para la medico

**Descripcion de valor:** Ofrece a la Dra. S. una vista en tiempo real de su agenda desde el celular y la capacidad de bloquear franjas por ausencias o imprevistos, eliminando la dependencia de llamar a recepcion y los huecos no previstos en su jornada.

**Personas impactadas:** Dra. S. (medico), M. (recepcionista)

**Origen:**
- `mvp-canvas.md`: Funcionalidad minima 4 — "Vista de agenda en tiempo real para la medico, accesible desde el celular. (R-04)"
- `mvp-canvas.md`: Funcionalidad minima 5 — "Bloqueo de franjas por la medico (congresos, vacaciones, imprevistos). (R-07)"
- `mvp-canvas.md`: Notas de priorizacion — "US-04 y US-05 son el lado de la oferta: sin ellas la medico no puede controlar su propia agenda, lo que hace inutil el sistema de cara a ella."
- `requisitos.md`: R-04 — "La medico debe poder consultar y gestionar su agenda desde cualquier dispositivo, sin necesidad de llamar a la clinica."
- `requisitos.md`: R-07 — "La medico debe poder bloquear franjas de su agenda y dichos bloqueos deben reflejarse de inmediato para todos."
- `requisitos.md`: R-08 — accesibilidad movil (no funcional)
- `user-stories.md`: US-04, US-05
- `personas.md`: dolor `agenda-inaccesible-remotamente` (Dra. S.)
- `evidence-map.json`: pain `agenda-inaccesible-remotamente`

**Prioridad: Media**
Justificacion: Es indispensable para el lado de la oferta, pero depende de EPIC-01 y EPIC-02 para tener datos reales que mostrar; sin las epicas anteriores la agenda estaria vacia.

**Historias candidatas:**
1. EPIC-04-US-01 — Ver agenda diaria completa desde el celular con estado de cada cita (US-04, R-04)
2. EPIC-04-US-02 — Recibir actualizaciones en tiempo real de nuevas citas y cancelaciones (US-04)
3. EPIC-04-US-03 — Bloquear un rango de fechas u horas para impedir reservas de pacientes (US-05, R-07)
4. EPIC-04-US-04 — Ver reflejo inmediato de bloqueos en la disponibilidad publica (US-05, R-07)

---

## EPIC-05 — Motivo de consulta al agendar

**Descripcion de valor:** Permite a la Dra. S. conocer el motivo de la visita antes de que el paciente llegue, reduciendo el tiempo perdido al inicio de la consulta en obtener informacion basica; es un valor anadido exclusivo para la medico.

**Personas impactadas:** Dra. S. (medico), J. (paciente — lado que ingresa el dato)

**Origen:**
- `mvp-canvas.md`: Fuera de alcance — "Motivo de consulta al agendar (US-06 — segunda fase; anade valor pero no es el cuello de botella principal)"
- `requisitos.md`: R-05 — "Al momento de agendar, el paciente debe poder registrar el motivo de la consulta, visible para la medico antes de la cita."
- `user-stories.md`: US-06 (segunda fase)
- `personas.md`: dolor `falta-info-paciente-nuevo` (Dra. S.)
- `evidence-map.json`: pain `falta-info-paciente-nuevo`

**Prioridad: Baja**
Justificacion: El mvp-canvas lo marca explicitamente como segunda fase y fuera del nucleo MVP; no ataca el cuello de botella principal (inasistencias) y su ausencia no invalida ninguna otra epica.

**Historias candidatas:**
1. EPIC-05-US-01 — Ingresar motivo de consulta (campo opcional) al completar el agendamiento (US-06, R-05)
2. EPIC-05-US-02 — Ver el motivo de consulta junto al nombre del paciente en la agenda de la medico (US-06, R-05)

---

## Diagrama Mermaid — Backlog de epicas por prioridad

```mermaid
flowchart TD
  classDef alta fill:#1A4E8A,color:#fff,stroke:#123A68;
  classDef media fill:#3E6FA6,color:#fff,stroke:#123A68;
  classDef baja fill:#B0C4DE,color:#0E1A26,stroke:#6A8FB0;
  classDef us fill:#F0F4FA,color:#0E1A26,stroke:#3E6FA6;

  E1["EPIC-01\nAgendamiento online 24/7\nPRIORIDAD ALTA"]:::alta
  E2["EPIC-02\nIntegridad de agenda\ncero dobles reservas\nPRIORIDAD ALTA"]:::alta
  E3["EPIC-03\nRecordatorios automaticos\ny cancelacion WhatsApp\nPRIORIDAD ALTA"]:::alta
  E4["EPIC-04\nAgenda digital movil\npara la medico\nPRIORIDAD MEDIA"]:::media
  E5["EPIC-05\nMotivo de consulta\nal agendar\nPRIORIDAD BAJA"]:::baja

  E1 --> E1U1["US-01\nReservar cita online"]:::us
  E1 --> E1U2["US-02\nConsultar disponibilidad\nsin llamar"]:::us
  E1 --> E1U3["US-03\nConfirmacion por WhatsApp"]:::us
  E1 --> E1U4["US-04\nAcceso movil"]:::us

  E2 --> E2U1["US-01\nBloqueo atomico de franja"]:::us
  E2 --> E2U2["US-02\nFranjas ocupadas\nen tiempo real"]:::us
  E2 --> E2U3["US-03\nRechazar reserva\nen franja tomada"]:::us

  E3 --> E3U1["US-01\nRecordatorio WhatsApp 24 h"]:::us
  E3 --> E3U2["US-02\nCancelacion por WhatsApp"]:::us
  E3 --> E3U3["US-03\nLiberar franja\npor cancelacion"]:::us

  E4 --> E4U1["US-01\nVer agenda diaria\ndesde celular"]:::us
  E4 --> E4U2["US-02\nActualizaciones\nen tiempo real"]:::us
  E4 --> E4U3["US-03\nBloquear rango\nde fechas/horas"]:::us
  E4 --> E4U4["US-04\nReflejo inmediato\nde bloqueos"]:::us

  E5 --> E5U1["US-01\nIngresar motivo\nde consulta"]:::us
  E5 --> E5U2["US-02\nVer motivo en\nagenda medico"]:::us

  E1 -.->|"depende de"| E2
  E2 -.->|"habilita"| E4
  E3 -.->|"requiere"| E1
```

---

## Preguntas abiertas

1. **Canal de notificaciones:** El mvp-canvas asume WhatsApp Business API para recordatorios y confirmaciones. El costo de la API para una clinica pequena no esta cuantificado. Antes de comprometer EPIC-03, se debe confirmar que el costo es asumible. (`mvp-canvas.md`, riesgo 3)
2. **Adopcion digital de la base de pacientes:** El supuesto de que todos los pacientes usan WhatsApp activamente esta respaldado solo por J. (perfil adulto mayor de 58 anos). Puede haber pacientes de mayor edad o menor alfabetizacion digital. Se necesita dato de cobertura de la base de pacientes antes de asumir WhatsApp como unico canal. (`mvp-canvas.md`, riesgo 1; `personas.md`)
3. **Eliminacion del cuaderno y Excel desde el dia 1:** El mvp-canvas identifica como riesgo que la recepcionista use el sistema nuevo en paralelo con el cuaderno, re-introduciendo el problema de dobles reservas. No hay plan de migracion ni de entrenamiento documentado en el inbox.
4. **Definicion de disponibilidad base de la medico:** El mvp-canvas asume que la Dra. S. define su disponibilidad una vez al inicio. No hay en el inbox un requisito que especifique como se configura ese calendario base ni quien puede modificarlo. Esto puede bloquear EPIC-04.
5. **Mecanismo de autenticacion:** Ni `requisitos.md` ni `user-stories.md` especifican como se autentica el paciente, la recepcionista ni la medico para acceder al sistema. Necesita definicion antes de refinar las historias de EPIC-01 y EPIC-04.