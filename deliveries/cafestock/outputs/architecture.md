# Arquitectura — CafeStock

> Rol: Architect. Pregunta de vida: *¿qué estructura sostiene esto en el tiempo?*
> Principio rector de este delivery: **lo más simple que sostenga el valor**. El
> segmento es una **cafetería pequeña sin personal técnico** (R-10) y el núcleo es
> **registrar la venta veloz en hora pico** (R-09) que **descuenta insumos por
> receta** (R-02/US-02) y **alerta antes del quiebre** (R-11/US-03). Toda decisión
> se justifica por valor y simplicidad, no por moda técnica, y traza a una fuerza
> del inbox.

## 1. Vista de componentes

La estructura es un **único artefacto (monolito modular)** con tres capas: una capa
de presentación con las pantallas del MVP, un núcleo de dominio con las capacidades
del backlog y una capa de persistencia detrás de un repositorio. Los "motores"
(descuento por receta, alertas) son módulos del núcleo, no servicios separados.

```mermaid
flowchart TB
  classDef ui fill:#134E4A,color:#fff,stroke:#0B3B38,stroke-width:1px;
  classDef core fill:#0F766E,color:#fff,stroke:#0B564F,stroke-width:1px;
  classDef data fill:#5EEAD4,color:#0E1A26,stroke:#0F766E,stroke-width:1px;

  subgraph UI["Presentación · pantallas del MVP"]
    direction LR
    PV["Pantalla de venta<br/>(US-01)"]:::ui
    PInv["Inventario<br/>(US-03, US-06)"]:::ui
    PCfg["Configuración: catálogo y mínimos<br/>(US-00, US-05)"]:::ui
    PRes["Resumen del día<br/>(US-04)"]:::ui
  end

  subgraph CORE["Núcleo de dominio · capacidades del backlog"]
    direction TB
    RV["Registro de venta<br/>(E-01 · US-01)"]:::core
    MD["Motor de descuento por receta<br/>(E-02 · US-02)"]:::core
    INV["Inventario y stock / entradas<br/>(E-02 · US-06)"]:::core
    CAT["Catálogo y recetas semilla<br/>(E-01 · US-00)"]:::core
    MIN["Mínimos por insumo<br/>(E-03 · US-05)"]:::core
    MA["Motor de alertas de stock bajo<br/>(E-03 · US-03)"]:::core
    RES["Resumen del día<br/>(E-04 · US-04)"]:::core
  end

  subgraph DATA["Persistencia · detrás de repositorio (ADR-0004)"]
    REPO["Repositorio<br/>Productos · Insumos · Recetas · Ventas · Mínimos · Movimientos"]:::data
  end

  PV --> RV
  PInv --> INV
  PInv --> MA
  PCfg --> CAT
  PCfg --> MIN
  PRes --> RES

  RV --> MD
  MD --> INV
  INV --> MA
  MIN --> MA
  CAT --> RV
  CAT --> MD

  RV --> REPO
  MD --> REPO
  INV --> REPO
  CAT --> REPO
  MIN --> REPO
  MA --> REPO
  RES --> REPO
```

## 2. Mapa componente ↔ épica/historia (trazabilidad)

| Componente | Épica | Historia(s) | Fuerza en el inbox |
|---|---|---|---|
| Catálogo y recetas semilla | E-01 | US-00 | US-01/US-02 asumen "catálogo" y "recetas estables"; R-01, R-02 |
| Registro de venta | E-01 | US-01 | R-01, R-09, R-10; riesgo #1 del canvas |
| Motor de descuento por receta | E-02 | US-02 | R-02; riesgo #2 del canvas |
| Inventario y stock / entradas | E-02 | US-06 | R-06 |
| Mínimos por insumo | E-03 | US-05 | R-03 |
| Motor de alertas de stock bajo | E-03 | US-03 | R-03, R-11; outcome del canvas |
| Resumen del día | E-04 | US-04 | R-04 |
| Repositorio (persistencia) | transversal | todas | R-10 (simplicidad); habilita US-04/US-07 sobre las ventas ya registradas |

E-05 (US-07 rotación, US-08 sugerencia de compra) queda **fuera del MVP** por decisión
del canvas; no añade componentes nuevos: reutiliza `Ventas` e `Inventario` ya
persistidos (ver open questions).

