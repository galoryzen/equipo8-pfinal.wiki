# Experimento de Disponibilidad - Falla en Microservicio de Búsqueda durante Temporada Alta

## Título del Experimento

Validación de Recuperación Automática del Microservicio de Búsqueda ante Despliegue Fallido en Temporada Alta

## Propósito del Experimento

Validar que, durante un despliegue de nueva versión del microservicio de búsqueda de hospedaje de TravelHub (FastAPI/Python 3.11+) desplegado en Amazon ECS Fargate con múltiples contenedores Docker (imágenes en Amazon ECR), si uno de los contenedores falla por error de código, el sistema lo detecta mediante health checks del ALB, lo retira automáticamente del pool de servicios (Target Group) y lanza una nueva instancia saludable en menos de 3 minutos, redirigiendo el tráfico a las instancias disponibles sin interrupción del servicio, manteniendo la disponibilidad durante una temporada alta (Semana Santa) con 600 usuarios concurrentes por país (3,600 usuarios/min en total).
Punto de sensibilidad: la capacidad de Amazon ECS Fargate de detectar contenedores defectuosos mediante health checks del ALB, ejecutar rollback automático vía GitHub Actions (CI/CD Blue-Green) y mantener disponibilidad ≥ 99.95% bajo carga máxima, respaldado por Amazon RDS PostgreSQL Multi-AZ y Amazon ElastiCache Redis.

## Resultados Esperados

- **MTTR:** ≤ 3 minutos desde la detección de la falla del contenedor.
- **Pérdida de solicitudes:** ≤ 0.1% durante la transición de tráfico entre contenedores.
- **Rollback automático** del contenedor fallido sin intervención humana.
- **Disponibilidad mensual:** ≥ 99.95% (máximo 21.6 minutos de downtime al mes).
- **Evidencia en métricas:** ALB TargetHealth, errores 5xx, latencia de búsqueda (≤ 800ms p95), logs de ECS/CloudWatch.

## Recursos Requeridos

**Software:**

- Amazon ECS (Fargate) para orquestación de contenedores serverless del microservicio de búsqueda
- Application Load Balancer (ALB) con health checks configurados cada 10 segundos, enrutamiento por path y TLS termination
- Amazon CloudWatch Logs + Metrics + Alarmas + Dashboards para monitoreo y alertas
- Locust para generación de carga simulando 3,600 usuarios/min
- Amazon ECR como registro privado de imágenes Docker
- GitHub Actions para pipelines de CI/CD (build, test, deploy)

**Infraestructura:**

- Mínimo 3 contenedores activos del microservicio de búsqueda en ECS Service (para tolerancia a fallas bajo carga alta)
- Target Group con health check en endpoint `/ready`
- Amazon RDS (PostgreSQL) Multi-AZ con réplica cross-region
- Amazon ElastiCache (Redis) como caché distribuido por región
- Amazon VPC con red privada Multi-AZ (subredes públicas y privadas)
- AWS Cloud Map para Service Discovery interno entre microservicios
- Amazon EventBridge como bus de eventos para comunicación entre microservicios
- Amazon SQS para colas de mensajes

**Librerías:**

- Python 3.11+ con FastAPI (framework web async) + Uvicorn (servidor ASGI)
- SQLAlchemy 2.0 (ORM async para acceso a PostgreSQL)
- Pydantic v2 (validación de datos y contratos de API)
- redis-py (cliente para caché distribuido con ElastiCache)
- HTTPX (cliente HTTP async para comunicación entre servicios)
- Boto3 (SDK de AWS: SQS, EventBridge, CloudWatch, Secrets Manager)
- Pytest + pytest-asyncio (framework de testing, cobertura ≥ 70%)
- Locust (pruebas de carga y estrés)

## Elementos de Arquitectura Involucrados

**ASR Asociado:** Disponibilidad – Falla por despliegue de nuevo código en microservicio de búsqueda durante temporada alta (Semana Santa)

**Elementos Involucrados:**

- **Vista de Despliegue:** Amazon ECS (Fargate) Service con múltiples tareas (contenedores Docker en ECR), ALB, Target Group, GitHub Actions para CI/CD con estrategia Blue-Green
- **Vista de Componentes:** Microservicio de Búsqueda de Hospedaje (SearchService en FastAPI/Python 3.11+), Amazon RDS PostgreSQL, Amazon ElastiCache (Redis)
- **Conectores:** ALB (balanceo de carga, TLS termination), CloudWatch (monitoreo), Amazon EventBridge (eventos), AWS Cloud Map (service discovery), Amazon RDS PostgreSQL Multi-AZ, ElastiCache Redis

**Puntos de Sensibilidad:**

- Health checks del ALB y del contenedor ECS Fargate (endpoint `/ready`) configurados cada 10 segundos
- Tiempo de rollback durante despliegue Blue-Green orquestado por GitHub Actions bajo carga de 3,600 usuarios/min
- Capacidad del ALB de redirigir tráfico a instancias saludables sin degradación de latencia (≤ 800ms p95)
- Service Discovery mediante AWS Cloud Map para localización de instancias saludables

