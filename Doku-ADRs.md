# 1. Architektur-Entscheidungsprotokoll (ADR): Entscheidung zwischen Tailwind, Bootstrap und Plain CSS

## Kontext und Problemstellung

Wir müssen uns für ein CSS-Framework für unser neues Webprojekt entscheiden. Die Hauptkriterien sind Benutzerfreundlichkeit, Flexibilität und Wartbarkeit.

## Betrachtete Optionen

* Tailwind CSS
* Bootstrap
* Plain CSS

## Vor- und Nachteile der Optionen

### Tailwind CSS
**Vorteile:**
- Sehr anpassbar und flexibel.
- Konsistentes Design-System ohne eigenen CSS-Code schreiben zu müssen.
- Unterstützt komponentenbasierte Gestaltung.

**Nachteile:**
- Lernaufwand für diejenigen, die mit dem Framework nicht vertraut sind.
- Kann zu ausführlichem HTML mit vielen Utility-Klassen führen.
- Anfangssetup und Konfiguration können zeitaufwändig sein.

### Bootstrap
**Vorteile:**
- Gut dokumentiertes und weit verbreitetes Framework.
- Vorgefertigte Komponenten beschleunigen die Entwicklung.
- Eingebaute Prinzipien für responsives Design.

**Nachteile:**
- Begrenzte Flexibilität im Vergleich zu Tailwind/CSS.
- Anpassung des Designs kann herausfordernd sein und erfordert möglicherweise viele Überschreibungen.
- Kann zu einem "Bootstrap-Look" führen, wenn nicht richtig angepasst.

### Plain CSS
**Vorteile:**
- Volle Kontrolle über das Design und die Stile.
- Keine Abhängigkeit von externen Bibliotheken oder Frameworks.
- Leichtgewichtig, keine zusätzlichen Dateien erforderlich außer dem selbst geschriebenen CSS.

**Nachteile:**
- Langsamere Entwicklungszeit, da alles von Grund auf erstellt werden muss.
- Kann unüberschaubar und schwer wartbar werden, wenn das Projekt wächst.
- Fehlende vordefinierte Lösungen für responsives Design.

## Entscheidungsergebnis

Gewählte Option: **Tailwind CSS**, da es eine gute Balance aus Benutzerfreundlichkeit, Flexibilität und Wartbarkeit bietet, ohne die Nachteile eines Frameworks wie Bootstrap oder der Zeitintensität von selbst geschriebenem CSS.

## Konsequenzen

- Das Team wird einige Zeit benötigen, um Tailwind CSS zu lernen.
- Das anfängliche Setup könnte länger dauern, aber die Entwicklungsgeschwindigkeit wird steigen, sobald das Team mit dem Framework vertraut ist.
- Das Projekt wird von einem konsistenten Design-System und einem skalierbaren Ansatz für das Styling profitieren.

---

# 2. Architektur-Entscheidungsprotokoll (ADR): Entscheidung zwischen Microservice-Architektur, Microkernel-Architektur und Schichtbasierter Architektur

## Kontext und Problemstellung

Wir müssen eine geeignete Software-Architektur für unser neues Projekt auswählen. Das Projekt nutzt React mit Tailwind CSS, Spring Boot mit Java und eine MongoDB-Datenbank. Die Hauptkriterien für die Wahl der Architektur sind Entwicklungsaufwand und Performance.

## Betrachtete Optionen

* Microservice-Architektur
* Microkernel-Architektur
* Schichtbasierte Architektur

## Vor- und Nachteile der Optionen

### Microservice-Architektur
**Vorteile:**
- Hohe Skalierbarkeit und Flexibilität
- Klare Trennung von Verantwortlichkeiten und Services, was die Wartbarkeit verbessert.

**Nachteile:**
- Komplexes Management
- Höherer Entwicklungs- und Wartungsaufwand durch verteilte Systeme.

### Microkernel-Architektur
**Vorteile:**
- Modularität, da Kernfunktionalitäten im Microkernel liegen und Erweiterungen als Plugins implementiert werden.
- Flexibilität und Anpassbarkeit durch einfache Erweiterbarkeit.

