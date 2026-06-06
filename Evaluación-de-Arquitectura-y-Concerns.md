### Concern 1: Solicitudes fáciles y rápidas

**Descripción:**
El cliente necesita que el flujo para solicitar un préstamo sea rápido de completar y sin trabas.

**Atributos de Calidad:**
- Usabilidad: La interfaz debe requerir la menor cantidad de pasos y clics para terminar el formulario.
- Rendimiento: El sistema debe procesar la solicitud y devolver una respuesta de forma casi instantánea.

**Decisiones de Arquitectura y Diseño:**
Para lograr esto, el diseño separa la etapa de Simulación de la generación de la Oferta final. El sistema está pensado para que el usuario ingrese únicamente los atributos esenciales para generar la Simulación inicial, evitando pantallas de carga largas. 

**Trade-offs y Riesgos:**
- Trade-offs: Para ganar velocidad y facilidad de uso, se sacrifica la validación profunda de seguridad en el primer paso. Se prioriza dar una respuesta rápida asumiendo de entrada que los datos básicos son correctos.
- Riesgos: Al ser tan fácil simular, existe el riesgo de recibir spam de solicitudes masivas que saturen el sistema. Además, aumenta la probabilidad de rechazar a muchos clientes más adelante en el flujo cuando se validen sus antecedentes reales.

### Concern 2:
**Descripción:** 

### Concern 3: 
**Descripción:** 