## 1. Introducción

El Proyecto Final I tuvo como propósito diseñar y validar una arquitectura moderna para TravelHub, una plataforma de reservas hoteleras con necesidades exigentes de rendimiento, escalabilidad, disponibilidad, seguridad y mantenibilidad. El caso planteó retos concretos, entre ellos la alta latencia en búsquedas, el riesgo de sobreventa por falta de sincronización de inventario, el acoplamiento entre pagos y reservas, y dificultades de operación durante temporadas altas.

A lo largo de las ocho semanas del curso, el equipo desarrolló artefactos progresivos de análisis, diseño, experimentación, prototipado y planificación. Esta evolución incluyó acuerdos de equipo, acta de constitución, backlog de arquitectura, visión y modelos arquitectónicos, escenarios de calidad, historias de usuario, definición y ejecución de experimentos, prototipos web y móvil, plan de trabajo para Proyecto Final II y finalmente el documento consolidado de arquitectura y las lecciones aprendidas. 

El propósito de este documento es sintetizar los principales aprendizajes obtenidos durante el proyecto, incorporando tanto la dimensión técnica como la dimensión de proceso. En particular, se busca reflejar cómo las decisiones y hallazgos de cada semana contribuyeron a madurar la solución propuesta y a preparar la continuidad hacia Proyecto Final II.

---

## 2. Lecciones aprendidas

## 2.1 Semana 1: Alinear al equipo desde el inicio reduce ambigüedad y reprocesos

Durante la primera semana se trabajó en acuerdos de equipo, tecnologías a utilizar, acta de constitución, tablero Jira y video de avance. Aunque estos entregables pueden parecer administrativos, una de las primeras lecciones del proyecto fue entender que una base de coordinación clara impacta directamente la calidad técnica posterior.

Definir acuerdos de trabajo, herramientas y un entendimiento inicial del problema ayudó a establecer expectativas comunes. Asimismo, construir desde el inicio el tablero y formalizar el proyecto mediante el acta permitió convertir una idea general en un esfuerzo con límites, objetivos y estructura.

**Lección aprendida:**  
La alineación temprana del equipo no es un paso menor. Cuando roles, herramientas, objetivos y forma de trabajo quedan claros desde el inicio, disminuye la ambigüedad y se reducen los reprocesos en las fases posteriores.

---

## 2.2 Semana 2: La arquitectura debe partir del problema de negocio y de restricciones explícitas

En la segunda semana se consolidaron entregables fundamentales: EDT, hoja de trabajo con objetivos, restricciones y requisitos de calidad, estrategia de pruebas y visión de arquitectura con problema de negocio, objetivos, riesgos, restricciones y modelos iniciales.

Este trabajo dejó una lección central: la arquitectura no debe construirse como un ejercicio aislado de diseño técnico, sino como una respuesta directa al problema de negocio y a las restricciones del contexto. En TravelHub, esto fue especialmente importante porque los retos del caso no eran abstractos: existían metas concretas de latencia, escalabilidad, disponibilidad y seguridad que debían orientar las decisiones arquitectónicas desde el principio

Además, explicitar restricciones de negocio y tecnología permitió evitar propuestas poco viables para el alcance del curso, el tamaño del equipo y la transición hacia Proyecto Final II.

**Lección aprendida:**  
Los objetivos, restricciones y requisitos de calidad no deben verse como anexos documentales. Son el marco que hace viable y defendible la arquitectura propuesta.

---

## 2.3 Semana 3: La calidad y las historias de usuario deben conectarse entre sí

Durante la tercera semana se trabajó en escenarios de calidad, historias de usuario web, móvil y de arquitectura, cálculo de velocidad, actualización de estrategia de pruebas y refinamiento tecnológico.

Aquí apareció un aprendizaje muy importante: las historias funcionales por sí solas no bastan para guiar el diseño del sistema. Fue necesario complementarlas con historias y escenarios de arquitectura que hicieran visibles preocupaciones no funcionales como rendimiento, disponibilidad, seguridad y mantenibilidad.

También se comprendió que los escenarios de calidad no son un ejercicio teórico, sino una forma de traducir atributos abstractos a situaciones verificables. Esto permitió dar más trazabilidad a decisiones posteriores de arquitectura y experimentación.

