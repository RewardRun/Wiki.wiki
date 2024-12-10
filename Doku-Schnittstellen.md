## Dokumentation zu der Schnittstelle 

Dokumentation zu den Endpoints ist im Backend-Code zu finden (bzw. mit Swagger-Ui anschaulich)

### Warum wurde welche Schnittstellenart (synchron/asynchron) eingesetzt?
- Die Schnittstellen sind alle synchron, d.h. wie sie standardmäßig in Spring sind. Das haben wir nicht verändert, weil wir aufgrund der sehr geringen Datenmengen keine asynchronen Schnittstellen brauchen.