**Nachteile:**
- Kann zu Performanceproblemen führen, wenn zu viele Plugins verwendet werden.
- Höhere Komplexität bei der Implementierung und Integration von Erweiterungen.

### Schichtbasierte Architektur
**Vorteile:**
- Einfache Struktur und leicht verständlich.
- Trennung der Verantwortlichkeiten in klare Schichten
- Gute Wartbarkeit und Testbarkeit durch klar definierte Schnittstellen zwischen den Schichten.

**Nachteile:**
- Kann zu starren Strukturen führen, die schwer anzupassen sind, wenn sich die Anforderungen ändern.
- Nicht so flexibel und skalierbar wie Microservices.

## Entscheidungsergebnis

Gewählte Option: **Schichtbasierte Architektur**, da sie eine gute Balance zwischen Verständlichkeit, Wartbarkeit und Entwicklungsaufwand bietet. Es passt gut zu unserem Technologie-Stack mit React, Tailwind CSS, Spring Boot und MongoDB.

## Konsequenzen

- Das Projekt wird klar strukturierte Schichten haben.
- Das Team kann sich auf die Entwicklung und Verbesserung einzelner Schichten konzentrieren, ohne sich um die Komplexität einer Microservice-Architektur kümmern zu müssen.
- Die Entscheidung ermöglicht eine einfachere Integration und Handhabung unseres aktuellen Technologie-Stacks, ohne dass umfangreiche zusätzliche Tools oder Frameworks benötigt werden.

---

# 3. Architektur-Entscheidungsprotokoll (ADR): Entscheidung zwischen TypeScript und JavaScript

## Kontext und Problemstellung

Wir müssen eine geeignete Programmiersprache für das Frontend unseres neuen Projekts auswählen. Das Projekt nutzt React mit Tailwind CSS. Die Hauptkriterien für die Wahl der Sprache sind Entwicklungsproduktivität und Wartbarkeit.

## Betrachtete Optionen

* TypeScript
* JavaScript

## Vor- und Nachteile der Optionen

### TypeScript
**Vorteile:**
- Statische Typüberprüfung reduziert Laufzeitfehler und verbessert die Codequalität.
- Bessere Unterstützung durch moderne Entwicklungswerkzeuge (IDE-Integration, Autovervollständigung, Refactoring).

**Nachteile:**
- Etwas längere Lernkurve für die, die nur JavaScript gewohnt sind.
- Erfordert eine Kompilierung, was den Build-Prozess verlängern kann.

### JavaScript
**Vorteile:**
- Weit verbreitet und von allen modernen Browsern nativ unterstützt.
- Kürzere Entwicklungszeit für einfache und kleine Projekte.
- Keine zusätzliche Kompilierung nötig, sofortige Ausführung möglich.

**Nachteile:**
- Keine statische Typüberprüfung, was zu mehr Laufzeitfehlern führen kann.
- Weniger Unterstützung durch Entwicklungswerkzeuge im Vergleich zu TypeScript.
- Erhöhtes Risiko für schwer auffindbare Fehler durch dynamische Typisierung.

## Entscheidungsergebnis

Gewählte Option: **TypeScript**, da es eine bessere Typensicherheit, Wartbarkeit und Unterstützung durch IDEs bietet.

## Konsequenzen

- Das Projekt wird von der Typüberprüfung profitieren, was zu weniger Laufzeitfehlern und höherer Codequalität führt.
- Das Team wird etwas Zeit investieren müssen, um sich in TypeScript einzuarbeiten, wird jedoch langfristig von den Vorteilen in Bezug auf Wartbarkeit und Produktivität profitieren.

# 4. Architektur-Entscheidungsprotokoll (ADR): Entscheidung zwischen Next.js und React

## Kontext und Problemstellung

Wir müssen uns entscheiden, ob wir Next.js oder reines React für unser neues Webprojekt verwenden. Die Hauptkriterien sind Performance, SEO-Freundlichkeit, Entwicklungszeit und Skalierbarkeit.

