# ADR-004: Selección de Runtime para Pipelines de RAG y Agentes basados en LLMs

* **Estado:** Aprobado
* **Fecha:** 5 de Diciembre de 2026
* **Contexto:** Plataformas RAG complejas y Sistemas Agénticos multi-herramienta.

---

## 1. Contexto y Problema
Un sistema RAG o Agéntico en producción ejecuta pipelines donde el **90% al 98% del tiempo de ciclo** corresponde a llamadas de red salientes no locales (I/O Bound):
- Invocación de embeddings.
- Consultas vectoriales densas e híbridas (BM25 + Vector).
- Herramientas externas (APIs REST de terceros, SQL, navegación web).
- Generación de respuestas vía inferencia LLM remota con *streaming* continuo de tokens.

Bajo un modelo tradicional de servidor web sincrónico (ej. WSGI tipo Gunicorn con hilos sincrónicos del SO):
1. Cada hilo del sistema operativo asignado a una petición se bloquea en llamadas de sockets (`recv()`), sin consumir CPU pero ocupando recursos de pila de memoria (~8 MB por hilo en Linux) y estructuras del kernel.
2. Cuando el tráfico concurrente supera el tamaño del pool de hilos ($N_{hilos} \le 200$), las peticiones entrantes deben encolarse a nivel de socket del sistema operativo.
3. Esto genera un efecto cascada (*head-of-line blocking*) que deteriora exponencialmente el percentil 99 de latencia (**p99**), provocando *timeouts* masivos.

## 2. Decisión Arquitectónica
Se decide adoptar un runtime basado en un **Bucle de Eventos Asíncrono no bloqueante (Async Event Loop)** (ej. FastAPI + Uvicorn/`uvloop` en Python, o Node.js / Tokio en Rust) para la capa de orquestación de RAG y Agentes, gobernado por las siguientes reglas estrictas:

### A. Rigor Concurrencia vs. Paralelismo
- **No confundir I/O concurrente con paralelismo de CPU:** El bucle de eventos corre sobre **un único hilo de CPU**. La multiplexación de I/O permite *concurrencia de entrada/salida* mediante llamadas al sistema del kernel (`epoll` en Linux, `kqueue` en BSD/macOS). Las tareas de red se ejecutan simultáneamente en los servidores remotos (DB vectorial, LLM provider), no en el hilo de la aplicación.
- **Uso estricto de clientes asíncronos:** Toda llamada de red debe utilizar sockets no bloqueantes (`httpx.AsyncClient`, `aiohttp`, librerías de clientes vectoriales con soporte nativo de corrutinas). Prohibido el uso de `requests` sincrónico dentro del hilo principal.

### B. Aislamiento de Tareas Intensivas en CPU (CPU-Bound)
Un bucle de eventos se degrada drásticamente si una corrutina bloquea la CPU durante más de unos pocos milisegundos, ya que detiene el procesamiento de eventos de red para todas las demás sesiones:
- Tareas locales pesadas (ej. rerankers locales con Cross-Encoders, tokenización de miles de documentos, parseo intensivo de PDFs): **Nunca deben ejecutarse directamente en la corrutina principal.**
- **Solución:** Delegación explícita fuera del hilo principal usando `asyncio.to_thread` / `run_in_executor` (ThreadPoolExecutor) o, en casos de alta carga matemática bajo CPython (evitando contención del GIL), mediante `ProcessPoolExecutor` o un microservicio de inferencia dedicado (Triton/vLLM/FastChat).

## 3. Consecuencias y Compensaciones (Trade-offs)

### Positivas
* **Estabilidad del p99:** El Event Loop procesa inmediatamente la aceptación de nuevas conexiones sin depender de un hilo por cliente.
* **Huella de memoria mínima:** Pasar de miles de hilos del SO a miles de corrutinas (`Tasks`) reduce el consumo de memoria de gigabytes a solo unos pocos megabytes (la estructura de una corrutina en memoria pesa apenas unos kilobytes).
* **Streaming eficiente token a token:** Facilidad nativa para mantener miles de conexiones HTTP abiertas (Server-Sent Events / WebSockets) transmitiendo texto tokenizado sin agotar descriptores de subprocesos.
* **I/O concurrent Fan-Out:** Permite lanzar paralelismo de red en el Retrieval (ej. vector search + keyword search + web search simultáneos vía `asyncio.gather`) esperando únicamente el tiempo de la llamada más lenta, sin costo de creación de hilos del SO.

### Negativas / Mitigaciones
* **Riesgo de bloqueo global por bibliotecas heredadas:** Si un desarrollador usa una llamada sincrónica bloqueante dentro de una corrutina, congela a todos los usuarios del worker.
  * *Mitigación:* Linters estrictos (ej. `flake8-async`) y monitorización de *Event Loop Lag* en observabilidad (APM).
* **Complejidad de depuración:** Los stack traces asíncronos pierden la secuencialidad convencional y las excepciones no capturadas en tareas en segundo plano pueden pasar desapercibidas sin un manejo riguroso de grupos de tareas (`asyncio.TaskGroup`).

![](/assets/sync-secuential-vs-async-concurrence.svg)