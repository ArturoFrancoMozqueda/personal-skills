# Flujo de video

Carga primero el paquete estático indicado en [design-system-access.md](design-system-access.md), incluidos sus tokens de movimiento y assets. Fija después la relación de aspecto del master y resuelve `../assets/media-library.json` con [media-orientation.md](media-orientation.md) antes del storyboard. Registra el pool y las rutas seleccionadas en el brief. Para cualquier video, animación o motion graphic, carga después la skill `hyperframes` y deja que enrute el trabajo. HyperFrames es el flujo de creación y render disponible en Codex; `imagegen` sólo produce imágenes de apoyo cuando hacen falta.

La selección del manifiesto prevalece sobre la captura o búsqueda automática de medios de otros flujos. No permitas que HyperFrames añada archivos del sitio, `showcase/`, outputs anteriores o el proyecto actual si no están listados o aportados por el usuario. Resuelve `product_ui` por separado sólo cuando el storyboard justifique una demostración concreta; nunca lo uses como fallback creativo.

## Rutas frecuentes para Kova

- `product-launch-video`: showcase de Kova, el sitio o un flujo del producto.
- `general-video`: reel narrativo, campaña social o composición personalizada.
- `motion-graphics`: unidad corta, sin narración y normalmente menor de 10 s.
- `talking-head-recut`: footage existente usado visualmente, con su voz eliminada y overlays diseñados.

Sigue la ruta que determine `hyperframes`; esta lista no reemplaza sus contratos.

Si el material fuente contiene una persona hablando, la eliminación de su audio forma parte del encargo. No uses `embedded-captions` como ruta final cuando conservaría la voz; usa la ruta de edición que permita mutear o retirar el audio y mantener los subtítulos integrados.

## Política permanente de voz y audio

- No generes ni añadas locución, narración, TTS, doblaje o voz clonada.
- No propongas voz durante entrevistas de intención ni durante el media opportunity pass, aunque otro flujo la recomiende.
- El entregable predeterminado no lleva música, ambiente ni efectos. Añádelos sólo cuando el usuario los pida explícitamente; esa autorización no incluye voz.
- El video debe funcionar completamente en silencio. La secuencia visual y los subtítulos cargan toda la historia.
- Si una ruta presupone narración, conserva su estructura narrativa pero conviértela en beats visuales y subtítulos; no generes un archivo de voz temporal.

Esta política prevalece sobre sugerencias opcionales de audio de otras skills del flujo.

## Subtítulos como narrativa

- Integra los subtítulos dentro del video final; no entregues únicamente un `.srt` o `.vtt`.
- Escribe para lectura móvil: fragmentos breves, una idea por beat y máximo dos líneas visibles.
- Sincroniza cada bloque con la acción o evidencia que explica; evita subtítulos que anticipen una pantalla todavía invisible.
- Conserva español de México, acentos, puntuación y términos exactos del producto.
- Usa la tipografía, contraste y zonas seguras del paquete de Kova. No tapes controles, cifras ni rostros.
- Entrega un archivo lateral de subtítulos sólo si el usuario lo solicita.

## Brief adicional de Kova

Además del brief del flujo de video, registra:

- giro, tensión y decisión del dueño;
- evidencia real de producto disponible;
- una sola promesa;
- frase exacta de cierre y CTA;
- formato y duración;
- selección de fuentes con dimensiones y tratamiento `contain`, `cover` o `inset`;
- elementos que requieren verificación antes del render final.

Para una pieza social sin especificación: vertical 1080×1920, 20–40 s. Para una minihistoria: 45–75 s. Para búsqueda o educación: horizontal 1920×1080, 3–7 min. Son defaults, no límites.

## Gramática narrativa y visual

Elige el modo principal del [content-playbook.md](content-playbook.md). Para una demo: escena o tarea → acción real en Kova → consecuencia verificable → siguiente paso proporcional. Introduce pronto la acción que demuestra el argumento. Para educación: pregunta → criterio → ejemplo → decisión. Para entretenimiento: situación → giro; no añadas una demo o moraleja por obligación. Para comunidad: persona o actividad real → participación → invitación existente.

