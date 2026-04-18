# Modelo de Dominio

## Actualización del Modelo de Dominio
Tras analizar el impacto de los nuevos requisitos del cliente, se determinó que **no es necesario modificar la estructura principal** ni incorporar nuevas entidades. Los cambios identificados no introducen conceptos de negocio independientes, sino que enriquecen las entidades ya existentes.

---

### Justificación de Estabilidad
Los nuevos requisitos (HU13, HU14, HU16, HU17) se centran en las etapas de simulación y carga documental. Estas funcionalidades representan información adicional que se acopla naturalmente al modelo actual:

* **Simulación inteligente:** Se resuelve mediante lógica de cálculo interna.
* **Ofertas recomendadas:** Es una especialización de la entidad Oferta.
* **Detección OCR:** Es un atributo del procesamiento de documentos.

Por lo tanto, se mantiene la integridad de las relaciones y la estructura general previamente definida.

### Ajustes Identificados (Nivel Atributo)
Aunque no hay nuevas entidades, se incorporan conceptualmente los siguientes atributos para soportar las nuevas funcionalidades:

| Entidad | Atributo | Descripción |
| :--- | :--- | :--- |
| **Simulación** | `probabilidadAprobacion` | Porcentaje estimado basado en el motor de recomendación. |
| **Oferta** | `tipoOferta` | Clasificación entre oferta *Tradicional* o *Recomendada*. |
| **OCR** | `tipoDocumentoDetectado` | Resultado de la clasificación automática (Liquidación, Certificado, etc). |

### Decisión de Diseño
Se decidió mantener sin cambios las entidades principales y sus relaciones, ya que los nuevos requisitos no afectan el **Core Domain** (Préstamo, Solicitud, Pagos, Cobranza). El impacto se limita a una extensión de capacidades dentro de componentes ya modelados.

