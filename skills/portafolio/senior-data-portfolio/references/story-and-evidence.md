# Casos, evidencia y posicionamiento

## Insumos mínimos

Extrae primero lo disponible del CV, repositorios, notas y diálogo. Para un caso concreto, busca:

| Dato | Para qué sirve |
|---|---|
| Usuario o necesidad de negocio | Explicar por qué el sistema importaba |
| Situación previa y restricciones | Dar sentido a la decisión |
| Responsabilidad personal y alcance del equipo | Atribuir correctamente el trabajo |
| Decisión y alternativa considerada | Mostrar criterio, no solo herramientas |
| Operación y resultado | Mostrar lo que pasó después de implementar |
| Artefactos publicables y fuente de las cifras | Sustentar el relato |

No conviertas estos campos en un interrogatorio completo. Pregunta por el vacío que impida la tarea actual. Un concepto visual puede avanzar con un caso rotulado como ficticio; un caso profesional terminado necesita hechos del usuario.

## Elegir el trabajo

Selecciona diversidad de decisiones, no cantidad de tecnologías. Por ejemplo: una migración con restricciones, una mejora de confiabilidad, un modelo que habilitó decisiones de negocio. Estos son tipos posibles, no tres proyectos obligatorios.

Un trabajo rutinario también puede revelar seniority si explica responsabilidades y compromisos reales. Un tutorial o demo puede mostrar implementación, pero no prueba por sí mismo operación en producción ni liderazgo.

No atribuyas experiencia ausente para cubrir una vacante. Si hay un hueco de competencias, propón un proyecto de aprendizaje explícitamente separado de la trayectoria.

## Dos niveles de lectura

**Resumen del caso:** título informativo, necesidad, contribución, decisión principal y consecuencia verificable. Ejemplo ficticio de título: “Reprocesar eventos sin duplicar ventas”. Evita títulos vacíos como “Proyecto 03” si no ayudan a entender el trabajo.

**Historia completa:** contexto suficiente → restricción decisiva → alternativa descartada y por qué → solución → operación → resultado y límite. Ajusta orden y profundidad al material; no todas las historias requieren capítulos idénticos.

Explica términos técnicos cuando ayuden al lector: “repetir una ejecución sin duplicar registros” puede preceder a “idempotencia”. Mantén el detalle experto disponible en un diagrama anotado, un fragmento relevante o una nota de arquitectura.

## Qué demuestra ingeniería senior

Busca señales pertinentes al caso, sin rellenar todas:

- Modelado, semántica y decisiones de consumo de datos.
- Compromisos de latencia, volumen, coste, complejidad y mantenimiento.
- Recuperación, reintentos, backfills, cambios de esquema y datos tardíos.
- Pruebas, contratos, freshness, observabilidad y respuesta a incidentes.
- Acceso, privacidad, linaje y gobernanza.
- Despliegue, evolución y responsabilidad posterior a la entrega.
- Acuerdos con usuarios del dato, documentación, mentoring y habilitación del equipo.

No reduzcas la arquitectura a reglas como “más de cierto volumen implica Spark”. Expón la decisión real con su contexto. No prometas semántica exactly-once o seguridad que los artefactos no acreditan.

## Evidencia y métricas

Lleva un registro breve de las afirmaciones que se usarán:

| Afirmación | Tipo | Fuente/permiso | Contexto o límite |
|---|---|---|---|
| Texto propuesto | Medida / estimación / observación cualitativa / demo | Material disponible y divulgación permitida | Periodo, alcance y comparabilidad |

Este registro es de trabajo; el sitio muestra etiquetas solo donde eviten confusión. Para una cifra compara condiciones equivalentes: baseline, resultado, periodo, carga y método. Distingue mejora de rendimiento de reducción de volumen o cambio de tarifa. No calcules porcentajes si los datos no los sostienen.

Sin métricas publicables, usa resultados cualitativos concretos confirmados por el usuario y artefactos permitidos. “Documenté el procedimiento de recuperación” no demuestra automáticamente menos incidentes. Evita sustituir cifras por afirmaciones grandiosas imposibles de comprobar.

Artefactos útiles: ADR resumido, diagrama de flujo con responsabilidades, tests representativos, modelo de datos simplificado, runbook, fragmento de código explicativo o análisis de coste. No exijas repositorio público ni demo en vivo para trabajo empresarial confidencial.

## Trabajo confidencial

Usa únicamente información cuya publicación esté autorizada. Si no puede mostrarse el sistema real, una reconstrucción independiente con datos sintéticos puede explicar un patrón general. Rotúlala como tal y elimina nombres, identificadores, secretos y arquitectura propietaria no autorizada. No presentes sus resultados como métricas de producción.

## Posicionamiento

Redacta una promesa profesional que conecte capacidad y necesidad respaldada por los casos. Evita “apasionado por transformar datos” como única diferenciación. La biografía aporta trayectoria, criterio y personalidad, sin inventar hobbies.

Al adaptar a una vacante, crea una correspondencia entre requisito y evidencia real. Una lista de keywords ayuda a encontrar información, pero no reemplaza la explicación de cómo se utilizó esa capacidad. Conserva la voz de la persona y no garantices entrevistas.
