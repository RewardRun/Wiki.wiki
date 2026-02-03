# Repositories

- [Frontend](https://github.com/RewardRun/Frontend) - Enthält den Code des Nextjs Typescript Code des Frontends
- [Backend](https://github.com/RewardRun/Backend) - Enthält den Code des Spring Boot Java Code des Backends
- [Compose](https://github.com/RewardRun/Compose) - Enthält die docker-compose.yml und Demo-Daten für die MongoDB
- [Wiki](https://github.com/RewardRun/Wiki)- Enthält das Wiki und Issues zu Organisatorischen Sachen
- [.github](https://github.com/RewardRun/.github) - Ein spezielles Github Repo für die ReadMe der Organisation
- [RewardRun](https://github.com/RewardRun/RewardRun) - Enthält den Legacy Code aus dem WS24/25

# Issues

- Issues werden für jede Funktion, die hinzugefügt werden soll, erstellt
- Issues werden mit den Labeln `bug`, `docu`, `epic`, `feature`, `github`, `hotfix`, `orga`, `wiki` markiert
- Issues werden mit einem Milestone gekennzeichnet (`Sprint 1`, `Sprint 2`, `Sprint 3`, `Sprint 4`, `Sprint 5`, `Sprint 6 - MediaNight`, `Sprint 7 - Abgabe`)
- Issues werden den Personen zugeteilt, die direkt dabei mitarbeiten

# Branches

- Branches werden über die dazugehörigen Issues erstellt
- Branches haben immer den source-branch develop
- Branches müssen folgende Syntax haben: *feature/name* wobei Name die Issue Nmmer und der Titel des Issues ist mit Bindestrichen getrennt (z.B. feature/12-create-mail-authentication)

# Merge Requests

- Merge Requests werden über die dazugehörigen Issues erstellt
- Merge Requests mergen immer in den branch develop
- Merge Requests müssen so heißen wie die dazugehörigen Issues
- Merge Requests werden mit den Labeln `bug`, `docu`, `epic`, `feature`, `github`, `hotfix`, `orga`, `wiki` markiert
- Merge Requests werden den Personen zugeteilt, die direkt dabei mitarbeiten

# Commits

- Commits müssen folgende Syntax haben: `#13 Add commit message` (Falsch: `Added commit message`), wobei die Nummer das Issue kennzeichnet und die Änderung im Imperativ geschrieben ist. Die commit message sollte mit kurzen Worten beschreiben was gemacht wurde
- Bei Commits, welche nicht zu einem Issue zuzuordnen sind, wird keine Issue Nummer und bei Hotfixes ein #Hotfix vorrangestellt (z.B. `#Hotfix Fix padding`) 
- Wenn mehrere Arten von Operationen in einem Commit gemacht wurden dann mit Komma hintereinander schreiben (z.B. `#13 Add commit message`, `#15 Refactor code`)

# Sprache

- Alles außer den Wiki-Einträgen ist in englischer Sprache