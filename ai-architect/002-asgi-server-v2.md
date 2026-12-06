# ADR-005: Selección, Configuración de Servidor ASGI y Topología de Workers Multinúcleo

* **Estado:** Aprobado (Ampliación Técnica)
* **Fecha:** 5 de Diciembre de 2026
* **Contexto:** Plataforma de inferencia y orquestación RAG/Agentes de alto rendimiento sobre FastAPI.

---

## 1. Contexto y Problema
El bucle de eventos (`asyncio`/`uvloop`) dentro de un único proceso de Python ejecuta su flujo en el *Main Thread*. Por diseño del lenguaje CPython, el **Global Interpreter Lock (GIL)** restringe la ejecución de bytecode a un único hilo a la vez por proceso. 

Aunque el I/O es no bloqueante a nivel de sockets del SO, el procesamiento en CPU (deserialización de esquemas JSON con Pydantic, renderizado de templates de prompts, tokenización local, cabeceras HTTP) requiere tiempo de ejecución de CPU. Un único bucle de eventos no puede explotar los múltiples núcleos (*cores*) de una máquina física o instancia virtual.

## 2. Decisión Arquitectónica: Modelo Multi-Proceso ASGI

### A. Diferenciación Rigurosa: Procesos vs. Hilos
- Para explotar $N$ cores de CPU del servidor host, **se deben instanciar $N$ Procesos del Sistema Operativo independientes** (no hilos).
- Cada Proceso Worker de Uvicorn posee:
  1. Su propio espacio de direcciones de memoria virtual (aislado por el kernel).
  2. Su propio intérprete de CPython con su respectivo GIL.
  3. Su propio hilo principal (*Main Thread*) ejecutando una instancia aislada de `uvloop`.
- **Resultado:** Se logra verdadero paralelismo de cómputo en CPU para las tareas locales de la aplicación y concurrencia cooperativa masiva para las llamadas I/O salientes en cada núcleo.

```
Host (Servidor con 4 Cores)
├── Proceso Maestro (Gunicorn / Uvicorn Manager - Solo coordina señales de SO)
│     ├── OS Process 1 (Core 0) ──> [Main Thread + uvloop] ──> Concurrencia de miles de corrutinas
│     ├── OS Process 2 (Core 1) ──> [Main Thread + uvloop] ──> Concurrencia de miles de corrutinas
│     ├── OS Process 3 (Core 2) ──> [Main Thread + uvloop] ──> Concurrencia de miles de corrutinas
│     └── OS Process 4 (Core 3) ──> [Main Thread + uvloop] ──> Concurrencia de miles de corrutinas
```

### B. Topología según el Entorno de Despliegue

#### 1. Entorno Máquina Virtual / Bare-Metal (Servidor Clásico)
- **Fórmula canónica:** Se utiliza Gunicorn gestionando Uvicorn Workers:
  $$N_{workers} = (2 \times \text{cores}) + 1$$
  *(O exactamente $1 \times \text{core}$ en cargas RAG con intensiva serialización JSON para evitar contención de contexto en la CPU).*
- **Compartición de Sockets:** El proceso maestro abre el socket TCP (`SO_REUSEPORT` / file descriptor compartido) y el kernel de Linux distribuye las conexiones entrantes entre los procesos workers.

#### 2. Entorno Contenedores / Kubernetes (Producción a Gran Escala)
- **Desacoplamiento del Multi-Worker:** En lugar de ejecutar un contenedor grande con 16 workers, se aplica el principio de contenedor de propósito único:
  - **Dimensión del Pod:** Contenedores ligeros configurados con **1 a 2 vCPU**.
  - **Workers por Pod:** **1 a 2 workers** por contenedor (ejecutando Uvicorn directamente con `--workers 1` o `--workers 2`).
- **Justificación:** 
  1. **Evitar CFS Throttling:** Los límites de CPU de Kubernetes (`cpu limits`) aplicados mediante *cgroups Completely Fair Scheduler* causan pausas abruptas en procesos concurrentes cuando exceden la cuota en ventanas de 100ms. Pocos workers por pod mitigan este problema.
  2. **Granularidad de Autoescalado:** Escalar añadiendo Pods pequeños permite un ajuste mucho más elástico de la capacidad que añadir bloques rígidos de muchos cores.
  3. **Aislamiento:** La caída por Out-Of-Memory (OOMKilled) de un proceso no derriba la capacidad de un nodo completo.

## 3. Consecuencias y Compensaciones

### Positivas
* **Aprovechamiento al 100% del silicio:** Tareas de serialización Pydantic y parseo HTTP escalan linealmente con el conteo de núcleos del host.
* **Escala simétrica:** Cada worker atiende concurrentemente miles de corrutinas de I/O mientras los cores ejecutan en paralelo real el código de CPU.

### Negativas / Restricciones
* **Pools de Conexiones Multiplicados:** Al existir $P$ procesos independientes por host o contenedor, no existe un pool único de clientes de red. Si configuras un pool de 20 conexiones a la base de datos vectorial en la app, 4 workers consumirán $4 \times 20 = 80$ conexiones al upstream.
* **Memoria Base:** Cada proceso del SO consume su propia memoria de carga de librerías Python (`site-packages`, runtime de CPython), incrementando la huella de memoria base (típicamente $100\text{--}250\text{ MB}$ por worker solo al arrancar).

---
## Referencias
- Gunicorn Design Philosophy (Worker Model): https://docs.gunicorn.org/en/stable/design.html
- FastAPI Documentation on Deployment Concepts & Resource Utilization: https://fastapi.tiangolo.com/deployment/concepts/
- Linux Kernel Documentation on SO_REUSEPORT: https://man7.org/linux/man-pages/man7/socket.7.html

![](/assets/wrapper-app-layers.png)