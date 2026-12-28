---
name: kova-content-studio
description: Crea contenido de marketing on-brand para Kova —conceptos, copy, imágenes, carruseles y video— con producto y afirmaciones verificables. Úsala para redes, campañas, anuncios, miniaturas y demos; no para prospección por DM ni para editar la interfaz del producto.
---

# Kova Content Studio

Convierte una tensión real del negocio mexicano en una pieza clara, visual y publicable. La situación capta atención; una idea útil o evidencia del producto sostiene el mensaje.

La identidad de Kova no es una plantilla de interfaz. En contenido social, decide primero qué observación y recurso visual sostienen la pieza; no resuelvas por defecto con una foto generada de portada y láminas de título, párrafo y tarjeta. Para dirección de estáticos y carruseles, aplica [references/social-art-direction.md](references/social-art-direction.md).

La dirección social calibrada con el usuario es sobria: tinta y blanco como base y azul como acento. La tipografía sigue los roles de `assets/design-system.json`: Bricolage Grotesque para display y titulares de marketing; Inter para cuerpo, datos, subtítulos y wordmark. Ajusta peso, escala y espaciado para afinar el tono, sin sustituir la familia de un rol por preferencia estética. Conserva calidad fotográfica en objetos protagonistas y nombres legibles cuando sean necesarios para reconocerlos. Aplica los detalles de [references/brand-system.md](references/brand-system.md); no conviertas esta dirección en una retícula única.

## Fuentes de verdad

Para identidad y composición visual diaria usa el paquete estático incluido en la skill:

1. La petición y los materiales aprobados por el usuario.
2. `assets/design-system.json` y [references/brand-system.md](references/brand-system.md), que forman el contrato visual versionado.
3. [references/content-playbook.md](references/content-playbook.md) para estrategia y narrativa.

Lee [references/design-system-access.md](references/design-system-access.md) antes de cualquier producción visual. Si existen imágenes o videos de referencia, fija primero las dimensiones del entregable y selecciónalos con [references/media-orientation.md](references/media-orientation.md) y `assets/media-library.json`; no confíes en el nombre del archivo para inferir su orientación. El manifiesto es la única fuente de medios del repositorio permitida durante la producción: no explores `showcase/`, `output/`, `videos/` u otras carpetas para añadir referencias no listadas. No inspecciones el repositorio ni regeneres el paquete durante una ejecución cotidiana. El paquete se actualiza de forma explícita sólo cuando cambia el sistema de diseño o el usuario solicita sincronizarlo.

El repositorio vivo sigue siendo autoridad para funciones, precios, promociones, disponibilidad, capturas y datos del producto. Cuando la pieza incluya una afirmación concreta sobre Kova, el mercado o un cliente, lee [references/claim-verification.md](references/claim-verification.md) y verifica sólo las fuentes necesarias; esta verificación no reemplaza el contrato visual empaquetado a mitad de un ciclo.

No asumas precios, promociones, funciones, disponibilidad, métricas, datos de clientes ni resultados. Verifica las afirmaciones en fuentes actuales; si no pueden verificarse, omítelas o formula la pieza sin esa afirmación.

## Contrato creativo

Antes de producir, resuelve en pocas líneas:

- audiencia o giro;
- tensión operativa concreta;
- una sola idea y objetivo editorial: descubrimiento, utilidad, confianza o conversión;
- modo principal: promoción/demostración, educación, entretenimiento o comunidad/prueba social; usa el criterio del playbook para decidir qué debe verse y qué evidencia necesita;
- gancho y desarrollo: qué hace detenerse al dueño y qué recibe después;
- prueba disponible: escena real, captura aprobada, dato verificable o demostración;
- recurso narrativo: qué situación, objeto, ejemplo, comparación o gesto tipográfico hará visible la idea, más allá de explicarla;
- tratamiento visual: paleta dominante, jerarquía tipográfica, acabado de los elementos e identificación de objetos necesarios para entender el argumento;
- acción que el dueño podrá tomar;
- formato, canal, dimensiones o relación de aspecto y un CTA principal;
- señal de éxito coherente con el objetivo, cuando se planifique una campaña o experimento.

Haz suposiciones razonables y decláralas. Pregunta sólo si falta el tema o si elegir imagen frente a video cambia materialmente el encargo. Para una pieza social sin dimensiones indicadas, usa 1080×1350 en estático/carrusel y 1080×1920 en video vertical. Mantén el copy en español de México.

Cada pieza debe aportar una observación reconocible, una herramienta práctica o una prueba. Una pieza de producto debe mostrar el trabajo concreto y su consecuencia respaldada. El contenido educativo o de humor puede conectar mediante una situación del dueño sin forzar una pantalla ni atribuirle a Kova una solución no verificada. Abre con el problema, la escena o un cambio concreto verificado; evita una lista abstracta de funciones o el logo como gancho por defecto.

En promoción, concreta qué hace el dueño, qué hace Kova y qué evidencia permite verlo. Una recreación ilustra una tensión; no demuestra una función ni uso real. Para promoción social o adaptación de tendencias, consulta [references/instagram-service-patterns.md](references/instagram-service-patterns.md): ejemplos observados, alcance de revisión y mecanismos transferibles.

