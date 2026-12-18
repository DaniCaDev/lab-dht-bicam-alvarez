# BiCIAM

[![CI Pipeline](https://github.com/DaniCaDev/lab-dht-bicam-alvarez/actions/workflows/ci-pipeline.yml/badge.svg?branch=main)](https://github.com/DaniCaDev/lab-dht-bicam-alvarez/actions/workflows/ci-pipeline.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=DaniCaDev_lab-dht-bicam-alvarez&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=DaniCaDev_lab-dht-bicam-alvarez)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=DaniCaDev_lab-dht-bicam-alvarez&metric=coverage)](https://sonarcloud.io/summary/new_code?id=DaniCaDev_lab-dht-bicam-alvarez)

Prácticas 5 y 6 de Laboratorio de Desarrollo y Herramientas · Curso 2026–2027

BiCIAM es una biblioteca Java de optimización que incluye generadores monoobjetivo y multiobjetivo. La demostración incluida ejecuta `RandomSearch` para minimizar `(x - 3)²` con candidatos enteros de −5 a 5.

## Compilación y pruebas

Se necesita un JDK 17 y Maven 3.9 o posterior.

```bash
mvn clean verify
java -jar target/biciam-1.0.0-SNAPSHOT-demo.jar
```

La prueba de ejecución debe imprimir:

```text
BiCIAM | RandomSearch | x=3 | f(x)=0.0
```

JaCoCo exige un mínimo del **80 % de cobertura de línea por clase** en `Problem`, `State`, `FactoryLoader`, `AcceptBest`, `Dominance`, `StopExecute` y `OnePointCrossover`. El informe completo está en `target/site/jacoco/index.html`.

## Calidad y seguridad

```bash
mvn clean verify -Pquality,dependency-audit
```

| Herramienta | Informe en `target/` |
| --- | --- |
| JaCoCo | `site/jacoco/index.html` y `site/jacoco/jacoco.xml` |
| JUnit 5 | `surefire-reports/` |
| PMD | `pmd.xml` |
| Checkstyle | `checkstyle-result.xml` |
| SpotBugs y FindSecBugs | `spotbugsXml.xml` |
| OWASP Dependency-Check | `dependency-check-report.html`, `.json` y `.sarif` |

El perfil `quality` conserva los avisos de PMD y Checkstyle para su revisión y hace fallar el build si SpotBugs o FindSecBugs encuentran un aviso de prioridad alta. El perfil `dependency-audit` consulta NVD y el catálogo KEV de CISA y falla si detecta una vulnerabilidad con CVSS igual o superior a 7. La primera descarga de NVD puede tardar varios minutos.

## Integración continua

El flujo [CI Pipeline](.github/workflows/ci-pipeline.yml) de GitHub Actions se ejecuta en cada *push* a `main` y en cada *pull request* hacia `main`. Cada etapa solo empieza si las anteriores han terminado bien.

| Etapa | Qué hace | Falla si… |
| --- | --- | --- |
| A · Build & Unit Test | `mvn clean verify`: compila y ejecuta las pruebas JUnit 5 | Falla una prueba o no se alcanza la cobertura mínima |
| B · Quality & Security Analysis | `mvn clean verify -Pquality,dependency-audit`: JaCoCo, PMD, Checkstyle, SpotBugs y OWASP Dependency-Check | SpotBugs encuentra un aviso de prioridad alta u OWASP una vulnerabilidad con CVSS ≥ 7 |
| C · SonarCloud Scan | Sube a SonarCloud la cobertura de JaCoCo y los informes de la etapa B, y espera al Quality Gate | El Quality Gate no se aprueba |
| D · Artefacto .jar | Genera los JAR, comprueba que la demostración se ejecuta y los publica como artefacto `biciam-jar` | No se genera el JAR o la demostración no devuelve el resultado esperado |

Los informes de cada ejecución se descargan desde la página de la ejecución en la pestaña **Actions**: `pruebas-junit`, `informes-calidad-seguridad` y `biciam-jar`.

## Documentación

```bash
doxygen Doxyfile
```

La documentación se abre en `target/doxygen/html/index.html`. El flujo [Documentación y Docker](.github/workflows/calidad.yml) la genera en cada *push* a `main` y la adjunta como artefacto `documentacion-biciam`.

## Docker

Con el motor Docker en marcha:

```bash
bash scripts/docker-demo.sh
```

El script construye `biciam:practica5`, ejecuta el contenedor y verifica la salida de la demostración. Desde PowerShell, los comandos equivalentes son `docker build -t biciam:practica5 .` y `docker run --rm biciam:practica5`.

## SonarQube Cloud

La etapa C del [CI Pipeline](.github/workflows/ci-pipeline.yml) publica la cobertura de JaCoCo y los resultados de los analizadores en SonarQube Cloud. Necesita el secreto `SONAR_TOKEN` y las variables `SONAR_ORGANIZATION` y `SONAR_PROJECT_KEY` en GitHub Actions. La integración usa análisis mediante CI, así que el análisis automático de SonarQube Cloud debe estar desactivado.

Los hallazgos confirmados por Dependency-Check se importan como incidencias externas asociadas a `pom.xml`. Los informes originales se conservan en el artefacto `informes-calidad-seguridad`.

## Evidencias del pipeline

| Ejecución | Resultado | Enlace |
| --- | --- | --- |
| PR #8 · implementación del pipeline | Las cuatro etapas en verde y el JAR publicado como artefacto | [Ver ejecución](https://github.com/DaniCaDev/lab-dht-bicam-alvarez/actions/runs/50340324517) |
| PR #9 · fallo de prueba simulado en `ProblemTest` | La etapa A falla y B, C y D no se ejecutan | [Ver ejecución](https://github.com/DaniCaDev/lab-dht-bicam-alvarez/actions/runs/50341441607) |
