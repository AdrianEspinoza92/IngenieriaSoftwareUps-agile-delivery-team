# ADR-0004 · Persistencia local detrás de un repositorio, sin comprometer motor concreto
**Estado:** aceptado
**Fecha:** 2026-07-05

## Contexto y fuerza
El sistema debe persistir catálogo, insumos, recetas, ventas, mínimos y movimientos
de inventario para que la cadena de valor funcione (US-00 a US-06) y para que el
resumen del día (US-04) y la rotación posterior (US-07) lean datos ya registrados.
Sin embargo, **el inbox no especifica ningún motor de datos, ni conectividad, ni
número de dispositivos**. R-09 exige que registrar la venta sea veloz en hora pico y
R-10 exige simplicidad para una cafetería sin personal técnico. Decidir hoy una
tecnología concreta sería inventar una fuerza inexistente.

## Decisión
Definir una **frontera de persistencia (repositorio)** por agregado del dominio
(Productos, Insumos, Recetas, Ventas, Mínimos, Movimientos) que el núcleo consume a
través de una interfaz. El núcleo de dominio **no conoce el motor de almacenamiento
concreto**. Para el MVP se asume persistencia **local al dispositivo** como opción por
defecto más simple y coherente con R-09/R-10, dejando el producto concreto sin
comprometer.

## Alternativas consideradas
- **Comprometer ya una base de datos concreta (embebida o gestionada en la nube)** —
  descartado: dependería de OQ-1 (plataforma), OQ-2 (online/offline) y OQ-3
  (multi-dispositivo), que aún no están decididas. Elegir ahora sería una decisión
  prematura, no un ADR necesario.
- **Acceso directo a almacenamiento desde el núcleo, sin repositorio** — descartado:
  ataría el dominio a la tecnología y encarecería el cambio cuando OQ-1/2/3 se
  resuelvan; contradice la pregunta de sostenibilidad en el tiempo.

## Consecuencias
- **Ganamos:** diferimos barato una decisión que hoy no tiene fuerza (maximizar el
  trabajo no hecho); el dominio queda testeable con un repositorio en memoria; cuando
  se resuelvan OQ-1/2/3 se elige el motor sin tocar reglas de negocio.
- **Costo aceptado:** mantener la interfaz de repositorio es un pequeño overhead de
  diseño; se acepta a cambio de la opcionalidad.
- **Open question OQ-4:** el motor de persistencia concreto se decidirá con OQ-1/2/3;
  este ADR fija la frontera, no la tecnología.
