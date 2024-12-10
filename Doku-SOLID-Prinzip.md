# Single Responsibility Principle (SRP)
## Definition: 
Jede Klasse sollte nur eine Aufgabe bearbeiten.
## Anwendung im Projekt:
- **Model-Klassen** (z.B. _AuthUser.java_, _Product.java_) sind ausschließlich für die Repräsentation der Datenstrukturen zuständig
- **Repository-Klassen** (z.B. _AuthUserRepository.java_, _ProductRepository.java_) sind verantwortlich für den Datenzugriff und die Datenpersistenz
- **Service-Klassen** (z.B. _UserService.java_, _ProductService.java_) enthalten die Logik und koordinieren die Operationen zwischen den verschiedenen Komponenten.
- **Controller-Klassen** (z.B. _UserController.java_, _ProductController.java_) sind für die Verarbeitung der HTTP-Anfragen und -Antworten zuständig
- **Config-Klassen** (z.B. _SecurityConfig.java_) sind nur für die Konfiguration der Sicherheitsmechanismen und Webzugriffe zuständig


# Open Closed Principle (OCP)
## Definition: 
Offen für Erweiterung, geschlossen für Veränderung
## Anwendung im Projekt:
**Interfaces** (z.B. _ProductInterface.java_, _UserInterface.java_) ermöglichen die Erweiterung von Funktionalitäten durch Implementierung neuer Klassen, ohne bestehende Klassen zu verändern.
Neue Services oder Repositories können einfach durch Implementierung der bestehenden Interfaces hinzugefügt werden, ohne den bestehenden Code zu modifizieren


# Liskov Substitution Principle (LSP)
## Definition: 
Unterklassen erweitern Oberklassen; Unterklassen dürfen Verhalten der Oberklassen nicht einschränken
## Anwendung im Projekt:
**Service-Implementierungen** (z.B. _AuthUserDetailsService.java_ implementiert _UserInterface.java_) können problemlos durch andere Implementierungen ersetzt werden, solange diese das gleiche Interface haben.
Dies stellt sicher, dass der Austausch von Service-Implementierungen keine negativen Auswirkungen auf die Funktionalität hat
 
# Interface Segregation Principle (ISP)
## Definition: 
Große Schnittstellen in kleinere, modularere Schnittstellen aufteilen
## Anwendung im Projekt:
Kleinere, spezialisierte **Interfaces** (z.B. _EmailValidatorInterface.java_, _SendEmailInterface.java_) werden anstelle eines großen Interfaces verwendet.
Dies ermöglicht es den Klassen, nur die Methoden zu implementieren, die sie tatsächlich benötigen, was die Verständlichkeit und Wartbarkeit erhöht


# Dependency Inversion Principle (DIP)
## Definition: 
**Abstraktionen** (_Interfaces_) sollten nicht von Details (konkreten Implementierungen) abhängen. Details sollten von Abstraktionen abhängen
## Anwendung im Projekt:
- **Service-Klassen** (z.B. _UserService.java_) hängen von **Interfaces **(z.B. _UserInterface.java_) ab, nicht von konkreten Implementierungen.
- **Dependency Injection** wird verwendet, um Abhängigkeiten zur Laufzeit bereitzustellen, was die      Flexibilität und Testbarkeit des Codes erhöht. 
Die Injections wurden jeweils mit den Annotations aus der SpringBoot Bibliothek realisiert 
(z.B. _@Autowired_, _@Mock_ oder _@Configuration_)

