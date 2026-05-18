# Retrospectiva Sprint 3

## Que salio bien

Se completaron 31 historias por 48 story points planeados, el sprint más grande del proyecto. Se cerraron los flujos pendientes para una experiencia completa: check-in/check-out con código QR en móvil, notificaciones push (autorización, recepción y deep-link al detalle), correos por cambio de estado y pago rechazado, ranking inteligente de búsqueda, cancelación con validación de política y orquestación de creación de reserva tras confirmación de pago. Se completó el portal hotelero con configuración integral (tarifas base y por temporada, amenidades, galería, políticas, edición de información), historial de reservas con filtros avanzados, monitoreo de tasa de ocupación en tiempo real y marcado de check-in/check-out desde el portal. En autenticación se cerró el ciclo con login de hoteles/agencias, logout manual y RBAC efectivo por rol. Adelantamos gran parte del trabajo en las primeras semanas, lo que permitió dedicar la última semana a estabilización: pruebas E2E, hotfixes (PRs #168, #172), correcciones de traducciones (#169, #170) y ajustes de UX. Como no hubo cambios significativos en infraestructura, los despliegues fueron predecibles y sin incidentes. La cobertura por capa se mantuvo por encima del umbral del 70% (auth 78.7%, catalog 81.2%, booking 81.0%, payment 84.4%, notification 84.4%).

## Que no salio bien

Las pruebas E2E de móvil costaron bastante más de lo previsto por problemas con los emuladores de Android Studio en Linux: el flujo corría correctamente en dispositivo físico pero fallaba al ejecutarse en CI, y al no poder reproducir el entorno de CI con un emulador local el ciclo de feedback fue muy lento — había que iterar empujando commits a CI para validar cada ajuste. Esto consumió cerca de 4 horas solo en diagnosticar y estabilizar la corrida. Adicionalmente, el sprint cargó 48 pts (vs 32 del Sprint 2), y aunque se entregó completo, el volumen obligó a comprimir la estrategia de pruebas y los pulidos hacia el final, generando una cola de hotfixes pequeños en los últimos días.

## Mejoras para próximas iteraciones

- Estandarizar la ejecución de E2E móvil con un emulador Android headless (o un servicio de device farm) que reproduzca el entorno de CI localmente, para no depender ni del dispositivo físico ni de iteraciones ciegas contra el pipeline.
- Cachear/precalentar la imagen del emulador en CI para reducir el tiempo de feedback cuando un test falle.
- Reservar explícitamente capacidad para estabilización y hotfixes desde el inicio del sprint cuando el volumen sea alto, en lugar de descubrirla como consecuencia.
- Mantener la práctica de adelantar trabajo en las primeras semanas: dejar la última como ventana de estabilización funcionó bien y vale la pena consolidarla como norma del equipo.
