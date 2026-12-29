Dominar estas definiciones y sus ejemplos prácticos permite identificar con precisión qué capacidad exige el negocio y evitar confundir conceptos que suelen solaparse en las conversaciones técnicas.

## 1. Características Operativas

Estas capacidades se solapan fuertemente con Operaciones y DevOps, ya que determinan cómo se comporta el sistema en tiempo de ejecución y cómo responde ante fallos o picos de demanda.

| **Característica** | **Definición** | **Ejemplo práctico** |
| :--- | :--- | :--- |
| **Disponibilidad** (*Availability*) | Porcentaje de tiempo que el sistema debe estar operativo; si es 24/7, exige mecanismos de recuperación rápida ante fallos. | Una pasarela de pagos que requiere un SLA del 99.99% (menos de 52 minutos de caída al año) mediante nodos redundantes. |
| **Continuidad** (*Continuity*) | Capacidad de recuperación ante desastres (*disaster recovery*). | Conmutación automática (*failover*) de la base de datos principal a una réplica en otra región geográfica tras un incendio en el centro de datos. |
| **Rendimiento** (*Performance*) | Qué tan bien responde el sistema bajo carga; se mide con pruebas de estrés, análisis de picos y tiempos de respuesta. | Un motor de búsqueda de vuelos que debe devolver resultados en menos de 200 ms durante el *Black Friday*. |
| **Recuperabilidad** (*Recoverability*) | Qué tan rápido debe volver en línea el sistema tras un desastre para asegurar la continuidad del negocio (incluye *backups* y hardware duplicado). | Un sistema hospitalario con un RTO (*Recovery Time Objective*) de 15 minutos tras un ataque de *ransomware* mediante *snapshots* inmutables. |
| **Fiabilidad / Seguridad física** (*Reliability/Safety*) | Si el sistema debe ser a prueba de fallos (*fail-safe*), crítico para la vida humana o si su fallo implica pérdidas económicas masivas. | El software de control de frenado de un tren autónomo o un sistema de *trading* algorítmico donde un error cuesta millones por segundo. |
| **Robustez** (*Robustness*) | Capacidad del sistema para manejar errores y condiciones límite mientras se ejecuta (como cortes de red o energía). | Una aplicación móvil de reparto que guarda las entregas en local y sincroniza sin perder datos cuando el repartidor entra en un túnel sin señal. |
| **Escalabilidad** (*Scalability*) | Capacidad del sistema para seguir operando y manteniendo su rendimiento a medida que aumenta el número de usuarios o peticiones. | Una plataforma de *streaming* que soporta pasar de 10,000 a 2 millones de usuarios concurrentes añadiendo instancias sin degradar la reproducción. |

---

## 2. Características Estructurales

El arquitecto tiene responsabilidad directa o compartida sobre la calidad interna del código, su modularidad y el control del acoplamiento entre componentes.

