# Proyecto Final Integrador: sistema agéntico de Gran Central

Proyecto final del curso AI Automation Avanzado (Coderhouse, cohorte 2026), realizado por Martín Cocco.

Esta carpeta reúne la versión final del sistema: los siete workflows de n8n listos para importar, la Documentación Maestra del Sistema Agéntico (DMSA) en PDF y los diagramas. Las carpetas de los checkpoints, en la raíz del repositorio, quedan como historial de cómo se llegó hasta acá.

## Índice

1. [Qué resuelve](#qué-resuelve)
2. [Contenido de la carpeta](#contenido-de-la-carpeta)
3. [Arquitectura](#arquitectura)
4. [Estructura de nodos del workflow principal](#estructura-de-nodos-del-workflow-principal)
5. [Supervisor de calidad (AI as a Judge)](#supervisor-de-calidad-ai-as-a-judge)
6. [Contratos de datos de los Workers](#contratos-de-datos-de-los-workers)
7. [Cómo importar el proyecto](#cómo-importar-el-proyecto)
8. [Credenciales necesarias](#credenciales-necesarias)
9. [Parámetros y variables](#parámetros-y-variables)
10. [Tablas y bases de datos](#tablas-y-bases-de-datos)
11. [Cómo probarlo](#cómo-probarlo)
12. [Resultados en producción](#resultados-en-producción)
13. [Seguridad y privacidad](#seguridad-y-privacidad)

## Qué resuelve

Gran Central es una mueblería de Córdoba que fabrica muebles a medida. El sistema atiende a los clientes por tres canales (Telegram por texto, notas de voz y una casilla de soporte por email), responde solo con información oficial (manual de políticas y catálogo), registra presupuestos y reclamos sin duplicarlos y somete cada respuesta a un supervisor de calidad automático antes de enviarla o registrarla. Cuando el supervisor detecta un riesgo, decide una persona del equipo desde Telegram.

## Contenido de la carpeta

| Archivo | Qué es |
|---|---|
| `Cocco_Martin_ProyectoFinal_AI_Experto.pdf` | Documentación Maestra del Sistema Agéntico (DMSA): arquitectura, auditoría y ROI |
| `workflows/01_gran_central_sistema_agentico.json` | Workflow principal (Manager): entrada por webhook y casilla de soporte, memoria, clasificación, rutas, respuesta y auditoría |
| `workflows/02_supervisor_ai_as_a_judge.json` | Sub workflow del supervisor de calidad |
| `workflows/03_worker_presupuestos.json` | Worker que calcula y registra presupuestos en Notion |
| `workflows/04_worker_reclamos.json` | Worker que verifica el pedido y registra reclamos en Notion |
| `workflows/05_tool_buscar_politicas.json` | Búsqueda en el manual (Pinecone) con Top-K y umbral de relevancia |
| `workflows/06_alertas_errores_del_sistema.json` | Error workflow: alerta por Slack y Telegram ante cualquier falla |
| `workflows/07_ingesta_manual.json` | Carga del manual en la base de conocimiento (formulario, LlamaParse y Pinecone) |
| `diagramas/` | Arquitectura, recorrido del traceId y umbrales del supervisor |

El manual de políticas que alimenta la base de conocimiento está en `../checkpoint5/Manual_Politicas_GranCentral_v1.docx`.

## Arquitectura

![Arquitectura](diagramas/arquitectura.png)

El sistema sigue el patrón Manager y Workers con módulos independientes:

- **Entrada asincrónica.** `Webhook – Solicitud entrante` recibe el mensaje de Telegram (POST, autenticación por header con la clave secreta) y responde 202 al instante. El resto del proceso sigue en segundo plano.
- **Identidad y duplicados.** `Code – Normalizar mensaje y traceId` asigna el traceId `grancentral-{executionId}-{índice}` y los metadatos (environment, canal, versión). `Remove Duplicates – Mensaje ya procesado` descarta un update_id que ya llegó.
- **Memoria de largo plazo.** Airtable (tabla Sesiones) guarda por cliente el estado del caso, los datos clave y un resumen que rehace gpt-4o-mini cuando la charla supera los cinco mensajes.
- **Manager.** `AI Agent – Calificador de consultas` (gpt-4o) consulta el catálogo en Notion y el manual con `buscar_politicas_gran_central`, y devuelve una salida estructurada: intent, riesgo, datos completos, fuente y respuesta al cliente.
- **Supervisor.** Toda respuesta pasa por `Supervisor – AI as a Judge` antes de enviarse o registrarse, en las tres rutas (texto, voz y email).
- **Workers.** Presupuestos y Reclamos reciben un contrato cerrado, controlan el traceId para no duplicar y devuelven siempre el mismo formato.
- **Salida.** Telegram (texto o audio), borrador de Gmail en el mismo hilo, contacto en HubSpot y aviso a Slack.
- **Auditoría.** Una fila por solicitud en la tabla Auditoría de Airtable, sin datos personales.
- **Fallas.** Nueve puntos críticos con salida de error hacia `Set – Falla controlada`: aviso al cliente, fila FALLA en la auditoría y `Stop and Error`, que dispara el workflow de alertas.

![Recorrido del traceId](diagramas/traza.png)

## Estructura de nodos del workflow principal

| Tramo | Nodos |
|---|---|
| Entrada Telegram | Webhook – Solicitud entrante, Code – Normalizar mensaje y traceId, Remove Duplicates – Mensaje ya procesado, Config – Parámetros, If – ¿Es audio? |
| Memoria (lectura) | Airtable – Buscar sesión, If – ¿Usuario conocido?, Airtable – Crear sesión, Set – Memoria usuario recurrente, Set – Memoria usuario nuevo, Set – Entrada del Manager |
| Manager | AI Agent – Calificador de consultas con OpenAI Chat Model, Simple Memory, Consultar catálogo, buscar_politicas_gran_central y Parser – Clasificación |
| Riesgo alto | If – Riesgo alto, Telegram – Aprobación supervisor, If – Aprobado, Telegram – Aviso derivación |
| Supervisor y reintento | Execute – Supervisor Juez, If – ¿Reintentar?, Set – Reintento |
| Derivación | If – Datos completos, Switch – Intención, Set – Datos reclamo, Set – Datos presupuesto, Execute – Worker Reclamos, Execute – Worker Presupuestos, Telegram – Aviso supervisor, Telegram – Resultado al cliente, Telegram – Responder al cliente |
| Auditoría y memoria (escritura) | Code – Armar registro de auditoría, Airtable – Registrar auditoría, Set – Memoria a guardar, If – ¿Más de 5 mensajes?, Resumen – GPT-4o-mini, Airtable – Guardar resumen, Airtable – Guardar memoria |
| Voz | Telegram – Descargar audio, Whisper – Transcribir audio, If – ¿Transcripción válida?, AI Agent – Asistente de voz, Set – Recorte de voz, Execute – Supervisor Juez (voz), ElevenLabs – Generar voz, Telegram – Responder con audio, Code – Auditoría voz, Airtable – Registrar auditoría (voz) |
| Email | Gmail – Casilla de soporte, Code – traceId email, Remove Duplicates – Mail ya procesado, If – ¿Es respuesta automática?, AI Agent – Soporte email, Set – Limpieza de payload, If – ¿Email válido?, Execute – Supervisor Juez (email), HubSpot (buscar, actualizar o crear), Gmail – Crear borrador, Slack – Aviso a operaciones, Code – Auditoría email, Airtable – Registrar auditoría (email) |
| Falla controlada | Set – Falla controlada, Telegram – Aviso de falla al cliente, Code – Auditoría falla, Airtable – Registrar auditoría (falla), Stop and Error – Falla registrada |

## Supervisor de calidad (AI as a Judge)

![Umbrales del supervisor](diagramas/juez.png)

`Juez – Exactitud factual` (gpt-4o, temperatura 0, máximo 300 tokens) compara la respuesta propuesta contra la memoria del cliente y los fragmentos que usó el agente, y devuelve un JSON validado por esquema:

```json
{ "exactitud_factual": 5, "estado_veredicto": "APROBADO", "categoria_error": "ninguno", "critica": "" }
```

| Exactitud | Veredicto | Qué hace el sistema |
|---|---|---|
| 4 o 5 | APROBADO | Envía, registra y audita |
| 2 o 3 | CORREGIR | Devuelve la crítica al Manager, hasta `max_intentos` (2) |
| 1, o promesa no permitida, datos de otros clientes o tema legal | ESCALAR | Revisión humana por Telegram: Enviar al cliente o Derivar a asesor |
| Sin JSON válido | ESCALAR (error_del_juez) | Revisión humana |

`Switch – Veredicto` exige veredicto APROBADO y exactitud mayor o igual a 4 al mismo tiempo para dejar salir la respuesta. Si el supervisor deriva, el cliente recibe un texto seguro y no se registra nada en Notion. El prompt completo del supervisor y del Manager está en el Anexo A de la DMSA.

## Contratos de datos de los Workers

Presupuestos, entrada:

```json
{ "producto": "Mesa de comedor", "material": "Roble", "medida_m": 1.6, "cantidad": 1, "nombre": "Juan", "traceId": "grancentral-444-0" }
```

Reclamos, entrada:

```json
{ "numero_pedido": "GC-1003", "motivo": "Defecto de fabricación", "traceId": "grancentral-449-0" }
```

Salida de ambos, en éxito y en error:

```json
{ "status": "success", "worker": "reclamos", "message": "Registramos tu reclamo por el pedido GC-1003.", "data": { "numero_pedido": "GC-1003", "motivo": "Defecto de fabricación", "estado": "Pendiente" } }
{ "status": "error", "worker": "presupuestos", "message": "No encontramos el producto Sillón en nuestro catálogo." }
```

Si el traceId ya está registrado, los Workers devuelven lo existente (`ya_registrado: true` en presupuestos) y no crean otra ficha. Valores de `motivo`: Demora en entrega, Daño en el envío, Defecto de fabricación, Medida incorrecta, Otro.

## Cómo importar el proyecto

1. Crear las credenciales de la tabla siguiente en n8n, con esos mismos nombres.
2. Importar primero los sub workflows, en este orden: `05_tool_buscar_politicas`, `02_supervisor_ai_as_a_judge`, `03_worker_presupuestos`, `04_worker_reclamos` y `06_alertas_errores_del_sistema`. Publicar cada uno.
3. Importar `01_gran_central_sistema_agentico`. En cada nodo Execute (Supervisor Juez, Worker Reclamos, Worker Presupuestos) y en las tools del Manager, volver a elegir el sub workflow de la lista.
4. En Settings de cada workflow, elegir `Alertas – Errores del sistema` como Error Workflow.
5. En `Config – Parámetros`, reemplazar `ID_CHAT_SUPERVISOR` por el chat de Telegram del responsable. En el Gmail Trigger y en el flujo de alertas, reemplazar los valores de ejemplo de email e instancia.
6. Importar `07_ingesta_manual`, abrir el formulario y subir el manual (versión 1.0). Verificar en Pinecone el índice `gran-central-manual`, namespace `politicas`.
7. Publicar el workflow principal y registrar la Production URL del webhook en Telegram con `setWebhook`, enviando la clave secreta en `secret_token` (solo letras, números, guion bajo y guion). La clave también va en la credencial Header Auth del webhook con el nombre `X-Telegram-Bot-Api-Secret-Token`.

## Credenciales necesarias

| Nombre en n8n | Servicio | Para qué | Plan usado |
|---|---|---|---|
| OpenAI – Gran Central | OpenAI | gpt-4o, gpt-4o-mini, Whisper y text-embedding-3-small | Saldo prepago con recarga automática apagada |
| Telegram account | Telegram Bot API | Respuestas, audios y aprobaciones | Gratuito |
| Header Auth del webhook | n8n | Validar la clave secreta de Telegram | Incluido |
| Notion Grancentral | Notion (OAuth2) | Catálogo, materiales, pedidos, presupuestos y reclamos | Gratuito |
| Airtable | Airtable (token personal) | Memoria y auditoría | Gratuito |
| Gran Central Pinecone | Pinecone | Base vectorial del manual | Starter gratuito |
| Gmail | Gmail (OAuth2) | Casilla de soporte y borradores | Gratuito |
| HubSpot | HubSpot | Contactos del CRM | Gratuito |
| Slack | Slack | Avisos y alertas a #operaciones-gran-central | Gratuito |
| ElevenLabs | ElevenLabs | Respuesta en audio | Gratuito |
| Groq account | Groq | Borrador del presupuesto (gpt-oss-120b) | Gratuito |
| LlamaCloud | LlamaParse | Lectura del manual en la ingesta | Gratuito |

Ningún archivo de esta carpeta contiene claves: n8n exporta solo el nombre y el id de cada credencial.

## Parámetros y variables

| Dónde | Parámetro | Valor |
|---|---|---|
| Config – Parámetros | arquitectura | A (Manager con gpt-4o) o B (gpt-4o-mini) |
| Config – Parámetros | max_intentos | 2 |
| Config – Parámetros | modo_prueba | NORMAL. CORREGIR y ESCALAR solo para probar el supervisor |
| Config – Parámetros | chat_supervisor | Chat de Telegram del responsable |
| Code de entrada | environment | produccion o pruebas |
| Config – Parámetros RAG | top_k / min_score | 4 / 0,30 |
| Pinecone | índice / namespace | gran-central-manual / politicas |
| OpenAI Chat Model (Manager) | temperatura / tokens / iteraciones | 0,2 / 800 / 5 |
| OpenAI – Juez | temperatura / tokens | 0 / 300 |
| Reintentos | Retry On Fail | 3 intentos cada 2000 ms, solo en operaciones idempotentes |

## Tablas y bases de datos

**Airtable, base Gran Central – Memoria**

- `Sesiones`: Session_ID, Nombre, Estado del caso, Datos clave, Resumen consolidado, Mensajes, Fecha de actualización.
- `Auditoría`: traceId (principal), executionId, Fecha, canal, intent, ruta, riesgo, veredicto, exactitud, categoría, intento, acción humana, durationMs, sessionPresent, environment, metadataVersion, metadata_json, más cuatro fórmulas para el tablero (% aprobado, % intervención humana, % falla, segundos sin espera humana). No guarda nombre, email, chat ni texto del cliente.

**Notion**

- `Catálogo`: Producto, Precio base, Unidad de precio, Plazo de fabricación (días).
- `Materiales`: Material, Recargo.
- `Pedidos`: N° pedido y datos del pedido (el Worker Reclamos lo busca por número).
- `Presupuestos`: número, Producto, Material, Medidas, Cantidad, Total, Estado de aprobación, Borrador IA, traceId.
- `Reclamos`: título, Motivo, Estado, Gravedad, Pedido, traceId.

## Cómo probarlo

| Caso | Mensaje | Resultado esperado |
|---|---|---|
| Consulta con el manual | ¿Qué días y en qué horario atiende el showroom? | Respuesta con el horario y fuente sección 1.2, APROBADO |
| Sin cobertura | ¿Fabrican muebles de exterior en hierro forjado? | Empieza con "No sé." y ofrece un asesor |
| Presupuesto | Mesa de comedor de roble de 1,6 m, 1 unidad, con email | Una sola ficha en Presupuestos |
| Reclamo | Pedido GC-1003 con un cajón que no cierra, con email | Una sola ficha en Reclamos |
| Riesgo alto | Amenaza de denuncia y pedido de reembolso | Aprobación del responsable por Telegram |
| Supervisor corrige | modo_prueba CORREGIR y una consulta de garantía | CORREGIR, reintento y APROBADO |
| Supervisor escala | modo_prueba ESCALAR y una consulta de seña | ESCALAR y revisión humana |
| Voz | Nota de voz con una consulta de envío | Respuesta en audio |
| Email | Mail a la casilla de soporte con una consulta de garantía | Borrador en el mismo hilo y aviso en Slack |

## Resultados en producción

Batería del 03/12/2026, 14 solicitudes auditadas: 11 aprobadas por el supervisor sin intervención (78,6 %), 2 frenadas y resueltas por una persona (14,3 %) y 1 falla técnica con aviso y alerta (7,1 %). Exactitud promedio 4,4 de 5 y tiempo medio de 8,8 segundos sin espera humana. El detalle de cada caso, los JSON del supervisor y el análisis de costos están en la DMSA.

## Seguridad y privacidad

- Las claves viven solo en el gestor de credenciales de n8n.
- Los JSON se exportaron sin datos fijados de prueba (pinData vacío) y con los datos personales reemplazados por valores de ejemplo.
- La auditoría y las alertas no guardan datos del cliente.
- En producción, el workflow guarda solo las ejecuciones con error.
