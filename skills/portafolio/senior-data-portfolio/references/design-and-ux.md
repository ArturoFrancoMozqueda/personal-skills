# Dirección visual y experiencia

## Contrato de diseño

Antes de dibujar, concreta público, intención, carácter visual y evidencia protagonista. Traduce adjetivos a decisiones observables: “profesional con creatividad” necesita jerarquía clara, composición cuidada y una expresión memorable propia; no basta añadir un color a una plantilla de tarjetas.

Define tipografía y escala, ritmo/espaciado, paleta y contraste, tratamiento de diagramas, composición de casos y comportamiento de la interacción central. Usa el contenido real para decidir. No impongas una fuente, modo oscuro, estética editorial o paleta específica por costumbre.

Toma de los referentes una propiedad concreta, sin copiar su identidad:

| Referente | Posible aprendizaje |
|---|---|
| [Sean Halpin](https://www.seanhalpin.xyz/) | Voz personal y composición amable con acabado profesional |
| [Rauno — Craft](https://rauno.me/craft) | Detalles de interacción y respuesta visual cuidadosa |
| [Josh W. Comeau](https://www.joshwcomeau.com/) | Explicaciones técnicas que invitan a explorar |
| [Maggie Appleton](https://maggieappleton.com/) | Ensayos visuales y dibujos para pensar sistemas |

Son referencias de diseño y comunicación, no ejemplos de experiencia Senior Data Engineer. Verifica su estado si los recomiendas como referentes actuales.

## Creatividad que explica

Elige dónde concentrar la expresión. Puede ser una composición tipográfica, ilustración propia, comparación antes/después, diagrama explorable o secuencia breve. No añadas movimiento por obligación.

Para cada interacción define:

1. Qué pregunta del visitante resuelve.
2. Qué acción o progreso la activa y cómo reconoce ese control.
3. Qué información aporta cada estado.
4. Cómo se obtiene la misma información sin movimiento, hover o gestos complejos.

Ejemplo candidato, no plantilla: una arquitectura cambia al recorrer restricciones y decisiones; el texto explica cada cambio. El visitante puede leer el caso directamente y explorar “Ver por dentro” para anotaciones. No conviertas todos los trabajos en una animación de partículas recorriendo un pipeline.

Si una propuesta resulta demasiado sobria, añade carácter en composición, voz o diagramas. Si resulta ruidosa, reduce efectos secundarios y conserva el gesto que aporta identidad. Evita solventar cada crítica eliminando la creatividad.

## Arquitectura de información

Una portada narrativa con casos independientes suele permitir lectura rápida y profundidad; úsala si encaja con el material. Un sitio de una página también puede bastar. No inventes secciones vacías de blog, testimonios o premios.

Haz encontrables identidad, especialidad, casos y contacto. CV y GitHub son útiles cuando existen y son pertinentes. Ofrece navegación reconocible y URLs compartibles para casos. No encierres toda la evidencia en acordeones ni exijas ver una introducción para acceder a ella.

El orden de lectura debe conservar sentido al subir, saltar capítulos o abrir un enlace directo. Usa scroll nativo. Una escena sticky debe justificar el espacio que ocupa y no obligar a recorrer pantallas vacías para revelar una frase.

## Móvil y accesibilidad

- Mantén la historia y la evidencia en móvil; cambia su presentación, no su significado. Reemplaza hover con controles visibles y escenas extensas con diagramas o pasos compactos si conviene.
- Usa elementos semánticos: enlaces para navegar, botones para actuar, etiquetas en formularios, títulos en jerarquía y una vía para saltar al contenido.
- Garantiza teclado, foco visible y no oculto por headers o escenas sticky. Proporciona alternativa a arrastrar u otros gestos no esenciales.
- Respeta `prefers-reduced-motion` con una variante estática completa; desactivar efectos no debe dejar contenido invisible. Evita destellos y movimiento automático intrusivo. Para movimiento automático prolongado junto a contenido, aplica pausa/parada/ocultación según WCAG 2.2.2.
- Describe relaciones y conclusiones de diagramas complejos en texto; un alt que diga “arquitectura” es insuficiente. Usa alt vacío para decoración.
- Contraste de texto como mínimo 4.5:1, o 3:1 para texto grande según WCAG. Verifica controles y foco según el criterio aplicable.
- Prueba reflow a 320 CSS px y ampliación del texto. Diagramas que requieren dos dimensiones pueden tener otra presentación o controles accesibles; evita overflow accidental de toda la página.

WCAG 2.3.3 sobre animación por interacción es AAA; no lo describas como requisito AA. Cumplir estos puntos aislados no certifica toda WCAG.

## Rendimiento e implementación

Elige el mecanismo más simple que logre la idea. SVG o HTML pueden resolver un diagrama; 3D/WebGL requieren justificación visual y presupuesto de carga. No agregues chat AI o backend solo por estar de moda.

Entrega texto esencial y navegación sin depender de inicializar la animación. Reserva dimensiones de imágenes, carga medios bajo el pliegue de forma diferida y evita retrasar el contenido principal. Limita pesos de fuentes y scripts. Prefiere animar transform/opacity; otras propiedades necesitan medición, no una garantía general de fluidez.

Objetivos de Core Web Vitals “buenos” en percentil 75 de datos de campo: LCP ≤2.5 s, INP ≤200 ms y CLS ≤0.1, evaluados por móvil y escritorio. Una medición de laboratorio sirve para diagnosticar, no demuestra esos percentiles de usuarios reales. Registra método y entorno al reportar resultados.

## Iteración visual

Al explorar, compara dos direcciones con el mismo caso para que la elección sea sobre experiencia, no sobre contenido distinto. Haz visible cómo se vería el hero y un momento del caso; puede ser una descripción concreta, boceto o preview según el encargo. Cuando ya hay dirección elegida, desarrolla esa dirección en lugar de reiniciar la exploración.

Revisa composición y lectura en escritorio y móvil juntos. Corrige problemas concretos y comprueba las correcciones. No prometas calidad visual a partir de inspeccionar solo el código.