## Esfuerzo Estimado

**Total: 16 horas (4 horas por desarrollador)**

| Actividad | Horas |
|---|---|
| Configuración de ECS Service y despliegue Blue-Green | 4 |
| Ejecución de pruebas de carga e inyección de fallas | 4 |
| Análisis de métricas y monitoreo | 4 |
| Documentación de resultados | 4 |

## Hipótesis de Diseño

### Punto de Sensibilidad

Amazon ECS Fargate, configurado con health checks cada 10 segundos en el ALB y despliegues Blue-Green orquestados por GitHub Actions, puede manejar un despliegue fallido en el microservicio de búsqueda (FastAPI/Python 3.11+) durante temporada alta (3,600 usuarios/min), aislando el contenedor defectuoso, retirándolo del Target Group vía ALB y AWS Cloud Map, y redirigiendo automáticamente el tráfico a las instancias saludables respaldadas por Amazon ElastiCache (Redis) y Amazon RDS PostgreSQL Multi-AZ, restaurando el servicio en ≤ 3 minutos y con una pérdida de solicitudes ≤ 0.1%.

### Nivel de Incertidumbre

Medio — se desconoce el tiempo real de detección de falla y rollback bajo la carga máxima de temporada alta (600 usuarios concurrentes por país, 3,600 usuarios/min total), y si la latencia de búsqueda se mantiene dentro de los 800ms (p95) durante la transición.

## Estilos de Arquitectura Asociados al Experimento

Microservicios en contenedores Docker (Amazon ECS Fargate) + Balanceo de carga inteligente (ALB) + Despliegues Blue-Green con rollback automático (GitHub Actions) + BD relacional Multi-AZ (Amazon RDS PostgreSQL) + Caché distribuido (Amazon ElastiCache Redis) + Comunicación por eventos (EventBridge/SQS) + Service Discovery (AWS Cloud Map).

## Análisis

**Atributos que Favorece:**

- **Disponibilidad** (alta tolerancia a fallas; el servicio se mantiene operativo durante el reemplazo de contenedores)
- **Recuperabilidad** (rollback automático sin intervención humana, MTTR ≤ 3 min)
- **Escalabilidad** (múltiples contenedores permiten manejar picos de temporada alta)
- **Operabilidad** (observabilidad con métricas nativas ECS/ALB/CloudWatch)

**Atributos que Desfavorece:**

- **Complejidad en configuración** (múltiples componentes: ECS, ALB, CloudWatch, CodeDeploy)
- **Posible degradación breve de latencia** mientras se reemplaza el contenedor fallido y se redistribuye el tráfico
- **Costo de infraestructura** (mantener múltiples contenedores activos en múltiples regiones)

## Tácticas de Arquitectura Asociadas

| Táctica | Descripción |
|---|---|
| Redundancia | Múltiples contenedores activos del microservicio de búsqueda detrás del ALB |
| Health Checks | Validación periódica cada 10 segundos en ALB y contenedor (endpoint `/ready`) |
| Rollback Automático | Despliegue Blue-Green con reversión automática ante falla detectada |
| Balanceo de Carga | ALB redirige tráfico automáticamente a instancias saludables |
| Auto-healing | ECS lanza nueva instancia saludable al detectar contenedor fallido |

## Componentes (Microservicios) Involucrados

| Microservicio | Propósito y Comportamiento Esperado | Tecnología |
|---|---|---|
| SearchService | Motor de búsqueda de hospedaje por ciudad, fechas, capacidad, amenidades y precio. Debe responder en ≤ 800ms (p95) y mantenerse disponible durante falla de contenedor | Python 3.11+ / FastAPI / Uvicorn / Pydantic v2 / SQLAlchemy 2.0 / Amazon ECS Fargate |
| CacheService | Caché distribuido para resultados de búsqueda frecuentes, reduce carga a base de datos durante picos | Amazon ElastiCache (Redis) / redis-py |
| API Gateway / ALB | Balanceo de carga inteligente, enrutamiento por path, TLS termination y health checks; redirige tráfico a contenedores saludables | AWS Application Load Balancer |

## Conectores Involucrados

| Conector | Comportamiento Deseado | Tecnología |
|---|---|---|
| ALB | Enrutamiento inteligente por path con health checks cada 10s y TLS termination; retira contenedores fallidos del pool | AWS Application Load Balancer |
| ECS Service | Orquestación serverless con despliegue Blue-Green y rollback automático; lanza nueva instancia saludable ante falla | Amazon ECS (Fargate) + Amazon ECR + GitHub Actions |
| CloudWatch | Monitoreo de métricas (RPS, errores 5xx, latencia p95, TargetHealth), logs centralizados, alarmas y dashboards | Amazon CloudWatch |
| EventBridge / SQS | Bus de eventos y colas de mensajes para comunicación desacoplada entre microservicios durante la transición | Amazon EventBridge + Amazon SQS |
| Service Discovery | Descubrimiento interno de instancias saludables del microservicio de búsqueda | AWS Cloud Map |
| Base de datos | BD relacional Multi-AZ con réplica cross-region; consultas de búsqueda no se ven afectadas por falla de contenedor | Amazon RDS (PostgreSQL) |
| Caché | Caché distribuido por región para reducir latencia de búsqueda durante transición de contenedores | Amazon ElastiCache (Redis) |

