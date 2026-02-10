# Dokumentation zu der Schnittstelle

Dokumentation zu den Endpoints ist im Backend-Code zu finden (bzw. mit Swagger-UI anschaulich).

## Warum wurde welche Schnittstellenart (synchron/asynchron) eingesetzt?

Die Schnittstellen sind alle synchron, d.h. wie sie standardmäßig in Spring sind. Das haben wir nicht verändert, weil wir aufgrund der sehr geringen Datenmengen keine asynchronen Schnittstellen brauchen.

## Integrationstests – Positive Szenarien

In diesem Projekt konzentrieren sich die Integrationstests auf positive Szenarien, da negative Szenarien bereits durch Unittests abgedeckt werden. Die Integrationstests stellen sicher, dass die Anwendung unter normalen Bedingungen korrekt funktioniert, indem sie die Zusammenarbeit zwischen den Komponenten (Controller, Service) validieren. Durch diese Trennung wird redundantes Testen vermieden und die Effizienz erhöht.

---

## RewardRun API: Endpoint-Übersicht

In unserer API-Architektur sind die Endpoints in drei Kategorien unterteilt: **Offene Endpoints**, **Organizer-Endpoints** und **Blocked Endpoints**. Diese Struktur dient der Zugriffskontrolle und Sicherheit.

### 1. Offene Endpoints (Open)

Diese Endpoints sind öffentlich zugänglich und erfordern keine Authentifizierung. Sie sind in der Swagger-Dokumentation sichtbar und können von jedem Nutzer aufgerufen werden.

#### EventControllerOpen

- **GET** `/api/v1/event/all`  
  Ruft eine Liste aller verfügbaren Events ab.

- **GET** `/api/v1/event/id/{identifier}/hash/{hashValue}`  
  Ruft einen QR-Code basierend auf Event-ID und Hash-Wert ab.

#### QrCodeControllerOpen

- **GET** `/api/v1/qr-code/all`  
  Ruft eine Liste aller verfügbaren QR-Codes ab.

#### LocationControllerOpen

- **GET** `/api/v1/location/{locationName}`  
  Ruft eine Location basierend auf dem Namen ab.

- **GET** `/api/v1/location/event/{identifier}`  
  Ruft alle Locations für ein Event basierend auf dem Event-Identifier ab.

- **GET** `/api/v1/location/id/{locationId}`  
  Ruft eine Location anhand ihrer ID ab.

---

### 2. Organizer-Endpoints

Diese Endpoints erfordern eine Authentifizierung mit der Rolle **ORGANIZER** (`@PreAuthorize("hasRole('ORGANIZER')")`). Sie sind in der Swagger-Dokumentation sichtbar und ermöglichen Event-Organisatoren die Verwaltung von Events, Locations, QR-Codes und Rewards.

#### EventControllerOrganizer (`/api/v1/organizer/event`)

- **POST** `/api/v1/organizer/event`  
  Erstellt ein neues Event mit zugehörigen Locations und Rewards.

- **PUT** `/api/v1/organizer/event/id/{identifier}`  
  Aktualisiert ein bestehendes Event inklusive aller Locations und Rewards.

- **DELETE** `/api/v1/organizer/event/id/{identifier}`  
  Löscht ein Event anhand seiner ID.

- **GET** `/api/v1/organizer/event/my-events`  
  Ruft alle Events des authentifizierten Nutzers ab.

#### QrCodeControllerOrganizer (`/api/v1/organizer/qr-code`)

- **PUT** `/api/v1/organizer/qr-code/id/{qrCodeId}`  
  Aktualisiert einen QR-Code anhand seiner ID.

- **DELETE** `/api/v1/organizer/qr-code/id/{qrCodeId}`  
  Löscht einen QR-Code anhand seiner ID.

- **GET** `/api/v1/organizer/qr-code/id/{qrCodeId}`  
  Ruft einen QR-Code anhand seiner ID ab.

- **GET** `/api/v1/organizer/qr-code/value/{qrCodeValue}`  
  Ruft einen QR-Code anhand des Hash-Werts ab.

- **GET** `/api/v1/organizer/qr-code/event/{identifier}`  
  Ruft alle QR-Codes für ein Event anhand des Event-Identifiers ab.

- **GET** `/api/v1/organizer/qr-code/location/{locationId}`  
  Ruft alle QR-Codes für eine Location anhand der Location-ID ab.

#### RewardControllerOrganizer (`/api/v1/organizer/reward`)

- **PUT** `/api/v1/organizer/reward/id/{rewardId}`  
  Aktualisiert eine Belohnung anhand ihrer ID.

- **GET** `/api/v1/organizer/reward/id/{rewardId}`  
  Ruft eine Belohnung anhand ihrer ID ab.

- **GET** `/api/v1/organizer/reward/name/{rewardName}`  
  Ruft Belohnungen anhand ihres Namens ab.

- **DELETE** `/api/v1/organizer/reward/ids`  
  Löscht mehrere Belohnungen anhand einer Liste von IDs.

#### LocationControllerOrganizer (`/api/v1/organizer/location`)

- **POST** `/api/v1/organizer/location`  
  Erstellt eine neue Location mit QR-Codes.

- **PATCH** `/api/v1/organizer/location/id/{locationId}`  
  Aktualisiert eine bestehende Location anhand ihrer ID.

- **DELETE** `/api/v1/organizer/location/ids`  
  Löscht mehrere Locations anhand einer Liste von IDs.

- **GET** `/api/v1/organizer/location/all`  
  Ruft eine Liste aller Locations ab.

---
