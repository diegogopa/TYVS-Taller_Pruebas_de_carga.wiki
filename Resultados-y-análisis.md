# Resultados y análisis

## Resumen

Las pruebas mostraron un comportamiento estable durante las pruebas de corta duración y carga elevada, pero se presentó una degradación importante durante la prueba de resistencia de dos horas.

## Baseline

**20 VUs durante 5 minutos**

### Resultados

- Solicitudes: **4,277,198**
- Throughput: **14,257 req/s**
- p95: **2.34 ms**
- Errores técnicos: **0%**
- Resultados de negocio inesperados: **0%**

El escenario cumplió los thresholds definidos.

Este resultado establece una referencia de baja latencia para comparar los demás escenarios.

## Load

**200 VUs durante 14 minutos**

### Resultados

- Solicitudes: **12,479,303**
- Throughput: **14,856 req/s**
- p95: **18.35 ms**
- Tiempo máximo: **1064.86 ms**
- Errores técnicos: **1,082**
- Porcentaje de errores técnicos: **0.00867%**
- Resultados de negocio inesperados: **0%**

Durante la ejecución aparecieron mensajes:

```text
connectex: No connection could be made because the target machine actively refused it
```

Aunque se produjeron 1,082 errores técnicos, el porcentaje permaneció por debajo del threshold del 1%.

El origen exacto del rechazo de conexiones no se pudo determinar únicamente con esta prueba, por lo que se documentó como un defecto abierto.

## Stress

**Hasta 600 VUs durante 10 minutos**

### Resultados

* Solicitudes: **8,067,319**
* Throughput: **13,445.5 req/s**
* p95: **47.11 ms**
* Errores técnicos: **0%**

El aumento de carga produjo un incremento de la latencia respecto al baseline, pero no se observaron errores técnicos durante la ejecución.

## Spike

**Hasta 300 VUs durante 4 minutos**

### Resultados

* Solicitudes: **3,706,585**
* Throughput: **15,444 req/s**
* p95: **17.00 ms**
* Errores técnicos: **0%**

El servicio procesó el incremento brusco de carga sin presentar errores técnicos.

Los resultados de negocio aparecieron como `DUPLICATED` debido a la reutilización de identificadores entre ejecuciones. Esto corresponde a un comportamiento esperado de los datos y no a un error técnico del servicio.

## Soak

**100 VUs durante 2 horas**

Este fue el escenario con el comportamiento más importante.

### Resultados

* Solicitudes: **47,889,811**
* Throughput: **6,651 req/s**
* p95 de respuestas HTTP 200: **15.52 ms**
* Tiempo máximo: **5473 ms**
* Errores técnicos: **21,866,707**
* Porcentaje de errores técnicos: **45.66%**

Aproximadamente después de **36 minutos** comenzaron a aparecer timeouts.

Al finalizar la prueba, inicialmente el endpoint de health no estaba disponible:

```text
localhost:8080
```

Posteriormente el servicio pudo recuperarse/reiniciarse y una prueba de regresión volvió a funcionar correctamente.

Durante la investigación también se observó un proceso Java asociado al backend con aproximadamente **4.39 GB de memoria privada** y un elevado tiempo acumulado de CPU.

Estos datos constituyen evidencia de degradación durante la ejecución prolongada, pero no permiten afirmar por sí solos que exista una fuga de memoria o establecer una causa raíz definitiva.

## Regression

**20 VUs durante 5 minutos**

### Resultados

* Solicitudes: **3,773,003**
* Throughput: **12,576.7 req/s**
* p95: **2.84 ms**
* Errores técnicos: **0%**
* Resultados válidos: **100%**

La prueba volvió a presentar tiempos de respuesta bajos y ningún error técnico.

Esto demuestra que el servicio pudo volver a operar correctamente después de la ejecución prolongada.

## Comparación

| Escenario  |       p95 |  Errores |
| ---------- | --------: | -------: |
| Baseline   |   2.34 ms |       0% |
| Load       |  18.35 ms | 0.00867% |
| Stress     |  47.11 ms |       0% |
| Spike      |  17.00 ms |       0% |
| Soak       | 15.52 ms* |   45.66% |
| Regression |   2.84 ms |       0% |

> **Nota:** El p95 corresponde a las respuestas HTTP 200.

## Interpretación

El comportamiento del sistema no estuvo limitado principalmente por la latencia durante las pruebas de corta duración.

El problema más importante apareció durante la ejecución prolongada. La cantidad de errores técnicos aumentó considerablemente durante el Soak y el servicio dejó de estar disponible temporalmente.

Por esto, la duración de la prueba y la estabilidad de los recursos son aspectos que deben investigarse antes de considerar el sistema estable para cargas prolongadas.

## Observabilidad

Se utilizó el endpoint:

```text
/actuator/health
```

para verificar la disponibilidad del servicio antes y después de las pruebas.

Durante la prueba Soak se utilizó además información del proceso Java para observar consumo de memoria y CPU.

Como mejora futura sería conveniente registrar de manera sistemática métricas de:

* CPU
* Memoria
* Garbage Collection
* Hilos
* Conexiones JDBC
* HikariCP
* `http.server.requests`
* Tiempo de respuesta de la base de datos

Esto permitiría correlacionar directamente las métricas de k6 con las métricas internas del servidor.