| **Característica** | **Definición** | **Ejemplo práctico** |
| :--- | :--- | :--- |
| **Configurabilidad** (*Configurability*) | Facilidad con la que los usuarios finales pueden cambiar aspectos de la configuración del software a través de interfaces. | Un panel de administración donde el cliente activa o desactiva flujos de aprobación y cambia reglas de impuestos sin tocar código. |
| **Extensibilidad** (*Extensibility*) | Qué tan bien la arquitectura acomoda cambios que amplían su funcionalidad existente. | Un sistema de *e-commerce* con arquitectura de *plugins* que permite añadir un nuevo método de pago sin modificar el núcleo de facturación. |
| **Instalabilidad** (*Installability*) | Facilidad para instalar el sistema en todas las plataformas necesarias. | Un software empresarial empaquetado en contenedores Docker y *charts* de Helm que se despliega con un solo comando en cualquier clúster Kubernetes. |
| **Aprovechamiento / Reuso** (*Leverageability/Reuse*) | Grado en que los componentes comunes del sistema pueden reutilizarse en múltiples productos. | Una librería interna de autenticación y diseño UI compartida por las cinco aplicaciones web distintas de un banco. |
| **Localización** (*Localization*) | Soporte para múltiples idiomas en pantallas de entrada/consulta y en campos de datos. | Una aplicación global que adapta formatos de fecha, moneda, sentido de lectura (RTL) e idiomas según la configuración regional del usuario. |
| **Mantenibilidad** (*Maintainability*) | Facilidad para aplicar cambios, corregir defectos y mejorar el sistema a lo largo del tiempo. | Un monolito modular con bajo acoplamiento y alta cobertura de pruebas donde añadir un campo a una factura toma horas en lugar de semanas. |
| **Portabilidad** (*Portability*) | Capacidad del sistema para ejecutarse en más de una plataforma (hardware, sistema operativo o motor de base de datos). | Un ERP diseñado sobre una capa de abstracción de datos que permite migrar de Oracle DB a PostgreSQL o SAP DB sin reescribir la lógica de negocio. |
| **Actualizabilidad** (*Upgradeability*) | Facilidad y rapidez para actualizar a una versión más nueva tanto en servidores como en clientes. | Una aplicación de escritorio con actualizaciones silenciosas en segundo plano o un *backend* que soporta despliegues *blue-green* sin tiempo de inactividad. |

---

## 3. Características de Nube (Cloud)

La omnipresencia de la nube introduce capacidades dinámicas del proveedor y restricciones geográficas que condicionan el estilo arquitectónico.

| **Característica** | **Definición** | **Ejemplo práctico** |
| :--- | :--- | :--- |
| **Escalabilidad bajo demanda** (*On-demand scalability*) | Capacidad del proveedor *cloud* para escalar recursos dinámicamente según la demanda. | Un grupo de autoescalado que aprovisiona nuevas máquinas virtuales automáticamente cuando el uso de CPU supera el 70%. |
| **Elasticidad bajo demanda** (*On-demand elasticity*) | Flexibilidad del proveedor *cloud* para responder a picos repentinos de demanda de recursos (y reducirlos al bajar). | Funciones *serverless* (como AWS Lambda) que escalan de 0 a 10,000 ejecuciones simultáneas en segundos durante el lanzamiento de entradas de un concierto. |
| **Disponibilidad por zonas** (*Zone-based availability*) | Capacidad del proveedor para separar recursos en zonas de cómputo aisladas y lograr sistemas más resilientes. | Desplegar una aplicación en tres Zonas de Disponibilidad (AZ) distintas dentro de la misma región para sobrevivir a la caída eléctrica de un centro de datos. |
| **Privacidad y seguridad por región** (*Region-based privacy and security*) | Capacidad legal del proveedor para almacenar datos cumpliendo leyes de residencia geográfica de distintos países. | Configurar el almacenamiento de datos de ciudadanos europeos exclusivamente en centros de datos ubicados dentro de la Unión Europea. |

---

## 4. Características Transversales (Cross-Cutting)

Estas características escapan a las categorías anteriores, pero imponen restricciones de diseño críticas que atraviesan múltiples capas del sistema.

