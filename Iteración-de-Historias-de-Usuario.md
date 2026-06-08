### Tabla de Clasificación de Historias de Usuario (HUs)

| ID | Historia de Usuario | Estado | Acción | Justificación (Rationale) |
| :--- | :--- | :--- | :--- | :--- |
| **HU-13** | Simulación con recomendación | Casi listo | **Mantener** | La lógica de negocio permanece intacta. La migración a la nube mejora la infraestructura y disponibilidad sin alterar los criterios de aceptación funcionales. |
| **HU-15** | Perfil financiero | En proceso | **Mantener** | Esta HU no interactúa con servicios externos críticos. La migración de la base de datos a la nube asegura la persistencia sin requerir cambios en el flujo del usuario. |
| **HU-16** | Extracción automática de datos | En proceso | **Modificar** | Se detectó una vulnerabilidad ante la indisponibilidad de la API de Gemini. Se deben actualizar los criterios de aceptación para incluir un flujo de degradación a ingreso manual, garantizando la continuidad operativa. |