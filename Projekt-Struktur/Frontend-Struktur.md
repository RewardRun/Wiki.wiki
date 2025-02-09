## Frontend:
```
public                          # Ressourcen, die direkt vom Webserver bereitgestellt werden und über die URL zugänglich sind.
src  
├── app                         # Next.js App Router
│   └── [lang]                  # dynamischer Pfad für die Sprache (z.B. /de/ oder /en/)
│       ├── [eventName]         # dynamischer Pfad für das Event (z.B. /medianight/)
│       │   ├── rewards         # page.tsx für den Screen mit den Belohnungen 
│       │   │   └── components  # UI-Komponenten für den Reward-Bereich
│       │   ├── scanner         # page.tsx für den Screen mit dem QR-Code Scanner
│       │   │   └── components  # UI-Komponenten für den Scanner
│       │   └── map             # page.tsx für den Screen mit der Karte   
│       │       └── components  # UI-Komponenten für die Karte
│       └── home                # Startseite der Anwendung
│           └── components      # UI-Komponenten für die Home-Seite
├── assets                      # Statische Assets wie Bilder, Schriftarten und Styles, die nicht über die URL zugänglich sind  
│   └── fonts                   # Enthält Schriftarten für die Anwendung
├── components                  # Wiederverwendbare UI-Komponenten, die wiederum aus Komponenten aus ui bestehen
│   └── ui                      # UI-spezifische Komponenten (Buttons, Formulare usw.)
├── services                    # Externe Dienste und APIs  
│   ├── api                     # API-Dienstinteraktionen und -konfigurationen  
│   ├── indexeddb               # Wrapper für IndexedDB zur Speicherung von Daten im Browser
│   ├── providers               # Kontexte, für die Verwaltung von Zuständen und die Bereitstellung von Funktionen (z.B. Color theme)
│   └── i18n                    # Internationalisierungs- und Lokalisierungsdienste  
│       └── dictionaries        # JSON-Dateien mit Sprachübersetzungen
├── types                       # Typendefinitionen für TypeScript, um die Anwendung typsicher zu machen
└── utils                       # Hilfsfunktionen und Utilities
```