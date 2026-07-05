# Informe — Agile Delivery Team

**Asignatura:** Ingeniería de Software — Unidad 2
**Maestría en Software, Universidad Politécnica Salesiana (UPS)**
**Caso de entrega:** `cafestock` (cafetería pequeña: control de ventas e inventario)

---

## 1. Resumen

Este informe documenta la construcción y el uso de un **Agile Delivery Team** sobre
Claude Code: un equipo de cuatro roles especializados (Product Owner, Developer,
Scrum Master, Architect) que toma el **descubrimiento de un producto** —las salidas
del Discovery Agent de la Unidad 1— y lo convierte en un **plan de entrega listo
para construir**: épicas, backlog priorizado por valor, historias INVEST, una
arquitectura con ADRs y un Sprint Plan.

El equipo **no escribe código de producción**; planifica el *delivery* con criterio
ágil. El valor diferencial, igual que en la Unidad 1, no es solo generar artefactos:
un **gate de calidad ejecutable** (`dor-invest-gate.py`) verifica de forma
independiente que cada historia cumpla **INVEST + Definition of Ready** antes de
dejar avanzar hacia el sprint. El caso `cafestock` recorrió el flujo completo
—`generate-epics → generate-stories → architecture → sprint-plan → report`— y
produjo un Sprint 1 comprometido a 20/20 puntos.

---

## 2. Insumo: el descubrimiento como única fuente de verdad

El equipo parte del `inbox/` del delivery, que contiene las salidas del Discovery
Agent (solo lectura). Para `cafestock`:

| Artefacto de entrada | Contenido |
|---|---|
| `mvp-canvas.md` | Núcleo de valor y "fuera de alcance" |
| `user-stories.md` | 8 historias candidatas (US-01…US-08) |
| `requisitos.md` | 11 requisitos (R-01…R-11) |
| `personas.md` | 3 personas de primera mano + stakeholders |
| `evidence-map.json` | 3 personas y 10 dolores con su fuente |

**Regla de cero invención:** toda épica, historia o decisión debe trazar a un ítem
del `inbox/`. Lo que el descubrimiento no respalda no se enuncia como hecho: se
declara como *open question* para que el equipo lo resuelva.

---

## 3. Configuración del proyecto Claude Code

- **Constitución — `CLAUDE.md`.** Reglas no negociables: cero invención,
  trazabilidad, INVEST + DoR como ley, valor antes que solución, aislamiento entre
  deliveries e idioma español.
- **Skill `delivery`.** Formatos canónicos de todos los artefactos (épica, historia
  INVEST, `backlog.json`, ADR en formato MADR, Sprint Plan) y el código de color
  teal/morado de los diagramas.
- **Subagentes.** Los cuatro roles en `.claude/agents/`:
  `product-owner`, `developer`, `scrum-master`, `architect`.
- **Comandos.** El flujo operativo: `/delivery:generate-epics`,
  `/delivery:generate-stories`, `/delivery:architecture`, `/delivery:sprint-plan`,
  `/delivery:report`.
- **Hook (gate).** `dor-invest-gate.py`, hook `PreToolUse` que custodia `stories.md`
  y `sprint-plan.md`.
- **Script de reporte.** `.claude/scripts/build-report.py`, generador determinista
  del dashboard HTML.

Estructura del delivery:

```
deliveries/cafestock/
  inbox/     # entradas del Discovery Agent (solo lectura)
  outputs/   # artefactos que produce el equipo
    epics.md · backlog.json · stories.md
    architecture.md · adr/ · sprint-plan.md · sprint-plan.json · report.html
```

---

## 4. Artefactos de entrega generados (trazables)

**El Product Owner** (`/delivery:generate-epics`) descompuso el MVP en **5 épicas**
ordenadas por valor (output → outcome → impact) y un `backlog.json` con historias
candidatas, cada una con su `origin` al inbox:

