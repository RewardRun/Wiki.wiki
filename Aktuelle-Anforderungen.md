---
title: Aktuelle Anforderungen
---


# Anforderungen an die Web-Anwendung

Die Anforderungen sind jeweils von oben (wichtig) nach unten (unwichtig) sortiert.
- `Priorität 1`: Unbedingt umsetzen (sonst funktioniert die Anwendung nicht richtig)
- `Priorität 2`: Sind wichtig (sonst ist die Anwendung nicht vollständig nutzbar)
- `Priorität 3`: Zusätzliche Features (machen die Anwendung Benutzerfreundlicher)
- `Priorität 4`: Unwichtige Features (sind nicht notwendig aber machen die Anwendung noch besser)
- `Priorität 5`: Nicht umsetzbar (sind zeitlich zu aufwending, also vielleicht in der Zukunft umsetzbar)

# Aktualisierte Anforderungen
### Was hat sich geändert?
- Wir beschränken uns nur auf QR-Codes (anstatt Bilder)
- Wir bauen keinen Veranstalter-Bereich ein (zu aufwendig in der Zeit und nicht unbedingt notwendig für die MediaNight)
- Wir werten die Statistiken erstmal manuell aus (ohne Veranstalter Ansicht sind Statistiken nicht unbedingt notwendig)
- Wir benutzen im Frontend IndexedDB um gescannte QR-Codes lokal zu speichern anstatt das im Backend zu machen, weil aktuell alles ohne Nutzerkennung funktioniert

## Funktionale Anforderungen

### `Priorität 1`:
1. **Möglichkeit um QR-Codes scannen**
2. **Nutzung für User ohne Account möglich**
3. **Overlay um anzuzeigen, dass alle Codes gefunden wurden**
---
### `Priorität 2`:
4. **Belohnungen freischalten und einsehbar**
5. **Tutorial Overlay (zur Erklärung der App)**
6. **Karte der Veranstaltung**
   - Übersicht über noch verfügbare Codes
   - Hinweise wo die QR-Codes sind
---

### `Priorität 3`:
7. **Event-Übersicht (weitere Events und zukünftige Events)**
---

### `Priorität 5`:
8. **Veranstaltungen erstellen** (für Veranstalter mit Account)
   - Titel + Beschreibung
   - Anzahl QR-Codes
   - Aussehen der QR-Codes
9. **QR-Codes gestalten und drucken können**
   - evtl. Dokumenterstellung für den Druck
10. **Vorschau der QR-Codes**
11. **Statistiken für Veranstalter**
   - Welcher QR-Code wie oft gescannt wurde?
   - In welchem Zeitraum wie oft?
12. **Statistiken für User**
    - Rang (z.B. Wievielter Nutzer, der den Code scannt)
---

## Nicht-funktionale Anforderungen

### `Priorität 2`:
1. **Nutzer können keine Veranstaltungen starten**
2. **English/Deutsch Auswahl**

---
### `Priorität 3`:
3. **Dark/Light Mode** 
---

### `Priorität 5`:
4. **App-Version zusätzlich zur Webanwendung verfügbar**
5. **Werbung/Paywall**
6. **Nur validierte Veranstalter können QR-Codes erstellen oder Veranstaltungen starten**
7. **Account erstellen (nur für Veranstalter) → Accountsystem**

## Technische Anforderungen

### `Priorität 1`:
1. **Datenbank**
   - Speicherung von QR-Codes (bzw. der Hashvalues)
   - Validierung der QR-Codes (Echtheit und Zuordnung zu unseren Veranstaltungen)
2. **REST API**
   - Daten von Frontend ans Backend schicken
   - Frontend empfängt Daten (z.B. Codes, Statistiken)
---

### `Priorität 2`:
3. **Kamerazugriff darf nicht ausgenutzt werden können**
4. **Indexeddb für Nutzerdatenverwaltung**
   - Welche QR-Codes wurden bereits gescannt?
---

### `Priorität 5`:
5. **Erstellung verschiedener Events durch Veranstalter**
6. **Statistiken**
   - Anzahl Aufrufe
   - Uhrzeiten
---

### Verknüpfung der Anforderungen untereinander:
- QR-Codes scannen abhängig vom Kamerazugriff und der Datenbank.
- Nutzung ohne Account abhängig von IndexedDB zur Speicherung gescannter QR-Codes.
- Overlay für gefundene Codes abhängig von gescannten QR-Codes in der Datenbank.
- Belohnungen freischalten abhängig von gescannten QR-Codes und IndexedDB.
- Karte der Veranstaltung abhängig von QR-Codes und Datenbank.
- Event-Übersicht abhängig von der Datenbank.
- Datenbank für QR-Codes abhängig von Speicherung und Validierung der QR-Codes.