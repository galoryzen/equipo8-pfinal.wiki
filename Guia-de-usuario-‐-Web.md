# 1. Introducción

**TravelHub** es una plataforma digital diseñada para facilitar la búsqueda, reserva y gestión de hospedajes mediante una experiencia unificada entre viajeros y hoteles.

A través de TravelHub, los viajeros pueden realizar búsquedas personalizadas de hospedajes, consultar disponibilidad, revisar los detalles de cada propiedad y completar el proceso de reserva y pago. Además, los usuarios registrados pueden gestionar sus reservas activas y consultar el historial de viajes realizados.

Por otro lado, TravelHub ofrece una experiencia dedicada para los hoteles aliados. Desde su portal administrativo, los hoteles pueden gestionar sus propiedades, administrar reservas y visualizar métricas clave relacionadas con el rendimiento de su negocio. Los administradores del hotel pueden confirmar o rechazar reservas, definir políticas de hospedaje y establecer precios para sus habitaciones.

El presente documento tiene como objetivo servir como **guía de uso para los diferentes tipos de usuarios de la plataforma**, describiendo las funcionalidades disponibles y los principales flujos dentro de la aplicación.

---

# 2. Alcance y roles

La plataforma TravelHub contempla **dos interfaces principales**:

- **Plataforma web para viajeros**
- **Portal web para hoteles**

Dentro de estas interfaces existen distintos tipos de usuarios.

## Usuarios de la plataforma web (viajeros)

| Rol | Descripción |
|----|----|
| **Anónimo** | Usuarios que acceden a la plataforma sin tener una cuenta registrada. Pueden realizar búsquedas, explorar propiedades, visualizar sus detalles y consultar disponibilidad. |
| **Viajero** | Usuarios registrados dentro de la plataforma. Además de las funcionalidades disponibles para usuarios anónimos, pueden realizar reservas, efectuar pagos y consultar el historial de viajes realizados. |

## Usuarios del portal web para hoteles

En el **portal web para hoteles** existe un único rol:

| Rol | Descripción |
|----|----|
| **Administrador del hotel** | Usuario autorizado para gestionar las operaciones del hotel dentro de la plataforma. Tiene acceso a la administración de reservas, visualización de métricas, configuración de políticas y gestión de precios de las habitaciones. |

---

# 3. Funcionalidades disponibles por rol

| Funcionalidad | Aplicación Web - Viajero | Aplicación Web - Anónimo | Portal Web - Hotel |
|---|---|---|---|
| Inicio de sesión | ✅ | ✅ | ✅ |
| Registro de cuenta | ✅ | ✅ | ❌ |
| Visualizar detalles de propiedades | ✅ | ✅ | ❌ |
| Búsqueda de propiedades | ✅ | ✅ | ❌ |
| Gestión de reservas | ✅ | ❌ | ✅ |
| Pago de reservas | ✅ | ❌ | ❌ |
| Cancelación de reservas | ✅ | ❌ | ✅ |
| Notificaciones por correo | ✅ | ❌ | ❌ |
| Edición de información del hotel | ❌ | ❌ | ✅ |
| Dashboard de KPIs | ❌ | ❌ | ✅ |
| Confirmación de reservas | ❌ | ❌ | ✅ |
| Rechazo de reservas | ❌ | ❌ | ✅ |
| Edición de políticas de habitaciones | ❌ | ❌ | ✅ |
| Reportes y métricas | ❌ | ❌ | ✅ |

---

# 4. Cambio de idioma

Tanto el **portal web** como la **aplicación web para viajeros** incluyen una opción para cambiar el idioma de la interfaz.

Esta opción se encuentra disponible en la **parte superior de la barra de navegación**, permitiendo al usuario seleccionar el idioma en el que desea visualizar la plataforma.

<img width="800" src="https://github.com/user-attachments/assets/81c1e2c2-4d53-43c7-8704-01f84d9b024b" />

---

# Funcionalidades — Viajero

## Inicio de sesión

Para iniciar sesión en la plataforma:

1. El usuario accede a la página principal de la aplicación.
2. Ingresa su **correo electrónico** y **contraseña**.
3. Presiona el botón **Iniciar sesión**.

<img width="800" src="https://github.com/user-attachments/assets/4bb1ba54-fa5d-4566-8054-80fb23f8c8b6" />

---

## Cerrar sesión

Para cerrar sesión:

1. El usuario hace clic en su **perfil** ubicado en la barra de navegación.
2. Selecciona la opción **Cerrar sesión**.

<img width="800" src="https://github.com/user-attachments/assets/930856a1-f358-443c-b102-4e199daa96e4" />

---

## Registro de usuario

Para crear una cuenta en la plataforma:

1. El usuario accede a la página principal.
2. Hace clic en **Crear cuenta**.
3. Completa la información requerida en el formulario de registro.
4. Presiona el botón **Crear cuenta**.

