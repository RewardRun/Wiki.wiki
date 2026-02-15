# Dokumentation zur CI/CD Pipeline (GitHub Actions)

Diese Dokumentation beschreibt die GitHub Actions CI/CD Pipelines für das RewardRun-Projekt. Die Pipelines sind in separate Workflows für Backend und Frontend aufgeteilt und umfassen Build, Test, Security Scanning, Versioning und Release-Management.

## Inhalt

1. [Übersicht](#übersicht)
2. [Backend-Workflows](#backend-workflows)
   - [Build und Test Workflow](#build-und-test-workflow)
   - [Versioning Workflow](#versioning-workflow-backend)
   - [Security Check Workflow](#security-check-workflow)
   - [Workflow Cleanup](#workflow-cleanup)
3. [Frontend-Workflows](#frontend-workflows)
   - [Deploy Workflow](#deploy-workflow)
   - [Versioning Workflow](#versioning-workflow-frontend)
   - [Issue Management Workflow](#issue-management-workflow)
4. [Zusammenfassung](#zusammenfassung)

---

## Übersicht

Das Projekt verwendet **GitHub Actions** für CI/CD und besteht aus zwei separaten Repositories:
- **RewardRun/Backend** (Java/Spring Boot)
- **RewardRun/Frontend** (TypeScript/Next.js)

Jedes Repository hat eigene Workflows für:
-  Automatisiertes Bauen und Testen
-  Docker Image Erstellung und Veröffentlichung
-  Automatisches Versioning
-  Security Scanning
-  Release-Management

---

## Backend-Workflows

### Build und Test Workflow

**Datei:** `.github/workflows/buildingBackend.yml`  
**Name:** Test Backend

#### Trigger-Events
- `push` auf `main` oder `develop` Branch (nur bei Änderungen in `src/**` oder `gradle/**`)
- `pull_request` auf `main` oder `develop` Branch
- `workflow_dispatch` (manuelle Ausführung)

#### Jobs

##### 1. Build Backend
**Zweck:** Kompiliert das Backend und bereitet Artefakte vor

**Schritte:**
- Checkout des Repositories
- Setup JDK 17 (Temurin Distribution)
- Gradle Dependency Caching
- Ausführung von `./gradlew assemble --no-daemon`
- Bereinigung temporärer Build-Dateien

**Image:** `ubuntu-latest`

##### 2. Unit Tests
**Zweck:** Führt Unit-Tests aus

**Abhängigkeiten:** Benötigt erfolgreichen `build-backend` Job

**Schritte:**
- Checkout des Repositories
- Setup JDK 17
- Wiederherstellen des Gradle Cache
- Ausführung: `./gradlew test --tests 'de.rewardrun_backend.UnitTests.*' --no-daemon`

##### 3. Integration Tests
**Zweck:** Führt Integrationstests aus (läuft parallel zu Unit Tests)

**Abhängigkeiten:** Benötigt erfolgreichen `build-backend` Job

**Schritte:**
- Checkout des Repositories
- Setup JDK 17
- Wiederherstellen des Gradle Cache
- Ausführung: `./gradlew test --tests 'de.rewardrun_backend.IntegrationTests.*' --no-daemon`

##### 4. Release (Build & Push Docker Image)
**Zweck:** Erstellt und veröffentlicht Docker Image im GitHub Container Registry

**Abhängigkeiten:** Benötigt erfolgreiche `unit-tests` und `integration-tests`

**Bedingungen:**
- Läuft nur auf `main` Branch ODER
- Bei manueller Ausführung (`workflow_dispatch`) auf `develop` Branch

**Schritte:**
1. Checkout mit vollständiger Git-Historie (`fetch-depth: 0`)
2. Setup JDK 17
3. Build JAR: `./gradlew assemble --no-daemon`
4. Login zu GitHub Container Registry (ghcr.io)
5. Abrufen des neuesten Git-Tags für Versioning
6. Build und Push des Docker Images mit Tags:
   - `ghcr.io/rewardrun/backend:latest`
   - `ghcr.io/rewardrun/backend:<version-tag>`
7. Anhängen der JAR-Datei an GitHub Release
8. Aufräumen der Build-Artefakte

**Docker Registry:** `ghcr.io/rewardrun/backend`

---

### Versioning Workflow (Backend)

**Datei:** `.github/workflows/versioning.yml`  
**Name:** Versioning

#### Trigger-Events
- `pull_request` mit Event-Type `closed`

#### Berechtigungen
- `contents: write` (für Git-Tag-Erstellung)

#### Jobs

##### 1. Verify Merge
**Zweck:** Überprüft, ob der PR tatsächlich gemerged wurde

**Outputs:**
- `merged`: Boolean, ob PR gemerged wurde
- `pull_request_exists`: Boolean, ob PR existiert

##### 2. Fetch PR Information
**Zweck:** Extrahiert den PR-Titel zur Bestimmung des Version-Bump-Types

**Abhängigkeiten:** Läuft nur wenn PR existiert und gemerged wurde

**Outputs:**
- `pr_title`: Titel des Pull Requests

##### 3. Get Latest Version
**Zweck:** Ruft den neuesten Git-Tag ab

**Abhängigkeiten:** Läuft nur wenn PR existiert und gemerged wurde

**Outputs:**
- `latest_tag`: Neuester Git-Tag (Standard: `v0.0.0`)

##### 4. Calculate Next Version
**Zweck:** Berechnet die nächste Version basierend auf dem PR-Titel

**Logik:**
- PR-Titel enthält "**patch**" → Patch-Version erhöhen (z.B. v1.0.0 → v1.0.1)
- PR-Titel enthält "**minor**" → Minor-Version erhöhen (z.B. v1.0.0 → v1.1.0)
- PR-Titel enthält "**major**" → Major-Version erhöhen (z.B. v1.0.0 → v2.0.0)

**Beispiel:** PR-Titel "Add new feature [minor]" würde Minor-Version erhöhen

##### 5. Create Git Tag
**Zweck:** Erstellt und pusht den neuen Git-Tag

---

### Security Check Workflow

**Datei:** `.github/workflows/semgrep.yml`  
**Name:** Security Check

#### Trigger-Events
- `workflow_dispatch` (manuelle Ausführung)
- `pull_request` (bei jedem PR)
- `push` auf alle Branches (bei Änderungen an `.github/workflows/semgrep.yml`)
- `schedule`: Täglich um 12:54 UTC (cron: `54 12 * * *`)

#### Tool
**Semgrep** - Open-Source Static Analysis Tool

#### Jobs

##### Semgrep Scan
**Zweck:** Führt Security-Scanning aus

**Container:** `semgrep/semgrep`

**Schritte:**
1. Checkout des Repositories
2. Semgrep CI-Scan mit Rulesets:
   - `p/security-audit` (Sicherheits-Audit)
   - `p/secrets` (Secret Detection)

**Umgebungsvariablen:**
- `SEMGREP_APP_TOKEN`: Authentifizierungs-Token (aus Secrets)

**Berechtigungen:**
- `contents: read`

---

### Workflow Cleanup

**Datei:** `.github/workflows/workflowCleanUp.yml`  
**Name:** Cleanup Old Workflow Runs

#### Trigger-Events
- `workflow_dispatch` (manuelle Ausführung)
- `schedule`: Täglich um 23:00 UTC (cron: `0 23 * * *`)

#### Zweck
Löscht alte Workflow-Run-Artefakte automatisch, um Speicherplatz zu sparen.

#### Konfiguration
- **Behält die 15 neuesten Runs** pro Workflow
- Löscht nur abgeschlossene Runs (nicht in-progress oder queued)

#### Schritte
1. Authentifizierung mit GitHub CLI (benötigt `WORKFLOW_TOKEN` Secret)
2. Abrufen aller aktiven Workflows
3. Identifizierung alter Runs (älter als die neuesten 15)
4. Automatisches Löschen der alten Runs

---

## Frontend-Workflows

### Deploy Workflow

**Datei:** `.github/workflows/deploy.yml`  
**Name:** Deploy Frontend

#### Trigger-Events
- `workflow_dispatch` (manuelle Ausführung)
- `push` auf alle Branches (`main`, `develop`, `**`)
- `pull_request` auf alle Branches

#### Jobs

##### Build and Release Frontend
**Zweck:** Baut, testet und deployed das Frontend

**Schritte:**
1. **Checkout** mit vollständiger Historie (`fetch-depth: 0`)
2. **Setup Node.js 20**
3. **Install Dependencies**: `npm install --frozen-lockfile`
4. **Build Frontend**: `npm run build:prod`
5. **Login zu GitHub Container Registry**
6. **Abrufen des neuesten Git-Tags**
7. **Build und Push Production Docker Image**
   - Context: Root-Verzeichnis
   - Dockerfile: `./Dockerfile`
   - Build-Args:
     ```
     NEXT_PUBLIC_KEYCLOAK_URL=https://auth.rewardrun.de
     NEXT_PUBLIC_KEYCLOAK_REALM=rewardrun
     NEXT_PUBLIC_KEYCLOAK_CLIENT_ID=rewardrun-frontend
     NEXT_PUBLIC_API_URL_CLIENT=https://backend.rewardrun.de/api/v1
     NEXT_PUBLIC_API_URL_SERVER=http://backend:8080/api/v1
     NEXT_PUBLIC_QR_CODE_URL=https://www.rewardrun.de/
     ```
   - Tags:
     - `ghcr.io/rewardrun/frontend:latest`
     - `ghcr.io/rewardrun/frontend:<version-tag>`

8. **Build und Push Local Dev Image** (nur auf `develop` Branch)
   - Build-Args mit localhost URLs:
     ```
     NEXT_PUBLIC_KEYCLOAK_URL=http://localhost:8443
     NEXT_PUBLIC_API_URL_CLIENT=http://localhost:8081/api/v1
     ...
     ```
   - Tag: `ghcr.io/rewardrun/frontend:local`

9. **Create GitHub Release** (nur auf `main` oder bei `workflow_dispatch`)
   - Verwendet neuesten Git-Tag
   - Generiert automatisch Release Notes

**Docker Registry:** `ghcr.io/rewardrun/frontend`

---

### Versioning Workflow (Frontend)

**Datei:** `.github/workflows/versioning.yml`  
**Name:** Versioning After Pull Request Closed

#### Funktionsweise
Identisch zum Backend-Versioning Workflow (siehe [Versioning Workflow Backend](#versioning-workflow-backend))

#### Besonderheiten
- Separate Versioning für Frontend-Repository
- Gleiche Logik für Version-Bump basierend auf PR-Titel

---

### Issue Management Workflow

**Datei:** `.github/workflows/main.yml`  
**Name:** Move Issue on Branch Create

#### Trigger-Events
- `create` Event für Branches (alle Branches: `**`)

#### Zweck
Automatisches Verschieben von Issues in den Status "In Progress" wenn ein neuer Branch erstellt wird.

#### Funktionsweise
1. **Extract Issue Number**
   - Extrahiert Issue-Nummer aus dem Branch-Namen mittels Regex
   - Beispiel: Branch `feature/123-neue-funktion` → Issue #123

2. **Move Issue to In Progress**
   - Läuft nur wenn eine Issue-Nummer gefunden wurde
   - Verwendet Action: `actions-ecosystem/action-update-issue@v1`
   - Setzt Issue auf Status "In Progress"
   - Benötigt `GITHUB_TOKEN` für Authentifizierung

**Naming Convention für Branches:**
- Branches sollten die Issue-Nummer enthalten (z.B. `feature/42-description`)
- Workflow erkennt automatisch die Nummer mittels Regex: `[0-9]+`

---

## Zusammenfassung

### Backend Pipeline-Fluss
```
Push/PR → Build → Unit Tests + Integration Tests → (bei main) Release
                                                    ↓
                                    Docker Image → GitHub Container Registry
                                                    ↓
                                              GitHub Release
```

### Frontend Pipeline-Fluss
```
Push/PR → Install → Build → Docker Image(s) → (bei main) GitHub Release
                              ↓
                    - Production Image (latest + version)
                    - (bei develop) Local Dev Image
```

### Automatisches Versioning
```
PR Merge → Check PR Title → Determine Bump Type → Calculate Version → Create Git Tag
            (patch/minor/major)
```

### Security & Maintenance
- **Semgrep**: Tägliches Security Scanning um 12:54 UTC
- **Cleanup**: Tägliche Bereinigung alter Workflow-Runs um 23:00 UTC
- **Issue Tracking**: Automatisches Status-Update bei Branch-Erstellung

### Verwendete Tools & Technologien
- **CI/CD Platform**: GitHub Actions
- **Container Registry**: GitHub Container Registry (ghcr.io)
- **Build Tools**: 
  - Backend: Gradle mit JDK 17
  - Frontend: npm mit Node.js 20
- **Security**: Semgrep
- **Docker**: Docker Build Push Action v6
- **Versioning**: Semantic Versioning (SemVer)

### Best Practices
 Separate Test-Jobs für Unit und Integration Tests  
 Dependency Caching für schnellere Builds  
 Automatisches Security Scanning  
 Semantic Versioning via PR-Titel  
 Multi-Stage Docker Builds  
 Environment-spezifische Images (Production vs. Local Dev)  
 Automatisches Cleanup für Speicherverwaltung  
