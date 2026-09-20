# Taller de Pruebas de Carga y Rendimiento

## Integrantes

- Diego Alejandro Gómez
- Agregar demás integrantes si corresponde

## Descripción del proyecto

Este proyecto corresponde al desarrollo y evaluación de pruebas de carga y rendimiento sobre un servicio web desarrollado con **Spring Boot**, utilizando **k6** como herramienta principal de pruebas.

El sistema bajo prueba corresponde a un servicio de registro de personas expuesto mediante el endpoint:

`POST /register`

El objetivo del taller es evaluar cómo se comporta el servicio ante diferentes niveles y patrones de carga, identificando problemas de rendimiento, errores técnicos y posibles oportunidades de mejora.

## Objetivo

Diseñar, ejecutar y analizar pruebas de rendimiento de tipo:

- Baseline
- Load
- Stress
- Spike
- Soak
- Regression

Además, se implementó automatización mediante **GitHub Actions**, permitiendo ejecutar una prueba de rendimiento básica y verificar automáticamente los resultados.

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| Java | Lenguaje de desarrollo |
| Spring Boot 2.7.18 | Backend |
| Maven | Compilación y gestión del proyecto |
| H2 | Base de datos utilizada durante las pruebas |
| k6 | Pruebas de carga y rendimiento |
| Git/GitHub | Control de versiones |
| GitHub Actions | Automatización CI |

## Estructura principal

```text
registraduria/
├── pom.xml
└── src/

perf/
├── data/
├── results/
├── scripts/
│   ├── register_person_k6.js
│   └── register_voter_k6.js
├── lab/
└── ci/

.github/
└── workflows/
    └── perf.yml

defectos.md
README.md