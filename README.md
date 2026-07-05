# Agile Delivery Team

Un **equipo ágil de entrega** potenciado por IA (subagentes de Claude Code) que
convierte el descubrimiento de un producto —lo que produjo el *Discovery Agent* en
la Unidad 1— en un **plan de entrega listo para construir**: épicas, backlog
priorizado, historias INVEST, arquitectura con ADRs y un Sprint Plan.

> El equipo **no escribe código de producción**. Planifica el *delivery* con criterio
> ágil y con **gobernanza ejecutable**: un gate verifica de forma independiente que
> el backlog cumpla INVEST + Definition of Ready antes de dejar avanzar.

## El equipo (cuatro roles)

Cada rol vive como un subagente en `.claude/agents/` y se invoca desde los comandos.

| Rol | Subagente | Pregunta de vida |
|-----|-----------|------------------|
| **Product Owner** | `product-owner` | ¿Estamos construyendo lo correcto? Descompone el MVP en épicas y ordena el backlog por valor. |
| **Developer** | `developer` | ¿Cómo lo construimos bien? Refina historias hasta INVEST y arma el sprint. |
| **Scrum Master** | `scrum-master` | ¿Qué frena al equipo? Custodia la Definition of Ready y el flujo. |
| **Architect** | `architect` | ¿Qué estructura sostiene esto en el tiempo? Decide la técnica y registra el porqué en ADRs. |

## Reglas no negociables

1. **Cero invención.** Toda épica, historia o decisión traza a algo del `inbox/`
   (salidas del Discovery Agent). Lo no respaldado se declara como *open question*,
   no como hecho.
2. **Trazabilidad.** Cada épica cita el ítem del MVP que la origina; cada historia su
   requisito/user story; cada ADR la fuerza que lo motiva.
3. **INVEST + Definition of Ready es ley.** Una historia solo está "lista" si es
   Independiente, Negociable, Valiosa, Estimable, Pequeña y Testeable, con criterios
   de aceptación, estimación y sin preguntas abiertas bloqueantes.
4. **Valor antes que solución.** Se prioriza por valor (output → outcome → impact),
   no por facilidad técnica.
5. **Aislamiento.** Cada delivery vive bajo `deliveries/<nombre>/`. Nunca se mezclan
   datos entre deliveries.
6. **Idioma:** español.

## Flujo de trabajo

```
/delivery:generate-epics   <delivery>  → PO: epics.md + backlog.json
/delivery:generate-stories <delivery>  → Developer+SM: stories.md         (pasa por el gate)
/delivery:architecture     <delivery>  → Architect: architecture.md + ADRs
/delivery:sprint-plan      <delivery>  → SM+Developer: sprint-plan.md      (pasa por el gate)
/delivery:report           <delivery>  → dashboard HTML visual
```

El insumo de todo es el `inbox/`. Si está vacío, copia ahí las salidas de tu
Discovery Agent antes de continuar.

## Estructura de un delivery

```
deliveries/<nombre>/
├── inbox/      ← entradas: salidas del Discovery Agent (solo lectura)
│   ├── mvp-canvas.md
│   ├── user-stories.md
│   ├── requisitos.md
│   ├── personas.md
│   └── evidence-map.json
└── outputs/    ← lo que produce este equipo
    ├── epics.md            (PO)
    ├── backlog.json        (PO · estructurado; lo leen el gate y el reporte)
    ├── stories.md          (Developer · refinadas — GATED por DoR/INVEST)
    ├── architecture.md     (Architect)
    ├── adr/ADR-NNNN-*.md   (Architect)
    ├── sprint-plan.md      (SM/Developer — GATED)
    ├── sprint-plan.json    (estructurado)
    └── report.html         (generado por scripts/build-report.py)
```

## El gate (gobernanza ejecutable)

El hook `PreToolUse` `.claude/hooks/dor-invest-gate.py` se dispara al escribir
`stories.md` o `sprint-plan.md`. Vuelve a leer el `backlog.json` del mismo delivery y
**bloquea** (exit 2) si alguna historia no cumple INVEST + DoR: formato Como/Quiero/Para
incompleto, sin criterios de aceptación, sin estimación válida, mayor a
`DELIVERY_MAX_POINTS` (8 por defecto), con dependencias a IDs inexistentes, con
preguntas abiertas sin resolver, o con términos vagos sin criterio que los aterrice.
No se puede evadir renombrando el archivo. Ver la configuración en
`.claude/settings.json`.

## Requisitos

- [Claude Code](https://claude.com/claude-code)
- Python 3 (para el gate y el generador de reportes)

## Uso rápido

```bash
# 1. Crea el delivery y copia ahí las salidas del Discovery Agent
mkdir -p deliveries/mi-producto/inbox
cp <salidas-discovery>/* deliveries/mi-producto/inbox/

# 2. Ejecuta el flujo desde Claude Code
/delivery:generate-epics   deliveries/mi-producto
/delivery:generate-stories deliveries/mi-producto
/delivery:architecture     deliveries/mi-producto
/delivery:sprint-plan      deliveries/mi-producto
/delivery:report           deliveries/mi-producto

# 3. Abre el dashboard
open deliveries/mi-producto/outputs/report.html
```

## Ejemplos incluidos

En `deliveries/` hay dos deliveries completos de referencia:

- **`cafestock`** — control de inventario para una cafetería pequeña (evitar quiebres
  de stock).
- **`citasalud`** — reserva de citas en línea para un centro de salud.

---

Proyecto académico · Ingeniería de Software · Universidad Politécnica Salesiana (UPS),
Unidad 2. La constitución completa del equipo está en [`CLAUDE.md`](CLAUDE.md).