| Épica | Prioridad | Valor (outcome) |
|---|---|---|
| E-01 · Registrar la venta en el momento | 1 | Cimiento de la cadena; sin datos no hay nada que procesar |
| E-02 · Inventario fiel al consumo real | 2 | Descuento por receta + entradas; stock utilizable |
| E-03 · Alertar antes del quiebre | 3 | Outcome que mueve la métrica de quiebres/semana |
| E-04 · Cuadrar el cierre del día | 4 | Soporte cercano al núcleo |
| E-05 · Rotación y sugerencia de compra | 5 | Posterior al MVP por decisión del canvas |

**El Developer + Scrum Master** (`/delivery:generate-stories`) refinaron el backlog a
**9 historias listas (36 pts)**, todas cumpliendo INVEST + DoR. **El Architect**
(`/delivery:architecture`) produjo `architecture.md` (monolito modular) y **4 ADRs**.
**El Scrum Master** (`/delivery:sprint-plan`) armó el Sprint 1. Todo se comunicó con
`report.html` (`/delivery:report`), un dashboard determinista.

**Núcleo de valor del MVP:** *registrar la venta rápido → descontar los insumos por
receta → alertar antes del quiebre*. **Métrica de éxito:** nº de quiebres de stock de
insumos clave por semana.

---

## 5. El dor-invest-gate (gobernanza ejecutable)

`dor-invest-gate.py` es un hook `PreToolUse` (matcher `Write|Edit`). Antes de escribir
`stories.md` o `sprint-plan.md`, **vuelve a leer el `backlog.json` del mismo delivery**
y verifica —sin confiar en lo que el modelo declare— que **cada** historia cumpla:

1. **Formato** Como/Quiero/Para completo (Valiosa + estructura).
2. **Testeable** — al menos un criterio de aceptación.
3. **Estimable** — `estimate` entero > 0.
4. **Pequeña** — `estimate` ≤ `DELIVERY_MAX_POINTS` (8 por defecto).
5. **Independiente / trazable** — `dependencies` a IDs existentes.
6. **Ready** — `open_questions` vacío.
7. **No vaga** — el `want` no usa términos vagos ("rápido", "fácil de usar"…) sin un
   criterio que los aterrice.

Si algo falla → `exit 2` (bloquea) con el motivo, y **no se puede evadir** renombrando
el archivo (el gate custodia por nombre base `stories.md` / `sprint-plan.md`).

### Cómo actuó el gate en esta sesión (relato honesto)

El backlog inicial del PO traía `open_questions` en **5 de 8 historias** (catálogo de
productos, definición de recetas, canal de la alerta, método de "consumo estimado",
alcance posterior). Con esas preguntas abiertas, el gate **habría bloqueado** la
escritura de `stories.md`. Por eso el Developer debió **resolverlas antes** de
escribir, no después. Además, `US-05` arrastraba un **defecto de datos** (venía sin
`as_a`, `want` ni criterios de aceptación); tal como estaba, el gate lo habría
rechazado por "formato incompleto" y "no testeable". El Developer lo completó desde
`user-stories.md`. En consecuencia, cuando finalmente se escribieron `stories.md` y
`sprint-plan.md`, el gate **pasó a la primera** — no porque fuera laxo, sino porque su
sola existencia forzó a llevar el backlog a cumplimiento antes de tocar el disco.

> **Lección:** un gate no vale por cuántas veces bloquea, sino por el trabajo que
> obliga a hacer *antes* de intentar pasar. El control cambió el orden de las cosas:
> "primero ready, luego escribir".

---

## 6. Arquitectura y decisiones (ADRs)

El Architect diseñó para el segmento real —una **cafetería pequeña sin personal
técnico (R-10)** con **registro veloz en hora pico (R-09)**— eligiendo lo más simple
que sostiene el valor. Cada decisión cita su fuerza motivadora:

| ADR | Decisión | Fuerza |
|---|---|---|
| 0001 | Monolito modular (motores como módulos, no servicios) | R-10 + R-09 + riesgo #1 del canvas |
| 0002 | Modelo de dominio venta→receta→insumo→stock | US-02/R-02, US-01/R-09 |
| 0003 | Alerta in-app calculada (stock vs. mínimo) | R-11 acotado por US-03 |
| 0004 | Persistencia local tras un repositorio | Persistir US-00–US-06; sin fuerza que fije tecnología |

Lo que **no** se decidió todavía quedó como *open questions* (plataforma exacta,
online/offline, concurrencia, motor de persistencia, editor de recetas, método de
consumo estimado, conciliación de pagos), no como hechos inventados.

---

## 7. Sprint Plan (respeta capacidad y DoR)

**Sprint Goal:** *"Que cada venta registrada en segundos deje el inventario fiel al
consumo real y con mínimos definidos, listo para alertar antes del quiebre."*

**Comprometido: 20 / 20 pts** — seleccionando por prioridad y **cerrando las
dependencias dentro del sprint**:

| Historia | Pts | Épica | Dependencias (dentro) |
|---|---|---|---|
| US-00 · Catálogo semilla | 5 | E-01 | — |
| US-01 · Registro rápido de venta | 5 | E-01 | US-00 |
| US-02 · Descuento automático por receta | 5 | E-02 | US-00, US-01 |
| US-05 · Definir mínimos por insumo | 2 | E-03 | US-00 |
| US-06 · Registrar entradas de inventario | 3 | E-02 | US-00, US-05 |

**Quedó fuera** (con honestidad): **US-03 · Alerta in-app (5 pts)** —sus dependencias
entran, pero añadirla llevaría a 22 pts (> 20)—. Es *el outcome que mueve la métrica*,
pero no cabía sin sobre-comprometer; queda como primera candidata del Sprint 2, con
todo listo para "encenderla". El gate se ejecutó al escribir `sprint-plan.md` y pasó.

---

## 8. Comunicación (reporte visual)

`/delivery:report` genera `report.html`: un dashboard **autocontenido y determinista**
(lo produce `build-report.py`, no el modelo) con el **backlog por épica** y el estado
INVEST a color (verde = lista, morado = necesita refinamiento), la prioridad de cada
historia y el **Sprint Plan**. Sirve para presentar el plan de entrega o imprimirlo.

---

## 9. Conclusiones

- Se transformó un descubrimiento en un **plan de entrega trazable**: 5 épicas,
  9 historias listas (36 pts), 4 ADRs y un Sprint 1 de 20/20 pts.
- El proyecto quedó configurado con sus piezas fundamentales: **constitución, skill,
  cuatro subagentes, comandos y el gate**.
- La priorización respetó **valor antes que solución**: el orden lo gobernó la
  métrica de quiebres, no la facilidad técnica.
- El **dor-invest-gate** protegió la calidad del backlog: forzó resolver preguntas
  abiertas y completar historias defectuosas **antes** de dejarlas entrar al sprint.
- El plan se **comunicó** con un reporte visual determinista.

---

## 10. Reflexión

### 10.1 ¿Qué cambió en el plan al separar el trabajo en cuatro roles en vez de pensarlo "todo junto"?

Pensado "todo junto", el plan tiende a colapsar dos preguntas que **deben** competir:
*"¿qué vale más?"* y *"¿qué es más fácil de construir?"*. Al separar los roles, cada
uno defendió su lente y esa tensión salió a la superficie en vez de resolverse en
silencio a favor de lo fácil.