| **Característica** | **Definición** | **Ejemplo práctico** |
| :--- | :--- | :--- |
| **Accesibilidad** (*Accessibility*) | Facilidad con la que todos los usuarios acceden al sistema, incluidos aquellos con discapacidades (daltonismo, pérdida auditiva, etc.). | Una aplicación web bancaria que cumple con el estándar WCAG AA, navegable 100% por teclado y compatible con lectores de pantalla. |
| **Archivabilidad** (*Archivability*) | Restricciones del sistema para archivar o eliminar datos tras un período de tiempo específico. | Un sistema de historial clínico que mueve automáticamente a almacenamiento frío (*cold storage*) los registros con más de 5 años sin actividad. |
| **Autenticación** (*Authentication*) | Requisitos de seguridad para asegurar que los usuarios son quienes dicen ser. | Implementación de inicio de sesión único (SSO) con OAuth 2.0 y autenticación multifactor (MFA) obligatoria. |
| **Autorización** (*Authorization*) | Requisitos para asegurar que los usuarios solo accedan a funciones específicas (por caso de uso, subsistema, regla de negocio o nivel de campo). | Un sistema de RR. HH. donde los gerentes ven el salario de su equipo, pero el campo queda oculto para el resto de los empleados (RBAC/ABAC). |
| **Legal** (*Legal*) | Restricciones legislativas bajo las que opera el sistema (protección de datos, leyes financieras o derechos de reserva). | Cumplimiento estricto del derecho al olvido de GDPR o pistas de auditoría inmutables exigidas por la ley Sarbanes-Oxley (SOX). |
| **Privacidad** (*Privacy*) | Capacidad del sistema para encriptar y ocultar transacciones incluso frente a empleados internos (como DBAs o arquitectos de red). | Encriptación a nivel de aplicación (*client-side encryption*) de los saldos bancarios antes de guardarlos, impidiendo que un DBA vea los montos reales. |
| **Seguridad** (*Security*) | Reglas y restricciones sobre encriptación en bases de datos, comunicación en red entre sistemas internos y acceso remoto. | Uso obligatorio de mTLS (*Mutual TLS*) para toda comunicación entre microservicios internos y encriptación AES-256 en reposo. |
| **Soportabilidad** (*Supportability*) | Nivel de soporte técnico requerido; grado en que se necesitan *logs* y herramientas para depurar errores en el sistema. | Inclusión de *tracing* distribuido (OpenTelemetry) y *logs* estructurados con IDs de correlación para rastrear un fallo a través de 15 servicios. |
| **Usabilidad / Alcanzabilidad** (*Usability/Achievability*) | Nivel de capacitación requerido para que los usuarios logren sus objetivos con la aplicación. | Una interfaz de punto de venta (POS) tan intuitiva que un cajero nuevo puede operarla sin errores tras 10 minutos de entrenamiento. |

---

## 5. El catálogo de la norma ISO (y su límite frente al dominio)

La Organización Internacional de Normalización (ISO) publica una lista de capacidades que se solapa con la taxonomía anterior, pero ofrece subcategorías muy útiles para desambiguar requisitos en contratos o especificaciones técnicas:

- **Eficiencia de rendimiento:** Mide el rendimiento frente a los recursos usados. Se divide en *comportamiento temporal* (tiempos de respuesta y *throughput*), *utilización de recursos* y *capacidad* (límites máximos).
- **Compatibilidad:** Capacidad de intercambiar información o compartir entorno. Incluye *coexistencia* (compartir hardware/software sin degradar otros productos) e *interoperabilidad* (intercambio de información mediante APIs).
- **Usabilidad:** Uso efectivo, eficiente y satisfactorio. Incluye *reconocibilidad de idoneidad*, *capacidad de aprendizaje* (*learnability*), *protección contra errores de usuario* y *accesibilidad*.
- **Fiabilidad:** Funcionamiento bajo condiciones específicas durante un tiempo determinado. Agrupa *madurez*, *disponibilidad*, *tolerancia a fallos* y *recuperabilidad*.
- **Seguridad:** Protección de datos según autorización. Comprende *confidencialidad*, *integridad*, *no repudio* (probar que una acción ocurrió), *responsabilidad/trazabilidad* (*accountability*) y *autenticidad*.
- **Mantenibilidad:** Efectividad para modificar el software. Se desglosa en *modularidad*, *reusabilidad*, *analizabilidad* (facilidad para obtener métricas concretas), *modificabilidad* y *testabilidad*.
- **Portabilidad:** Transferencia entre entornos. Incluye *adaptabilidad*, *instalabilidad* y *reemplazabilidad*.

### Exclusión clave: Idoneidad funcional (*Functional suitability*)
La norma ISO incluye una octava categoría compuesta por *completitud funcional*, *corrección funcional* e *idoneidad funcional*. Desde el punto de vista de la arquitectura moderna, **esta categoría no debe considerarse una característica arquitectónica**, ya que describe los requisitos motivacionales y de negocio para construir el software (el *qué* del dominio del problema), y no las capacidades estructurales que soportan al sistema.