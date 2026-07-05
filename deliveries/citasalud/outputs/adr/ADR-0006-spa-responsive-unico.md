# ADR-0006 · SPA responsive unico para los tres roles (paciente, medico, recepcionista)
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

El requisito R-08 del inbox establece: "El sistema debe ser accesible desde dispositivos moviles (celular), tanto para la medico como para los pacientes." Origen: doctora.md (Dra. S.), paciente.md (J.).

El requisito R-09 agrega: "El sistema debe estar disponible fuera del horario de atencion de la clinica (minimo: las 24 horas del dia para la consulta de disponibilidad y el agendamiento)."

La historia US-04 (EPIC-01) concreta: "Dado un paciente que abre el sistema en un telefono con pantalla de 360 px de ancho, cuando navega por las pantallas de disponibilidad y reserva, entonces todos los elementos de interfaz son visibles y operables sin desplazamiento horizontal."

La historia US-11 (EPIC-04) lo repite para la medico: "Dado que la medico accede a su agenda desde un celular con pantalla de 360 px, cuando navega por la lista de citas, entonces todos los elementos son legibles y operables sin desplazamiento horizontal."

La fuerza que obliga a decidir el tipo de frontend es la combinacion de: (a) acceso desde celular como caso de uso primario para dos de los tres roles, (b) requisito de disponibilidad 24 h sin instalacion de app nativa, y (c) la restriccion del mvp-canvas.md de "valor rapido, costos bajos".

## Decision

Se desarrolla una **Single Page Application (SPA) responsive unica** que sirve a los tres roles (paciente, medico, recepcionista) desde el mismo despliegue web.

La SPA se sirve como HTML/CSS/JS estatico desde el mismo servidor del monolito (o desde un CDN si el PaaS lo facilita). El routing en el cliente diferencia las vistas por rol segun el tipo de autenticacion completada. No hay tres aplicaciones separadas ni tres despliegues; hay un unico bundle con vistas condicionadas al rol.

El diseño es **mobile-first**: las pantallas se disenan primero para 360 px de ancho (el minimo especificado en US-04 y US-11) y se adaptan a pantallas mas amplias con CSS responsive (media queries o utilidades de un framework CSS).

No se desarrolla una aplicacion nativa (iOS/Android). El acceso desde celular se hace desde el navegador web del telefono, que es el canal natural para J. (paciente que usa WhatsApp y el navegador de su telefono) y para la Dra. S. (que necesita ver la agenda "desde cualquier dispositivo").

## Alternativas consideradas

- **SSR (Server-Side Rendering, por ejemplo con Next.js o similar)** — El servidor genera HTML completo en cada peticion. Ventajas en SEO y en tiempo de primera carga. Para citasalud, el SEO no es una fuerza (el sistema no es un sitio publico indexable; el acceso es por URL directa compartida con los pacientes). El tiempo de primera carga con SSR es ligeramente mejor que SPA, pero la diferencia no es significativa para la escala y los dispositivos del contexto. Ademas, SSR introduce complejidad en la gestion del estado de sesion del lado del servidor que la SPA evita con JWT en el cliente. Se descarta.

- **MPA (Multi-Page Application) con HTML renderizado en servidor** — Cada accion del usuario genera una peticion al servidor que devuelve una pagina HTML completa. Simple de implementar con cualquier framework web (Django, Rails, Express + templates). El problema con este enfoque es la experiencia de usuario en US-12 y US-06: la actualizacion en tiempo real sin recarga de pagina requiere JavaScript en el cliente de todas formas; con MPA habria que mezclar HTML renderizado en servidor con JavaScript reactivo, lo que resulta en mayor complejidad que una SPA pura. Se descarta.

- **Aplicacion nativa (iOS / Android)** — Mejor experiencia de usuario en celular y acceso a notificaciones push nativas. Requiere mantener dos bases de codigo (iOS + Android) o un framework cross-platform adicional (React Native, Flutter). Implica publicacion en las tiendas de aplicaciones, proceso de revision y actualizaciones de version. Costo de desarrollo y mantenimiento desproporcionado para una clinica pequeña. El mvp-canvas.md no menciona app nativa; los requisitos hablan de "accesible desde celular", que una web responsive satisface. Descartado.

- **Tres SPAs separadas (una por rol)** — Tres despliegues independientes, tres proyectos de frontend. Aumenta el trabajo de desarrollo y mantenimiento sin beneficio claro: el codigo de componentes comunes (autenticacion, disponibilidad, layout) se duplicaria. Descartado.

## Consecuencias

**Ganamos:**
- Un unico despliegue web que funciona en celular sin instalacion. Satisface R-08 y R-09 para los tres roles.
- El paciente accede desde el enlace que recibe en WhatsApp al confirmar su reserva: la SPA carga en el navegador de su celular sin pasos adicionales.
- El Endpoint SSE (ADR-0004) se integra naturalmente en la SPA: la API `EventSource` es nativa en todos los navegadores modernos de celular.
- Un unico repositorio de frontend, un unico pipeline de CI, un unico despliegue.

**Aceptamos:**
- La primera carga de una SPA descarga el bundle JavaScript completo antes de renderizar. Para conexiones lentas de celular, esto puede introducir latencia en la primera visita. Se mitiga con code splitting (dividir el bundle por rol/ruta para que solo se descargue el codigo necesario) y con compresion gzip/brotli en el servidor.
- La SPA requiere JavaScript habilitado en el navegador. Para el perfil de usuarios del inbox (J. de 58 anos con celular y WhatsApp activo; Dra. S. con celular), JavaScript habilitado es el caso base de cualquier navegador moderno. No hay evidencia en el inbox de usuarios que deshabiliten JavaScript.
