LEADER LESSON: Cómo conectar el negocio con la técnica y cómo mantener habilidades de programación/técnicas sin frenar al equipo.

## Conexión con el negocio (*Business Drivers*)
Pensar como arquitecto exige entender qué necesita el negocio para tener éxito y traducir esos objetivos en **características arquitectónicas** concretas (como escalabilidad, rendimiento o disponibilidad). 

Para lograrlo, debes cultivar dos pilares:
- **Conocimiento del dominio:** Entender cómo funciona el negocio que estás soportando.
- **Relaciones colaborativas:** Mantener una comunicación sana y constante con los *stakeholders* clave para identificar, calificar y medir estas necesidades.

---

## El equilibrio entre arquitectura y código (*Hands-On Coding*)
Todo arquitecto debe programar para mantener cierto nivel de profundidad técnica. Sin embargo, hacerlo mal puede perjudicar al proyecto.

### El antipatrón a evitar: La trampa del cuello de botella (*Bottleneck Trap*)
Ocurre cuando el arquitecto asume la responsabilidad de programar el **código de la ruta crítica** (como el *framework* base o los módulos más complejos). Como el arquitecto no es un desarrollador a tiempo completo —debe repartir su tiempo entre diagramas y reuniones—, termina bloqueando el avance de todo el equipo.

### Cómo programar en producción sin bloquear al equipo
Para evitar esta trampa, delega la ruta crítica al equipo de desarrollo y enfócate en programar una **funcionalidad menor de negocio** (una pantalla o un servicio secundario) proyectada a 1 o 3 iteraciones en el futuro. Esto genera tres beneficios clave:
1. Mantienes experiencia práctica en código de producción sin ser un cuello de botella.
2. El equipo gana *ownership* y comprensión profunda de las partes más difíciles del sistema.
3. **Empatía técnica:** Al usar las mismas herramientas y procesos que el equipo, experimentas de primera mano sus puntos de dolor (*pain points*) y puedes ayudar a resolverlos.

---

## 5 técnicas prácticas para mantenerte *Hands-On*
Si tu agenda no te permite desarrollar funcionalidades directamente con el equipo, puedes mantener tu profundidad técnica mediante estas cinco estrategias:

| **Técnica** | **En qué consiste** | **Valor para tu rol** |
| :--- | :--- | :--- |
| **Pruebas de Concepto (POCs)** | Crear prototipos funcionales para comparar opciones (ej. dos sistemas de caché). **Regla:** escríbelos con calidad de producción, pues suelen terminar como código de referencia. | Validas decisiones arquitectónicas con datos reales de esfuerzo, rendimiento y tolerancia a fallos. |
| **Atacar deuda técnica** | Tomar tareas de deuda técnica de baja prioridad que el equipo no alcanza a cubrir. | Liberas al equipo para que se enfoque en historias críticas; si no terminas a tiempo, no afectas la iteración. |
| **Corregir bugs** | Resolver errores dentro de la iteración, aunque no sea una tarea glamorosa. | Te permite detectar debilidades ocultas en el código base y posibles fallos estructurales en la arquitectura. |
| **Automatización** | Crear herramientas CLI, validadores de estándares o *fitness functions* (ej. usando *ArchUnit* en Java). | Haces más efectivo al equipo eliminando tareas repetitivas y automatizas el cumplimiento de la arquitectura. |
| **Code Reviews** | Revisar código de forma frecuente junto al equipo. | Aunque no escribes código, te mantienes cerca de la implementación, aseguras el cumplimiento arquitectónico y detectas oportunidades de *mentoring*. |

Mantener este equilibrio te asegura seguir siendo un arquitecto conectado con la realidad técnica del equipo, capaz de tomar decisiones informadas y pragmáticas.