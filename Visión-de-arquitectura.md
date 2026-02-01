## Restricciones de Negocio y Tecnología

* El equipo de desarrollo contará con un máximo de cuatro personas.

* Se dispone de un período máximo de 16 semanas para la implementación de un MVP (8 semanas para arquitectura y 8 para desarrollo).

* El estilo arquitectónico debe basarse en microservicios.

* La arquitectura debe ser multirregión.

* La arquitectura debe ser agnóstica al proveedor de nube.

* Se deben priorizar tecnologías open source para minimizar los costos de licenciamiento.

* El sistema legado debe continuar operando durante la transformación, lo que implica una migración gradual y la necesidad de integraciones temporales.

* La arquitectura debe cumplir con PCI-DSS, GDPR y normativas locales, lo que restringe las opciones de diseño en almacenamiento, logging y manejo de datos sensibles.

## Riesgos

* Existencia de documentación incompleta o desactualizada del sistema actual, lo que puede dificultar la comprensión de la lógica de negocio.

* Alta complejidad asociada a la migración gradual y a la operación simultánea de ambos sistemas (dual run).

* Sobrecarga técnica para un equipo reducido al abordar una arquitectura distribuida, multirregión y con altos requisitos de seguridad.

* Riesgo de sobreingeniería del MVP al diseñar desde el inicio para escenarios de alta escalabilidad y disponibilidad.

* Dependencia de múltiples proveedores externos (PMS y pasarelas de pago), lo que introduce riesgos de integración y disponibilidad.

* Riesgos de seguridad y de cumplimiento regulatorio asociados a la tokenización de datos y a la correcta implementación de GDPR, con potencial impacto legal elevado.

* Resistencia al cambio organizacional frente a nuevos procesos, tecnologías y formas de operación.

* Subestimación del esfuerzo requerido para implementar pruebas automatizadas, monitoreo y observabilidad en una arquitectura de microservicios.

## Esfuerzo estimado

* Fase de Arquitectura (8 semanas, 4 personas): 32 persona-semanas, dedicadas a la definición de la arquitectura de microservicios, elaboración de modelos (contexto, dominio, componentes y despliegue), decisiones arquitectónicas (ADRs), definición de contratos de APIs, diseño de seguridad (PCI-DSS, GDPR) y definición de la estrategia de despliegue multirregión y cloud-agnostic.

* Fase de Desarrollo (8 semanas, 4 personas): 32 persona-semanas, dedicadas a la implementación de un MVP funcional, incluyendo búsqueda, reservas, pagos desacoplados, integración básica con PMS, autenticación, CI/CD, observabilidad mínima y despliegue multirregión.

Esfuerzo total estimado: **64 persona-semanas.**

## Modelo de Contexto

<img width="690" height="404" alt="diagramaContexto" src="https://github.com/user-attachments/assets/61943c82-0a03-45ea-af39-189b5784b080" />

## Modelo de Dominio

<img width="1321" height="1245" alt="PF_Dominio drawio" src="https://github.com/user-attachments/assets/b03280ff-0c42-4466-8e5a-0fd7ebabc9eb" />

[Link Modelo](https://drive.google.com/file/d/1Mcm8qDw753TlSMXpft1vnB7UzKNtw5kT/view?usp=sharing)

## Modelo de Componentes

<img width="1621" height="650" alt="PF_Componentes drawio" src="https://github.com/user-attachments/assets/e1fc5a08-fd0f-4ae5-8ff0-7d749115e5ca" />

[Link Modelo](https://drive.google.com/file/d/1Ktgasy9n2d9UUiFUQFaBnvVEWnEsFmlS/view?usp=sharing)

## Modelo de Despliegue

<img width="1000" height="1000" alt="PF_Despliegue drawio" src="https://github.com/user-attachments/assets/abcfaa4f-e10c-44c7-983c-01fb1d054e0f" />

[Link Modelo](https://drive.google.com/file/d/1q8Atb7C1niDj3hWyCdWnKsKfU-6FeIr5/view?usp=sharing)

