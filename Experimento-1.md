# Experimento de Rendimiento — ASR-01 (Motor de Búsqueda)

## Título del Experimento

Validación de rendimiento del motor de búsqueda de hospedaje por ciudad, fechas y capacidad en hora pico (ASR-01)

## Propósito del Experimento

Como viajero que busca hospedaje por ciudad, fechas y capacidad, cuando realice una búsqueda dado operación en hora pico (400+ TPM), quiero obtener resultados de hospedajes disponibles; esto debe suceder en menos de 800ms (p95).

El experimento valida que la implementación del `SearchService` y sus dependencias (cache, BD, ALB) permiten cumplir el SLO de ASR-01 bajo carga representativa de hora pico.

## Resultados Esperados

- Latencia p95 de búsqueda ≤ 800ms bajo carga de hora pico (≥ 400 TPM).
- Tasa de errores 5xx mantenida en < 0.1% durante la prueba.
- No pérdida significativa de solicitudes debida a caídas de instancias; degradación controlada y recuperable.
- Evidencia: métricas p95, logs de ALB/CloudWatch, traces (OTel) y reportes de Locust.

## Recursos Requeridos

- Lenguaje y framework:
	- Python 3.11+ (entorno de ejecución para `SearchService`).
	- FastAPI (framework ASGI para el servicio de búsqueda).
	- Uvicorn (servidor ASGI de alto rendimiento).

- Librerías y clientes relevantes:
	- HTTPX (cliente HTTP async para llamadas entre servicios).
	- Pydantic v2 (validación de datos).
	- SQLAlchemy 2.0 (ORM async).

- Caché y persistencia (para validar latencias):
	- Redis (redis-py) para caching de resultados.
	- SQLite solo para pruebas locales y comparativas; para validar rendimiento real se utilizará PostgreSQL.

- Testing e instrumentación:
	- Pytest + pytest-asyncio para pruebas automatizadas.
	- Swagger/OpenAPI (FastAPI auto-generado) para pruebas funcionales rápidas.

## Elementos de Arquitectura Involucrados

- `SearchService` (FastAPI / Uvicorn) — motor de búsqueda.
- Cache: Redis para resultados frecuentes.
- ALB: balanceo y health checks (`/ready`).
- RDS PostgreSQL: consultas catalogadas y disponibilidad.
- CI/CD: GitHub Actions (canary/blue-green) para despliegues seguros.

## Esfuerzo Estimado

Total: 16 horas (4 horas por desarrollador)

| Actividad | Horas |
|---|---:|
| Preparar entorno y dataset | 4 |
| Implementar scripts y métricas | 4 |
| Ejecutar pruebas y observabilidad | 4 |
| Analizar resultados y documentar | 4 |

## Hipótesis de Diseño

- Con cache efectivo (Redis) y consultas optimizadas (índices adecuados), el `SearchService` en réplicas suficientes mantendrá p95 ≤ 800ms bajo 400+ TPM.
- Si la base de datos o la red se convierten en cuello de botella, el p95 aumentará por encima del SLO.

### Punto de Sensibilidad

El experimento asume que ciertos elementos son los principales puntos de sensibilidad; si alguno falla o se degrada puede provocar incumplimiento del SLO:

- Base de datos (PostgreSQL): si la latencia de consultas adversas excede 50–100ms por consulta promedio, se espera degradación en el p95 del servicio.
- Cache (Redis): hit ratio < 50% aumentará significativamente la carga de la BD y la latencia p95. Objetivo de hit ratio ≥ 60%.
- Réplicas del `SearchService`: menos de 3 réplicas bajo hora pico incrementa probabilidad de saturación y latencias elevadas.
- Conexiones y red: latencia de red entre `SearchService` y DB/Redis > 5–10ms por hop impactará p95.
- Health check / balanceo (ALB/NGINX): intervalos de health check > 10s o timeouts agresivos pueden retrasar la evacuación de instancias degradadas.

## Nivel de Incertidumbre

Medio — depende de la calidad del dataset de prueba, la configuración de cache e índices en PostgreSQL y del tamaño de las réplicas del servicio.

## Estilos de Arquitectura Asociados al Experimento

