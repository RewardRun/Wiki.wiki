## Frontend:
```
public                          # Ressourcen, die direkt vom Webserver bereitgestellt werden und über die URL zugänglich sind
src
├── app                         # Next.js App Router
│   ├── [lang]                  # dynamischer Sprachpfad (z.B. /de, /en)
│   │   ├── [eventName]         # dynamischer Eventname (z.B. /medianight)
│   │   │   └── [eventIdentifier] # eindeutige Event-ID
│   │   │       ├── map         # Kartenansicht
│   │   │       │   ├── (components) # UI-Komponenten für die Karte
│   │   │       ├── rewards     # Belohnungs-/Reward-Screen
│   │   │       │   ├── (components)
│   │   │       ├── scanner     # QR-Code Scanner
│   │   │       │   ├── (components)
│   │   │
│   │   ├── administration     # Admin-Bereich
│   │   │   ├── (components)   # Admin UI-Komponenten
│   │   │   ├── [eventName]    # Admin-Ansicht pro Event
│   │   │
│   │   ├── forgot-password    # Zukünftige PasswortVergessen-Seite
│   │   │   ├── (components)
│   │   │
│   │   ├── home               # Startseite
│   │   │   ├── (components)
│   │   │
│   │   ├── login              # Zukünftige Login-Seite
│   │   │   ├── (components)
│   │   │
│   │   ├── register           # Zukünftige Registrierung-Seite
│   │   │   ├── (components)
│   │   │
│   │   ├── globals.css        # globale Styles
│   │   ├── layout.tsx         # Root-Layout pro Sprache
│   │   └── page.tsx           # Root-Page pro Sprache
│
├── assets                      # Nicht öffentlich zugängliche statische Assets 
│   └── fonts                   # Schriftarten
│
├── components                  # Wiederverwendbare UI-Komponenten
│   └── ui                      # Design-System Komponenten (Buttons, Inputs, etc.)
│
├── services                    # Externe Dienste & Logik
│   ├── api                     # API-Calls & Konfiguration
│   ├── indexeddb               # IndexedDB Wrapper
│   ├── providers               # React Context Provider (Theme, Auth, etc.)
│   └── i18n                    # Internationalisierung
│       └── dictionaries        # Sprachdateien (JSON)
│
├── styles                      # Tailwind-Class-Variablen
├── types                       # TypeScript Typdefinitionen
└── utils                       # Hilfsfunktionen
```