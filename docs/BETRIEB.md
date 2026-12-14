# Installation, Betrieb und Entwicklung

Alles für Installation, Konfiguration, Schnittstellen und Weiterentwicklung.
Kurzfassung und Schnellstart: [`README.md`](../README.md) · Fachliche Regeln:
[`FUNKTIONEN.md`](FUNKTIONEN.md) · Technik: [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Installation

### Windows (Ein-Klick-Starter)

`Start_Compliance_Agent.bat` doppelklicken, beenden mit `Stop_Compliance_Agent.bat`.
Voraussetzung: Python 3.11+ und Node.js 20+. Der Starter

* legt bei Bedarf die Python-Umgebung an (prüft Python 3.11+ und erkennt den
  Windows-Store-Platzhalter `python.exe`),
* installiert Laufzeit- und Testpakete aus `requirements-dev.txt`,
* hält Python- und npm-Abhängigkeiten sowie einen gecachten
  Next.js-Production-Build (`.run/frontend-build.sha256`) über Datei-Hashes aktuell,
* startet Backend (`:8001`) und Frontend (`:3001`) parallel und öffnet den
  Browser, sobald beide antworten (`-NoBrowser` unterdrückt das).

Eine Kopie der `.bat`-Dateien außerhalb des Projekts (etwa auf dem Desktop)
findet das Projekt über die Umgebungsvariable `ECA_HOME`.

### Manuell (macOS / Linux)

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env
uvicorn app.main:app --host 127.0.0.1 --port 8001   # API + Swagger: http://127.0.0.1:8001/docs
```

```bash
cd frontend
npm ci
npm run build && npm run start                     # http://127.0.0.1:3001
```

* **Produktionsmodus statt Entwicklungsserver:** Für Vorführungen und den
  Dauerbetrieb `npm run build && npm run start` (oder Docker) nutzen. Der
  Entwicklungsserver `npm run dev` übersetzt jede Seite erst beim ersten Aufruf
  und ist nur für die Arbeit am Code gedacht.
* **`127.0.0.1` statt `localhost`:** Windows löst `localhost` bevorzugt nach
  `::1` (IPv6) auf, was je Anfrage rund zwei Sekunden kosten kann; das Backend
  normalisiert `OLLAMA_BASE_URL` deshalb automatisch.

### Lokales Modell (Ollama)

Optional – Musterdaten, E-Rechnungs-Parser und Regelwerk laufen auch ohne KI.
Standard ist `ollama pull qwen2.5:14b-instruct` (ab 16 GB RAM
bzw. dedizierter GPU). Für normale Laptops ohne dedizierte Grafikkarte empfiehlt
sich ein leichteres Modell wie `ollama pull qwen2.5:7b-instruct` oder
`qwen2.5:3b` (unter **Einstellungen › KI-Einrichtung** wählbar). Läuft Ollama nicht,
bietet die Oberfläche einen **„Lokale KI starten“**-Knopf an.

## Docker

Start mit `docker compose up --build`; mit lokalem Ollama-Container
`docker compose --profile full up --build`. Beenden mit `docker compose down`.

| Dienst | Port | Details |
|---|---|---|
| `api` | 8001 → 8000 | Python 3.12-slim, UID 10001, Healthcheck auf `/health`, Volume `app-data` |
| `frontend` | 3001 | Next.js Standalone auf node:22-alpine, UID 10001, startet erst bei gesunder API |
| `ollama` | 11434 | nur mit `--profile full` (Flash Attention, 8-Bit-KV-Cache); danach `docker compose exec ollama ollama pull qwen2.5:14b-instruct` (oder `qwen2.5:7b-instruct` auf Geräten ohne GPU) |

`PUBLIC_API_URL` legt fest, unter welcher Adresse der **Browser** die API
erreicht (zur Build-Zeit eingebettet, Default `http://127.0.0.1:8001`; für den
Zugriff von anderen Rechnern die Server-Adresse setzen und `CORS_ORIGINS`
entsprechend erweitern). Ist die eingebettete Adresse nicht erreichbar,
probiert das Frontend zusätzlich den eigenen Host, `127.0.0.1` und `localhost`.
Im Container lässt sich Ollama nicht aus der Oberfläche starten; das übernimmt
der `ollama`-Dienst.

