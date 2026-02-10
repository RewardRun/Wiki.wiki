```
src
├── main
│   ├── java
│   │   └── de
│   │       └── rewardrun_backend
│   │           ├── Config                      # Configuration classes
│   │           ├── Controller                  # REST API controllers
│   │           │   ├── Open                     # Public endpoints
│   │           │   └── Organizer                # Organizer-only endpoints
│   │           ├── Exception                   # Custom exceptions
│   │           ├── Model                       # Data models
│   │           │   ├── Dto                      # Data transfer objects
│   │           │   └── Mapper                   # Entity/DTO mappers
│   │           ├── Repository                  # Database access layer
│   │           ├── Service                     # Business logic
│   │           ├── Utility                     # Helper classes
│   │           └── RewardRunBackendApplication.java  # Main application class
│   └── resources
│       └── application.properties              # Application configuration
│
└── test                                        # Positive & negative tests
    ├── java
    │   └── de
    │       └── rewardrun_backend
    │           ├── IntegrationTests            # Integration tests
    │           │   ├── Negative
    │           │   └── Positive
    │           └── UnitTests                   # Unit tests
    │               ├── Config                   # Test configuration
    │               ├── Mapper                   # Mapper tests
    │               ├── Service                  # Service layer tests
    │               ├── Utility                  # Utility tests
    │               └── WebLayerTests            # Controller tests
    │                   └── Open
    └── resources
        └── test-application.properties         # Test configuration
```