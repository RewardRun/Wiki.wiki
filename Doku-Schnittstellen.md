## Dokumentation zu der Schnittstelle

Dokumentation zu den Endpoints ist im Backend-Code zu finden (bzw. mit Swagger-Ui anschaulich)

### Warum wurde welche Schnittstellenart (synchron/asynchron) eingesetzt?

- Die Schnittstellen sind alle synchron, d.h. wie sie standardmäßig in Spring sind. Das haben wir nicht verändert, weil wir aufgrund der sehr geringen Datenmengen keine asynchronen Schnittstellen brauchen.

### Integrationstests – Positive Szenarien

- In diesem Projekt konzentrieren sich die Integrationstests auf positive Szenarien, da negative Szenarien bereits durch Unittests abgedeckt werden. Die Integrationstests stellen sicher, dass die Anwendung unter normalen Bedingungen korrekt funktioniert, indem sie die Zusammenarbeit zwischen den Komponenten (Controller, Service) validieren.
Durch diese Trennung wird redundantes Testen vermieden und die Effizienz erhöht.