## Betrachtete Optionen

- **Next.js**
- **Reines React**

## Vor- und Nachteile der Optionen

### Next.js
**Vorteile:**
- Server-Side Rendering (SSR) und Static Site Generation (SSG) direkt integriert, was die SEO-Performance erheblich verbessert.
- Integriertes Routing-System (Dateibasierend), wodurch die Konfiguration eines Routers entfällt.
- Unterstützt Edge-Rendering und API-Routen, wodurch Backend-Funktionalitäten einfacher eingebaut werden können.
- Gute Dokumentation und Unterstützung für gängige Anwendungsfälle.

**Nachteile:**
- Komplexität und Overhead, insbesondere wenn SSR/SSG nicht benötigt werden.
- Kann für kleinere Projekte oder einfache SPAs überdimensioniert wirken.
- Höherer Einstieg für Entwickler, die nur mit Client-Side Rendering (CSR) gearbeitet haben.

### Reines React
**Vorteile:**
- Volle Kontrolle über die Anwendungsarchitektur und Konfiguration.
- Keine vorgefertigten Einschränkungen oder Vorgaben von Frameworks.
- Gut geeignet für kleinere Projekte oder Anwendungen, die primär CSR nutzen.

**Nachteile:**
- Fehlen von SSR/SSG-Funktionen, was die SEO-Performance beeinträchtigen kann.
- Erfordert zusätzliche Bibliotheken und Konfiguration für Routing (z. B. React Router) oder State-Management.
- Kann zu mehr Entwicklungsaufwand führen, da wichtige Funktionen wie SSR manuell implementiert werden müssen.

## Entscheidungsergebnis

**Gewählte Option:** **Next.js**, da es eine umfassendere Lösung bietet, die insbesondere bei Projekten mit SEO-Anforderungen, Performance-Bedürfnissen und serverseitigen Anforderungen sinnvoll ist. Zudem beschleunigen die integrierten Funktionen wie Routing und API-Routen die Entwicklung.

## Konsequenzen

- Das Team wird sich mit den zusätzlichen Konzepten von Next.js (z. B. SSR, SSG, ISR) vertraut machen müssen.
- Die Entwicklung von SEO-freundlichen und performanten Anwendungen wird durch die Funktionen von Next.js erleichtert.
- Der initiale Overhead wird durch langfristige Wartbarkeit und Skalierbarkeit ausgeglichen.

# Architektur-Entscheidungsprotokolle (ADR)

# 5. Architektur-Entscheidungsprotokoll (ADR):  Entscheidung zwischen Keycloak und Self-Hosted Authentifizierungslösung

## Kontext und Problemstellung

Für das Projekt wird eine zentrale Authentifizierungs- und Autorisierungslösung benötigt. Die Anforderungen umfassen Single Sign-On (SSO), Rollen- und Rechtemanagement, Skalierbarkeit, Sicherheit sowie einfache Integration in bestehende und zukünftige Services.

Zur Auswahl stehen:

* Einsatz von **Keycloak** als Identity- und Access-Management-System
* Entwicklung bzw. Betrieb einer **eigenen (Self-Hosted) Authentifizierungslösung**

## Betrachtete Optionen

* **Keycloak**
* **Self-Hosted Auth-Lösung (Eigenentwicklung)**

## Vor- und Nachteile der Optionen

### Keycloak

**Vorteile:**

* Vollwertiges Identity-Management-System mit Unterstützung für OAuth2, OpenID Connect, SAML.
* Integriertes Rollen-, Gruppen- und Rechtemanagement.
* Single Sign-On (SSO) und Identity Federation (z. B. LDAP, externe Identity Provider).
* Hoher Sicherheitsstandard durch etablierte Open-Source-Lösung.
* Gute Skalierbarkeit und produktionsreife Architektur.
* Spart Entwicklungszeit, da keine Eigenimplementierung nötig ist.

**Nachteile:**

* Zusätzliche Infrastruktur- und Betriebs-Komplexität.
* Einarbeitung in das System notwendig.
* Overhead für sehr kleine oder einfache Projekte.

