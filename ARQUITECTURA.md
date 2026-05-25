# Arquitectura del Sistema y Decisiones de Diseño

Este documento presenta las especificaciones de arquitectura, flujo de datos y decisiones de ingeniería tomadas para el desarrollo del sistema inteligente de captura e integración de leads para **WPOOL**. 

El sistema cuenta con un canal doble de entrada (**Conversacional vía Chat** y **Formulario Web**), normaliza automáticamente la información mediante motores de ejecución de Javascript y sincroniza los datos en tiempo real hacia una hoja de cálculo Google Sheets (CRM), enviando alertas instantáneas a través de Gmail y Telegram.

---

## 1. Diagrama de Arquitectura de la Solución

El flujo completo del sistema se detalla en el siguiente diagrama, mostrando la separación entre el canal conversacional y el canal transaccional (formulario):

```mermaid
graph TD
    %% Estilos de Nodos
    classDef trigger fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;
    classDef process fill:#cce5ff,stroke:#004085,stroke-width:2px,color:#004085;
    classDef database fill:#fff3cd,stroke:#856404,stroke-width:2px,color:#856404;
    classDef integration fill:#f8d7da,stroke:#721c24,stroke-width:2px,color:#721c24;

    %% CANAL CONVERSACIONAL (CHAT)
    subgraph Chat_Channel ["Canal Conversacional (Chat Integrado)"]
        T1["LangChain Chat Trigger<br/>(Interface Pública Chat)"]:::trigger
        Agent["AI Agent<br/>(LangChain Agent)"]:::process
        Model["GPT-4o-Mini<br/>(OpenAI Chat Model)"]:::process
        Memory[("Postgres Chat Memory<br/>(Historial de 20 mensajes)")]:::database
    end

    %% CANAL TRANSACCIONAL (FORMULARIO WEB)
    subgraph Form_Channel ["Canal Transaccional (Formulario)"]
        T2["Form Trigger<br/>(Webhook n8n /form/...)"]:::trigger
        CleanForm["JS: Pulir JSON (Formulario)<br/>(Normalización de campos)"]:::process
    end

    %% PROCESAMIENTO CONVERSACIONAL Y EXTRACTOR
    subgraph Processing ["Procesamiento y Extracción de Datos"]
        Cond{"¿Tiene Bloque<br/>de Datos?"}:::process
        CleanChat["JS: Pulir JSON (Chat)<br/>(Normalización de campos)"]:::process
        RetAgent["Retornar Respuesta Agent<br/>(Conversación fluida)"]:::process
        RetFarewell["Retornar Despedida<br/>(Limpia payload XML)"]:::process
    end

    %% SINK/INTEGRACIONES
    subgraph Integrations ["Capa de Integración y Notificaciones"]
        Sheets CRM[("Google Sheets CRM<br/>(Append/Update por ID)")]:::database
        Gmail["Gmail Alert<br/>(Notificación a ventas)"]:::integration
        Telegram["Telegram Alert<br/>(Alerta instantánea)"]:::integration
    end

    %% Flujos Chat
    T1 --> Agent
    Model <--> Agent
    Memory <--> Agent
    Agent --> Cond
    
    %% Condicional
    Cond -- "No (Conversación en curso)" --> RetAgent
    Cond -- "Sí (Cierre de captura)" --> CleanChat
    
    %% Flujo Datos Limpios Chat
    CleanChat --> Sheets CRM
    Sheets CRM --> Gmail & Telegram
    Gmail --> RetFarewell

    %% Flujos Formulario
    T2 --> CleanForm
    CleanForm --> Sheets CRM
    
    %% Aplicar clases
    class T1,T2 trigger;
    class Agent,Model,CleanForm,CleanChat,Cond,RetAgent,RetFarewell process;
    class Memory,Sheets CRM database;
    class Gmail,Telegram integration;
```

---

## 2. Justificación del Stack Tecnológico

La elección de los componentes del stack responde a la necesidad de construir una solución robusta, escalable y mantenible en tiempo récord para un perfil empresarial:

### A. Motor de Orquestación: n8n
* **¿Por qué n8n?** En lugar de desarrollar un backend personalizado en Python (FastAPI) o Node.js, se optó por **n8n** debido a su capacidad para integrar de forma visual pero potente múltiples APIs de terceros (Google Sheets, Gmail, Telegram) y frameworks de IA (LangChain).
* **Beneficios clave:**
  - **Mantenimiento simplificado:** Facilidad para cambiar o agregar nuevas integraciones (ej. HubSpot, Slack, WhatsApp) de forma gráfica.
  - **Manejo de Errores e Infraestructura:** Orquestación nativa de colas de ejecución, reintentos y persistencia visual del flujo.
  - **Seguridad:** Gestión centralizada de credenciales con encriptación nativa en base de datos.

