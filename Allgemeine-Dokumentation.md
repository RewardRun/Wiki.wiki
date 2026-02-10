# Was macht das Projekt?  
RewardRun ist eine Webanwendung, die es Event-Besuchern ermöglicht, QR-Codes zu scannen, um Belohnungen freizuschalten und ihre Fortschritte zu verfolgen. Veranstalter können eigene Events erstellen, QR-Codes generieren und Statistiken über die gescannten Codes einsehen. Das Projekt bietet eine interaktive Möglichkeit, Events zu gestalten und Besucher zu motivieren, das Gelände zu erkunden.

# Wie wird es gestartet? 
Das Projekt wird mit **Next.js** für das Frontend und **Springboot** für das Backend umgesetzt. Die Anwendung kann entweder auf einem traditionellen Server oder in einer **Docker-Umgebung** betrieben werden. Genauere Angaben zum Starten der Anwendung sind in der ReadME zu finden.

# Was waren die Hauptarchitektur-Entscheidungen und -Prinzipen, und wie wurden diese umgesetzt?
* **Schichtbasierte Architektur**, da sie eine gute Balance zwischen Verständlichkeit, Wartbarkeit und Entwicklungsaufwand bietet. Es passt gut zu unserem Technologie-Stack mit Nextjs, Tailwind CSS, Spring Boot und MongoDB.
* Das Backend wurde klassisch nachdem Spring-Boot prinzip umgestzt, Controller, Model, Repository und Service.
* Das Frontend wurde in die jeweiligen Seiten unterteilt und diese wiederum in die verwendeten Components unterteilt. Gleichzeitig wurde noch ein Components Ordner angelegt, der alle Components enthält, welche auf mehreren Seiten sichtbar sind.
* siehe [[Doku ADRs|Doku-ADRs]]

# Welche known issues gibt es?
- Derzeit wird im Frontend eine hardcoded Karte verwendet, die genau auf das Event der MediaNight angepasst ist.  
- Bisher sind nur UI-Texte in Englisch und Deutsch verfügbar, in der Datenbank wird aktuell nur eine Sprache verwendet.
- Statistiken werden noch nicht automatisch getracked, sowie ausgegeben
- Wenn die Anwendung mit docker-compose.local.yml gestartet wird, kann man derzeit keine Events erstellen
- Wenn die Anwendung mit docker-compose.yml gestartet wird, existiert aktuell ein Fehler, welcher scheinbar ein endless redirect loop auslöst nach dem Sign UP
- - Wenn die Anwendung gestartet wird, kann man derzeit als eingeloggter User nicht auf die Homepage (/de/home) zugreifen (man muss sich vorher ausloggen

# Was würden wir anders machen?
- Statistiken höher zu priorisieren
- Direkt eine Karten-Library nutzen (wie Leaflet) um den Nutzern eine bessere Orientierung auf dem Eventgelände zu bieten und es flexibler für Events zu machen.