## Konfiguration


Vollständig mit Erläuterungen in [`.env.example`](../.env.example).

| Variable | Default | Zweck |
|---|---|---|
| `API_KEY` | leer | Aktiviert die `X-API-Key`-Prüfung |
| `DATABASE_URL` | `sqlite:///data/agent.db` | PostgreSQL: `postgresql+psycopg://…` |
| `INFERENCE_MODE` | `local` | `local` · `gemini` · `anthropic` · `openai` (zur Laufzeit änderbar) |
| `OLLAMA_BASE_URL` | `http://127.0.0.1:11434` | `localhost` wird intern auf `127.0.0.1` normalisiert |
| `OLLAMA_MODEL` · `OLLAMA_NUM_CTX` | `qwen2.5:14b-instruct` · `32768` | Lokales Modell und Kontextfenster |
| `GEMINI_MODEL` · `ANTHROPIC_MODEL` · `OPENAI_MODEL` | `gemini-3.8-flash` · `claude-sonnet-5` · `gpt-4o` | Startwerte (Stand 11/2026 aktiv; OpenAI schaltet GPT-4o am 14.01.2027 ab); die Live-Modell-Liste schlägt neuere vor |
| `GEMINI_/ANTHROPIC_/OPENAI_API_KEY` | leer | Startwerte für Cloud-Anbieter |
| `LLM_RETRY_DELAYS` · `CLOUD_TIMEOUT_SECONDS` | `2,5` · `45` | Wiederholungen je Stufe und Timeout pro Cloud-Anfrage (Sekunden) |
| `HEURISTIC_FALLBACK` | `true` | Regelwerk schließt ab, wenn alle KI-Stufen ausfallen |
| `CLOUD_DAILY_TOKEN_LIMIT` | `-1` | Tagesbudget für Cloud-Tokens (`-1` = ohne Limit); Voreinstellung und Obergrenze für den Wert aus den Einstellungen |
| `ANALYSIS_WORKERS` | `1` | Gleichzeitige Analysen |
| `LOCAL_AI_CONTROL_LOCAL_ONLY` | `true` | Ollama-Start/-Stopp nur von localhost |
| `PII_STRICTNESS` | `standard` | `strict` · `standard` · `audit_only` |
| `SETTINGS_ENCRYPTION_KEY` | leer | Fernet-Schlüssel für gespeicherte Provider-Keys |
| `CORS_ORIGINS` | `http://127.0.0.1:3001,http://localhost:3001` | Zulässige Browser-Origins (Loopback-Standard; produktiv anpassen) |
| `DLP_TERMS` | leer | Sperrbegriffe für `/api/v1/redact` |
| `RATE_LIMIT_*` | siehe `.env.example` | Token-Bucket je Client-IP; `0` = unbegrenzt |
| `RELEASE_UPDATE_LOCAL_ONLY` | `true` | Updates nur von localhost einspielen |

## API-Referenz


Vollständig und interaktiv unter `/docs` (Swagger).

