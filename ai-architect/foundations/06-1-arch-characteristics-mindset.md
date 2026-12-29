El diseño estructural en la arquitectura de software se sostiene sobre dos actividades que convergen en un punto crítico: el diseño de componentes lógicos y el análisis de las características arquitectónicas. A continuación se sintetizan los conceptos clave de este capítulo desde la perspectiva de toma de decisiones en arquitectura de software.

## El rol del arquitecto y la terminología

La definición, descubrimiento y análisis de las características arquitectónicas es lo que distingue fundamentalmente a la arquitectura de software de la programación y el diseño detallado. Mientras que el **dominio del problema** define el *comportamiento* del sistema (qué hace), las **características arquitectónicas** definen sus *capacidades* (cómo se implementan los requisitos y por qué se toman ciertas decisiones).

- **Por qué evitar "Requisitos No Funcionales" (NFR):** El término resulta contraproducente a nivel organizacional porque suena peyorativo ("no funcional"), dificultando que los equipos prioricen su implementación.
- **Por qué evitar "Atributos de Calidad":** Sugiere una evaluación reactiva *a posteriori* en lugar de una decisión proactiva de diseño estructural.
- **El término recomendado:** *Características arquitectónicas* enfatiza que se trata de preocupaciones críticas para el éxito del sistema completo.

---

## Los tres criterios de una característica arquitectónica

Para que un requisito sea considerado una característica arquitectónica, debe cumplir simultáneamente con tres condiciones que forman un triángulo de equilibrio e interacción mutua:

### 1. Especifica una consideración de diseño ajena al dominio
Establece los criterios operativos y de diseño necesarios para que el proyecto tenga éxito, independientemente de la lógica de negocio. Incluye aspectos como niveles específicos de rendimiento o la prevención de deuda técnica.

### 2. Influye en algún aspecto estructural del diseño
Este es el filtro principal para el arquitecto: determinar si el requisito puede resolverse mediante **diseño y buenas prácticas de código** o si exige una **estructura arquitectónica especial**.

| **Característica** | **Resolución vía Diseño (Ejemplo)** | **Resolución vía Estructura (Ejemplo)** |
| :--- | :--- | :--- |
| **Seguridad** | Encriptación, hashing y salting en un monolito. | Servicios endurecidos con protocolos de acceso estrictos en microservicios. |
| **Escalabilidad** | Optimización local limitada dentro de un monolito. | Transición obligatoria a un estilo arquitectónico distribuido. |

Las características **operativas** son las que con mayor frecuencia demandan soporte estructural dedicado.

### 3. Es crítica o importante para el éxito de la aplicación
Cada característica arquitectónica que un sistema soporta introduce complejidad adicional en el diseño. Por ello, el objetivo del arquitecto no es maximizar la lista de capacidades, sino **seleccionar el menor número posible** de características críticas, gestionando los *trade-offs* inevitables cuando estas interactúan entre sí.

---

## Descubrimiento: características explícitas vs. implícitas

Un arquitecto senior no puede depender únicamente de la documentación formal de requisitos para definir la estructura del sistema.

- **Explícitas:** Aparecen documentadas directamente en los requisitos o instrucciones específicas del proyecto.
- **Implícitas:** Raramente figuran en los documentos de diseño, pero son indispensables para la viabilidad del sistema (por ejemplo, disponibilidad, fiabilidad, seguridad base o baja latencia en sistemas de *trading* de alta frecuencia). El arquitecto debe extraerlas aplicando su conocimiento del dominio del problema durante la fase de análisis.