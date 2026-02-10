# Was macht das Projekt?  
RewardRun ist eine Webanwendung, die es Event-Besuchern ermöglicht, QR-Codes zu scannen, um Belohnungen freizuschalten und ihre Fortschritte zu verfolgen. Veranstalter können eigene Events erstellen, QR-Codes generieren und Statistiken über die gescannten Codes einsehen. Das Projekt bietet eine interaktive Möglichkeit, Events zu gestalten und Besucher zu motivieren, das Gelände zu erkunden.

# Wie wird es gestartet?

Das Projekt wird mit **Next.js** für das Frontend und **Spring Boot** für das Backend umgesetzt.  
Die Anwendung kann entweder lokal über Frontend und Backend oder über eine **Docker-Umgebung** gestartet werden.

## Option 1: Frontend & Backend lokal starten

### 1. Backend starten
Zuerst das Backend-Repository klonen und starten:
```bash
git clone https://github.com/RewardRun/Backend.git
cd backend
./gradlew clean build
./gradlew bootRun --args='--spring.profiles.active=dev'
```
Zugriff über: [http://localhost:8080/swagger-ui/index.html#/](http://localhost:8080/swagger-ui/index.html#/)  
Für mehr Informationen siehe [Backend](https://github.com/RewardRun/Backend)

### 2. Frontend starten
Danach das Frontend klonen und starten:

```bash
git clone https://github.com/RewardRun/Frontend.git
cd frontend

# .env.dev Datei erstellen mit folgenden Variablen:
NEXT_PUBLIC_API_URL_CLIENT="http://localhost:8080/api/v1"
NEXT_PUBLIC_API_URL_SERVER="http://localhost:8080/api/v1"
NEXT_PUBLIC_KEYCLOAK_URL="http://localhost:8443"
NEXT_PUBLIC_KEYCLOAK_REALM="rewardrun"
NEXT_PUBLIC_KEYCLOAK_CLIENT_ID="rewardrun-frontend"
NEXT_PUBLIC_QR_CODE_URL="http://localhost:3000/"

npm install
npm run dev
```
Zugriff über [https://localhost:3000/](https://localhost:3000/)  
Für mehr Informationen siehe [Frontend](https://github.com/RewardRun/Frontend)

### 3. Keycloak starten
Zusätzlich muss Keycloak gestartet werden:
```bash
docker run -p 127.0.0.1:8443:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.5.3 start-dev
```
Außerdem muss die realm-export.json des Compose-Repositories über den Admin Zugriff auf [http://localhost:8443/admin/master/console/](http://localhost:8443/admin/master/console/) (user: admin, passwort: admin) als realm `rewardrun` importiert werden.

## Option 2: Start über Docker Compose (empfohlen)

Alternativ kann die gesamte Anwendung über Docker Compose gestartet werden. In diesem Fall wird die Keycloak Konfiguration automatisch importiert und es werden Demo-Daten in die MongoDB eingefügt.  
Die notwendigen Schritte und Befehle befinden sich in der README des [Compose-Repositories](https://github.com/RewardRun/Compose):
```bash
git clone https://github.com/RewardRun/Compose.git
```
Weitere Informationen zum Starten der Container sind in der dortigen [README](https://github.com/RewardRun/Compose/blob/main/README.md) beschrieben.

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
