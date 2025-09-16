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

Validar si la arquitectura del componente de planificación de rutas puede generar planes para hasta 20 camiones con p95 ≤ 5 s en operación normal (ASR de latencia). Se parte de un baseline con OSRM (rutas y matrices sobre red vial real). Si no cumple el SLO, se evalúa Haversine como alternativa más ligera para estimar costos. Se mide impacto en p95/p99 y calidad (error de ETA vs OSRM) para justificar un modo "rápido" u híbrido, priorizando el SLO (stretch goal: 3 s). 

## Resultados  Obtenidos 

* Latencia (p95)

OSRM: ~4–5 s → Cumple ≤ 5 s (cerca del stretch de 3 s).

Haversine: ~2–3 s → Cumple ≤ 5 s y cumple stretch (≤ 3 s).

* Calidad de rutas/ETA

OSRM: ALTA, rutas realistas de red vial, ETA ≥ 95% (vs referencia).

Haversine: BAJA, "línea recta" (no respeta restricciones viales), ETA ~60–70%.

* Decisión

Adoptar OSRM como ruta por defecto (cumple SLO con calidad).

Haversine queda como modo "rápido/híbrido" bajo feature flag, solo si se requiere bajar p95/p99 en picos o como graceful degradation.

**Conclusión:** La hipótesis de diseño (“con distancias simples el planificador llega en ≤ 5 s para 20 camiones”) se confirma, pero no es necesaria como estrategia principal porque OSRM ya cumple el SLO con mayor calidad.


## Esfuerzo total invertido 
Tiempo y horas hombre reales utilizadas para implementar el experimento

## Hipótesis de diseño  asociada al experimento

“Con distancias simples, el planificador llega en ≤ 5 s para 20 camiones.” (ASR04 – Latencia).

### Punto de sensibilidad 
Tiempo que tarda el planificador en buscar una buena solución, dominado por:

Construcción/lectura de la matriz de costos (OSRM vs Haversine).

Búsqueda del solver (OR‑Tools) bajo time limit.

### Historia de arquitectura asociada 

ASR04 – Latencia: Solicitud de rutas logísticas para ≤ 20 camiones; Componente de planificación de rutas; Operación normal; Respuesta: plan de rutas con p95 ≤ 5 s (stretch 3 s).

### Nivel de incertidumbre 
Media

## Análisis de los resultados obtenidos

1) ¿Se confirmó la hipótesis de diseño?
Sí. Con distancias simples (Haversine) se logra p95 ~2–3 s (≤ 5 s). Sin embargo, el baseline OSRM también cumple el SLO (~4–5 s) y ofrece calidad muy superior (rutas factibles y ETAs precisas). Por ello no se adopta Haversine como estrategia principal.

2) Si se confirmó, ¿qué decisiones de arquitectura favorecieron el resultado?

Baseline sobre OSRM para matrices/rutas en red vial real + solver (OR‑Tools) con time limit, lo que entrega soluciones factibles dentro de la ventana de ≤ 5 s.

Microservicio dedicado de planificación (contenedor) con orientación a réplicas y medición de p50/p95 y recursos, tal como se modela en el documento.

Tácticas recomendadas del documento que ayudan a sostener/recortar latencia hacia el stretch de 3 s:

Precálculo y caché de matrices (por zonas/rutas frecuentes).

Control de admisión (rechazar >20 vehículos o >150 puntos para proteger p95).

Scheduling predecible (1 worker por solicitud; priorizar peticiones pequeñas).

Ejecución y pruebas alineadas con el documento: Python 3.x + OR‑Tools + NumPy, contenedores en Cloud Run, y Postman para mediciones E2E, con tres tamaños de instancia de puntos (≈80/120/150) y ≤20 camiones.

3) Si los resultados no hubieran sido favorables, ¿qué cambios haríamos?
(No aplica, el SLO se cumplió). Aun así, de cara al stretch de 3 s sin perder calidad:

Caché/matrices OSRM (tablas) por zona y ventanas temporales; precálculo en horas valle.

Instancias mínimas para mitigar cold starts del contenedor (mencionado como riesgo en el documento).

Modo híbrido: si OSRM excede el SLO en picos, degradar selectivamente a Haversine para una pre‑asignación rápida y refinar luego con OSRM donde importe la precisión del ETA.