| Methode | Pfad | Zweck |
|---|---|---|
| `GET` | `/health` | DB, Ollama (inkl. Modellvorschlag), aktive Kaskade |
| `POST` | `/documents/upload` · `/documents/upload-batch` | Upload (PDF oder XML) mit Validierung; Batch ohne Abbruch bei Einzelfehlern |
| `POST` | `/documents/{id}/extract` | Prüfung als Hintergrund-Job (HTTP 202 mit `job_id`); `?wait=true` für Skripte |
| `POST` | `/api/v1/jobs` | Mehrere Belege einreihen (Batch) |
| `GET` | `/api/v1/jobs` · `/api/v1/jobs/{id}` | Warteschlange · Zustand (Phase, Fortschritt, Restzeit, Ergebnis) |
| `POST` | `/api/v1/jobs/{id}/cancel` | Abbrechen; der Beleg behält sein vorheriges Ergebnis |
| `GET` | `/documents` · `/documents/{id}` | Liste · Detail inkl. geschwärzter Textansicht |
| `PUT` | `/documents/{id}/pin` · `/documents/{id}/archive` | Anpinnen · Archivieren (nur ausblenden, signiert) |
| `POST` | `/documents/{id}/sign-off` | Prüfer-Siegel (Art. 14), Ed25519-signiert |
| `POST` | `/api/documents/{id}/override` | Übersteuerung der KI-Einstufung (Art. 14 Abs. 4 lit. d), Score neu |
| `GET` | `/documents/{id}/report?format=pdf\|html\|markdown\|json&lang=de\|en\|es` | Prüfzertifikat (A4-PDF, HTML, Markdown, JSON) |
| `GET` | `/api/documents/{id}/export/gobd?lang=de\|en\|es` · `…/export/procedural-doc?format=pdf\|docx\|html\|markdown&lang=de\|en\|es` | Prüfdatenpaket (ZIP) · Verfahrensdokumentation |
| `POST` | `/documents/{id}/copilot` | Frage zum Beleg (`thinking`, `progress_id`) |
| `GET` · `POST` | `/api/v1/copilot/progress/{id}` · `/api/v1/copilot/cancel/{id}` | Live-Arbeitsschritte bzw. Abbruch einer laufenden Copilot-Anfrage |
| `GET` · `POST` | `/api/v1/ai/local` · `/api/v1/ai/start-ollama` · `/api/v1/ai/stop-local` | Lokale KI erkennen, starten, stoppen (nur localhost) |
| `POST` | `/api/vat/verify` | USt-IdNr. live bei VIES prüfen |
| `GET` | `/api/audit/trail` · `/api/audit/verify` · `/api/audit/head` · `/api/audit/signing-key` | Ledger lesen, prüfen, verankern; öffentlicher Schlüssel |
| `GET` · `POST` | `/api/settings` · `/api/settings/models` · `/api/settings/test-connection` | Laufzeit-Einstellungen inkl. Kaskade (Keys maskiert), Live-Modell-Liste, Verbindungstest |
| `GET` · `POST` | `/api/system/release` · `/api/system/release/apply` | Release prüfen und kontrolliert einspielen |
| `POST` | `/api/v1/redact` | DLP-Gateway |
| `GET` · `POST` | `/api/dashboard/kpis` · `/api/demo/seed` | Kennzahlen · Musterdaten |

```bash
API=http://127.0.0.1:8001

curl -s -X POST $API/api/demo/seed | jq '.items[] | {filename, compliance_score}'

ID=$(curl -s -X POST $API/documents/upload -F "file=@rechnung.pdf;type=application/pdf" | jq -r .id)
JOB=$(curl -s -X POST $API/documents/$ID/extract | jq -r .job_id)        # sofort HTTP 202
curl -s $API/api/v1/jobs/$JOB | jq '{status, phase_label, progress, eta_seconds}'
curl -s -X POST "$API/documents/$ID/extract?wait=true" | jq '.scorecard | {score, release_recommendation}'

# Kaskade: Gemini primär, Ausweichmodell, zweiter Key, zuletzt lokal
curl -s -X POST $API/api/settings -H "Content-Type: application/json" -d '{
  "inference_mode": "gemini", "api_keys": {"gemini": "<KEY_1>"},
  "ausweich_modelle": {"gemini": "gemini-3.5-flash-lite"},
  "ausweich_schluessel": [{"id": "g2", "provider": "gemini", "api_key": "<KEY_2>"}],
  "fallbacks": ["local"]}' | jq .chain

# Prüfdatenpaket herunterladen und offline prüfen
curl -s $API/api/documents/$ID/export/gobd -o paket.zip
python scripts/verify_pruefpaket.py paket.zip --fingerprint "$(curl -s $API/api/audit/signing-key | jq -r .fingerprint)"

# DLP-Gateway für eine andere Anwendung
curl -s -X POST $API/api/v1/redact -H "Content-Type: application/json" \
     -d '{"text":"Siehe pricing_algorithm.py, threshold=0.73","extra_terms":["Projekt Nordlicht"]}' | jq '{redacted_text, counts}'
```

