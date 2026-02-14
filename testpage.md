# Descripción de la Arquitectura — TravelHub

## Tabla de Contenidos

- [Descripción de la Arquitectura — TravelHub](#descripción-de-la-arquitectura--travelhub)
  - [Tabla de Contenidos](#tabla-de-contenidos)
  - [1. Visión General](#1-visión-general)
    - [1.1 Diagrama de Contexto (C4 - Nivel 1)](#11-diagrama-de-contexto-c4---nivel-1)
    - [1.2 Diagrama de Contenedores (C4 - Nivel 2)](#12-diagrama-de-contenedores-c4---nivel-2)
    - [1.3 Diagrama de Despliegue (AWS)](#13-diagrama-de-despliegue-aws)
    - [1.4 Modelo de Dominio](#14-modelo-de-dominio)
  - [2. Decisiones Arquitectónicas (ADRs)](#2-decisiones-arquitectónicas-adrs)
    - [ADR-001: Arquitectura de Microservicios sobre AWS ECS Fargate](#adr-001-arquitectura-de-microservicios-sobre-aws-ecs-fargate)
    - [ADR-002: Comunicación Asíncrona con EventBridge + SQS](#adr-002-comunicación-asíncrona-con-eventbridge--sqs)
    - [ADR-003: Patrón Authorization \& Capture para Pagos](#adr-003-patrón-authorization--capture-para-pagos)
    - [ADR-004: Base de Datos Compartida con Aislamiento por Esquemas (MVP)](#adr-004-base-de-datos-compartida-con-aislamiento-por-esquemas-mvp)
    - [ADR-005: Caché Distribuido con Redis para Cumplir SLAs de Latencia](#adr-005-caché-distribuido-con-redis-para-cumplir-slas-de-latencia)
    - [ADR-006: Choreography-based Saga para Transacciones Distribuidas](#adr-006-choreography-based-saga-para-transacciones-distribuidas)
  - [3. Tácticas y Patrones de Arquitectura](#3-tácticas-y-patrones-de-arquitectura)
    - [3.1 Tácticas por Atributo de Calidad](#31-tácticas-por-atributo-de-calidad)
      - [Performance](#performance)
      - [Availability (99.95% uptime objetivo)](#availability-9995-uptime-objetivo)
      - [Scalability](#scalability)
      - [Security](#security)
      - [Modifiability](#modifiability)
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

### 1.1 Diagrama de Contexto (C4 - Nivel 1)

El diagrama de contexto muestra TravelHub como sistema central y sus interacciones con actores externos.

```mermaid
C4Context
    title Diagrama de Contexto — TravelHub

    Person(traveler, "Viajero", "Busca y reserva alojamiento via web o móvil")
    Person(hotel, "Hotel / Hospedaje", "Gestiona habitaciones, tarifas y reservas")
    Person(agency, "Agencia de Viaje", "Reserva alojamiento en nombre de clientes")

    System(travelhub, "TravelHub", "Plataforma de reservas de alojamiento basada en microservicios")

    System_Ext(stripe, "Stripe", "Pasarela de pago internacional")
    System_Ext(mercadopago, "Mercado Pago", "Pasarela de pago LATAM")
    System_Ext(ses, "Amazon SES", "Servicio de email transaccional")
    System_Ext(push_provider, "Push Provider", "Servicio de notificaciones push")

    Rel(traveler, travelhub, "Busca, reserva y paga", "HTTPS")
    Rel(hotel, travelhub, "Gestiona inventario y confirma reservas", "HTTPS")
    Rel(agency, travelhub, "Reserva en nombre de clientes", "HTTPS")
    Rel(travelhub, stripe, "Autoriza, captura y reembolsa pagos", "HTTPS/Webhook")
    Rel(travelhub, mercadopago, "Autoriza, captura y reembolsa pagos", "HTTPS/Webhook")
    Rel(travelhub, ses, "Envía emails transaccionales", "AWS SDK")
    Rel(travelhub, push_provider, "Envía notificaciones push", "HTTPS")
```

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

---

### 1.2 Diagrama de Contenedores (C4 - Nivel 2)

El diagrama de contenedores muestra los componentes internos de TravelHub y cómo se comunican.

```mermaid
C4Container
    title Diagrama de Contenedores — TravelHub

    Person(traveler, "Viajero")
    Person(hotel, "Hotel")

    Container_Boundary(clients, "Clientes") {
        Container(webapp, "App Web", "React + TypeScript", "SPA para viajeros, hoteles y agencias")
        Container(mobile, "App Móvil", "Cross-platform", "App para viajeros")
    }

    Container_Boundary(cdn, "CDN") {
        Container(cloudfront, "CloudFront", "AWS CDN", "Distribuye assets estáticos")
        Container(s3_frontend, "S3 Bucket", "AWS S3", "Almacena HTML/CSS/JS bundle")
    }

    Container_Boundary(backend, "Backend - ECS Cluster") {
        Container(alb, "Application Load Balancer", "AWS ALB", "Punto de entrada HTTPS, routing, TLS")
        Container(auth, "User & Auth Service", "Python/FastAPI", "Autenticación, roles, RBAC")
        Container(catalog, "Catalog & Availability Service", "Python/FastAPI", "Búsqueda, disponibilidad, tarifas")
        Container(booking, "Booking Service", "Python/FastAPI", "Reservas, hold 15 min, cancelaciones")
        Container(payment, "Payment Service", "Python/FastAPI", "Authorization & Capture, reembolsos")
        Container(notification, "Notification Service", "Python/FastAPI", "Emails, push, reportes")
    }

    Container_Boundary(async, "Mensajería Asíncrona") {
        ContainerQueue(eventbridge, "EventBridge", "AWS EventBridge", "Bus de eventos central")
        ContainerQueue(payment_queue, "Payment Queue", "AWS SQS", "Eventos dirigidos a Payment")
        ContainerQueue(booking_queue, "Booking Queue", "AWS SQS", "Resultados de pago para Booking")
        ContainerQueue(notification_queue, "Notification Queue", "AWS SQS", "Eventos para notificaciones")
    }

    Container_Boundary(data, "Datos") {
        ContainerDb(rds, "PostgreSQL", "Amazon RDS Multi-AZ", "BD con esquemas aislados por servicio")
        ContainerDb(redis, "Redis", "Amazon ElastiCache", "Caché de búsquedas, sesiones, tarifas")
    }

    System_Ext(stripe, "Stripe")
    System_Ext(mercadopago, "Mercado Pago")
    System_Ext(ses, "Amazon SES")

    Rel(traveler, webapp, "Usa", "HTTPS")
    Rel(traveler, mobile, "Usa", "HTTPS")
    Rel(hotel, webapp, "Usa", "HTTPS")
    Rel(webapp, cloudfront, "Carga assets", "HTTPS")
    Rel(cloudfront, s3_frontend, "Origin", "Internal")
    Rel(webapp, alb, "API calls", "HTTPS")
    Rel(mobile, alb, "API calls", "HTTPS")
    Rel(alb, auth, "Routing", "/api/auth/*")
    Rel(alb, catalog, "Routing", "/api/catalog/*")
    Rel(alb, booking, "Routing", "/api/bookings/*")
    Rel(booking, eventbridge, "Publica eventos")
    Rel(payment, eventbridge, "Publica eventos")
    Rel(eventbridge, payment_queue, "Enruta")
    Rel(eventbridge, booking_queue, "Enruta")
    Rel(eventbridge, notification_queue, "Enruta")
    Rel(payment, payment_queue, "Consume")
    Rel(booking, booking_queue, "Consume")
    Rel(notification, notification_queue, "Consume")
    Rel(catalog, redis, "Lee/Escribe caché")
    Rel(auth, rds, "Esquema: users")
    Rel(catalog, rds, "Esquema: catalog")
    Rel(booking, rds, "Esquema: booking")
    Rel(payment, rds, "Esquema: payments")
    Rel(payment, stripe, "Authorize/Capture")
    Rel(payment, mercadopago, "Authorize/Capture")
    Rel(notification, ses, "Envía emails")
```

**Comunicación entre servicios:**

| Tipo                  | Mecanismo           | Uso                                                            |
| --------------------- | ------------------- | -------------------------------------------------------------- |
| **Sincrónica**        | ALB (HTTP interno)  | Cliente → Servicio (búsquedas, creación de reserva, consultas) |
| **Asíncrona**         | EventBridge → SQS   | Servicio → Servicio (pagos, notificaciones, cambios de estado) |
| **Service Discovery** | AWS Cloud Map (DNS) | Resolución interna (`booking.services.local`)                  |

---

### 1.3 Diagrama de Despliegue (AWS)

```mermaid
graph TB
    subgraph Internet
        USER[Usuarios / Clientes]
    end

    subgraph AWS["AWS Region: us-east-1"]
        subgraph CDN["Distribución de Contenido"]
            CF[CloudFront CDN]
            S3F[S3 - Frontend Assets]
        end

        subgraph VPC["VPC Multi-AZ"]
            subgraph PubSubnet["Subredes Públicas"]
                ALB[Application Load Balancer<br/>TLS via ACM]
            end

            subgraph PrivSubnet["Subredes Privadas"]
                subgraph ECS["ECS Cluster: TravelHub"]
                    AUTH_SVC[User & Auth<br/>Fargate Task]
                    CATALOG_SVC[Catalog & Availability<br/>Fargate Task]
                    BOOKING_SVC[Booking<br/>Fargate Task]
                    PAYMENT_SVC[Payment<br/>Fargate Task]
                    NOTIF_SVC[Notification<br/>Fargate Task]
                end

                subgraph DataLayer["Capa de Datos"]
                    RDS[(RDS PostgreSQL<br/>Multi-AZ)]
                    REDIS[(ElastiCache Redis)]
                end
            end
        end

        subgraph Messaging["Mensajería"]
            EB[EventBridge]
            SQS_PAY[SQS: Payment Queue]
            SQS_BOOK[SQS: Booking Queue]
            SQS_NOTIF[SQS: Notification Queue]
        end

        subgraph Support["Servicios de Soporte"]
            ECR[ECR - Container Registry]
            SM[Secrets Manager]
            CW[CloudWatch]
            CMAP[Cloud Map - Service Discovery]
            SES[SES - Email]
        end
    end

    subgraph External["Servicios Externos"]
        STRIPE[Stripe]
        MPAGO[Mercado Pago]
    end

    USER -->|HTTPS| CF
    USER -->|HTTPS| ALB
    CF --> S3F
    ALB --> AUTH_SVC
    ALB --> CATALOG_SVC
    ALB --> BOOKING_SVC
    BOOKING_SVC --> EB
    PAYMENT_SVC --> EB
    EB --> SQS_PAY
    EB --> SQS_BOOK
    EB --> SQS_NOTIF
    SQS_PAY --> PAYMENT_SVC
    SQS_BOOK --> BOOKING_SVC
    SQS_NOTIF --> NOTIF_SVC
    CATALOG_SVC --> REDIS
    AUTH_SVC --> RDS
    CATALOG_SVC --> RDS
    BOOKING_SVC --> RDS
    PAYMENT_SVC --> RDS
    NOTIF_SVC --> RDS
    PAYMENT_SVC --> STRIPE
    PAYMENT_SVC --> MPAGO
    NOTIF_SVC --> SES
    ECS --> ECR
    ECS --> SM
    ECS --> CW
    ECS --> CMAP
```

**Decisiones de despliegue:**

| Aspecto                 | Decisión                            | Justificación                                                          |
| ----------------------- | ----------------------------------- | ---------------------------------------------------------------------- |
| **Región**              | us-east-1 (single region para MVP)  | Simplifica operación; multi-región es mejora post-MVP                  |
| **Alta disponibilidad** | Multi-AZ en ECS y RDS               | Tolera fallo de una zona de disponibilidad completa                    |
| **Red**                 | Microservicios en subredes privadas | Solo el ALB es público; reduce superficie de ataque                    |
| **TLS**                 | Terminación en ALB con ACM          | Certificados administrados, sin gestión manual                         |
| **Secretos**            | AWS Secrets Manager                 | Las credenciales nunca están en código o variables de entorno en claro |

---

### 1.4 Modelo de Dominio

```mermaid
erDiagram
    USER {
        uuid id PK
        string email
        string password_hash
        string role "viajero | hotel | agencia | admin"
        string first_name
        string last_name
        string phone
        string country
        timestamp created_at
    }

    PROPERTY {
        uuid id PK
        uuid hotel_user_id FK
        string name
        string description
        string city
        string country
        string address
        float latitude
        float longitude
        json amenities
        json images
        float base_price
        string currency
        string cancellation_policy "non_refundable | partial | full"
        boolean active
    }

    ROOM_TYPE {
        uuid id PK
        uuid property_id FK
        string name "Suite, Doble, Individual"
        int capacity
        float price_per_night
        int total_rooms
        int available_rooms
        json amenities
    }

    RATE {
        uuid id PK
        uuid room_type_id FK
        string name "Temporada alta, Promoción"
        float price_per_night
        date valid_from
        date valid_to
        float discount_percentage
    }

    BOOKING {
        uuid id PK
        uuid user_id FK
        uuid property_id FK
        uuid room_type_id FK
        string status "CART | PENDING_PAYMENT | PENDING_CONFIRMATION | CONFIRMED | REJECTED | CANCELLED"
        date check_in
        date check_out
        int guests
        float total_amount
        string currency
        timestamp hold_expires_at
        timestamp created_at
        timestamp confirmed_at
        timestamp cancelled_at
        string cancellation_reason
    }

    PAYMENT {
        uuid id PK
        uuid booking_id FK
        string provider "stripe | mercadopago"
        string provider_payment_id "pi_xxx / payment_xxx"
        string status "AUTHORIZED | CAPTURED | CANCELLED | REFUNDED | FAILED"
        float amount
        string currency
        string authorization_token
        timestamp authorized_at
        timestamp captured_at
        timestamp cancelled_at
        timestamp refunded_at
    }

    NOTIFICATION {
        uuid id PK
        uuid user_id FK
        uuid booking_id FK
        string type "email | push"
        string event "BookingConfirmed | BookingCancelled | PaymentSucceeded | PaymentFailed"
        string status "pending | sent | failed"
        json payload
        timestamp sent_at
    }

    REVIEW {
        uuid id PK
        uuid user_id FK
        uuid property_id FK
        uuid booking_id FK
        int rating "1-5"
        string comment
        timestamp created_at
    }

    USER ||--o{ BOOKING : "realiza"
    USER ||--o{ PROPERTY : "administra (rol hotel)"
    USER ||--o{ REVIEW : "escribe"
    PROPERTY ||--o{ ROOM_TYPE : "tiene"
    ROOM_TYPE ||--o{ RATE : "tiene tarifas"
    PROPERTY ||--o{ BOOKING : "recibe"
    ROOM_TYPE ||--o{ BOOKING : "reserva"
    BOOKING ||--|| PAYMENT : "tiene"
    BOOKING ||--o{ NOTIFICATION : "genera"
    PROPERTY ||--o{ REVIEW : "recibe"
```

**Esquemas de base de datos (aislamiento lógico):**

| Esquema         | Servicio                       | Entidades                        |
| --------------- | ------------------------------ | -------------------------------- |
| `users`         | User & Auth Service            | User                             |
| `catalog`       | Catalog & Availability Service | Property, RoomType, Rate, Review |
| `booking`       | Booking Service                | Booking                          |
| `payments`      | Payment Service                | Payment                          |
| `notifications` | Notification Service           | Notification                     |

Cada servicio accede **exclusivamente** a su propio esquema. Las referencias cruzadas se manejan mediante IDs (ej: `Booking.user_id` referencia un User, pero Booking Service nunca hace JOIN con la tabla `users`). Esto facilita la separación futura de bases de datos sin cambios en el código.

---

## 2. Decisiones Arquitectónicas (ADRs)

### ADR-001: Arquitectura de Microservicios sobre AWS ECS Fargate

**Contexto:** TravelHub necesita una arquitectura que permita escalar servicios de forma independiente, desplegar cambios sin downtime, y que un fallo en un componente (ej: pagos) no afecte a otros (ej: búsquedas).

**Decisión:** Descomponer el sistema en 5 microservicios independientes (User & Auth, Catalog & Availability, Booking, Payment, Notification), desplegados en AWS ECS con Fargate.

**Alternativas consideradas:**
- **Monolito modular:** Más simple de desarrollar pero no cumple con los requisitos de escalabilidad independiente ni de aislamiento de fallos.
- **Kubernetes (EKS):** Mayor flexibilidad pero complejidad operacional excesiva para un equipo de 4 personas en 16 semanas.
- **Lambda (Serverless):** Buen escalado automático pero cold starts impactan los SLAs de latencia (≤800ms para búsquedas).

**Consecuencias:**
- (+) Escalado independiente por servicio (ej: más instancias de Catalog en picos de búsqueda sin escalar Payment).
- (+) Aislamiento de fallos: un error en Payment no afecta búsquedas.
- (+) Despliegues independientes con rolling updates y zero-downtime.
- (+) Fargate elimina la gestión de servidores EC2.
- (-) Mayor complejidad en la comunicación entre servicios (eventos, service discovery).
- (-) Debugging distribuido requiere observabilidad centralizada (CloudWatch).

---

### ADR-002: Comunicación Asíncrona con EventBridge + SQS

**Contexto:** El enunciado identifica como problema crítico que *"el sistema de pago acoplado al motor de reserva hace que fallos en pagos afecten toda la plataforma"*. Además, los SLAs separan creación de reserva (≤1.5s) y procesamiento de pago (≤3s) como operaciones independientes.

**Decisión:** Usar Amazon EventBridge como bus de eventos central y Amazon SQS como colas de consumo para la comunicación entre Booking, Payment y Notification. No se usan llamadas HTTP síncronas entre estos servicios.

**Alternativas consideradas:**
- **HTTP síncrono entre servicios:** Más simple pero acopla los SLAs (reserva + pago = 4.5s, violando ambos). Si Stripe se cae, se caen las reservas.
- **SNS + SQS:** Viable, pero EventBridge ofrece enrutamiento basado en contenido (filtrar por tipo de evento) sin código adicional.
- **Apache Kafka:** Excesivo para el volumen del MVP (~18,000 reservas/mes) y requiere gestión de infraestructura.

**Consecuencias:**
- (+) El usuario recibe respuesta de reserva en ≤1.5s sin esperar al pago.
- (+) Si Stripe/MercadoPago fallan, las búsquedas y reservas siguen funcionando.
- (+) SQS ofrece reintentos automáticos y Dead Letter Queue para mensajes fallidos.
- (+) EventBridge permite agregar nuevos consumidores sin modificar productores.
- (-) Consistencia eventual: hay una ventana donde la reserva existe pero el pago aún no se procesa.
- (-) Mayor complejidad para rastrear el flujo completo de una transacción (requiere correlation IDs).

---

### ADR-003: Patrón Authorization & Capture para Pagos

**Contexto:** El enunciado requiere que los hoteles puedan confirmar o rechazar reservas manualmente. Si se cobra al usuario antes de la confirmación del hotel, un rechazo implicaría un reembolso (mal UX y costos de transacción). El servicio de pagos debe ser desacoplado y operar de forma asíncrona.

**Decisión:** Implementar el patrón Authorization & Capture de dos fases:
1. **Fase 1 (Authorization):** Al crear la reserva, se autoriza el monto en la tarjeta del usuario (hold, sin cobro real).
2. **Fase 2 (Capture/Cancel):** Cuando el hotel confirma, se captura el pago. Si rechaza o expira el timeout, se libera la autorización.

**Alternativas consideradas:**
- **Cobro inmediato + reembolso:** UX negativa (el usuario ve cargo y luego devolución). Costos adicionales por fees de reembolso. El dinero puede tardar días en retornar.
- **Cobro al confirmar sin hold:** Riesgo de que la tarjeta ya no tenga fondos cuando el hotel confirme.

**Consecuencias:**
- (+) El usuario nunca es cobrado si el hotel rechaza (la autorización se libera sin cargo).
- (+) Garantiza que los fondos estén disponibles al momento de la captura.
- (+) Soportado nativamente por Stripe (`capture_method: manual`) y MercadoPago (`capture: false`).
- (-) La autorización tiene un tiempo límite (~7 días según el banco emisor). El hotel debe confirmar/rechazar dentro de ese plazo.
- (-) El usuario ve un "cargo pendiente" en su estado de cuenta que puede generar confusión.

---

### ADR-004: Base de Datos Compartida con Aislamiento por Esquemas (MVP)

**Contexto:** Un equipo de 4 personas en 16 semanas no puede operar y mantener 5 bases de datos independientes. Sin embargo, la arquitectura debe estar preparada para separar bases de datos en el futuro (especialmente Payment por requisitos PCI-DSS).

**Decisión:** Usar una única instancia Amazon RDS PostgreSQL Multi-AZ con esquemas separados por servicio (`users`, `catalog`, `booking`, `payments`, `notifications`). Cada microservicio accede exclusivamente a su propio esquema. No se permiten JOINs entre esquemas.

**Alternativas consideradas:**
- **Una BD por servicio desde el inicio:** Ideal para microservicios puros, pero operacionalmente inviable con el equipo y timeline disponibles.
- **BD compartida sin aislamiento:** Más simple pero crea acoplamiento a nivel de datos que dificulta separación futura.

**Consecuencias:**
- (+) Operación simplificada: un solo RDS Multi-AZ que gestionar.
- (+) El aislamiento por esquemas mantiene la separación lógica, facilitando la migración futura.
- (+) Las referencias cruzadas usan solo IDs, no JOINs, por lo que el código no cambia al separar.
- (-) Un pico en un servicio (ej: búsquedas) puede impactar la BD compartida. Se mitiga con Redis como caché.
- (-) No cumple PCI-DSS estrictamente (Payment debería tener BD aislada). Esto es una mejora post-MVP documentada.

---

### ADR-005: Caché Distribuido con Redis para Cumplir SLAs de Latencia

**Contexto:** El SLA de búsqueda es ≤800ms (p95), pero el sistema actual tarda 3-5 segundos. Las búsquedas son el flujo de mayor volumen y la BD llegaría al 85% de CPU en picos si todas las consultas van directo a PostgreSQL.

**Decisión:** Implementar Amazon ElastiCache (Redis) como capa de caché con patrón Cache-Aside:
- Resultados de búsqueda: TTL 1-2 minutos
- Detalle de propiedad: TTL 15-30 minutos
- Tarifas y disponibilidad: TTL 30-60 segundos
- Sesiones de usuario y tokens JWT

**Alternativas consideradas:**
- **Solo optimizar PostgreSQL (índices, query tuning):** Mejora parcial pero no suficiente para ≤800ms bajo carga.
- **Elasticsearch para búsquedas:** Potente, pero agrega complejidad operacional significativa al MVP.
- **DynamoDB DAX:** Acoplamiento a DynamoDB; la decisión de usar PostgreSQL ya está tomada.

**Consecuencias:**
- (+) Reduce latencia de búsqueda de 3-5s a <800ms.
- (+) Reduce tráfico de lectura a RDS en ~60-70% para el servicio de búsqueda.
- (+) TTLs cortos para tarifas/disponibilidad mantienen datos razonablemente frescos.
- (-) Eventual inconsistencia: una tarifa actualizada puede tardar hasta 60s en reflejarse en caché.
- (-) Complejidad adicional de invalidación de caché cuando un hotel actualiza disponibilidad.

---

### ADR-006: Choreography-based Saga para Transacciones Distribuidas

**Contexto:** El flujo de reserva + pago involucra dos servicios (Booking y Payment) que deben coordinar una transacción distribuida. Si el pago falla después de crear la reserva, se necesita una acción compensatoria (liberar inventario).

**Decisión:** Usar el patrón Saga basado en coreografía: cada servicio publica eventos y reacciona a eventos de otros servicios. No hay un orquestador central.

**Alternativas consideradas:**
- **Orchestration-based Saga:** Un servicio orquestador central coordina los pasos. Más fácil de rastrear pero crea un punto único de fallo y acoplamiento.
- **Two-Phase Commit (2PC):** Garantiza consistencia fuerte pero es lento y no escala en sistemas distribuidos.

**Consecuencias:**
- (+) No hay punto único de fallo: si un servicio cae, los eventos quedan en SQS hasta que se recupere.
- (+) Cada servicio es autónomo y solo conoce sus propios eventos.
- (+) Agregar nuevos pasos (ej: verificación de fraude) solo requiere un nuevo consumidor.
- (-) El flujo completo es más difícil de visualizar (no hay un solo lugar que muestre todos los pasos).
- (-) Requiere correlation IDs para rastrear una transacción a través de múltiples servicios.
- (-) Las acciones compensatorias deben ser idempotentes para manejar reintentos de SQS.

---

## 3. Tácticas y Patrones de Arquitectura

### 3.1 Tácticas por Atributo de Calidad

#### Performance

| Táctica                | Aplicación                                                               | SLA que atiende                                    |
| ---------------------- | ------------------------------------------------------------------------ | -------------------------------------------------- |
| **Cache-Aside**        | Redis (ElastiCache) para búsquedas, detalle de propiedad, tarifas        | Búsqueda ≤800ms (p95), Detalle ≤500ms (p95)        |
| **Connection Pooling** | Pool de conexiones a PostgreSQL en cada microservicio (SQLAlchemy)       | Todas las operaciones de BD                        |
| **Async Processing**   | Pago procesado vía EventBridge+SQS, no síncrono                          | Reserva ≤1.5s (p95), Pago ≤3s (p95) independientes |
| **CDN**                | CloudFront para assets estáticos del frontend                            | Tiempo de carga inicial de la aplicación           |
| **Database Indexing**  | Índices en columnas de búsqueda frecuente (city, dates, capacity, price) | Búsqueda ≤800ms (p95)                              |

#### Availability (99.95% uptime objetivo)

| Táctica                            | Aplicación                                                                                                      |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Active Redundancy (Multi-AZ)**   | ECS Fargate y RDS desplegados en múltiples zonas de disponibilidad                                              |
| **Health Checks**                  | ALB verifica salud de cada servicio ECS cada 10 segundos                                                        |
| **Automatic Restart**              | ECS reinicia tareas (contenedores) que fallan automáticamente                                                   |
| **Rolling Update**                 | ECS reemplaza tareas gradualmente durante deploys, validando health checks                                      |
| **Retry with Exponential Backoff** | SQS reintenta mensajes fallidos automáticamente con backoff                                                     |
| **Dead Letter Queue (DLQ)**        | Mensajes que fallan N veces se envían a DLQ para análisis                                                       |
| **Stateless Services**             | Todos los microservicios son stateless (sesiones en Redis), cualquier instancia puede atender cualquier request |

#### Scalability

| Táctica                         | Aplicación                                                                                     |
| ------------------------------- | ---------------------------------------------------------------------------------------------- |
| **Horizontal Scaling**          | ECS auto-scaling por CPU/memoria, independiente por servicio                                   |
| **Load Balancing**              | ALB distribuye tráfico entre instancias de cada servicio                                       |
| **Database Schema Isolation**   | Esquemas separados en RDS; preparado para split físico post-MVP                                |
| **Async Workload Distribution** | Colas SQS permiten que múltiples instancias procesen eventos en paralelo (Competing Consumers) |

#### Security

| Táctica                     | Aplicación                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------------- |
| **Tokenización**            | Payment Service nunca almacena datos de tarjeta; usa tokens de Stripe/MercadoPago (PCI-DSS) |
| **Encrypt Data in Transit** | TLS 1.2+ en ALB (certificado gestionado por ACM)                                            |
| **Encrypt Data at Rest**    | AES-256 en RDS y S3                                                                         |
| **RBAC**                    | User & Auth Service con roles: viajero, hotel, agencia, administrador                       |
| **Credential Management**   | AWS Secrets Manager para credenciales de BD, API keys de proveedores                        |
| **Network Segmentation**    | Microservicios en subredes privadas dentro del VPC; solo ALB es público                     |

#### Modifiability

| Táctica                    | Aplicación                                                                               |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| **Split Module**           | 5 microservicios con responsabilidades claramente delimitadas                            |
| **Loose Coupling**         | EventBridge + SQS desacopla Booking ↔ Payment ↔ Notification                             |
| **Encapsulate**            | Cada servicio accede solo a su esquema de BD; sin JOINs entre esquemas                   |
| **API Contracts**          | Interfaces bien definidas en OpenAPI/Swagger entre servicios                             |
| **Independent Deployment** | CI/CD con detección de cambios por carpeta; un servicio se despliega sin tocar los demás |

---

### 3.2 Patrones de Diseño

| Patrón                            | Dónde se aplica                                                                             | Justificación                                                                                                                              |
| --------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Event-Driven Architecture**     | EventBridge + SQS entre Booking, Payment y Notification                                     | Desacoplamiento temporal y espacial entre servicios. Un fallo en Payment no afecta búsquedas ni reservas                                   |
| **Choreography-based Saga**       | Flujo de reserva + pago (PaymentRequested → Authorized → Capture/Cancel)                    | Transacción distribuida sin orquestador central; cada servicio reacciona a eventos publicados por otros                                    |
| **Adapter / Strategy**            | Payment Service con Stripe y MercadoPago como proveedores intercambiables                   | Agregar un nuevo proveedor de pago requiere solo implementar un nuevo adapter, sin cambiar lógica de negocio (requisito: ≤40 horas/hombre) |
| **Cache-Aside**                   | Catalog Service lee de Redis primero; si cache miss, consulta PostgreSQL y escribe en Redis | Reduce latencia de búsqueda de 3-5s a ≤800ms y tráfico a BD en ~60-70%                                                                     |
| **API Gateway**                   | ALB como punto de entrada único con routing por path                                        | Centraliza TLS termination, routing, health checks, y load balancing                                                                       |
| **Database per Service (lógico)** | Esquemas separados en PostgreSQL por servicio                                               | Aislamiento de datos que facilita separación física futura sin cambiar código                                                              |
| **Competing Consumers**           | Múltiples instancias de un servicio consumen de la misma cola SQS                           | Escalar procesamiento paralelo en picos (ej: múltiples instancias de Notification procesando emails simultáneamente)                       |

---

## 4. Flujos Principales

### 4.1 Búsqueda de Hospedaje

**SLA:** ≤ 800ms (p95)
**Tácticas aplicadas:** Cache-Aside (Redis), Database Indexing, CDN (CloudFront)

```mermaid
sequenceDiagram
    actor U as Viajero
    participant FE as App Web / Móvil
    participant ALB as ALB
    participant CAT as Catalog & Availability Service
    participant REDIS as Redis Cache
    participant DB as PostgreSQL (catalog)

    U->>FE: Busca hospedaje<br/>(ciudad, fechas, capacidad, precio)
    FE->>ALB: GET /api/catalog/search?city=...&dates=...
    ALB->>CAT: Routing por path

    CAT->>REDIS: Buscar en caché<br/>(key: search:{city}:{dates}:{capacity})

    alt Cache HIT
        REDIS-->>CAT: Resultados cacheados
    else Cache MISS
        CAT->>DB: SELECT properties, rooms, rates<br/>WHERE city=... AND available=true<br/>AND dates available AND capacity>=...
        DB-->>CAT: Resultados
        CAT->>REDIS: Guardar en caché (TTL: 1-2 min)
    end

    CAT->>CAT: Aplicar ranking<br/>(precio, popularidad, reseñas)
    CAT-->>ALB: 200 OK — Lista de propiedades
    ALB-->>FE: Respuesta JSON
    FE-->>U: Muestra resultados
```

**Notas:**
- La clave de caché se construye a partir de los parámetros de búsqueda normalizados.
- El TTL de 1-2 minutos balancea frescura de datos vs. reducción de carga en BD.
- Cuando un hotel actualiza disponibilidad, la caché se invalida explícitamente para esa propiedad.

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
    participant SQS_P as Payment Queue (SQS)
    participant PAY as Payment Service
    participant STRIPE as Stripe / MercadoPago
    participant SQS_B as Booking Queue (SQS)
    participant SQS_N as Notification Queue (SQS)
    participant NOTIF as Notification Service

    U->>FE: Confirma reserva y datos de pago
    FE->>ALB: POST /api/bookings
    ALB->>BOOK: Crear reserva

    BOOK->>BOOK: Validar disponibilidad<br/>Crear reserva (status: PENDING_PAYMENT)<br/>Hold inventario (15 min)
    BOOK->>EB: Publicar PaymentRequested<br/>{booking_id, amount, currency, payment_token}
    BOOK-->>ALB: 201 Created — Reserva creada
    ALB-->>FE: {booking_id, status: PENDING_PAYMENT}
    FE-->>U: "Reserva creada, procesando pago..."

    Note over EB,SQS_P: EventBridge enruta a Payment Queue

    EB->>SQS_P: PaymentRequested
    SQS_P->>PAY: Consume mensaje

    PAY->>STRIPE: Authorize (capture_method: manual)<br/>amount, currency, payment_token
    STRIPE-->>PAY: Authorization OK — payment_intent_id

    PAY->>EB: Publicar PaymentAuthorized<br/>{booking_id, payment_id, payment_intent_id}

    par Actualizar Booking
        EB->>SQS_B: PaymentAuthorized
        SQS_B->>BOOK: Consume mensaje
        BOOK->>BOOK: Actualizar status → PENDING_CONFIRMATION
    and Notificar
        EB->>SQS_N: PaymentAuthorized
        SQS_N->>NOTIF: Consume mensaje
        NOTIF->>NOTIF: Enviar email al hotel<br/>"Nueva reserva pendiente de confirmación"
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
    participant SQS_P as Payment Queue (SQS)
    participant PAY as Payment Service
    participant STRIPE as Stripe / MercadoPago
    participant SQS_B as Booking Queue (SQS)
    participant SQS_N as Notification Queue (SQS)
    participant NOTIF as Notification Service

    H->>FE: Ve reserva pendiente → Confirmar
    FE->>ALB: POST /api/bookings/{id}/confirm
    ALB->>BOOK: Confirmar reserva

    BOOK->>BOOK: Validar que status = PENDING_CONFIRMATION
    BOOK->>EB: Publicar PaymentCaptureRequested<br/>{booking_id, payment_id}
    BOOK-->>ALB: 200 OK — Confirmación en proceso
    ALB-->>FE: {status: "CONFIRMING"}
    FE-->>H: "Capturando pago..."

    EB->>SQS_P: PaymentCaptureRequested
    SQS_P->>PAY: Consume mensaje

    PAY->>STRIPE: Capture payment_intent_id
    STRIPE-->>PAY: Capture OK

    PAY->>EB: Publicar PaymentSucceeded<br/>{booking_id, payment_id, captured_amount}

    par Actualizar Booking
        EB->>SQS_B: PaymentSucceeded
        SQS_B->>BOOK: Consume mensaje
        BOOK->>BOOK: Actualizar status → CONFIRMED
        BOOK->>EB: Publicar BookingConfirmed
    and Notificar usuario
        EB->>SQS_N: PaymentSucceeded
        SQS_N->>NOTIF: Consume mensaje
        NOTIF->>NOTIF: Email al viajero<br/>"Tu reserva ha sido confirmada"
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
    participant SQS_P as Payment Queue (SQS)
    participant PAY as Payment Service
    participant STRIPE as Stripe / MercadoPago
    participant SQS_N as Notification Queue (SQS)
    participant NOTIF as Notification Service

    H->>FE: Ve reserva pendiente → Rechazar
    FE->>ALB: POST /api/bookings/{id}/reject
    ALB->>BOOK: Rechazar reserva

    BOOK->>BOOK: Validar que status = PENDING_CONFIRMATION
    BOOK->>BOOK: Actualizar status → REJECTED<br/>Liberar inventario
    BOOK->>EB: Publicar PaymentCancelRequested<br/>{booking_id, payment_id}
    BOOK->>EB: Publicar BookingCancelled<br/>{booking_id, reason: "hotel_rejected"}
    BOOK-->>ALB: 200 OK
    ALB-->>FE: {status: "REJECTED"}

    par Liberar autorización
        EB->>SQS_P: PaymentCancelRequested
        SQS_P->>PAY: Consume mensaje
        PAY->>STRIPE: Cancel payment_intent_id
        STRIPE-->>PAY: Authorization released
    and Notificar usuario
        EB->>SQS_N: BookingCancelled
        SQS_N->>NOTIF: Consume mensaje
        NOTIF->>NOTIF: Email al viajero<br/>"Tu reserva fue rechazada por el hotel.<br/>No se realizó ningún cobro."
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
    participant SQS_P as Payment Queue (SQS)
    participant PAY as Payment Service
    participant STRIPE as Stripe / MercadoPago
    participant SQS_N as Notification Queue (SQS)
    participant NOTIF as Notification Service

    U->>FE: Cancelar reserva
    FE->>ALB: POST /api/bookings/{id}/cancel
    ALB->>BOOK: Cancelar reserva

    BOOK->>BOOK: Validar que status = CONFIRMED
    BOOK->>BOOK: Evaluar política de cancelación

    alt Política: non_refundable
        BOOK->>BOOK: status → CANCELLED<br/>refund_amount = 0
    else Política: partial (antes de X días)
        BOOK->>BOOK: Calcular días hasta check-in<br/>status → CANCELLED<br/>refund_amount = porcentaje del total
    else Política: full (cancelación libre)
        BOOK->>BOOK: status → CANCELLED<br/>refund_amount = total
    end

    BOOK->>BOOK: Liberar inventario
    BOOK->>EB: Publicar BookingCancelled<br/>{booking_id, refund_amount, reason: "user_cancelled"}

    opt refund_amount > 0
        BOOK->>EB: Publicar RefundRequested<br/>{booking_id, payment_id, refund_amount}
        EB->>SQS_P: RefundRequested
        SQS_P->>PAY: Consume mensaje
        PAY->>STRIPE: Refund (amount)
        STRIPE-->>PAY: Refund OK
        PAY->>EB: Publicar RefundSucceeded
    end

    BOOK-->>ALB: 200 OK — Cancelación procesada
    ALB-->>FE: {status: CANCELLED, refund_amount}
    FE-->>U: "Reserva cancelada. Reembolso: $X"

    EB->>SQS_N: BookingCancelled
    SQS_N->>NOTIF: Consume mensaje
    NOTIF->>NOTIF: Email al viajero<br/>"Reserva cancelada. Reembolso de $X en 5-10 días."
    NOTIF->>NOTIF: Email al hotel<br/>"La reserva #ID fue cancelada por el viajero."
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
    participant SQS_N as Notification Queue (SQS)
    participant DLQ as Dead Letter Queue (SQS)
    participant NOTIF as Notification Service<br/>(N instancias)
    participant SES as Amazon SES
    participant PUSH as Push Provider
    participant DB as PostgreSQL (notifications)

    Note over EB,SQS_N: Eventos llegan de Booking y Payment

    EB->>SQS_N: BookingConfirmed / BookingCancelled /<br/>PaymentSucceeded / PaymentFailed

    SQS_N->>NOTIF: Consume mensaje<br/>(competing consumers: N instancias)

    NOTIF->>NOTIF: Determinar tipo de notificación<br/>y destinatario(s)

    NOTIF->>DB: Registrar notificación<br/>(status: pending)

    par Email
        NOTIF->>SES: Enviar email transaccional
        SES-->>NOTIF: Enviado OK
    and Push (si aplica)
        NOTIF->>PUSH: Enviar push notification
        PUSH-->>NOTIF: Enviado OK
    end

    NOTIF->>DB: Actualizar notificación<br/>(status: sent)

    alt Fallo en envío
        NOTIF->>DB: Actualizar (status: failed)
        Note over SQS_N: SQS reintenta automáticamente<br/>(hasta N reintentos)
        alt Reintentos agotados
            SQS_N->>DLQ: Mensaje a Dead Letter Queue<br/>para análisis manual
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