## 3. Modelo de dominio (venta → receta → insumo → stock)

Cadena central del valor, detallada en ADR-0002:

```mermaid
flowchart LR
  classDef e fill:#0F766E,color:#fff,stroke:#0B564F;
  Prod["Producto<br/>(nombre, precio, activo)"]:::e
  Rec["Receta = líneas Producto→Insumo<br/>(cantidad por unidad vendida)"]:::e
  Ins["Insumo<br/>(unidad, stock, mínimo)"]:::e
  Venta["Venta<br/>(fecha/hora)"]:::e
  LV["Línea de venta<br/>(producto, cantidad, subtotal)"]:::e

  Venta --> LV --> Prod
  Prod --> Rec --> Ins
  LV -.->|"descuenta stock vía receta"| Ins
```

## 4. Por qué esta estructura (valor y simplicidad)

- **Un solo artefacto, no distribuido (ADR-0001).** Una cafetería pequeña sin
  personal técnico (R-10) no puede operar ni mantener microservicios, colas o
  infraestructura. El valor (registrar rápido y alertar) no exige escala ni límites
  de equipos que justifiquen partir el sistema. Lo más simple sostiene mejor en el
  tiempo aquí que lo más elaborado.
- **Los "motores" son módulos, no servicios.** Descuento por receta y alertas son
  reglas de negocio pequeñas y deterministas; encapsularlas como módulos del núcleo
  con fronteras claras da testeabilidad y capacidad de cambio sin coste operativo.
- **Alerta calculada, no notificación empujada (ADR-0003).** R-11 pide proactividad,
  no un canal concreto; US-03 acota el MVP a in-app. Derivar el estado de alerta del
  propio stock vs. mínimo evita infraestructura de notificaciones que nadie pidió.
- **Persistencia detrás de un repositorio (ADR-0004).** El inbox no dice qué motor
  de datos usar; aislar la persistencia mantiene barato ese diferimiento y permite
  registrar la venta veloz (R-09) sin comprometer hoy una tecnología concreta.
- **Registrar una vez, reutilizar después.** El resumen del día (US-04) y, más tarde,
  la rotación (US-07), no capturan datos nuevos: leen las ventas ya registradas por
  US-01. La estructura evita duplicar captura y respeta "maximizar el trabajo no
  hecho".

## 5. Open questions — lo que NO se decide todavía

Se registran explícitamente porque **el inbox no las respalda**. No son ADRs
aceptados: son decisiones diferidas hasta que exista una fuerza real.

- **OQ-1 · Plataforma y factor de forma exactos (web, app móvil, tablet, escritorio).**
  El inbox pide "una sola pantalla" y "pocos toques" (US-01, R-09), pero no fija
  tecnología ni dispositivo. Se difiere hasta conocer el dispositivo real del
  mostrador. ADR-0001 fija el *estilo* (monolito), no la plataforma.
- **OQ-2 · Operación online vs. offline.** El escenario "hora pico" (R-09) sugiere
  que un corte de red no debería frenar la venta, pero ninguna entrevista habla de
  conectividad. No se decide hasta validarlo con la cafetería.
- **OQ-3 · Uno vs. varios dispositivos simultáneos.** Hay tres roles (empleado,
  encargado, dueño), pero el inbox no confirma si operan a la vez en dispositivos
  distintos. La concurrencia y la sincronización quedan sin decidir.
- **OQ-4 · Motor de persistencia concreto.** ADR-0004 fija que hay un repositorio;
  el producto concreto (archivo local, base embebida, base gestionada) depende de
  OQ-1/OQ-2/OQ-3 y no se compromete aún.
- **OQ-5 · Editor de recetas en la app.** US-02 documenta las recetas como **datos
  semilla** administrados por el encargado, no como editor visual en el MVP. Un
  editor completo es incremento posterior, no decisión de arquitectura de hoy.
- **OQ-6 · Método de "consumo estimado" de la sugerencia de compra (R-08/US-08).**
  El inbox no describe el cálculo; US-08 se acotó a `mínimo − stock`. La proyección
  de consumo queda fuera y requiere descubrimiento antes de estructurarse.
- **OQ-7 · Conciliación de pagos efectivo/transferencia (R-07).** Marcada fuera de
  alcance en el canvas; no se modela ahora.