## 1. Plan de Pruebas de Performance (Apache JMeter)

Respondiendo al *Concern 2 (Rendimiento / Performance)* detallado en nuestra evaluación arquitectónica previa, se estructuran 3 escenarios formalizados para medir la tolerancia de carga de nuestro stack (React, Node.js, PostgreSQL).

### 1.1. Diseño de Escenarios

**Escenario A: Carga Inicial de Catálogos (Prerrequisito HU-15)**

* **Endpoint:** `GET /api/catalogs` (Extracción de tipos de contrato, rubros, activos, etc.).
* **Objetivo:** Validar la capacidad de respuesta del backend y las lecturas concurrentes en PostgreSQL al solicitar la data paramétrica inicial necesaria para poder renderizar el formulario.
* **Configuración:** 50 usuarios virtuales en un período de *ramp-up* de 10 segundos.
* **SLA Esperado:** Tiempo de respuesta promedio < **800 ms**; tasa de error de 0%.

**Escenario B: Persistencia en Perfil Financiero (HU-15)**

* **Endpoint:** `POST /api/wizard` (Guardado estructurado de declaraciones financieras).
* **Objetivo:** Validar la latencia de red y el costo de procesamiento al validar esquemas estrictos y guardar datos de ingresos/bienes concurrentemente.
* **Configuración:** 50 usuarios virtuales concurrentes en un lapso de 10 segundos.
* **SLA Esperado:** Tiempo de respuesta promedio < **1500 ms**.

**Escenario C: Estrés con Extracción de Documentos IA (HU-16)**

* **Endpoint:** `POST /api/documents` (Envío de archivos adjuntos hacia la API externa de Google Gemini).
* **Objetivo:** Evaluar el impacto de cuellos de botella por operaciones I/O asíncronas bloqueantes al depender de la latencia de un servicio de IA de terceros.
* **Configuración:** 20 usuarios virtuales concurrentes en un lapso de 5 segundos.
* **SLA Esperado:** Tiempo de respuesta promedio < **3000 ms**.
---

### 1.2. Ejecución y Análisis de Resultados

Para cumplir con la ejecución requerida en el plan, se procedió a estresar el **Escenario A** (`GET /api/catalogs`). Esta ruta es estructuralmente crítica para el despliegue del Perfil Financiero, ya que sin la descarga concurrente y eficiente de estos catálogos, el *Multistep Wizard Form* no puede iniciar la sesión del usuario.

* **Configuración ejecutada:** 50 usuarios virtuales.
* **SLA Esperado:** Tiempo de respuesta < 800 ms.
* **Evidencia:** El gráfico de *Response Time* y el *Summary Report* se encuentran versionados en la carpeta `loadtests/` del repositorio oficial del proyecto.
**Conclusión del Rendimiento:**
El sistema alcanzó exitosamente el resultado esperado. Tal como se evidencia en las métricas extraídas de Apache JMeter, el tiempo de respuesta promedio fue de **4 ms**, alcanzando un peak máximo de apenas **6 ms** y manteniendo una impecable tasa de error del **0.00%**.
 
Este comportamiento se explica técnicamente debido a que la consulta GET a esta ruta no posee bloqueos I/O complejos o dependencias externas. El contenedor de PostgreSQL en el entorno local resolvió la extracción de las tablas maestras de forma inmediata, demostrando empíricamente que la arquitectura base soporta la carga de inicialización sin generar cuellos de botella y cumpliendo holgadamente con el SLA comprometido.

---

## 2. Re-Estimación de HUs (Planning Poker)

### 2.1. Definición de la Nueva Escala de Story Points
En el Hito 2, el equipo adoptó una escala de estimación lineal del 1 al 7. Sin embargo, el avance real de desarrollo en los Hitos 3 y 4 demostró de forma empírica que una métrica lineal es insuficiente para mapear la incertidumbre y el crecimiento exponencial del esfuerzo cuando se integran layouts dinámicos (como el *Multistep Wizard Form*) o APIs asíncronas de terceros (como Google Gemini).

Por consiguiente, mediante una sesión de **Planning Poker**, el equipo actualizó su criterio hacia la escala modificada de **Fibonacci**, basándose en la velocidad real observada en el proyecto:
*   **1 SP:** Cambios menores de diseño o textos (CSS simple, etiquetas).
*   **2 SP:** Modificaciones lógicas en componentes o endpoints aislados.
*   **3 SP:** Desarrollo de endpoints estándar o vistas conectadas sin dependencias complejas.
*   **5 SP:** Implementación de lógica de negocio intermedia que requiera sincronización estrecha Frontend-Backend.
*   **8 SP:** Tareas de alta complejidad con dependencias críticas (ej. refactorización de esquemas de persistencia o manejo de sesiones dinámicas concurrentes).
*   **13+ SP:** Épicas con alto riesgo técnico o sujeción crítica a servicios externos de terceros.
---