La UI demuestra; no es decoración. Mantén capturas reales como capas sin deformar ni reescribir sus datos. Si una demo necesita producto aprobado que falta, usa placeholders explícitos sólo en el storyboard o borrador; el final no debe presentar esa demo como completa. Educación y humor no necesitan un placeholder de UI. Los [formatos sociales observados](instagram-service-patterns.md) aportan mecanismos, no autorización para copiar medios ni incorporar voz.

Usa movimientos breves, limpios y seek-safe: transform y opacidad, jerarquía clara, pocas transiciones. Evita zooms constantes, partículas, glitch, 3D gratuito y ritmo frenético que compita con la explicación. Los subtítulos deben poder leerse en móvil y permanecer en zonas seguras de la interfaz del canal.

Construye el ritmo con cortes, movimiento y duración de los subtítulos. No dependas de una pista de audio para que el montaje tenga sentido.

## Lo aprendido en revisiones de reels

- El gancho abre una pregunta; el desarrollo debe responderla. En promoción, después de situar el problema muestra qué hace el dueño, qué consulta o hace Kova y qué ayuda concreta recibe. Un objeto del giro puede abrir la historia, pero no debe monopolizarla cuando el encargo sea mostrar el valor de Kova.
- Cuando Kova se presenta como asesor, concreta la ayuda con capacidades verificadas: una duda del dueño, datos o evidencia que consulta y explicación o siguiente paso que aporta. “Un asesor para tu negocio” necesita ese desarrollo; logo, envases y beneficios abstractos no lo demuestran. No fijes siempre ventas/inventario: elige el trabajo pertinente al encargo y verifícalo.
- Un reel con acción no se resuelve manteniendo una fotografía fija ni aplicándole sólo zoom o paneo. Elige footage autorizado o motion con capas y acciones independientes que cambien el foco, la relación o la decisión. Usa imagegen para protagonistas raster con materialidad; mantén copy, logo y UI exactos por separado. No presentes movimiento de capas como una toma filmada.
- Conserva el inicio, ritmo, paleta, fuentes y otros elementos que el usuario apruebe. Cambia el tramo señalado y revisa cómo conecta con lo conservado. Mejorar una imagen no autoriza volver a un carrusel inmóvil ni perder la ayuda concreta de Kova.
- Si falta una captura aprobada del asistente, explica la capacidad de forma editorial y respaldada; no fabriques chat ni respuestas. Las capturas de ventas o inventario prueban esas vistas, no que se haya ejecutado la consulta narrada.
- Mantén la información de producción en el brief, no como texto público: sin “Ejemplo ilustrativo”, “Escena ilustrativa” o “No es una demo del asistente”. La claridad de evidencia se resuelve con recursos y claims honestos, no con un pie automático.

## Recursos generativos

Cuando una toma de apoyo necesite IA, aplica `imagegen` y el sistema de [brand-system.md](brand-system.md). Registra las recreaciones en el brief y la entrega, sin leyendas dentro del video. Si pueden confundirse con un cliente real, una respuesta ejecutada o un resultado comprobado, cambia el recurso o el claim. No inventes testimonios, resultados ni capturas.

## QA antes del render final

- inspecciona fotogramas temprano, medio y final;
- revisa textos, acentos, montos y subtítulos; elimina leyendas de producción o QA del arte final;
- confirma que logo, colores y tipografía coinciden con marca: Bricolage en display/titulares de marketing e Inter en cuerpo, datos y subtítulos; verifica las fuentes realmente cargadas en el render;
- confirma que toda función, oferta y cifra es vigente y verificable;
- verifica continuidad, encuadre y zonas seguras; comprueba que el desarrollo responde al gancho, que se ve la ayuda concreta de Kova y que el movimiento aporta acción;
- confirma que el master vertical use prioritariamente fuentes verticales y el horizontal fuentes horizontales; documenta cualquier fallback;
- confirma que no exista voz y que, salvo petición explícita, el archivo no tenga audio audible;
- reproduce una revisión completa en silencio y confirma que los subtítulos sean suficientes, estén sincronizados y no oculten la evidencia;
- ejecuta los checks y render final indicados por `hyperframes`.

Entrega el video final con subtítulos integrados, la duración, el brief y cualquier fuente o afirmación pendiente. Indica expresamente que se renderizó sin voz y si contiene o no audio adicional autorizado.
