# ADR-0002 · Modelo de dominio venta → receta → insumo → stock
**Estado:** aceptado
**Fecha:** 2026-07-05

## Contexto y fuerza
US-02 (R-02) exige que al registrar una venta "se descuenten automáticamente los
insumos principales de ese producto según su receta". US-01 (R-09) exige registrar
la venta en pocos toques y en una sola operación, incluso con varios productos en
una atención. El riesgo #2 del canvas asume que "las recetas son lo bastante
estables". Debe existir una estructura de datos que conecte lo que se vende con lo
que se consume, sin que el empleado anote salidas a mano.

## Decisión
Adoptar el siguiente modelo de dominio como columna vertebral:
- **Producto** (nombre, precio, activo).
- **Insumo** (unidad de medida, stock actual, mínimo).
- **Receta**: conjunto de líneas Producto→Insumo con la cantidad consumida por
  unidad vendida. Un producto **puede no tener receta**: entonces se trata como
  unidad simple y el sistema no falla (US-02, criterio 2).
- **Venta** (fecha/hora) compuesta por **líneas de venta** (producto, cantidad,
  subtotal). Una venta se confirma como **una sola operación atómica** que abarca
  todas las líneas marcadas en la atención (US-01, criterio 3).
- Al confirmar la venta, el **motor de descuento por receta** resta del stock de cada
  insumo la cantidad de receta × cantidad vendida. Las **entradas de inventario**
  (US-06) suman al stock. El stock del insumo es el resultado neto de estos
  movimientos.

## Alternativas consideradas
- **Descontar por producto sin receta (stock de productos terminados)** — descartado:
  no refleja el consumo real de insumos (leche, café) que es lo que se agota y
  dispara los quiebres (R-02, pain `consumo-insumos-no-rastreado`).
- **Editor de recetas en la app desde el MVP** — descartado por ahora: US-02 documenta
  las recetas como **datos semilla** administrados por el encargado (US-00); un editor
  visual es incremento posterior (OQ-5), no dato imprescindible del núcleo.
- **Confirmar cada producto como venta independiente** — descartado: rompería la
  atomicidad de "varios productos en una misma atención" (US-01) y añadiría toques
  en contra de R-09.

## Consecuencias
- **Ganamos:** el inventario se vuelve verdad utilizable para alertar (E-02→E-03); el
  resumen del día (US-04) y la rotación posterior (US-07) leen las mismas ventas sin
  captura adicional.
- **Costo aceptado:** la calidad de las alertas depende de que las recetas semilla
  sean correctas (riesgo #2 del canvas, a validar en experimentos); el modelo lo
  hace explícito en lugar de esconderlo.
- El caso "producto sin receta" queda soportado por diseño, no como excepción.