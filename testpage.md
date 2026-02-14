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
      - [Rendimiento](#rendimiento)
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

### 1.1 Diagrama de Contexto (C4 - Nivel 1)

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

---

### 1.2 Diagrama de Contenedores (C4 - Nivel 2)

El diagrama de contenedores muestra los componentes internos de TravelHub y cómo se comunican.


**Comunicación entre servicios:**

| Tipo                  | Mecanismo           | Uso                                                            |
| --------------------- | ------------------- | -------------------------------------------------------------- |
| **Sincrónica**        | ALB (HTTP interno)  | Cliente → Servicio (búsquedas, creación de reserva, consultas) |
| **Asíncrona**         | EventBridge → SQS   | Servicio → Servicio (pagos, notificaciones, cambios de estado) |
| **Service Discovery** | AWS Cloud Map (DNS) | Resolución interna (`booking.services.local`)                  |

---

### 1.3 Diagrama de Despliegue (AWS)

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

| ID | Decisión | Justificación |
|----|----------|---------------|
| **ADR-001** | **Microservicios sobre AWS ECS Fargate.** Se descompone el sistema en 5 microservicios independientes desplegados con Fargate. | Permite escalar cada servicio de forma independiente (ej: más instancias de Catalog sin escalar Payment), aislar fallos (un error en pagos no afecta búsquedas) y desplegar cambios sin downtime mediante rolling updates. Fargate elimina la gestión de servidores. Se descarta Kubernetes (EKS) por complejidad operacional excesiva para un equipo de 4 personas en 16 semanas. |
| **ADR-002** | **Comunicación asíncrona con EventBridge + SQS.** Booking, Payment y Notification se comunican exclusivamente mediante eventos, sin llamadas HTTP síncronas entre ellos. | El enunciado identifica como problema que el sistema de pago está acoplado al motor de reserva. Los SLAs de reserva (≤1.5s) y pago (≤3s) son independientes; si se comunican síncronamente, se suman (4.5s) y ambos se violan. Con eventos, el usuario recibe respuesta inmediata y el pago se procesa en background. Si Stripe se cae, las reservas siguen funcionando. |
| **ADR-003** | **Authorization & Capture en dos fases para pagos.** Al reservar se autoriza el monto (hold sin cobro). Cuando el hotel confirma se captura; si rechaza se libera. | Los hoteles deben poder confirmar o rechazar reservas. Si se cobra antes de la confirmación, un rechazo implica reembolso (mala UX, costos de transacción, demora de días). Con Authorization & Capture el usuario nunca es cobrado si el hotel rechaza. Soportado nativamente por Stripe (`capture_method: manual`) y MercadoPago (`capture: false`). |
| **ADR-004** | **BD compartida con aislamiento por esquemas (MVP).** Una única instancia RDS PostgreSQL Multi-AZ con esquemas separados por servicio. Cada servicio accede solo a su esquema, sin JOINs cruzados. | Un equipo de 4 personas en 16 semanas no puede operar 5 bases de datos. El aislamiento por esquemas mantiene la separación lógica y las referencias cruzadas usan solo IDs, por lo que el código no cambia al separar BD en el futuro (empezando por Payment para PCI-DSS). |
| **ADR-005** | **Caché distribuido con Redis (ElastiCache).** Cache-Aside para búsquedas (TTL 1-2 min), detalle de propiedad (TTL 15-30 min), tarifas (TTL 30-60s) y sesiones. | El SLA de búsqueda es ≤800ms (p95) pero el sistema actual tarda 3-5s. La BD llegaría al 85% de CPU en picos si todas las consultas van directo a PostgreSQL. Redis reduce la latencia y el tráfico de lectura a RDS en ~60-70%. |
| **ADR-006** | **Saga basada en coreografía para transacciones distribuidas.** Cada servicio publica eventos y reacciona a eventos de otros. No hay orquestador central. | El flujo reserva + pago involucra dos servicios que deben coordinarse. Con coreografía no hay punto único de fallo: si un servicio cae, los eventos quedan en SQS hasta que se recupere. Agregar nuevos pasos (ej: verificación de fraude) solo requiere un nuevo consumidor sin modificar los existentes. |

---

## 3. Tácticas y Patrones de Arquitectura

### 3.1 Tácticas por Atributo de Calidad

#### Rendimiento

| Táctica                | Aplicación                                                               | SLA que atiende                                    |
| ---------------------- | ------------------------------------------------------------------------ | -------------------------------------------------- |
| **Cache-Aside**        | Redis (ElastiCache) para búsquedas, detalle de propiedad, tarifas        | Búsqueda ≤800ms (p95), Detalle ≤500ms (p95)        |
| **Connection Pooling** | Pool de conexiones a PostgreSQL en cada microservicio (SQLAlchemy)       | Todas las operaciones de BD                        |
| **Procesamiento Asíncrono** | Pago procesado vía EventBridge+SQS, no síncrono                    | Reserva ≤1.5s (p95), Pago ≤3s (p95) independientes |
| **CDN**                | CloudFront para assets estáticos del frontend                            | Tiempo de carga inicial de la aplicación           |
| **Indexación de BD**   | Índices en columnas de búsqueda frecuente (city, dates, capacity, price) | Búsqueda ≤800ms (p95)                              |

#### Disponibilidad (99.95% uptime objetivo)

| Táctica                            | Aplicación                                                                                                      |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Redundancia Activa (Multi-AZ)**  | ECS Fargate y RDS desplegados en múltiples zonas de disponibilidad                                              |
| **Health Checks**                  | ALB verifica salud de cada servicio ECS cada 10 segundos                                                        |
| **Reinicio Automático**            | ECS reinicia tareas (contenedores) que fallan automáticamente                                                   |
| **Rolling Update**                 | ECS reemplaza tareas gradualmente durante deploys, validando health checks                                      |
| **Reintentos con Backoff Exponencial** | SQS reintenta mensajes fallidos automáticamente con backoff                                                 |
| **Dead Letter Queue (DLQ)**        | Mensajes que fallan N veces se envían a DLQ para análisis                                                       |
| **Servicios Stateless**            | Todos los microservicios son stateless (sesiones en Redis), cualquier instancia puede atender cualquier request |

#### Escalabilidad

| Táctica                              | Aplicación                                                                                     |
| ------------------------------------ | ---------------------------------------------------------------------------------------------- |
| **Escalado Horizontal**              | ECS auto-scaling por CPU/memoria, independiente por servicio                                   |
| **Balanceo de Carga**                | ALB distribuye tráfico entre instancias de cada servicio                                       |
| **Aislamiento de Esquemas de BD**    | Esquemas separados en RDS; preparado para split físico post-MVP                                |
| **Distribución Asíncrona de Carga**  | Colas SQS permiten que múltiples instancias procesen eventos en paralelo (Competing Consumers) |

#### Seguridad

| Táctica                            | Aplicación                                                                                  |
| ---------------------------------- | ------------------------------------------------------------------------------------------- |
| **Tokenización**                   | Payment Service nunca almacena datos de tarjeta; usa tokens de Stripe/MercadoPago (PCI-DSS) |
| **Cifrado en Tránsito**            | TLS 1.2+ en ALB (certificado gestionado por ACM)                                            |
| **Cifrado en Reposo**              | AES-256 en RDS y S3                                                                         |
| **Control de Acceso por Roles (RBAC)** | User & Auth Service con roles: viajero, hotel, agencia, administrador                   |
| **Gestión de Credenciales**        | AWS Secrets Manager para credenciales de BD, API keys de proveedores                        |
| **Segmentación de Red**            | Microservicios en subredes privadas dentro del VPC; solo ALB es público                     |

#### Modificabilidad

| Táctica                       | Aplicación                                                                               |
| ----------------------------- | ---------------------------------------------------------------------------------------- |
| **División en Módulos**       | 5 microservicios con responsabilidades claramente delimitadas                            |
| **Acoplamiento Débil**        | EventBridge + SQS desacopla Booking ↔ Payment ↔ Notification                             |
| **Encapsulamiento**           | Cada servicio accede solo a su esquema de BD; sin JOINs entre esquemas                   |
| **Contratos de API**          | Interfaces bien definidas en OpenAPI/Swagger entre servicios                             |
| **Despliegue Independiente**  | CI/CD con detección de cambios por carpeta; un servicio se despliega sin tocar los demás |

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
