# ADR-0002 · PostgreSQL con SELECT FOR UPDATE para bloqueo atomico de franjas
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

La historia US-05 (EPIC-02) establece: "Dado que dos solicitudes de reserva llegan al sistema para la misma franja en el mismo instante, cuando la primera se confirma, entonces la segunda recibe un mensaje de conflicto y la franja queda asignada unicamente a la primera."

El requisito R-02 del inbox lo generaliza: "El sistema debe validar la disponibilidad en tiempo real e impedir que se asigne una misma franja horaria a mas de un paciente."

El mvp-canvas.md lo identifica como funcionalidad minima critica: "Validacion de disponibilidad en tiempo real: cero dobles reservas. (R-02)". El dolor que lo origina son las ~2 dobles reservas semanales por desincronizacion entre cuaderno y Excel (personas.md: M., recepcionista).

La fuerza arquitectonica es clara: la operacion de reserva requiere lectura y escritura atomicas sobre una misma fila (la franja horaria) bajo concurrencia. Sin garantias ACID, reproduciriamos exactamente el problema que ya existe con el cuaderno + Excel, pero en digital.

## Decision

Se usa **PostgreSQL 15+** como unica base de datos relacional del sistema. El bloqueo atomico de franjas se implementa con la siguiente estrategia:

1. La transaccion de reserva ejecuta `SELECT ... FOR UPDATE` sobre la fila de la franja objetivo.
2. Si la franja esta libre, la transaccion la marca como ocupada y hace `COMMIT`.
3. Si la franja ya esta ocupada (otra transaccion la tomo antes), la transaccion hace `ROLLBACK` y devuelve error de conflicto al cliente.

El nivel de aislamiento de la transaccion es `READ COMMITTED` (el predeterminado en PostgreSQL). El bloqueo explicito de fila con `FOR UPDATE` es suficiente para garantizar exclusion mutua en la reserva sin necesidad de `SERIALIZABLE`, que tiene mayor costo de contension bajo carga.

La misma base de datos almacena la cola de trabajos (tabla `jobs`) para el Modulo Notificaciones, eliminando la necesidad de un broker externo.

## Alternativas consideradas

- **MySQL / MariaDB con InnoDB** — Tambien soporta transacciones ACID y SELECT FOR UPDATE. Es una alternativa valida tecnica. Se descarta en favor de PostgreSQL por el ecosistema de herramientas (extensiones, tipos de dato JSON nativos para el campo opcional de motivo de consulta en US-15/US-16, y mayor soporte en PaaS de bajo costo con tier gratuito o economico relevante para la escala de la clinica).

- **SQLite** — Apropiado para aplicaciones de uso personal o de un solo escritorio. No es adecuado para uso concurrente en red: el modelo de bloqueo de SQLite es a nivel de base de datos completa (write lock), lo que genera cuellos de botella innecesarios y no garantiza el aislamiento requerido bajo concurrencia real de reservas simultaneas.

- **Base de datos NoSQL (MongoDB, DynamoDB)** — No proporciona transacciones ACID multi-documento de forma nativa o lo hace con limitaciones y mayor complejidad de implementacion. El bloqueo atomico de franjas es exactamente el caso de uso para el que las bases relacionales con transacciones ACID son la solucion mas directa y probada. No hay fuerza en el inbox que justifique la complejidad adicional de una base NoSQL.

- **Aislamiento SERIALIZABLE en lugar de READ COMMITTED + FOR UPDATE** — El nivel `SERIALIZABLE` de PostgreSQL ofrece garantias mas amplias pero introduce mayor contension (las transacciones pueden abortarse con errores de serializacion que requieren reintento por parte de la aplicacion). Para el patron especifico de reserva de franja (leer una fila y escribirla si esta libre), `READ COMMITTED` con `SELECT FOR UPDATE` es equivalente en efecto y mas eficiente.

## Consecuencias

**Ganamos:**
- Garantia de exclusion mutua en la reserva de franjas sin logica de reintento compleja en la aplicacion: el motor de base de datos maneja el bloqueo.
- Cola de notificaciones sin broker externo: la tabla `jobs` en la misma PostgreSQL es suficiente para el volumen de una clinica pequena (decenas de recordatorios diarios), eliminando la dependencia de Redis, RabbitMQ u otro middleware.
- Un unico motor de persistencia para mantener, operar y respaldar.
- Disponibilidad en PaaS economicos (Supabase, Railway, Render) con respaldo automatico incluido.

**Aceptamos:**
- La base de datos es un punto unico de fallo. Para la escala y el SLA del MVP (disponibilidad 24 h, R-09, sin SLA formal de alta disponibilidad), una instancia unica con respaldos automaticos es aceptable. Si la clinica crece, el primer paso de resiliencia seria agregar una replica de lectura, posible en PostgreSQL sin cambio arquitectonico.
- El esquema relacional requiere migraciones controladas al agregar funcionalidades. Esto se gestiona con una herramienta de migraciones estandar (Flyway, Alembic, o el ORM elegido).