### B. Agente Inteligente: LangChain + GPT-4o-Mini
* **¿Por qué un Agente LangChain?** A diferencia de una llamada estructurada lineal a la API de OpenAI, un agente conversacional permite gestionar de manera adaptativa desviaciones en la conversación (charlas triviales, preguntas fuera de cobertura, objeciones) y guiar de manera coherente al usuario a través de los **7 pasos estructurados**.
* **¿Por qué GPT-4o-Mini?**
  - **Costo-Eficiencia:** Reducción drástica del costo por token en comparación con GPT-4o, manteniendo un excelente entendimiento del contexto y del lenguaje natural.
  - **Velocidad de Respuesta:** Latencia extremadamente baja, crítica para no deteriorar la experiencia conversacional en tiempo real (Chat UI).
  - **Instrucción Estricta:** Demuestra una adherencia superior en el seguimiento de reglas y en la inyección de formatos estructurados.

### C. Persistencia Conversacional: Postgres Chat Memory
* **¿Por qué PostgreSQL?** Al integrar un bot de producción, la memoria local en el servidor (`In-Memory`) es altamente volátil (se pierde al reiniciar n8n o la sesión del contenedor). **PostgreSQL** garantiza persistencia duradera, robustez transaccional y facilita auditorías posteriores del histórico conversacional.
* **Ventana de Contexto (20 mensajes):** Ofrece un equilibrio perfecto para recordar toda la conversación actual de precalificación sin saturar la ventana de contexto del LLM, optimizando el costo por llamada.

---

## 3. Decisiones Críticas de Diseño

### 1. El truco del "Hidden JSON Payload" (`<!--WPOOL_DATA:...-->`)
> [!NOTE]
> **El Desafío:** Los modelos LLM en modo conversacional tienden a fallar aleatoriamente si se les obliga a retornar un JSON puro al final de una larga plática interactiva, o a menudo muestran la estructura técnica de datos directamente en el chat, asustando al usuario final.
>
> **La Solución:** Instruir al Agente de IA para que, **únicamente al concluir el Paso 7**, inyecte silenciosamente al final de su mensaje un bloque estructurado en formato de comentario HTML:
> `<!--WPOOL_DATA:{"nombre":"...","whatsapp":"...","correo":"...","ubicacion":"...","interes":"...","urgencia":"...","horario":"...","detalles":"..."}:WPOOL_DATA-->`
> 
> De esta forma:
> - **El usuario no ve nada técnico** en el frontend porque los navegadores y visualizadores de chat interpretan el comentario HTML como elemento oculto.
> - **El motor de n8n** evalúa la cadena mediante una expresión regular. Si está presente, extrae el JSON oculto, lo procesa y, mediante el nodo `Retornar Respuesta Despedida`, limpia el mensaje (usando un split de `<`) eliminando el comentario antes de entregar la respuesta final.

### 2. Sanitización y Normalización de Leads en Capa de Código JavaScript
Para prevenir corrupción en la base de datos CRM, el sistema utiliza nodos **Code** ejecutando JavaScript optimizado de forma nativa para aplicar las siguientes políticas de robustez:
- **Números telefónicos (WhatsApp):** Remoción de caracteres no numéricos (espacios, guiones, símbolos) y truncado estricto a los últimos 10 dígitos (estándar telefónico mexicano).
- **Correos electrónicos:** Limpieza de espacios en los extremos y conversión forzosa a minúsculas (`trim().toLowerCase()`).
- **Nombres y Localidades:** Normalización mediante capitalización en formato título (`Title Case`) para asegurar consistencia estética en el CRM.
- **Generación de ID Único:** Mapeo de la sesión de chat (`CHAT-xxxxx`) o generación de clave de formulario (`FORM-xxxxx`) para evitar registros duplicados en el CRM (usando la operación `appendOrUpdate` mediante el ID).

---

## 4. Trade-offs y Mitigación de Riesgos

| Riesgo Identificado | Impacto | Decisión de Diseño / Mitigación |
| :--- | :--- | :--- |
| **Pérdida de la llamada al LLM** o límites de cuota (Rate Limit) en OpenAI. | Alto | n8n maneja colas nativas. Se configuró un nodo de respaldo para Groq en la plantilla visual (`Groq Chat Model`) para una transición ágil en caso de caída del proveedor principal. |
| **Respuestas lentas (Latencia)** en la interacción por chat. | Medio | El uso de `gpt-4o-mini` y el descarte de herramientas complejas de búsqueda (como RAGs innecesarios para esta fase) mantiene las respuestas en rangos menores a 1.2 segundos. |
| **Lead incompleto** por abandono del usuario antes del paso 7. | Medio | La opción **B (Formulario Web)** mitiga el abandono de usuarios impacientes, proveyendo un enlace transaccional ultra rápido con campos estrictamente requeridos. |
| **Inyección de Prompts** (usuarios intentando hacer que el bot hable de temas ajenos). | Bajo | El prompt del sistema bloquea estrictamente preguntas técnicas avanzadas de construcción, precios y temas ajenos a la empresa, redirigiendo de manera cortés al flujo de captura. |
