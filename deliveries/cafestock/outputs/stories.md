# Historias refinadas (INVEST + DoR) — CafeStock

Historias llevadas a Definition of Ready por el Developer. Todas tienen criterios de
aceptación verificables en Gherkin, estimación en puntos y **cero preguntas abiertas
bloqueantes**. Las decisiones de alcance tomadas para cerrar las preguntas abiertas
quedan registradas como criterios de aceptación (negociables), no como hechos de
producto inventados.

Orden por valor (cadena del MVP): habilitar datos base → registrar venta →
descontar insumos → alertar antes del quiebre → cierre del día → incrementos
posteriores.

> **Decisiones de refinamiento (trazadas al inbox):**
> - **Catálogo y recetas semilla (US-00):** el inbox asume "un producto del
>   catálogo" (US-01) y recetas "lo bastante estables" (riesgo #2 del canvas / US-02)
>   sin describir su gestión. Se resuelve creando **US-00**, una historia entregable
>   de administración del catálogo semilla (productos, insumos, recetas) a cargo del
>   **encargado de compras**, como precondición del núcleo. No se inventa producto:
>   se hace explícito el dato que el resto ya asumía.
> - **Canal de alerta (US-03):** R-11 exige alerta proactiva pero no fija canal. Se
>   acota el MVP a **alerta solo in-app** (sin push/WhatsApp); la proactividad se
>   cumple con indicador visible al abrir la app y destacado en el listado.
> - **US-07 y US-08 (posterior al MVP):** el canvas las marca fuera de alcance. Se
>   confirman como **incrementos posteriores** con alcance acotado y ready, no se
>   descartan.
> - **"Consumo estimado" de US-08:** el inbox no describe el método de cálculo
>   (requiere descubrimiento). En vez de bloquear, se **acota US-08** a una regla
>   simple y trazable a datos existentes: cantidad sugerida = mínimo − stock actual.
>   La proyección de consumo queda fuera de esta entrega como decisión de alcance.

---

### US-00 · Administrar el catálogo semilla de productos, insumos y recetas · épica E-01 · 5 pts
**Como** encargado de compras, **quiero** administrar el catálogo semilla de productos e insumos (alta, edición y baja) que usa toda la aplicación, **para** que las ventas y los descuentos operen sobre datos existentes desde el primer día.

Criterios de aceptación (Gherkin):
- Dado que soy encargado de compras, cuando doy de alta un producto con nombre y precio, entonces queda disponible para marcarse en la pantalla de venta.
- Dado que soy encargado de compras, cuando doy de alta un insumo con unidad de medida y stock inicial, entonces queda disponible para asociarse a recetas y a mínimos.
- Dado un producto o insumo existente, cuando edito o desactivo su registro, entonces el cambio se refleja en las pantallas que lo usan sin romper ventas ya registradas.

Origen: US-01, US-02 (supuestos "catálogo" y "recetas estables"); R-01, R-02.

---

### US-01 · Registro rápido de venta · épica E-01 · 5 pts
**Como** empleado de ventas, **quiero** marcar los productos vendidos en pocos toques desde una sola pantalla, **para** registrar la venta sin frenar la atención en hora pico.

Criterios de aceptación (Gherkin):
- Dado un producto del catálogo (US-00), cuando lo marco como vendido, entonces la venta queda registrada con fecha y hora y solo requiere seleccionar el producto (sin formularios adicionales).
- Dado que estoy atendiendo, cuando registro una venta, entonces no necesito cambiar de pantalla: el flujo se completa dentro de la pantalla de venta.
- Dado que marco varios productos en una misma atención, cuando confirmo, entonces todos quedan registrados en una sola operación de venta.

Origen: US-01; R-01, R-09, R-10.

---

### US-02 · Descuento automático de insumos por receta · épica E-02 · 5 pts
**Como** encargado de compras, **quiero** que al registrar una venta se descuenten automáticamente los insumos principales de ese producto según su receta semilla, **para** que el inventario refleje el consumo real sin anotar salidas a mano.

Criterios de aceptación (Gherkin):
- Dado un producto con receta de insumos precargada (p. ej. capuchino → leche, café), cuando se registra su venta, entonces el stock de cada insumo de la receta disminuye en la cantidad definida por la receta.
- Dado un producto sin receta asociada, cuando se vende, entonces se descuenta como unidad simple (p. ej. un pan) y el sistema no falla.
- Dado que las recetas se administran como datos semilla por el encargado de compras (precondición documentada, no editor en el MVP), cuando cambia una receta en la fuente de datos, entonces las ventas posteriores aplican la nueva receta.

