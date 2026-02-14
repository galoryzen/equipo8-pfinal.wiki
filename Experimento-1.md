# Experimento de Rendimiento — ASR-01 (Motor de Búsqueda)

## Título del Experimento

Validación de rendimiento del motor de búsqueda de hospedaje por ciudad, fechas y capacidad en hora pico (ASR-01).

## Propósito del Experimento

Usando la técnica de cache-aside combinada con escalado horizontal queremos demostrar que el `SearchService` mantiene una latencia p95 ≤ 800ms bajo carga representativa de hora pico (400–600 TPM). La incertidumbre principal está en (1) el hit ratio efectivo de la caché y (2) la frecuencia de invalidaciones/sincronización que podrían forzar solicitudes a la base de datos.

## Resultados Esperados

- Latencia p95 de búsqueda ≤ 800ms bajo carga de hora pico (≥ 400 TPM).
- Tasa de errores: priorizar la detección y minimización de `429` (Too Many Requests) y `408` (Request Timeout); mantener `5xx` por debajo de 0.1% como objetivo secundario.

## Recursos Requeridos

- Lenguaje y runtime: Python 3.11+.
- Framework y servidor ASGI: FastAPI + Uvicorn.
- Contenerización: Docker (imágenes reproducibles); ECR opcional.
- Orquestación / Hosting: AWS ECS (Fargate) con ALB; Kubernetes opcional.
- Base de datos: PostgreSQL (RDS) — accesado por `CatalogClient`.
- Caché: Redis (ElastiCache) siguiendo patrón cache-aside.
- Observabilidad: AWS CloudWatch para métricas de infraestructura (DB, CPU, red). El cálculo de latencias y reportes de prueba será realizado por la herramienta de carga (`k6` o `Locust`).
- Pruebas de carga: k6 o Locust (escenarios 400–600 TPM).
- Herramienta de análisis: Grafana/Prometheus y scripts Python (pandas); Google Sheets opcional.
- Librerías: redis-py, SQLAlchemy 2.0, HTTPX, Pydantic v2.

## Elementos de Arquitectura Involucrados

- ASR-01 (SLO objetivo) — definición y umbrales del experimento.
- `SearchService` (FastAPI / Uvicorn) — lógica de búsqueda y orquestación de consultas.
- `CacheClient` (cliente a Redis) — responsable de lecturas/escrituras cache-aside.
- `CatalogClient` (cliente a PostgreSQL) — responsable de consultas de catálogo cuando hay cache-miss.
- ALB / API Gateway — enrutamiento y balanceo hacia réplicas del servicio.

Punto de sensibilidad: la coherencia y tasa de invalidación de la caché (hit ratio) y la latencia de consultas a PostgreSQL.

## Esfuerzo Estimado

Total: 16 horas (4 horas por desarrollador)

| Actividad | Horas |
|---|---:|
| Preparar entorno y dataset / imágenes Docker | 4 |
| Implementar scripts y métricas / escenarios de carga | 4 |
| Ejecutar pruebas y observabilidad | 4 |
| Analizar resultados y documentar | 4 |

## Hipótesis de Diseño

- Con cache-aside y un aprovisionamiento de réplicas dinámicas del `SearchService`, el p95 se mantendrá ≤ 800ms bajo 400–600 TPM.
- Si el hit ratio cae por debajo de ~50–60% o las invalidaciones son frecuentes, el SLO se verá comprometido.
 - Si el hit ratio cae por debajo de ~50–60% o las invalidaciones son frecuentes, el SLO se verá comprometido.
 - La creación y mantenimiento de índices adecuados en `CatalogDB` (columnas como `ciudad`, `fecha_inicio`, `fecha_fin` y `capacidad`) reducirá la latencia de consultas en cache-miss y contribuirá a alcanzar el objetivo de p95; la condición de disponibilidad debe gestionarse mediante cache o proyecciones para evitar escrituras/actualizaciones frecuentes.

## Punto de Sensibilidad

La incertidumbre está en la razón operativa: con cache-aside, la alta frecuencia de actualizaciones puede causar invalidaciones constantes de la caché; si eso ocurre, la mayoría de las búsquedas golpearán la BD y la latencia aumentará.

## Historia de arquitectura asociada

Como viajero que busca hospedaje por ciudad, fechas y capacidad,
cuando realice una búsqueda en hora pico (400+ TPM),
dado que el sistema debe atender altas tasas de concurrencia y sincronización de datos,
quiero recibir resultados de hospedaje disponibles en menos de 800ms (p95)
para evitar degradación en la experiencia de búsqueda y pérdidas de conversión.

## Nivel de Incertidumbre

Medio — debido a que la coherencia de la caché, su estrategia de invalidación y la carga puesta por las múltiples réplicas son la principal incógnita del experimento.

## Estilos de arquitectura asociados

- Microservicios: despliegues independientes y escalado horizontal.
- Event-Driven Architecture (EDA): sincronización asíncrona de proyecciones/caches.

## Tácticas de rendimiento

