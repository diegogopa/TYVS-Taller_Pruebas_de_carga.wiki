# Plan de pruebas

## Objetivo

Evaluar el comportamiento del endpoint `POST /register` bajo diferentes niveles de concurrencia y duración, buscando identificar degradación del rendimiento, errores técnicos y problemas de estabilidad.

## Endpoint evaluado

```text
POST http://localhost:8080/register
```

## Respuestas de negocio

El servicio puede responder diferentes resultados dependiendo de los datos enviados:

* `VALID`
* `DUPLICATED`
* `INVALID`
* `UNDERAGE`
* `DEAD`
* `INVALID_AGE`

`DUPLICATED` corresponde a una respuesta válida del dominio y no se considera por sí misma un error técnico.

## Métricas principales

### Latencia

Se analizaron principalmente:

* p95
* p99
* Tiempo máximo de respuesta

### Throughput

Cantidad de solicitudes procesadas por segundo.

### Errores técnicos

Se consideran errores técnicos aquellos relacionados con:

* Problemas de conexión.
* Timeouts.
* Imposibilidad de procesar una solicitud.

### Resultado de negocio

Permite verificar que las respuestas del sistema correspondan con el resultado esperado para los datos utilizados.

## Criterios de aceptación

| Métrica                           |   Umbral |
| --------------------------------- | -------: |
| Error HTTP/técnico                |     < 1% |
| p95 para respuestas HTTP 200      | < 300 ms |
| p99 para respuestas HTTP 200      | < 800 ms |
| Resultados de negocio inesperados |     < 1% |

## Ambiente de prueba

* Sistema bajo prueba: Spring Boot
* Puerto: `8080`
* Base de datos: H2
* Generador de carga: k6
* Sistema operativo: Windows 11
* Automatización: GitHub Actions
* Java utilizado en CI: Java 17

## Datos de prueba

Los scripts utilizan datos parametrizados y generan identificadores para realizar las solicitudes.

Durante las pruebas se identificó que al repetir ejecuciones utilizando los mismos rangos de identificadores se podían obtener respuestas `DUPLICATED`.

Para evitar este comportamiento en CI se utilizaron diferentes valores de `ID_BASE`.

## Riesgos identificados

Durante la ejecución se tuvieron en cuenta:

* Saturación del servicio.
* Rechazo de conexiones.
* Timeouts.
* Acumulación de recursos durante pruebas prolongadas.
* Reutilización de identificadores.
* Diferencias entre una ejecución local y una ejecución automatizada en CI.
