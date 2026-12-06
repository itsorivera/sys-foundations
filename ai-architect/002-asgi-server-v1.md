# ADR-005: Selección y Configuración de Servidor ASGI de Alto Rendimiento

* **Estado:** Aprobado
* **Fecha:** 5 de Diciembre de 2026
* **Contexto:** Servicio de orquestación de RAG, streaming de inferencia y llamadas a herramientas (FastAPI).

---

## 1. Contexto y Problema
FastAPI implementa la especificación ASGI (referenciada por la especificación comunitaria mantenida por encode/Django Software Foundation), pero no incluye un servidor HTTP propio para producción. Se requiere un servidor que:
- Procese parsing HTTP y TLS con sobrecarga de CPU mínima.
- Reemplace la implementación estándar de bucle de eventos de Python (`asyncio` vanilla) por una alternativa de baja latencia escrita en C.
- Administre múltiples procesos independientes para sortear el CPython Global Interpreter Lock (GIL) y aprovechar los múltiples núcleos del contenedor/instancia.

## 2. Decisión
Se selecciona **Uvicorn** utilizando **uvloop** y **httptools**, desplegado bajo el gestor de procesos **Gunicorn** (o el worker manager nativo de Uvicorn según el entorno de ejecución), siguiendo la arquitectura descrita en la documentación de FastAPI y Encode:

### A. Componentes del Runtime
1. **Motor de Bucle (`uvloop`):** Sustituto de `asyncio` basado en `libuv` (el motor C subyacente de Node.js). Ofrece un rendimiento de I/O cercano al código C nativo (evitando la sobrecarga de Python en las llamadas a `epoll`/`kqueue`).
2. **Parser HTTP (`httptools`):** Enlace en C para el parser HTTP de NodeJS/Nginx (`llhttp`), garantizando un tiempo mínimo de CPU en la deserialización de headers y chunks HTTP.
3. **Gestor de Procesos (Worker Model):** 
   - En entornos de contenedor único/VM: Se utiliza **Gunicorn** como *Process Manager* maestro con la clase de trabajador `UvicornWorker` (`gunicorn -k uvicorn.workers.UvicornWorker`).
   - En entornos Kubernetes con *micro-containers* (1 o 2 vCPU por pod): Se utiliza Uvicorn directamente con 1 o 2 workers para evitar contención de cuotas de CPU (*CFS throttling*).

### B. Configuración Crítica para Reducción de Latencia
* **Conexiones Concurrentes (`--limit-concurrency`):** Fijar un umbral máximo de corrutinas concurrentes por proceso (ej. 1000) para evitar saturación del Event Loop; una vez superado, rechaza peticiones con HTTP 503 inmediatamente en vez de degradar el p99 de las peticiones en curso.
* **Keep-Alive (`--timeout-keep-alive`):** Configurado a 65-75 segundos (superior al timeout de balanceadores de carga como AWS ALB/Cloudflare, que típicamente usan 60 segundos) para evitar condiciones de carrera TCP (`502 Bad Gateway` por cierre abrupto de socket).
* **Backlog de Sockets (`--backlog`):** Ajustado a 2048 para absorber ráfagas momentáneas antes de la aceptación del socket.

## 3. Consecuencias

### Positivas
* **Throughput:** Multiplica entre 2x y 4x la capacidad de procesamiento de requests/segundo frente a servidores ASGI en Python puro (ej. Daphne).
* **Aislamiento de fallos:** Un fallo de memoria o excepción crítica en un worker solo elimina ese proceso hijo; el proceso maestro reengendra (*fork/spawn*) un nuevo worker sin caída del servicio.

### Negativas / Mitigaciones
* **Estado en memoria compartida:** Al ser múltiples procesos del SO independientes, no se puede almacenar estado en memoria global de Python (cachés locales, singletons de conexiones compartidas entre workers).
  * *Mitigación:* Se desacopla el estado hacia almacenes externos (Redis/Dragonfly) y se instancian pools de conexiones por cada worker.

---
## Referencias
- Especificación ASGI: https://asgi.readthedocs.io/
- Documentación de Despliegue de FastAPI (Server Workers): https://fastapi.tiangolo.com/deployment/server-workers/
- Documentación Oficial de Uvicorn: https://www.uvicorn.org/
- uvloop Architecture (MagicStack): https://github.com/MagicStack/uvloop