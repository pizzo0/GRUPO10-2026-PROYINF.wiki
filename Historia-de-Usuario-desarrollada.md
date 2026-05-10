# HU desarrollada

Se desarrolló la **[Historia de Usuario 16](https://github.com/pizzo0/GRUPO10-2026-PROYINF/issues/16)**.

A pesar de no ser la historia de usuario más compleja de desarrollar, se decidió desarrollar esta ya que:

* Uno de los requisitos nuevos era específicamente escanear los documentos de manera automática a la hora de hacer la solicitud.
* Por temas de flujo de usuario, era la pieza necesaria para conectar la carga de archivos con el resto del sistema.
* Dentro del **mínimo producto viable (MVP)** que estamos construyendo, el escáner es la puerta de entrada de la información.
* Al tener esta parte lista, cumplimos con una buena parte de la automatización que el cliente esperaba.

### **Que se desarrollo**

* Se configuro con **Google AI Studio** una api key para el proyecto.
* Se actualizaron las librerías necesarias para el funcionamiento.
* En el **front end** la lógica que sigue el escáner es:
    * Le pide al usuario elegir que tipo de documento quiere escanear (carnet, cotizaciones, residencia , etc.).
    * Se configuro distintos promts dependiendo de que tipo de archivo era, por ejemplo: “Analiza esta cédula de identidad chilena. Es crítico que el RUN y el N° de Serie (documento) sean exactos. Extrae en JSON plano:
```json
{
"run": "RUT",
"nombres": "Nombres",
"apellidos": "Paterno y Materno",
"serie": "N° Documento",
"vencimiento": "DD-MM-AAAA",
"nacionalidad":"País de origen"
}
```json

* Luego se muestran los datos al cliente para poder corroborar que están bien o los pueda editar.
* Se utilizó el modelo gemini-3.1-flash-lite porque, aunque sea más lento que otros modelos nos da hartas peticiones al día (500) para poder probar que funciona bien.

### **Tareas de la HU**
Las tareas que implico hacer la HU 16 fueron:
* Configurar la api key en Google ai studio.
* Elegir que modelo de ia usar.
* Configurar los promts dependiendo de que documento quiere escanear el cliente.
* Devolver los datos escaneados al cliente para su verificación.
