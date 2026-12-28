# Sistema de marca empaquetado de Kova

Esta referencia forma parte del paquete estático descrito en [design-system-access.md](design-system-access.md). Los valores exactos viven en `../assets/design-system.json`; este archivo explica cómo aplicarlos. Se actualizan juntos mediante el flujo explícito de mantenimiento, no durante la producción diaria.

## Posición y sensación

Kova es el sistema operativo claro del negocio mexicano: punto de venta, inventario, caja y analítica conectados. Debe sentirse premium, confiable, sereno, humano y útil; simple sin parecer básico.

El tono verbal es seguro sin grandilocuencia. Escribe como alguien que entiende el mostrador y ayuda al dueño a tomar una decisión. Usa español de México y términos reales: “Cobrar”, “Corte de caja”, “Ventas de hoy”, montos MXN con cifras tabulares.

## Paleta del paquete

- tinta: `#0F1117`;
- niebla: `#F5F6FA`;
- superficie: `#FFFFFF`;
- texto sobre tinta: `#F0F4FF`;
- azul Kova: `#3563D0`;
- azul claro para acento sobre fondos oscuros: `#7BA7FF`;
- crecimiento o estado positivo: `#1EBF8A`;
- texto secundario: `#61728C`;
- texto terciario: `#667185`;
- borde: `#E2E6EF`;
- borde sobre tinta: `#1E2330`;
- peligro: `#DC2626`.

El azul es acento, no relleno indiscriminado. El verde sólo significa mejora o estado positivo. En la dirección social actual, usa tinta y blanco como bases y niebla como superficie secundaria. Evita que una combinación de fondos pastel, azul dominante y elementos suaves dé un tono infantil. Los colores naturales de una foto pueden mantenerse: no recolorees todos los objetos con la paleta de marca. Para interfaces o capas que los necesiten, usa bordes finos, sombras sutiles y radios compactos de 7–12 px.

Los patrones de tarjetas, botones, bordes, sombras y radios describen el producto y las capas que realmente los necesiten; no obligan a enmarcar el contenido editorial de redes. Mantén los tokens y assets de identidad, pero deja que el tema determine encuadre, escala, énfasis y composición. Un CTA en una imagen estática no necesita parecer un botón de la aplicación.

## Tipografía y composición

- Rol `typography.display`: Bricolage Grotesque Variable para display y titulares de marketing, incluidas portadas y titulares de carruseles. No sustituirla por Inter para corregir el tono de una pieza.
- Rol `typography.body`: Inter Variable para cuerpo, etiquetas, datos, subtítulos y wordmark. Mantén la regla específica de peso 500 del wordmark.
- Resuelve un tono demasiado infantil ajustando peso, escala, interlineado, espaciado y paleta dentro de esos roles. Un peso moderado puede servir como punto de partida; no fijes un peso universal ni interpretes “sobrio” como cambio de familia.
- Comprueba que el render cargue la fuente oficial seleccionada. Inter y las fuentes de sistema de la cadena `display` son fallbacks técnicos, no alternativas creativas a Bricolage. Si falta el archivo, resuelve su carga y verifica el resultado antes de entregar; no ocultes la sustitución.
- Titulares grandes, contenidos y de una sola promesa.
- Números de negocio con cifras tabulares.
- Mucho aire, alineación limpia y una jerarquía dominante. Evita mosaicos densos y párrafos en cubiertas.
- En redes, consistencia significa identidad y continuidad de lectura, no repetir encabezado, contador, tarjeta, divisor y firma en cada lámina. Usa sólo los elementos que cumplan una función; la tipografía también puede contar mediante escala, ritmo y énfasis.
- En video, subtítulos integrados, legibles y con contraste suficiente; no tapes la evidencia visual.

## Logo

Usa `../assets/kova-mark-dark.svg` sobre superficies claras y `../assets/kova-mark-light.svg` sobre tinta. Para el lockup horizontal, coloca el isotipo junto a `kova` en Inter, peso 500, tracking `-0.02em`. No deformes, gires, añadas efectos ni recrees el símbolo con un modelo generativo.

Durante la producción diaria usa los SVG incluidos. Si el logo cambia oficialmente, actualiza el paquete antes de crear nuevas piezas.

## Fotografía y escenas

Muestra negocios mexicanos reconocibles por su operación, no por clichés: tienditas, ferreterías, boutiques, panaderías, papelerías y servicios. Prioriza personas trabajando, manos, objetos del mostrador, inventario, apertura/cierre y decisiones reales. Busca textura natural, luz plausible y una mirada editorial; evita stock corporativo, sonrisas posadas, hologramas, futurismo genérico y símbolos culturales decorativos sin relación con la historia.

La escena puede ser creada con IA; registra su procedencia en el brief, sin incrustar leyendas de producción en el arte final. No la hagas pasar por un cliente real ni inventes testimonios. Si la composición sugiere una experiencia real que no puedes sostener, cambia la escena o el claim.

Elige la escena por su relación con la decisión o rutina que se cuenta. “Premium” no equivale a un mostrador vacío, iluminación cinematográfica o desenfoque permanente. Una fotografía sencilla de un objeto o una acción puede comunicar mejor; tampoco es obligatorio incluir fotografía. Consulta [social-art-direction.md](social-art-direction.md).

## Producto como evidencia

- Usa primero los materiales aprobados que aporte el usuario. Para archivos del repositorio, usa exclusivamente el pool `product_ui` de `../assets/media-library.json`; no explores `showcase/`, `output/`, `videos/` ni banners por tu cuenta.
- El pool `product_ui` no es una biblioteca de estilo ni relleno visual. Incluye una captura sólo cuando el storyboard necesite demostrar exactamente el trabajo indicado en su campo `usage`.
- No pidas al generador de imágenes que invente una pantalla de Kova.
- No alteres cifras, etiquetas, permisos, estados ni resultados de una captura real.
- Integra la captura como capa separada, con perspectiva y recorte controlados, conservando legibilidad.
- Si una demo necesita evidencia aprobada que falta, identifica el pendiente en el storyboard o borrador; no presentes el final como una demo completa. Educación y humor pueden resolverse sin UI ni un espacio reservado para ella.

## Diferenciación visual

No adoptar el amarillo/negro de Treinta, el turquesa editorial de Pulpos o Alegra, el azul eléctrico de PoloTab ni el naranja delineado de Soft Restaurant. La identidad de Kova se conserva en sus tokens, fuentes y assets oficiales. Escenas oscuras, interfaces luminosas y tipografía contenida son recursos disponibles, no una receta obligatoria para redes; el argumento determina el tratamiento y los detalles humanos aportan contexto.
