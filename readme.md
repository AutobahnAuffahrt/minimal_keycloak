# minimal_keycloak

Ein minimaler Keycloak-Setup per **Docker Compose** inkl. **PostgreSQL**.

## Inhalt

- `docker-compose.yml` startet:
  - `keycloak` (aus `keycloak.dockerfile` gebaut)
  - `postgres` (persistente Daten via Volume)
- `keycloak.dockerfile` baut ein Keycloak-Image mit aktiviertem Health/Metrics Support und DB-Vendor `postgres`.

## Voraussetzungen

- Docker + Docker Compose (Compose V2)
- Ports frei:
  - `8080` (Keycloak)
- Optional: ein Hostname/DNS, den du für `KC_HOSTNAME` verwenden willst

## Quickstart

1. Repository klonen
2. Container starten:

```bash
docker compose up --build
```

3. Keycloak öffnen:

- http://localhost:8080

Login (Default aus `docker-compose.yml`):
- User: `admin`
- Passwort: `admin`

## Wichtige Konfiguration

### Datenbank (Postgres)

Im Compose wird Postgres so konfiguriert:

- DB: `keycloak`
- User: `keycloak`
- Passwort: `keycloak`

Die Daten werden persistent gespeichert in:

- Docker Volume: `postgres_data`

### Hostname / Redirects (KC_HOSTNAME)

Keycloak generiert Links (Redirects, Issuer URL, etc.) anhand des Hostnames. Daher ist `KC_HOSTNAME` wichtig.

In `docker-compose.yml` ist aktuell gesetzt:

- `KC_HOSTNAME=localhost`

Wenn du Keycloak unter einem echten DNS-Namen betreibst (z.B. `auth.example.com`), ändere das entsprechend:

```yaml
environment:
  KC_HOSTNAME: auth.example.com
```

Für lokale Entwicklung ist zusätzlich gesetzt:

- `KC_HOSTNAME_STRICT=false`
- `KC_HTTP_ENABLED=true`
- Startmodus: `start-dev`

## Stoppen / Aufräumen

Stoppen:

```bash
docker compose down
```

Stoppen inkl. Löschen der DB-Daten (Achtung: Datenverlust):

```bash
docker compose down -v
```

## Hinweise

- Dieses Setup ist für **lokale Entwicklung / minimalen Betrieb** gedacht.
- Für Produktion brauchst du typischerweise:
  - TLS/Reverse-Proxy (und passende `KC_PROXY` / Hostname-Settings)
  - sichere Secrets/Passwörter
  - Backups für Postgres
  - härtere Hostname-Strictness