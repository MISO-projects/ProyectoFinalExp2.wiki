# Experimento 1

## Titulo del experimento 
Propósito del experimento  
## Resultados  Obtenidos 
Resumen de los resultados obtenidos, es decir, si la hipótesis de diseño se cumplió o no
## Esfuerzo total invertido 
Tiempo y horas hombre reales utilizadas para implementar el experimento

## Hipótesis de diseño  asociada al experimento

### Punto de sensibilidad 
### Historia de arquitectura asociada 
### Nivel de incertidumbre 

## Análisis de los resultados obtenidos

1- Indique si la hipótesis de diseño pudo ser confirmada o no
2- En caso de que la hipótesis se haya confirmado, explique las decisiones de arquitectura que favorecieron el resultado
3- En caso de que los resultados del experimento no hayan sido favorables, explique por qué y cuáles cambios realizaría en el diseño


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


