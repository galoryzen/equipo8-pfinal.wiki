# Manual de Usuario — TravelHub

---

# Índice

1. [Introducción](#1-introducción)  
2. [Alcance y roles](#2-alcance-y-roles)  
3. [Funcionalidades disponibles por rol](#3-funcionalidades-disponibles-por-rol)  
4. [Cambio de idioma](#4-cambio-de-idioma)  

## Plataforma Web — Viajero
6. [Autenticación](#autenticación)  
7. [Búsqueda y exploración](#búsqueda-y-exploración)  
8. [Filtros y resultados](#filtros-y-resultados)  
9. [Detalles de propiedad](#detalles-de-propiedad)  
10. [Pago y reserva](#pago-y-reserva)  
11. [Gestión de viajes](#gestión-de-viajes)

## Portal Web — Hotel  
12. [Autenticación (Hotel)](#autenticación-hotel)  
13. [Dashboard](#dashboard)  
14. [Gestión de reservas](#gestión-de-reservas)  
15. [Notificaciones](#notificaciones)  
16. [Mis hoteles](#mis-hoteles)  
17. [Gestión de habitaciones](#gestión-de-habitaciones)  
18. [Tarifa base y ajustes estacionales](#tarifa-base-y-ajustes-estacionales)  
19. [Crear promociones](#crear-promociones)  
20. [Precios y ofertas](#precios-y-ofertas)  
21. [Política de cancelación](#política-de-cancelación)  
22. [Editar perfil del hotel](#editar-perfil-del-hotel)  
23. [Ocupación](#ocupación)  
24. [Reportes](#reportes)

---

# 1. Introducción

**TravelHub** es una plataforma digital diseñada para facilitar la búsqueda, reserva y gestión de hospedajes mediante una experiencia integrada entre viajeros y hoteles.

A través de TravelHub, los viajeros pueden realizar búsquedas personalizadas de hospedajes, consultar disponibilidad en tiempo real, revisar los detalles de cada propiedad y completar el proceso de reserva y pago de forma segura. Además, los usuarios registrados pueden gestionar sus reservas activas y consultar el historial de viajes realizados.

Por otro lado, TravelHub ofrece una experiencia dedicada para los hoteles aliados. Desde su portal administrativo, los hoteles pueden gestionar sus propiedades, administrar reservas y visualizar métricas clave relacionadas con el rendimiento de su negocio. Los administradores del hotel pueden confirmar o rechazar reservas, definir políticas de hospedaje y establecer precios para sus habitaciones.

Este documento tiene como objetivo servir como **guía de uso para los diferentes tipos de usuarios de la plataforma**, describiendo las funcionalidades disponibles y los principales flujos dentro de la aplicación.

---

# 2. Alcance y roles

Dos interfaces: **Plataforma Web (Viajero)** y **Portal Web (Hotel/Agencia/Admin)**.

## Usuarios — Plataforma Web

| Rol | Acceso |
|----|----|
| **Anónimo** | Búsqueda, exploración, detalles de propiedad. |
| **Viajero** | Todo de anónimo + reservas, pagos, gestión de viajes, cancelaciones. |

## Usuarios — Portal Web

| Rol | Acceso |
|----|----|
| **Socio Hotelero** | Reservas, habitaciones, tarifas, políticas, perfil, reportes, ocupación, notificaciones del hotel. |
| **Socio de Agencia** | Visualización limitada de reservas y métricas (sin acceso a gestión directa). |
| **Super Admin** | Control total: todos los hoteles, usuarios, configuración, reportes globales. |

---

# 3. Funcionalidades disponibles por rol

| Funcionalidad | Viajero | Anónimo | Hotel | Agencia | Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| **Autenticación** | | | | | |
| Iniciar sesión | ✅ | ✅ | ✅ | ✅ | ✅ |
| Registrar cuenta | ✅ | ✅ | — | — | — |
| **Búsqueda y exploración** | | | | | |
| Explorar propiedades | ✅ | ✅ | — | — | — |
| Buscar por destino, fechas, huéspedes | ✅ | ✅ | — | — | — |
| Filtrar por precio, amenidades, calificación | ✅ | ✅ | — | — | — |
| Ver detalles de propiedad | ✅ | ✅ | — | — | — |
| **Reservas** | | | | | |
| Realizar reserva | ✅ | — | — | — | — |
| Pagar reserva | ✅ | — | — | — | — |
| Cancelar reserva | ✅ | — | ✅ | — | — |
| Ver estado de reserva | ✅ | — | — | — | — |
| Gestionar viajes (próximos/pasados) | ✅ | — | — | — | — |
| **Hotel — Reservas** | | | | | |
| Ver todas las reservas | — | — | ✅ | ✅ (lectura) | ✅ |
| Filtrar por estado | — | — | ✅ | ✅ | ✅ |
| Confirmar reserva | — | — | ✅ | — | ✅ |
| Rechazar reserva | — | — | ✅ | — | ✅ |
| Registrar check-in/check-out | — | — | ✅ | — | ✅ |
| **Hotel — Habitaciones** | | | | | |
| Gestionar habitaciones | — | — | ✅ | — | ✅ |
| Configurar disponibilidad | — | — | ✅ | — | ✅ |
| Establecer tarifas base | — | — | ✅ | — | ✅ |
| Crear promociones | — | — | ✅ | — | ✅ |
| Ajustes estacionales | — | — | ✅ | — | ✅ |
| **Hotel — Políticas** | | | | | |
| Definir política de cancelación | — | — | ✅ | — | ✅ |
| Configurar check-in/check-out | — | — | ✅ | — | ✅ |
| **Hotel — Perfil** | | | | | |
| Editar descripción | — | — | ✅ | — | ✅ |
| Gestionar amenidades | — | — | ✅ | — | ✅ |
| Cargar galería de imágenes | — | — | ✅ | — | ✅ |
| **Hotel — Métricas** | | | | | |
| Dashboard de KPIs | — | — | ✅ | ✅ (lectura) | ✅ |
| Ocupación diaria | — | — | ✅ | ✅ (lectura) | ✅ |
| Reportes de ingresos | — | — | ✅ | ✅ (lectura) | ✅ |
| Notificaciones de reservas | — | — | ✅ | — | ✅ |
| **Admin — Gestión global** | | | | | |
| Ver/gestionar todos los hoteles | — | — | — | — | ✅ |
| Ver/gestionar usuarios | — | — | — | — | ✅ |
| Configuración global | — | — | — | — | ✅ |
| Reportes globales | — | — | — | — | ✅ |

---

# 4. Cambio de idioma

Disponible en barra de navegación. Selector: **"IDIOMA"**.

<img width="1623" height="847" alt="image" src="https://github.com/user-attachments/assets/65f85172-8160-41d2-acc6-bce04ddce73f" />

---

# 5. Cambio de divisa

Disponible en barra de navegación. Selector: **"MONEDA"**.

Muestra: **"Precios en [Currency]"** (ej. USD, COP, etc.).

Cambia moneda para todos precios mostrados (búsqueda, detalle propiedad, pago).

<img width="1663" height="857" alt="image" src="https://github.com/user-attachments/assets/400560c6-eb31-4b3d-b841-d2ed71252589" />

---

# Autenticación

## Iniciar sesión

Accede a la plataforma con credenciales registradas. Disponible para viajeros, hoteles, agencias y admin.

**Pasos:**
1. Accede a página principal de login
2. Ingresa **Correo electrónico**
3. Ingresa **Contraseña**
4. Haz clic en **"Iniciar sesión"**
5. Sistema valida credenciales y redirige a dashboard (según rol)

<img width="580" height="732" alt="image" src="https://github.com/user-attachments/assets/23aed4c8-4fca-4ab4-a1cd-059b65ab41bd" />

---

## Registrar cuenta

Crea nueva cuenta de viajero para acceder funcionalidades de reserva y pago.

**Pasos:**
1. En página login, haz clic en **"Crear cuenta"**
2. Completa formulario con:
   - Nombre
   - Apellido
   - Correo electrónico
   - Contraseña
3. Haz clic en **"Crear cuenta"**
4. Sistema valida datos y crea cuenta
5. Auto-redirige a login o dashboard

<img width="407" height="850" alt="image" src="https://github.com/user-attachments/assets/54f76d77-df81-4a14-8e88-fa2cff4b2018" />

---

## Cerrar sesión

Cierra sesión activa y vuelve a estado anónimo.

**Pasos:**
1. Haz clic en menú **Perfil** (barra navegación superior)
2. Selecciona **"Cerrar sesión"**
3. Sistema cierra sesión y redirige a homepage

<img width="1648" height="448" alt="image" src="https://github.com/user-attachments/assets/5eccb5e5-8049-4f18-b772-34b3407feb0d" />

---

# Búsqueda y exploración

## Buscar propiedades

Busca propiedades disponibles en destino, fechas y cantidad de huéspedes específicos.

**Pasos:**
1. En página principal, completa formulario búsqueda:
   - **¿Dónde?**: Haz clic y busca destino (mín. 2 caracteres)
   - **¿Cuándo?**: Selecciona fecha **Entrada** y **Salida**
   - **¿Quiénes?**: Especifica cantidad de **Huéspedes** (mín. 1)
2. Haz clic en botón **"Buscar"**
3. Sistema busca disponibilidad y muestra resultados

<img width="1568" height="455" alt="image" src="https://github.com/user-attachments/assets/85f18b7a-199e-49f9-969c-75fd10e01331" />

---

## Resultados de búsqueda

Muestra lista de propiedades que coinciden con búsqueda. Permite ordenar y refinar resultados.

**Pasos:**
1. Visualiza propiedades encontradas con imagen, nombre, precio/noche, calificación
2. Ordena resultados:
   - **Recomendado** (por relevancia)
   - **Precio** (menor a mayor)
   - **Calificación** (puntuación huéspedes)
3. Selecciona propiedad para ver detalles completos
4. O continúa aplicando filtros para refinar

<img width="1887" height="862" alt="image" src="https://github.com/user-attachments/assets/45939dca-2546-42c7-bdb3-8ffa832ed1e0" />

---

# Filtros y resultados

Refina resultados búsqueda usando filtros específicos. Reduce opciones según preferencias.

**Pasos:**
1. En página resultados, localiza panel de filtros (lado izquierdo o superior)
2. Aplica filtros según necesidad:

   **Rango de precio:**
   - Define **Mín.** (mínimo)
   - Define **Máx.** (máximo)
   - Precios por noche antes de impuestos/cargos

   **Amenidades:**
   - Selecciona checkboxes (puedes marcar múltiples):
     - WiFi
     - Cocina
     - Piscina
     - Aire acondicionado
     - Desayuno
     - Parqueadero

   **Calificación:**
   - Filtra por puntuación mínima de reseñas

3. Sistema actualiza resultados automáticamente (o haz clic en **"Aplicar filtros"**)
4. Para limpiar filtros, haz clic en **"Limpiar filtros"**

<img width="1881" height="684" alt="image" src="https://github.com/user-attachments/assets/5f76c602-123e-4cc3-88a4-c1bc7bcc8b12" />

---

# Detalles de propiedad

Visualiza información completa de propiedad antes de realizar reserva.

**Pasos:**
1. Desde resultados búsqueda, haz clic en propiedad de interés
2. En página detalles, visualiza:

   - **Descripción completa** de propiedad
   - **Galería de imágenes** (fotos destacadas)
   - **Amenidades populares**:
     - Desayuno incluido
     - Cancelación gratuita
     - Servicios adicionales
   - **Ubicación** (mapa, dirección)
   - **Reseñas de huéspedes**:
     - Cantidad de reseñas
     - Calificación promedio (ej. 4.5/5)
   - **Habitaciones disponibles**:
     - Tipo de habitación
     - Tarifa por noche
     - Capacidad (huéspedes)

3. Para proceder con reserva:
   - Si **no estás logueado**: Haz clic en **"Selecciona una habitación para continuar"**
   - Si **estás logueado**: Haz clic en **"Seleccionar habitación"** directamente

4. Sistema redirige a página de pago/revisión reserva

<img width="762" height="739" alt="image" src="https://github.com/user-attachments/assets/837e2d2a-15ba-47b6-ad14-74d9604db90b" />

---

# Pago y reserva

Completa proceso de reserva y pago de forma segura. Incluye validación de datos huésped y selección método de pago.

**Pasos:**
1. **Selecciona habitación** desde detalles propiedad
   - Revisa tarifa por noche y disponibilidad
   - Haz clic en **"Reservar"** o **"Seleccionar habitación"**

2. **Ingresa datos del huésped** (página pago):
   - **Nombre** (huésped principal)
   - **Apellido**
   - **Correo electrónico** (se enviará confirmación)
   - **Número de teléfono**
   - Opcionalmente, agrega huéspedes adicionales con **"Agregar huésped"**

3. **Revisa detalles de precio**:
   - Precio base por noche(s)
   - **Impuestos y cargos** (12%)
   - **Cargo por servicio**
   - **Total** en divisa seleccionada

4. **Revisa política de cancelación**:
   - Tipo: Cancelación gratuita / Reembolso parcial / No reembolsable
   - Límite horario: Hasta qué hora se puede cancelar sin penalidad

5. **Selecciona método de pago**:
   - **Tarjeta de crédito o débito**: Ingresa número, fecha vencimiento, CVV, nombre en tarjeta
   - **PayPal**: Serás redirigido a PayPal para completar pago

6. Haz clic en **"Pagar $X"** (X = monto total)

7. **Confirmación de pago**:
   - Pantalla procesamiento con validaciones seguridad
   - Reserva cambia a estado: **Pendiente de confirmación** (awaiting hotel approval)
   - Se envía correo de confirmación a email ingresado

**Estados de reserva:**
- **En carrito** (15 min timeout): Temporal, sin pago confirmado
- **Pendiente de confirmación**: Pago capturado, aguardando aprobación hotel
- **Confirmada**: Hotel aprobó reserva
- **Cancelada**: Viajero o hotel canceló

<img width="1160" height="828" alt="image" src="https://github.com/user-attachments/assets/982ffe30-de2b-4ad1-92c5-9be38ed01cac" />

<img width="1051" height="856" alt="image" src="https://github.com/user-attachments/assets/87df72df-fb20-46cd-aa17-78575eca526b" />

<img width="982" height="481" alt="image" src="https://github.com/user-attachments/assets/e9ca0b7d-b6ac-43e4-8368-36759246dc60" />

---

# Gestión de viajes

Visualiza, administra y cancela todas tus reservas en una sección centralizada.

**Pasos para acceder:**
1. Haz clic en **"Mis viajes"** (barra navegación)
2. Visualiza tabs principales:
   - **Próximos**: Reservas con fecha futura
   - **Pasados**: Reservas completadas
   - **En carrito**: Reservas temporales sin pago confirmado

**Información cada reserva:**
- Hotel y tipo de habitación
- Fechas: Check-in / Check-out
- Número de noches
- Cantidad de huéspedes
- **Estado**: 
  - Confirmada (aprobada por hotel)
  - Pendiente de confirmación (aguardando aprobación)
  - Cancelada (cancelada por viajero o hotel)
  - Check-in realizado
- **Monto total** reserva
- Desglose de costos:
  - Subtotal
  - Impuestos
  - Cargo por servicio
  - Total

**Acciones disponibles:**

**Ver detalles:**
1. Haz clic en **"Ver detalles"** en reserva
2. Visualiza:
   - Información completa propiedad
   - Desglose completo de costos
   - Horario check-in/out exacto
   - Política de cancelación aplicada
   - Historial de cambios reserva

**Cancelar reserva (si aplica):**
1. Haz clic en **"Cancelar reserva"** (solo si estado permite)
2. Sistema muestra:
   - Tipo de política aplicada
   - Límite horario de cancelación
   - Monto reembolso estimado
   - Advertencia: "No se puede deshacer"
3. Haz clic en **"Confirmar cancelación"**
4. Reserva cambia a estado **Cancelada**
5. Si aplica reembolso, sistema emite **"Reembolso emitido"** con monto y fecha

**Si cancelación no permitida:**
- Mensaje: **"Esta reserva no puede ser cancelada"**
- Consulta política de cancelación para más detalles

**Sin reservas:**
- Opción: **"Buscar hoteles"** o **"Encontrar un hotel"** para realizar nueva búsqueda

<img width="1368" height="862" alt="image" src="https://github.com/user-attachments/assets/c595aeec-5ffa-48b5-a6ee-d5f72f03fbe3" />

<img width="1050" height="782" alt="image" src="https://github.com/user-attachments/assets/0a50df69-1639-4439-96f5-2100ca834186" />

<img width="1067" height="797" alt="image" src="https://github.com/user-attachments/assets/df30ba5c-ecd8-4a4d-a853-845f3e81354f" />

---

# Autenticación (Hotel)

Accede al portal administrativo de hotel con credenciales de administrador.

**Pasos:**
1. Accede a portal hotel (URL separada del portal viajero)
2. Ingresa **Correo electrónico** (cuenta administrador)
3. Ingresa **Contraseña**
4. Haz clic en **"Iniciar sesión"**
5. Sistema valida credenciales y redirige a dashboard hotel

<img width="497" height="598" alt="image" src="https://github.com/user-attachments/assets/3909ae54-4a93-4f6b-ae86-818444f416b6" />

<img width="1889" height="841" alt="image" src="https://github.com/user-attachments/assets/00a5915a-7c9c-49b3-9659-f60408a275ae" />

---

# Dashboard

Visualiza resumen ejecutivo del desempeño hotel con KPIs principales y tendencias en tiempo real.

**Pasos para acceder:**
1. Después login, sistema redirige automáticamente a **Dashboard**
2. O haz clic en **"Dashboard"** en navegación

**KPIs principales (tarjetas superiores):**
- **Reservas totales**: Número total de reservas (mes actual)
- **Ingresos**: Monto ingresos generados (mes actual)
- **Tasa de ocupación**: Porcentaje de habitaciones ocupadas
- **Calificación promedio**: Puntuación promedio de reseñas

**Secciones disponibles:**

**Tendencias de reservas:**
- Gráfico línea/área mostrando:
  - Ingresos vs. tiempo (día/semana/mes)
  - Ocupación vs. tiempo
- Permite análisis tendencias

**Actividad reciente:**
- Listado de eventos recientes:
  - Reservas confirmadas
  - Reservas rechazadas
  - Cancelaciones
  - Reseñas nuevas
- Últimas 10-15 actividades

**Próximos check-ins:**
- Listado huéspedes con check-in próximas horas
- Información: Nombre, habitación, hora llegada

**Filtros personalizables:**
- **Rango de fechas**: Personaliza período análisis
- **Hotel**: Si tienes múltiples propiedades, selecciona cuál visualizar

<img width="1889" height="841" alt="image" src="https://github.com/user-attachments/assets/64c6a137-4021-4adc-92c7-4b47c21ba270" />

---

# Gestión de reservas

Administra todas reservas de huéspedes. Confirma, rechaza, registra check-in/out y cancela reservas desde interfaz centralizada.

**Pasos para acceder:**
1. En navegación, haz clic en **"Reservas"** o **"Gestión de reservas"**
2. Sistema muestra tabla con todas reservas

**Filtrar reservas por tab:**
Selecciona tab según necesidad:
- **Todas las reservas**: Listado completo
- **Check-ins hoy**: Reservas con check-in hoy
- **Check-outs hoy**: Reservas con check-out hoy
- **Pendientes**: Pendientes de confirmación por tu parte
- **Canceladas**: Reservas canceladas

**Información cada reserva en tabla:**
- **Reserva**: Referencia/ID + Email huésped
- **Habitación/Propiedad**: Tipo habitación y propiedad
- **Check-in / Check-out**: Fechas entrada/salida
- **Estado**: Confirmada / Pendiente de confirmación / Cancelada / Check-in realizado / Check-out realizado
- **Monto**: Tarifa total reserva
- **Acciones**: Menú con opciones

**Acciones disponibles por reserva:**

**Registrar check-in:**
1. Haz clic en **"Registrar check-in"** (para reserva pendiente de check-in)
2. Sistema abre dialog
3. Ingresa **Hora real de llegada** (hora/minuto)
4. Haz clic en **"Confirmar check-in"**
5. Estado cambia a **"Check-in realizado"**
6. Mensaje: **"Check-in registrado correctamente"**

**Registrar check-out:**
1. Haz clic en **"Registrar check-out"** (solo si check-in ya registrado y fecha es hoy/anterior)
2. Sistema abre dialog
3. Ingresa **Hora real de salida**
4. Haz clic en **"Confirmar check-out"**
5. Estado cambia a **"Check-out realizado"**

**Editar detalles:**
1. Haz clic en **"Editar detalles"**
2. Puedes agregar **Notas internas** (solo visible para staff)
3. Haz clic en **"Guardar"**

**Cancelar reserva:**
1. Haz clic en **"Cancelar reserva"**
2. Sistema aplica política de cancelación automáticamente
3. Calcula reembolso según política
4. Mensaje: **"Reserva cancelada correctamente"**
5. Se emite reembolso a viajero si aplica

**Historial y export:**
1. Haz clic en pestaña **"Historial"** o ícono export
2. Opciones de búsqueda:
   - **Búsqueda**: Por huésped, email o referencia
3. Filtros:
   - **Estado**: Filtrar por estado (Confirmada, Cancelada, etc.)
   - **Fechas estancia**: Rango de fechas
   - **Tipo habitación**: Filtrar por tipo
4. Haz clic en **"Limpiar filtros"** para remover todos
5. Haz clic en **"Exportar CSV"** para descargar datos

<img width="1881" height="857" alt="image" src="https://github.com/user-attachments/assets/c3618d95-468f-4c38-8b5c-6d7c4cea65ea" />

---

# Notificaciones

Visualiza y gestiona solicitudes de reserva pendientes de confirmación o rechazo. Centro centralizado de nuevas solicitudes.

**Pasos para acceder:**
1. En navegación, haz clic en **"Notificaciones"**
2. Sistema muestra lista de **Solicitudes pendientes**

**Información cada solicitud:**
- **Reserva**: Referencia ID
- **Huésped**: Nombre, email, teléfono
- **Estancia**: 
  - Fechas: Check-in / Check-out
  - Duración (noches)
  - Cantidad de huéspedes
- **Habitación**: Tipo de habitación
- **Tarifa**: Monto total de la reserva

**Acciones:**

**Confirmar reserva:**
1. Haz clic en **"Confirmar reserva"**
2. Dialog abre permitiendo agregar **Notas internas** (opcional)
   - Instrucciones para staff, comentarios especiales, etc.
3. Haz clic en **"Confirmar"**
4. Mensaje: **"Reserva confirmada correctamente"**
5. Notificación enviada a viajero con confirmación

**Rechazar reserva:**
1. Haz clic en **"Rechazar"**
2. Sistema te puede pedir motivo (opcional)
3. Mensaje: **"Reserva rechazada correctamente"**
4. Viajero recibe reembolso automático (si pagó)

**Paginación:**
- Si hay múltiples solicitudes, usa controles paginación
- Muestra: "Mostrando X–Y de Z solicitudes pendientes"

<img width="1897" height="854" alt="image" src="https://github.com/user-attachments/assets/8818284f-ee3a-4416-b3e4-d778a47a78a7" />

---

# Mis hoteles

Visualiza todas tus propiedades registradas. Acceso centralizado a gestión de cada hotel.

**Pasos para acceder:**
1. En navegación, haz clic en **"Mis Hoteles"**
2. Sistema muestra tabla con todas tus propiedades

**Información cada hotel en tabla:**
- **Detalles del hotel**: Nombre, ID
- **Ubicación**: Dirección, ciudad
- **Inventario**: Número de habitaciones registradas (ej. "12 Habitaciones")
- **Estado**: Activo / En revisión / Pendiente
- **Acciones**: Botón **"Gestionar habitaciones"**

**Búsqueda y filtros:**
1. Usa campo búsqueda para filtrar por:
   - Nombre del hotel
   - Ubicación/Ciudad
2. Resultados se actualizan en tiempo real

**Gestionar hotel:**
1. Haz clic en **"Gestionar habitaciones"** de hotel específico
2. Accedes a panel de gestión de habitaciones de esa propiedad

<img width="1886" height="797" alt="image" src="https://github.com/user-attachments/assets/16684565-cb67-43c5-b008-946c873af5dd" />

---

# Gestión de habitaciones

Administra tipos de habitación, disponibilidad, tarifas y políticas para cada propiedad.

**Pasos para acceder:**
1. Desde **"Mis Hoteles"**, haz clic en **"Gestionar habitaciones"** de hotel
2. O desde navegación (si en contexto de hotel), haz clic en **"Gestión de habitaciones"**

**Visualización:**
- Tabla muestra tipos de habitación registrados
- Cada fila muestra:
  - **Tipo de habitación** (ej. Deluxe, Suite, Standard)
  - **Disponibles / Total**: Cantidad disponible vs. total (ej. "8 / 10 Disponibles")
  - **Estado**: Disponible / Ocupada
  - **Acciones**: Botones menú

**Búsqueda y filtros:**
1. Campo búsqueda: Filtra por número o tipo
2. Filtro por estado: Todos / Disponibles / Ocupadas

**Acciones:**

**Gestionar tipo de habitación:**
1. Haz clic en **"Gestionar"** en fila del tipo
2. Abre panel configuración (ver sección "Tarifa base y ajustes estacionales")

**Agregar habitación nueva:**
1. Haz clic en **"Agregar habitación"**
2. Dialog para crear nuevo tipo:
   - Nombre tipo
   - Capacidad (huéspedes)
   - Descripción
3. Haz clic en **"Agregar"**
4. Nuevo tipo aparece en tabla

<img width="1902" height="659" alt="image" src="https://github.com/user-attachments/assets/c48e0e6c-e191-4403-93c5-3b4e74757d72" />

---

## Gestionar tipo de habitación

Accede a configuración avanzada de tipo de habitación.

**Pasos:**
1. En tabla gestión habitaciones, haz clic en **"Gestionar"** del tipo deseado
2. Sistema abre panel de configuración

**Período de disponibilidad:**
- Define **Fecha y hora de inicio**: Cuándo está disponible
- Define **Fecha y hora de fin**: Cuándo termina disponibilidad

**Botones acceso rápido:**
Desde este panel, accede a:
- **Tarifa base** - Configurar precio base
- **Ajustes estacionales** - Agregar reglas temporales
- **Precios y ofertas** - Descuentos globales
- **Política de cancelación** - Términos de cancelación

<img width="1701" height="306" alt="image" src="https://github.com/user-attachments/assets/ad985671-4234-4959-b448-49f7e7bc28f1" />

---

# Tarifa base y ajustes estacionales

Define tarifa base de habitación y crea reglas automáticas para períodos específicos (temporada alta, vacaciones, etc.).

## Tarifa base

Configura precio base y recargo fin de semana.

**Pasos:**
1. En panel gestión tipo de habitación, accede a **"Tarifa base"**
2. Ingresa **Precio Base (USD)**: Precio por noche (ej. 100)
3. Ingresa **Recargo de Fin de Semana (%)**: Aumento para viernes y sábado (ej. 20%)
   - Nota: Se aplica automáticamente a las noches de viernes y sábado
4. Haz clic en **"Guardar Tarifa Base"**
5. Mensaje: **"Tarifa base actualizada y calendario sincronizado"**
6. Sistema actualiza calendario de precios

**Ejemplo:**
- Precio base: $100
- Recargo fin de semana: 20%
- Resultado: Lunes-Jueves: $100 | Viernes-Sábado: $120

<img width="1662" height="791" alt="image" src="https://github.com/user-attachments/assets/11376f99-8089-465a-83ba-670873264efe" />

---

## Ajustes estacionales

Crea reglas automáticas de precio para períodos especiales (temporada alta, festivos, etc.).

**Pasos para agregar regla:**
1. Haz clic en **"Agregar Nueva Regla Estacional"**
2. Dialog abre con campos:
   - **Nombre**: Nombre descriptivo (ej. "Temporada Alta", "Vacaciones Navidad")
   - **Inicio**: Fecha inicio del período
   - **Fin**: Fecha fin del período
   - **Tipo**: Selecciona cómo aplicar ajuste:
     - **Porcentaje (%)**: Aumenta/disminuye sobre precio base (ej. +30% = $130)
     - **Fijo ($)**: Precio absoluto para esas fechas (ej. $150)
   - **Valor**: Ingresa número (ej. 30 para 30%, o 150 para $150)
3. Haz clic en **"Agregar"**
4. Mensaje: **"Regla estacional agregada y calendario sincronizado"**

**Ver reglas existentes:**
- Tabla muestra todas las reglas (Nombre | Período | Tipo | Valor)
- Ejemplo:
  | Temporada Alta | 15/12 - 15/01 | Porcentaje | +30% |
  | Fin de semana | Viernes-Sábado | Porcentaje | +20% |

**Acciones:**
1. Haz clic en **"Eliminar"** para remover regla
2. Mensaje: **"Regla eliminada y calendario sincronizado"**

**Prioridad y conflictos:**
- Si múltiples reglas aplican mismo día, se usa la más específica
- Calendario visual muestra precios resultantes

**Video placeholder**

---

# Crear promociones

Crea ofertas especiales con descuentos por período limitado. Diferentes de ajustes estacionales (pueden ser más específicas y dinámicas).

**Pasos para crear promoción:**
1. En panel gestión habitación, accede a **"Crear Promoción"** o **"Precios y ofertas"**
2. Haz clic en **"Crear Promoción"**
3. Dialog abre con campos:
   - **ID del Plan Tarifario**: Auto-generado por sistema (solo lectura)
   - **Nombre de la Promoción**: Texto descriptivo (ej. "Oferta de Verano", "Descuento Temporada Baja")
   - **Tipo de Descuento**: Selecciona:
     - **Porcentaje (%)**: Reduce precio sobre tarifa base (ej. -20% = $80 si base es $100)
     - **Monto Fijo ($)**: Precio absoluto durante promoción (ej. $89)
   - **Valor del Descuento**: Ingresa número (ej. 20 para 20%, o 89 para $89)
   - **Fecha de Inicio**: Selecciona cuándo comienza promoción (calendario)
   - **Fecha de Fin**: Selecciona cuándo termina (calendario)
4. Haz clic en **"Crear Promoción"**
5. Mensaje: **"Promoción creada exitosamente"**

**Ver promociones activas:**
- Tabla muestra todas las promociones:
  | Nombre | Tipo | Valor | Inicio | Fin |
  | Oferta de Verano | Porcentaje | -20% | 01/06 | 31/08 |
  | Descuento Última Hora | Fijo | $75 | 15/12 | 31/12 |

**Acciones:**
1. Haz clic en **"Eliminar Promoción"** en fila
2. Confirma eliminación
3. Mensaje: **"Promoción eliminada exitosamente"**

**Diferencia con Ajustes Estacionales:**
- **Ajustes Estacionales**: Cambios de largo plazo, períodos definidos (ej. Temporada Alta)
- **Promociones**: Ofertas limitadas, dinámicas, específicas (ej. Promoción flash, descuentos especiales)

<img width="1907" height="791" alt="image" src="https://github.com/user-attachments/assets/b46d3d6d-57a4-4e1a-a52a-3774726c97c5" />

---

# Precios y ofertas

Aplica descuento general (flat) sobre tarifa base para período de disponibilidad definido.

**Pasos:**
1. En panel gestión tipo de habitación, accede a **"Precios y ofertas"**
2. Ingresa **Descuento a aplicar (%)**: Porcentaje (0–100%)
   - Ej. Ingresa 15 para descuento de 15%
3. Este descuento se aplica automáticamente a tarifa base durante período
4. Haz clic en **"Guardar cambios"**
5. Descuento afecta inmediatamente a precios mostrados

**Cálculo automático:**
- Tarifa base: $100
- Descuento: 15%
- Precio mostrado: $85

**Diferencia con Promociones:**
- **Precios y ofertas**: Descuento general (%), fijo, se aplica automáticamente
- **Promociones**: Más flexible, con fechas específicas, múltiples tipos (% o fijo)

**Nota:** Este descuento se ve reflejado en búsqueda de viajeros como "Descuento disponible" y se aplica a la tarifa base.

**Video placeholder**

---

# Política de cancelación

Define términos de cancelación para tipo de habitación. Sistema aplica automáticamente al procesar cancelaciones.

**Pasos:**
1. En panel gestión tipo de habitación, accede a **"Política de cancelación"**

2. **Selecciona tipo de política:**
   - **Totalmente reembolsable**:
     - Huésped recibe 100% reembolso si cancela antes de fecha aplicación
     - Descripción: "Reembolso completo si se cancela antes de la fecha de aplicación"
   
   - **Reembolso parcial**:
     - Huésped recibe porcentaje específico de reembolso
     - Descripción: "Se reembolsa un porcentaje específico al cancelar"
     - Campo adicional: **Porcentaje de reembolso (%)** → Ingresa 1–99%
   
   - **No reembolsable**:
     - Sin reembolso en cualquier momento
     - Descripción: "No se emite reembolso independientemente de cuándo se cancele"

3. **Fecha de aplicación de la política:**
   - Selecciona **Última fecha** donde política aplica completamente
   - Ej. Si pones 48 horas antes de check-in, después de eso no se puede cancelar sin penalidad
   - Campo: **"La última fecha en que el huésped puede ejercer esta política"**

4. Haz clic en **"Guardar cambios"**

**Ejemplo de política:**
- Tipo: Reembolso parcial
- Porcentaje: 75%
- Fecha: 2 días antes de check-in
- Resultado: Huésped puede cancelar 2+ días antes y recibe 75% del monto. Después de eso, sin reembolso.

**Visualización para viajero:**
- Política visible en página detalles propiedad
- Al pagar: "Cancelación gratuita hasta el XX/XX"
- Si cancela: Sistema calcula automáticamente reembolso según política y lo emite

**Video placeholder**

---

# Editar perfil del hotel

Edita información pública del hotel visible a viajeros. Incluye descripción, amenidades, políticas, galería.

**Pasos para acceder:**
1. En navegación, haz clic en **"Configuración"** o **"Editar Perfil del Hotel"**
2. Sistema abre formulario edición

**Campos disponibles:**

### Descripción
- Campo texto libre para describir propiedad
- Incluye detalles: ubicación, historia, ambientación, servicios especiales
- Ejemplo: "Hotel frente al mar con vistas espectaculares. Ubicado en el corazón de la ciudad..."
- Haz clic en **"Guardar Cambios"** para aplicar

### Amenidades
- Selecciona checkboxes de lista completa:
  - WiFi Gratis
  - Restaurante
  - Bar
  - Parqueadero
  - Admite Mascotas
  - Piscina
  - Gimnasio
  - Spa
  - Recepción 24h
- Puedes seleccionar múltiples
- Aparecen en detalle propiedad para viajeros

### Política del hotel
- Texto descriptivo de políticas específicas:
  - Horarios check-in/out (ej. "Check-in: 3:00 PM, Check-out: 11:00 AM")
  - Reglas sobre fumar ("No se permite fumar dentro de habitaciones")
  - Cancelación de reservas
  - Reglas mascotas
  - Cualquier otra política
- Botón: **"Agregar Nueva Política"**
  1. Dialog abre con:
     - **Categoría de Política**: Tipo (check-in, fumar, mascotas, etc.)
     - **Descripción**: Detalle de la política
  2. Haz clic en **"Agregar Política"**
  3. Política agregada a lista de políticas actuales

### Galería de imágenes
- Haz clic en **"Agregar Nuevas Imágenes"**
- Ingresa **URL de imagen** pública (pronto: carga directa de archivos)
- Campo opcional **Descripción** (caption/alt text)
- Haz clic en **"Agregar"**

**Gestionar imágenes:**
- Tabla muestra imágenes subidas
- Acciones disponibles:
  - **"Establecer como principal"**: Marca imagen como portada (aparece en resultados búsqueda)
  - **"Eliminar"**: Remueve imagen de galería

**Status de perfil:**
- Selecciona: **Borrador** (no publicado) / **Publicado** (visible a viajeros)
- Solo perfiles **Publicados** aparecen en búsqueda

**Guardar cambios:**
1. Realiza cambios deseados
2. Haz clic en **"Guardar Cambios"** (botón inferior)
3. Mensaje: **"Cambios guardados"**
4. Sistema actualiza perfil público

**Video placeholder**

---

# Ocupación

Visualiza ocupación diaria de habitaciones en calendario interactivo. Detecta períodos de baja ocupación y tendencias.

**Pasos para acceder:**
1. En navegación, haz clic en **"Ocupación"** o **"Resumen de ocupación"**

**Filtros personalizables:**
1. **Propiedad**: Selecciona hotel si tienes múltiples
2. **Tipo de habitación**: Filtra por tipo específico (o "Todos los tipos")
3. **Mes**: Selecciona mes/año a visualizar

**Calendario visual:**
- Grilla por mes mostrando cada día
- **Colores ocupación:**
  - Verde: Alta ocupación (70-100%)
  - Amarillo: Ocupación media (40-69%)
  - Rojo: Baja ocupación (0-39%)
- Cada día muestra "X/Y hab." (ocupadas/total)

**Desglose diario:**
1. Haz clic en día del calendario
2. Panel lateral muestra desglose por tipo:
   | Tipo de habitación | Ocupadas | Disponibles | Bloqueadas | % Ocupación |
   | Suite | 8 | 2 | 0 | 80% |
   | Standard | 5 | 3 | 2 | 50% |

**Alertas de proyección (próximos 90 días):**
- Sistema detecta automáticamente períodos de baja ocupación
- Muestra tarjetas con:
  - Rango de fechas (Desde → Hasta)
  - Ocupación promedio (ej. "Promedio: 35%")
- Útil para planificar promociones o ajustes

**Uso:**
- Identifica cuándo hay baja demanda
- Planifica descuentos o promociones
- Prevé picos de ocupación
- Optimiza gestión de habitaciones

**Video placeholder**

---

# Reportes

Genera reportes financieros detallados de desempeño hotel. Analiza ingresos, ADR y ocupación por período.

**Pasos para acceder:**
1. En navegación, haz clic en **"Reportes"** o **"Reportes de ingresos"**
2. Sistema muestra página generación reportes

**Configurar reporte:**

1. **Selecciona hotel:**
   - Dropdown con tus propiedades
   - Opción: **"Mi hotel"** (si una sola propiedad)

2. **Rango de fechas:**
   - Campo **Desde**: Fecha inicio del reporte
   - Campo **Hasta**: Fecha fin del reporte
   - Ejemplo: 01/01/2024 - 31/03/2024

3. Haz clic en **"Generar reporte"**
   - Sistema procesa datos y genera reporte
   - Estado: "Generando..." → Completo

4. Haz clic en **"Descargar reporte"** para exportar (CSV/PDF)

**KPIs principales generados:**

**Ingresos totales:**
- Monto total generado en período (ej. $45,320)

**ADR (Average Daily Rate):**
- Tarifa promedio por noche (ej. $125)
- Cálculo: Ingresos totales / Noches vendidas

**Tasa de ocupación (%):**
- Porcentaje promedio ocupación en período (ej. 78%)
- Cálculo: Habitaciones ocupadas / Habitaciones disponibles

**Gráficos incluidos:**

**Tendencias de ingresos:**
- Gráfico línea mostrando ingresos diarios/semanales
- Identifica picos y valles de ingresos

**Ocupación (gráfico área):**
- Gráfico área mostrando ocupación por día
- Visualiza correlación entre ocupación e ingresos

**Tabla: Ingresos por tipo de habitación:**
- Desglose ingresos por categoría
- Columnas:
  | Tipo de habitación | Unidades vendidas | Tarifa promedio | Ingresos totales |
  | Suite | 45 | $180 | $8,100 |
  | Deluxe | 78 | $140 | $10,920 |
  | Standard | 92 | $100 | $9,200 |

**Análisis:**
- Identifica qué tipos generan más ingresos
- Compara ADR entre tipos
- Optimiza pricing por tipo

**Exportación:**
- Botón **"Descargar reporte"**
- Formatos: CSV (para Excel) / PDF (para presentaciones)

**Video placeholder**