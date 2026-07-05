# ADR-0003 · Alertas de stock bajo in-app, calculadas del estado (sin canal externo)
**Estado:** aceptado
**Fecha:** 2026-07-05

## Contexto y fuerza
R-11 (no funcional) exige que las alertas de stock bajo sean **proactivas**, "no
depender de que alguien mire perchas/refrigeradora". US-03 refina la fuerza y **acota
el MVP a alerta solo in-app** (sin push ni WhatsApp), con proactividad cumplida por
un indicador visible al abrir la app y por el destacado en el listado de inventario.
El pain de origen es `dependencia-memoria-avisos`: hoy los avisos son verbales o por
WhatsApp y si nadie se da cuenta, el producto se acaba. La alerta es el **outcome que
mueve la métrica de éxito** (quiebres por semana).

## Decisión
El **motor de alertas** no mantiene un estado de alerta persistido aparte ni empuja
notificaciones: **deriva la condición "bajo stock" comparando el stock actual del
insumo con su mínimo** (US-05) cada vez que se consulta o se abre la app. Un insumo
sin mínimo configurado **no** genera alerta (US-05, criterio 2). La proactividad se
resuelve en la presentación: indicador/conteo de insumos en alerta al abrir la app y
destacado del insumo en el listado de inventario.

## Alternativas consideradas
- **Notificaciones push / WhatsApp / correo** — descartado en el MVP: US-03 lo excluye
  explícitamente; añadiría integraciones y configuración impropias de R-10 y no
  pedidas.
- **Estado de alerta persistido con eventos** (marcar/limpiar alerta como registro) —
  descartado: introduce sincronización y posibilidad de inconsistencia (alerta que no
  refleja el stock real) sin valor añadido; derivar del estado es más simple y siempre
  consistente. La reposición (US-06) "apaga" la alerta sola al superar el mínimo.

## Consecuencias
- **Ganamos:** cero infraestructura de mensajería; la alerta nunca queda desfasada del
  stock; encaja con R-10 y con el alcance in-app de US-03.
- **Costo aceptado:** la proactividad depende de que el usuario **abra la app**; es
  suficiente para el MVP según US-03, pero si la validación mostrara que no basta,
  un canal externo (push) sería un ADR posterior que reemplace la parte de canal.
- El umbral es responsabilidad de US-05; este ADR solo consume ese dato.