Ist `API_KEY` gesetzt, verlangen alle Endpunkte außer `/health` den Header
`X-API-Key` – **produktiv immer setzen**. Fehlerformat einheitlich:
`{"error": {"code", "message", "hint"}}`.

## Tests


```bash
python -m pytest -q                         # 545 Tests, kein LLM, kein API-Key, kein Netz
cd frontend && npx tsc --noEmit && npm run lint && npm run build
docker compose config --quiet
```

545 Tests (Stand v2.8.6) laufen in rund zwei Minuten. Ollama, die Cloud-Anbieter und VIES werden auf HTTP-Ebene über
`httpx.MockTransport` nachgestellt; Payload-Aufbau, JSON-Reparatur, Vault,
Kaskade, Fehlerabbildung und Validierung laufen real. Eine lokale `.env` (etwa
mit Cloud-Keys) wird in Tests ignoriert.

| Bereich | Schwerpunkte |
|---|---|
| API und Workflow | Kernendpunkte, Fehlerformat, Auth, Scorecard, Zertifikat (inkl. XSS-Escaping), Siegel, Batch, Musterdaten, KPIs |
| Prüfmatrix | Typische Rechnungen als Text-PDF (mit gefüllten und leeren KI-Beträgen) und als E-Rechnung: Hotel und Bewirtung 7 % + 19 %, Mischsatz mit Porto, Kleinbetrag, Kleinunternehmer, Reverse Charge, ig. Lieferung, Skonto, Rechnungskorrektur, Abschlags- und Schlussrechnung, echter Summen- und Steuerfehler – Erwartungen in [`docs/PRUEFMATRIX.md`](PRUEFMATRIX.md) |
| Praxistest | `python scripts/praxiskorpus.py <ordner>` prüft 368 öffentliche Testbelege (Mustangproject, KoSIT, EU-Kommission) ohne Sprachmodell – Ergebnis in [`docs/PRUEFMATRIX.md`](PRUEFMATRIX.md#praxistest-mit-öffentlichen-testbelegen) |
| KI-Kaskade und Jobs | Neuversuch je HTTP-Status, Ausweichmodell, mehrere Keys eines Anbieters durch den Vault, kein Wechsel bei 401, Regelwerk-Fallback mit Ledger-Kennzeichnung, Tagesbudget, `localhost`-Normalisierung, Fortschritt, Batch und Abbruch |
| E-Rechnung | CII/UBL-Mapping, Profile, XXE/DTD-Abwehr, Geschäftsregeln, Leitweg-ID, Leistungszeitraum (BT-72, BG-14, BG-26), PDF-Anhang, Diskrepanzen, ZIP-Paket inkl. Manipulationsnachweis; offizielle Testbelege der KoSIT und des Mustangproject (Herkunft und Lizenz in [`tests/fixtures/NOTICE`](../tests/fixtures/NOTICE)) |
| Prüfprotokoll | Verkettung, Trigger, Manipulations- und Löschnachweis, Ed25519, Übersteuerung, Verfahrensdokumentation |
| Datenschutz | Vault, Provider-Payloads ohne Klartext-PII, verschlüsselte Keys, Regex-Scan, DLP-Gateway |
| Betrieb | JSON-Logs, PII-Filter im Log, Request-ID, Rate-Limit, VIES-Ausfälle, Release-Assistent |

## Entwicklung


| Aufgabe | Befehl |
|---|---|
| Backend mit Neuladen | `uvicorn app.main:app --host 127.0.0.1 --port 8001 --reload` |
| Frontend (Entwicklung) | `cd frontend && npm run dev` (Port 3001) |
| Frontend (Demo, Produktion) | `cd frontend && npm run build && npm run start` |
| Typprüfung | `cd frontend && npx tsc --noEmit` |
| Prüfpaket offline prüfen | `python scripts/verify_pruefpaket.py <paket.zip> --fingerprint <fp>` |

* **Windows-Starter:** `Start_Compliance_Agent.ps1` und
  `Stop_Compliance_Agent.ps1` müssen **UTF-8 mit BOM und CRLF** bleiben –
  Windows PowerShell 5.1 liest Dateien ohne BOM als ANSI und zeigt Umlaute
  falsch an. `.gitattributes` erzwingt CRLF für `*.ps1`, `*.bat` und `*.cmd`;
  Editoren dürfen das BOM beim Speichern nicht entfernen.
* **Regeln für Änderungen** (Recht, Ledger, Kaskade, Oberfläche):
  [`ARCHITECTURE.md`](ARCHITECTURE.md#verbindliche-regeln-für-änderungen).
* Die CI (`.github/workflows/ci.yml`) führt `pytest`, `npm run lint`,
  `npm run build` sowie `docker compose config` und `docker compose build` aus.

## Projektstruktur


```
app/
  main.py              FastAPI: Routen, Auth, Fehlerformat, Request-Tracing
  jobs.py              Hintergrund-Jobs: Warteschlange, Phasen, Restzeit, Abbruch
  services.py          Pipeline (4 Phasen), Siegel, Übersteuerung, Copilot, Musterdaten
  inference.py         KI-Kaskade mit Retries, Ausweichmodell, Ausweich-Schlüsseln
  heuristics.py        Regelwerk-Fallback (Extraktion, AI Act, Copilot)
  llm.py · providers.py  Ollama- und Cloud-Transport (httpx), JSON-Vertrag, Reparatur
  privacy_vault.py     Pseudonymisierung / Re-Identifizierung, flüchtiges Mapping
  runtime_settings.py  Laufzeit-Einstellungen, Fernet-verschlüsselte Keys, effektive Kaskade
  model_catalog.py     Live-Modell-Listen der Anbieter, Upgrade-Vorschlag
  ai_budget.py         Optionales Cloud-Tagesbudget
  local_ai.py          Ollama / LM Studio erkennen, Ollama starten und stoppen
  scoring.py           Deterministische Scorecard (Regelwerk 2026.7)
  audit_ledger.py      Append-only-Ledger mit Hash-Kette und Signaturen
  extractors/          EN-16931-Parser (CII/UBL), PDF-Anhänge, Leitweg-ID
  gobd_export.py · procedural_doc.py · docx_export.py · pdf_export.py · reporting.py · print_layout.py · retention.py · signing.py
  redact.py            DLP-Gateway
  release.py           Release-Assistent
frontend/src/
  app/                 page.tsx (Ansichten, Jobs), layout.tsx, error.tsx, globals.css
  components/          Header, JobMonitor, Notifications, CopilotView, ProtocolView,
                       DocumentInspector, SettingsModal, Select, ui …
  lib/                 api.ts, i18n.tsx, format.ts, hints.ts (Tooltip-Texte), useJobs.ts, popover.ts,
                       markdown.tsx, evidence.ts, correction.ts
docs/                  ARCHITECTURE.md, PRUEFMATRIX.md, RECHTSQUELLEN.md, RECHTLICHE_ANALYSE_2026.md, screenshots/
scripts/               verify_pruefpaket.py (eigenständig, nur Stdlib + cryptography),
                       praxiskorpus.py (Praxistest mit öffentlichen Testbelegen), smoke_test_ollama.py
tests/                 pytest-Suite (HTTP-Mocks, keine Netzzugriffe)
```
