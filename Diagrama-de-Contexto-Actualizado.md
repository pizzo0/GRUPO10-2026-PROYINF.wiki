# Diagrama de Contexto del Sistema

## Actualización del Diagrama de Contexto
A partir de los nuevos requisitos introducidos por el cliente, se ha actualizado el diagrama de contexto incorporando nuevos actores externos que reflejan las funcionalidades agregadas al **Sistema de Préstamos Online**.

<img width="1024" height="768" alt="DIAGRAMA CONTEXTO INF" src="https://github.com/user-attachments/assets/6dea1cbb-d380-4ee8-b0ae-a7a85e82cb8a" />


---

### Cambios Realizados
Se incorporaron dos nuevos actores externos para dar soporte a las nuevas Historias de Usuario:

#### 1. Motor de Recomendación Crediticia
Este componente representa la nueva funcionalidad de **simulación inteligente**.
* **Interacción:** Recibe información financiera del solicitante (ingresos, deudas) y devuelve recomendaciones personalizadas.
* **Salida:** Monto sugerido, plazo recomendado y probabilidad estimada de aprobación.
* **Asociado a:** HU13 (Recomendación personalizada) y HU14 (Probabilidad de aprobación).

#### 2. Servicio OCR / Extracción Documental
Representa la capacidad de captura automática de información desde archivos PDF.
* **Interacción:** Procesa documentos (liquidaciones de sueldo, certificados) enviados por el cliente.
* **Salida:** Datos extraídos y clasificación automática del documento.
* **Asociado a:** HU16 (Captura automática) y HU17 (Clasificación de documentos).

