**Backend:**
```
public                    # Ressourcen, die vom Webserver bereitgestellt werden
└── static                # Statische Dateien (z.B. JS, CSS) die vom Frontend verwendet werden (nur für Frontend)
  
src
├── main
│   ├── java
│   │   └── de
│   │       └── rewardrun_backend        # Das Hauptpaket für alle Backend-Komponenten
│   │           ├── controller        # REST API Controller
│   │           │   ├── EventController.java   # z.B. für Event-bezogene Endpunkte
│   │           │   ├── RewardController.java  # z.B. für Belohnungen
│   │           │   └── UserController.java    # z.B. für Benutzer-bezogene Endpunkte
│   │           ├── model             # Modelldefinitionen (Entitäten), DTOs und Mapper
│   │           │   ├── Event.java            # Event Entität
│   │           │   ├── Reward.java           # Reward Entität
│   │           │   ├── User.java             # User Entität
│   │           │   ├── Dto                  # DTOs (Data Transfer Objects)
│   │           │   │   ├── CreateEventRequestDto.java  # DTO für die Erstellung eines Events
│   │           │   │   ├── EventDtoReq.java          # Request DTO für Event
│   │           │   │   ├── EventDtoRes.java          # Response DTO für Event
│   │           │   │   ├── QrCodeDtoReq.java         # Request DTO für QR Code
│   │           │   │   ├── QrCodeDtoRes.java         # Response DTO für QR Code
│   │           │   │   ├── RewardAndEventDtoRes.java # Response DTO für Reward & Event
│   │           │   │   ├── RewardDtoReq.java         # Request DTO für Reward
│   │           │   │   ├── RewardDtoRes.java         # Response DTO für Reward
│   │           │   ├── Mapper               # Mapper für Entitäten und DTOs
│   │           │   │   ├── EventMapper.java      # Mapper für Event (z.B. Event zu EventDTO)
│   │           │   │   ├── RewardMapper.java     # Mapper für Reward
│   │           │   │   └── UserMapper.java       # Mapper für User
│   │           ├── repository        # Repository Layer (Datenbankzugriffe)
│   │           │   ├── EventRepository.java      # Event-relevante DB-Interaktionen
│   │           │   ├── RewardRepository.java     # Reward-relevante DB-Interaktionen
│   │           │   └── UserRepository.java       # User-relevante DB-Interaktionen
│   │           ├── service           # Service Layer (Businesslogik)
│   │           │   ├── interface         # Interfaces für Services
│   │           │   │   ├── IEventService.java         # Interface für Event Service
│   │           │   │   ├── IRewardService.java        # Interface für Reward Service
│   │           │   │   └── IUserService.java          # Interface für User Service
│   │           │   ├── EventService.java           # Event Service (Businesslogik)
│   │           │   ├── RewardService.java          # Reward Service (Businesslogik)
│   │           │   └── UserService.java            # User Service (Businesslogik)
│   │           ├── utility           # Hilfsfunktionen und Utilities
│   │           │   └── HashUtil.java              # Beispiel für Berechnungsfunktionen
│   │           └── Application.java  # Main Klasse, die die Spring Boot App startet
│   └── resources
│       ├── application.properties  # Konfiguration für Spring Boot (Datenbank, Server, etc.)
│       └── messages.properties     # Internationalisierungsdatei für Textressourcen
└── test
    ├── java
    │   └── de
    │       └── rewardrun_backend
    │           ├── IntegrationTests     # Integrationstests für das Backend
    │           │   ├── controller
    │           │   │   ├── EventControllerIntegrationTest.java  # Integrationstest für Event Controller
    │           │   │   └── UserControllerIntegrationTest.java   # Integrationstest für User Controller
    │           │   ├── service
    │           │   │   └── EventServiceIntegrationTest.java      # Integrationstest für Event Service
    │           │   └── repository
    │           │       ├── EventRepositoryIntegrationTest.java  # Integrationstest für Event Repository
    │           │       └── UserRepositoryIntegrationTest.java   # Integrationstest für User Repository
    │           └── UnitTests            # Unit-Tests für die Backend-Komponenten
    │               ├── controller
    │               │   ├── EventControllerTest.java         # Unit-Test für EventController
    │               │   └── RewardControllerTest.java        # Unit-Test für RewardController
    │               ├── service
    │               │   ├── EventServiceTest.java            # Unit-Test für EventService
    │               │   └── RewardServiceTest.java           # Unit-Test für RewardService
    │               └── repository
    │                   ├── EventRepositoryTest.java         # Unit-Test für EventRepository
    │                   └── RewardRepositoryTest.java        # Unit-Test für RewardRepository
    └── resources
        └── test-application.properties    # Konfiguration für Tests
```