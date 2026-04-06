# Analisis de resultados de performance

## Lectura ejecutiva

Las dos corridas reales ejecutadas sobre Automation Exercise pasaron sin errores HTTP, con `100%` de checks exitosos y con latencias `p95` muy por debajo de los thresholds definidos. Para el alcance del reto, la base de K6 queda funcional, prudente y con resultados legibles.

## Corridas ejecutadas

### Smoke

- Perfil: `smoke`
- Archivo: [k6-performance/results/smoke-summary.json](../../k6-performance/results/smoke-summary.json)
- Fecha UTC exportada: `2026-04-06T10:06:16.594Z`

| Metrica | Valor |
| --- | --- |
| HTTP requests | 6 |
| Iterations | 2 |
| Checks rate | 100% |
| HTTP failed rate | 0% |
| Latencia promedio | 442.87 ms |
| Latencia p90 | 727.61 ms |
| Latencia p95 | 815.28 ms |
| Latencia maxima | 902.95 ms |
| Threshold `p(95) < 2500 ms` | PASS |

Interpretacion:

- el smoke confirma disponibilidad real de los tres endpoints cubiertos
- no hubo errores ni degradacion visible
- la latencia p95 fue amplia respecto al promedio, pero aun muy saludable para un servicio publico consumido por internet

### Load basic

- Perfil: `load-basic`
- Archivo: [k6-performance/results/load-basic-summary.json](../../k6-performance/results/load-basic-summary.json)
- Fecha UTC exportada: `2026-04-06T10:06:43.981Z`

| Metrica | Valor |
| --- | --- |
| HTTP requests | 22 |
| Iterations | 14 |
| Checks rate | 100% |
| HTTP failed rate | 0% |
| Latencia promedio | 583.31 ms |
| Latencia p90 | 935.51 ms |
| Latencia p95 | 1031.33 ms |
| Latencia maxima | 1044.75 ms |
| VUs maximos | 3 |
| Threshold `p(95) < 3000 ms` | PASS |

Interpretacion:

- la API sostuvo la carga basica propuesta sin errores
- la latencia aumento frente al smoke, pero permanecio contenida y estable
- el perfil fue suficientemente prudente para una API publica y suficientemente util para evidenciar thresholds, checks, escenarios y exportacion

## Throughput aproximado

Tomando la salida de consola observada durante las corridas:

- smoke: cerca de `0.67 req/s`
- load-basic: cerca de `1.71 req/s`

Estos valores son deliberadamente bajos porque el objetivo era demostrar diseno y respeto por la API publica, no estresarla.

## Conclusiones

- el framework de performance quedo operativo
- los thresholds configurados son realistas para este contexto
- la exportacion JSON y Markdown funciona
- la base esta lista para evolucionar hacia un entorno local mas controlado como EdTech

## Limites de interpretacion

- no se evaluo un SLA del proveedor
- no se ejecutaron cargas agresivas ni de larga duracion
- los resultados pueden variar por red, nube y estado del servicio externo
