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
