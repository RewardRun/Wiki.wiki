# Issues

- Issues werden erstellt für jede Funktion die hinzugefügt werden soll
- Issues werden mit den Labeln ~frontend, ~backend, ~DevOps oder ~GitLab  markiert um den Zuständigkeitsbereich zu markieren
- Issues werden mit einem Milestone gekennzeichnet (%"Erste fertige Version" , %"Finale Abgabe" )
- Issues werden den Personen assigned, die direkt dabei mitarbeiten

# Branches

- Branches werden über die dazugehörigen Issues erstellt
- Branches haben immer den source-branch [develop](../tags/develop)
- Branches müssen folgende Syntax haben: *feature/name* wobei name der Titel des Issues ist mit Bindestrichen getrennt (z.B. feature/create-mail-authentication)

# Merge Requests

- Merge Requests werden über die dazugehörigen Issues erstellt
- Merge Requests mergen immer in den branch [develop](../tags/develop)
- Merge Requests müssen so heißen wie die dazugehörigen Issues
- Merge Requests werden mit den Labeln ~frontend  oder/und ~backend  markiert um den Zuständigkeitsbereich zu markieren
- Merge Requests werden den Personen assigned, die direkt dabei mitarbeiten

# Commits

- Commits müssen folgende Syntax haben: *added: commit message* wobei added auch fixed, changed, despreceted, removed, security, performance oder other sein kann (added: neuen code hinzufügen, fixed: bestehende probleme gefixt, changed: bestehenden code aktualisieren, despreceted: veraltet Code und warscheinlich bald entfernt, removed: code gelöscht, security: sicherheits fix, performance: performance steigerung, other: other), die commit message sollte mit kurzen Worten beschreiben was gemacht wurde
- Wenn mehrere Arten von Operationen in einem Commit gemacht wurden dann mit Komma hintereinander schreiben (z.B. add: new code, fix: bug, update: existing code, delete: deleted code)
- Am Ende einer jeden commit message muss das jeweils zugehörige Issue mit #{Zahl des Issues} verlinkt werden

# Sprache

- Alles bis auf die Wiki-Einträge wird in Englisch geführt