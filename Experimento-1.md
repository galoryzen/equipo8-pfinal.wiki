# Experimento de Disponibilidad - Falla en Microservicio de Búsqueda durante Temporada Alta

## Título del Experimento

Validación de Recuperación Automática del Microservicio de Búsqueda ante Despliegue Fallido en Temporada Alta

## Propósito del Experimento

Validar que, durante un despliegue de nueva versión en el microservicio de búsqueda de hospedaje de TravelHub desplegado en AWS ECS con múltiples contenedores, si uno de los contenedores falla por error de código, el sistema lo detecta, lo retira automáticamente del pool de servicios y lanza una nueva instancia saludable en menos de 3 minutos, redirigiendo el tráfico a las instancias disponibles sin interrupción del servicio, manteniendo la disponibilidad durante una temporada alta (Semana Santa) con 600 usuarios concurrentes por país (3,600 usuarios/min en total).
Punto de sensibilidad: la capacidad de ECS de detectar contenedores defectuosos mediante health checks, ejecutar rollback automático y mantener disponibilidad ≥ 99.95% bajo carga máxima.

## Resultados Esperados

- **MTTR:** ≤ 3 minutos desde la detección de la falla del contenedor.
- **Pérdida de solicitudes:** ≤ 0.1% durante la transición de tráfico entre contenedores.
- **Rollback automático** del contenedor fallido sin intervención humana.
- **Disponibilidad mensual:** ≥ 99.95% (máximo 21.6 minutos de downtime al mes).
- **Evidencia en métricas:** ALB TargetHealth, errores 5xx, latencia de búsqueda (≤ 800ms p95), logs de ECS/CloudWatch.

## Recursos Requeridos

**Software:**

- AWS ECS (Fargate) para orquestación de contenedores del microservicio de búsqueda
- Application Load Balancer (ALB) con health checks configurados cada 10 segundos
- Amazon CloudWatch Logs + Metrics para monitoreo y alertas
- Locust para generación de carga simulando 3,600 usuarios/min

**Hardware/Infraestructura:**

- Mínimo 3 contenedores activos del microservicio de búsqueda en ECS Service (para tolerancia a fallas bajo carga alta)
- Target Group con health check en endpoint `/ready`
- Redundancia geográfica: despliegue en al menos 2 regiones (conforme requisito activo-activo)
- Base de datos particionada por país (sharding geográfico) para búsquedas

**Librerías:**

- FastAPI + Uvicorn (microservicio de búsqueda)
- SQLAlchemy / ElasticSearch (motor de búsqueda e indexación)
- Pydantic (validación de datos)
- Locust (pruebas de carga y estrés)

## Elementos de Arquitectura Involucrados

**ASR Asociado:** Disponibilidad – Falla por despliegue de nuevo código en microservicio de búsqueda durante temporada alta (Semana Santa)

**Elementos Involucrados:**

- **Vista de Despliegue:** ECS Service con múltiples tareas (contenedores), ALB, Target Group, CodeDeploy con estrategia Blue-Green
- **Vista de Componentes:** Microservicio de Búsqueda de Hospedaje (SearchService), motor de indexación, caché distribuido
- **Conectores:** ALB (balanceo de carga), CloudWatch (monitoreo), base de datos particionada por país, caché (Redis/ElastiCache)

**Puntos de Sensibilidad:**

- Health checks del ALB y del contenedor (endpoint `/ready`) configurados cada 10 segundos
- Tiempo de rollback durante despliegue Blue-Green bajo carga de 3,600 usuarios/min
- Capacidad del balanceador de redirigir tráfico a instancias saludables sin degradación de latencia (≤ 800ms p95)

## Esfuerzo Estimado

**Total: 20 horas (5 horas por integrante)**

| Actividad | Horas |
|---|---|
| Configuración de ECS Service y despliegue Blue-Green | 5 |
| Ejecución de pruebas de carga e inyección de fallas | 7 |
| Análisis de métricas y monitoreo | 5 |
| Documentación de resultados | 3 |

## Hipótesis de Diseño

### Punto de Sensibilidad

ECS, configurado con health checks cada 10 segundos y despliegues Blue-Green, puede manejar un despliegue fallido en el microservicio de búsqueda durante temporada alta (3,600 usuarios/min), aislando el contenedor defectuoso y redirigiendo automáticamente el tráfico a las instancias saludables, restaurando el servicio en ≤ 3 minutos y con una pérdida de solicitudes ≤ 0.1%.

### Nivel de Incertidumbre

Medio — se desconoce el tiempo real de detección de falla y rollback bajo la carga máxima de temporada alta (600 usuarios concurrentes por país, 3,600 usuarios/min total), y si la latencia de búsqueda se mantiene dentro de los 800ms (p95) durante la transición.

## Estilos de Arquitectura Asociados al Experimento

