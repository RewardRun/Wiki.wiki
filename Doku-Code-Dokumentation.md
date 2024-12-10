Zum dokumentieren unseres Codes im Backend, haben wir Swagger UI genutzt, im Frontend hingegen einfache Kommentare. Zum Schluss wurden noch Backend-Tests durchgeführt.

## Warum Swagger UI?
Wir haben Swagger UI für das Backend ausgewählt, um APIs interaktiv zu dokumentieren und zu testen und das Debugging zu erleichtern. Dazu haben wir eine Swagger-Spezifikation erstellt und Swagger UI in das Backend integriert.

## Backend-Dokumentation:
- **Controller-Bereich**:
In unserem Backend verwenden wir Swagger, um die API-Endpoints zu dokumentieren. Swagger bietet eine benutzerfreundliche und interaktive Dokumentation, die uns und neuen Entwicklern hilft, die Funktionalität unserer API zu verstehen und zu testen. Die Endpoints in unseren Controllern sind mit Swagger-Annotations versehen, die eine kurze Zusammenfassung und Beschreibung der Funktionalität liefern

- **Test-Bereich**:
Für die Dokumentation unserer Tests haben wir Javadoc-Kommentare verwendet. Diese Kommentare bieten eine kurze Beschreibung des Zwecks des Tests und erklären die Rückgabewerte oder spezielle Testbedingungen

## Frontend-Kommentare:
In unserem Frontend-Projekt verwenden wir {/* ... */}-Kommentare, um den Code übersichtlich und verständlich zu halten. Wir setzen Kommentare sparsam und gezielt ein, um wichtige Methoden oder einzelne Elemente zu beschreiben. Einzelne Elemente werden nur verwendet, wenn Sie eine wichtige Funktion haben. (Siehe Menubar) Außerdem nutzen wir Kommentare, um allgemein eine Seite oder Komponente zu beschreiben