## Tecnología Asociada

- **Lenguaje Backend:** Python 3.11+ (FastAPI + Uvicorn + Pydantic v2)
- **ORM y Migraciones:** SQLAlchemy 2.0 (async) + Alembic
- **Base de datos:** Amazon RDS (PostgreSQL) Multi-AZ con réplica cross-region
- **Caché distribuido:** Amazon ElastiCache (Redis) por región, con redis-py como cliente
- **Comunicación entre servicios:** HTTPX (HTTP async), Amazon EventBridge (eventos), Amazon SQS (colas)
- **Contenedores:** Docker + Amazon ECR (registro privado de imágenes)
- **Orquestación:** Amazon ECS (Fargate) serverless
- **Red y balanceo:** Amazon VPC Multi-AZ + Application Load Balancer (ALB) con enrutamiento por path y TLS termination
- **Service Discovery:** AWS Cloud Map
- **Monitoreo:** Amazon CloudWatch (logs, métricas, alarmas, dashboards)
- **Secretos:** AWS Secrets Manager (credenciales, API keys, connection strings)
- **CI/CD Pipeline:** GitHub Actions (build, test, deploy) con estrategia Blue-Green
- **Testing:** Pytest + pytest-asyncio (cobertura ≥ 70%) + Locust (pruebas de carga con 3,600 usuarios/min)
- **Entorno DEV local:** PostgreSQL (Docker) + Redis (Docker) + RabbitMQ (Docker) + Docker Compose + .env files

## Distribución de actividades por desarrollador

| Desarrollador | Tareas | Esfuerzo Estimado |
|---|---|---|
| Raúl López | Configurar Amazon ECS Fargate Service (min/maxPercent, desiredCount). Implementar health check `/ready` en SearchService (FastAPI). Configurar GitHub Actions para despliegue Blue-Green con ECR. | 4 h |
| Isaac Blanco | Desarrollar prueba de despliegue con falla (imagen Docker con error de código en ECR). Ejecutar pruebas de carga con Locust simulando 3,600 usuarios/min. | 4 h |
| José García | Monitoreo en Amazon CloudWatch (RPS, errores 5xx, TargetHealth, latencia p95, dashboards y alarmas). Ajuste de parámetros de ALB, AWS Cloud Map y health checks. | 4 h |
| Nicolas Calero | Documentar resultados (MTTR, % errores, % pérdida de solicitudes, disponibilidad). Preparar informe final con evidencias. | 4 h |

**Actividades Colaborativas:**

- Revisión de configuración Amazon ECS Fargate, ECR y estrategia Blue-Green en GitHub Actions (3 h)
- Ejecución conjunta de experimentos de inyección de fallas en entorno ECS (5 h)
- Análisis grupal de métricas en CloudWatch dashboards y validación de umbrales (3 h)

## Justificación

El ASR de disponibilidad ante falla por despliegue en temporada alta fue seleccionado porque aborda el escenario de mayor riesgo para TravelHub: una interrupción del microservicio de búsqueda durante períodos de demanda máxima como Semana Santa, cuando el sistema recibe hasta 600 usuarios concurrentes por país (3,600 usuarios/min en total). Roberto Díaz, Responsable de Infraestructura y DevOps, reportó que durante temporadas altas la base de datos llega al 85% de CPU y se rechazan entre el 35-40% de las peticiones. El motor de búsqueda es el corazón de la plataforma — si los usuarios no pueden buscar hospedaje, no hay reservas, no hay ingresos. Laura Fernández, Gerente de Producto, indicó que el 25-30% de los usuarios abandona el carrito, y muchos abandonos ocurren justo después de la búsqueda. Una falla en el microservicio de búsqueda durante Semana Santa podría representar pérdidas significativas de los $51.6M anuales proyectados. El requisito contractual de 99.95% de disponibilidad mensual (máximo 21.6 minutos de downtime) hace que este escenario sea no negociable — una interrupción de más de 3 minutos podría violar los SLAs. La combinación de detección automática de fallas mediante health checks cada 10 segundos en el ALB, despliegues Blue-Green orquestados por GitHub Actions con rollback automático, balanceo de carga inteligente con ALB y service discovery con AWS Cloud Map, auto-healing de contenedores en Amazon ECS Fargate, y resiliencia de datos con Amazon RDS PostgreSQL Multi-AZ y Amazon ElastiCache Redis representa un nivel de complejidad técnica significativo que el equipo no ha implementado previamente. Las 20 horas permitirán implementar mecanismos de inyección de fallas controladas bajo carga real, configurar monitoreo proactivo con Amazon CloudWatch (logs centralizados, métricas, alarmas y dashboards), y validar que el sistema puede recuperarse automáticamente sin intervención humana, manteniendo la latencia de búsqueda dentro de los 800ms (p95) y la disponibilidad ≥ 99.95%, lo cual es fundamental para operar 24/7 en el sector de viajes y turismo.
