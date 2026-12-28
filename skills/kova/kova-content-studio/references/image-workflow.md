# Flujo de imágenes y carruseles

Carga primero el paquete estático indicado en [design-system-access.md](design-system-access.md) y la dirección editorial de [social-art-direction.md](social-art-direction.md). Fija el tamaño final y, cuando uses medios, resuelve `../assets/media-library.json` con [media-orientation.md](media-orientation.md). Decide el recurso visual antes de la herramienta. Carga y sigue la skill `imagegen` cuando necesites generación o edición raster; una pieza tipográfica o un diagrama simple no necesitan una foto generada para completar el encargo. Usa el modo integrado de `image_gen` por defecto; no cambies al CLI/API salvo petición o confirmación explícita del usuario.

Cuando el generador necesite referencias locales, pásale exactamente las rutas seleccionadas y etiqueta su rol. No incluyas imágenes anteriores de la conversación ni outputs previos salvo que el usuario los haya elegido explícitamente. Para una escena nueva sin referencia seleccionada, omite entradas de imagen; no reutilices por conveniencia la última imagen visible.

## Separar generación y composición

Los objetos protagonistas necesitan un acabado visual deliberado. Para envases, mercancía o escenas con materialidad, usa fotografía aprobada o `imagegen`; no los sustituyas por siluetas hechas con primitivas de dibujo por comodidad. Una ilustración vectorial sigue siendo válida cuando sea la dirección elegida y tenga un acabado cuidado, no cuando funcione como placeholder. Conserva código determinista para tipografía, cifras, logo y diagramas simples.

Un envase genérico debe seguir siendo identificable cuando su categoría sea parte del argumento. “Sin marcas ajenas” no significa quitarle el nombre del producto: usa etiquetas descriptivas como “Leche” o “Chocolate en polvo”, con texto exacto, perspectiva plausible y lectura al tamaño final. No inventes una marca, certificación o claim comercial. Resuelve esa identificación desde el primer prompt cuando haga falta; no esperes a que el usuario detecte el envase vacío. La etiqueta impresa dentro de la fotografía es una excepción de texto integrado: revísala carácter por carácter y también después de reducir el objeto para la composición.

Para una pieza de marca precisa:

1. Genera con IA sólo la escena, fotografía, textura o ilustración que realmente lo necesite.
2. Pide la escena sin copy editorial, logo, watermark ni pantallas inventadas, con espacio para la composición. Cuando un objeto necesite una etiqueta descriptiva, especifica ese texto exacto y su ubicación; no uses un “sin texto” global que elimine su identidad.
3. Compón después copy, logo, marcos, datos, gráficos y capturas reales con HTML/CSS, SVG o el medio determinista adecuado.
4. Para texto integrado necesario, como la etiqueta de un envase, usa el texto verbatim, inspecciónalo carácter por carácter e itera ante cualquier error. Los titulares y cifras del carrusel permanecen en capas deterministas.

No conviertas un isotipo, diagrama simple, tarjeta tipográfica o UI existente en un problema generativo: créalo con código o usa el asset fuente.

## Prompt visual base

Este esquema es opcional y se usa después de elegir la escena; no impone una estética fotográfica a todas las piezas. Describe la acción, objeto o relación que cuenta el tema. Luz, materialidad y encuadre responden a esa escena, en lugar de pedir siempre calma, oscuridad y espacio vacío. Incluye sólo campos que ayuden:

```text
Use case: ads-marketing
Asset type: <canal, formato y dimensiones>
Primary request: <situación operativa concreta>
Scene/backdrop: <negocio mexicano y momento del día>
Subject: <persona, manos, producto u objeto principal>
Style/medium: <medio elegido; fotografía natural y creíble cuando corresponda>
Composition/framing: <plano y espacio negativo para copy/UI>
Lighting/mood: <luz plausible y emoción que necesita esta escena>
Color palette: colores naturales de la escena; identidad Kova en las capas compuestas
Text: <sin copy editorial; etiquetas descriptivas exactas si el objeto las necesita>
Constraints: personas y operación creíbles; sin marcas ajenas; sin UI inventada
Avoid: stock corporativo, clichés mexicanos, neón futurista, dashboards holográficos, watermark
```

No pidas al modelo que pinte la paleta completa en cada escena. La marca puede vivir en la composición, el layout, el logo y la interfaz real.

## Carruseles

- Respeta el número de láminas solicitado. Sin número indicado, 5–7 puede servir como punto de partida; ajusta al desarrollo necesario, sin relleno. Una idea por lámina.
- La cubierta plantea tensión o utilidad y no excede una promesa.
- El cuerpo entrega un diagnóstico, checklist o mecanismo completo.
- El cierre convierte lo aprendido en una acción y un CTA relevante.
- Conserva continuidad de identidad y lectura; diseña cada lámina según su función narrativa. Una estructura repetida puede servir a un tutorial, pero no repitas título, párrafo y tarjeta por comodidad. Fotografía, tipografía, objeto, comparación y captura son recursos posibles, no una cuota de variedad.
- No traduzcas automáticamente “6 slides” en cuatro consejos independientes más cubierta y CTA. Una sola situación puede desarrollarse en seis momentos, si aporta más que una lista.

## Validación

Inspecciona a resolución útil:

- anatomía, manos, objetos, dinero y entorno plausibles;
- acabado de los elementos protagonistas: materiales, luz, textura y bordes cuidados; rechaza siluetas rudimentarias o placeholders usados como finales;
- identidad de los objetos: etiquetas o rasgos suficientes para reconocerlos, sin nombres omitidos ni texto ilegible;
- ausencia de marcas y texto accidentales;
- espacio negativo suficiente;
- copy y logo exactos en la composición final;
- contraste y legibilidad en móvil;
- paleta y tipografía: dirección sobria, con énfasis suficiente; titulares en la familia `display` y cuerpo/datos en `body` del paquete. Verifica la fuente realmente cargada en el render, no sólo el nombre declarado en código;
- captura de Kova legible, sin alteraciones ni datos sensibles;
- consistencia entre láminas o variantes.
- correspondencia entre la orientación de las fuentes y la salida, sin recortes destructivos.
- especificidad editorial: con el logo oculto, ¿hay una situación, objeto o punto de vista reconocible para este dueño, o el copy podría servir a cualquier SaaS?
- desarrollo visual en la vista conjunta: ¿cada lámina aporta al relato o sólo cambia el texto del mismo molde? Corrige la dirección cuando el conjunto se lea como una presentación genérica, aunque sea legible.

Revisa la vista conjunta para continuidad y las láminas a unos 360 px de ancho para lectura móvil; amplía los objetos para comprobar bordes, materiales y etiquetas. Un asset bien generado puede perder legibilidad al reducirlo. En una revisión, compara con la versión anterior y confirma que las decisiones aceptadas se conservan.

Guarda cada final del proyecto en el workspace. Reporta el prompt final y distingue visual generado, composición y fuentes reales integradas.
