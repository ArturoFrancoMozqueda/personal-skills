---
name: al-destino-edicion
description: "Selecciona historias de viaje y dirige su montaje y acabado profesional en AL DESTINO. Usar para revisar una carpeta de clips, decidir formatos, pulir un proyecto o pasar un montaje entre Clipo y CapCut."
---

# Edición de AL DESTINO · Base común v0.8 · BORRADOR

Preparar videos de viaje con conversación natural, momentos reales y acabado profesional y elegante. Una buena edición hace que el espectador sepa dónde está, entienda qué les pasa a Arturo y Liz y pueda oír y leer lo importante. Los montajes y recursos conservan su estado de revisión.

## Empezar por el encargo

- **Carpeta o varios videos.** Leer [cobertura](references/cobertura.md) y [selección de historias](references/narrativa.md#varios-videos-de-una-carpeta). Explorar el material una vez y elegir historias antes de fijar duración y encuadre. Si pide editar, ejecutar las piezas que sostenga el material dentro del alcance pedido. Si pide ideas o diagnóstico, entregar los hallazgos con tiempos.
- **Proyecto existente.** Retomar la última versión identificada y probar el cambio en una copia. Conservar intención, orden, duración, voces y estilo salvo donde el encargo requiera intervenir. Para un retoque puntual ir directamente a la sección pertinente.
- **Formato.** Aplicar [horizontal](../al-destino-edicion-horizontal/SKILL.md) o [vertical](../al-destino-edicion-vertical/SKILL.md) a cada pieza. Si ya se entró por una de ellas, continuar allí tras leer esta base una vez. Inferir el formato por el encargo y el material. Si queda abierto, proponer el que mejor muestre la acción y resolver sólo las dudas que condicionen el montaje.
- **Editor.** Respetar el editor solicitado o el del proyecto existente. Para una pieza nueva que deba seguir editándose en Mac y celular, preferir CapCut con sincronización comprobada. Para el equipo con Clipo, usar sus capacidades disponibles. Consultar [Clipo](references/clipo.md) o [CapCut y Standard](references/capcut-standard.md). Confirmar que se puede leer el proyecto, abrir sus medios y aplicar el cambio en una copia. Si falta acceso, preparar el orden de montaje y las decisiones pendientes con la evidencia disponible. Añadir selecciones con tiempos reales cuando se haya accedido al material. Indicar qué proyecto, medio o control hace falta para reanudar.

## Contexto y fuentes

Identificar la raíz del proyecto AL DESTINO en el encargo o el espacio de trabajo. Cuando esté disponible, leer `AGENTS.md`, `contexto/vision-y-preferencias.md` y `contexto/perfil.json`; consultar `contexto/decisiones.md` ante contradicciones. Resolver allí las rutas de contexto, marca y producción. La marca vigente está en `marca/manual.md` y `marca/tokens/brand_tokens.json`. Si sólo se dispone de los clips y el encargo, avanzar con estos y con las referencias de la skill. Registrar los recursos del proyecto que haga falta recuperar.

Proteger datos personales y ubicaciones privadas desde la selección. Revisar audio, pantallas, reflejos, documentos, llaves, placas y cualquier pista que identifique domicilios o rutas privadas. Excluir la toma o probar un recorte, un ocultamiento o un corte de audio que preserve el sentido. Revisar el tramo completo en el editable y en la exportación si existe. En `privacy_exclusions`, anotar medio, intervalo y motivo sin transcribir el dato protegido.

## Del material al acabado

1. **Seleccionar y ordenar.** Escribir la pregunta del video, ubicar el momento que la responde y volver hacia atrás para recuperar su causa. Elegir un plano que oriente, una acción o un detalle que demuestre y una voz o reacción que interprete. En [narrativa](references/narrativa.md), registrar qué cambia en cada bloque, qué evidencia lo sostiene y qué se puede condensar. Separar lo que se vio u oyó de lo que sigue pendiente.
2. **Montar y escuchar.** En el primer armado, resolver orden, voces, continuidad y ritmo con cortes directos. Conservar quién habla y por qué reacciona. Pasar de general, plano cercano y detalle según haga falta orientarse, acompañar a la pareja o ver la prueba. Volver a las tomas de origen si un salto de acción o ambiente confunde. Usar [montaje](references/montaje.md) para voz inteligible, subtítulos y color.
3. **Pulir una escena antes de repetir.** Escoger un tramo que junte voz, un corte y un recurso. Comparar corte limpio y [enlace](references/visual.md#transiciones-entre-tomas) sólo si el movimiento, el espacio o el paso de tiempo lo justifican. Aplicar y revisar el recurso sobre el plano real, con voz y en silencio. Registrar la adaptación efectiva en `timeline`, `graphics` y `audio`.
4. **Aplicar la identidad de AL DESTINO.** Consultar [lenguaje visual](references/visual.md) y el índice `marca/recursos.json`. Reutilizar logo, tipografía y componentes propios. Un título, flecha, dato o icono debe cumplir una función y conservar espacio para caras, manos y subtítulos. Usar [rótulos y capturas reales](references/rotulos-mapas.md) para lugares y cuentas. La [referencia de Hard Rock Vallarta](references/referencia-video.md) aporta observaciones visuales parciales para contrastar decisiones.

## Retomar el trabajo en otro equipo

Reutilizar el episodio y sus documentos según el flujo de producción del proyecto (`produccion/flujo.md`), si está disponible. Conservar un proyecto editable de referencia por pieza. Para pasar de equipo, ubicar el mismo material por ID y ruta relativa, verificar duración y encuadre y resolver las rutas privadas en `*.local.json`. Verificar que el equipo que ejecuta la tarea pueda abrir la carpeta, incluso si la instrucción llega desde el teléfono.

Usar la plantilla de plan de montaje del proyecto (`produccion/automatizacion/plantilla-plan-montaje.json`) o la [plantilla incluida](assets/plantilla-plan-montaje.json) para registrar las decisiones. Al cambiar de editor, recuperar de `selections` los tiempos de origen y de `timeline` el orden, velocidad y enlaces. Conservar textos, audio, gráficos y referencias al original. Comprobar el intercambio con una escena antes de dar por transferidas las capas. Si se requiere reconstrucción, trabajar en una copia y cotejarla con la versión anterior. Una muestra en MP4 sirve para comparar.

## Entregar cada pieza

- Guardar y reabrir el editable correcto. Verificar vínculos y tiempos de todas las pistas tras cambiar el orden o la duración. Revisar voz, lectura, datos, continuidad y privacidad. Dejar el proyecto abierto cuando se solicite.
- Si el encargo incluye exportar, usar la ubicación acordada o la del flujo de producción, fuera del repositorio. Definir aspecto, resolución, cadencia, color y subtítulos según fuentes y destino. Aplicar el [control de entrega](references/montaje.md#control-de-entrega) al archivo exacto, con revisión visual de avance y escucha aparte. Si sólo se pide el editable, mantener el MP4 pendiente.
- Indicar por pieza qué se planificó, aplicó, reabrió, escuchó, exportó y vio por muestras o de principio a fin. En `review` y `pending`, dejar pistas, tiempos o archivos concretos para que Liz pueda retomar. Al medir esfuerzo, distinguir tiempo editorial, desarrollo y esperas.

## Mantener el paquete

Mantener la base, horizontal y vertical en carpetas hermanas para que sus referencias sigan funcionando. Registrar los hallazgos de pruebas en el episodio y actualizar decisiones sólo con instrucciones expresas.