Concretamente, tres cosas cambiaron. **Primero, el orden lo fijó el valor, no la
técnica:** el Product Owner puso la *alerta de stock bajo* (E-03) alta porque es el
outcome que mueve la métrica, aunque técnicamente dependa de casi todo lo demás;
pensándolo "todo junto" habría sido tentador empezar por lo cómodo (un CRUD de
productos) y llamar a eso "avance". **Segundo, aparecieron dependencias ocultas:** al
Developer exigirle *Independiente* (la I de INVEST), las historias de venta y de
descuento por receta dejaron de sostenerse en un supuesto tácito —"ya existe un
catálogo con recetas"— y hubo que **hacer explícita una historia nueva, US-00
(catálogo semilla)**, que la mirada global daba por sentada. **Tercero, la capacidad
disciplinó el deseo:** el Scrum Master dejó *fuera* del Sprint 1 justo la historia más
"valiosa" (US-03) porque no cabía en 20 puntos, y lo dijo con honestidad en vez de
sobre-comprometer. En un plan monolítico, esa decisión de capacidad se habría diluido.
En resumen: separar en roles no fragmentó el plan, lo **volvió honesto** —hizo visible
lo que la mirada única esconde: el conflicto valor/coste, las dependencias implícitas
y los límites de capacidad.

### 10.2 ¿Qué historia costó más dejar lista según INVEST, y por qué?

La más difícil fue **US-08 · Sugerencia de compra**. El problema estaba en dos letras
de INVEST a la vez. En la **T (Testeable)**: la historia pedía sugerir qué comprar "a
partir del stock, los mínimos y el **consumo estimado**", pero *el inbox nunca define
cómo se estima ese consumo*. Un criterio de aceptación sobre "consumo estimado" no es
verificable si nadie sabe calcularlo: es exactamente el tipo de vaguedad que el gate
rechaza. Y en la **S (Pequeña) / I (Independiente)**: mezclaba una parte entregable
(mirar stock y mínimos) con una parte que **requiere descubrimiento real** (proyectar
consumo), lo que la volvía difícil de estimar y de cerrar dentro de un sprint.

Dejarla lista **sin inventar** obligó a una decisión de alcance explícita: **acotar
US-08 a una regla simple y trazable a datos que ya existen** —cantidad sugerida =
`mínimo − stock actual`, solo para insumos bajo mínimo— y **sacar la proyección de
consumo del alcance** de esta entrega, documentándola como decisión, no como pregunta
abierta pendiente. Recién así pasó de "deseo verosímil" a historia testeable y
estimable. (Un segundo caso ilustrativo fue el par US-01/US-02: exigir *Independiente*
destapó la dependencia de un catálogo inexistente y forzó crear US-00.) La lección:
lo que cuesta de INVEST no suele ser escribir el criterio, sino **admitir qué no
sabes** y acotar el alcance hasta que lo que queda sea de verdad verificable.

### 10.3 ¿Para qué serviría un gate de Definition of Ready en un equipo real?

Serviría para lo mismo que sirvió aquí: **mover el momento en que se descubre que una
historia no estaba lista** —de la mitad del sprint (caro, con el equipo bloqueado) al
instante de planificar (barato)—. En un equipo real, "ready" suele ser una opinión que
cede bajo presión de entrega: se arrastra al sprint una historia con criterios vagos o
con una dependencia sin resolver "porque ya la afinamos en el camino", y termina en
retrabajo, discusiones de alcance a media iteración o una demo que no cumple lo
prometido. Un gate de DoR convierte "ready" en un **contrato objetivo y ejecutable**:
sin criterios de aceptación, sin estimación, con preguntas abiertas o con una historia
de 13 puntos que nadie partió, **no entra**, y el control lo explica solo, sin depender
de que alguien tenga la disciplina (o el poder político) de frenar el sprint.

Su mayor valor no es bloquear, sino **el trabajo que fuerza antes**: en este proyecto,
la sola existencia del gate obligó a resolver cinco preguntas abiertas y a completar
una historia defectuosa *antes* de tocar el sprint. En mi trabajo real es directamente
trasladable —un check de CI o un gate de PR que rechace historias/tickets sin
criterios de aceptación, sin estimación o con dependencias sin cerrar—, con la misma
filosofía de "gobernanza ejecutable" de la Unidad 1: la calidad sostenida no depende
de la voluntad individual bajo presión, sino de **controles automáticos que la vuelven
el camino por defecto**.
