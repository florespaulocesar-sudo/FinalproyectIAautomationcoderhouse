[README.md](https://github.com/user-attachments/files/36292573/README.md)
# Clínica Odontológica Automation – Proyecto Final Integrador

Sistema agéntico en **n8n** para una clínica odontológica, armado con el patrón **Manager-Worker**. Atiende a los pacientes por chat y por webhook, y resuelve dos cosas: la **gestión de turnos** (pedir, reprogramar y cancelar) y las **consultas generales** sobre la clínica (horarios, obras sociales, tratamientos, preparación para la consulta). El sistema **no da diagnósticos ni recetas**: esos casos los deriva siempre a un profesional.

## Demo en video

▶️ **[Ver la demo en YouTube](https://youtu.be/YzWq8V_f6ek)** (6:52)

También dejé una copia del video en este repositorio (`FlujoN8NOdontolog.mp4`), que se puede descargar.

La consigna pedía un video de 3 minutos como máximo, pero la demo dura 6 minutos y 52 segundos. No encontré la forma de mostrar todo el flujo en 3 minutos y, al mismo tiempo, explicar el registro de un paciente nuevo, la gestión de un turno y las consultas con el manual de la clínica, sin saltear partes que considero importantes para entender cómo funciona. Preferí que se vea el recorrido completo, con el lienzo general y los acercamientos a cada parte.

## Qué subí a este repositorio

Subí el **Manager** y los **workers básicos necesarios** para que el proceso funcione de punta a punta. Cada JSON es un workflow de n8n listo para importar.

> **Importante:** para que el sistema funcione hay que importar **todos** los JSON en n8n. El Manager solo no funciona: no resuelve nada por sí mismo, sino que llama a los workers, a la herramienta de reserva, al RAG, al Supervisor y al log. Si falta alguno de esos workflows, el Manager da error en el paso que lo necesita.

| Archivo | Qué hace |
|---|---|
| `MANAGER - Clínica od. AUTOMATION (final).json` | El orquestador. Recibe al paciente por chat o por webhook (responde al instante con un código 202 y un traceId), lo identifica, recuerda la conversación (memoria en Airtable), decide qué worker llama, pasa la respuesta por el Supervisor y, si la solicitud vino por webhook, avisa el resultado por Slack. |
| `WORKER - Registro Paciente.json` | Valida el DNI y registra al paciente nuevo. Genera el ID de paciente (PAC-…) con HMAC-SHA256, así el resto del sistema nunca ve el DNI. |
| `WORKER - TURNOS.json` | Agente que consulta la disponibilidad en Google Calendar, ofrece 3 opciones, reprograma y cancela turnos. |
| `TOOL - Reservar turno.json` | Herramienta del worker TURNOS: crea el evento en el calendario y lo registra en Airtable. |
| `WORKER - CONSULTAS RAG.json` | Responde las consultas generales usando el manual de la clínica y cita la sección de donde sacó la respuesta. Si no está en el manual, contesta "No sé" en lugar de inventar. |
| `RAG - Manual clínica.json` | La base documental: carga el manual, lo divide en fragmentos y hace la búsqueda para el worker de consultas y para el Supervisor. |
| `SUPERVISOR - Juez de calidad.json` | AI-as-a-Judge: revisa cada respuesta antes de que llegue al paciente. Si está bien (exactitud 4 o 5, equivalente al umbral 0,80) la aprueba; si tiene errores la corrige (hasta 3 intentos); si hay riesgo la escala a recepción por Slack para aprobación humana. |
| `LOG - Trazabilidad.json` | Registra en Google Sheets cada llamada a un worker (fecha, sesión, worker, parámetros, estado y respuesta). |
| `WORKER - CORREO.json` | Canal de correo: lee los mails que llegan a la clínica y deja un borrador de respuesta para que lo envíe una persona. |
| `manual-clinica.md` | El manual de atención al paciente de la clínica, ya convertido a texto, para cargarlo en el RAG (ver abajo). |
| `FlujoN8NOdontolog.mp4` | El video de la demo. |

## Por qué adjunto el manual de la clínica

El RAG lo armé dentro de n8n y no en LlamaCloud. En el plan gratuito de LlamaCloud pude usar **LlamaParse** para convertir el PDF del manual (15 páginas, con tablas) a texto, pero para crear el **índice** y guardar los documentos había que comprar créditos. Como el proyecto tenía que usar herramientas gratuitas, decidí:

1. Usar LlamaCloud solo para el parseo del PDF (gratis), y exportar el resultado como `manual-clinica.md`.
2. Armar la búsqueda en n8n con un **Simple Vector Store** y embeddings de OpenAI (`text-embedding-3-small`). El manual se divide por subsección en **69 fragmentos**, y la búsqueda trae los **4 más parecidos** a la pregunta con un **puntaje mínimo de 0,35**. Esos valores los validé con preguntas de prueba: los fragmentos correctos daban entre 0,45 y 0,61, y los irrelevantes no pasaban de 0,36.

La contra de esta solución es que el Simple Vector Store **guarda todo en memoria**: cada vez que n8n se reinicia, la base queda vacía y el agente de consultas responde "No sé" a todo. Por eso adjunto el manual: **antes de probar, hay que volver a cargarlo**. Para una versión en producción, lo reemplazaría por una base vectorial persistente (por ejemplo, Supabase con pgvector, que tiene plan gratuito).

**Cómo cargar el manual:** abrir el workflow `RAG - Manual clínica`, ejecutar desde el formulario **"Subir manual"** (Execute workflow) y subir `manual-clinica.md`. Al terminar tienen que quedar 69 fragmentos cargados.

## Cómo probarlo

1. **Importar todos los workflows** en n8n (los 9 JSON). Conviene importar primero los sub-workflows (LOG, TOOL, RAG, workers y SUPERVISOR) y al final el MANAGER. Al importar, n8n les asigna IDs nuevos, así que hay que revisar que cada nodo "Execute Workflow" del Manager (y la herramienta del worker TURNOS) apunte al workflow correcto, con **Wait for sub-workflow completion** activado.
2. **Reconectar las credenciales.** Los JSON solo traen el nombre de cada credencial, nunca la clave. Se necesitan: OpenAI, Airtable (bases PACIENTES, TURNOS y MEMORIA), Google Calendar, Gmail y Google Sheets (OAuth2), Slack (canal #recepción) y la credencial Crypto con la clave secreta del HMAC.
3. **Publicar** los sub-workflows y el SUPERVISOR. En producción, n8n usa la versión publicada.
4. **Cargar el manual** en el RAG, como se explica arriba.
5. **Probar por chat**: identificarse con DNI, apellido y nombre, y después pedir un turno o hacer una consulta (por ejemplo, "¿Atienden con OSDE?").
6. **Probar por webhook** (opcional), por ejemplo desde PowerShell:

```powershell
Invoke-RestMethod -Method Post -Uri "http://localhost:5678/webhook/clinica-solicitud" -ContentType "application/json" -Body '{"sessionId":"web-prueba-01","chatInput":"Hola, ¿cómo me preparo para una limpieza?"}'
```

La respuesta inmediata es un 202 con el traceId; el resultado final llega después por Slack.

## Privacidad

El DNI solo se usa en la entrada para identificar al paciente: queda en el Manager, el worker de Registro y la tabla PACIENTES de Airtable. De ahí en adelante, todo el sistema (turnos, consultas, calendario, memoria, Supervisor) trabaja con un **ID seudonimizado** (PAC-…) generado con HMAC-SHA256. El calendario de turnos usa ese código en lugar del nombre, y en Slack el DNI aparece tapado como "[DNI oculto]".

---
Paulo Flores – AI Automation Avanzado (Coderhouse)