### Self-Hosted Auth-Lösung

**Vorteile:**

* Volle Kontrolle über Architektur, Datenhaltung und Sicherheitskonzepte.
* Keine Abhängigkeit von externen Framework-Strukturen.
* Schlanke Lösung möglich, wenn nur einfache Authentifizierung benötigt wird.

**Nachteile:**

* Hoher Entwicklungsaufwand.
* Sicherheitsrisiken durch Eigenimplementierung (Fehleranfälligkeit).
* Wartung, Updates und Sicherheits-Patches müssen selbst umgesetzt werden.
* Fehlende Standardfeatures wie SSO, Federation, Token-Management.

---

### Entscheidungsergebnis

**Gewählte Option:** **Keycloak**

Keycloak wird gewählt, da es eine standardisierte, sichere und skalierbare Lösung für Authentifizierung und Autorisierung bietet. Die vorhandenen Funktionen (SSO, Rollen, Protokollstandards) reduzieren Entwicklungsaufwand und Sicherheitsrisiken erheblich.

### Konsequenzen

* Zusätzliche Infrastrukturkomponente im Systembetrieb.
* Einarbeitung des Teams in Keycloak notwendig.
* Langfristig geringerer Wartungs- und Entwicklungsaufwand.
* Hohe Sicherheit und Skalierbarkeit der Authentifizierungsarchitektur.

# 6. Architektur-Entscheidungsprotokoll (ADR): : Migration von Hochschul-GitLab zu eigenem GitHub

## Kontext und Problemstellung

Bisher wird das von der Hochschule bereitgestellte GitLab für Versionsverwaltung, CI/CD und Projektorganisation genutzt. Mit zunehmender Projektgröße und langfristiger Perspektive entstehen Einschränkungen durch institutionelle Abhängigkeiten, Zugriffsrechte und Infrastrukturkontrolle.

Zur Auswahl stehen:

* Weiterverwendung des **Hochschul-GitLab**
* Migration zu einem **eigenen GitHub-Account / eigener GitHub-Organisation**

## Betrachtete Optionen

* **Hochschul-GitLab**
* **Eigenes GitHub (Cloud-basiert)**

## Vor- und Nachteile der Optionen

### Hochschul-GitLab

**Vorteile:**

* Kostenlos nutzbar.
* Bestehende Infrastruktur.
* Integration in Hochschul-Accounts.

**Nachteile:**

* Abhängigkeit von Hochschulverwaltung und IT-Richtlinien.
* Eingeschränkte Rechte- und Zugriffsverwaltung.
* Kein langfristiger Betrieb nach Studienende garantiert.
* Eingeschränkte Kontrolle über Backup, Migration und Integrationen.

### Eigenes GitHub

**Vorteile:**

* Volle Kontrolle über Repositories, Organisation und Zugriffsrechte.
* Unabhängigkeit von institutionellen Strukturen.
* Hohe Verfügbarkeit und Skalierbarkeit.
* Große Community und Ökosystem.
* Integration mit CI/CD, Cloud-Services und DevOps-Tools.
* Langfristige Nutzbarkeit auch nach Studien- oder Projektende.

**Nachteile:**

* Abhängigkeit von externem Anbieter (GitHub/Microsoft).
* Eventuelle Kosten bei Nutzung erweiterter Features.

---

## Entscheidungsergebnis

**Gewählte Option:** **Migration zu eigenem GitHub**

Die Migration zu einem eigenen GitHub wird durchgeführt, um Unabhängigkeit von der Hochschulinfrastruktur zu erreichen, langfristige Projektstabilität zu gewährleisten und volle Kontrolle über Repositories, Zugriffe und Integrationen zu erhalten.

---

## Konsequenzen

* Einmaliger Migrationsaufwand.
* Aufbau einer eigenen GitHub-Organisation.
* Langfristige Unabhängigkeit und Skalierbarkeit.
* Professionellere Projektstruktur für zukünftige Weiterentwicklung.

