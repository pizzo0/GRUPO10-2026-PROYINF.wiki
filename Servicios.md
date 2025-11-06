TENGO QUE DEJARLO MEJOR AGREGANDO SUBTITULOS, PALABRAS EN NEGRITA, ETC

En esta pagina se describe como usaremos la api en el contexto del prototipo:

Simulación -> Solicitud -> Evaluación de riesgo -> Firma -> Préstamo y desembolso -> Cobranza/Pago

Para esto también se usaran códigos de estado HTTP estándar para representar el resultado de cada solicitud. Estos códigos se ven representados generalmente de la siguiente forma:

-2xx = Éxito de la operación.
-4xx = Problema atribuible a la solicitud del cliente (datos inválidos, conflicto, recurso inexistente, etc.)
-5xx = Error interno del servidor.

1) Simulaciones
POST /simulaciones
Se calcula la cuota, costo total, etc y retorna un simulationId para continuar el flujo.

