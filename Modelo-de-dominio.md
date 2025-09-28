# Objetivo
El objetivo del modelo es describir el dominio del préstamo de consumo digital y representar su flujo de negocio de inicio a fin a través de entidades y relaciones, de modo que queden explícitas las reglas (por ejemplo; la firma válida origina el préstamo) y la trazabilidad entre simulación, oferta, solicitud, contrato, desembolso, plan de pagos y cobranza, asegurando así consistencia entre lo ofertado, lo solicitado y lo contratado.



## Entidades principales
* Cliente: Titular de préstamo.
* Simulación + Oferta: El cliente explora alternativas. 
* Solicitud: Inicio formal del proceso.
* DocumentacionIdentidad + OCR: Se acredita la identidad del cliente con extracción automática de datos.
* Validación: Resultado de solicitud e identidad.
* Evaluación: Resultado de modelo scoring (nivel de riesgo y motivos).
* Contrato -> Firma: Si la solicitud se aprueba, se emite un contrato y se firma.
* Préstamo: Entidad principal
* Desembolso: Abono a la cuenta destino.
* Cuota: Plan de pago del préstamo.
* Pago: Abonos por parte del cliente a la entidad bancaria.
* AvisoCobranza: Mensajes de comunicación por parte de la entidad bancaria al cliente ligadas al préstamo.

## Modelo de dominio
El proceso comienza con la simulación, de la que surgen ofertas; el cliente selecciona una oferta y crea la solicitud. La solicitud acredita identidad y pasa por validaciones y evaluación de riesgo. Si se aprueba, se emite el contrato que, al firmarse válidamente, origina el préstamo; a partir de allí puede ocurrir el desembolso, se genera el plan de pagos (cuotas) y se registran pagos, emitiendo avisos de cobranza cuando corresponde.

<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/c07dcd5f-d016-4c8a-8125-ea25524459d6" />


