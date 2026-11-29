# Torre de Fletes · Entregas del curso AI Automation Avanzado (Coderhouse)

Facundo Zavalla

En este repo subo los workflows de n8n que el curso pide entregar por GitHub. Todos son parte del mismo proyecto, la **Torre de Fletes**: un sistema de agentes para la logística de granos de *Cosecha Global S.A.*, una empresa ficticia que mueve camiones y tren hacia los puertos del Gran Rosario, Bahía Blanca y Buenos Aires.

La empresa no existe y todos los datos son sintéticos. La base completa está en [`datos/`](datos/) para poder probar el flujo. Las tarifas de referencia parten de la tabla pública de FETRA (enero 2026) y se comparan con las de CATAC (abril 2026) y FADEEAC (octubre 2026).

| Pre-entrega | Archivo | Qué hace |
|---|---|---|
| 1. Agente autónomo básico funcional | [`checkpoint1_facundo_zavalla.json`](checkpoint1_facundo_zavalla.json) | Asesor de costo logístico para el área Comercial |

---

## Pre-entrega 1: Asesor de costo logístico

### El problema

Un comprador de granos necesita saber cuánto cuesta traer la mercadería desde cada origen para fijar el precio al productor. Hoy esa respuesta sale de varias planillas y de preguntarle a Logística. El agente responde en el chat con el costo por tonelada, el costo del camión completo, la comparación camión contra tren y los adicionales que pueden aparecer (desvíos, estadías, rechazos, falso flete).

Ejemplos de preguntas que responde:

- ¿Cuánto cuesta un camión completo de 30 t desde Corral de Bustos al puerto de Rosario?
- ¿Cuánto se paga un desvío de 30 km de planta a una acondicionadora?
- Me rechazaron un camión por humedad, ¿cuánto cuesta la vuelta a origen y quién la paga?

### Cómo funciona

```
Chat Comercial ─► Preparar consulta ─► Asesor de costo logístico (AI Agent)
                                         │  modelos: Gemini (principal) + Groq (respaldo)
                                         │  memoria: últimos 10 mensajes
                                         │  tools: consultar_corredores · consultar_reglas
                                         │
                       salida OK ────────┼─► Log de finalización (Slack) ─► Registrar consulta (Sheets) ─► Respuesta al chat
                       salida de error ──┴─► Mensaje de error ─► Alerta de error (Gmail) ─► Registrar error (Sheets) ─► Respuesta de error al chat
```

| Nodo | Para qué está |
|---|---|
| Chat Comercial | Disparador. El comprador escribe la consulta. |
| Preparar consulta | Le pone a cada consulta un ID (`TF-aaaammdd-hhmmss`) y la hora, para poder seguirla en los logs. |
| Asesor de costo logístico | AI Agent en modo Tools Agent. Decide qué hoja consultar, hace la cuenta y arma la respuesta. Tope de **6 iteraciones**. |
| Gemini (principal) y Groq (respaldo) | Si el primer modelo falla, el agente sigue con el segundo sin que el usuario lo note. |
| Memoria del chat | Recuerda la conversación para preguntas de seguimiento ("¿y en bitrén?"). |
| consultar_corredores | Tool lateral de Google Sheets. Lee 123 corredores con costo por tonelada en camión, bitrén y tren. |
| consultar_reglas | Tool lateral de Google Sheets. Lee 30 reglas de adicionales: corta distancia, desvíos, estadía, rechazos, falso flete, tipo de camión. |
| Log de finalización (Slack) | Avisa "Tarea completada" en el canal de logs con el ID, las herramientas que usó el agente y el inicio de la respuesta. |
| Registrar consulta (Sheets) | Deja cada consulta en la hoja `log_consultas` como registro de auditoría. |
| Rama de error | Si fallan los dos modelos o una herramienta, manda un mail con el detalle técnico, lo registra en la misma hoja y le contesta al usuario un mensaje claro con el ID para reclamar. |

### Checklist de la consigna

| Pedido de la consigna | Dónde está |
|---|---|
| Chat Trigger o Webhook | Nodo `Chat Comercial` |
| AI Agent en modo Tools Agent | Nodo `Asesor de costo logístico` |
| Límite de iteraciones entre 5 y 10 | Opciones del agente: `Max Iterations = 6` |
| System Prompt modular | Opciones del agente: Rol, Ámbito, Objetivo, Herramientas, Reglas (con lo que no puede hacer) y Escalamiento |
| Tool lateral con descripción extensa | `consultar_corredores` y `consultar_reglas`, conectadas al costado del agente, con descripciones de más de 1.300 caracteres |
| Log de finalización en Slack o Gmail | `Log de finalización (Slack)` en la salida OK y `Alerta de error (Gmail)` en la salida de error |
| Log automático de auditoría | `Registrar consulta (Sheets)` y `Registrar error (Sheets)` |
| Prueba manual en verde | Probado con Execute Workflow sobre las tres preguntas de ejemplo |

**Sobre el modelo.** La consigna menciona OpenAI o Anthropic. Usé Gemini con Groq de respaldo porque tienen capa gratuita y el curso acepta cualquier modelo. Para cambiarlo alcanza con reemplazar el nodo del modelo por el de OpenAI o Anthropic; el resto del flujo no cambia.

### Cómo importarlo

1. En n8n: **Workflows → Import from File** y elegir `checkpoint1_facundo_zavalla.json`.
2. Crear y asignar estas credenciales (en el archivo vienen vacías, marcadas como `(configurar)`):
   - Google Gemini (PaLM) API
   - Groq API
   - Google Sheets OAuth2
   - Slack OAuth2
   - Gmail OAuth2
3. Subir [`datos/torre_de_fletes.xlsx`](datos/torre_de_fletes.xlsx) a Google Drive y abrirlo como Hoja de cálculo de Google (**Archivo → Guardar como Hojas de cálculo de Google**). Después elegir esa planilla en los cuatro nodos de Google Sheets. El agente lee `corredores_agente` y `reglas_negocio`, y el flujo escribe en `log_consultas`.
4. Elegir el canal de Slack en `Log de finalización (Slack)` y el destinatario en `Alerta de error (Gmail)`.
5. Abrir el chat del workflow y probar con alguna de las preguntas de arriba.

### Seguridad

El archivo no tiene credenciales, IDs de planillas, canales ni mails reales: todos esos valores aparecen como `REDACTADO` o con un mail de ejemplo. Tampoco tiene datos de prueba guardados (`pinData` vacío).

### Datos de prueba

`datos/torre_de_fletes.xlsx` tiene 16 hojas inventadas: 123 corredores, 30 reglas de adicionales, 40 transportistas, pedidos y viajes de marzo a julio de 2026, y la comparación de tablas de tarifa. Para la PE1 alcanzan las tres hojas que nombra el paso 3; el resto se usa en las próximas pre-entregas.
