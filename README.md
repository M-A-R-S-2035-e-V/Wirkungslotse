# kbProject

Gesamtprojekt der Klimaboomer-/Wirkungslotse-Plattform. Dieses Repository ist ein
**Super-Repo**: Die eigentlichen Projekte sind Git-Submodule. Ein Commit hier hält fest,
welche Stände der Teilprojekte zusammengehören.

## Inhalt

| Ordner | Art | Inhalt |
|---|---|---|
| `kbServerV2/` | Submodul, ASP.NET Core (.NET 10) | Backend / REST-API. EF Core mit SQLite (lokal) oder Postgres (Produktion). API-Beschreibung in `kbServerV2/REST-API.md` |
| `kbData/` | Submodul, .NET-Bibliothek | Gemeinsame DTOs (Datenvertrag zwischen Server, kbSharpApi und kbManager) |
| `kbAi/` | Submodul, .NET-Bibliothek | AI-Kern ohne Datenbank (OpenAI-Aufrufe, Prompts als Textdateien) |
| `projectCompass/` | Submodul, .NET-Bibliothek | Projekt-Kompass: Skill-Analyse, Aufgabenerzeugung, Taxonomie, Embeddings |
| `kbSharpApi/` | Submodul, .NET-Bibliothek | C#-Client für die REST-API von kbServerV2 |
| `kbManager/` | Submodul, Blazor WASM + MudBlazor | Admin-Oberfläche (Benutzer, Projekte, Teams, Taxonomie, AI-History, Audit) |
| `kbFrontend/` | Submodul, Next.js 16 / Node 26 | Web-Frontend für die Nutzer (statischer Export) |
| `kbAi.Cli/`, `projectCompass.Cli/` | lokal, nicht im Repo | Kommandozeilen-Starter für kbAi bzw. den Kompass (Tests, Vergleiche) |
| `deploy/` | lokal, nicht im Repo | Compose-Dateien, Caddy, Zertifikate, Backup- und Deploy-Skripte – enthält Schlüssel, darum ignoriert |
| `doc/`, `3thParty/`, `Projektkompass-V4/` | lokal, nicht im Repo | Unterlagen, Altprojekte, Node-Referenzstand des Kompass |

### Abhängigkeiten

```
kbServerV2 ──► kbData, kbAi, projectCompass
kbManager  ──► kbData, kbSharpApi
kbSharpApi ──► kbData
kbFrontend     (eigenständig, spricht nur die REST-API)
```

Die .NET-Projekte verweisen per `ProjectReference` auf `../kbData` usw. Darum müssen alle
Submodule nebeneinander in diesem Ordner liegen, und Docker-Builds laufen mit diesem Ordner
als Build-Kontext.

## Auschecken und Submodule

```bash
git clone --recurse-submodules git@github.com:M-A-R-S-2035-e-V/Wirkungslotse.git kbProject
```

Bei einem bestehenden Klon ohne Submodule:

```bash
git submodule update --init --recursive
```

Arbeitsablauf bei Änderungen in einem Teilprojekt:

1. Im Submodul-Ordner normal committen und pushen.
2. Im Root `git add <ordner>` und committen – damit ist der neue Stand der Kombination festgehalten.

Alle Submodule auf den neuesten Stand ihres Remote-Branches holen:

```bash
git submodule update --remote
```

## Voraussetzungen

- .NET SDK 10
- Node 26 (über nvm), npm
- Docker mit BuildKit
- optional: lokaler Postgres 16 mit pgvector zum Testen gegen Postgres

## Lokal bauen und starten

### Backend (kbServerV2)

```bash
cd kbServerV2
dotnet build kbServer.sln
./start.sh
```

`start.sh` startet mit SQLite (`dataBase/`), Auth an, auf `http://localhost:8080`.
Weitere Umgebungsvariablen (`DB_PROVIDER`, `AUTH_REQUIRED`, `CORS_ALLOWED_ORIGINS`, …) siehe
`kbServerV2/README.md`. Für AI-Funktionen wird ein OpenAI-Schlüssel benötigt.

Tests: `kbServerV2/tests/` (u. a. `compass-jobs`, `compass-compare`) sowie die Starter
`compasstest` und `compasscompare` im Server-Ordner.

### Admin-Oberfläche (kbManager)

```bash
dotnet run --project kbManager --launch-profile http
```

Läuft auf `http://localhost:3334` und erwartet das Backend auf `localhost:8080`.
Die Sitzung liegt nur im Speicher: Neuladen der Seite meldet bewusst ab.

### Frontend (kbFrontend)

```bash
cd kbFrontend
npm ci
npm run dev        # http://localhost:3333
npm run build      # statischer Export nach out/
npm run check      # TypeScript-Prüfung
```

Hinweis: `next build` schreibt `next-env.d.ts` um – die Änderung nicht einchecken.

## Docker-Images

Alle Builds werden **aus diesem Root-Ordner** gestartet, weil die Dockerfiles die
Nachbarprojekte (kbData, kbAi, …) in den Build-Kontext brauchen.

| Image | Befehl | Dockerfile |
|---|---|---|
| `kbserver:latest` | `./dbuildB` | `kbServerV2/Dockerfile` |
| `kb-frontend:latest` | `./dbuildF` | `kbFrontend/Dockerfile` |
| `kb-manager:latest` | `./dbuildM` | `kbManager/Dockerfile` |

Direkt mit Docker:

```bash
docker build -f kbServerV2/Dockerfile -t kbserver:latest .
docker build -f kbFrontend/Dockerfile -t kb-frontend:latest .
docker build -f kbManager/Dockerfile  -t kb-manager:latest .
```

`dbuildB` und `dbuildF` legen zusätzlich ein `docker save`-Archiv unter `deploy/images/` ab.

Was nicht ins Image gehört, regelt jeweils die `<Dockerfile>.dockerignore` neben dem
Dockerfile (BuildKit nimmt sie automatisch; Pfade darin sind relativ zum Root). Die lokalen
Embedding-Sicherungen (`kbServerV2/dataBase/taxonomie/backup/`) sind im csproj vom Build
ausgeschlossen.

## Deployment

Der Server-Verbund läuft per Docker Compose (`deploy/docker-compose.yml`):

| Dienst | Image |
|---|---|
| caddy | `caddy:2-alpine` – TLS und Reverse-Proxy |
| postgres | `pgvector/pgvector:pg16` |
| opensearch | `opensearchproject/opensearch:2.15.0` |
| spacy-de | `kbserverv2-spacy-de:latest` (aus `kbServerV2/docker/spacy-de`) |
| backend | `kbserver:latest` |
| frontend | `kb-frontend:latest` |
| manager | `kb-manager:latest` |

Ablauf: Image bauen → mit `docker save` als `.tar` sichern → auf den Server übertragen →
dort `docker load -i <datei>.tar` und `docker compose up -d`.
Die Skripte dafür liegen in `deploy/` (`deployKBS-B` Backend, `deployKBS-F` Frontend,
`deployKBS-M` Manager, `deployKBS-all` alles inkl. Compose-Datei; `cloud/` und `vm/` für
die weiteren Zielsysteme). Datenbank-Sicherung: `deploy/backup-postgres.sh`,
Wiederherstellung: `deploy/restore-postgres.sh`.

Neue Datenbankspalten brauchen keine Migration: der Server ergänzt fehlende Spalten beim
Start selbst (SQLite und Postgres).