Táctica | Descripción
---|---
Cache-aside (Redis) | Uso de cache-aside con claves compuestas por criterios de búsqueda; TTL y políticas de invalidación controladas para reducir cargas a la BD.
Indexación | Creación y mantenimiento de índices en columnas usadas por filtros y ordenamientos (ciudad, fecha_inicio, fecha_fin, capacidad) para acelerar consultas; evitar indexar columnas de alta volatilidad como la disponibilidad y gestionarlas mediante cache o proyecciones.
Aprovisionamiento de réplicas dinámicas | Auto-scaling horizontal con réplicas activadas/desactivadas según demanda para mantener p95 objetivo.
--
Connection pooling | Pooling eficiente de conexiones a PostgreSQL para evitar latencias por apertura/cierre de conexiones.
Rate limiting y backpressure | Limitar y encolar solicitudes en el borde (ALB/API Gateway) para proteger la capa de aplicación y la BD.
Retries con jitter | Reintentos con backoff exponencial y jitter para reducir ráfagas de reintentos en fallos transitorios.
Warm-up / pre-populate cache | Precalentar cachés y/o pre-popular datos críticos antes de la ventana de alta demanda para mejorar hit ratio.
Monitoreo y alerting | Métricas y alertas para hit ratio, latencias p50/p95/p99, tasa de 429/408/5xx y utilización de BD (CPU, IOPS).

## Listado de componentes

Componente | Propósito y comportamiento esperado | Tecnología asociada
---|---|---
`SearchService` | Servicio principal que atiende solicitudes de búsqueda, aplica cache-aside y expone métricas de latencia. | Python, FastAPI + Uvicorn
`Cache (Redis)` | Cache-aside con TTLs y métricas de hit/miss; responsable de reducir cargas a la BD y mejorar latencias. | Redis / ElastiCache
`CatalogDB` | Base de datos relacional con inventario y disponibilidad; optimizada mediante índices. | PostgreSQL (RDS)
`Load Balancer (ALB)` | Distribuye tráfico hacia réplicas del `SearchService` y aplica políticas de rate limiting si configurado. | AWS ALB
`Load Generator` | Generador de carga para simular tráfico real y medir latencias/errores (k6 o Locust). | k6 / Locust
`Observability` | Recolección de métricas infra (CPU, IOPS DB, latencias) y alarmas; CloudWatch guarda métricas y alarmas. | AWS CloudWatch
`Orquestador / Auto-scaling` | Despliegue y autoscaling de réplicas del servicio según políticas y métricas. | AWS ECS (Fargate) / Auto Scaling

## Conectores evaluados

Conector | Comportamiento deseado en el experimento | Tecnología asociada
---|---|---
Load Generator → ALB | Generación de tráfico a través del ALB para simular acceso real; ALB aplica rate limits si configurado. | k6/Locust → AWS ALB
ALB → `SearchService` | Distribución de solicitudes entre réplicas; salud, sticky sessions si necesarias y soporte de TLS. | AWS ALB → FastAPI (Uvicorn)
`SearchService` → Redis | Lectura/escritura cache-aside; consultas rápidas, TTL, métricas de hit/miss y operaciones de invalidación. | redis-py → Redis / ElastiCache
`SearchService` → CatalogDB | Consultas en cache-miss; uso de índices y connection pooling. | SQLAlchemy → PostgreSQL (RDS)
Observability → CloudWatch | Envío de métricas infra (CPU, IOPS DB, latencia de red) y logs de sistema; alarmas para thresholds críticos. | AWS CloudWatch
`SearchService` → Trace/Logs collector (opcional) | Exportar trazas y logs para diagnóstico en pruebas fallidas (opcional, para trazabilidad detallada). | OpenTelemetry (opcional)

## Tecnología asociada al experimento

- Lenguajes: Python, TypeScript
- Plataforma de despliegue: Local / Docker (Linux Containers)
- Base de datos: SQLite (para pruebas locales) o PostgreSQL (RDS) para ensayos realistas
- Herramienta de análisis: Google Sheets o scripts Python (pandas)
- Librerías: httpx, redis-py, SQLAlchemy, React
- Frameworks: FastAPI

## Distribución de actividades por integrante

Integrante | Tareas a realizar | Esfuerzo estimado
---|---|---:|
Isaac Blanco | Definición del SLO y criterios de éxito; diseño del plan de medición (métricas, dashboards, alarmas). | 4 h
Nicolás Calero | Construcción e implementación del `SearchService` (endpoints de búsqueda, lógica cache-aside, integración con `CacheClient` y `CatalogDB`), pruebas unitarias e integración, y métricas de aplicación (instrumentación para CloudWatch). | 4 h
José García | Preparar `Dockerfile`, configurar pipeline CI (build/tests), despliegue en ECS/Fargate; configurar ALB, target groups y políticas de auto-scaling dinámico. | 4 h
Raúl López | Diseñar y ejecutar escenarios de carga con `k6`/`Locust`; recolectar latencias p50/p95/p99, tasas 429/408/5xx y generar reportes. | 4 h
