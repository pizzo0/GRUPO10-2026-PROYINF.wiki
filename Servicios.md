En esta pagina se describe como usaremos la api en el contexto del prototipo:

Simulación -> Solicitud -> Evaluación de riesgo -> Firma -> Préstamo y desembolso -> Cobranza/Pago

Para esto también se usaran códigos de estado HTTP para representar el resultado de cada solicitud. Estos códigos se ven representados generalmente de la siguiente forma:

- 2xx = Éxito de la operación.
- 4xx = Problema atribuible a la solicitud del cliente (datos inválidos, conflicto, recurso inexistente, etc.)
- 5xx = Error interno del servidor.

### 1. Simulaciones: 

i. **POST /simulaciones:**
Se calcula la cuota, costo total, etc y retorna un simulationId para continuar el flujo.

_Body: {"monto": 2400, "plazoMeses": 24, "tasaAnual": 0.22} -----> 200 OK: {"simulationId": 3f82c, "valorCuota": 100, "costoTotal": 3000}_

ii. **GET /simulaciones/{simulationId}:**
Devuelve el detalle de la simulación para continuar el flujo.

### 2. Validación de admisibilidad (pre-solicitud)
i. **POST /validaciones/admisibilidad:**
Valida reglas mínimas para permitir crear una solicitud de prestamo.

_Body: {"rut": 12.345.678-9, "ingresoMensual": 500000, "montoSolicitado": 200000000, "plazoMeses": 12, "estado": Cesante}_  

Con este Body podria existir el caso en donde se acepta o se rechaza la presolicitud:
- 1. _200 OK: {"admisible": true, "motivos": }_
- 2. _422 Entidad no procesable: {"admisible": false, "motivos": cesante}_

El error 422 valido la solicitud HTTP pero no pudo procesarla por problemas con los datos que se enviaron (datos invalidos, datos faltantes, etc).

### 3. Solicitudes
i. **POST /solicitudes:**
Se crea una solicitud vinculada a una simulacion. 
  
_Body: {"simulationId": "3f82c", "rut": "12.345.678-5", "email": "cliente@gmail.com"} ------> 201 Created:{ "solicitudId": "91a0b", "estado": "INGRESADA" }_

ii. **GET /solicitudes/{solicitudId}:**
Retorna estado/avance de la solicitud.

### 4. Evaluacion de riesgo
i. **POST /riesgo/score:**
Calcula un score (0-100) usando datos externos e internos.

ii. **POST /riesgo/decidir:** Se usa el score y las reglas del negocio para decidir si la solicitud es aprobada o rechazada.

_Body: (decidir): {"solicitudId": "91a0b", "score": 76 }_   

  Con este Body podria existir el caso en donde se acepta o se rechaza la solicitud:   
- 1. _200 OK (aprobada): { "solicitudId": "91a0b", "estado": "APROBADA", "lineaAprobada": 1500000 }_
- 2. _200 OK (rechazada): { "solicitudId": "91a0b", "estado": "RECHAZADA", "motivo": "Score por debajo del requerido" }_

### 5. Firma digital
i. **POST /firma/autenticar:**
Proceso de autenticacion mediante biometria o ClaveUnica.

ii. **POST /firma/generar:**
Genera contrato que valida el préstamo entre el cliente y la entidad.

iii. **GET /firma/{contratoId}/estado:**
Se verifican los posibles estados del contrato (pendiente, firmado o rechazado).

---> _200 OK (generar): { "contratoId": "91a0b", "estado": "PENDIENTE" }_

### 6. Desembolso

i. **POST /operaciones/desembolsar:** La entidad "transfiere" al cliente.

_Body: { "operacionId": "1234", "ctaDestino": "CL1234", "monto": 1500000 } ------> 200 OK: { "comprobante": "COM-1234", "fecha": "2025-12-15; 13:59" }_

### 7. Cobranzas y pagos

i. **POST /cobranza/notificar:** Se notifica al cliente para pagar.  
_Body: { "operacionId": "2211", "canal": "mail|app|whatsapp", "evento": "VENCIMIENTO" }_

ii. **POST /pagos/confirmar:**  
_Body: { "operacionId": "2211", "nroCuota": 1, "monto": 89750, "comprobante": "TBK123" } -------> 200 OK: { "estado": "APLICADO", "saldoRestante": 1438375 }_


Con esto se define el como funciona la API dentro del contexto del prototipo.