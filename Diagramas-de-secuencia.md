# Historia de usuario 1
### Proceso automático sin terceros

**Caso**: El cliente envía datos y documentos necesarios para que el orquestador (coordinador de los servicios) pide una evaluación para validar identidad, campos, evaluar riesgos y aplicar reglas.
* **Si es aprobada**, el orquestador inicia la firma, el cliente confirma el retiro y el sistema desembolsa automáticamente.
* **Si es rechazada**, se informa el motivo de rechazo al cliente.

**Resultado**: Estado final desembolsado o rechazado con motivo.
![Imagen de WhatsApp 2025-09-27 a las 19 59 26_036b6eaa](https://github.com/user-attachments/assets/01008fc1-883d-4a32-af1e-3bcc61bd608d)

# Historia de usuario 2
### Prestamo Máximo disponible
**Caso**: El cliente envía sus datos y documentos necesarios para que el orquestador (coordinador de los servicios) mande los datos al motor de elegibilidad, para que se haga una evaluación del crédito.
* **Si es aprobado**, Se muestra al usuario el préstamo máximo disponible.
* **Si es rechazada**, se informa el motivo de rechazo al cliente

![Imagen de WhatsApp 2025-09-28 a las 17 58 18_e310a866](https://github.com/user-attachments/assets/91e857ef-51fe-4751-b57a-bae3cc9e53fe)

# Historia de usuario 3
### Simular y comparar
**Caso**: El cliente ingresa monto y plazo, el sistema debe calcular cuota/costo total, guarda la simulación en el historial del cliente manteniendo solo las ultimas 10, permite ver el historial y comparar para elegir la alternativa más conveniente.

**Excepción**: Si no se cumple con lo pedido en la simulación o queda incompleta, esta no se guarda y se informa el error.

**Resultado**: Alternativa recomendada para continuar con la solicitud.

![Imagen de WhatsApp 2025-09-24 a las 20 00 44_6cc7b277](https://github.com/user-attachments/assets/fa5806ae-022b-4e7a-a0f2-555cf5685748)

# Historia de usuario 4
### Seguimiento del estado de préstamo
**Caso**: El cliente ingresa a su cuenta y puede acceder al estado en el cual se encuentra su préstamo, tales como cantidad de cuotas, tiempo, etc.

![Imagen de WhatsApp 2025-10-19 a las 20 26 51_840771ef](https://github.com/user-attachments/assets/c969b3b7-9c77-4f7b-b919-c4a431cbc968)
