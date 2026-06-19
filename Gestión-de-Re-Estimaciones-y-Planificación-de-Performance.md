## 1. Re-Estimación de HUs (Planning Poker)

### 1.1. Definición de la Nueva Escala de Story Points
En el Hito 2, el equipo adoptó una escala de estimación lineal del 1 al 7. Sin embargo, el avance real de desarrollo en los Hitos 3 y 4 demostró de forma empírica que una métrica lineal es insuficiente para mapear la incertidumbre y el crecimiento exponencial del esfuerzo cuando se integran layouts dinámicos (como el *Multistep Wizard Form*) o APIs asíncronas de terceros (como Google Gemini).

Por consiguiente, mediante una sesión de **Planning Poker**, el equipo actualizó su criterio hacia la escala modificada de **Fibonacci**, basándose en la velocidad real observada en el proyecto:
*   **1 SP:** Cambios menores de diseño o textos (CSS simple, etiquetas).
*   **2 SP:** Modificaciones lógicas en componentes o endpoints aislados.
*   **3 SP:** Desarrollo de endpoints estándar o vistas conectadas sin dependencias complejas.
*   **5 SP:** Implementación de lógica de negocio intermedia que requiera sincronización estrecha Frontend-Backend.
*   **8 SP:** Tareas de alta complejidad con dependencias críticas (ej. refactorización de esquemas de persistencia o manejo de sesiones dinámicas concurrentes).
*   **13+ SP:** Épicas con alto riesgo técnico o sujeción crítica a servicios externos de terceros.

---

### 1.2. Análisis de Precisión de HUs Implementadas

*   **HU-13: Simulación con recomendación**
    *   **Estimación Original (Hito 2):** 3 SP
    *   **Evaluación de Precisión:** **Subestimada.** Aunque la lógica matemática backend de variación de montos (7.5%) y plazos (5%) se implementó según lo previsto, la HU absorbió un esfuerzo masivo al requerir la reestructuración completa del organizador del *multistep wizard form* (añadiendo el stepper y persistencia en sesión) e identificar fallos en el esquema JSON de guardado.
    *   **Esfuerzo Real Equivalente:** 8 SP.

*   **HU-15: Perfil financiero**
    *   **Estimación Original (Hito 2):** 3 SP
    *   **Evaluación de Precisión:** **Altamente Subestimada.** El desarrollo de esta historia consumió un total de 27 horas cronológicas en el Hito 4 debido a complejidades imprevistas. Requirió la reestructuración del modelo en PostgreSQL para soportar múltiples declaraciones (bienes, salarios, etc.), migrar la fuente de verdad del Wizard hacia el backend por motivos de seguridad y programar el manejo de expiración de tokens.
    *   **Esfuerzo Real Equivalente:** 13 SP.

---

### 1.3. Re-Estimación de HUs No Implementadas

| ID de HU | Nombre / Descripción | Estimación Hito 2 | Nueva Estimación Hito 5 | Justificación del Cambio o Mantención |
| :--- | :--- | :---: | :---: | :--- |
| **HU-14** | Selección de Modalidad de Solicitud | 5 SP | **5 SP** | **Se mantiene.** El esfuerzo algorítmico sigue siendo de complejidad media. Dado que el Wizard Form ya está adaptado y conectado centralizadamente al backend en PostgreSQL, la base técnica estructural ya está pavimentada. |
| **HU-16** | Extracción automática de datos (Gemini) | 6 SP | **8 SP** | **Aumenta.** Tras la evaluación arquitectónica ATAM del Hito 4, se evidenció una vulnerabilidad crítica ante caídas de la API de Gemini. La HU se modifica para incluir obligatoriamente criterios de aceptación de "degradación aceptable" (timeout y desvío automático a formulario manual). |
| **HU-17** | Extensión a Créditos Hipotecarios / Otros | 4 SP | **5 SP** | **Aumenta.** Si bien el backend se refactorizó para evitar harcodeo absoluto de créditos de consumo, la lógica de simulación, tasas y variables de un crédito hipotecario conlleva un análisis financiero y reglas de negocio más complejas. |

---

## 2. Plan de Pruebas de Performance (Apache JMeter)

Respondiendo al *Concern 2 (Rendimiento / Performance)* detallado en nuestra evaluación arquitectónica previa, se estructuran 3 escenarios formalizados para medir la tolerancia de carga de nuestro stack (React, Node.js, PostgreSQL).

### Escenario A: Carga Concurrente en Perfil Financiero (HU-15)
*   **Endpoint:** `POST /api/perfil/antecedentes` (Persistencia de declaraciones financieras).
*   **Objetivo:** Validar la capacidad de respuesta de la API en Node.js y la concurrencia de conexiones sobre PostgreSQL.
*   **Configuración:** 50 usuarios virtuales en un período de *ramp-up* de 10 segundos.
*   **SLA Esperado:** Tiempo de respuesta promedio < **800 ms**; tasa de error de 0%.

### Escenario B: Estrés con Extracción Automática de Documentos (HU-16)
*   **Endpoint:** `POST /api/extract/document` (Envío de archivos adjuntos/scans hacia la API de Google Gemini).
*   **Objetivo:** Evaluar el impacto de cuellos de botella por operaciones I/O asíncronas bloqueantes al depender de la latencia de red de un servicio externo de IA.
*   **Configuración:** 20 usuarios virtuales concurrentes en un lapso de 5 segundos.
*   **SLA Esperado:** Tiempo de respuesta promedio < **3000 ms**.

### Escenario C: Carga Incremental en Consultas de Recomendaciones (HU-13)
*   **Endpoint:** `GET /api/simulaciones/recomendaciones` (Cálculo de variaciones de créditos).
*   **Objetivo:** Medir el impacto en la CPU del backend al procesar la ordenación matemática del menor CAE y CTC en tiempo real para múltiples peticiones.
*   **Configuración:** Incremento escalonado de 10 a 100 usuarios en 30 segundos.
*   **SLA Esperado:** Tiempo de respuesta promedio < **1200 ms**.