# Escenarios y modelos de carga

## Modelo de carga

Se utilizó principalmente un modelo de usuarios virtuales (**VUs**) mediante k6.

Los escenarios aumentan o mantienen la cantidad de usuarios virtuales dependiendo del objetivo de la prueba.

## Escenarios ejecutados

| Escenario | Carga | Duración | Objetivo |
|---|---:|---:|---|
| Baseline | 20 VUs | 5 min | Obtener línea base |
| Load | 0 → 200 VUs | 14 min | Evaluar carga esperada |
| Stress | hasta 600 VUs | 10 min | Evaluar comportamiento bajo alta presión |
| Spike | hasta 300 VUs | 4 min | Evaluar respuesta ante cambios bruscos |
| Soak | 100 VUs | 2 h | Evaluar estabilidad prolongada |
| Regression | 20 VUs | 5 min | Comparar comportamiento posterior |

## Baseline

Se ejecutaron 20 VUs durante 5 minutos.

### Objetivo

- Establecer una referencia de rendimiento.
- Medir latencia bajo carga baja.
- Verificar que el servicio funcionara correctamente antes de escenarios más exigentes.

## Load

La carga aumentó progresivamente hasta 200 VUs y posteriormente se mantuvo durante el escenario.

### Objetivo

- Representar una carga significativa.
- Identificar degradación de latencia.
- Identificar errores de conexión.

## Stress

La carga aumentó progresivamente desde 200 hasta 600 VUs.

### Objetivo

- Evaluar el comportamiento del servicio ante una carga elevada.
- Observar cambios en latencia y throughput.
- Verificar si el servicio continuaba procesando solicitudes.

## Spike

Se aumentó rápidamente la carga hasta 300 VUs y posteriormente se redujo.

### Objetivo

- Evaluar la respuesta ante incrementos bruscos.
- Observar si el servicio se recuperaba después del pico.

## Soak

Se mantuvieron 100 VUs durante 2 horas.

### Objetivo

- Evaluar estabilidad a largo plazo.
- Detectar timeouts.
- Detectar posibles acumulaciones de recursos.
- Verificar la disponibilidad del servicio después de una ejecución prolongada.

## Regression

Se ejecutaron nuevamente 20 VUs durante 5 minutos después de los demás escenarios.

### Objetivo

- Verificar el comportamiento del servicio después de las pruebas anteriores.
- Comparar la latencia y errores con la línea base.

## Matriz de rendimiento

| Escenario | VUs | Duración | p95 observado | Errores técnicos | Resultado |
|---|---:|---:|---:|---:|---|
| Baseline | 20 | 5 min | 2.34 ms | 0% | Cumple |
| Load | 200 | 14 min | 18.35 ms | 0.00867% | Cumple umbrales |
| Stress | hasta 600 | 10 min | 47.11 ms | 0% | Cumple umbrales |
| Spike | hasta 300 | 4 min | 17.00 ms | 0% | Cumple |
| Soak | 100 | 2 h | 15.52 ms* | 45.66% | No cumple |
| Regression | 20 | 5 min | 2.84 ms | 0% | Cumple |

> **Nota:** El p95 del escenario Soak corresponde a las respuestas HTTP 200. El escenario presentó además una cantidad importante de errores técnicos y timeouts.

## Scripts

Los scripts principales se encuentran en:

```text
perf/scripts/register_person_k6.js
perf/scripts/register_voter_k6.js
```

Los resultados se almacenan en:

```text
perf/results/
```

en archivos `summary-*.json`.