- Microservicios ligeros y stateless: `SearchService` desacoplado para permitir escalado horizontal rápido y despliegues independientes.
- Cache-first / Cache-aside: servir resultados desde Redis cuando sea posible; actualización de caché en background para reducir carga a la BD.
- CQRS ligero: separar caminos de lectura optimizados (proyecciones/indices) de las escrituras, reduciendo latencia en búsquedas.
- Event-driven para sincronización: eventos asíncronos (SQS/EventBridge) mantienen proyecciones y cachés actualizadas sin bloquear queries.
- Contenerización y orquestación: Docker + ECS/Fargate para despliegues reproducibles y auto-escalado.
- Observability-first: métricas p95/p99, traces distribuidos y logs estructurados integrados desde el inicio.
- Resiliencia y protección: implementar Circuit Breaker, Bulkhead y backpressure para evitar fallos en cascada hacia la BD.
- Canary / Blue-Green: despliegues controlados para verificar cambios sin impactar la hora pico.
- Geo-partitioning (opcional): particionado por país para reducir latencia y contención regional.

## Componentes (Microservicios) Involucrados

| Microservicio | Propósito | Métrica clave |
|---|---|---:|
| SearchService | Responder búsquedas por ciudad/fechas/capacidad | p95 búsqueda ≤ 800ms |
| Redis | Cache de resultados | Hit ratio objetivo ≥ 60% |
| PostgreSQL | Consultas de disponibilidad | p99 disponibilidad ≤ 200ms (si aplica)

## Conectores

- API Gateway / ALB: health checks cada 10s y enrutamiento por path.
- Redis: capa de cache para reducir carga BD.
- RDS PostgreSQL: almacenamiento y consultas de catálogo.

## Plan de Pruebas

1. Preparar dataset representativo y desplegar entorno de prueba (3 réplicas mín.).
2. Implementar escenarios de: búsquedas simples y con filtros (ciudad+fechas+capacidad).
3. Línea base: ejecutar carga baja y validar SLOs.
4. Escalar a hora pico: incrementar hasta 400–600 TPM y medir p95, errores y uso de recursos.
5. Inyectar degradación (apagar 1 réplica) y observar redistribución y MTTR.
6. Aplicar mitigaciones (aumentar réplicas, ajustar cache) y re-ejecutar para confirmar mejoras.

## Criterios de Éxito

- p95 búsqueda ≤ 800ms en ≥ 95% de las ejecuciones durante la prueba de hora pico.
- Errores 5xx < 0.1% durante la ventana de prueba.
- Recuperación ante pérdida de réplica en ≤ 3 minutos o con degradación tolerable.

## Tecnología Asociada

- Lenguaje y runtime: Python 3.11+.
- Framework y servidor ASGI: FastAPI + Uvicorn.
- Contenerización: Docker (imágenes reproducibles), ECR para registry.
- Orquestación / Hosting: AWS ECS (Fargate) con ALB; Kubernetes opcional.
- Base de datos: PostgreSQL (RDS) con réplicas de lectura y conexiones optimizadas.
- Caché: Redis (ElastiCache) siguiendo patrón cache-aside.
- Observabilidad: OpenTelemetry (traces), Jaeger, Prometheus + Grafana y/o AWS CloudWatch.
- Pruebas de carga y scripts: (escenarios parametrizados 400–600 TPM).
- CI/CD: GitHub Actions para build, test y despliegue (blue/green or canary).
- Infra como código: Terraform (recomendado para entornos reproducibles).
- Proxy / Balanceo: ALB / NGINX para TLS, health checks y rate limiting.
- Librerías clave: redis-py, SQLAlchemy 2.0, HTTPX, Pydantic v2.

## Distribución de actividades por desarrollador

| Desarrollador | Tareas | Esfuerzo Estimado |
|---|---|---:|
| Raúl López | Preparar entorno y dataset: desplegar ECS/Fargate (ECR), configurar health checks `/ready` y crear imágenes Docker reproducibles. | 4 h |
| Isaac Blanco | Implementar scripts y métricas: desarrollar escenarios de Locust, scripts de carga (400–600 TPM) y recolección de métricas. | 4 h |
| Nicolás Calero | Ejecutar pruebas y observabilidad: desplegar dashboards (Prometheus/Grafana o CloudWatch), configurar alarmas y capturar traces. | 4 h |
| José García | Analizar resultados y documentar: compilar reportes, calcular MTTR/% errores/pérdida de solicitudes y proponer recomendaciones. | 4 h |

## Justificación

ASR-01 es crítico para la conversión del producto: búsquedas lentas incrementan abandonos. Validar empíricamente que el motor de búsqueda cumple p95 ≤ 800ms en hora pico es requisito previo para reducir abandonos y mejorar ingresos.
