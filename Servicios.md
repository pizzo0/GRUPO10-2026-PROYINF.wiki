TENGO QUE DEJARLO MEJOR AGREGANDO SUBTITULOS, PALABRAS EN NEGRITA, ORDENANDOLO,ETC

En esta pagina se describe como usaremos la api en el contexto del prototipo:

Simulación -> Solicitud -> Evaluación de riesgo -> Firma -> Préstamo y desembolso -> Cobranza/Pago

Para esto también se usaran códigos de estado HTTP estándar para representar el resultado de cada solicitud. Estos códigos se ven representados generalmente de la siguiente forma:

- 2xx = Éxito de la operación.
- 4xx = Problema atribuible a la solicitud del cliente (datos inválidos, conflicto, recurso inexistente, etc.)
- 5xx = Error interno del servidor.

### 1. Simulaciones: 
POST /simulaciones
Se calcula la cuota, costo total, etc y retorna un simulationId para continuar el flujo.

Body: {"monto": 2400, "plazoMeses": 24, "tasaAnual": 0.22} -> 200 OK: {"simulationId": 3f82c, "valorCuota": 100, "costoTotal": 3000}

GET /simulaciones/{simulationId}
Devuelve el detalle de la simulacion para continuar el flujo.

### 2. Validacion de admisibilidad (pre-solicitud)
POST/validaciones/admisibilidad
Valida reglas minimas para permitir crear una solicitud de prestamo.

Body: {"rut": 12.345.678-9, "ingresoMensual": 500000, "montoSolicitado": 200000000, "plazoMeses": 12, "estado": Cesante} 
Con este Body podria existir el caso en donde se acepta o se rechaza la presolicitud.
1. 200 OK: {"admisible": true, "motivos": }
2. 422 Entidad no procesable: {"admisible": false, "motivos": cesante}

//El error 422 valido la solicitud HTTP pero no pudo procesarla por problemas con los datos que se enviaron (datos invalidos, datos faltantes, etc)

FALTA...