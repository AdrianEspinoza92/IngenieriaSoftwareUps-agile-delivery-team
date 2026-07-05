# Épicas y backlog — CafeStock

El backlog se organiza por **outcome** (qué comportamiento cambia para qué
persona), no por módulo técnico. El orden sigue la cadena de valor del MVP Canvas:
**registrar la venta rápido → descontar los insumos → alertar antes del quiebre**,
y deja al final lo marcado "Fuera de alcance / Posterior al MVP" (US-07, US-08,
R-05, R-08).

Métrica de éxito que gobierna la priorización: **Nº de quiebres de stock de insumos
clave por semana**. Lo más riesgoso/valioso para mover ese número va primero.

---

## E-01 · Registrar la venta en el momento, sin frenar la atención
**Valor (outcome):** el empleado de ventas registra cada venta en el instante (no
"después lo anoto" que se olvida). Ataca el riesgo #1 del canvas ("el empleado
registrará en hora pico aunque cueste segundos"): si esto no ocurre, nada del resto
del sistema tiene datos que procesar. Es el cimiento de toda la cadena de valor.
**Origen:** mvp-canvas (funcionalidades mínimas US-01; propuesta de valor "registrar
la venta en segundos"); R-01; R-09; R-10; pain `registro-incompleto-ventas`.
**Prioridad:** 1
**Historias:** US-01

## E-02 · Que el inventario refleje el consumo real sin anotar a mano
**Valor (outcome):** al registrar una venta, el stock de insumos baja solo según la
receta y las entradas de compra lo reponen; el encargado de compras deja de tener un
stock "en el papel" que no coincide con la realidad. Convierte cada venta en verdad
de inventario, insumo indispensable para alertar bien.
**Origen:** mvp-canvas (funcionalidades mínimas US-02, US-06); R-02; R-06; pains
`consumo-insumos-no-rastreado`, `inventario-manual-impreciso`.
**Prioridad:** 2
**Historias:** US-02, US-06

## E-03 · Enterarse del stock bajo ANTES de que se acabe
**Valor (outcome):** el equipo recibe una alerta proactiva cuando un insumo cae bajo
su mínimo, en vez de descubrirlo cuando ya no hay. Es el **outcome/impacto** que
mueve la métrica de éxito (menos quiebres por semana). Depende de que el stock sea
fiable (E-02) y de que exista un umbral (US-05).
**Origen:** mvp-canvas (funcionalidades mínimas US-03, US-05; outcome "enterarse
antes de que se agote"); R-03; R-11; pains `quiebres-stock`,
`dependencia-memoria-avisos`.
**Prioridad:** 3
**Historias:** US-05, US-03

## E-04 · Cuadrar el cierre del día sin reconstruir de memoria
**Valor (outcome):** el dueño ve el total y el detalle de ventas del día para cerrar
sin depender de la memoria. Soporte cercano al núcleo: valioso, pero no mueve
directamente la métrica de quiebres, así que va después del núcleo.
**Origen:** mvp-canvas (funcionalidades mínimas US-04); R-04; pain
`registro-incompleto-ventas` (lado del cierre).
**Prioridad:** 4
**Historias:** US-04

## E-05 · Decidir mejor qué preparar y qué comprar (posterior al MVP)
**Valor (outcome):** el dueño y el encargado usan rotación y sugerencia de compra
para optimizar. El canvas lo marca explícitamente **fuera de alcance por ahora**: el
núcleo es evitar el quiebre, no optimizar la compra. Prioridad más baja.
**Origen:** mvp-canvas ("Fuera de alcance por ahora": US-07, US-08); R-05; R-08;
pains `sin-datos-rotacion`, `sobrecompra-merma`, `compras-emergencia-costosas`.
**Prioridad:** 5
**Historias:** US-07, US-08

---

## Orden del backlog (por valor)

| # | Historia | Épica | Pts | Por qué en esta posición |
|---|----------|-------|-----|--------------------------|
| 1 | US-01 | E-01 | 5 | Cimiento: sin registro en el momento, no hay datos para nada más. |
| 2 | US-02 | E-02 | 5 | Convierte la venta en verdad de inventario; habilita la alerta. |
| 3 | US-05 | E-03 | 2 | Umbral necesario para que la alerta sepa cuándo dispararse. |
| 4 | US-03 | E-03 | 5 | La alerta proactiva: es el outcome que mueve la métrica de quiebres. |
| 5 | US-06 | E-02 | 3 | Repone stock y devuelve el insumo a estado normal tras la alerta. |
| 6 | US-04 | E-04 | 3 | Cierre del día: valioso pero no toca la métrica de quiebres. |
| 7 | US-07 | E-05 | 3 | Rotación: fuera de alcance del MVP por decisión del canvas. |
| 8 | US-08 | E-05 | 5 | Sugerencia de compra: fuera de alcance del MVP. |

## Diagrama del backlog (épicas → historias)

```mermaid
flowchart LR
  classDef epic fill:#0F766E,color:#fff,stroke:#0B564F,stroke-width:1px;
  classDef story fill:#7C3AED,color:#fff,stroke:#5B21B6,stroke-width:1px;

  E01[E-01 · Registrar la venta en el momento]:::epic --> US01[US-01 · Registro rápido de venta]:::story
  E02[E-02 · Inventario fiel al consumo real]:::epic --> US02[US-02 · Descuento automático por receta]:::story
  E02 --> US06[US-06 · Registrar entradas de inventario]:::story
  E03[E-03 · Alertar antes del quiebre]:::epic --> US05[US-05 · Definir mínimos por insumo]:::story
  E03 --> US03[US-03 · Alerta de stock bajo]:::story
  E04[E-04 · Cuadrar el cierre del día]:::epic --> US04[US-04 · Resumen de ventas del día]:::story
  E05[E-05 · Rotación y sugerencia de compra · posterior]:::epic --> US07[US-07 · Productos más vendidos]:::story
  E05 --> US08[US-08 · Sugerencia de compra]:::story
```

> Nota: todas las historias se marcan en **morado (necesita refinamiento)**: son
> candidatas del PO con estimación preliminar y, en varios casos, preguntas
> abiertas. El Developer las lleva a INVEST/DoR en `/delivery:generate-stories`.