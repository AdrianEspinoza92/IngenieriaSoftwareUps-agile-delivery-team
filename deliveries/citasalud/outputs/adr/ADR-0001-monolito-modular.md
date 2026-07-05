# ADR-0001 · Monolito modular en lugar de microservicios
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

El mvp-canvas.md define el contexto de escala con precision: "clínica pequeña: ~1 médico, ~1 recepcionista, base de pacientes moderada. No es un sistema de salud pública; no necesita escalar a miles de usuarios concurrentes. Prioridad: valor rápido, costos bajos, tecnología que el equipo pueda mantener."

La fuerza concreta que obliga a decidir es la tension entre dos posibles organizaciones del sistema:

- Desplegar cada capacidad (agendamiento, notificaciones, webhook, agenda de la medico) como un servicio independiente con su propia base de datos y red de comunicacion.
- Desplegar todas las capacidades como modulos dentro de un unico proceso con una unica base de datos.

Esta decision afecta directamente el costo operativo, la complejidad de despliegue y la facilidad de mantener el sistema en el tiempo, que son restricciones declaradas en el inbox (mvp-canvas.md: "costos bajos, tecnologia que el equipo pueda mantener").

## Decision

Se adopta un **monolito modular**: un unico proceso desplegable que organiza internamente el codigo en modulos con fronteras claras (Agendamiento, Integridad, Notificaciones, Webhook, Auth, SSE), pero que comparte proceso, base de datos y ciclo de despliegue.

Los modulos se comunican por llamada directa de funcion dentro del mismo proceso, no por red. La base de datos es unica y compartida, lo que permite transacciones ACID que cruzan modulos (critico para el bloqueo atomico de US-05).

## Alternativas consideradas

- **Microservicios independientes por capacidad** — Cada modulo es un servicio propio con su BD y su despliegue. Aporta escalabilidad independiente y aislamiento de fallos, pero introduce una red de comunicacion entre servicios, multiple bases de datos a mantener, complejidad de orquestacion (Kubernetes o equivalente) y un costo operativo y cognitivo que no esta justificado por ninguna fuerza del inbox. Para una clinica con un medico y una recepcionista, el problema de escala no existe; el problema es el costo y la velocidad de entrega.

- **Monolito sin estructura interna (big ball of mud)** — Un unico proceso sin separacion de responsabilidades por modulos. Mas rapido de arrancar pero imposible de mantener a medida que el sistema crece. Se descarta porque la presencia de EPIC-05 (segunda fase) y las preguntas abiertas OQ-04 indican que el sistema va a crecer; la modularidad interna protege esa evolucion sin pagar el precio de los microservicios.

## Consecuencias

**Ganamos:**
- Despliegue en un PaaS de bajo costo (Railway, Render, Fly.io) sin orquestador. Costo mensual estimado compatible con la escala de una clinica pequeña.
- Transacciones ACID entre modulos sin distribucion: el bloqueo atomico de franjas (US-05, EPIC-02) se implementa como una transaccion de base de datos simple, sin sagas ni patrones de compensacion.
- Ciclo de desarrollo mas corto: una sola base de codigo, un solo pipeline de CI, un solo entorno de staging.
- Latencia interna cero: las llamadas entre modulos son llamadas de funcion, no peticiones HTTP.

**Aceptamos:**
- Si en el futuro el volumen de notificaciones WhatsApp crece significativamente, el Modulo Notificaciones puede ser el primero en extraerse como servicio independiente. El diseno modular facilita esa extraccion sin reescritura total.
- El monolito no puede escalarse por componente: si el trafico crece, se escala el proceso completo. Para la escala actual esto no es un problema; si en el futuro la clinica crece a multiples medicos con alta concurrencia, habria que reevaluar (open question fuera del MVP).
