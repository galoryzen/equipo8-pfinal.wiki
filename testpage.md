# Descripción de la Arquitectura — TravelHub

## Tabla de Contenidos

- [Descripción de la Arquitectura — TravelHub](#descripción-de-la-arquitectura--travelhub)
  - [Tabla de Contenidos](#tabla-de-contenidos)
  - [1. Visión General](#1-visión-general)
    - [1.1 Diagrama de Contexto](#11-diagrama-de-contexto)
    - [1.2 Diagrama de Componentes](#12-diagrama-de-componentes)
    - [1.3 Diagrama de Despliegue (AWS)](#13-diagrama-de-despliegue-aws)
    - [1.4 Modelo de Dominio](#14-modelo-de-dominio)
  - [2. Decisiones Arquitectónicas (ADRs)](#2-decisiones-arquitectónicas-adrs)
  - [3. Tácticas y Patrones de Arquitectura](#3-tácticas-y-patrones-de-arquitectura)
    - [3.1 Tácticas por Atributo de Calidad](#31-tácticas-por-atributo-de-calidad)
      - [Desempeño](#desempeño)
      - [Disponibilidad (99.95% uptime objetivo)](#disponibilidad-9995-uptime-objetivo)
      - [Escalabilidad](#escalabilidad)
      - [Seguridad](#seguridad)
      - [Modificabilidad](#modificabilidad)
    - [3.2 Patrones de Diseño](#32-patrones-de-diseño)
  - [4. Flujos Principales](#4-flujos-principales)
    - [4.1 Búsqueda de Hospedaje](#41-búsqueda-de-hospedaje)
    - [4.2 Creación de Reserva + Pago](#42-creación-de-reserva--pago)
    - [4.3 Confirmación / Rechazo por Hotel](#43-confirmación--rechazo-por-hotel)
      - [Flujo de Confirmación](#flujo-de-confirmación)
      - [Flujo de Rechazo](#flujo-de-rechazo)
    - [4.4 Cancelación + Reembolso](#44-cancelación--reembolso)
    - [4.5 Flujo de Notificaciones](#45-flujo-de-notificaciones)

---

## 1. Visión General

### 1.1 Diagrama de Contexto

El diagrama de contexto muestra TravelHub como sistema central y sus interacciones con actores externos.

**Actores:**

| Actor                 | Descripción                                                    | Canal                            |
| --------------------- | -------------------------------------------------------------- | -------------------------------- |
| **Viajero**           | Usuario final que busca y reserva alojamiento                  | App Web (React), App Móvil       |
| **Hotel / Hospedaje** | Propietario o administrador que gestiona inventario y reservas | Portal Web (incluido en App Web) |
| **Agencia de Viaje**  | Intermediario que reserva en nombre de clientes                | Portal Web (incluido en App Web) |

**Sistemas Externos:**

| Sistema           | Rol                                                             | Protocolo        |
| ----------------- | --------------------------------------------------------------- | ---------------- |
| **Stripe**        | Pasarela de pago (authorization & capture, reembolsos)          | HTTPS + Webhooks |
| **Mercado Pago**  | Pasarela de pago LATAM                                          | HTTPS + Webhooks |
| **Amazon SES**    | Envío de emails transaccionales (confirmaciones, cancelaciones) | AWS SDK          |
| **Push Provider** | Notificaciones push a dispositivos móviles                      | HTTPS            |

**Justificación de decisiones (Diagrama de Contexto):**

| Decisión                                               | Justificación                                                                                 | Trade-off                                                                         |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **Separar actores (Viajero, Hotel, Agencia)**          | Tienen objetivos y permisos distintos; habilita RBAC por rol y casos de uso diferenciados.    | Mayor complejidad en autenticación/autorización frente a un solo tipo de usuario. |
| **Modelar pasarelas de pago como sistemas externos**   | Reduce acoplamiento y permite estrategia Adapter/Strategy para agregar proveedores en ≤40 hh. | Dependencia de disponibilidad/SLA de terceros.                                    |
| **SES y Push Provider fuera del core transaccional**   | Notificaciones no bloquean reserva/pago; se desacoplan por eventos.                           | Consistencia eventual en notificaciones.                                          |
| **No incluir detalles de infraestructura en contexto** | Mantiene el foco en límites del sistema y relaciones de negocio (C4 nivel contexto).          | Menor detalle técnico en este nivel (se compensa en componentes/despliegue).      |

**Patrones aplicados y relación con ASRs (Contexto):**

| Patrón                        | Aplicación en el diagrama                                       | ASR / Atributo de calidad                   | Justificación                                                                     |
| ----------------------------- | --------------------------------------------------------------- | ------------------------------------------- | --------------------------------------------------------------------------------- |
| **API Gateway**               | Punto de entrada único de clientes hacia la plataforma.         | ASR-30 (seguridad), ASR-10 (disponibilidad) | Centraliza TLS, control de acceso y simplifica operación del borde público.       |
| **Adapter / Strategy**        | Integración con múltiples pasarelas de pago externas.           | ASR-44 (modificabilidad)                    | Permite agregar nuevos proveedores sin cambiar la lógica del dominio de reservas. |
| **Event-Driven Architecture** | Notificaciones y pagos modelados como capacidades desacopladas. | ASR-17 (pago), ASR-10 (disponibilidad)      | Un fallo en un externo no debe detener el flujo principal de reserva.             |

---

### 1.2 Diagrama de Componentes

El diagrama de componentes muestra los componentes internos de TravelHub y cómo se comunican.


**Comunicación entre servicios:**

| Tipo                  | Mecanismo           | Uso                                                            |
| --------------------- | ------------------- | -------------------------------------------------------------- |
| **Sincrónica**        | ALB (HTTP interno)  | Cliente → Servicio (búsquedas, creación de reserva, consultas) |
| **Asíncrona**         | EventBridge → SQS   | Servicio → Servicio (pagos, notificaciones, cambios de estado) |
| **Service Discovery** | AWS Cloud Map (DNS) | Resolución interna (`booking.services.local`)                  |

**Justificación de decisiones (Diagrama de Componentes):**

| Decisión                                                                         | Justificación                                                                        | Trade-off                                                                       |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| **5 microservicios por dominio (Auth, Catalog, Booking, Payment, Notification)** | Aumenta cohesión funcional y permite despliegue/escalado independiente por carga.    | Mayor overhead operacional (observabilidad, contratos, pruebas de integración). |
| **HTTP síncrono para consultas de usuario**                                      | Minimiza latencia en flujos interactivos (búsqueda, detalle, consulta de reservas).  | Acoplamiento temporal en rutas síncronas.                                       |
| **EventBridge + SQS para procesos asíncronos**                                   | Evita que una falla en pagos afecte reservas y búsquedas; habilita reintentos y DLQ. | Complejidad de trazabilidad y consistencia eventual.                            |
| **Cloud Map para discovery interno**                                             | Evita IPs fijas y facilita autoscaling en ECS/Fargate.                               | Dependencia de DNS interno y configuración de red correcta.                     |

**Patrones aplicados y relación con ASRs (Componentes):**

| Patrón                        | Aplicación en el diagrama                                     | ASR / Atributo de calidad | Justificación                                                            |
| ----------------------------- | ------------------------------------------------------------- | ------------------------- | ------------------------------------------------------------------------ |
| **Event-Driven Architecture** | Booking, Payment y Notification se comunican por eventos.     | ASR-10, ASR-17, ASR-20    | Desacopla temporalmente servicios y aísla fallos de proveedores de pago. |
| **Choreography-based Saga**   | Flujo distribuido de reserva-pago-confirmación/rechazo.       | ASR-17, ASR-46            | Coordina estados sin orquestador central y permite compensaciones.       |
| **Cache-Aside**               | Catalog consulta Redis y luego PostgreSQL en cache miss.      | ASR-01, ASR-06            | Reduce latencia de lectura y carga de base de datos.                     |
| **Competing Consumers**       | Múltiples instancias consumen colas SQS en paralelo.          | ASR-20 (escalabilidad)    | Permite absorber picos de tráfico sin bloquear servicios de front.       |
| **Adapter / Strategy**        | Payment selecciona proveedor (Stripe/MercadoPago) en runtime. | ASR-44 (modificabilidad)  | Agregar proveedor no afecta otros componentes.                           |
| **API Gateway**               | ALB centraliza entrada HTTP y routing por path.               | ASR-10, ASR-30            | Controla punto de entrada único y surface de exposición.                 |

---

### 1.3 Diagrama de Despliegue (AWS)

**Decisiones de despliegue:**

| Aspecto                 | Decisión                            | Justificación                                                                                   |
| ----------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Región**              | us-east-1 (single region para MVP)  | Simplifica operación; multi-región es mejora post-MVP (No se priorizó este Atributo de Calidad) |
| **Alta disponibilidad** | Multi-AZ en ECS y RDS               | Tolera fallo de una zona de disponibilidad completa                                             |
| **Red**                 | Microservicios en subredes privadas | Solo el ALB es público; reduce superficie de ataque                                             |
| **TLS**                 | Terminación en ALB con ACM          | Certificados administrados, sin gestión manual                                                  |
| **Secretos**            | AWS Secrets Manager                 | Las credenciales nunca están en código o variables de entorno en claro                          |

**Trazabilidad de decisiones (Despliegue):**

- **ASR-10 (Disponibilidad ≥99.95%)**: Multi-AZ en ECS/RDS + health checks ALB.
- **ASR-20 (Escalabilidad a picos)**: Fargate con autoescalado independiente por servicio.
- **ASR-25 / ASR-30 (Seguridad)**: subredes privadas, TLS 1.2+, Secrets Manager.
- **ADR-001, ADR-004, ADR-005**: sustentan la estrategia de despliegue MVP con bajo riesgo operativo.

**Alternativas descartadas (MVP):**

- **Kubernetes/EKS**: mayor flexibilidad, pero mayor carga operativa para equipo de 4 personas y 16 semanas.
- **Multi-región activa-activa**: mejora RTO/RPO, pero fuera del alcance de tiempo/costo del MVP.

**Patrones aplicados y relación con ASRs (Despliegue):**

| Patrón                            | Aplicación en el diagrama                             | ASR / Atributo de calidad | Justificación                                                        |
| --------------------------------- | ----------------------------------------------------- | ------------------------- | -------------------------------------------------------------------- |
| **API Gateway**                   | ALB como punto de entrada público único.              | ASR-10, ASR-30            | Simplifica hardening, certificados y balanceo.                       |
| **Database per Service (lógico)** | Esquemas aislados por microservicio en RDS.           | ASR-44, ASR-46            | Mantiene independencia evolutiva dentro de una BD compartida en MVP. |
| **Cache-Aside**                   | Redis desplegado como caché de lectura para catalog.  | ASR-01, ASR-06            | Asegura latencias objetivo en búsqueda/detalle.                      |
| **Competing Consumers**           | Escalado horizontal de consumidores SQS por servicio. | ASR-20                    | Procesamiento paralelo de eventos en picos sin acoplar servicios.    |

---

### 1.4 Modelo de Dominio

![alt](https://github.com/user-attachments/assets/17e91e26-1213-4ee6-b20a-c288934bd862)

[Link Diagrama](https://dbdiagram.io/d/6991481cbd82f5fce2bcc740)


**Esquemas de base de datos (aislamiento lógico):**

| Esquema         | Servicio                       | Entidades principales                                                                                               |
| --------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| `users`         | User & Auth Service            | User, Role, UserRole                                                                                                |
| `partners`      | User & Auth Service            | Hotel, Agency, HotelUser, AgencyUser                                                                                |
| `catalog`       | Catalog & Availability Service | Property, RoomType, Amenity, RoomTypeAmenity, RatePlan, RateCalendar, InventoryCalendar, CancellationPolicy, Review |
| `booking`       | Booking Service                | Booking, BookingItem, BookingStatusHistory                                                                          |
| `payments`      | Payment Service                | Payment, Refund                                                                                                     |
| `notifications` | Notification Service           | Notification                                                                                                        |

Cada servicio accede **exclusivamente** a su propio esquema. Las referencias cruzadas se manejan mediante IDs (por ejemplo: `booking.booking.user_id` referencia `users.user.id`, y `catalog.property.hotel_id` referencia `partners.hotel.id`), sin JOINs de negocio entre esquemas. Esto facilita la separación futura de bases de datos sin cambios en el código.

**Justificación de decisiones (Modelo de Dominio):**

| Decisión                                         | Justificación                                                                                 | Trade-off                                                  |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **Aislamiento lógico por esquemas**              | Permite evolucionar de BD compartida a Database-per-Service sin reescribir lógica de negocio. | Mayor disciplina de gobernanza para evitar JOINs cruzados. |
| **`BookingItem` entre `Booking` y `RoomType`**   | Soporta múltiples habitaciones por una misma reserva y cálculo granular de tarifa.            | Más tablas y validaciones transaccionales.                 |
| **`RatePlan` + `CancellationPolicy` por tarifa** | Modela casos reales: misma habitación con tarifa flexible o no reembolsable.                  | Mayor complejidad de reglas al cotizar/cancelar.           |
| **Snapshot de política en reserva**              | Garantiza consistencia histórica para reembolsos aunque cambie la política futura.            | Duplicación controlada de datos.                           |

**Patrones aplicados y relación con ASRs (Dominio):**

| Patrón                                     | Aplicación en el diagrama                                                                                | ASR / Atributo de calidad                   | Justificación                                                                               |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Database per Service (lógico)**          | Entidades separadas por esquemas `users`, `catalog`, `booking`, `payments`, `notifications`, `partners`. | ASR-44, ASR-46                              | Limita impacto de cambios y facilita migración a BD físicas separadas post-MVP.             |
| **Aggregate Root (DDD)**                   | `Booking` como agregado principal con `BookingItem` e historial de estados.                              | ASR-46 (cambio de política), mantenibilidad | Encapsula reglas transaccionales de reserva/cancelación en un único límite de consistencia. |
| **Value Object (Money / Policy Snapshot)** | Montos con moneda y snapshot de política aplicada en reserva.                                            | ASR-25 (integridad), ASR-46                 | Evita ambigüedad de cálculo y preserva consistencia histórica de reembolsos.                |

---

## 2. Decisiones Arquitectónicas (ADRs)

| ID          | Decisión                                                                                                                                                                                           | Justificación                                                                                                                                                                                                                                                                                                                                                            |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **ADR-001** | **Microservicios sobre AWS ECS Fargate.** Se descompone el sistema en 5 microservicios independientes desplegados con Fargate.                                                                     | Permite escalar cada servicio de forma independiente (ej: más instancias de Catalog sin escalar Payment), aislar fallos (un error en pagos no afecta búsquedas) y desplegar cambios sin downtime mediante rolling updates. Fargate elimina la gestión de servidores. Se descarta Kubernetes (EKS) decisión técnica del equipo de desarrollo.                             |
| **ADR-002** | **Comunicación asíncrona con EventBridge + SQS.** Booking, Payment y Notification se comunican exclusivamente mediante eventos, sin llamadas HTTP síncronas entre ellos.                           | El enunciado identifica como problema que el sistema de pago está acoplado al motor de reserva. Los SLAs de reserva (≤1.5s) y pago (≤3s) son independientes; si se comunican síncronamente, se suman (4.5s) y ambos se violan. Con eventos, el usuario recibe respuesta inmediata y el pago se procesa en background. Si Stripe se cae, las reservas siguen funcionando. |
| **ADR-003** | **Authorization & Capture en dos fases para pagos.** Al reservar se autoriza el monto (hold sin cobro). Cuando el hotel confirma se captura; si rechaza se libera.                                 | Los hoteles deben poder confirmar o rechazar reservas. Si se cobra antes de la confirmación, un rechazo implica reembolso (mala UX, costos de transacción, demora de días). Con Authorization & Capture el usuario nunca es cobrado si el hotel rechaza. Soportado nativamente por proveedores de pago ya conocidos (Stripe, Mercadopago).                               |
| **ADR-004** | **BD compartida con aislamiento por esquemas (MVP).** Una única instancia RDS PostgreSQL Multi-AZ con esquemas separados por servicio. Cada servicio accede solo a su esquema, sin JOINs cruzados. | El aislamiento por esquemas mantiene la separación lógica y las referencias cruzadas usan solo IDs, por lo que el código no cambia al separar BD en el futuro (empezando por Payment para PCI-DSS).                                                                                                                                                                      |
| **ADR-005** | **Caché distribuido con Redis (ElastiCache).** Cache-Aside para búsquedas (TTL 1-2 min), detalle de propiedad (TTL 15-30 min), tarifas (TTL 30-60s) y sesiones.                                    | El SLA de búsqueda es ≤800ms (p95) pero el sistema actual tarda 3-5s. La BD llegaría al 85% de CPU en picos si todas las consultas van directo a PostgreSQL. Redis reduce la latencia y el tráfico de lectura a RDS en ~60-70%.                                                                                                                                          |

---

## 3. Tácticas y Patrones de Arquitectura

### 3.1 Tácticas por Atributo de Calidad

#### Desempeño

| Táctica                             | Aplicación                                                                                                                     | SLA que atiende                                    |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------- |
| **Múltiples copias de datos**       | Redis (ElastiCache) como caché de búsquedas, tarifas y sesiones; CloudFront CDN para assets estáticos                          | Búsqueda ≤800ms (p95), Detalle ≤500ms (p95)        |
| **Introducir concurrencia**         | FastAPI async/await; procesamiento de pagos y notificaciones vía EventBridge+SQS sin bloquear el hilo principal                | Reserva ≤1.5s (p95), Pago ≤3s (p95) independientes |
| **Múltiples copias de computación** | ECS auto-scaling: múltiples instancias por servicio; Competing Consumers en colas SQS                                          | Picos de hasta 800 TPM                             |
| **Manejar la rata de muestreo**     | TTL en caché Redis (1-2 min búsquedas, 30-60s tarifas): no se consulta BD en cada request                                      | Búsqueda ≤800ms (p95)                              |
| **Dar prioridad a los eventos**     | Colas SQS separadas: Payment Queue (crítico) vs Notification Queue (no crítico); flujos de pago no compiten con notificaciones | Pago ≤3s (p95)                                     |
| **Reducir el overhead**             | Service Discovery con DNS interno (Cloud Map); comunicación entre servicios dentro de la misma VPC sin salir a Internet        | Todas las operaciones internas                     |
| **Limitar tiempo de ejecución**     | Timeouts en llamadas a Stripe/MercadoPago; SQS visibility timeout libera mensaje si no se procesa a tiempo                     | Pago ≤3s (p95)                                     |
| **Planificar el uso de recursos**   | Connection Pooling a PostgreSQL; hold de 15 min que reserva inventario y libera automáticamente al expirar                     | Operaciones de BD                                  |

Estas tácticas atienden principalmente los ASRs de rendimiento: ASR-01 (búsqueda <800ms), ASR-06 (detalle propiedad <500ms), ASR-07 (histórico reservas <1s), ASR-17 (pagos ≤3s) y ASR-20 (escalado a 800 TPM en picos).

#### Disponibilidad (99.95% uptime objetivo)

| Táctica                             | Aplicación                                                                                                         |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Redundancia activa**              | ECS Fargate y RDS desplegados en múltiples zonas de disponibilidad (Multi-AZ)                                      |
| **Monitoreo (Heartbeat)**           | ALB verifica salud de cada servicio ECS cada 10 segundos mediante health checks                                    |
| **Reinicio automático**             | ECS reinicia tareas (contenedores) que fallan automáticamente                                                      |
| **Prevención de excepciones**       | Servicios stateless (sesiones en Redis); cualquier instancia puede atender cualquier request sin estado local      |
| **Reintentos**                      | SQS reintenta mensajes fallidos automáticamente con backoff exponencial                                            |
| **Cola de mensajes fallidos (DLQ)** | Mensajes que fallan N veces se envían a Dead Letter Queue para análisis sin perder datos                           |
| **Remoción del servicio**           | Rolling updates en ECS: reemplaza tareas gradualmente validando health checks antes de retirar la versión anterior |

Estas tácticas atienden los ASRs de disponibilidad: ASR-10 (disponibilidad ≥99.95%), ASR-08 (recuperación automática <3 min), ASR-09 (pérdida de solicitudes <0.1%) y ASR-04 (despliegues sin downtime <2 min).

#### Escalabilidad

| Táctica                       | Aplicación                                                                                     |
| ----------------------------- | ---------------------------------------------------------------------------------------------- |
| **Escalado horizontal**       | ECS auto-scaling por CPU/memoria, independiente por servicio                                   |
| **Distribución de carga**     | ALB distribuye tráfico entre instancias de cada servicio                                       |
| **Particionamiento de datos** | Esquemas separados en RDS por servicio; preparado para split físico post-MVP                   |
| **Procesamiento distribuido** | Colas SQS permiten que múltiples instancias procesen eventos en paralelo (Competing Consumers) |

Estas tácticas atienden los ASRs de escalabilidad: ASR-03 (escalado horizontal independiente por microservicio) y ASR-20 (escalado de 150 a 800 TPM en ≤5 min).

#### Seguridad

| Táctica                                             | Aplicación                                                                                                |
| --------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Resistir ataques: Autenticar usuarios**           | JWT + roles (RBAC) en User & Auth Service: viajero, hotel, agencia, administrador                         |
| **Resistir ataques: Autorizar usuarios**            | Control de acceso basado en roles; cada endpoint valida permisos del rol                                  |
| **Resistir ataques: Mantener confidencialidad**     | TLS 1.2+ en tránsito (ALB + ACM); AES-256 en reposo (RDS, S3); tokenización de datos de tarjeta (PCI-DSS) |
| **Resistir ataques: Limitar acceso**                | Microservicios en subredes privadas dentro del VPC; solo ALB es público                                   |
| **Detectar ataques**                                | Amazon CloudWatch con alarmas sobre patrones anómalos (picos de errores 4xx/5xx, accesos inusuales)       |
| **Recuperarse de ataques: Gestión de credenciales** | AWS Secrets Manager para credenciales de BD y API keys; rotación sin redespliegue                         |

Estas tácticas atienden los ASRs de seguridad: ASR-02 (RBAC y auditoría <2s), ASR-25 (tokenización PCI-DSS, 0% datos de tarjeta en texto plano), ASR-30 (100% comunicaciones con TLS 1.2+) y ASR-28 (detección de fraude ≤2s).

#### Modificabilidad

| Táctica                                   | Aplicación                                                                                                                                                                                                                                                                                     |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Reducir el tamaño del módulo**          | 5 microservicios con responsabilidades claramente delimitadas; cada uno maneja un dominio acotado                                                                                                                                                                                              |
| **Incrementar la cohesión**               | Cada servicio agrupa funcionalidades relacionadas (ej: todo lo de pagos en Payment Service, todo lo de búsqueda en Catalog)                                                                                                                                                                    |
| **Reducir el acoplamiento**               | EventBridge + SQS desacopla Booking ↔ Payment ↔ Notification; cada servicio accede solo a su esquema de BD                                                                                                                                                                                     |
| **Usar intermediarios**                   | EventBridge como intermediario entre productores y consumidores de eventos; ALB como intermediario entre clientes y servicios                                                                                                                                                                  |
| **Diferir el enlace**                     | Adapter/Strategy en Payment Service: el proveedor de pago (Stripe/MercadoPago) se selecciona en tiempo de ejecución sin cambiar código                                                                                                                                                         |
| **Abstraer servicios de infraestructura** | Los servicios cloud (colas, email, almacenamiento) se consumen a través de interfaces abstractas (Ports), no directamente con SDKs de AWS. Cambiar de proveedor cloud (AWS → GCP) requiere solo reemplazar la implementación concreta del adapter (ver Ports & Adapters en Patrones de Diseño) |
| **Despliegue independiente**              | CI/CD con detección de cambios por carpeta; un servicio se despliega sin tocar los demás                                                                                                                                                                                                       |

Estas tácticas atienden los ASRs de modificabilidad: ASR-44 (nuevo proveedor de pago ≤40 hh), ASR-46 (cambiar política de cancelación ≤8 hh), ASR-53 (pipeline CI/CD ≤15 min) y ASR-50 (onboarding de nuevo desarrollador ≤3 días).

---

### 3.2 Patrones de Diseño

| Patrón                            | Dónde se aplica                                                                             | Justificación                                                                                                                              |
| --------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Event-Driven Architecture**     | EventBridge + SQS entre Booking, Payment y Notification                                     | Desacoplamiento temporal y espacial entre servicios. Un fallo en Payment no afecta búsquedas ni reservas                                   |
| **Choreography-based Saga**       | Flujo de reserva + pago (PaymentRequested → Authorized → Capture/Cancel)                    | Transacción distribuida sin orquestador central; cada servicio reacciona a eventos publicados por otros                                    |
| **Ports & Adapters (Hexagonal)**  | Interfaces abstractas para servicios de infraestructura cloud-agnostic (ver detalle abajo)  | El enunciado requiere portabilidad cloud. La lógica de negocio no depende de AWS; cambiar a GCP requiere solo nuevos adapters              |
| **Adapter / Strategy**            | Payment Service con Stripe y MercadoPago como proveedores intercambiables                   | Agregar un nuevo proveedor de pago requiere solo implementar un nuevo adapter, sin cambiar lógica de negocio (requisito: ≤40 horas/hombre) |
| **Cache-Aside**                   | Catalog Service lee de Redis primero; si cache miss, consulta PostgreSQL y escribe en Redis | Reduce latencia de búsqueda de 3-5s a ≤800ms y tráfico a BD en ~60-70%                                                                     |
| **API Gateway**                   | ALB como punto de entrada único con routing por path                                        | Centraliza TLS termination, routing, health checks, y load balancing                                                                       |
| **Database per Service (lógico)** | Esquemas separados en PostgreSQL por servicio                                               | Aislamiento de datos que facilita separación física futura sin cambiar código                                                              |
| **Competing Consumers**           | Múltiples instancias de un servicio consumen de la misma cola SQS                           | Escalar procesamiento paralelo en picos (ej: múltiples instancias de Notification procesando emails simultáneamente)                       |


## 4. Flujos Principales

### 4.1 Búsqueda de Hospedaje

**SLA:** ≤ 800ms (p95)
**Tácticas aplicadas:** Cache-Aside (Redis), Database Indexing, CDN (CloudFront)

```mermaid
sequenceDiagram
    actor U as Viajero
    participant FE as App Web / Móvil
    participant ALB as ALB
    participant CAT as Catalog Service
    participant REDIS as Redis
    participant DB as PostgreSQL

    U->>FE: Busca hospedaje
    FE->>ALB: GET /api/catalog/search
    ALB->>CAT: Enruta petición

    CAT->>REDIS: Consultar caché

    alt Cache HIT
        REDIS-->>CAT: Resultados
    else Cache MISS
        CAT->>DB: Buscar propiedades disponibles
        DB-->>CAT: Resultados
        CAT->>REDIS: Guardar en caché (TTL 1-2 min)
    end

    CAT->>CAT: Aplicar ranking
    CAT-->>ALB: Lista de propiedades
    ALB-->>FE: Respuesta
    FE-->>U: Muestra resultados
```

---

### 4.2 Creación de Reserva + Pago

**SLAs:** Creación de reserva ≤ 1.5s (p95), Procesamiento de pago ≤ 3s (p95)
**Tácticas aplicadas:** Async Processing, Choreography-based Saga, Authorization & Capture
**Patrón:** Saga (coreografía)

```mermaid
sequenceDiagram
    actor U as Viajero
    participant FE as App Web / Móvil
    participant ALB as ALB
    participant BOOK as Booking Service
    participant EB as EventBridge
    participant SQS_P as Payment Queue
    participant PAY as Payment Service
    participant STRIPE as Stripe / MercadoPago
    participant SQS_B as Booking Queue
    participant SQS_N as Notification Queue
    participant NOTIF as Notification Service

    U->>FE: Confirma reserva y datos de pago
    FE->>ALB: POST /api/bookings
    ALB->>BOOK: Crear reserva

    BOOK->>BOOK: Validar disponibilidad y crear reserva<br/>Hold inventario (15 min)
    BOOK->>EB: PaymentRequested
    BOOK-->>ALB: 201 Reserva creada
    ALB-->>FE: Reserva creada, pago en proceso
    FE-->>U: "Procesando pago..."

    EB->>SQS_P: PaymentRequested
    SQS_P->>PAY: Consume mensaje

    PAY->>STRIPE: Autorizar pago (sin cobro)
    STRIPE-->>PAY: Autorización OK

    PAY->>EB: PaymentAuthorized

    par Actualizar Booking
        EB->>SQS_B: PaymentAuthorized
        SQS_B->>BOOK: Consume mensaje
        BOOK->>BOOK: Estado → PENDING_CONFIRMATION
    and Notificar
        EB->>SQS_N: PaymentAuthorized
        SQS_N->>NOTIF: Consume mensaje
        NOTIF->>NOTIF: Email al hotel: nueva reserva pendiente
    end
```

**Estados de la reserva en este flujo:**

```
CART → PENDING_PAYMENT → PENDING_CONFIRMATION
        (hold 15 min)     (espera al hotel)
```

**Manejo de fallos:**
- Si la autorización falla (tarjeta rechazada, fondos insuficientes), Payment publica `PaymentFailed` → Booking libera inventario → Notificación al usuario.
- Si el hold de 15 min expira antes de que el usuario envíe datos de pago, Booking libera inventario automáticamente.

---

### 4.3 Confirmación / Rechazo por Hotel

**Tácticas aplicadas:** Authorization & Capture, Choreography-based Saga
**Patrón:** Saga (coreografía), continuación del flujo 4.2

#### Flujo de Confirmación

```mermaid
sequenceDiagram
    actor H as Hotel
    participant FE as Portal Web
    participant ALB as ALB
    participant BOOK as Booking Service
    participant EB as EventBridge
    participant SQS_P as Payment Queue
    participant PAY as Payment Service
    participant STRIPE as Stripe / MercadoPago
    participant SQS_B as Booking Queue
    participant SQS_N as Notification Queue
    participant NOTIF as Notification Service

    H->>FE: Confirmar reserva pendiente
    FE->>ALB: POST /api/bookings/{id}/confirm
    ALB->>BOOK: Confirmar reserva

    BOOK->>BOOK: Validar estado PENDING_CONFIRMATION
    BOOK->>EB: PaymentCaptureRequested
    BOOK-->>ALB: 200 OK
    FE-->>H: "Confirmando..."

    EB->>SQS_P: PaymentCaptureRequested
    SQS_P->>PAY: Consume mensaje

    PAY->>STRIPE: Capturar pago autorizado
    STRIPE-->>PAY: Captura OK

    PAY->>EB: PaymentSucceeded

    par Actualizar Booking
        EB->>SQS_B: PaymentSucceeded
        SQS_B->>BOOK: Consume mensaje
        BOOK->>BOOK: Estado → CONFIRMED
        BOOK->>EB: BookingConfirmed
    and Notificar
        EB->>SQS_N: PaymentSucceeded
        SQS_N->>NOTIF: Consume mensaje
        NOTIF->>NOTIF: Email al viajero: reserva confirmada
    end
```

#### Flujo de Rechazo

```mermaid
sequenceDiagram
    actor H as Hotel
    participant FE as Portal Web
    participant ALB as ALB
    participant BOOK as Booking Service
    participant EB as EventBridge
    participant SQS_P as Payment Queue
    participant PAY as Payment Service
    participant STRIPE as Stripe / MercadoPago
    participant SQS_N as Notification Queue
    participant NOTIF as Notification Service

    H->>FE: Rechazar reserva pendiente
    FE->>ALB: POST /api/bookings/{id}/reject
    ALB->>BOOK: Rechazar reserva

    BOOK->>BOOK: Validar estado PENDING_CONFIRMATION
    BOOK->>BOOK: Estado → REJECTED, liberar inventario
    BOOK->>EB: PaymentCancelRequested
    BOOK->>EB: BookingCancelled
    BOOK-->>ALB: 200 OK
    FE-->>H: Reserva rechazada

    par Liberar autorización
        EB->>SQS_P: PaymentCancelRequested
        SQS_P->>PAY: Consume mensaje
        PAY->>STRIPE: Cancelar autorización
        STRIPE-->>PAY: Autorización liberada
    and Notificar
        EB->>SQS_N: BookingCancelled
        SQS_N->>NOTIF: Consume mensaje
        NOTIF->>NOTIF: Email al viajero: reserva rechazada, sin cobro
    end
```

**Timeout automático:**
Si el hotel no responde dentro de 24 horas, un proceso programado (cron/scheduled task) en el Booking Service evalúa la política del hotel:
- **Auto-confirm:** Publica `PaymentCaptureRequested` (captura el pago y confirma).
- **Auto-cancel:** Publica `PaymentCancelRequested` y `BookingCancelled` (libera autorización).

---

### 4.4 Cancelación + Reembolso

**Tácticas aplicadas:** Policy-based Processing, Async Processing
**Contexto:** El viajero cancela una reserva que ya fue confirmada (pago ya capturado). El reembolso depende de la política de cancelación de la propiedad.

```mermaid
sequenceDiagram
    actor U as Viajero
    participant FE as App Web / Móvil
    participant ALB as ALB
    participant BOOK as Booking Service
    participant EB as EventBridge
    participant SQS_P as Payment Queue
    participant PAY as Payment Service
    participant STRIPE as Stripe / MercadoPago
    participant SQS_N as Notification Queue
    participant NOTIF as Notification Service

    U->>FE: Cancelar reserva
    FE->>ALB: POST /api/bookings/{id}/cancel
    ALB->>BOOK: Cancelar reserva

    BOOK->>BOOK: Validar estado CONFIRMED
    BOOK->>BOOK: Evaluar política de cancelación

    alt non_refundable
        BOOK->>BOOK: Reembolso = $0
    else partial
        BOOK->>BOOK: Reembolso = porcentaje según días
    else full
        BOOK->>BOOK: Reembolso = total
    end

    BOOK->>BOOK: Estado → CANCELLED, liberar inventario
    BOOK->>EB: BookingCancelled

    opt Reembolso > 0
        BOOK->>EB: RefundRequested
        EB->>SQS_P: RefundRequested
        SQS_P->>PAY: Consume mensaje
        PAY->>STRIPE: Procesar reembolso
        STRIPE-->>PAY: Reembolso OK
        PAY->>EB: RefundSucceeded
    end

    BOOK-->>ALB: 200 OK
    FE-->>U: Reserva cancelada

    EB->>SQS_N: BookingCancelled
    SQS_N->>NOTIF: Consume mensaje
    NOTIF->>NOTIF: Email al viajero y al hotel
```

**Políticas de cancelación soportadas:**

| Política         | Comportamiento                                               |
| ---------------- | ------------------------------------------------------------ |
| `non_refundable` | Sin reembolso. El pago se retiene completamente              |
| `partial`        | Reembolso parcial si se cancela antes de X días del check-in |
| `full`           | Reembolso completo sin importar la fecha de cancelación      |

---

### 4.5 Flujo de Notificaciones

**Tácticas aplicadas:** Competing Consumers, Async Processing
**Patrón:** Event-Driven, Competing Consumers

```mermaid
sequenceDiagram
    participant EB as EventBridge
    participant SQS_N as Notification Queue
    participant DLQ as Dead Letter Queue
    participant NOTIF as Notification Service (N instancias)
    participant SES as Amazon SES
    participant PUSH as Push Provider
    participant DB as PostgreSQL

    EB->>SQS_N: Evento de dominio

    SQS_N->>NOTIF: Consume mensaje

    NOTIF->>NOTIF: Determinar tipo y destinatario
    NOTIF->>DB: Registrar notificación

    par Email
        NOTIF->>SES: Enviar email
        SES-->>NOTIF: OK
    and Push
        NOTIF->>PUSH: Enviar push
        PUSH-->>NOTIF: OK
    end

    NOTIF->>DB: Marcar como enviada

    alt Fallo en envío
        NOTIF->>DB: Marcar como fallida
        Note over SQS_N: SQS reintenta automáticamente
        alt Reintentos agotados
            SQS_N->>DLQ: Dead Letter Queue
        end
    end
```

**Tipos de notificación por evento:**

| Evento              | Destinatario | Canal        | Contenido                                 |
| ------------------- | ------------ | ------------ | ----------------------------------------- |
| `BookingConfirmed`  | Viajero      | Email + Push | "Tu reserva ha sido confirmada"           |
| `BookingConfirmed`  | Hotel        | Email        | "Reserva #ID confirmada"                  |
| `BookingCancelled`  | Viajero      | Email + Push | "Tu reserva fue cancelada. Reembolso: $X" |
| `BookingCancelled`  | Hotel        | Email        | "Reserva #ID cancelada por viajero/hotel" |
| `PaymentSucceeded`  | Viajero      | Email        | Recibo de pago con desglose               |
| `PaymentFailed`     | Viajero      | Email + Push | "Hubo un problema con tu pago"            |
| `PaymentAuthorized` | Hotel        | Email        | "Nueva reserva pendiente de confirmación" |

**Competing Consumers:** Si hay N instancias del Notification Service corriendo (por auto-scaling), SQS distribuye los mensajes entre ellas automáticamente. Cada mensaje es procesado por exactamente una instancia (visibilityTimeout de SQS garantiza esto).
