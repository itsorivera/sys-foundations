LESSON: Pensar como arquitecto no consiste en buscar la solución "perfecta" o universalmente correcta, sino en identificar y evaluar las concesiones (*trade-offs*) de cada alternativa.

## La regla de oro: "Depende"
En arquitectura de software no existen respuestas absolutas de "bien" o "mal", solo *trade-offs*. Como señalan los autores, la arquitectura es aquello que **no puedes buscar en Google ni preguntarle a un LLM**, porque la respuesta correcta siempre depende de tu contexto específico:

- **Factores determinantes:** El entorno de despliegue, los objetivos del negocio (*business drivers*), la cultura de la empresa, el presupuesto, los plazos y las habilidades del equipo de desarrollo.
- **Tu responsabilidad:** Analizar estas variables para elegir la mejor opción posible (o la "menos mala") para esa situación particular.

---

## Beneficios vs. Desventajas: La mentalidad del arquitecto
Citando a Rich Hickey: *"Los programadores conocen los beneficios de todo y los trade-offs de nada. Los arquitectos necesitan entender ambos."*

Tu valor como arquitecto radica en ir más allá de lo que parece obvio a primera vista. Cuando evalúas una tecnología o patrón, no basta con ver qué problema resuelve; debes investigar qué nuevos problemas introduce.

---

## Caso práctico: Topics (Pub/Sub) vs. Queues (Point-to-Point)
Se ilustra este análisis con un sistema de subastas donde un servicio productor (*Bid Producer*) debe enviar datos a varios consumidores.

!["Auction system example of a trade-off—queues or topics?"](/assets/queries-vs-topics-example.png)

### Lo que parece obvio (Ventajas de los Topics)
A primera vista, usar un **Topic** parece la solución ganadora porque ofrece:

!["Using a topic for communication between services"](/assets/topic-approach.png)

- **Extensibilidad arquitectónica:** Si mañana necesitas agregar un nuevo servicio (ej. *Bid History*), simplemente se suscribe al *topic* sin modificar la infraestructura ni el servicio productor.
- **Desacoplamiento:** El productor no sabe ni le importa quién consume los datos ni cómo se usan.

### El análisis profundo (Desventajas de los Topics / Ventajas de las Queues)
Al aplicar pensamiento arquitectónico y buscar las desventajas del *Topic*, surgen riesgos críticos que las **Queues** sí resuelven:

!["Using queues for communication between services"](/assets/querues-approach.png)

- **Seguridad y acceso a datos:** En un *topic*, cualquiera puede suscribirse y "escuchar" los datos (fácil de interceptar). En una *queue*, solo el consumidor específico recibe el mensaje; si un servicio malicioso intenta leerla, el consumidor original perdería mensajes y saltaría una alerta inmediata.
- **Contratos de datos:** Un *topic* obliga a usar un **contrato homogéneo** (todos los consumidores reciben exactamente la misma estructura de datos). Las *queues* permiten **contratos heterogéneos**, adaptados a lo que cada servicio necesita sin afectar a los demás.
- **Monitoreo y escalabilidad:** En un *topic* estándar no puedes monitorear la cantidad de mensajes por consumidor para hacer *autoscaling* independiente. Con *queues* individuales, puedes monitorear cada cola y escalar cada consumidor de forma programática e independiente *(nota: protocolos como AMQP mitigan esto separando el exchange de la queue)*.

---

## Resumen comparativo para la toma de decisiones (TRADE OFFS)
Esta tabla sintetiza el análisis de *trade-offs* que debes presentar al evaluar modelos de mensajería:

| **Criterio** | **Topics (Publish-Subscribe)** | **Queues (Point-to-Point)** |
| :--- | :--- | :--- |
| **Extensibilidad** | Alta (agregar consumidores no requiere cambios) | Baja (requiere nuevas colas y modificar el productor) |
| **Acoplamiento** | Bajo (el productor desconoce a los consumidores) | Alto (el productor conoce los destinos específicos) |
| **Seguridad** | Menor (riesgo de acceso no autorizado al topic) | Mayor (acceso restringido al consumidor específico) |
| **Contratos de datos** | Homogéneos (un mismo formato para todos) | Heterogéneos (adaptados a cada consumidor) |
| **Escalabilidad** | Limitada (difícil monitoreo por consumidor) | Alta (monitoreo y *autoscaling* independiente) |

---

## Tu criterio de decisión final
Una vez mapeados los *trade-offs*, tu trabajo como arquitecto concluye haciendo las preguntas estratégicas correctas al negocio. Por ejemplo: *"Para este sistema, ¿qué es más crítico: la extensibilidad futura o la seguridad y el control de los contratos de datos?"*. La respuesta a esa pregunta definirá tu arquitectura.