Origen: US-02; R-02.

---

### US-05 · Definir mínimos por insumo · épica E-03 · 2 pts
**Como** encargado de compras, **quiero** definir un mínimo de stock por insumo, **para** que las alertas se disparen a tiempo según mi experiencia del negocio.

Criterios de aceptación (Gherkin):
- Dado un insumo del catálogo (US-00), cuando configuro su mínimo con un valor numérico, entonces el sistema guarda ese umbral y lo usa como referencia para las alertas (US-03).
- Dado un insumo sin mínimo configurado, cuando reviso su ficha, entonces se muestra como "sin mínimo" y no genera alertas de stock bajo.

Origen: US-05; R-03.

---

### US-03 · Alerta in-app de stock bajo · épica E-03 · 5 pts
**Como** empleado de ventas, **quiero** recibir dentro de la app una alerta cuando un insumo baja de su mínimo, **para** no enterarme cuando ya se acabó.

Criterios de aceptación (Gherkin):
- Dado un insumo con mínimo configurado (US-05), cuando su stock cae por debajo del mínimo, entonces el sistema muestra una alerta in-app visible sin que yo tenga que revisar perchas o refrigeradora.
- Dado un insumo en alerta, cuando consulto el listado de inventario, entonces aparece destacado como "bajo stock".
- Dado que en el MVP el canal de alerta es solo in-app (decisión de alcance: sin push ni WhatsApp), cuando abro la app, entonces veo el conteo o indicador de insumos en alerta de forma proactiva.

Origen: US-03; R-03, R-11.

---

### US-06 · Registrar entradas de inventario · épica E-02 · 3 pts
**Como** encargado de compras, **quiero** registrar las entradas de inventario (compras recibidas), **para** que el stock se reponga y las alertas vuelvan a su estado normal.

Criterios de aceptación (Gherkin):
- Dado un insumo, cuando registro una entrada por una cantidad, entonces su stock aumenta en esa cantidad.
- Dado un insumo que estaba en alerta, cuando registro una entrada que lleva su stock por encima del mínimo, entonces deja de estar marcado como "bajo stock".

Origen: US-06; R-06.

---

### US-04 · Resumen de ventas del día · épica E-04 · 3 pts
**Como** dueño de cafetería, **quiero** ver el resumen de ventas del día, **para** cuadrar el cierre sin reconstruir todo de memoria.

Criterios de aceptación (Gherkin):
- Dado el cierre del día, cuando abro el resumen, entonces veo el total vendido del día.
- Dado el resumen del día, cuando lo consulto, entonces veo el detalle por producto (cantidad y subtotal) de las ventas registradas ese día.

Origen: US-04; R-04.

---

### US-07 · Productos más vendidos (rotación) · épica E-05 · 3 pts · posterior al MVP
**Como** dueño de cafetería, **quiero** ver los productos más vendidos por día y por semana, **para** decidir mejor qué preparar y comprar.

Criterios de aceptación (Gherkin):
- Dado un rango de fechas, cuando consulto el reporte de rotación, entonces veo los productos ordenados de mayor a menor por cantidad vendida en ese rango.
- Dado que esta historia es un incremento posterior al MVP (decisión de alcance del canvas), cuando se planifique, entonces reutiliza las ventas ya registradas por US-01 sin requerir captura de datos adicional.

Origen: US-07; R-05.

---

### US-08 · Sugerencia de compra (reponer hasta el mínimo) · épica E-05 · 5 pts · posterior al MVP
**Como** encargado de compras, **quiero** ver una sugerencia de qué comprar calculada como la cantidad que falta para volver al mínimo de cada insumo bajo stock, **para** evitar compras de emergencia y sobrecompra.

Criterios de aceptación (Gherkin):
- Dado el estado de inventario, cuando abro la sugerencia de compra, entonces veo la lista de insumos cuyo stock está por debajo de su mínimo.
- Dado un insumo bajo su mínimo, cuando reviso la sugerencia, entonces la cantidad sugerida es (mínimo − stock actual) según la regla simple acordada para el MVP.
- Dado que esta historia es un incremento posterior al MVP y que el "consumo estimado" del requisito R-08 queda fuera de esta entrega (decisión de alcance documentada), cuando se calcula la sugerencia, entonces se usa únicamente stock y mínimos, sin proyección de consumo.

Origen: US-08; R-08.