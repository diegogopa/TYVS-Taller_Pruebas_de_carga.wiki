# Ejecución y automatización

## Ejecución local

El servicio se puede iniciar desde la carpeta `registraduria` mediante Maven:

```powershell
cd registraduria
mvn -DskipTests spring-boot:run
```

Una vez iniciado el servicio se puede comprobar su estado mediante:

```powershell
curl.exe -s "http://localhost:8080/actuator/health"
```

## Ejecución de k6

Las pruebas se ejecutan desde la raíz del proyecto.

Ejemplo:

```powershell
k6 run perf/scripts/register_person_k6.js
```

También pueden configurarse variables de entorno:

```powershell
k6 run perf/scripts/register_person_k6.js `
  --env BASE_URL=http://localhost:8080 `
  --env SCENARIO=baseline
```

## Resultados

Cada ejecución genera un resumen JSON dentro de:

```text
perf/results/
```

Los archivos permiten conservar evidencia de las métricas obtenidas.

## Integración continua

Se implementó un workflow de GitHub Actions ubicado en:

```text
.github/workflows/perf.yml
```

El workflow realiza las siguientes actividades:

1. Descarga el repositorio.
2. Configura Java 17.
3. Compila el proyecto con Maven.
4. Inicia el servicio Spring Boot.
5. Comprueba que `/actuator/health` responda correctamente.
6. Instala k6.
7. Ejecuta una prueba baseline.
8. Ejecuta una prueba adicional de verificación de negocio.
9. Publica los resultados como artefactos.

## Ejecución del workflow

El workflow puede ejecutarse manualmente mediante:

```text
GitHub → Actions → perf-tests → Run workflow
```

La ejecución final fue completada correctamente y el workflow terminó en estado exitoso.

## Thresholds

Los thresholds definidos en los scripts permiten que k6 marque una ejecución como fallida cuando se superan los límites establecidos.

Esto permite utilizar las pruebas de rendimiento como un mecanismo de control automático.

## Artefactos

GitHub Actions publica los resultados generados por k6 como:

```text
perf-results
```

Esto permite consultar posteriormente los resultados de la ejecución de CI.
