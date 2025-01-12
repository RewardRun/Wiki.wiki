```
public                    # Ressourcen, die vom Webserver bereitgestellt werden
└── static                # Statische Dateien (z.B. JS, CSS) die vom Frontend verwendet werden (nur für Frontend)

src
├── main
│   ├── java
│   │   └── de
│   │       └── rewardrun_backend        # Das Hauptpaket für alle Backend-Komponenten
│   │           ├── controller          # REST API Controller
│   │           │   ├── EventController.java   # für Event-bezogene Endpunkte
│   │           │   ├── RewardController.java  # für Belohnungen-bezogene Endpunkte
│   │           │   └── QrCodeController.java  # für QR-Code-bezogene Endpunkte
│   │           ├── model               # Modelldefinitionen (Entitäten), DTOs und Mapper
│   │           │   ├── Event.java            # Event Entität
│   │           │   ├── Reward.java           # Reward Entität
│   │           │   ├── QRCode.java           # QR-Code Entität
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
│   │           ├── repository          # Repository Layer (Datenbankzugriffe)
│   │           │   ├── EventRepository.java      # Event-relevante DB-Interaktionen
│   │           │   ├── RewardRepository.java     # Reward-relevante DB-Interaktionen
│   │           │   └── QRCodeRepository.java     # QR-Code-relevante DB-Interaktionen
│   │           ├── service             # Service Layer (Businesslogik)
│   │           │   ├── interface         # Interfaces für Services
│   │           │   │   ├── IEventService.java         # Interface für Event Service
│   │           │   │   ├── IRewardService.java        # Interface für Reward Service
│   │           │   │   └── IQRCodeService.java        # Interface für QR-Code Service
│   │           │   ├── EventService.java           # Event Service (Businesslogik)
│   │           │   ├── RewardService.java          # Reward Service (Businesslogik)
│   │           │   └── QRCodeService.java          # QR-Code Service (Businesslogik)
│   │           ├── utility             # Hilfsfunktionen und Utilities
│   │           │   └── QRCodeCalculator.java      # Berechnungsklasse für Hash-Werte
│   │           └── Application.java    # Main Klasse, die die Spring Boot App startet
│   └── resources
│       ├── application.properties      # Konfiguration für Spring Boot (Datenbank, Server, etc.)
│       └── messages.properties         # Internationalisierungsdatei für Textressourcen
└── test
    ├── java
    │   └── de
    │       └── rewardrun_backend
    │           ├── IntegrationTests
    │           │   ├── EventServiceIntegrationTestNegative.java   # Negative Integrationstest für Event Service
    │           │   └── EventServiceIntegrationTestPositive.java   # Positive Integrationstest für Event Service
    │           └── UnitTests
    │               ├── Controller
    │               │   ├── EventController
    │               │   │   ├── EventControllerNegativeTest.java  # Negative Unit-Test für Event Controller
    │               │   │   └── EventControllerPositiveTest.java  # Positive Unit-Test für Event Controller
    │               │   ├── QrCodeController
    │               │   │   ├── QrCodeControllerNegativeTest.java  # Negative Unit-Test für QR Code Controller
    │               │   │   └── QrCodeControllerPositiveTest.java  # Positive Unit-Test für QR Code Controller
    │               │   ├── RewardController
    │               │       ├── RewardControllerTestNegative.java  # Negative Unit-Test für Reward Controller
    │               │       └── RewardControllerTestPositive.java  # Positive Unit-Test für Reward Controller
    │               ├── Mapper
    │               │   ├── EventMapperTestNegative.java          # Negative Unit-Test für Event Mapper
    │               │   └── EventMapperTestPositive.java          # Positive Unit-Test für Event Mapper
    │               ├── Service
    │               │   ├── EventService
    │               │   │   ├── EventServiceNegative.java         # Negative Unit-Test für Event Service
    │               │   │   └── EventServicePositive.java         # Positive Unit-Test für Event Service
    │               │   ├── QRCodeService
    │               │   │   ├── QRCodeServiceNegative.java        # Negative Unit-Test für QR Code Service
    │               │   │   └── QRCodeServicePositive.java        # Positive Unit-Test für QR Code Service
    │               │   ├── RewardService
    │               │       ├── RewardServiceTestNegative.java    # Negative Unit-Test für Reward Service
    │               │       └── RewardServiceTestPositive.java    # Positive Unit-Test für Reward Service
    │               └── Utility
    │                   ├── UtilityTestNegative.java              # Negative Unit-Test für Utility
    │                   └── UtilityTestPositive.java              # Positive Unit-Test für Utility
    └── resources
        └── test-application.properties    # Konfiguration für Tests
```