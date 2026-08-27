# Server betreiben

## Das Abbild

Das Abbild baut die GitHub-Action `.github/workflows/docker.yml` bei jedem
Versions-Tag und legt es in der GitHub-Registry ab — für `linux/amd64` und
`linux/arm64`, damit es auch auf einem Raspberry Pi läuft. `:latest` bekommen nur
stabile Versionen, nie eine Beta.

```bash
docker pull ghcr.io/joe2824/timetracker-server:latest
```

**Wöchentlich neu gebaut.** Jeden Montag läuft derselbe Bau noch einmal — mit
demselben Quelltext, aber frisch gezogenem `node:22-alpine`. Lücken im Unterbau
werden dort geflickt, und wer `:latest` zieht, bekommt den Flicken, ohne dass
dafür eine neue Version herausgegeben werden muss. Gebaut wird dabei immer der
neueste **stabile Tag**, nie `main`: ein Sicherheitsflicken darf nicht nebenbei
unveröffentlichten Quelltext ausliefern. Ändert sich das Grundabbild nicht,
fällt der Lauf auf denselben Digest zurück und kostet nichts.

Von Hand geht dasselbe über *Actions → Docker → Run workflow*; ohne Eingabe
nimmt der Lauf den neuesten stabilen Tag, mit Eingabe (z. B. `v0.8.1`) genau
diesen.

**Signiert und nachprüfbar.** Jedes Abbild trägt eine Stückliste (SBOM) und
seine Herkunft bei sich und ist mit cosign schlüssellos signiert:

```bash
cosign verify ghcr.io/joe2824/timetracker-server:latest \
  --certificate-identity-regexp '^https://github.com/joe2824/TimeTracker/\.github/workflows/docker\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com

gh attestation verify oci://ghcr.io/joe2824/timetracker-server:latest --repo joe2824/TimeTracker
```

Selbst bauen und starten geht weiterhin mit der `docker-compose.yml` im Wurzelverzeichnis:
`.env` anlegen (Vorlage: `server/.env.example`), dann `docker compose up -d --build`.
Den ersten Verwalter ernennt man danach im Container:

```bash
docker compose exec timetracker node admin.mjs liste
docker compose exec timetracker node admin.mjs ernenne "<Name oder Kennung>"
```

## Einen Server voreinstellen

`DEFAULT_SERVER` trägt beim Bauen eine Serveradresse fest in die Anwendung ein.
Wer sie startet, muss dann nichts mehr eintippen — und findet unter der Adresse einen
kleinen Link, um doch einen eigenen Server zu nehmen.

```bash
DEFAULT_SERVER=https://tracker.example.de npm run tauri build
```

Im Entwicklungsmodus (`npm run tauri dev`, `npm run dev`) steht ohne Zutun
`http://localhost:3000` drin — der Server aus der `docker-compose.yml`.

In der GitHub-Action kommt der Wert aus der Repository-Variable `DEFAULT_SERVER`
(Settings → Secrets and variables → Actions → Variables). Kein Secret: die Adresse
steht ohnehin in jedem Build. Ist sie nicht gesetzt, fragt die Anwendung wie bisher.