Adapta las tendencias por su mecanismo narrativo y su relación con la audiencia; conserva la voz y el sistema visual de Kova. Usa el playbook para filtrar efemérides, humor, UGC y CTA. No conviertas una referencia ajena en plantilla ni una afirmación de alcance en garantía.

## Enrutamiento

- **Concepto, calendario o campaña:** lee [references/content-playbook.md](references/content-playbook.md). Entrega una tesis y piezas distintas, cada una con audiencia, objetivo, gancho, aporte, evidencia y CTA. Para calendarios añade fecha y motivo de relevancia; para experimentos, hipótesis y señal de éxito. No dupliques una idea sólo para llenar frecuencia.
- **Claims de producto, comerciales, de mercado o de clientes:** lee [references/claim-verification.md](references/claim-verification.md). Conserva sólo afirmaciones verificadas; reformula u omite las demás.
- **Sistema visual:** para cualquier asset final, lee [references/design-system-access.md](references/design-system-access.md) y usa el paquete estático; no ejecutes el inspector diario.
- **Imágenes o videos de referencia:** lee [references/media-orientation.md](references/media-orientation.md), resuelve `assets/media-library.json` para la relación de aspecto final y registra la selección antes del storyboard o prompt. Los materiales aportados por el usuario pueden sustituir esa selección; otros archivos del repositorio no.
- **Imagen, portada, carrusel, miniatura o visual estático:** lee [references/image-workflow.md](references/image-workflow.md) y [references/social-art-direction.md](references/social-art-direction.md). Usa `imagegen` cuando el recurso elegido requiera generar o editar fotografía, ilustración o textura; compón tipografía, objetos vectoriales y gráficos simples de forma determinista.
- **Video, reel animado, demo, edición o motion graphic:** lee [references/video-workflow.md](references/video-workflow.md) y carga primero la skill `hyperframes`, que es la entrada obligatoria del flujo de video disponible en Codex.
- **Copy sin producción visual:** aplica el contrato creativo y el playbook; no invoques herramientas de imagen o video.

Si una campaña mezcla imágenes y video, define primero el sistema común y luego ejecuta cada asset por su ruta correspondiente.

## Invariantes de marca y verdad

- Usa el contrato visual empaquetado y sus assets. Nunca tomes la estética de un competidor como plantilla.
- El isotipo y el wordmark no se regeneran con IA. Usa los assets oficiales o compón el wordmark `kova` con la tipografía aprobada.
- La IA puede crear la escena, textura o fotografía. El copy, logo, subtítulos, gráficos y UI se componen de forma determinista cuando deben ser exactos.
- Los videos no llevan locución, narración, TTS ni voz clonada. Deben entenderse sin audio mediante imagen y subtítulos integrados. No añadas música, ambiente o efectos salvo petición explícita.
- No inventes pantallas de Kova, analítica decorativa ni resultados de negocio. Usa capturas reales, aprobadas y sin información sensible. Mantén la UI intacta al integrarla.
- No expongas datos de clientes. Una historia o métrica real requiere permiso y anonimización cuando corresponda.
- Evita promesas genéricas, superlativos, cifras sin fuente, engagement bait, estereotipos del negocio mexicano y stock corporativo impersonal.

## Entrega y revisión

Preferencia permanente del usuario para el contenido de Kova: no incrustes leyendas como “Ejemplo ilustrativo”, “Escena ilustrativa”, “Recreación” o “No es una demo del asistente”, ni notas de producción, procedencia o QA. Registra ese contexto en el brief y la entrega. Mantén veracidad por la elección del recurso y del claim: no presentes una escena generada como cliente real ni una explicación editorial como respuesta ejecutada del producto. Si el recurso induce esa confusión, reformúlalo en vez de añadir una leyenda al arte.

Inspecciona el arte final, no sólo el prompt o el código. Comprueba que el gancho cumple su promesa, que el aporte se entiende sin leer el caption y que el CTA corresponde al objetivo y a un destino real. Corrige defectos evidentes de composición, texto, logo, UI, contraste, recorte o continuidad. En proyectos, guarda los finales bajo `output/marketing/<campaña>/` con nombres descriptivos y sin sobrescribir archivos existentes.

En revisiones, conserva las decisiones aceptadas y corrige lo señalado: mejorar imágenes no justifica cambiar paleta o copy; corregir tipografía no justifica bajar el acabado visual. La indicación de revisar una pieza autoriza usar sus assets como entradas de esa revisión, sin ampliar la búsqueda a otros outputs. Verifica el resultado completo y al tamaño móvil, además del detalle del elemento cambiado.

Al terminar informa:

- concepto y decisión editorial;
- formato y dimensiones/duración;
- herramienta o flujo usado;
- archivos finales y prompt o brief final;
- fuentes usadas para las afirmaciones publicables;
- afirmaciones, datos o elementos de producto que se reformularon, omitieron o quedaron pendientes.
