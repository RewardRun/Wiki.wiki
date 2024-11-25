# Anforderungen an die Web-Anwendung

Die Anforderungen sind jeweils von oben (wichtig) nach unten (unwichtig) sortiert.
- `Priorität 1`: Unbedingt umsetzen (sonst funktioniert die Anwendung nicht richtig)
- `Priorität 2`: Sind wichtig (sonst ist die Anwendung nicht vollständig nutzbar)
- `Priorität 3`: Zusätzliche Features (machen die Anwendung Benutzerfreundlicher)
- `Priorität 4`: Unwichtige Features (sind nicht notwendig aber machen die Anwendung noch besser)

## Funktionale Anforderungen

### `Priorität 1`:
1. **Möglichkeit um QR-Codes scannen**
2. **Nutzung für User ohne Account möglich (evtl. Name angeben)**
3. **Screen um anzuzeigen, dass alle Codes/Bilder gefunden wurden**
---
### `Priorität 2`:
4. **Belohnungen freischalten**
5. **Landing Page (zur Erklärung der App)**
6. **Karte der Veranstaltung**
   - Übersicht über noch verfügbare Codes
   - Hinweise wo die QR-Codes sind
7. **Veranstaltungen erstellen** (für Veranstalter mit Account)
   - Titel + Beschreibung
   - Anzahl QR-Codes
   - Aussehen der QR-Codes


### `Priorität 3`:
---
8. **QR-Codes gestalten und drucken können**
   - evtl. Dokumenterstellung für den Druck
9. **Vorschau der QR-Codes**
10. **Statistiken für Veranstalter**
   - Welcher QR-Code wie oft gescannt wurde?
   - In welchem Zeitraum wie oft?
11. **Statistiken für User**
    - Rang (z.B. Wievielter Nutzer, der den Code scannt)

### `Priorität 4`:
---
12. **Event-Übersicht (weitere Events bzw. Events in der Umgebung)**


## Nicht-funktionale Anforderungen

### `Priorität 2`:
1. **Nur validierte Veranstalter können QR-Codes erstellen oder Veranstaltungen starten**
2. **Account erstellen (nur für Veranstalter) → Accountsystem**
---
### `Priorität 3`:
3. **Dark/Light Mode** 
---
### `Priorität 4`:
4. **App-Version zusätzlich zur Webanwendung verfügbar**
5. **Werbung/Paywall**

## Technische Anforderungen

### `Priorität 1`:
1. **Datenbank**
   - Speicherung von QR-Codes/Bildern
   - Validierung der Codes/Bilder (Echtheit und Zuordnung zu unseren Veranstaltungen)
   - Welche QR-Codes wurden bereits gescannt?
2. **REST API**
   - Daten von Frontend ans Backend schicken
   - Frontend empfängt Daten (z.B. Codes, Statistiken)
   
---
### `Priorität 2`:
3. **Kamerazugriff darf nicht ausgenutzt werden können**
4. **Cookies/Localstorage/Sessionstorage für Nutzerdatenverwaltung**
5. **Erstellung verschiedener Events durch Veranstalter**

---
### `Priorität 3`:
6. **Statistiken**
   - Anzahl Aufrufe
   - Uhrzeiten