<img width="800" src="https://github.com/user-attachments/assets/e408d8e4-ae74-45ab-9080-de9f409efae9" />

---

## Búsqueda de hospedajes

Para buscar propiedades disponibles:

1. El usuario selecciona:
   - Destino
   - Número de ocupantes
   - Fecha de llegada
   - Fecha de salida
2. Presiona el botón **Buscar**.

<img width="800" src="https://github.com/user-attachments/assets/d04451bc-e32e-4cb7-8075-8c1bcdb55c61" />

---

## Búsqueda mediante filtros

La plataforma permite refinar los resultados utilizando filtros.

1. El usuario realiza una búsqueda inicial.
2. Es redirigido a la pantalla de **resultados de búsqueda**.
3. Desde la barra superior o lateral puede aplicar filtros como:
   - Precio
   - Disponibilidad
   - Tipo de propiedad
   - Calificación

<img width="800" src="https://github.com/user-attachments/assets/8b12849d-6597-4ab3-a180-ae110907323d" />

---

## Detalles de una propiedad

Para visualizar los detalles de una propiedad:

1. El usuario selecciona la propiedad de interés en los resultados de búsqueda.
2. Dentro de la página podrá consultar información como:

- Descripción del hospedaje
- Imágenes destacadas
- Reseñas de otros viajeros
- Precio por noche
- Habitaciones disponibles

<img width="800" src="https://github.com/user-attachments/assets/05c8411f-423c-4f31-9cd9-f18443af09e5" />

---

## Pago de una reserva

Para realizar el pago de una reserva:

1. El usuario selecciona una habitación disponible dentro de la propiedad.
2. Es redirigido a la sección de **pago**, donde puede seleccionar su método de pago.
3. Después de completar el pago, la plataforma mostrará una pantalla indicando que la reserva está **en proceso de confirmación**.
4. Una vez el hotel confirme la reserva, el usuario podrá visualizar su estado actualizado.

<img width="800" src="https://github.com/user-attachments/assets/17a70f60-01b4-4e43-91c3-649192537954" />

<img width="800" src="https://github.com/user-attachments/assets/a07e6429-f02a-40b9-bd38-3c709edde61d" />

<img width="800" src="https://github.com/user-attachments/assets/1f9c2902-9501-4844-93ac-f3b5f88fefe9" />

---

## Confirmación de reserva

Para verificar el estado de una reserva:

1. El usuario accede a la sección **Mis viajes**.
2. Selecciona la reserva que desea consultar.
3. En la vista de detalle podrá ver el **estado actual de la reserva**.

<img width="800" src="https://github.com/user-attachments/assets/dc573e71-4cb4-4abf-b7ec-df75d50ebe27" />

---

## Visualización de reservas

Para consultar el historial de reservas:

1. El usuario accede a la sección **Mis viajes**.
2. Puede alternar entre:
   - **Próximas reservas**
   - **Reservas pasadas**

<img width="800" src="https://github.com/user-attachments/assets/ee25daba-16b9-4773-a635-097ba5a268a9" />

<img width="800" src="https://github.com/user-attachments/assets/e44539ae-7bd7-4ada-b627-78609db6539c" />

---

# Funcionalidades — Hotelero

La sección para **Hoteles** permite a los administradores gestionar todos los aspectos operativos de sus propiedades dentro de la plataforma TravelHub. Desde este portal se pueden administrar reservas, habitaciones, configuraciones del hotel, notificaciones y reportes financieros.

---

# Inicio de sesión — Portal de Hoteles

Para acceder al portal administrativo:

1. El administrador accede a la página de inicio de sesión del portal.
2. Ingresa su **correo electrónico** y **contraseña**.
3. Presiona el botón **Continue** para iniciar sesión.

<img width="800" src="https://github.com/user-attachments/assets/f13d99d8-5d4e-4eb4-8cef-e8f6be6357c1" />

---

# Dashboard de administración

El **Dashboard** proporciona una visión general del estado actual del hotel y sus métricas principales.

Desde esta vista el administrador puede visualizar información clave como:

- Total de reservas realizadas
- Cancelaciones activas
- Habitaciones disponibles
- Ingresos generados

También se incluyen:

- Tendencias de reservas
- Actividad reciente del sistema
- Próximos check-ins programados

Esta sección permite al administrador tener un **resumen rápido del rendimiento operativo del hotel**.

<img width="800" src="https://github.com/user-attachments/assets/4ebe1b25-f042-47f0-938a-cca1df71ac0b" />

---

# Gestión de reservas

La sección **Bookings** permite a los hoteles administrar todas las reservas realizadas por los viajeros.

Desde esta interfaz el administrador puede:

- Visualizar todas las reservas registradas
- Filtrar reservas por estado:
  - Confirmadas
  - Pendientes
  - Canceladas
  - Check-ins del día
  - Check-outs del día
