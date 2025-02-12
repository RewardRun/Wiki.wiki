```
src
├── main
│   ├── java
│   │   └── de
│   │       └── rewardrun_backend        # Hauptpaket für das Backend
│   │           ├── Controller          # Enthält die REST API Controller
│   │           ├── Exception           # Enthält Fehler- und Ausnahmebehandlungen
│   │           ├── Model               # Enthält die Datenmodelle
│   │           │   ├── Dto              # Data Transfer Objects für den Datenaustausch
│   │           │   ├── Mapper           # Mapper-Klassen zur Umwandlung von Entitäten und DTOs
│   │           ├── Repository          # Repositories für Datenbankzugriffe
│   │           ├── Service             # Service Layer mit der Businesslogik
│   │           ├── Utility             # Hilfsklassen und Utility-Funktionen
│   │           └── RewardRunBackendApplication  # Hauptklasse zum Starten der Spring Boot Anwendung
│   └── resources
│       └── application.properties      # Konfigurationsdateien für Spring Boot
│
└── test # sowohl positiv als auch negative Tests
    ├── java
    │   └── de
    │       └── rewardrun_backend
    │           ├── IntegrationTests    # Enthält Integrationstests
    │           │   ├── Controller       # Integrationstests für die Controller
    │           │   ├── Service          # Integrationstests für die Services
    │           └── UnitTests           # Enthält Unit-Tests
    │               ├── Controller       # Unit-Tests für die Controller
    │               ├── Mapper           # Unit-Tests für die Mapper-Klassen
    │               ├── Service          # Unit-Tests für die Services
    │               ├── Utility          # Unit-Tests für die Utility-Klassen
    └── resources
        └── test-application.properties  # Konfiguration für Tests
```