**Lección aprendida:**  
El backlog debe integrar valor funcional y calidad arquitectónica. Cuando historias de usuario, historias de arquitectura y escenarios de calidad están conectados, el diseño gana coherencia y capacidad de validación.

---

## 2.4 Semanas 4 y 5: Diseñar experimentos obliga a aterrizar las decisiones arquitectónicas

En las semanas 4 y 5 se trabajó en el diseño de los dos experimentos, en la arquitectura detallada y en el refinamiento de la estrategia de pruebas.

El principal aprendizaje de esta fase fue que definir experimentos obliga a abandonar afirmaciones genéricas y a formular hipótesis concretas, medibles y refutables. Esto elevó la calidad del trabajo arquitectónico, porque ya no bastaba con decir que una táctica “mejora rendimiento” o “reduce riesgo”, sino que era necesario precisar:

- qué atributo de calidad se quería validar
    
- cuál era la hipótesis
    
- qué métrica se observaría
    
- qué resultado se esperaba
    
- cómo se interpretaría el resultado
    

Ese ejercicio forzó al equipo a pensar la arquitectura con mayor rigor y a conectarla con mecanismos observables.

**Lección aprendida:**  
Diseñar experimentos no solo sirve para validar la arquitectura después; también mejora la arquitectura antes, porque obliga a explicitar hipótesis, riesgos y criterios de éxito.

---

## 2.5 Semanas 4 y 5: No todos los flujos críticos se validan de la misma manera

Otra lección importante de esta etapa fue entender que distintos flujos del sistema requieren estrategias de validación diferentes.

El **Experimento 1** se orientó al flujo de búsqueda y a la validación del patrón **cache-aside con Redis**, un escenario centrado en lecturas frecuentes y sensibilidad a latencia. El **Experimento 2**, en cambio, se enfocó en el flujo de creación de reserva, con comunicación síncrona entre servicios, concurrencia pesimista, timeouts y comportamiento bajo contención.

Esta diferencia dejó claro que no existe una única estrategia de rendimiento aplicable a todo el sistema. El comportamiento de una búsqueda de hospedaje no se analiza igual que el de una reserva con control transaccional de inventario.

**Lección aprendida:**  
Los flujos críticos del sistema deben analizarse según su naturaleza. Las lecturas intensivas y las escrituras transaccionales presentan riesgos distintos y exigen tácticas y experimentos distintos.

---

## 2.6 Semanas 6 y 7: La evidencia experimental da solidez real a las decisiones de arquitectura

En las semanas 6 y 7 se ejecutaron los experimentos y se analizaron sus resultados, además de ajustar la arquitectura, consolidar prototipos, avanzar en el plan de trabajo por sprints y refinar historias de usuario para Sprint 1.

Esta fase confirmó una lección central del proyecto: una decisión arquitectónica bien sustentada no es la que “suena correcta”, sino la que puede defenderse con evidencia.

En el caso del **Experimento 1**, el aprendizaje estuvo asociado a la optimización de latencia en flujos de búsqueda mediante caché. En el caso del **Experimento 2**, se obtuvo evidencia de que la comunicación síncrona Booking → Catalog con `SELECT FOR UPDATE`, timeout de 500 ms y concurrencia async permitía cumplir el SLA de creación de reserva en todos los escenarios evaluados, incluso bajo alta contención, donde el p95 se mantuvo en 260 ms, muy por debajo del límite de 1.5 segundos.

Esto permitió justificar que la arquitectura propuesta no necesitaba cambios estructurales para ese flujo, aunque sí requería reconocer explícitamente el punto de sensibilidad asociado a la contención de locks.

**Lección aprendida:**  
La experimentación no solo valida decisiones; también ayuda a identificar con precisión sus límites, márgenes de seguridad y condiciones de sensibilidad.

---

## 2.7 Semanas 6 y 7: Medir solo el caso típico oculta riesgos importantes

El análisis del segundo experimento dejó un aprendizaje particularmente valioso: no es suficiente observar latencias promedio o medianas.

Aunque el p50 se mantuvo prácticamente estable entre 91 ms y 94 ms, el crecimiento de los percentiles altos y la aparición de errores 504 bajo el escenario de 100 usuarios concurrentes mostraron que la degradación del sistema se concentraba en la cola de latencia, asociada a la contención por locks de inventario.

