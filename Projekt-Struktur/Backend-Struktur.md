```
src
├── main
│   ├── java
│   │   └── de
│   │       └── rewardrun_backend
│   │           ├── Config                      # Konfigurationsklassen
│   │           ├── Controller                  # REST-API-Controller
│   │           │   ├── Open                    # Öffentliche Endpunkte
│   │           │   └── Organizer               # Endpunkte nur für Organisatoren
│   │           ├── Exception                   # Benutzerdefinierte Ausnahmen
│   │           ├── Model                       # Datenmodelle
│   │           │   ├── Dto                     # Datenübertragungsobjekte (DTOs)
│   │           │   └── Mapper                  # Mapper zwischen Entitäten und DTOs
│   │           ├── Repository                  # Datenbankzugriffsschicht
│   │           ├── Service                     # Geschäftslogik
│   │           ├── Utility                     # Hilfsklassen
│   │           └── RewardRunBackendApplication.java  # Hauptanwendungsklasse
│   └── resources
│       └── application.properties              # Anwendungskonfiguration
│
└── test                                        # Positive & negative Tests
    ├── java
    │   └── de
    │       └── rewardrun_backend
    │           ├── IntegrationTests            # Integrationstests
    │           │   ├── Negative                # Negative Testfälle
    │           │   └── Positive                # Positive Testfälle
    │           └── UnitTests                   # Unit-Tests
    │               ├── Config                  # Tests für Konfiguration
    │               ├── Mapper                  # Tests für Mapper
    │               ├── Service                 # Tests für Service-Schicht
    │               ├── Utility                 # Tests für Hilfsklassen
    │               └── WebLayerTests           # Controller-Tests (Web-Schicht)
    │                   └── Open                # Tests für öffentliche Endpunkte
    └── resources
        └── test-application.properties         # Testkonfiguration

```