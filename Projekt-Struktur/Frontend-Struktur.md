## Frontend:
```
public                 # Ressourcen, die direkt vom Webserver bereitgestellt werden und über die URL zugänglich sind.
src  
├── app                # Next.js App Router 
│   └── [event]        # dynamischer Pfad für das Event (z.B. /medianight/), enthält page.tsx für die landing page
│       ├── rewards    # page.tsx für den Screen mit den Belohnungen 
│       ├── scanner    # page.tsx für den Screen mit dem QR-Code Scanner
│       └── map        # page.tsx für den Screen mit der Karte   
├── assets             # Statische Assets wie Bilder, Schriftarten und Styles, die nicht über die URL zugänglich sind  
├── components         # Wiederverwendbare UI-Komponenten, die wiederum aus Komponenten aus ui bestehen
│   └── ui             # UI-spezifische Komponenten (Buttons, Formulare usw.)  
├── hooks              # Benutzerdefinierte React-Hooks (z.B. useDebounce oder useCurrentUser)
├── services           # Externe Dienste und APIs  
│   ├── api            # API-Dienstinteraktionen und -konfigurationen  
│   ├── providers      # Kontexte, für die Verwaltung von Zuständen und die Bereitstellung von Funktionen (z.B. Color theme)
│   └── i18n           # Internationalisierungs- und Lokalisierungsdienste  
└── utils              # Hilfsfunktionen und Utilities
```