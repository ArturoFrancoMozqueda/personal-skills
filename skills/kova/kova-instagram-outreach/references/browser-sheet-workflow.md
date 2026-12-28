# Cola e Instagram

## Localizar y verificar

- Localiza la hoja de prospección a partir del enlace proporcionado por Arturo o de la configuración autorizada de la campaña. En la hoja verificada, abre la pestaña `Cola_Contacto`. Usa la skill de Google Sheets disponible y sus herramientas. Confirma identidad, encabezados, rangos y permisos actuales antes de escribir.
- Si el repo hermano kova_prospecting_agent está disponible, revisa los campos operativos de config/prospecting.json y prompts/outreach-tracking.md para alcance, estados y pestañas administradas. Resuélvelo desde el espacio de trabajo o a partir de la ubicación indicada para el encargo. Si falta, trabaja con la hoja verificada y el encargo. Si discrepan sobre identidad, cuenta o un campo indispensable, reconcilia antes de la acción afectada. La cola canónica se queda en Sheets.
- En Instagram usa herramientas de navegador disponibles y su documentación. Prefiere la sesión autenticada de Arturo indicada para el encargo. Si falta una herramienta de interacción, cuenta o acceso real al chat, deja la ejecución pendiente. No automatices autenticación ni controles de seguridad. Un perfil público o un enlace de la hoja por sí solos no confirman el historial.

Columnas orientativas de Cola_Contacto: candidate_id, negocio, prioridad, canal, contacto, abrir_contacto, mensaje_1, mensaje_2, mensaje_3, seguimiento_1, seguimiento_2, estado, primer_contacto, proximo_seguimiento, ultimo_resultado y zona. La hoja real manda. Prospectos y Agente_Indice pueden aportar contexto o deduplicación si existen y el acceso lo permite.

## Preparar sin alterar historial

Deduplica por candidate_id, usuario normalizado de Instagram y negocio. Compara perfil sin @, dominio, parámetros, barra final ni diferencias de mayúsculas. Si varios perfiles corresponden al mismo negocio, revisa su historial y exclusiones antes de tratarlo como nuevo. Si una cuenta agrupa sucursales, conserva una sola conversación salvo una razón y alcance explícitos.

Relee identificador y estado antes de escribir por si movieron las filas. Actualiza únicamente las celdas necesarias y relee el rango; no pises ediciones concurrentes, estados o mensajes históricos. Usa mensaje_1 para el primer contacto según el contrato de la cola; mensaje_2 puede representar una etapa distinta. Un borrador no cambia el estado a contactado. Conserva fuente, fecha y contexto en campos compatibles o en contexto, sin crear columnas ni exportar prospectos a un CRM local.

## Enviar y comprobar

1. Relee elegibilidad, destinatario, cuenta emisora e historial real. Si el perfil no ofrece Mensaje, puedes comprobar el compositor normal para el usuario exacto oficial. Si ya hay primer contacto en cualquier perfil equivalente, no lo repitas. Si apareció una respuesta, atiéndela solo si esa etapa está autorizada.
2. Envía el DM aprobado por el alcance. Si existe una segunda burbuja autorizada, revisa avisos y restricciones del hilo antes de enviarla. Una primera burbuja visible no acredita que se pueda enviar otra.
3. Verifica en el historial que lo enviado aparezca una sola vez y sin error. Registra fecha real, estado y resultado en la hoja y verifica las celdas. Un DM visible acredita envío observable, no entrega ni lectura.
4. Si falta una burbuja, el resultado es incierto o falló el registro, conserva lo observado y reconcilia chat y fila antes de proceder. No reenvíes para corregir una escritura. Pausa el lote si no puedes registrar un envío verificado o el problema afecta cuenta, alcance o cola. Ante restricción individual, no intentes eludirla y deja pendiente el negocio.

Al revisar respuestas, abre el hilo real del usuario exacto aunque no aparezca en los hilos recientes; las sugerencias de búsqueda no son la lista de conversaciones. Para adjuntos, usa el selector nativo documentado y confirma vista previa, envío sin error e historial. Registra el material exacto que se compartió. Si el material acordado falta, queda pendiente o se acuerda una alternativa; no publiques un archivo para fabricar un enlace. Para compromisos de campañas anteriores, resuelve el archivo en los materiales autorizados y verifica la oferta y el envío pendiente. Para nuevos hilos comparte material vigente acordado.

Usa los estados admitidos y fechas en America/Mexico_City salvo zona distinta verificada. La fecha de siguiente seguimiento registra un compromiso pendiente. Negativa cancela siguientes contactos. Demo acordada requiere acuerdo real. Si el esquema no permite reflejar un parcial o incidente, no fuerces un estado; deja constancia y reconcilia.

## Registrar citas en el CRM

- Si un negocio propone una entrevista, demo o llamada, registra la cita en `Agenda` con el `candidate_id` de la cola y conserva `respondio` como estado comercial cuando corresponda. Guarda la fecha, la hora local, la zona horaria y la modalidad según lo verificado. Si la persona dio un rango, anótalo en `Acuerdo y origen` y deja `Hora local` vacía. Identifica el canal, quién propuso el horario y lo que falta por acordar.
- Antes de incorporar un horario, comprueba el mensaje original o una confirmación explícita de Arturo. Usa las notas previas para localizar la evidencia. Si solo encuentras una referencia al día, guarda el día y deja la hora en blanco. Calendario acredita el evento registrado. Usa evidencia del negocio o de Arturo para confirmar aceptación y asistencia.
- Usa `Propuesta` mientras quede pendiente acordar el horario y `Confirmada` al verificar el acuerdo de ambas partes. Para reprogramar la misma cita, conserva su `ID de cita` y registra el cambio en el acuerdo. Una negativa cancela la cita correspondiente. Una fecha pasada requiere conciliar el resultado si se había confirmado.
- El proceso de calendario usa las filas con `Siguiente paso` igual a `Lista para agendar`. Busca el `ID de cita` antes de crear un evento y guarda el `ID de evento` cuando se vincule. Registrar la conversación y su cita en Sheets es independiente del encargo de crear eventos en calendario.
