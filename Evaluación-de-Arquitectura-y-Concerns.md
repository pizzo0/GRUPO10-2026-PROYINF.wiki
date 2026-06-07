# Evaluación de Arquitectura (Método ATAM)

## 1. Identificación y explicación de Concerns (Preocupaciones del cliente)
A partir de las necesidades del cliente, se han identificado tres concerns principales que impactan los atributos de calidad y las decisiones de arquitectura de la solución [2, 3]:

*   **Concern 1: Usabilidad (Facilidad).** El cliente requiere que el proceso de subir y analizar documentos sea intuitivo y no resulte engorroso para el usuario final [4].
*   **Concern 2: Rendimiento / Performance (Rapidez).** El cliente necesita que la extracción de datos sea ágil, incluso si hay múltiples solicitudes concurrentes, para no frustrar al usuario [4, 5].
*   **Concern 3: Disponibilidad (Tolerancia a fallos).** El sistema depende de un servicio externo de IA (Google Gemini). Existe la preocupación sobre qué ocurrirá con la operación del sistema si este servicio de terceros sufre una caída [5].

## 2. Análisis del Diseño y Requisitos derivados de los Concerns
Nuestra solución actual utiliza un estilo de arquitectura por capas [6] (Capa de Presentación con React, Capa de Negocio/API con Node.js/Express, y Capa de Datos con PostgreSQL) con un despliegue local. Al evaluar cómo este diseño aborda los escenarios de calidad, se concluye lo siguiente:

*   **Para la Usabilidad:** La elección de React en el frontend aborda adecuadamente este concern. Al ser una biblioteca para construir Single Page Applications (SPA), permite que el usuario suba su documento y reciba los datos en la misma pantalla sin recargar la página completa, brindando una experiencia de usuario fluida.
*   **Para el Rendimiento:** Node.js es asíncrono y orientado a eventos, lo cual es ideal para manejar múltiples peticiones simultáneas de entrada/salida (como el envío de imágenes a la API de Gemini) sin bloquear el servidor. Sin embargo, dado que el sistema se encuentra desplegado de manera local, el rendimiento está estrictamente limitado a la capacidad de hardware del equipo actual, lo que generará cuellos de botella ante una carga masiva de usuarios.
*   **Para la Disponibilidad:** El uso de una base de datos relacional robusta como PostgreSQL asegura la integridad y persistencia de los datos. No obstante, el diseño actual no aborda completamente la disponibilidad debido a que el despliegue local representa un punto único de fallo, y la integración con Gemini carece actualmente de un mecanismo de "degradación aceptable" [7] en caso de que la API de Google no responda.

## 3. Cambios necesarios en la arquitectura
Para que la arquitectura soporte un entorno de producción real y mitigue los riesgos descubiertos en el análisis, se deben planificar los siguientes cambios [2]:

*   **Migración del Despliegue:** Se requerirá trasladar el entorno local hacia un proveedor de nube (PaaS o IaaS) para la base de datos PostgreSQL y el servidor Node.js, asegurando escalabilidad bajo demanda y disponibilidad continua.
*   **Degradación Aceptable (Manejo de Fallos):** Se debe modificar el flujo del frontend en React para que, si el backend detecta que la API de Gemini no responde en un tiempo límite determinado (timeout), se despliegue automáticamente un formulario de ingreso manual. Esto asegura la continuidad operacional [8].

## 4. Identificación de Trade-offs y Riesgos
En arquitectura de software no existe el diseño perfecto; toda decisión implica compromisos (trade-offs) [9, 10]. En nuestra solución se explicitan los siguientes:

*   **Trade-off 1: Usabilidad vs. Disponibilidad.**
    *   **Rationale (Justificación):** Se tomó la decisión arquitectónica de delegar el análisis de documentos a una IA externa (Gemini). Esta decisión incrementa drásticamente la usabilidad y automatización del sistema, pero a cambio se sacrifica el control total sobre la disponibilidad, asumiendo el riesgo de depender del tiempo de respuesta y la estabilidad (uptime) de un servicio de terceros.
*   **Trade-off 2: Eficiencia de Costos/Despliegue vs. Tolerancia a Fallos.**
    *   **Rationale (Justificación):** Al mantener la base de datos y el servidor en un entorno local durante esta fase del proyecto, se reducen a cero los costos de infraestructura en la nube. Sin embargo, se sacrifica la tolerancia a fallos, asumiendo el riesgo de que cualquier problema de hardware local o desconexión de red detenga por completo el servicio para los usuarios finales.