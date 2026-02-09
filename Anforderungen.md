# Anforderungen

Die Anforderungen sind jeweils von oben (wichtig) nach unten (unwichtig) sortiert.
- `Priorität 1`: Unbedingt umsetzen
- `Priorität 2`: Wichtig
- `Priorität 3`: Zusätzliche / optionale Anforderungen

---

## Funktionale Anforderungen

### `Priorität 1`:
1. **Migration von GitLab zu GitHub**
   - Repository-Umzug
   - Anpassung der Projektstruktur

2. **Usermanagement mit Keycloak**
   - Login im Frontend
   - Geschützte Backend-Endpunkte
   - Events erstellen und bearbeiten nur für eingeloggte User

3. **Überarbeitung von UI- und UX-Design**
   - Visuelles Redesign
   - Verbesserte Nutzerführung

---

### `Priorität 2`:

4. **Logfile-basierte Statistiken (Alternative)**
   - Auswertung über Server-Logs

5. **Static Analysis in GitHub Actions**
   - Codequalität und Sicherheitschecks

---

### `Priorität 3`:
6. **Backend-Statistiken**
   - Zählung relevanter Events im Backend

7. **Frontend-Statistiken**
   - Anzeige der Statistiken in der UI

8. **Image-Upload**
   - Bilder hochladen (z.B. für Belohnungen)

---

## Nicht-funktionale Anforderungen

### `Priorität 1`:
1. **Backend-Sicherheit erhöhen**
   - Absicherung durch Keycloak
   - Anpassung der Konfigurationsdateien

---

## Technische Anforderungen

### `Priorität 1`:
1. **GitHub Actions statt GitLab CI**
   - Build- und Deploy-Pipelines
   - Tests automatisieren

### `Priorität 2`:
2. **Umstellung auf Microservice-Architektur**
    - Aufteilung des Backends in Services

---

### Verknüpfung der Anforderungen untereinander
1) Migration → GitHub Actions → Static Analysis
   GitLab → GitHub → CI/CD & Qualitätsprüfungen
2) Keycloak → Geschützte Backend-Endpunkte → Event-Bearbeitung
   Login → API-Schutz → Nur eingeloggte User dürfen Events ändern
3) Keycloak → Backend-Sicherheit
   Authentifizierung → sichere Konfiguration → abgesichertes Backend
4) Backend-/Logfile-Statistiken → Frontend-Statistiken
   Datenerfassung → API/Logs → Anzeige in der UI
5) Authentifizierung → Image-Upload
   Login erforderlich → sichere Speicherung → Nutzung in Events/Belohnungen

