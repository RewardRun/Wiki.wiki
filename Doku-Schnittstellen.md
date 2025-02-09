## Dokumentation zu der Schnittstelle

Dokumentation zu den Endpoints ist im Backend-Code zu finden (bzw. mit Swagger-UI anschaulich).

### Warum wurde welche Schnittstellenart (synchron/asynchron) eingesetzt?

- Die Schnittstellen sind alle synchron, d.h. wie sie standardmäßig in Spring sind. Das haben wir nicht verändert, weil wir aufgrund der sehr geringen Datenmengen keine asynchronen Schnittstellen brauchen.

### Integrationstests – Positive Szenarien

- In diesem Projekt konzentrieren sich die Integrationstests auf positive Szenarien, da negative Szenarien bereits durch Unittests abgedeckt werden. Die Integrationstests stellen sicher, dass die Anwendung unter normalen Bedingungen korrekt funktioniert, indem sie die Zusammenarbeit zwischen den Komponenten (Controller, Service) validieren. Durch diese Trennung wird redundantes Testen vermieden und die Effizienz erhöht.

## GitLab API-Dokumentation: Hidden Endpoints

- In unserem API-Design gibt es bestimmte Endpoints, die mit der Annotation `@Hidden` markiert wurden. Diese Endpoints sind **für die Nutzer nicht sichtbar** und werden nicht in der Swagger-Dokumentation angezeigt. Sie sind jedoch **trotzdem erreichbar** und können über die entsprechenden HTTP-Methoden aufgerufen werden, wenn man die genaue URL kennt.

#### Hidden Endpoints

Die folgenden Endpoints sind **hidden** und daher nicht in der Swagger-Dokumentation sichtbar:

1. QrCodeController
   - **PUT /api/v1/qr-codes/{qr_code_id}**  
     - Aktualisiert einen QR-Code anhand seiner ID.
   
   - **DELETE /api/v1/qr-codes/{qr_code_id}**  
     - Löscht einen QR-Code anhand seiner ID.

   - **GET /api/v1/qr-codes/{qr_code_id}**  
     - Ruft einen QR-Code anhand seiner ID ab.
   
   - **GET /api/v1/qr-codes/value/{qr_code_value}**  
     - Ruft einen QR-Code anhand des Werts ab.

2. RewardController
   - **PUT /api/v1/reward/{reward_id}**  
     - Aktualisiert eine Belohnung anhand ihrer ID.
   
   - **GET /api/v1/reward/{reward_id}**  
     - Ruft eine Belohnung anhand ihrer ID ab.

   - **GET /api/v1/reward/name/{rewardName}**  
     - Ruft Belohnungen anhand ihres Namens ab.
   
   - **DELETE /api/v1/reward/{reward_id}**  
     - Löscht eine Belohnung anhand ihrer ID.

#### Erreichbarkeit der Hidden Endpoints

Obwohl diese Endpoints **nicht sichtbar** sind (nicht in Swagger UI oder in der öffentlichen API-Dokumentation), können sie **über die direkte URL aufgerufen** werden, wenn man die entsprechende Anfrage mit den richtigen Parametern stellt.

- **Zugangskontrolle**: Um diese Endpoints zu nutzen, ist in der Regel eine gültige Authentifizierung erforderlich, wenn sie in einer geschützten Umgebung laufen. Sie sollten nur von autorisierten Benutzern oder internen Systemen genutzt werden.
  
- **Verwendungszweck**: Diese Endpoints sind für interne oder Entwicklertests gedacht und nicht für die allgemeine Nutzung durch Endbenutzer vorgesehen.
