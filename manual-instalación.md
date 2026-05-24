# Manual de Instalación — TravelHub

TravelHub es una plataforma de reservas de viajes compuesta por un backend de microservicios (Python/FastAPI), una aplicación web (Next.js), y una aplicación móvil (React Native/Expo). Este documento guía la instalación y ejecución del proyecto completo.

---

## Tabla de Contenidos

1. [Prerrequisitos](#1-prerrequisitos)
2. [Backend (Microservicios)](#2-backend-microservicios)
3. [Frontend (Aplicación Web)](#3-frontend-aplicación-web)
4. [Mobile (Aplicación Móvil)](#4-mobile-aplicación-móvil)
5. [Despliegue en AWS](#5-despliegue-en-aws)
6. [Referencia Rápida de Comandos](#6-referencia-rápida-de-comandos)

---

## 1. Prerrequisitos

### Herramientas

| Herramienta             | Versión                | Propósito                                            |
| ----------------------- | ---------------------- | ---------------------------------------------------- |
| Git                     | Reciente               | Control de versiones                                 |
| Docker + Docker Compose | Docker 24+, Compose v2 | Orquestación de servicios backend                    |
| Python                  | 3.11                   | Desarrollo local sin Docker (opcional)               |
| Node.js                 | 20                     | Frontend y mobile                                    |
| pnpm                    | Última versión         | Gestor de paquetes del frontend                      |
| Expo CLI                | Última versión         | Desarrollo de la app móvil                           |
| Terraform               | >= 1.5                 | Infraestructura como código (solo para despliegue)   |
| AWS CLI                 | v2                     | Interacción con servicios AWS (solo para despliegue) |

### Cuentas y Accesos

- **Cuenta AWS** con permisos de administrador (necesario solo para despliegue en la nube)
- **Proyecto Firebase** — necesario para notificaciones push en Android (ver [sección 4.2](#42-configuración-de-firebase))
- **Acceso al repositorio** GitHub del equipo

### Clonar el Repositorio

```bash
git clone https://github.com/galoryzen/equipo8-pfinal.git
cd equipo8-pfinal
```

Estructura principal:

```
equipo8-pfinal/
├── backend/          # 5 microservicios Python + workers
├── frontend/         # Aplicación web Next.js
├── mobile/           # Aplicación móvil React Native/Expo
├── infra/            # Terraform (infraestructura AWS)
└── scripts/          # Scripts de operación del entorno
```

---

## 2. Backend (Microservicios)

### 2.1 Arquitectura

El backend consiste en 5 microservicios, 3 workers de procesamiento asíncrono, y un gateway Nginx (solo en local; en producción se usa ALB):

| Servicio        | Puerto Local | Descripción                           |
| --------------- | ------------ | ------------------------------------- |
| Gateway (Nginx) | 8080         | Proxy reverso, punto de entrada único |
| Auth            | 8001         | Autenticación, registro y roles (JWT) |
| Catalog         | 8002         | Búsqueda de vuelos y hoteles          |
| Booking         | 8003         | Gestión de reservaciones              |
| Payment         | 8004         | Procesamiento de pagos                |
| Notification    | 8005         | Envío de notificaciones (email, push) |

Infraestructura local incluida en Docker Compose:

| Componente    | Puerto                  | Credenciales              |
| ------------- | ----------------------- | ------------------------- |
| PostgreSQL 16 | 5432                    | travelhub / travelhub_dev |
| Redis 7       | 6380                    | —                         |
| RabbitMQ 3    | 5672 (AMQP), 15672 (UI) | travelhub / travelhub_dev |

### 2.2 Configuración

```bash
cd backend
cp .env.example .env
```

Los valores por defecto en `.env.example` son suficientes para desarrollo local. No es necesario modificar nada.

### 2.3 Levantar los Servicios

```bash
docker compose up --build -d
```

Esto construye las imágenes, levanta la base de datos, Redis, RabbitMQ, los 5 microservicios, los 3 workers, y el gateway.

**Verificar que todo esté corriendo:**

```bash
docker compose ps
```

Todos los servicios deben mostrar estado `healthy` o `running`.

**Endpoints disponibles:**

- API Gateway: http://localhost:8080
- Health check (ejemplo): http://localhost:8080/api/v1/auth/health
- RabbitMQ Management UI: http://localhost:15672

### 2.4 Comandos del Makefile

| Comando                | Descripción                               |
| ---------------------- | ----------------------------------------- |
| `make up`              | Levantar todos los servicios              |
| `make down`            | Detener todos los servicios               |
| `make logs s=auth`     | Ver logs de un servicio                   |
| `make test s=auth`     | Ejecutar pruebas unitarias de un servicio |
| `make coverage s=auth` | Pruebas con reporte de cobertura          |
| `make lint s=auth`     | Análisis estático con Ruff                |
| `make format s=auth`   | Formatear código con Ruff                 |
| `make reset-db`        | Reiniciar base de datos (elimina datos)   |

Servicios disponibles para el parámetro `s=`: `auth`, `catalog`, `booking`, `payment`, `notification`.

### 2.5 Desarrollo Local sin Docker (Opcional)

Para iterar rápido en un servicio individual:

```bash
cd backend
make venv s=auth              # Crea virtualenv con uv
source .venv-auth/bin/activate
cd services/auth
uvicorn app.main:app --reload --port 8001
```

Nota: requiere que PostgreSQL, Redis y RabbitMQ estén corriendo (ya sea via Docker o instalados localmente).

---

## 3. Frontend (Aplicación Web)

### 3.1 Descripción

Aplicación web construida con Next.js 16 en modo de export estático. Usa Material-UI 7 y TailwindCSS 4 para la interfaz.

### 3.2 Configuración

```bash
cd frontend/travel-hub
```

Crear el archivo de variables de entorno:

```bash
echo "NEXT_PUBLIC_API_URL=http://localhost:8080" > .env.local
```

> **Nota:** El backend debe estar corriendo para que la aplicación web funcione correctamente.

### 3.3 Instalación y Ejecución

```bash
pnpm install
pnpm dev
```

La aplicación estará disponible en http://localhost:3000.

### 3.4 Build de Producción

```bash
pnpm build
```

Genera archivos estáticos en el directorio `out/`, listos para servir desde cualquier CDN o servidor de archivos estáticos.

### 3.5 Pruebas y Calidad de Código

| Comando              | Descripción                              |
| -------------------- | ---------------------------------------- |
| `pnpm test:coverage` | Pruebas unitarias con cobertura (Vitest) |
| `pnpm lint`          | Verificar estilo de código (ESLint)      |
| `pnpm format:check`  | Verificar formato (Prettier)             |
| `pnpm e2e`           | Pruebas end-to-end (Playwright)          |

---

## 4. Mobile (Aplicación Móvil)

### 4.1 Descripción

Aplicación móvil construida con React Native y Expo SDK 55. Enfocada en Android con soporte para notificaciones push vía Firebase.

- Package name: `com.travelhub.app`
- Rol soportado: TRAVELER

### 4.2 Configuración de Expo y Firebase

Las notificaciones push usan Expo Notifications con Firebase Cloud Messaging como transporte en Android.

**Proyecto Expo:**

1. Crea un proyecto en [Expo](https://expo.dev)
2. En `mobile/app.json`, actualiza:
   - `extra.eas.projectId` — el ID de tu proyecto Expo
   - `owner` — tu usuario de Expo

**Proyecto Firebase:**

1. Crea un proyecto en Firebase y registra una app Android con package name `com.travelhub.app`
2. Coloca el `google-services.json` generado en `mobile/google-services.json`
3. Genera una service account key desde Firebase Console (Project Settings → Service Accounts)
4. Coloca el archivo JSON de la service account en `mobile/travelhub-firebase.json`

### 4.3 Variables de Entorno

```bash
cd mobile
```

Crear el archivo `.env` con la URL del backend:

```bash
echo "EXPO_PUBLIC_API_URL=http://<TU_IP_LOCAL>:8080" > .env
```

**Para obtener tu IP local:**

```bash
# Linux
ip -4 addr show | grep -oP '192\.168\.\d+\.\d+'

# macOS
ipconfig getifaddr en0
```

> **Nota:** No uses `localhost` — el dispositivo/emulador necesita la IP de tu máquina en la red local. Si usas un emulador Android, puedes usar `10.0.2.2` en lugar de tu IP.

### 4.4 Instalación y Ejecución

```bash
npm install
npx expo start
```

Opciones para ejecutar la app:

- **Expo Go (Android):** Escanea el código QR que aparece en la terminal con la app Expo Go
- **Emulador Android:** Presiona `a` en la terminal con el emulador corriendo
- **Dispositivo físico USB:** Conecta el dispositivo con depuración USB habilitada

### 4.5 Build para Android (APK/AAB)

Para generar un build de producción:

```bash
npx eas build --platform android
```

Requiere una cuenta de Expo (EAS) configurada.

### 4.6 Pruebas

```bash
npm test
npm run test:coverage
```

---

## 5. Despliegue en AWS

### 5.1 Arquitectura en la Nube

El proyecto se despliega en AWS con los siguientes servicios:

| Servicio AWS       | Propósito                                            |
| ------------------ | ---------------------------------------------------- |
| ECS Fargate        | Ejecución de contenedores (microservicios + workers) |
| RDS PostgreSQL 15  | Base de datos relacional                             |
| ElastiCache Valkey | Cache (compatible con Redis)                         |
| ALB                | Balanceador de carga con routing por path            |
| S3 + CloudFront    | Hosting del frontend estático + CDN                  |
| SES                | Envío de correos electrónicos                        |
| EventBridge        | Bus de eventos de dominio                            |
| SQS                | Colas de mensajes para workers                       |
| CloudMap           | Service discovery interno                            |
| ECR                | Registro de imágenes Docker                          |

**Dominios:**

Los dominios se configuran en `infra/variables.tf`. Debes reemplazarlos por los de tu propio dominio:

- Frontend: variable `frontend_domain` (default: `travelhub.galoryzen.xyz`)
- Backend API: variable `backend_domain` (default: `api.travelhub.galoryzen.xyz`)
- Hosted zone: variable `hosted_zone_name`

Requiere tener un Hosted Zone en Route53 y un certificado ACM wildcard para tu dominio.

### 5.2 Prerrequisitos para Despliegue

Antes de ejecutar Terraform, asegúrate de tener:

1. **AWS CLI configurado** con un perfil que tenga permisos de administrador
2. **Certificado ACM** wildcard para `*.travelhub.galoryzen.xyz` (debe existir previamente en us-east-1)
3. **Hosted Zone en Route53** para `travelhub.galoryzen.xyz`
4. **Par de llaves SSH** en `~/.ssh/travelhub-bastion` y `~/.ssh/travelhub-bastion.pub`

### 5.3 Configuración de Terraform

```bash
cd infra
```

Crear el archivo de variables secretas:

```hcl
# infra/terraform.tfvars
db_password            = "tu-password-seguro-aqui"
internal_service_token = "token-secreto-para-comunicacion-interna"
```

> **Importante:** Nunca commites este archivo. Ya está incluido en `.gitignore`.

### 5.4 Desplegar Infraestructura

```bash
terraform init       # Inicializar providers y backend de estado
terraform plan       # Revisar cambios a aplicar
terraform apply      # Crear/actualizar infraestructura
```

El state se almacena remotamente en S3 (`travelhub-terraform-state`) con locking en DynamoDB.

### 5.5 Scripts de Operación

Los scripts en `scripts/` permiten encender y apagar el entorno para ahorrar costos:

| Script                  | Descripción                                       |
| ----------------------- | ------------------------------------------------- |
| `./scripts/env-up.sh`   | Enciende fck-nat, RDS, y todos los servicios ECS  |
| `./scripts/env-down.sh` | Apaga servicios ECS, detiene RDS y fck-nat        |
| `./scripts/seed-rds.sh` | Puebla la base de datos vía SSH tunnel al bastion |

> **Nota:** Los scripts usan el perfil AWS `personal`. Modifica la variable `PROFILE` en el script si usas otro perfil.

### 5.6 CI/CD con GitHub Actions

El repositorio tiene pipelines automatizados que se ejecutan en cada push a `main`:

**Backend:** Detecta servicios modificados → ejecuta pruebas → build Docker → push a ECR → deploy a ECS Fargate.

**Frontend:** Formato + lint → pruebas + cobertura → build estático → sync a S3 → invalidación de CloudFront.

**Secretos requeridos en GitHub:**

| Secreto                      | Descripción                          |
| ---------------------------- | ------------------------------------ |
| `AWS_REGION`                 | Región AWS (us-east-1)               |
| `AWS_ACCOUNT_ID`             | ID de la cuenta AWS                  |
| `AWS_ROLE_ARN`               | ARN del rol OIDC para GitHub Actions |
| `FRONTEND_S3_BUCKET`         | Nombre del bucket S3 del frontend    |
| `CLOUDFRONT_DISTRIBUTION_ID` | ID de la distribución CloudFront     |
| `FRONTEND_URL`               | URL pública del frontend             |

La autenticación con AWS usa OIDC (sin credenciales estáticas almacenadas).

---

## 6. Referencia Rápida de Comandos

| Acción                      | Comando                                        |
| --------------------------- | ---------------------------------------------- |
| Levantar backend            | `cd backend && make up`                        |
| Detener backend             | `cd backend && make down`                      |
| Levantar frontend           | `cd frontend/travel-hub && pnpm dev`           |
| Build frontend              | `cd frontend/travel-hub && pnpm build`         |
| Levantar mobile             | `cd mobile && npx expo start`                  |
| Tests backend (un servicio) | `cd backend && make test s=auth`               |
| Tests backend (todos)       | `cd backend && make test`                      |
| Tests frontend              | `cd frontend/travel-hub && pnpm test:coverage` |
| Tests mobile                | `cd mobile && npm test`                        |
| Cobertura backend           | `cd backend && make coverage s=auth`           |
| Lint backend                | `cd backend && make lint s=auth`               |
| Lint frontend               | `cd frontend/travel-hub && pnpm lint`          |
| Desplegar infraestructura   | `cd infra && terraform apply`                  |
| Encender entorno AWS        | `./scripts/env-up.sh`                          |
| Apagar entorno AWS          | `./scripts/env-down.sh`                        |

---

*Equipo 8 — Proyecto Final, Mayo 2026*
