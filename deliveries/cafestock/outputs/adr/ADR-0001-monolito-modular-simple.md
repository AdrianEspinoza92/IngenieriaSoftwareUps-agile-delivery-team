# ADR-0001 · Aplicación monolítica modular simple (un único artefacto)
**Estado:** aceptado
**Fecha:** 2026-07-05

## Contexto y fuerza
El segmento es una **cafetería pequeña sin personal técnico** (R-10, "solución fácil
de usar, apta para una cafetería pequeña sin personal técnico"). El núcleo de valor
es una cadena corta y determinista: registrar la venta veloz (R-09, US-01) →
descontar insumos por receta (US-02) → alertar antes del quiebre (US-03). El riesgo
#1 del canvas es que el empleado no registre en hora pico; la fricción operativa es
el enemigo. No hay ninguna fuerza en el inbox que hable de escala, múltiples equipos
de desarrollo, alto volumen o límites de disponibilidad que empujen a distribuir el
sistema.

## Decisión
Construir CafeStock como un **único artefacto desplegable (monolito modular)** con
tres capas: presentación (pantallas del MVP), núcleo de dominio (capacidades del
backlog como módulos con fronteras claras: registro de venta, descuento por receta,
inventario, mínimos, alertas, resumen) y persistencia detrás de un repositorio
(ADR-0004). Los "motores" (descuento, alertas) son **módulos internos**, no
servicios independientes.

## Alternativas consideradas
- **Microservicios / sistema distribuido** — descartado: ninguna fuerza lo exige;
  impone operación e infraestructura que una cafetería sin personal técnico (R-10)
  no puede sostener. Sobre-ingeniería.
- **Monolito "gran bola de lodo" sin módulos** — descartado: abarataría hoy pero
  erosiona la testeabilidad de las reglas de negocio (descuento, alertas) y la
  capacidad de cambio en el tiempo, que es la pregunta que este rol debe proteger.

## Consecuencias
- **Ganamos:** simplicidad de despliegue y operación acorde a R-10; menor superficie
  de fallo en hora pico (R-09); módulos con fronteras claras que mantienen
  testeables las reglas de negocio.
- **Costo aceptado:** si en el futuro apareciera una fuerza de escala real, habría que
  refactorizar fronteras de módulo hacia servicios; se asume conscientemente porque
  hoy no existe esa fuerza (maximizar el trabajo no hecho).
- La **plataforma y el factor de forma concretos** quedan abiertos (OQ-1): este ADR
  fija el *estilo*, no la tecnología ni el dispositivo.