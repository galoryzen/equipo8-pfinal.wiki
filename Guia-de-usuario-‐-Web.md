# 1. Introduccion

TravelHub es una plataforma digital creada para facilitar la busqueda, reserva y geestion de hospedajes mediante una experiencia unifidatre clientes y los hoteles. Ofreciendo la capacidad a sus clientes de poder realizar busquedas personalizadas de sus hospedajes, realizar el proceso de reservar y pago ademas de gestionar sus reservas actuales y ver las pasadas.

De igual manera, TravelHub ofrece una segunda experiencia a los hoteles aliados que les permite administrar todo lo que componene al manejo de sus propiedades y visualizacion de datos. Donde el usuario contara con un panel de informacion de las metricas mas recientes de su propiedad, la capacidad de rechazar o confirmar reservas, establecer politicas y definir sus precios.

La presente busca ser una guia para ambos usuarios, donde describiremos las funcionalidades presentes y los flujos dentro de nuestra aplicacion.

# 2. Alcance y roles

La plataforma TravelHub en este documento contempla dos interfaces principales:

- **Plataforma web para viajeros**
- **Portal web para hoteles**

Dentro del mismo contamos con distintos tipos de usuario, para el usuario que accede a la **plataforma web**:

| Rol | Descripcion|
| ---- | ---- |
| Anonimo | Son los usuarios que acceden a nuestra plataforma sin ningun tipo de cuenta asosciada, estos pueden realizar busquedas, ver las propiedades y sus detalles, y consultar el estado de disponibilidad de las mismas. |
| Viajero | Son los usuarios qeu acceden con una cuenta que los identifica en la plataforma, estos pueden realizar todas las operaciones que puede hacer el usuario anonimo, pero, tiene la opcion de realizar reservas, pagos y ver el historial de viajes anteriores. |

Dentro del **portal web**, contamos solo con el tipo de usuario **administrador**, donde se le sera proveido su usuario y contrasena, donde el tiene los permisos de realizar todas las operaciones que concieren al manejo del hotel, como el manejo de reservas, visualizacion de metricas y reportes.

# 3. Funcionalidades disponibles por rol

| Funcionalidad| Aplicacion Web - Viajero  | Aplicacion Web - Anonimo| Portal Web - Hotel |
|---|---|---| --- |
| Inicio de sesion  | ✅ | ✅ | ✅ |
| Registro  | ✅ | ✅ | ❌ |
| Ver detalles de una propiedad  | ✅ | ✅ | ❌ |
| Busqueda de propiedades  | ✅ | ✅ | ❌ |
| Gestion de reservas  | ✅ | ❌ | ✅ |
| Pago de reservas | ✅ | ❌ | ❌ |
| Cancelar reservas | ✅ |  ❌ | ✅ |
| Notificaciones por correo  | ✅ | ❌ | ❌  |
| Edicion del hotel | ❌  | ❌ | ✅ |
| Dashboard de KPIs | ❌  |  ❌ | ✅ |
| Confirmacion de reservas | ❌ | ❌ | ✅ |
| Rechazo de reservas | ❌  |  ❌ | ✅ |
| Edicion de politicas de las habitaciones | ❌ | ❌ | ✅ |
| Reporte de metricas | ❌  | ❌ | ✅ |

# 4. Cambio del idioma

Tanto el portal web como la aplicacion web contara con una opcion en la parte superior de la barra de navegacion que le permita al usuario seleccionar el idioma con el que desea visualizar los aplicativos.


<img width="1280" height="1024" alt="Body" src="https://github.com/user-attachments/assets/81c1e2c2-4d53-43c7-8704-01f84d9b024b" />

# Funcionalidades - Viajero

## Inicio de sesion
1. El usuario abre el inicio de la aplicacion
2. Ingresa su correo y su contrasena
3. Procede a iniciar sesion

<img width="1280" height="1024" alt="Login" src="https://github.com/user-attachments/assets/4bb1ba54-fa5d-4566-8054-80fb23f8c8b6" />

## Cerrar sesion
1. El usuario hace click en su perfil
2. Presiona el boton de "Cerrar sesion"
<img width="1292" height="2255" alt="Body (1)" src="https://github.com/user-attachments/assets/930856a1-f358-443c-b102-4e199daa96e4" />
"Cerrar sesion"



## Registro
1. El usuario abre el inicio de la aplicacion
2. Hace click en la parte de "Crear cuenta"
3. Procede a ingresar la informacion necesaria
4. Crea su cuenta 

<img width="1280" height="1024" alt="Login" src="https://github.com/user-attachments/assets/e408d8e4-ae74-45ab-9080-de9f409efae9" />

## Busqueda
1. El usuario selecciona su destino, numero de ocupantes y fechas de llegada y salida
2. El usuario presiona el boton de buscar

<img width="1284" height="2255" alt="Body" src="https://github.com/user-attachments/assets/d04451bc-e32e-4cb7-8075-8c1bcdb55c61" />

## Busqueda por filtros

1. El usuario ingresa a la pantalla principal de busqueda
2. El usuario es redirigido a la pantalla de resultados
3. En la parte superior y en la barra de navegacion el usuario puede seleccionar sus filtros

<img width="1284" height="1705" alt="Search" src="https://github.com/user-attachments/assets/8b12849d-6597-4ab3-a180-ae110907323d" />

## Detalles de una propiedad

1. El usuario selecciona la propiedad que quiere averiguar
2. Dentro de la pantalla puede ver:
 - Descripcionl
 - Imagenes descatadasc
 - Resenas
 - Costo
 - Habitaciones disponibles

<img width="1284" height="3211" alt="Property Details View" src="https://github.com/user-attachments/assets/05c8411f-423c-4f31-9cd9-f18443af09e5" />

## Pago de una reserva
1. El usuario selecciona una habitacion dentro de la propiedad
2. El usuario es redirigido a la seccion de pagos donde selecciona el metodo pago
3. Posterior a su pago, el usuario es redirigido a la pantalla de espera
5. Cuandoe el hotel confirma, es redirigido a la pantalla de reserva pendiente


<img width="1280" height="1240" alt="Secure Checkout and Payment" src="https://github.com/user-attachments/assets/17a70f60-01b4-4e43-91c3-649192537954" />

<img width="1284" height="1090" alt="Processing Reservation Transition" src="https://github.com/user-attachments/assets/a07e6429-f02a-40b9-bd38-3c709edde61d" />

<img width="1284" height="1373" alt="Reservation Confirmation Pending" src="https://github.com/user-attachments/assets/1f9c2902-9501-4844-93ac-f3b5f88fefe9" />

## Confirmacion de reserva
1. El usuuario ingresa a ver el estado de su reserva
2. El usuario presiona la reserva
3. El usuario ve el estado de su reserva

<img width="1284" height="1318" alt="Booking Confirmation Success" src="https://github.com/user-attachments/assets/dc573e71-4cb4-4abf-b7ec-df75d50ebe27" />

## Visualizacion de reservas
1. El usuario ingresa a la seccion de "Mis viajes"
2. El usuario presiona el boton de "Proximas"
3. El usuario presiona el boton de "Pasadas"

<img width="1284" height="1329" alt="Body" src="https://github.com/user-attachments/assets/ee25daba-16b9-4773-a635-097ba5a268a9" />
<img width="1284" height="1321" alt="My Trips Management" src="https://github.com/user-attachments/assets/e44539ae-7bd7-4ada-b627-78609db6539c" />





# Funcionalidades - Hotelero
