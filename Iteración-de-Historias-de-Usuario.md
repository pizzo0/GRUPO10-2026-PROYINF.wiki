## Tabla de Clasificación de Historias de Usuario (HUs)

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Historia de Usuario | Estado Actual | Estado Hito 4 (Mantener / Modificar / Reformular) | Justificación (Rationale) |
| :--- | :--- | :--- | :--- | :--- |

| **HU-13** | Simulación con recomendación | Casi listo | *Mantener* | *Tras la evaluación de arquitectura realizada, se determinó que la lógica de negocio y los requerimientos funcionales de esta HU no requieren modificaciones en su redacción ni en sus criterios de aceptación. La migración del despliegue a un entorno en la nube constituye un cambio en la infraestructura, lo cual garantiza la persistencia y disponibilidad de los datos requeridos por esta HU sin alterar su funcionamiento original.* |
| **HU-15** | Perfil financiero | En proceso | *Mantener* | *Similar a la anterior migrar los datos a la nube no alteran el funcionamineto original de la HU Dado que esta HU depende exclusivamente del procesamiento de datos internos y no interactúa con la api de Gemini* |
| **HU-16** | Extracción automática de datos | En proceso | *Modificar* | *Se identifico la carencia del sistema ante posibles caídas de la api de Gemini por lo tanto luego del análisis se concluye que hay que cambiar los criterios de aceptación para notificar activamente al cliente que no se puede usar el scanner automático y que use el manual* |
