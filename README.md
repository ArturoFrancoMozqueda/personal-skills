# Personal Skills

Skills de Arturo Franco Mozqueda para trabajar con Codex en KOVA, su portafolio y AL DESTINO. Cada carpeta contiene un `SKILL.md` y los recursos que usa el flujo de trabajo.

## KOVA

| Skill | Cuándo usarla |
| --- | --- |
| [`kova-content-studio`](skills/kova/kova-content-studio/SKILL.md) | Crear campañas, copy, carruseles y videos con la identidad de KOVA y afirmaciones verificadas. |
| [`kova-instagram-outreach`](skills/kova/kova-instagram-outreach/SKILL.md) | Calificar negocios, preparar mensajes y dar seguimiento a la prospección por Instagram. |
| [`kova-web-demos`](skills/kova/kova-web-demos/SKILL.md) | Diseñar, implementar y revisar demos web para negocios, con recorridos de catálogo, compra, reserva o cotización. |

## Portafolio

| Skill | Cuándo usarla |
| --- | --- |
| [`senior-data-portfolio`](skills/portafolio/senior-data-portfolio/SKILL.md) | Diseñar o revisar un portafolio de ingeniería de datos que explique decisiones, aporte evidencia y tenga una identidad visual propia. |

## AL DESTINO

| Skill | Cuándo usarla |
| --- | --- |
| [`al-destino-edicion`](skills/al-destino/al-destino-edicion/SKILL.md) | Seleccionar historias, decidir formatos y coordinar el montaje. |
| [`al-destino-edicion-horizontal`](skills/al-destino/al-destino-edicion-horizontal/SKILL.md) | Estructurar y editar episodios y reseñas para YouTube. |
| [`al-destino-edicion-vertical`](skills/al-destino/al-destino-edicion-vertical/SKILL.md) | Montar Reels, TikToks y Shorts con historias propias y lectura móvil. |

## Instalar en Codex

Clona el repositorio y copia la carpeta completa de cada skill que quieras usar a `.agents/skills/` del proyecto de destino. Para una instalación disponible en tus proyectos de Codex, usa `~/.codex/skills/`. Si ya tienes una copia instalada, compara ambas antes de actualizarla.

Instala las tres skills de AL DESTINO juntas, como carpetas hermanas. Horizontal y vertical comparten instrucciones y referencias con la base.

Una vez instalada, puedes invocar una skill por su nombre, por ejemplo `$kova-web-demos`.

## Recursos de cada proyecto

- **KOVA Content Studio** incluye los tokens visuales y el isotipo. Para verificar funciones o usar medios de producto, indica dónde está disponible el proyecto KOVA. El flujo de video usa la skill HyperFrames.
- **KOVA Instagram Outreach** usa la hoja autorizada de la campaña e Instagram. Proporciona el enlace de la hoja al usar la skill. Enviar mensajes requiere autorización para el lote correspondiente.
- **AL DESTINO** incluye las instrucciones y una plantilla de montaje. Si vas a retomar un episodio, abre el proyecto y el material original para recuperar su contexto, marca y paquete gráfico. El flujo admite Clipo o CapCut según el encargo.

## Agregar una skill

Crea `skills/<proyecto>/<nombre-de-la-skill>/SKILL.md`. El campo `name` debe coincidir con el nombre de la carpeta. Si hacen falta, coloca instrucciones de consulta en `references/`, recursos reutilizables en `assets/`, utilidades en `scripts/` y metadatos de interfaz en `agents/`. Agrega al catálogo un enlace y una línea sobre cuándo usarla.