Esto demostró que un sistema puede verse saludable en su comportamiento típico y, al mismo tiempo, exhibir riesgos reales en condiciones de estrés. Esa diferencia solo se hace visible cuando se analizan percentiles altos, máximos y distribución de fallas.

**Lección aprendida:**  
La evaluación de arquitectura debe mirar más allá del caso promedio. Los percentiles altos, la cola de latencia y los mecanismos de fallo ofrecen una imagen mucho más completa del comportamiento real del sistema.

---

## 2.8 Semanas 6 y 7: Los mecanismos de protección son parte esencial de la arquitectura

Otro aprendizaje derivado de la experimentación fue el valor de incorporar mecanismos de protección, no solo de optimización.

En el Experimento 2, los timeouts de 500 ms entre Booking y Catalog no evitaron completamente la degradación bajo contención extrema, pero sí actuaron como una barrera para impedir que solicitudes lentas consumieran indefinidamente recursos del sistema. Esto es especialmente relevante en arquitecturas distribuidas, donde una degradación localizada puede propagarse si no se aísla oportunamente.

La misma lógica aplica al análisis del flujo de búsqueda: no basta con acelerar respuestas; también es necesario observar condiciones de ruptura del SLA y comportamiento bajo carga.

**Lección aprendida:**  
Una arquitectura resiliente no solo busca rendimiento alto en condiciones normales; también incorpora límites y mecanismos de contención para proteger el sistema cuando aparecen condiciones adversas.

---

## 2.9 Semanas 6 y 7: El prototipado y la arquitectura deben evolucionar en paralelo

Durante estas semanas también se trabajó en prototipos y en el ajuste de la arquitectura con base en resultados de experimentación. Esta combinación permitió entender que prototipado y diseño arquitectónico no son líneas separadas.

Los prototipos ayudaron a validar navegación, flujos y experiencia de usuario. La arquitectura y los experimentos, en cambio, ayudaron a verificar si esos flujos podían sostenerse técnicamente dentro de los atributos de calidad esperados.

Eso permitió madurar una visión más integral de la solución, donde el sistema no solo debía ser funcional y usable, sino también consistente con las restricciones técnicas y operativas del caso.

**Lección aprendida:**  
La validación funcional y la validación arquitectónica deben avanzar juntas. Una solución útil para el usuario también debe ser técnicamente viable y sostenible.

---

## 2.10 Semana 8: Consolidar entregables finales exige trazabilidad, no solo compilación

La última semana reunió el documento final de arquitectura, prototipos, guías de usuario, documentación técnica y lecciones aprendidas.

En esta etapa se hizo evidente que cerrar bien el proyecto no consiste únicamente en juntar documentos elaborados durante el curso. Lo realmente importante es consolidar una narrativa coherente entre problema, backlog, arquitectura, experimentos, prototipos y plan de continuidad.

En otras palabras, el valor del cierre estuvo en la trazabilidad: poder mostrar cómo lo trabajado desde la Semana 1 evolucionó hasta una propuesta madura y lista para transicionar a Proyecto Final II.

**Lección aprendida:**  
Un cierre sólido de proyecto depende de la capacidad de conectar todos los artefactos producidos a lo largo del proceso. La calidad del entregable final está en la coherencia acumulada, no en la cantidad de documentos.

---

## 2.11 El nivel correcto de complejidad arquitectónica también es una decisión aprendida

Viendo el proyecto de forma transversal, una lección muy importante fue aprender a no sobrediseñar.

El segundo experimento mostró que una comunicación síncrona HTTP entre Booking y Catalog, complementada con concurrencia pesimista, pooling y timeout, era suficiente para la escala validada. Esto permitió concluir que no siempre es necesario introducir patrones más complejos o arquitecturas más sofisticadas solo por parecer más “modernas”.

En el contexto del curso y del caso TravelHub, esta fue una lección de madurez: la solución más adecuada no es necesariamente la más compleja, sino la que satisface los atributos de calidad con evidencia suficiente y con un costo razonable de implementación y operación.

**Lección aprendida:**  
La arquitectura correcta es la que resuelve el problema con complejidad justificada. La sofisticación sin necesidad aumenta costo, riesgo y dificultad de mantenimiento.

