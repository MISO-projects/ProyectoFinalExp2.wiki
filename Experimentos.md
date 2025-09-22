# Experimento 1

## Validación de CQRS para la escalabílidad del servicio de órdenes​
Validar la hipótesis de que el patrón CQRS con arquitectura de microservicios permite satisfacer los requerimientos de escalabilidad para el servicio de órdenes, soportando un aumento temporal de la capacidad de procesamiento de 100 a 400 órdenes por minuto durante 1 hora
## Resultados  Obtenidos 

Con las pruebas de carga realizadas con K6 se obtuvieron los siguientes resultados:
### Creación de órdenes
![k6-create-orders](https://github.com/user-attachments/assets/dfd733ac-b685-43c3-a910-9272c7ca228a)

### Consulta de órdenes

![k6-query-orders](https://github.com/user-attachments/assets/6a7bdf0a-e1ca-4ac7-89dc-9f04543050ac)



## Esfuerzo total invertido 
El esfuerzo total invertido fue de 18–22 horas hombre. Las actividades incluyeron:
- Construcción de microservicios independientes para pruebas locales
- Construcción de scripts de despliegue en cloud run
- Configuración de servicio de redis en cluster de k8s
- Elaboración de scripts de prueba de carga en K6
- Análisis de resultados

## Hipótesis de diseño  asociada al experimento

### Punto de sensibilidad 
Microservicios CQRS: Comando de creación de órdenes y Consulta de órdenes​
Broker de eventos: para distribución de comandos a múltiples workers y sincronización de modelo de lectura​
Caché: para mantener tiempos de respuesta bajos en las consultas
### Historia de arquitectura asociada 

#### ASR-15​
Atributo de calidad: Escalabilidad​  
Fuente: Cliente institucional​  
Estímulo: Solicitud de creación de pedidos​  
Artefacto: Componente de órdenes​  
Ambiente: Operación normal​  
Respuesta: Creación efectiva de pedidos​  
Medida de la respuesta: Aumento temporal de la capacidad de procesamiento de pedidos de 100 pedidos/minuto a 400 pedidos/minuto durante 1 hora

#### ASR-37​

Atributo de calidad: Escalabilidad​  
Fuente: Cliente institucional​  
Estímulo: Solicitud de consulta de estado de pedido​  
Artefacto: Componente de órdenes​  
Ambiente: Operación normal​  
Respuesta: Información de estado del pedido​  
Medida de la respuesta: Aumento temporal de la capacidad de procesamiento de pedidos de 100 pedidos/minuto a 400 pedidos/minuto durante 1 hora

### Nivel de incertidumbre 
Que los microservicios para creación de órdenes y consulta de órdenes puedan escalar de forma independiente y mantener los tiempos de respuesta establecidos, la sincronización entre el modelo de escritura y el modelo de lectura tendrían una consistencia eventual que se espera pueda ser obtenida en corto tiempo. Para el servicio de consulta se introduce una caché para garantizar bajos tiempos de respuesta pero requiere una estrategia de invalidación adecuada

## Análisis de los resultados obtenidos

A continuación se indican los resultados esperados para este experimento:
- Capacidad sostenida de procesamiento de 400 órdenes por minuto durante 1 hora​
- Tiempo de respuesta para consultas de órdenes menor a 1 segundo​
- Tiempo de respuesta para creación de órdenes menor a 2 segundos​
- Escalamiento independiente de los componentes de comandos y consulta

### ¿Se confirmó la hipótesis de diseño?
Si, ya que con los resultados obtenidos en las pruebas de carga, fue posible observar:
- Tiempos de respuesta menores a dos segundos para la creación de órdenes, estando en promedio alrededor de 137.72ms
- Tiempos de respuesta menores a un segundo para la consulta de órdenes, estando en promedio alrededor de 152.06ms
- Cada servicio es capaz de escalar de forma independiente para ajustarse a los incrementos en la demanda

### Decisiones de arquitectura que favorecieron el resultado
- Utilización del patrón CQRS para separar en distintos servicios las responsabilidades de creación y consulta segregando aún más cada componente
- Construir servicios en un sistema administrado que se encargue del autoescalamiento para responder a los picos de demanda
- Tener un servicio encargado únicamente de recibir solicitudes de creación y despacharlas a un tópico de comandos
- Tener un servicio encargado de recibir los comandos de creación y almacenarlos en base de datos, para luego de esto emitir eventos para generar las proyecciones
- Tener un servicio dedicado para generar las vistas materializadas (proyecciones) de las órdenes creadas, donde se almacenan registros denormalizados para evitar joins que puedan introducir latencia
- Tener un servicio dedicado para las consultas a la vista materializada
- Utilización de un servicio de caché para reducir aún más la latencia 



# Experimento 2

## Latencia del planificador usando distancias simples (comparado con OSRM).

Validar si el cálculo de rutas para hasta 20 camiones puede terminar en menos de 5 segundos con una distancia aproximada. El objetivo es comprobar si un modelo de costo más ligero (distancias Haversine) permite cumplir el ASR04 de latencia (p95 ≤ 5 s) y, en caso de no ser suficiente, evaluar alternativas o ajustes de arquitectura. El stretch goal definido es alcanzar tiempos cercanos a 3 segundos.

## Resultados  Obtenidos 

Durante las pruebas se midieron tiempos de respuesta end to end con escenarios de 80, 120 y 150 paradas, siempre con un máximo de 20 camiones:

OSRM (baseline): p95 entre ~4 y 5 s. Cumple el SLO de ≤ 5 s, aunque está en el límite del requerimiento. La precisión de ETA es ≥95% y las rutas son totalmente realistas porque se apoyan en la red vial.

Haversine: p95 entre ~2 y 3 s, cumpliendo tanto el SLO (≤5 s) como el stretch goal (≤3 s). Sin embargo, la precisión de ETA cae a 60–70% y las rutas resultan inviables en muchos casos porque ignoran la red vial.

Conclusión: La hipótesis de que con distancias simples el planificador logra ≤ 5 s se confirmó. No obstante, se determinó que OSRM es la opción adecuada en producción porque, aunque más lento, mantiene calidad de rutas y confiabilidad de ETAs. Haversine solo se considera como modo rápido/híbrido en casos de contingencia o picos de carga.


## Esfuerzo total invertido 

El esfuerzo total invertido fue de 22–26 horas hombre. Las actividades incluyeron:

* Implementación del microservicio con cálculo Haversine vectorizado y OR-Tools.

* Ejecución de pruebas con Postman.

* Medición de métricas de latencia p50/p95/p99 y comparación de ETAs con OSRM.

* Redacción del informe y ADR de la decisión arquitectónica.

## Hipótesis de diseño  asociada al experimento

“Con distancias simples, el planificador llega en ≤ 5 s para 20 camiones.” (ASR04 – Latencia).

### Punto de sensibilidad 
Tiempo que tarda el planificador en buscar una buena solución, dominado por:

* Construcción/lectura de la matriz de costos (OSRM vs Haversine).

* Búsqueda del solver (OR‑Tools) bajo time limit.

### Historia de arquitectura asociada 

ASR04 – Latencia: Solicitud de rutas logísticas para ≤ 20 camiones; Componente de planificación de rutas; Operación normal; Respuesta: plan de rutas con p95 ≤ 5 s (stretch 3 s).

### Nivel de incertidumbre 
Media

## Análisis de los resultados obtenidos

1) ¿Se confirmó la hipótesis de diseño?
La hipótesis se confirmó: con Haversine es posible planificar ≤ 5 s (p95 ~2–3 s). Además, el baseline OSRM también cumple el SLO (p95 ~4–5 s).

2) Si se confirmó, ¿qué decisiones de arquitectura favorecieron el resultado?

* Uso de OSRM como baseline, que garantiza rutas realistas y ETAs confiables.

* Implementación de OR-Tools con time limit, que asegura soluciones factibles en ventanas temporales acotadas.

* Arquitectura en microservicios y contenedores, lo que permitió pruebas independientes y mediciones controladas.

* Definición de tácticas de precálculo/caché, control de admisión y scheduling, que serán claves para optimizar hacia el stretch goal de 3 s.

3) Si los resultados no hubieran sido favorables, ¿qué cambios haríamos?

Aunque no aplica porque se cumplió el SLO, si no hubiera sido así se habrían considerado las siguientes mejoras:

* Caché de matrices OSRM para zonas recurrentes.

* Precálculo de escenarios frecuentes en horarios valle.

* Instancias mínimas en Cloud Run para reducir cold start.

* Uso de un modo híbrido (Haversine para pre-asignación rápida y OSRM para refinamiento posterior).


