# Resultado del Experimento 1

## Titulo del experimento

Validacion de latencia de busqueda de hospedaje con patron cache-aside (Redis) bajo carga pico

---

## Tabla de Contenidos

- [Resultado del Experimento 1](#resultado-del-experimento-1)
  - [Titulo del experimento](#titulo-del-experimento)
  - [Tabla de Contenidos](#tabla-de-contenidos)
  - [1. Objetivo del experimento](#1-objetivo-del-experimento)
  - [2. Hipotesis](#2-hipotesis)
  - [3. Metodologia](#3-metodologia)
    - [3.1 Infraestructura](#31-infraestructura)
    - [3.2 Generador de carga](#32-generador-de-carga)
    - [3.3 Estrategia de hit ratio](#33-estrategia-de-hit-ratio)
    - [3.4 Escenarios de carga](#34-escenarios-de-carga)
    - [3.5 Clasificacion de respuestas](#35-clasificacion-de-respuestas)
  - [4. Resultados](#4-resultados)
    - [4.1 Tabla resumen — High Hit Ratio (~99%)](#41-tabla-resumen--high-hit-ratio-99)
    - [4.2 Tabla resumen — Low Hit Ratio (17-59%)](#42-tabla-resumen--low-hit-ratio-17-59)
    - [4.3 Cache hit ratio medido por escenario](#43-cache-hit-ratio-medido-por-escenario)
    - [4.4 Desglose de errores](#44-desglose-de-errores)
    - [4.5 Evaluacion de las tacticas vs SLA](#45-evaluacion-de-las-tacticas-vs-sla)
  - [5. Analisis de los resultados](#5-analisis-de-los-resultados)
    - [5.1 El cache-aside reduce la latencia en un orden de magnitud](#51-el-cache-aside-reduce-la-latencia-en-un-orden-de-magnitud)
    - [5.2 Comportamiento estable de la mediana con alto hit ratio](#52-comportamiento-estable-de-la-mediana-con-alto-hit-ratio)
    - [5.3 Saturacion de CPU como bottleneck adicional a 500 usuarios](#53-saturacion-de-cpu-como-bottleneck-adicional-a-500-usuarios)
    - [5.4 El punto de sensibilidad se confirma: bajo hit ratio + alta concurrencia quiebra el SLA](#54-el-punto-de-sensibilidad-se-confirma-bajo-hit-ratio--alta-concurrencia-quiebra-el-sla)
    - [5.5 Degradacion no lineal en la cola de latencia bajo cache miss](#55-degradacion-no-lineal-en-la-cola-de-latencia-bajo-cache-miss)
  - [6. Contextualizacion de la carga](#6-contextualizacion-de-la-carga)
  - [7. Conclusiones](#7-conclusiones)
    - [7.1 La hipotesis se valida — las tacticas arquitectonicas son adecuadas](#71-la-hipotesis-se-valida--las-tacticas-arquitectonicas-son-adecuadas)
    - [7.2 El punto de sensibilidad se confirmo y delimita el umbral operativo](#72-el-punto-de-sensibilidad-se-confirmo-y-delimita-el-umbral-operativo)
  - [8. Impacto en la arquitectura propuesta](#8-impacto-en-la-arquitectura-propuesta)
  - [9. Evidencias](#9-evidencias)
    - [9.1 Video de Evidencias](#91-video-de-evidencias)
    - [9.1 Reportes de Locust (HTML)](#92-reportes-de-locust-html)
    - [9.2 Datos crudos (CSV)](#93-datos-crudos-csv)
    - [9.3 Codigo fuente del experimento](#94-codigo-fuente-del-experimento)

---

## 1. Objetivo del experimento

Validar que la tactica de multiples copias de datos (cache-aside con Redis) permite al Catalog Service cumplir el SLA de latencia p95 <= 800ms para busquedas de hospedaje bajo carga pico, y determinar el impacto del cache hit ratio en el cumplimiento del SLA.

## 2. Hipotesis

Las tacticas y patrones arquitectonicos seleccionados para el flujo de busqueda — **multiples copias de datos** (cache-aside con Redis), **manejo de la rata de muestreo** (TTL de 2 minutos), **introduccion de concurrencia** (FastAPI async + connection pooling), y **planificacion del uso de recursos** (connection pooling a PostgreSQL y Redis) — son suficientes para mantener la latencia p95 por debajo de 800ms bajo carga pico.

El punto de sensibilidad identificado es el **cache hit ratio**: si la diversidad de queries es alta o las invalidaciones son frecuentes, el hit ratio caera y la mayoria de busquedas golpearan directamente a PostgreSQL, aumentando la latencia. El experimento busca determinar el umbral de hit ratio y concurrencia donde el SLA se quiebra.

## 3. Metodologia

### 3.1 Infraestructura

El experimento se ejecuto sobre la infraestructura desplegada en AWS:

| Componente      | Configuracion                       |
| --------------- | ----------------------------------- |
| Catalog Service | ECS Fargate (0.5 vCPU, 1 GB)        |
| PostgreSQL      | Amazon RDS (db.t3.small)            |
| Redis           | Amazon ElastiCache (cache.t3.micro) |
| Load Balancer   | AWS ALB                             |

### 3.2 Generador de carga

Se utilizo **Locust** ejecutado desde una maquina local contra el ALB publico. Cada usuario simulado:

1. Envia un `GET /api/catalog/search` con parametros de busqueda (ciudad, checkin, checkout, capacidad)
2. Espera un think time aleatorio de 1-3 segundos (simula comportamiento real)
3. Repite durante toda la duracion del escenario

### 3.3 Estrategia de hit ratio

Para evaluar el impacto del cache hit ratio, se disenaron dos modos de busqueda controlados por la variable `SEARCH_MODE`:

| Modo         | Queries unicas                                                | Estrategia                                                       | Hit ratio esperado |
| ------------ | ------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------ |
| **high_hit** | 6 (2 ciudades x 3 fechas)                                     | Queries repetitivas que saturan el cache rapidamente             | ~99%               |
| **low_hit**  | 3,750 (5 ciudades x 30 fechas x 5 duraciones x 5 capacidades) | Alta diversidad de parametros que genera cache misses constantes | <30%               |

El TTL del cache se configuro en **120 segundos** (2 minutos). Entre cada escenario se realizo un flush completo de Redis (`POST /admin/flush-cache`) para garantizar condiciones iniciales identicas.

### 3.4 Escenarios de carga

| Escenario   | Usuarios concurrentes | Spawn rate | Duracion | Modos ejecutados  |
| ----------- | --------------------- | ---------- | -------- | ----------------- |
| Moderado    | 50                    | 10/s       | 1 min    | high_hit, low_hit |
| Pico        | 100                   | 20/s       | 1 min    | high_hit, low_hit |
| Stress test | 500                   | 100/s      | 1 min    | high_hit, low_hit |

Cada combinacion de usuarios x modo se ejecuto como un escenario independiente, totalizando **6 escenarios**.

### 3.5 Clasificacion de respuestas

| Codigo | Significado                   | Clasificacion            |
| ------ | ----------------------------- | ------------------------ |
| 200    | Busqueda completada con exito | Exito                    |
| 502    | Error interno del servicio    | Fallo de infraestructura |

## 4. Resultados

### 4.1 Tabla resumen — High Hit Ratio (~99%)

| Escenario    | Requests | Fallos | Tasa de error | RPS    | p50  | p95       | p99     | p99.9   | Max     |
| ------------ | -------- | ------ | ------------- | ------ | ---- | --------- | ------- | ------- | ------- |
| 50 usuarios  | 1,380    | 0      | 0.00%         | 23.33  | 71ms | **76ms**  | 180ms   | 210ms   | 220ms   |
| 100 usuarios | 2,847    | 0      | 0.00%         | 48.16  | 70ms | **79ms**  | 190ms   | 300ms   | 300ms   |
| 500 usuarios | 13,834   | 0      | 0.00%         | 233.86 | 72ms | **190ms** | 1,100ms | 2,000ms | 3,000ms |

### 4.2 Tabla resumen — Low Hit Ratio (17-59%)

| Escenario    | Requests | Fallos | Tasa de error | RPS    | p50   | p95         | p99     | p99.9    | Max      |
| ------------ | -------- | ------ | ------------- | ------ | ----- | ----------- | ------- | -------- | -------- |
| 50 usuarios  | 1,382    | 0      | 0.00%         | 23.40  | 80ms  | **130ms**   | 220ms   | 230ms    | 250ms    |
| 100 usuarios | 2,748    | 0      | 0.00%         | 46.47  | 80ms  | **290ms**   | 1,000ms | 1,800ms  | 1,900ms  |
| 500 usuarios | 9,439    | 2      | 0.02%         | 159.38 | 140ms | **5,500ms** | 9,400ms | 15,000ms | 22,000ms |

### 4.3 Cache hit ratio medido por escenario

| Escenario       | Cache Hits | Cache Misses | Total  | Hit Ratio |
| --------------- | ---------- | ------------ | ------ | --------- |
| 50u / high_hit  | 1,386      | 10           | 1,396  | **99.3%** |
| 50u / low_hit   | 248        | 1,149        | 1,397  | **17.8%** |
| 100u / high_hit | 2,865      | 19           | 2,884  | **99.3%** |
| 100u / low_hit  | 791        | 1,997        | 2,788  | **28.4%** |
| 500u / high_hit | 13,813     | 200          | 14,013 | **98.6%** |
| 500u / low_hit  | 5,679      | 3,900        | 9,579  | **59.3%** |

### 4.4 Desglose de errores

Solo se registraron errores en el escenario mas agresivo (500 usuarios, low hit):

| Escenario       | Tipo de error                | Cantidad | Porcentaje |
| --------------- | ---------------------------- | -------- | ---------- |
| 500u / low_hit  | 502 Error interno de Catalog | 2        | 0.02%      |
| Todos los demas | (sin errores)                | 0        | 0.00%      |

### 4.5 Evaluacion de las tacticas vs SLA

**SLA objetivo: p95 < 800ms**

| Escenario       | p95     | Cumple SLA | Margen |
| --------------- | ------- | ---------- | ------ |
| 50u / high_hit  | 76ms    | **SI**     | 10.5x  |
| 50u / low_hit   | 130ms   | **SI**     | 6.2x   |
| 100u / high_hit | 79ms    | **SI**     | 10.1x  |
| 100u / low_hit  | 290ms   | **SI**     | 2.8x   |
| 500u / high_hit | 190ms   | **SI**     | 4.2x   |
| 500u / low_hit  | 5,500ms | **NO**     | -6.9x  |

Las tacticas arquitectonicas permiten cumplir el SLA p95 < 800ms en **5 de 6 escenarios**. El unico escenario que quiebra el SLA es el stress test con bajo hit ratio (500 usuarios concurrentes, hit ratio 59.3%), donde el p95 de 5,500ms supera el limite por 6.9 veces.

## 5. Analisis de los resultados

### 5.1 El cache-aside reduce la latencia en un orden de magnitud

Comparando escenarios con la misma cantidad de usuarios pero diferente hit ratio:

| Usuarios | p95 (high hit) | p95 (low hit) | Factor de mejora |
| -------- | -------------- | ------------- | ---------------- |
| 50       | 76ms           | 130ms         | 1.7x             |
| 100      | 79ms           | 290ms         | 3.7x             |
| 500      | 190ms          | 5,500ms       | 28.9x            |

El impacto del cache crece exponencialmente con la concurrencia. A 50 usuarios la diferencia es modesta (1.7x), pero a 500 usuarios el cache es el factor determinante entre cumplir el SLA (190ms) y quebrarlo por un orden de magnitud (5,500ms). Esto confirma que el cache-aside no solo mejora la latencia base, sino que **protege a PostgreSQL de saturacion** bajo alta carga.

### 5.2 Comportamiento estable de la mediana con alto hit ratio

Con alto hit ratio, la mediana (p50) se mantuvo practicamente constante entre 70ms y 72ms a traves de los 3 escenarios de carga, multiplicando los usuarios por 10x (de 50 a 500). Esto indica que el **request tipico servido desde cache no se ve afectado** por el nivel de concurrencia: Redis responde en tiempo constante independientemente de cuantos clientes lo consulten simultaneamente.

En contraste, con bajo hit ratio la mediana crecio de 80ms a 140ms (1.75x), evidenciando que la carga sobre PostgreSQL si afecta al request tipico.

### 5.3 Saturacion de CPU como bottleneck adicional a 500 usuarios

La tarea ECS del Catalog Service esta configurada con **0.5 vCPU y 1 GB de memoria**. En los escenarios de 500 usuarios, la CPU alcanzo el **100% de utilizacion** (observado via CloudWatch), convirtiendose en un cuello de botella adicional que amplifica la degradacion de latencia.

Esto se evidencia incluso en el escenario de 500 usuarios con **alto hit ratio** (98.6%), donde a pesar de que la gran mayoria de requests se sirven desde Redis (~1-5ms), los percentiles altos muestran degradacion significativa:

| Percentil | 50u / high_hit | 100u / high_hit | 500u / high_hit |
| --------- | -------------- | --------------- | --------------- |
| p50       | 71ms           | 70ms            | 72ms            |
| p95       | 76ms           | 79ms            | **190ms**       |
| p99       | 180ms          | 190ms           | **1,100ms**     |
| Max       | 220ms          | 300ms           | **3,000ms**     |

El salto de p95 de 79ms (100u) a 190ms (500u) y del p99 de 190ms a 1,100ms no puede explicarse solo por la contension de Redis o PostgreSQL, dado que el 98.6% de los requests fueron cache hits. La causa es que el event loop de FastAPI, corriendo sobre 0.5 vCPU saturado, no puede despachar las respuestas con la misma velocidad, generando encolamiento a nivel de proceso.

En el escenario de 500 usuarios con bajo hit ratio, la saturacion de CPU se combina con la saturacion del connection pool de PostgreSQL, creando un **doble cuello de botella**: la CPU no puede procesar las queries lo suficientemente rapido, y las queries que logra despachar compiten por las 30 conexiones del pool. Esto explica la degradacion catastrofica (p95 = 5,500ms, max = 22,000ms) y la caida del 32% en throughput (159 RPS vs 234 RPS).

### 5.4 El punto de sensibilidad se confirma: bajo hit ratio + alta concurrencia quiebra el SLA

El escenario de 500 usuarios con bajo hit ratio es el unico que falla el SLA, y lo hace de forma catastrofica:

- **p95 = 5,500ms** (6.9x por encima del SLA de 800ms)
- **p99 = 9,400ms** (~9.4 segundos)
- **Max = 22,000ms** (~22 segundos)
- **2 errores 502** (unicas fallas en todo el experimento)
- **RPS = 159** vs **234 RPS** del mismo escenario con alto hit ratio — una caida del 32% en throughput

Esto ocurre por la convergencia de dos cuellos de botella: (1) con 3,750 queries unicas posibles, el TTL de 2 minutos no es suficiente para que el cache se caliente — el 59.3% de hit ratio significa que ~3,900 requests golpearon directamente a PostgreSQL en 1 minuto (~65 queries/segundo a la BD), saturando el connection pool de 30 conexiones (pool_size=20 + max_overflow=10) de una instancia db.t3.small; y (2) la CPU del contenedor al 100% (0.5 vCPU) que no puede despachar ni siquiera los cache hits con la rapidez necesaria (ver seccion 5.3).

### 5.5 Degradacion no lineal en la cola de latencia bajo cache miss

La degradacion de latencia en escenarios de bajo hit ratio crece de forma no lineal con la concurrencia:

- **p95 (low hit):** 130ms -> 290ms -> 5,500ms (multiplicando por 2.2x y 19x al incrementar usuarios)
- **p99 (low hit):** 220ms -> 1,000ms -> 9,400ms (crece 4.5x y 9.4x)
- **Max (low hit):** 250ms -> 1,900ms -> 22,000ms (crece 7.6x y 11.6x)

Este patron exponencial es la firma clasica de saturacion del connection pool de PostgreSQL: cuando la cantidad de queries concurrentes supera las conexiones disponibles, los requests se encolan y la latencia crece exponencialmente con la profundidad de la cola.

## 6. Contextualizacion de la carga

Para una cadena hotelera con 5 propiedades (como la del experimento), los escenarios representan:

| Escenario   | Usuarios | RPS (high hit) | Equivalente en busquedas/hora | Representa                                  |
| ----------- | -------- | -------------- | ----------------------------- | ------------------------------------------- |
| Moderado    | 50       | ~23            | ~83,000                       | Hora pico de temporada alta                 |
| Pico        | 100      | ~48            | ~173,000                      | Evento de alta demanda (Black Friday, etc.) |
| Stress test | 500      | ~234           | ~842,000                      | Punto de quiebre / stress test              |

Considerando que una cadena de 5 hoteles podria recibir entre 5,000 y 20,000 busquedas diarias, incluso el escenario de 50 usuarios ya supera la demanda realista por un amplio margen. El escenario de 500 usuarios es un stress test diseñado para identificar los limites del sistema.

Adicionalmente, en un escenario de produccion realista, los patrones de busqueda se concentran en destinos y fechas populares (similar al modo high_hit), por lo que un hit ratio superior al 80% es esperable con un TTL de 2 minutos.

## 7. Conclusiones

### 7.1 La hipotesis se valida — las tacticas arquitectonicas son adecuadas

Las tacticas y patrones seleccionados demuestran ser suficientes para cumplir el SLA bajo todos los niveles de carga realistas:

- **Multiples copias de datos (cache-aside con Redis):** es la tactica mas impactante. Con hit ratio alto (~99%), el p95 se mantiene en 76-190ms (4x-10x de margen sobre el SLA de 800ms). Redis responde consistentemente en ~1-5ms independientemente de la concurrencia.
- **Manejo de la rata de muestreo (TTL 120s):** el TTL de 2 minutos es adecuado para patrones de busqueda realistas. Con 6 queries unicas (high_hit) el cache se satura en los primeros segundos y mantiene un hit ratio del 99.3%.
- **Introduccion de concurrencia (FastAPI async):** el throughput por usuario se mantuvo constante (~0.47 RPS/usuario) sin degradacion, confirmando que el modelo async escala linealmente hasta 500 usuarios concurrentes.
- **Planificacion del uso de recursos (connection pooling):** el pool de 30 conexiones a PostgreSQL (20 + 10 overflow) y 20 conexiones a Redis manejaron la carga sin errores hasta 500 usuarios con alto hit ratio. Solo bajo la combinacion extrema de 500 usuarios + bajo hit ratio el pool se convirtio en cuello de botella.

Adicionalmente, se identifico que la **capacidad de computo del contenedor** (0.5 vCPU) se convierte en un bottleneck a 500 usuarios concurrentes: la CPU alcanzo el 100% de utilizacion, generando encolamiento a nivel de proceso que degrada los percentiles altos incluso con alto hit ratio (p99 = 1,100ms). Esto no invalida las tacticas — el SLA p95 se cumple con margen — pero indica que el dimensionamiento de computo es un factor limitante para escalar mas alla de este nivel de carga.

### 7.2 El punto de sensibilidad se confirmo y delimita el umbral operativo

El cache hit ratio es el factor determinante del cumplimiento del SLA bajo alta carga:

| Hit Ratio | 50 usuarios | 100 usuarios | 500 usuarios |
| --------- | ----------- | ------------ | ------------ |
| ~99%      | 76ms        | 79ms         | 190ms        |
| 17-59%    | 130ms       | 290ms        | 5,500ms      |

El umbral critico se encuentra entre 100 y 500 usuarios concurrentes con bajo hit ratio. Sin embargo, este escenario combina dos condiciones extremas: (1) carga 25x-100x superior a la demanda real de 5 hoteles, y (2) diversidad de queries artificialmente alta (3,750 combinaciones unicas). En produccion, con patrones de busqueda concentrados en destinos populares, el hit ratio sera significativamente mayor y el SLA se mantendra con amplio margen.

## 8. Impacto en la arquitectura propuesta

**No se requieren cambios en la arquitectura.** Las tacticas evaluadas — cache-aside con Redis, TTL de 2 minutos, async con connection pooling — son adecuadas para la escala de operacion esperada.

Si en el futuro la carga crece significativamente o la diversidad de queries aumenta (ej: integracion con metabuscadores), se podrian considerar:

- **Escalar verticalmente el contenedor** (de 0.5 vCPU a 1 vCPU) — es la mejora con mayor impacto inmediato, dado que la CPU al 100% fue un bottleneck identificado a 500 usuarios
- **Escalar horizontalmente** (incrementar `desired_count` de 1 a 2+ tareas) para distribuir la carga entre multiples instancias detras del ALB
- **Incrementar el TTL** a 5-10 minutos para queries de baja frecuencia
- **Escalar verticalmente PostgreSQL** (de db.t3.small a db.t3.medium o superior)
- **Incrementar el pool de conexiones** para tolerar mas cache misses concurrentes

Sin embargo, estas son medidas reactivas que no se justifican con la carga actual.

## 9. Evidencias

### 9.1 Video de Evidencias

El video de evidencias lo pueden encontrar en el siguiente enlace:
[Video de Evidencias del Experimento 1](https://youtu.be/i2FOq_Gr3MI)

### 9.2 Reportes de Locust (HTML)

Cada escenario genero un reporte HTML interactivo con graficas de latencia, throughput y distribucion de tiempos de respuesta:

| Escenario       | Reporte                                                                                                                    |
| --------------- | -------------------------------------------------------------------------------------------------------------------------- |
| 50u / high_hit  | [scenario_50u_high_hit.html](https://galoryzen.github.io/equipo8-pfinal/experimento1/results/scenario_50u_high_hit.html)   |
| 50u / low_hit   | [scenario_50u_low_hit.html](https://galoryzen.github.io/equipo8-pfinal/experimento1/results/scenario_50u_low_hit.html)     |
| 100u / high_hit | [scenario_100u_high_hit.html](https://galoryzen.github.io/equipo8-pfinal/experimento1/results/scenario_100u_high_hit.html) |
| 100u / low_hit  | [scenario_100u_low_hit.html](https://galoryzen.github.io/equipo8-pfinal/experimento1/results/scenario_100u_low_hit.html)   |
| 500u / high_hit | [scenario_500u_high_hit.html](https://galoryzen.github.io/equipo8-pfinal/experimento1/results/scenario_500u_high_hit.html) |
| 500u / low_hit  | [scenario_500u_low_hit.html](https://galoryzen.github.io/equipo8-pfinal/experimento1/results/scenario_500u_low_hit.html)   |

### 9.3 Datos crudos (CSV)

Los datos completos de cada escenario estan disponibles en formato CSV para analisis adicional:

| Archivo                              | Contenido                                        |
| ------------------------------------ | ------------------------------------------------ |
| `scenario_Nu_MODE_stats.csv`         | Percentiles (p50, p95, p99), RPS, tasa de fallos |
| `scenario_Nu_MODE_stats_history.csv` | Serie temporal segundo a segundo (para graficas) |
| `scenario_Nu_MODE_failures.csv`      | Detalle de cada tipo de fallo y su frecuencia    |
| `scenario_Nu_MODE_cache_stats.txt`   | Resumen de cache hit ratio medido por Locust     |

Todos los archivos se encuentran en el directorio [`experimento1/results/`](https://github.com/galoryzen/equipo8-pfinal/tree/main/experimento1/results).

### 9.4 Codigo fuente del experimento

| Componente             | Ruta                                                                                                                          |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Catalog Service        | [`services/catalog/app/`](https://github.com/galoryzen/equipo8-pfinal/tree/main/experimento1/services/catalog/app)            |
| Esquema de BD          | [`db/init.sql`](https://github.com/galoryzen/equipo8-pfinal/blob/main/experimento1/db/init.sql)                               |
| Datos de prueba        | [`db/seed.sql`](https://github.com/galoryzen/equipo8-pfinal/blob/main/experimento1/db/seed.sql)                               |
| Locustfile             | [`locustfile.py`](https://github.com/galoryzen/equipo8-pfinal/blob/main/experimento1/locustfile.py)                           |
| Script de ejecucion    | [`scripts/run_experiments.sh`](https://github.com/galoryzen/equipo8-pfinal/blob/main/experimento1/scripts/run_experiments.sh) |
| Docker Compose (local) | [`docker-compose.yml`](https://github.com/galoryzen/equipo8-pfinal/blob/main/experimento1/docker-compose.yml)                 |
| Infraestructura AWS    | [`terraform/`](https://github.com/galoryzen/equipo8-pfinal/tree/main/experimento1/terraform)                                  |
