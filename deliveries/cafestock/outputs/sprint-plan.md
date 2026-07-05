# Sprint 1 — Que cada venta registrada en segundos deje el inventario fiel al consumo real y con mínimos definidos, listo para alertar antes del quiebre

**Capacidad:** 20 pts · **Comprometido:** 20 pts

| Historia | Pts | Épica | Prioridad |
|----------|-----|-------|-----------|
| US-00    | 5   | E-01  | 1         |
| US-01    | 5   | E-01  | 2         |
| US-02    | 5   | E-02  | 3         |
| US-05    | 2   | E-03  | 4         |
| US-06    | 3   | E-02  | 6         |

## Por qué estas historias (foco del sprint)

El sprint construye la cadena de valor del MVP hasta dejar el inventario como
verdad utilizable: **catálogo semilla (US-00) → registro rápido de venta (US-01) →
descuento automático de insumos por receta (US-02) → mínimos por insumo (US-05) →
reposición por entradas (US-06)**. Al cierre del sprint, cada venta descuenta stock
solo y existen los umbrales que gobernarán la alerta; queda todo listo para
encender la alerta proactiva en el siguiente sprint.

## Qué quedó fuera del Sprint 1 y por qué

- **US-03 · Alerta in-app de stock bajo (5 pts, prioridad 5).** Es el outcome que
  mueve la métrica de quiebres, pero sus dependencias (US-02 y US-05) ya suman con
  el resto 17 pts; incluir US-03 llevaría el compromiso a **22 pts (> 20)**. Se deja
  fuera para no sobre-comprometer el sprint. Es la **primera candidata del Sprint 2**
  (sus dependencias quedan entregadas en este sprint).
- **US-06 se prioriza sobre US-04:** con 17 pts acumulados solo cabía una historia de
  ≤ 3 pts; se eligió US-06 (prioridad 6) por delante de US-04 (prioridad 7), respetando
  el orden de prioridad, y completa la capacidad exacta (20 pts).
- **US-04 · Resumen de ventas del día (3 pts, prioridad 7).** Sin capacidad restante
  (0 pts). Valiosa para el cierre, pero no toca la métrica de quiebres; va al Sprint 2.
- **US-07 y US-08 (E-05, posteriores al MVP).** Marcadas fuera de alcance del MVP en
  el canvas y sin capacidad disponible. No entran.