Microservicios en contenedores + Balanceo de carga inteligente + Despliegues Blue-Green con rollback automático + Sharding geográfico de base de datos.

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
| SearchService | Motor de búsqueda de hospedaje por ciudad, fechas, capacidad, amenidades y precio. Debe responder en ≤ 800ms (p95) y mantenerse disponible durante falla de contenedor | FastAPI + Uvicorn + ECS |
| CacheService | Caché distribuido para resultados de búsqueda frecuentes, reduce carga a base de datos durante picos | Redis / ElastiCache |
| API Gateway / ALB | Balanceo de carga inteligente y health checks; redirige tráfico a contenedores saludables | AWS ALB |

## Conectores Involucrados

| Conector | Comportamiento Deseado | Tecnología |
|---|---|---|
| ALB | Enrutamiento inteligente con health checks cada 10s; retira contenedores fallidos del pool | Application Load Balancer |
| ECS Service | Despliegue Blue-Green con rollback automático; lanza nueva instancia saludable ante falla | ECS Deployment + CodeDeploy |
| CloudWatch | Monitoreo de métricas (RPS, errores 5xx, latencia p95, TargetHealth) y alertas automáticas | AWS CloudWatch |
| Base de datos | Particionada por país (sharding geográfico); consultas de búsqueda no se ven afectadas por falla de contenedor | PostgreSQL / ElasticSearch |

## Tecnología Asociada

- **Lenguaje:** Python 3.12 (FastAPI + Uvicorn)
- **Base de datos:** PostgreSQL con sharding geográfico por país + ElasticSearch para indexación de búsqueda
- **Caché:** Redis / Amazon ElastiCache
- **Despliegue:** AWS ECS (Fargate), ALB, CloudWatch, CodeDeploy (Blue-Green)
- **Herramientas de prueba:** Locust (pruebas de carga con 3,600 usuarios/min)
- **CI/CD Pipeline:** CodeDeploy con estrategia Blue-Green

## Distribución de Actividades por Integrante

| Integrante | Tareas | Esfuerzo Estimado |
|---|---|---|
| Andrés | Configurar ECS Service (min/maxPercent, desiredCount). Implementar health check `/ready` en SearchService. Configurar CodeDeploy Blue-Green. | 5 h |
| Diego | Desarrollar prueba de despliegue con falla (imagen con error de código). Ejecutar pruebas de carga con Locust simulando 3,600 usuarios/min. | 5 h |
| Martín | Monitoreo en CloudWatch (RPS, errores 5xx, TargetHealth, latencia p95). Ajuste de parámetros de ALB y health checks. | 5 h |
| Juan | Documentar resultados (MTTR, % errores, % pérdida de solicitudes, disponibilidad). Preparar informe final con evidencias. | 5 h |

**Actividades Colaborativas:**

- Revisión de configuración ECS y estrategia Blue-Green (3 h)
- Ejecución conjunta de experimentos de inyección de fallas (5 h)
- Análisis grupal de métricas y validación de umbrales (3 h)

## Justificación

El ASR de disponibilidad ante falla por despliegue en temporada alta fue seleccionado porque aborda el escenario de mayor riesgo para TravelHub: una interrupción del microservicio de búsqueda durante períodos de demanda máxima como Semana Santa, cuando el sistema recibe hasta 600 usuarios concurrentes por país (3,600 usuarios/min en total). Roberto Díaz, Responsable de Infraestructura y DevOps, reportó que durante temporadas altas la base de datos llega al 85% de CPU y se rechazan entre el 35-40% de las peticiones. El motor de búsqueda es el corazón de la plataforma — si los usuarios no pueden buscar hospedaje, no hay reservas, no hay ingresos. Laura Fernández, Gerente de Producto, indicó que el 25-30% de los usuarios abandona el carrito, y muchos abandonos ocurren justo después de la búsqueda. Una falla en el microservicio de búsqueda durante Semana Santa podría representar pérdidas significativas de los $51.6M anuales proyectados. El requisito contractual de 99.95% de disponibilidad mensual (máximo 21.6 minutos de downtime) hace que este escenario sea no negociable — una interrupción de más de 3 minutos podría violar los SLAs. La combinación de detección automática de fallas mediante health checks cada 10 segundos, despliegues Blue-Green con rollback automático, balanceo de carga inteligente y auto-healing de contenedores representa un nivel de complejidad técnica significativo. Las 20 horas permitirán implementar mecanismos de inyección de fallas controladas bajo carga real, configurar monitoreo proactivo con CloudWatch, y validar que el sistema puede recuperarse automáticamente sin intervención humana, manteniendo la latencia de búsqueda dentro de los 800ms (p95) y la disponibilidad ≥ 99.95%, lo cual es fundamental para operar 24/7 en el sector de viajes y turismo.
