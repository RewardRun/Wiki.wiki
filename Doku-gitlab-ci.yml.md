---
title: Doku gitlab ci.yml
---
Dokumentation zur GitLab CI/CD Pipeline (`.gitlab-ci.yml`)

Diese Dokumentation beschreibt die GitLab CI/CD Pipeline für das Projekt, wie sie im `.gitlab-ci.yml` definiert ist. Die Pipeline umfasst die Stufen `build`, `test`, `package` und `release` und verwendet Gradle für das Build- und Testmanagement.

Inhalt

1. [Pipeline-Übersicht](#pipeline-übersicht)
2. [Caching und Umgebungsvariablen](#caching-und-umgebungsvariablen)
   - [Cache](#cache)
   - [Umgebungsvariablen](#umgebungsvariablen)
3. [Stufen der Pipeline](#stufen-der-pipeline)
   - [Build](#build)
   - [Test](#test)
     - [Integrationstests](#integrationstests)
     - [Unit-Tests](#unit-tests)
   - [Package](#package)
   - [Release](#release)
4. [Bedingte Ausführungen](#bedingte-ausführungen)
5. [Zusammenfassung](#zusammenfassung)

### Pipeline-Übersicht

Die Pipeline besteht aus mehreren Stufen, die nacheinander ausgeführt werden:

- **Build**: Kompiliert den Quellcode des Projekts.
- **Test**: Führt Unit- und Integrationstests aus.
- **Package**: Erstellt das Artefakt für die Bereitstellung.
- **Release**: Baut und veröffentlicht Docker-Container.

Die einzelnen Stufen werden als Jobs innerhalb der Pipeline definiert, die jeweils spezifische Aufgaben ausführen.

### Caching und Umgebungsvariablen

#### Cache

- Der Cache wird verwendet, um Gradle-Caches und Wrapper-Dateien zu speichern. Dies ermöglicht es, Abhängigkeiten zwischen Builds wiederzuverwenden, was den Build-Prozess beschleunigt.

#### Umgebungsvariablen

- `GRADLE_OPTS`: Diese Umgebungsvariable wird gesetzt, um Gradle anzuweisen, den Daemon zu deaktivieren, was den Build-Prozess in einer CI/CD-Umgebung stabiler macht.

### Stufen der Pipeline

#### Build

- **Zweck**: Kompiliert den Quellcode des Projekts.
- **Image**: `gradle:jdk17`
- **Aktionen**:
  - Wechseln in das Verzeichnis `backend`.
  - Ausführen von `./gradlew compileJava` für den Build des Quellcodes.
- **Artefakte**:
  - Das gebaute JAR-File `rewardrun-backend-0.0.1-SNAPSHOT.jar` wird gespeichert.

#### Test

Die Pipeline führt sowohl Unit- als auch Integrationstests aus. Dies wird durch zwei separate Jobs für `integration-tests` und `unit-tests` realisiert.

##### Integrationstests

- **Zweck**: Führt Integrationstests aus, die auf die entsprechenden Testklassen abzielen.
- **Image**: `gradle:jdk17`
- **Aktionen**:
  - Wechseln in das Verzeichnis `backend`.
  - Ausführen der Integrationstests mit dem Befehl `./gradlew test --tests 'de.rewardrun_backend.rewardrun_backend.UnitTests.IntegrationTests.*'`.

##### Unit-Tests

- **Zweck**: Führt Unit-Tests aus, die auf die entsprechenden Testklassen abzielen.
- **Image**: `gradle:jdk17`
- **Aktionen**:
  - Wechseln in das Verzeichnis `backend`.
  - Ausführen der Unit-Tests mit dem Befehl `./gradlew test --tests 'de.rewardrun_backend.rewardrun_backend.UnitTests.UnitTests.*'`.

#### Package

- **Zweck**: Erstellt das Artefakt für die Bereitstellung.
- **Image**: `gradle:jdk17`
- **Aktionen**:
  - Wechseln in das Verzeichnis `backend`.
  - Ausführen von `./gradlew build` zur Erstellung des JAR-Files.
- **Artefakte**:
  - Das erstellte JAR-File wird für spätere Stufen gespeichert.

#### Release

Es gibt zwei Aufgaben für die Veröffentlichung:

1. **Release des Backend-Containers**:
   - **Zweck**: Baut und veröffentlicht das Backend-Docker-Image.
   - **Image**: `gcr.io/kaniko-project/executor:v1.23.2-debug`
   - **Aktionen**:
     - Verwendung von Kaniko, um den Container zu bauen und zu veröffentlichen.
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

2. **Release des Frontend-Containers**:
   - **Zweck**: Baut und veröffentlicht das Frontend-Docker-Image.
   - **Image**: `gcr.io/kaniko-project/executor:v1.23.2-debug`
   - **Aktionen**:
     - Verwendung von Kaniko, um den Container zu bauen und zu veröffentlichen.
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

### Bedingte Ausführungen

- Die Release-Jobs (`release-backend` und `release-frontend`) werden nur ausgeführt, wenn der Branch `main` ist.
- Diese Jobs müssen manuell ausgelöst werden, um eine Veröffentlichung zu starten.

### Zusammenfassung

Diese GitLab CI/CD Pipeline automatisiert den Build-, Test- und Release-Prozess für das Projekt. Sie nutzt Gradle für das Build-Management und Kaniko für das Container-Building und Deployment. Die Caching-Mechanismen verbessern die Performance, während die manuelle Auslösung von Release-Jobs eine kontrollierte Veröffentlichung ermöglicht.
