# Título del experimento
Eliminación de datos sensibles en texto plano durante la transmisión de pagos

## Propósito del experimento
Validar que, ante un atacante interceptando comunicaciones en redes públicas, **ningún dato sensible de tarjeta** sea transmitido en texto plano durante la operación normal del sistema, aplicando defensa en profundidad.

## Resultados esperados
- Evidencia de que todos los flujos de pago transmiten **exclusivamente tokens**.
- Capturas de tráfico que demuestran ausencia de PAN, CVV y fechas de expiración en texto plano.
- Confirmación de que el payload transmitido viaja cifrado y protegido contra manipulación básica.
- Cumplimiento del requisito de seguridad definido.

## Recursos requeridos
- Python, FastAPI, httpx, SQLite, NGINX, Docker, Linux, React, Typescript, Payment SDK

## Elementos de arquitectura involucrados
- **ASR: 0% de datos sensibles transmitidos en texto plano.**
- Elementos de arquitectura: frontend Web, app Móvil, API Gateway, microservicio de Pagos y proveedor de pagos

## Esfuerzo estimado
- 20 horas en total y 5 horas/hombre para un equipo de 4 ingenieros.

----

# Hipótesis de diseño

## Punto de sensibilidad
- Transmisión de información de pago en el flujo  
  **Frontend → API Gateway → Payments → Payment Provider**

## Historia de arquitectura asociada
**Como** atacante interceptando comunicaciones  
**cuando** intento obtener datos de tarjeta durante la transmisión,  
**dado que** el sistema opera en condiciones normales con usuarios en redes públicas,  
**quiero** que los datos sensibles sean tokenizados y protegidos antes de transmitirse  
**para evitar** la exposición de información confidencial.

**Criterio de éxito:**  
- 0% de datos sensibles transmitidos en texto plano.

**Historia asociada:** [Enlace](https://uniandes8.atlassian.net/browse/SCRUM-241)

## Nivel de incertidumbre
- Moderado

## Estilos de arquitectura asociados
- **Microservicios**  
  - Favorece: Aislamiento de datos sensibles y reducción de superficie de exposición  
  - Desfavorece: Mayor complejidad operativa


# Tácticas de arquitectura aplicadas

## Tacticas de seguridad

| Táctica | Descripción |
|-------|------------|
| Tokenización en origen | Los datos de tarjeta se procesan en el frontend y nunca se transmiten sin ser transformados previamente en tokens. |
| Cifrado en tránsito (TLS) | Todos los conectores del experimento utilizan HTTPS para proteger la información durante la transmisión. |
| Firma del payload | El mensaje tokenizado se firma para asegurar que el contenido transmitido corresponde únicamente a la información esperada. |
| Timestamp del mensaje | Se adjunta un timestamp al payload para limitar la validez temporal de la información transmitida. |
| No propagación de datos sensibles | Los microservicios procesan exclusivamente tokens y metadatos no sensibles, evitando la exposición de información confidencial. |

----

## Listado de componentes

| Componente | Propósito y comportamiento esperado | Tecnología asociada |
|-----------|-------------------------------------|---------------------|
| Cliente Web | Es el componente que genera las peticiones de pago. Su comportamiento esperado en este experimento es **tokenizar los datos de tarjeta en origen**, firmar el payload y transmitir la información **sin datos sensibles en texto plano**. | React, TypeScript, SDK del proveedor de pago |
| API Gateway | Es el componente que recibe las peticiones entrantes del cliente web y las redirige al microservicio de pagos. Su comportamiento esperado es **propagar la solicitud de forma transparente**, garantizando la comunicación cifrada sin inspeccionar datos sensibles. | NGINX |
| Microservicio de Pagos | Es el componente encargado de procesar la solicitud de pago. Su comportamiento esperado en este experimento es **recibir únicamente tokens y metadatos**, sin exponer ni almacenar información sensible de tarjeta. | Python, FastAPI, SQLite |
----

## Conectores evaluados

| Conector | Comportamiento deseado en el experimento | Tecnología asociada |
|--------|-------------------------------------------|---------------------|
| Entre el cliente y el API Gateway | Recibe la petición del cliente con los datos de pago ya tokenizados, firmados y transmitidos sobre TLS, sin incluir información sensible en texto plano. | HTTPS, TCP/IP, NGINX, TypeScript, React, SDK del proveedor de pago |
| Entre el API Gateway y el microservicio de pagos | Envía la petición al microservicio correspondiente conteniendo únicamente tokens, firma y timestamp, todos transmitidos sobre TLS. | HTTPS, TCP/IP, FastAPI, Python |

----

## Tecnología asociada al experimento
- Lenguajes de programación: Python, TypeScript  
- Plataforma de despliegue: Local, Linux Containers, Docker  
- Base de datos: SQLite  
- Herramientas de análisis: Google Sheets  
- Librerías: httpx, SQLite, React  
- Frameworks de desarrollo: FastAPI

----

# Distribución de actividades por integrante (5h c/u)

| Integrante | Tareas a realizar | Esfuerzo estimado |
|----------|------------------|-------------------|
| Isaac Blanco | Diseño del flujo de seguridad (TLS + tokenización + firma + timestamp). Definición de criterios de éxito y métricas del experimento. Revisión final del diseño arquitectónico. | 5h |
| Nicolás Calero | Implementación de la tokenización usando el SDK del proveedor en el frontend. Envío del payload tokenizado con firma y timestamp. | 5h |
| José García | Configuración del API Gateway para asegurar HTTPS end-to-end. Verificación de la correcta propagación del payload sin datos sensibles. Pruebas básicas de conectividad y flujo. | 5h |
| Raúl López | Captura de tráfico en los conectores del experimento. Análisis del tráfico para validar la ausencia de texto plano. Consolidación de evidencias y resultados. | 5h |

