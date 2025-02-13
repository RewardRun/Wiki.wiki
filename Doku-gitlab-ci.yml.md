---
title: Doku gitlab ci.yml
---



# Dokumentation zur GitLab CI/CD Pipeline (`.gitlab-ci.yml`)

Diese Dokumentation beschreibt die GitLab CI/CD Pipeline für das Projekt, wie sie in der `.gitlab-ci.yml` definiert ist. Die Pipeline umfasst die Stufen `build`, `test` und `release` und verwendet Gradle für das Build- und Testmanagement.

## Inhalt

1. [Pipeline-Übersicht](#pipeline-übersicht)
2. [Caching und Umgebungsvariablen](#caching-und-umgebungsvariablen)
   - [Cache](#cache)
   - [Umgebungsvariablen](#umgebungsvariablen)
3. [Stufen der Pipeline](#stufen-der-pipeline)
   - [Build](#build)
   - [Test](#test)
     - [Integrationstests](#integrationstests)
     - [Unit-Tests](#unit-tests)
   - [Release](#release)
     - [Release des Backend-Containers](#release-des-backend-containers)
     - [Release des Frontend-Containers](#release-des-frontend-containers)
4. [Bedingte Ausführungen](#bedingte-ausführungen)
5. [Zusammenfassung](#zusammenfassung)


## Pipeline-Übersicht

Die Pipeline besteht aus mehreren Stufen, die nacheinander ausgeführt werden:

- **Build**: Baut den Quellcode und erstellt ein Artefakt.
- **Test**: Führt Unit- und Integrationstests aus.
- **Release**: Erstellt und veröffentlicht die Docker-Images für das Backend und Frontend.

Die einzelnen Stufen werden als Jobs innerhalb der Pipeline definiert, die jeweils spezifische Aufgaben ausführen.

## Caching und Umgebungsvariablen

### Cache

- Der Cache wird verwendet, um Gradle-Caches und Wrapper-Dateien zu speichern. Dies ermöglicht es, Abhängigkeiten zwischen Builds wiederzuverwenden, was den Build-Prozess beschleunigt.

### Umgebungsvariablen

- `GRADLE_OPTS`: Diese Umgebungsvariable wird gesetzt, um Gradle anzuweisen, den Daemon zu deaktivieren, was den Build-Prozess in einer CI/CD-Umgebung stabiler macht.

## Stufen der Pipeline

### Build

- **Zweck**: Kompiliert den Quellcode und erstellt ein JAR-Artefakt.
- **Image**: `gradle:jdk17`
- **Aktionen**:
  - Wechseln in das Verzeichnis `backend`.
  - Ausführen von `./gradlew build` zur Erstellung des JAR-Files.
- **Artefakte**:
  - Das erstellte JAR-File `rewardrun-backend-0.0.1-SNAPSHOT.jar` wird gespeichert.

### Test

Die Pipeline führt sowohl Unit- als auch Integrationstests aus. Dies wird durch zwei separate Jobs für `integration-tests` und `unit-tests` realisiert.

#### Integrationstests

- **Zweck**: Führt Integrationstests aus, die auf die entsprechenden Testklassen abzielen.
- **Image**: `gradle:jdk17`
- **Aktionen**:
  - Wechseln in das Verzeichnis `backend`.
  - Ausführen der Integrationstests mit dem Befehl `./gradlew test --tests 'de.rewardrun_backend.rewardrun_backend.UnitTests.IntegrationTests.*'`.

#### Unit-Tests

- **Zweck**: Führt Unit-Tests aus, die auf die entsprechenden Testklassen abzielen.
- **Image**: `gradle:jdk17`
- **Aktionen**:
  - Wechseln in das Verzeichnis `backend`.
  - Ausführen der Unit-Tests mit dem Befehl `./gradlew test --tests 'de.rewardrun_backend.rewardrun_backend.UnitTests.UnitTests.*'`.

### Release

Es gibt zwei Aufgaben für die Veröffentlichung: eine für das Backend und eine für das Frontend.

#### Release des Backend-Containers

- **Zweck**: Baut und veröffentlicht das Backend-Docker-Image.
- **Image**: `gcr.io/kaniko-project/executor:v1.23.2-debug`
- **Aktionen**:
  - Verwendung von Kaniko, um das Backend-Docker-Image zu bauen und zu veröffentlichen.
  - Das Image wird mit dem Tag `backend` versehen.
- **Bedingungen**:
  - Wird nur ausgeführt, wenn der Branch `main` ist.
  - Der Job muss manuell ausgelöst werden.

```yaml
release-backend:
  stage: release
  image:
    name: gcr.io/kaniko-project/executor:v1.23.2-debug
    entrypoint: [""]
  script:
    - /kaniko/executor
      --context "${CI_PROJECT_DIR}/backend"
      --dockerfile "${CI_PROJECT_DIR}/backend/Dockerfile"
      --destination "${CI_REGISTRY_IMAGE}:backend"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
    - when: manual
```
#### Release des Frontend-Containers

- **Zweck**: Baut und veröffentlicht das Frontend-Docker-Image.
- **Image**: `gcr.io/kaniko-project/executor:v1.23.2-debug`
- **Aktionen**:
  - Verwendung von Kaniko, um das Frontend-Docker-Image zu bauen und zu veröffentlichen.
  - Das Image wird mit dem Tag `frontend` versehen.
- **Bedingungen**:
  - Wird nur ausgeführt, wenn der Branch `main` ist.
  - Der Job muss manuell ausgelöst werden.

```yaml
release-frontend:
  stage: release
  image:
    name: gcr.io/kaniko-project/executor:v1.23.2-debug
    entrypoint: [""]
  script:
    - /kaniko/executor
      --context "${CI_PROJECT_DIR}/frontend"
      --dockerfile "${CI_PROJECT_DIR}/frontend/Dockerfile"
      --destination "${CI_REGISTRY_IMAGE}:frontend"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
    - when: manual
```
## Bedingte Ausführungen

Die Jobs für das Erstellen und Veröffentlichen der Docker-Images (Backend und Frontend) werden nur ausgeführt, wenn der Branch `main` ist und müssen manuell ausgelöst werden.

## Zusammenfassung

Diese GitLab CI/CD Pipeline automatisiert den Build, das Testen und die Veröffentlichung von Backend- und Frontend-Docker-Images. Die Pipeline verwendet Gradle für das Build- und Testmanagement und Kaniko für das Erstellen und Veröffentlichen der Docker-Images.
