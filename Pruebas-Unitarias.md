# 1) Simulaciones (y recomendaciones)

Se probó el endpoint `POST /api/credits/:creditType/simulation`, basado en la [Historia de Usuario 13](https://github.com/pizzo0/GRUPO10-2026-PROYINF/issues/13) (post-it de simulación).

Se validó que tanto la `simulación` como las `recomendaciones` se generaran correctamente y que los errores retornados correspondieran a los esperados. Además, se verificó que los valores retornados estuvieran dentro de los rangos definidos por el sistema.

Es importante revisar los rangos, especialmente para las `recomendaciones`, ya que estas hacen variaciones a la simulación hecha por el usuario, por lo que son mas susceptibles a salirse del rango, pero el sistema esta hecho para que no ocurra. Igualmente, sirve ver si efectivamente se hizo bien esto.

Para estas pruebas, se validó con el `creditType="consumption"`, que es el mas completo hasta el momento.

## Caso 1, simulaciones válidas

### Contexto de ejecución

Se probaron múltiples simulaciones válidas utilizando distintos valores límite y combinaciones permitidas por el sistema, junto con una simulación más normal.

### Inputs

| Caso | amount | termMonthly |
|---|---|---|
| Caso base | valor base | valor base |
| Monto mínimo | mínimo | valor base |
| Monto máximo | máximo | valor base |
| Plazo mínimo | valor base | mínimo |
| Plazo máximo | valor base | máximo |
| Plazo máximo + monto máximo | máximo | máximo |
| Plazo mínimo + monto mínimo | mínimo | mínimo |
| Plazo máximo + monto mínimo | máximo | mínimo |
| Plazo mínimo + monto máximo | mínimo | máximo |

El resto de parametros no es importante revisar, ya que no son lo relevante. Aun así, en cada uno se mando de input, en base al caso base, un `nationalId=rut`, `income=ingreso`, `amount=monto`, `termMonthly=plazo`, `firstPaymentDate=fecha de primer pago` y `useSimplePersonalInformation=True`, que solo es un check para confirmar que da consentimiento la persona para usar su rut.

### Salida esperada

Para cada caso probado, se espera:

- respuesta HTTP `200`
- existencia del campo `options`, con la simulacion y recomendaciones
- para las simulaciones y recomendaciones:
  - estructura correcta del resultado
  - montos y plazos dentro de los rangos permitidos
  - tasas válidas
  - cuota mensual valida
  - consistencia entre el costo total (`tcc=ctc`) y la cuota mensual multiplicada por el plazo (monthlyInstallment*termMonthly)

## Caso 2, simulaciones inválidas/incorrectas

### Contexto de ejecución

Se probaron distintos escenarios inválidos para verificar que el endpoint detecte correctamente errores de validación y devuelva el mensaje de error correcto.

### Inputs

| Caso | Campo inválido | Valor utilizado |
|---|---|---|
| Tipo de crédito inválido | `creditType` | GRANDE_YE_AKA_KANYE_WEST |
| Plazo bajo mínimo | `termMonthly` | mínimo - 1 |
| Plazo sobre máximo | `termMonthly` | máximo + 1 |
| Monto bajo mínimo | `amount` | mínimo - 1 |
| Monto sobre máximo | `amount` | máximo + 1 |

El resto de datos en el input, ocurre lo mismo que en el caso 1, usandose el caso base... no te lo vas a creer... como base.

### Salida esperada

Para cada caso probado, se espera:

- respuesta HTTP `400`
- estructura correcta del error
- mensaje de error correspondiente
- identificación correcta del campo inválido
  - esto obvio si es un campo dentro de la simulación
  - el caso del tipo de crédito invalido, no verifica esto, pero el mensaje de error si es distinto al resto de casos

# 2) Extracción de Información de Documentos (Escáner IA)

Se probó el endpoint `POST /api/documents/:documentType`, basado en la [Historia de Usuario 16](https://github.com/pizzo0/GRUPO10-2026-PROYINF/issues/16) (post-it de solicitud/automatización de extracción).
Se eligió esta historia para el avance actual debido a que, dentro del Mínimo Producto Viable (MVP), el escáner es la puerta de entrada de la información y la pieza necesaria para conectar la carga de archivos con el resto del sistema, cumpliendo con la automatización esperada por el cliente.

Para la implementación, se configuró una API Key en Google AI Studio utilizando el modelo `gemini-1.5-flash-lite`. Este modelo permite un flujo de hasta 500 peticiones diarias, ideal para la fase de pruebas. El backend (puerto 5000) recibe la imagen, la procesa según el `documentType` y devuelve un JSON plano al frontend (puerto 3000) para su verificación.

## Caso 1, extracción válida de documento

### Contexto de ejecución

Se realizaron pruebas con imágenes válidas de cédulas de identidad para verificar que el sistema se comunique correctamente con la IA. Se configuraron prompts específicos para asegurar que la extracción de datos críticos (como el RUN y N° de Serie) sea exacta. 

### Inputs

| Caso | documentType (URL) | Archivo enviado |
|---|---|---|
| Carnet chileno | carnet | carnet_real_test.jpg |

En este caso, el prompt utilizado instruye a la IA a extraer específicamente: `{"run": "RUT", "nombres": "Nombres", "apellidos": "Paterno y Materno", "serie": "N° Documento", "vencimiento": "DD-MM-AAAA", "nacionalidad":"País de origen"}`. El archivo se envía mediante `form-data` bajo la llave `file`.

### Salida esperada

Para el caso probado, se espera:

- Respuesta HTTP `200`
- Estructura JSON plana conteniendo los campos definidos en el prompt.
- Existencia y exactitud de los campos clave: `run`, `nombres`, `apellidos`, `serie`, `vencimiento` y `nacionalidad`.
- Los datos deben mostrarse al cliente en el frontend para permitir su edición manual en caso de errores de lectura, cumpliendo con los criterios de aceptación de la HU.

## Caso 2, tipo de documento inválido o no soportado

### Contexto de ejecución

Se probaron escenarios donde el parámetro en la URL no coincide con los tipos configurados en el objeto `MODOS_CONFIG` del backend, verificando que el sistema gestione el error antes de consumir recursos de la API de Google.

### Inputs

| Caso | documentType (URL) | Archivo enviado |
|---|---|---|
| Tipo inexistente | pasaporte_extranjero | carnet_base.jpg |
| Tipo no configurado | receta_medica | carnet_base.jpg |
| Error de escritura | carnett | carnet_base.jpg |
| Petición sin archivo | carnet | (ninguno) |

El resto de datos en el input ocurre lo mismo que en el caso 1, enviándose una petición POST al endpoint.

### Salida esperada

Para cada caso probado, se espera:

- Respuesta HTTP `400`
- Estructura correcta del error en formato JSON.
- Mensaje de error correspondiente según el fallo:
  - `"Invalid document type"` si el tipo no existe en la configuración.
  - `"No file provided"` si no se adjunta ninguna imagen.
- Se valida que la ejecución se detenga inmediatamente en el controlador, evitando llamadas innecesarias a Gemini.