### 2.2. Análisis de Precisión de HUs Implementadas

| ID de HU | Nombre / Descripción | Estimación Original (Hito 2) | Esfuerzo Real Equivalente | Evaluación de Precisión | Justificación |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **HU-13** | Simulación con recomendación | 3 SP | **8 SP** | **Subestimada** | Aunque la lógica matemática backend de variación de montos (7.5%) y plazos (5%) se implementó según lo previsto, la HU absorbió un esfuerzo masivo al requerir la reestructuración completa del organizador del *multistep wizard form* (añadiendo el stepper y persistencia en sesión) e identificar fallos en el esquema JSON de guardado. |
| **HU-15** | Perfil financiero | 3 SP | **13 SP** | **Altamente Subestimada** | El desarrollo de esta historia consumió un total de 27 horas cronológicas en el Hito 4 debido a complejidades imprevistas. Requirió la reestructuración del modelo en PostgreSQL para soportar múltiples declaraciones (bienes, salarios, etc.), migrar la fuente de verdad del Wizard hacia el backend por motivos de seguridad y programar el manejo de expiración de tokens. |
| **HU-16** | Extracción automática de datos (Gemini) | 6 SP | **8 SP** | **Subestimada** | Tras la evaluación arquitectónica ATAM del Hito 4, se evidenció una vulnerabilidad crítica ante caídas de la API de Gemini. La HU requirió incluir criterios de aceptación de "degradación aceptable" (timeout y desvío automático a formulario manual), incrementando el esfuerzo respecto a lo estimado originalmente. |
 
---

### 2.3. Re-Estimación de HUs No Implementadas
 
| ID de HU | Nombre / Descripción | Estimación Hito 2 | Nueva Estimación Hito 5 | Justificación del Cambio o Mantención |
| :--- | :--- | :---: | :---: | :--- |
| **HU-14** | Selección de Modalidad de Solicitud | 5 SP | **5 SP** | **Se mantiene.** El esfuerzo algorítmico sigue siendo de complejidad media. Dado que el Wizard Form ya está adaptado y conectado centralizadamente al backend en PostgreSQL, la base técnica estructural ya está pavimentada. |
| **HU-17** | Extensión a Créditos Hipotecarios / Otros | 4 SP | **5 SP** | **Aumenta.** Si bien el backend se refactorizó para evitar harcodeo absoluto de créditos de consumo, la lógica de simulación, tasas y variables de un crédito hipotecario conlleva un análisis financiero y reglas de negocio más complejas. |

### 3. Trabajo Realizado

| Tarea | Descripción | Tiempo Empleado |
| :--- | :--- | :---: |
| Inspección de código con SonarQube | Se conectó el repositorio a SonarCloud y se ejecutó el análisis estático sobre `backend/controllers/wizard.js`, identificando 3 issues entre vulnerabilidades de seguridad y code smells. | 1h |
| Documentación de hallazgos y captura de evidencia | Se describieron los 3 quality issues con sus severidades, se tomaron capturas de pantalla y se versionaron los resultados en `inspections/`. | 30m |
| Corrección de quality issues e incorporación a la plataforma | Se resolvieron los 3 issues identificados: estandarización de imports con prefijo `node:`, sanitización de rutas con `path.basename()` y configuración de límite de tamaño en Multer. | 1.5h |
| Re-inspección con SonarCloud | Se ejecutó el análisis posterior a las correcciones, confirmando la resolución exitosa de todos los issues. Se versionó la captura en `inspections/`. | 20m |
| Diseño del plan de pruebas de performance (JMeter) | Se diseñaron 3 escenarios de prueba de carga con Apache JMeter, definiendo para cada uno el endpoint a estresar, la configuración de usuarios virtuales y el SLA esperado. | 1h |
| Ejecución y análisis de prueba JMeter | Se ejecutó el Escenario A con 50 usuarios virtuales, se analizaron los resultados obtenidos y se versionaron los gráficos de response time en `loadtests/`. | 1h |
| Re-estimación de HUs | Se realizó una sesión de Planning Poker para redefinir la escala de Story Points a Fibonacci, analizar la precisión de las HUs implementadas y re-estimar las HUs pendientes con sus justificaciones. | 1h |
| **TIEMPO TOTAL** | - | **6h 20m** |
