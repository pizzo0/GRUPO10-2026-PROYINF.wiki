## Tabla de Clasificación de Historias de Usuario (HUs)

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Historia de Usuario | Estado Actual | Estado Hito 4 (Mantener / Modificar / Reformular) | Justificación (Rationale) |
| :--- | :--- | :--- | :--- | :--- |
| **HU-01** | Automatización de procesos sin intermediarios | Cancelada | *Por definir* | *Por definir en equipo* |
| **HU-02** | Asignación personalizada de préstamos | En proceso | *Por definir* | *Por definir en equipo* |
| **HU-03** | Gestión y almacenamiento de simulaciones de préstamos | En proceso | *Por definir* | *Por definir en equipo* |
| **HU-04** | Seguimiento del estado del préstamo | En proceso | *Por definir* | *Por definir en equipo* |
| **HU-05** | Cantidad de cuotas personalizadas | Completado | *Por definir* | *Por definir en equipo* |
| **HU-06** | Registro e ingreso al sistema | Cancelada | *Por definir* | *Por definir en equipo* |
| **HU-07** | Validación automática de documentos para solicitud de préstamo | En proceso | *Por definir* | *Por definir en equipo* |
| **HU-08** | Panel de configuración para administradores | Cancelada | *Por definir* | *Por definir en equipo* |
| **HU-09** | Recordatorio de pago de cuotas del préstamo | Cancelada | *Por definir* | *Por definir en equipo* |
| **HU-10** | Registro de Usuario | Casi listo | *Por definir* | *Por definir en equipo* |
| **HU-11** | Seguro asociado | En proceso | *Por definir* | *Por definir en equipo* |
| **HU-12** | Pago digital de cuotas | En proceso | *Por definir* | *Por definir en equipo* |
| **HU-13** | Simulación con recomendación | Casi listo | *Mantener* | *Tras la evaluación de arquitectura realizada, se determinó que la lógica de negocio y los requerimientos funcionales de esta HU no requieren modificaciones en su redacción ni en sus criterios de aceptación. La migración del despliegue a un entorno en la nube constituye un cambio en la infraestructura, lo cual garantiza la persistencia y disponibilidad de los datos requeridos por esta HU sin alterar su funcionamiento original.* |
| **HU-14** | Probabilidad de aprobación | En proceso | *Por definir* | *Por definir en equipo* |
| **HU-15** | Perfil financiero | En proceso | *Mantener* | *Similar a la anterior migrar los datos a la nube no alteran el funcionamineto original de la HU Dado que esta HU depende exclusivamente del procesamiento de datos internos y no interactúa con la api de Gemini* |
| **HU-16** | Extracción automática de datos | En proceso | *Modificar* | *Se identifico la carencia del sistema ante posibles caídas de la api de Gemini por lo tanto luego del análisis se concluye que hay que cambiar los criterios de aceptación para notificar activamente al cliente que no se puede usar el scanner automático y que use el manual* |
| **HU-17** | Notificaciones del crédito | En proceso | *Por definir* | *Por definir en equipo* |