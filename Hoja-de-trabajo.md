## Objetivos de Negocio

- **Objetivo Financiero:** Incrementar ingresos anuales en 25% durante los próximos 3 años, reduciendo costos operativos en un 15% a través de automatización y eficiencia, comenzando en $51.6 millones y alcanzando $100.7 millones en el año 3.
- **Objetivo Operacional:** Reducir abandonos de carrito del 25-30% actual al 8-10%, mejorando experiencia de usuario y aumentando conversión.
- **Objetivo de Compliance y Riesgo:** Alcanzar cumplimiento PCI-DSS 3.2.1, GDPR y normativas locales en cada país dentro de 12 meses.

## Restricciones de Negocio

1.  **Operación continua durante la transformación (migración gradual):** El sistema actual debe seguir operando sin interrupciones mientras se construye el nuevo. No se puede "apagar" la plataforma para migrar; los ~18,000 reservas mensuales y los $4.3M de ingresos mensuales no pueden detenerse.

2.  **Presupuesto limitado con demostración de viabilidad antes de inversión mayor:** No hay carta blanca financiera. Se debe demostrar viabilidad técnica en semana 16 como condición para que la empresa apruebe inversión de riesgo. Se deben valorizar tecnologías open-source para minimizar costos.

3. **Equipo máximo de 4 personas en 16 semanas:** Solo 4 personas para arquitectura (8 semanas) y desarrollo (8 semanas). Esto limita severamente el alcance de lo que se puede construir y obliga a priorizar funcionalidades críticas para el MVP.

4. **Cumplimiento regulatorio multi-país en 12 meses:** La plataforma opera en 6 países (Colombia, Perú, Ecuador, México, Chile, Argentina) con clientes en Europa y Brasil. Debe cumplir PCI-DSS 3.2.1, GDPR, LGPD y normativas locales de cada país.

## Restricciones de Tecnología

| Tecnología | Descripción |
|------------|-------------|
| Python 3.14 o superior | Lenguaje de programación para el backend. |
| FastAPI | Framework web para construir las APIs en Python. |
| TypeScript | Lenguaje para el desarrollo del frontend web. |
| React -Next.js | Framework para el desarrollo del frontend web. |
| React Native | Framework para desarrollo de aplicaciones móviles nativas. |
| AWS | Proveedor de servicios en la nube para infraestructura y despliegue. |
| PostgreSQL | Motor de base de datos relacional open source. |
| SQLAlchemy | ORM para mapear objetos a bases de datos SQL. |
| Marshmallow | Biblioteca de serialización y deserialización de objetos en Python. |
| Pydantic | Librería para validación de datos y manejo de modelos en Python. |
| Pytest | Framework para la creación y ejecución de pruebas unitarias en el backend. |
| Boto3 | Librería de Python para interactuar con servicios de AWS. |
| Kubernetes | Orquestador de contenedores para despliegue y escalabilidad. |
| ShadCN | Librería de componentes para React con diseño accesible y personalizable. |
| TailwindCSS | Framework de CSS para diseño responsivo y estilización rápida. |
| Jest | Framework de pruebas para JavaScript y TypeScript. |
| React Testing Library | Librería para pruebas unitarias y de integración en componentes React. |
| React Native Testing Library | Librería para pruebas unitarias y de integración en componentes React Native. |
| Detox | Framework para pruebas end-to-end en aplicaciones móviles. |
| SwaggerUI | Herramienta para documentar y probar APIs interactivamente. |
| Playwright | Herramienta para pruebas end-to-end en frontend web. |

## Requisitos de Calidad

- **Escalabilidad**
  - Capacidad base: 100 usuarios concurrentes por país
  - Picos estacionales: hasta 600 usuarios concurrentes simultáneos (6 países = 3,600 usuario/min)
  - Transacciones por minuto: 150 TPM (base) → 800 TPM (pico)
  - Autoescalado horizontal: agregar nodos de procesamiento automáticamente ante carga
  - Proyección a 3 años: crecer de 1,200 a 2,500 propiedades (108% volumen)
- **Disponibilidad**
  - Disponibilidad objetivo: ≥ 99.95% mensual (máximo 21.6 minutos downtime/mes)
  - Redundancia geográfica: replicación activo-activo en ≥ 2 regiones por continente
  - RTO (Recovery Time Objective): ≤ 15 minutos ante fallo total
  - RPO (Recovery Point Objective): ≤ 5 minutos (pérdida máxima de datos)
  - Zero-downtime deployment: cambios de código sin interrupciones
  - Health checks cada 10 segundos
- **Seguridad**
  - Cumplimiento PCI-DSS 3.2.1: datos de tarjeta nunca en bases de datos propias (usar tokenización)
  - Encriptación de datos en tránsito: TLS 1.2+ para todas las comunicaciones
  - Encriptación de datos en reposo: AES-256 para información sensible (emails, teléfonos, historial)
  - Autenticación multifactor (MFA): obligatorio para acceso administrativo, opcional para usuarios finales
  - Control de acceso basado en roles (RBAC): definir permisos específicos por ro
  - Auditoría completa: registrar todos los cambios de datos sensibles con timestamp, usuario, IP
  - Detección de anomalías: alertas < 2 segundos en intentos de fraude, accesos inusuales
  - Protección contra ataques comunes: CSRF, XSS, SQL Injection, brute force
  - GDPR compliance: derecho al olvido, exportación de datos, consent management
  - LGPD compliance (Brasil): similar a GDPR, datos locales
- **Mantenibilidad**
  - Arquitectura de microservicios: módulos independientes con APIs claras
  - Agregar nuevo proveedor de pago: ≤ 40 horas/hombre
  - Cambiar política de cancelación: ≤ 8 horas/hombre (modificar un servicio, no 5+)
  - Agregar nuevo canal de distribución (OTA): ≤ 60 horas/hombre
  - Cobertura de tests: ≥ 80% para servicios críticos
  - API contracts bien definidos: OpenAPI/Swagger, versionadas
  - Documentación técnica actualizada: arquitectura, flujos, decisiones (ADRs)
  - CI/CD pipeline: despliegues múltiples veces al día sin riesgo
  - Rollback automático si hay fallas en producción
- **Confiabilidad:** Garantizar la correcta operación continua, con mecanismos de recuperación ante fallos
- **Usabilidad:** Interfaz intuitiva y adaptable a distintos perfiles de usuario.