- Consultar detalles del huésped
- Revisar fechas de entrada y salida
- Ver el valor total de la reserva

Adicionalmente, se puede acceder al **detalle de cada reserva** para revisar información completa del huésped y la habitación reservada.

<img width="800" src="https://github.com/user-attachments/assets/5fbec04d-1cec-4b8c-a50c-82cebdffec77" />

---

# Gestión de hoteles

La sección **My Hotels** permite a los administradores visualizar todas las propiedades registradas en la plataforma.

Dentro de esta vista el usuario puede:

- Consultar la lista de hoteles registrados
- Visualizar su ubicación
- Revisar el estado del hotel
- Ver el inventario de habitaciones disponibles
- Acceder a la gestión detallada de cada propiedad

Cada hotel cuenta con un botón **Manage Rooms**, desde donde se puede administrar el inventario de habitaciones.

<img width="800" src="MY_HOTELS_IMAGE_URL" />

---

# Gestión de habitaciones

Dentro de cada propiedad, el administrador puede gestionar las habitaciones disponibles.

En esta sección se pueden realizar las siguientes acciones:

- Visualizar todas las habitaciones del hotel
- Identificar su tipo (Suite, Deluxe, etc.)
- Consultar el estado de cada habitación:
  - Disponible
  - Ocupada
- Administrar habitaciones existentes
- Crear nuevas habitaciones

Cada tarjeta de habitación incluye información como número de habitación, tipo y estado de disponibilidad.

<img width="800" src="ROOM_MANAGEMENT_IMAGE_URL" />

---

# Configuración de habitaciones

El administrador puede configurar las propiedades específicas de cada tipo de habitación.

Entre las configuraciones disponibles se incluyen:

### Periodo de disponibilidad
Permite establecer el rango de fechas en el que la habitación estará disponible para reservas.

### Precios y ofertas
Se pueden aplicar descuentos porcentuales sobre la tarifa base de la habitación durante determinados periodos.

### Políticas de cancelación
El administrador puede definir el tipo de política aplicable a la habitación:

- **Totalmente reembolsable**  
  El huésped recibe el reembolso completo si cancela antes de la fecha establecida.

- **Parcialmente reembolsable**  
  Se devuelve un porcentaje específico del valor de la reserva.

- **No reembolsable**  
  No se realiza devolución del pago independientemente de la fecha de cancelación.

También se puede definir:

- Porcentaje de reembolso
- Fecha límite para aplicar la política

<img width="800" src="https://github.com/user-attachments/assets/3cfac5eb-6de2-4edf-b761-619277741106" />

---

# Edición del perfil del hotel

Los administradores pueden editar la información pública de su hotel dentro de la plataforma.

Las configuraciones disponibles incluyen:

### Descripción del hotel
Permite agregar una descripción detallada de la propiedad para atraer a potenciales huéspedes.

### Servicios y amenidades
Se pueden seleccionar las amenidades disponibles en el hotel, por ejemplo:

- WiFi gratuito
- Restaurante
- Bar
- Estacionamiento
- Piscina
- Spa
- Gimnasio

### Políticas del hotel
Permite definir reglas importantes para los huéspedes, como:

- Horarios de check-in y check-out
- Normas de la propiedad
- Políticas adicionales

### Galería de imágenes
Los administradores pueden:

- Subir nuevas imágenes
- Seleccionar una imagen principal
- Administrar la galería visual del hotel

<img width="800" src="https://github.com/user-attachments/assets/bd53ba58-560a-4b03-ac35-93826e273832" />

---

# Notificaciones de reservas

La sección **Notifications** permite al administrador visualizar solicitudes de reserva que requieren atención.

Desde esta vista se puede:

- Revisar nuevas solicitudes de reserva
- Consultar detalles de la estancia
- Ver información del huésped
- Visualizar el valor total de la reserva

El administrador puede tomar dos acciones:

- **Accept Request** — Confirmar la reserva
- **Decline** — Rechazar la solicitud

Esto permite una gestión rápida de solicitudes pendientes.

<img width="1280" height="1024" alt="Container" src="https://github.com/user-attachments/assets/65947d25-f729-4dd3-a0d3-631d4d85ebad" />

---

# Reportes financieros

La sección **Reports** permite analizar el desempeño financiero del hotel.

El administrador puede generar reportes seleccionando:

- El hotel
- El rango de fechas a analizar

Entre las métricas disponibles se encuentran:

- **Ingresos totales**
- **Tarifa promedio diaria (ADR)**
- **Tasa de ocupación**

También se incluyen visualizaciones como:

- Tendencias de ingresos
- Ingresos por tipo de habitación
- Total de unidades vendidas

Estos reportes permiten al administrador evaluar el rendimiento del negocio y tomar decisiones estratégicas.

<img width="800" src="https://github.com/user-attachments/assets/3b7e8b02-4f3e-4993-8a30-7369e636343e" />
