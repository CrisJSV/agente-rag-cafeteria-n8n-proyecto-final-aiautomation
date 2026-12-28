# Proyecto Final: Agente Autónomo con RAG en n8n — Cafetería de Especialidad

Sistema de automatización diseñado en **n8n** para atender consultas, gestionar reservas/pedidos y orientar a clientes de una **Cafetería de Especialidad**, integrando entradas múltiples, validación de datos, recuperación de contexto con **RAG (Supabase + pgvector)**, herramientas de **Google Sheets** y **Google Calendar**, y control de errores.

## Estructura de la entrega

* `workflow-agente-rag.json`: flujo exportado desde n8n (sin credenciales ni API keys).
* `capturas/canvas.png`: vista general del workflow en el editor de n8n.
* `capturas/ejecucion.png`: evidencia de prueba de ejecución en n8n.
* `README.md`: documentación técnica, ROI, decisiones de arquitectura y System Prompt.

---

## 1. Caso de negocio y ROI estimado

* **Proceso manual actual:** el equipo de barra/atención responde por mensajería preguntas repetitivas (menú, métodos como V60, leches vegetales, horarios, envíos), anota reservas/pedidos en Google Sheets y revisa disponibilidad en Google Calendar.
* **Frecuencia y tiempo estimado:** ~40–60 interacciones diarias (con picos en desayunos y tardes), tomando en promedio 3–5 minutos por consulta/registro (~2,5 a 4 horas/día de atención manual).
* **Por qué automatizar escala mejor:** absorbe picos de consultas 24/7 sin demoras, estandariza respuestas según la documentación oficial y libera al personal para tareas presenciales de mayor valor.
* **Límites del ROI (cuándo deja de convenir):**
  * Reclamos complejos, alergias severas o incidencias de pago donde el error humano/operativo es costoso.
  * Volumen tan bajo (pocas consultas por semana) que el mantenimiento del flujo supera el tiempo ahorrado.
  * Escalamiento masivo con modelos pesados si el hardware o los límites de cuota encarecen más que el soporte humano.

---

## 2. Arquitectura del workflow en n8n

1. **Entradas múltiples:**
   * `Chat Trigger (WhatsApp Sim)`: simula mensajes entrantes de clientes por chat.
   * `Webhook (Formulario)`: recibe solicitudes estructuradas desde un formulario web/externo.
2. **Enriquecimiento y control:**
   * `Merge Entradas` / `Merge Contexto`: unifica señales de entrada y ramas de contexto.
   * `HTTP Request (Clima Santiago)`: consulta contexto climático externo (Open-Meteo).
   * `IF (Validar API)` y `Edit Fields (Contexto OK / Fallback API)`: valida respuesta y normaliza campos antes del agente.
3. **RAG y Vector Store:**
   * `Supabase Vector Store` + `Vector Store Tool (Supabase)` + embeddings: almacena fragmentos (*chunks*) del manual/FAQ de la cafetería con `pgvector` para recuperar contexto relevante en cada consulta.
4. **Agente y salidas:**
   * `AI Agent` con `Window Buffer Memory`, `Google Sheets Tool` y `Google Calendar Tool` para consultar/registrar pedidos o reservas y responder de forma usable.
   * `Error Trigger`: captura fallos no controlados del flujo.

---

## 3. ¿Por qué un AI Agent con RAG y no un nodo de IA simple?

Un nodo de IA simple o consulta estática responde solo con lo que memorizó y puede "inventar" precios, disponibilidad o políticas de la cafetería. Un **AI Agent con RAG** permite:

* Consultar documentos propios del negocio antes de responder (examen a libro abierto).
* Mantener memoria conversacional breve (`Window Buffer Memory`).
* Decidir cuándo usar herramientas (`Vector Store Tool`, `Google Sheets Tool`, `Google Calendar Tool`) o escalar a un humano.

---

## 4. Decisión de modelo: Local (Ollama) vs. Nube

* **Elección declarada para el diseño:** **modelo local vía Ollama** para el agente principal.
* **Justificación:**
  * **Costo:** \$0 por request/token una vez descargado el modelo, ideal para evitar cargos por uso.
  * **Privacidad:** evita enviar consultas o datos de clientes a terceros externos.
  * **Independencia:** reduce dependencia de cuotas o caídas de proveedores externos (asumiendo como contrapartida los requisitos de RAM/VRAM y latencia del hardware local).
* **Nota de implementación en prueba:** durante la prueba gratuita en **n8n Cloud** (donde no se conecta directamente un `localhost` de Ollama sin túneles ni se cargó saldo de API de pago), el flujo queda exportado con su estructura completa y credenciales pendientes de conectar en el entorno final. *(Regla RAG: si se usa embeddings locales o de otro proveedor, la tabla/dimensión vectorial en Supabase debe coincidir entre ingesta y consulta).*

---

## 5. Manejo de errores y casos límite

1. **Fallo o timeout de API externa (`HTTP Request` / `IF (Validar API)`):** si la API de clima no responde o devuelve un estado distinto de OK, la rama `Fallback API` asigna `temperatura_santiago = no_disponible` y `estado_clima = fallback_sin_clima` para no romper el flujo.
2. **Ambigüedad, datos incompletos o credenciales/servicios no disponibles:** el System Prompt prohíbe inventar precios o confirmaciones y exige marcar `PENDIENTE_REVISION` / derivar a un barista humano; además, `Error Trigger` centraliza errores de ejecución.

---

## 6. System Prompt del agente

```text
Eres el asistente de atención y reservas de una cafetería de especialidad.
- Responde de forma breve, clara y cordial, apta para WhatsApp.
- Usa SIEMPRE la herramienta RAG (Supabase Vector Store) para consultar precios, orígenes, leches vegetales, envíos y políticas.
- Si el cliente pide reserva o pedido completo con fecha/hora, verifica y registra usando Google Calendar / Google Sheets.
- Si falta información clave o el caso es ambiguo/reclamo, NO inventes ni confirmes: marca estado PENDIENTE_REVISION y deriva a un barista humano.
```

---

## 7. Capturas de evidencia

### Canvas del workflow en n8n
![Canvas del workflow en n8n](capturas/canvas.png)

### Ejecución de prueba en n8n
![Ejecución de prueba en n8n](capturas/ejecucion.png)
