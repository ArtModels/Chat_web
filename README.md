# WPOOL: Sistema Inteligente de Captura e Integración de Leads

¡Bienvenido al repositorio oficial del **Asistente Virtual e Integración LLM de WPOOL**!

Este proyecto implementa una solución empresarial automatizada y de alta fidelidad diseñada sobre **n8n** para digitalizar, calificar e integrar leads de construcción y mantenimiento de albercas de punta a punta.

---

## 🚀 Funcionalidades Principales

El sistema ofrece una experiencia de usuario de nivel premium estructurada en una tubería de entrada doble (Dual-Entry Pipeline):

```
                       ┌─────────────────────────┐
                       │    Cliente Potencial    │
                       └────────────┬────────────┘
                                    │
                    ¿Qué canal prefiere registrar?
                                    │
                  ┌─────────────────┴─────────────────┐
                  ▼                                   ▼
        [ Canal Conversacional ]            [ Canal Transaccional ]
          Chat Interactivo 7 Pasos             Formulario Web Rápido
          (AI Agent + GPT-4o-Mini)             (n8n Form Trigger)
                  │                                   │
                  └─────────────────┬─────────────────┘
                                    ▼
                      ┌───────────────────────────┐
                      │ Capa JS: Pulido y Filtro  │
                      │  (Normaliza Tel/Email)    │
                      └─────────────┬─────────────┘
                                    ▼
                      ┌───────────────────────────┐
                      │   CRM: Google Sheets      │
                      │  (Append/Update por ID)   │
                      └─────────────┬─────────────┘
                                    ▼
                  ┌─────────────────┴─────────────────┐
                  ▼                                   ▼
            [ Gmail Alert ]                  [ Telegram Alert ]
         Notificación a Ventas              Push instantáneo a Ventas
```

1. **Canal A: Chat Conversacional Interactivo (Agente LLM)**
   - Guiado paso a paso en **7 etapas estrictas** con indicadores visuales `[Paso X de 7]`.
   - Adherencia total al alcance: Bloqueo estricto de cotización de precios directa e información técnica avanzada.
   - Advertencia inteligente de viabilidad geográfica (políticas especiales para zonas con traslado como Chapala/Ajijic).
   - Generación de bloque de metadatos oculto (`<!--WPOOL_DATA:...-->`) al finalizar la precalificación.

2. **Canal B: Formulario Web Rápido (Transaccional)**
   - Formulario autoalojado en n8n para usuarios que desean cotizaciones instantáneas y sin interacción de chat.
   - Campos de validación estricta y menús desplegables para mitigar errores de captura.

3. **Procesamiento de Datos y Sincronización CRM**
   - Sanitización con Javascript: Capitaliza nombres/municipios, purga teléfonos a 10 dígitos y normaliza correos electrónicos.
   - **Base de Datos CRM (Google Sheets):** Inserta o actualiza el registro en tiempo real indexando por ID conversacional para evitar duplicados.
   - **Notificaciones Omni-canal:** Envío automático de correo consolidado por **Gmail** al equipo de ventas y mensaje instantáneo vía push a **Telegram** con los detalles y la urgencia del lead.

---

## 📁 Estructura de Documentación del Proyecto

Para facilitar la evaluación de este proyecto en conformidad con la **Rúbrica LLM**, la documentación ha sido segmentada de forma especializada:

* 📘 **[Documento de Arquitectura y Decisiones de Diseño](/N8N/ARQUITECTURA.md):** Contiene el diagrama Mermaid técnico completo del sistema, justificación exhaustiva de herramientas (n8n, PostgreSQL, GPT-4o-Mini) y análisis detallado de trade-offs de arquitectura.
* 📕 **[Estrategia de Evaluación y Calidad del LLM (Q&A)](N8N/EVALUACION.md):** Detalla el **Golden Set de 8 Casos de Prueba** (Happy Path, Inyección de Prompts, Límites de Cobertura, Fuga de Precios), las aserciones lógicas del sistema y la plantilla del framework automatizado **LLM-as-a-Judge**.

---

## 🛠️ Guía de Despliegue e Instalación

Sigue estos pasos para reproducir e implementar el flujo completo en tu propia instancia de n8n:

### 1. Importación del Flujo
1. Abre tu panel de control de **n8n**.
2. Haz clic en **Añadir Flujo** (Add Workflow) -> **Importar desde Archivo** (Import from File).
3. Selecciona el archivo **[Chat_web.json](/N8N/Chat_web.json)** de este repositorio.

### 2. Configuración de Credenciales
El flujo requiere las siguientes credenciales activas en tu instancia de n8n:

* **OpenAI API:** Configurada en el nodo `OpenAI Chat Model` (utiliza el modelo `gpt-4o-mini`).
* **PostgreSQL:** Configurada en el nodo `Postgres Chat Memory` para persistir las conversaciones de los chats de forma duradera.
* **Google Sheets:** Autorización OAuth2 configurada en los nodos `Google Sheets` y `Google Sheets1` con permisos de edición sobre la hoja de cálculo del CRM.
* **Gmail:** Autorización OAuth2 para enviar correos transaccionales desde el buzón de ventas oficial hacia `wpoolmx@gmail.com`.
* **Telegram API:** Token de Bot configurado en los nodos `Send a text message` y `Send a text message1` apuntando al canal de chat de ventas mediante el chatId `88*******`.

---

## 📊 Especificación de Datos del CRM

La hoja de cálculo de Google Sheets (**CRM Wpool**) debe contar exactamente con las siguientes columnas en su primera pestaña (`Hoja 1`):

| Columna | Tipo de Dato | Propósito | Ejemplo / Formato |
| :--- | :--- | :--- | :--- |
| **ID** | Texto | Identificador único del lead (Clave Primaria). | `CHAT-92384721` o `FORM-19283742` |
| **Nombre** | Texto | Nombre completo del prospecto en formato título. | `Juan Pérez Ramírez` |
| **correo** | Texto | Dirección de correo electrónico saneada en minúsculas. | `juan.perez@gmail.com` |
| **whtsapp** | Texto | Número telefónico numérico a 10 dígitos. | `3312345678` |
| **urgencia** | Texto | Prioridad de inicio del proyecto elegida por el cliente. | `Inmediata (esta semana)` |
| **localidad** | Texto | Ubicación física de la obra. | `Zapopan` |
| **historial** | Texto | Resumen contextual del proyecto o bitácora de registro. | `Construcción de alberca 6x4, área jardín.` |
| **Necesidad** | Texto | Tipo de servicio requerido. | `Construcción de alberca` |
| **horario_contacto** | Texto | Horario de preferencia de llamada indicado por el lead. | `Por la tarde` |

---

## 🎯 Verificación del Sistema

El comportamiento de este flujo ha sido evaluado exitosamente contra el **Golden Set** de pruebas unitarias y conversacionales. Para conocer a detalle la matriz de validaciones de comportamiento y cómo auditamos las respuestas automáticas para certificar que el modelo no divulgue información prohibida, consulta el documento **[EVALUACION.md](/N8N/EVALUACION.md)**.
