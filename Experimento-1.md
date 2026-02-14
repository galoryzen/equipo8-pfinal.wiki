# Experimento de Rendimiento — ASR-01 (Motor de Búsqueda)

## Título del Experimento

Validación de rendimiento del motor de búsqueda de hospedaje por ciudad, fechas y capacidad en hora pico (ASR-01).

## Propósito del Experimento

Usando la técnica de cache-aside combinada con escalado horizontal queremos demostrar que el `SearchService` mantiene una latencia p95 ≤ 800ms bajo carga representativa de hora pico (400–600 TPM). La incertidumbre principal está en (1) el hit ratio efectivo de la caché y (2) la frecuencia de invalidaciones/sincronización que podrían forzar solicitudes a la base de datos.

## Resultados Esperados

- Latencia p95 de búsqueda ≤ 800ms bajo carga de hora pico (≥ 400 TPM).
- Tasa de errores 5xx mantenida en < 0.1% durante la prueba.

## Recursos Requeridos

- Lenguaje y runtime: Python 3.11+.
- Framework y servidor ASGI: FastAPI + Uvicorn.
- Contenerización: Docker (imágenes reproducibles); ECR opcional.
- Orquestación / Hosting: AWS ECS (Fargate) con ALB; Kubernetes opcional.
- Base de datos: PostgreSQL (RDS) — accesado por `CatalogClient`.
- Caché: Redis (ElastiCache) siguiendo patrón cache-aside.
- Observabilidad: OpenTelemetry (traces), Jaeger, Prometheus + Grafana y/o AWS CloudWatch.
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

- Con cache-aside y réplicas suficientes del `SearchService`, el p95 se mantendrá ≤ 800ms bajo 400–600 TPM.
- Si el hit ratio cae por debajo de ~50–60% o las invalidaciones son frecuentes, el SLO se verá comprometido.

## Punto de Sensibilidad

La incertidumbre está en la razón operativa: con cache-aside, la alta frecuencia de actualizaciones puede causar invalidaciones constantes de la caché; si eso ocurre, la mayoría de las búsquedas golpearán la BD y la latencia aumentará.

## Historia de arquitectura asociada

Como viajero que busca hospedaje por ciudad, fechas y capacidad,
cuando realice una búsqueda en hora pico (400+ TPM),
dado que el sistema debe atender altas tasas de concurrencia y sincronización de datos,
quiero recibir resultados de hospedaje disponibles en menos de 800ms (p95)
para evitar degradación en la experiencia de búsqueda y pérdidas de conversión.

## Nivel de Incertidumbre

Medio — asociado a la arquitectura (coherencia de caché e impacto en la BD), no al experimento en sí.

## Estilos de arquitectura asociados

- Microservicios: despliegues independientes y escalado horizontal.
- Event-Driven Architecture (EDA): sincronización asíncrona de proyecciones/caches.

## Tácticas de seguridad

Táctica | Descripción
---|---
Tokenización en origen | Los datos sensibles se transforman en tokens en el cliente antes de transmitirse.
Cifrado en tránsito (TLS) | Todos los conectores usan HTTPS/TLS para proteger información en tránsito.
Firma del payload | El payload tokenizado se firma para garantizar integridad y origen.
Timestamp del mensaje | Se adjunta un timestamp al payload para limitar su validez temporal.
No propagación de datos sensibles | Los microservicios procesan tokens y metadatos, no datos sensibles en texto plano.

## Listado de componentes

Componente | Propósito y comportamiento esperado | Tecnología asociada
---|---|---
Cliente Web | Genera peticiones; tokeniza datos en origen, firma y transmite sin datos sensibles en texto plano. | React, TypeScript, SDK del proveedor de pago
API Gateway | Recibe peticiones y las enruta al servicio backend; no inspecciona datos sensibles y mantiene TLS end-to-end. | NGINX / ALB
Microservicio (Payments/Search) | Recibe tokens y metadatos; no almacena datos sensibles en texto plano. | Python, FastAPI, SQLite/PostgreSQL

## Conectores evaluados

Conector | Comportamiento deseado en el experimento | Tecnología asociada
---|---|---
Entre cliente y API Gateway | Petición recibida con datos tokenizados y firmados, transmitida sobre TLS. | HTTPS, TLS, React/TypeScript, SDK
Entre API Gateway y microservicio | Solicitud transmitida sobre TLS conteniendo tokens, firma y timestamp. | HTTPS, FastAPI, Python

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
Isaac Blanco | Diseño del flujo de seguridad (TLS + tokenización + firma + timestamp). Definición de criterios de éxito y métricas del experimento. Revisión final del diseño arquitectónico. | 4 h
Nicolás Calero | Implementación de la tokenización usando el SDK del proveedor en el frontend. Envío del payload tokenizado con firma y timestamp. | 4 h
José García | Configuración del API Gateway para asegurar HTTPS end-to-end. Verificación de la correcta propagación del payload sin datos sensibles. Pruebas básicas de conectividad y flujo. | 4 h
Raúl López | Captura de tráfico en los conectores del experimento. Análisis del tráfico para validar la ausencia de texto plano. Consolidación de evidencias y resultados. | 4 h
