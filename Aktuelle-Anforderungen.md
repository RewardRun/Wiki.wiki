---

# Anforderungen an die Web-Anwendung

Die Anforderungen sind jeweils von oben (wichtig) nach unten (unwichtig) sortiert.

* `Priorität 1`: Unbedingt umsetzen (sonst funktioniert die Anwendung nicht richtig)
* `Priorität 2`: Sind wichtig (sonst ist die Anwendung nicht vollständig nutzbar)
* `Priorität 3`: Zusätzliche Features (machen die Anwendung benutzerfreundlicher)
* `Priorität 4`: Unwichtige Features (nicht notwendig, aber nice-to-have)
* `Priorität 5`: Nicht umsetzbar / Zukunftsfeatures

# Aktualisierte Anforderungen

## Was hat sich geändert?

* Fokus nur auf **Administrationssystem**
* **Kein öffentlicher Login** (für Medianight nicht notwendig)
* **Kein Statistik-Bereich im System**
* Statistiken werden **manuell ausgewertet**
* Nutzung von **IndexedDB im Frontend** zur lokalen Speicherung gescannter QR-Codes
* **Bilder werden im Public-Ordner gespeichert** (kein S3, aus Zeitgründen)

---

## Funktionale Anforderungen

### `Priorität 1`

1. **Github migrieren**
2. **Erstellen von Events auf der Webseite**
3. **Verwalten der eigenen Events**
4. **Sichere Endpoints**

---

### `Priorität 2`

5. **User-System**
6. **QR-Codes generieren auf der Webseite**
7. **Selfhosting**

---

### `Priorität 3`

8. **Statistiken über die eigenen Events**
9. **Bilder hochladen**

---

### `Priorität 5`

10. **Map-Variable für alle Events** (aktuell nur Medianight)

---

## Nicht-funktionale Anforderungen

### `Priorität 2`

1. **Neues Design**
2. **Verbesserte UX**
3. **Account erstellen (nur Veranstalter) → Accountsystem**

---

### `Priorität 3`

4. **Figma Mockups als Validierung**

---

### `Priorität 5`

5. **Desktop-Version für Veranstalter**
6. **Werbung/Paywall**
7. **Nur validierte Veranstalter dürfen QR-Codes erstellen oder Events starten**

---

## Technische Anforderungen

### `Priorität 1`

1. **Datenbank**

   * User-System-Zugriff
2. **REST API**

   * Sichere Endpoints
   * Keycloak Token-Übermittlung

---

### `Priorität 2`

3. **Erstellung verschiedener Events durch Veranstalter**
4. **IndexedDB für Nutzerdatenverwaltung**

   * Welche QR-Codes wurden bereits gescannt?

---

### `Priorität 5`

5. **Statistiken**

   * Anzahl Aufrufe
   * Uhrzeiten

---

# Verknüpfung der Anforderungen untereinander

* **Event-Erstellung** abhängig von **User-System**, **Datenbank** und **sicheren Endpoints**.
* **Event-Verwaltung** abhängig von **Authentifizierung**, **REST API** und **Datenbank**.
* **QR-Code-Generierung** abhängig von **Events**, **User-System** und **sicheren Endpoints**.
* **QR-Code-Scanning** abhängig von **IndexedDB** zur lokalen Speicherung gescannter Codes.
* **Bilder-Upload** abhängig von **Event-System** und **Public-Ordner-Struktur**.