---

## 2.12 Proyecto Final I dejó una base útil para Proyecto Final II

Finalmente, el aprendizaje más importante de cierre es que Proyecto Final I no debe verse como un conjunto de entregas aisladas, sino como la etapa de maduración que reduce incertidumbre para la implementación posterior.

Gracias al trabajo realizado semana a semana, el equipo termina Proyecto I con:

- entendimiento más claro del negocio,
    
- backlog refinado,
    
- arquitectura mejor sustentada,
    
- experimentos ejecutados con evidencia,
    
- prototipos funcionales,
    
- y un punto de partida más sólido para Sprint 1 de Proyecto Final II.
    

**Lección aprendida:**  
El mayor valor de Proyecto Final I está en haber reducido riesgo y aumentado claridad. Su éxito no se mide solo por los entregables de la semana 8, sino por cuánto facilita construir mejor en Proyecto Final II.

---
## 3. Síntesis de lecciones aprendidas
Semana / fase | Trabajo realizado | Lección principal | Implicación hacia Proyecto Final II
-- | -- | -- | --
Semana 1 | Acuerdos, tecnologías, acta, tablero | La alineación temprana reduce ambigüedad y reprocesos | Mantener disciplina de equipo y seguimiento en tablero
Semana 2 | EDT, hoja de trabajo, visión, estrategia de pruebas | La arquitectura debe partir del negocio, riesgos y restricciones | Implementar priorizando valor y viabilidad
Semana 3 | Escenarios de calidad, historias, velocidad | Lo funcional y lo no funcional deben integrarse en el backlog | Desarrollar sin perder de vista ASR y arquitectura
Semanas 4 y 5 | Diseño de experimentos y arquitectura detallada | Formular hipótesis medibles mejora la calidad del diseño | Seguir implementando con criterios verificables
Semanas 4 y 5 | Definición de Experimento 1 y 2 | Cada flujo crítico requiere validación específica | Medir lectura y escritura con enfoques distintos
Semanas 6 y 7 | Ejecución de experimentos | La evidencia experimental fortalece la arquitectura | Mantener medición continua en desarrollo
Semanas 6 y 7 | Resultados del Experimento 2 | La cola de latencia y la contención revelan riesgos no visibles en el promedio | Monitorear percentiles altos y hotspots de concurrencia
Semanas 6 y 7 | Ajuste de arquitectura y prototipos | Prototipado y arquitectura deben madurar de forma conjunta | Construir MVP funcional y técnicamente sostenible
Semana 8 | Consolidación final | Cerrar bien exige trazabilidad entre artefactos | Mantener coherencia entre diseño, implementación y evidencia
Proyecto transversal | Evolución de extremo a extremo | Proyecto I reduce incertidumbre para Proyecto II | Entrar a Sprint 1 con decisiones más maduras

---
## 4. Conclusiones

El recorrido del proyecto permitió confirmar que la calidad de una solución de software no depende únicamente de su diseño técnico, sino de la forma en que ese diseño se construye, valida y refina a lo largo del tiempo.

La experiencia semanal mostró una progresión clara: primero fue necesario alinear al equipo y entender el problema; luego estructurar backlog, restricciones y atributos de calidad; después diseñar y refinar la arquitectura; posteriormente validar hipótesis mediante experimentos; y finalmente consolidar la solución en forma de prototipos, documentación y plan de continuidad.

Los resultados de los experimentos reforzaron esta madurez. El primero aportó evidencia sobre optimización de lectura y comportamiento de caché; el segundo mostró que el flujo de reserva con comunicación síncrona y control de concurrencia pesimista cumple el SLA, aunque también reveló que la contención aparece en los percentiles altos y debe ser monitoreada como punto de sensibilidad. En conjunto, estos hallazgos fortalecieron la arquitectura propuesta y permitieron justificarla con mayor rigor.

En síntesis, la principal lección del Proyecto Final I es que una arquitectura bien construida no surge de una única decisión acertada, sino de un proceso iterativo en el que cada semana aporta claridad, evidencia y reducción de riesgo. Esa es precisamente la base más valiosa para afrontar con mayor solidez el Proyecto Final II.