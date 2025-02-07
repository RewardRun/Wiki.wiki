# Demo Event: MediaNight

## Einleitung

Diese Seite beschreibt, wie eine Demo für das RewardRun-System eingerichtet werden kann. Die Demo simuliert das MediaNight-Event, bei dem Besucher QR-Codes scannen können, um Belohnungen zu erhalten.

## Event-Erstellung

### Automatische Erstellung per cURL

Um das MediaNight-Event automatisch zu erstellen, kann folgender cURL-Befehl genutzt werden (auch zu finden als demo-curl im Repository):

```bash
curl -X 'POST'
  'http://localhost:8080/api/v1/events'
  -H 'accept: application/json'
  -H 'Content-Type: application/json'
  -d '{
  "eventDtoReq": {
    "name": "MediaNight",
    "description": "Die MediaNight: Studierende präsentieren ihre Projekte",
    "start": "2025-01-01T18:00:00",
    "end": "2026-01-01T22:00:00",
    "location": "Vaihingen, Stuttgart",
    "amountQrCodes": "20"
  },
  "qrCodeDtoReqs": [
    { "location": "Module construction 1" },
    { "location": "Module construction 1" },
    { "location": "Module construction 1" },
    { "location": "Module construction 1" },
    { "location": "Module construction 1" },
    { "location": "Module construction 1" },
    { "location": "Module construction 2" },
    { "location": "Module construction 2" },
    { "location": "Module construction 2" },
    { "location": "Module construction 2" },
    { "location": "Lemon wedge" },
    { "location": "Lemon wedge" },
    { "location": "Lemon wedge" },
    { "location": "Lemon wedge" },
    { "location": "Lemon wedge" },
    { "location": "Cube" },
    { "location": "Cube" },
    { "location": "Cube" },
    { "location": "Cube" },
    { "location": "Cube" }
  ],
  "rewardDtoReq": [
    {
      "name": "HdM-Stift",
      "description": "HdM pen.",
      "weight": "1",
      "image": "/de/MediaNight_Rewards/MediaNight_Pen.png"
    },
    {
      "name": "Feuerzeug oder Cap",
      "description": "Elumatec lighter, ETAS cap..",
      "weight": "2",
      "image": "/de/MediaNight_Rewards/MediaNight_Lighter.png"
    },
    {
      "name": "Tasche",
      "description": "ETAS bag.",
      "weight": "5",
      "image": "/de/MediaNight_Rewards/MediaNight_Bag.png"
    },
    {
      "name": "Flaschenöffner oder Meterstab",
      "description": "Elumatec Bottle opener, Metre rule.",
      "weight": "10",
      "image": "/de/MediaNight_Rewards/MediaNight_bottleOpener_metreRule.png"
    },
    {
      "name": "Regenschirm oder Ladestation oder Powerbank oder Tasse",
      "description": "Elumatec Umbrellas, charging stations, power banks and ETAS cups.",
      "weight": "15",
      "image": "/de/MediaNight_Rewards/MediaNight_Umbrellas_chargingStations_powerBanks_Cups.png"
    }
  ]
}'
```

### Manuelle Erstellung über Swagger

Alternativ kann das Event auch manuell über die Swagger UI hinzugefügt werden:

1. Öffne Swagger unter http://localhost:8080/swagger-ui/index.html

2. Navigiere zu POST /api/v1/events

3. Fülle die erforderlichen Felder aus (siehe JSON-Daten oben)

4. Klicke auf Execute, um das Event zu erstellen

## Testen der QR-Code-Funktion

Zum Testen der QR-Code-Funktion kann das folgende Poster verwendet werden. Dieses Bild enthält einen QR-Code, der mit dem Scanner in der Anwendung getestet werden kann.

![Poster](uploads/ab7c04bc363a48f76480e31bab8c7f21/Poster.png)