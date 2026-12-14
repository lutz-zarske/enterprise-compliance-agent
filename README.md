# Enterprise Compliance Agent

[![CI](https://github.com/lutz-zarske/enterprise-compliance-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/lutz-zarske/enterprise-compliance-agent/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.116-009688?logo=fastapi&logoColor=white)
![Next.js 15](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)
![Tests: 545 pytest](https://img.shields.io/badge/pytest-545_Tests-0A9EDC?logo=pytest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Revisionssichere Vorprüfung von Rechnungen und Verträgen** nach § 14 UStG,
E-Rechnung (EN 16931), EU AI Act und DSGVO. Die App liest einen Beleg, prüft
Pflichtangaben und Rechenwerte, erkennt personenbezogene Daten und KI-Risiken
und vergibt einen nachvollziehbaren Score von 0 bis 100. Den Score berechnet ein
festes Regelwerk, nicht die KI. Jedes Ergebnis landet in einem hash-verketteten
Prüfprotokoll, in dem nachträgliche Änderungen auffallen; freigeben und
versiegeln kann nur eine Prüfperson. Läuft ohne GPU
und ohne API-Key – ein KI-Modell (lokal oder in der Cloud) ergänzt die Prüfung,
ist aber keine Voraussetzung.

> **Prüfumfang:** Prüft Pflichtangaben nach § 14 UStG und Rechenwerte, bei
> E-Rechnungen zusätzlich Profil, XRechnung-Version und ausgewählte
> Geschäftsregeln. Eine vollständige Schematron-Validierung nach EN 16931 bzw.
> XRechnung ersetzt das nicht (dafür z. B. den KoSIT-Validator nutzen).
> Technische Vorprüfung – keine Rechts- oder Steuerberatung.

> **English summary:** Audit-proof pre-screening of invoices and contracts
> under German VAT law (§ 14 UStG), EU e-invoicing (EN 16931), the EU AI Act
> and the GDPR. A deterministic rule engine computes the compliance score,
> every result lands in a SHA-256 hash chain with Ed25519-signed reviewer
> events, and a fail-safe AI cascade (local Ollama or cloud LLMs behind a
> pseudonymizing privacy gateway) ends in a clearly labelled rule-based audit.
> Checks mandatory invoice details and arithmetic; it does not replace full
> EN 16931 / XRechnung Schematron validation (use e.g. the KoSIT validator).
> FastAPI · Next.js 15 · 545 offline tests · runs without GPU or API key.
> UI & reports in DE / EN / ES · technical documentation in German.

![Rundgang in 30 Sekunden: Musterdaten laden, Rechnung mit Steuerfalle mit Score 45 und Tooltip zur Revisionssperre, ZUGFeRD-Rechnung mit Score 100 und XML-Datensatz, Prüfprotokoll mit intakter Hash-Kette, Export-Dialog mit Prüfbefehl](docs/screenshots/demo.gif)

*Rundgang in 30 Sekunden mit Musterdaten (ohne KI-Kontingent): Rechnung mit
Steuerfalle (Score 45, Revisionssperre mit Erklärung) → hybride ZUGFeRD-Rechnung
(Score 100, XML-Datensatz) → Protokoll mit intakter Hash-Kette → Export-Dialog
mit Prüfbefehl.*

**Inhalt:** [Schnellstart](#schnellstart) · [Was geprüft wird](#was-geprüft-wird) ·
[Oberfläche](#oberfläche) · [Architektur](#architektur) ·
[Abgrenzung](#abgrenzung-und-architektur-scope) · [Dokumentation](#dokumentation) ·
[Changelog](CHANGELOG.md)

---

## Schnellstart

Voraussetzung: **Docker** – oder **Python 3.11+** und **Node.js 20+**.

```bash
git clone https://github.com/lutz-zarske/enterprise-compliance-agent.git
cd enterprise-compliance-agent
```

**Windows:** `Start_Compliance_Agent.bat` doppelklicken. Beim ersten Start
richtet der Starter alles selbst ein und öffnet den Browser, sobald die App
bereit ist. Beenden mit `Stop_Compliance_Agent.bat`.

**Docker (alle Systeme):**

```bash
docker compose up --build
```

**macOS / Linux** (zwei Terminals):

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env
uvicorn app.main:app --host 127.0.0.1 --port 8001
```

```bash
cd frontend && npm ci
npm run build && npm run start
```

**Danach:** <http://127.0.0.1:3001> öffnen. Eigene PDFs und E-Rechnungen links
hochladen – oder zum schnellen Kennenlernen oben rechts **Musterdaten** wählen:
vier frei erfundene Beispielbelege, in Sekunden geprüft und ohne Kosten.
E-Rechnungen (XML) prüft die App ganz ohne KI. Bei PDF-Rechnungen liest ein
KI-Modell die Felder; dafür unter **Einstellungen › KI-Einrichtung** einen
Cloud-Key hinterlegen oder ein lokales Modell einrichten
([Ollama](docs/BETRIEB.md#lokales-modell-ollama)). Ohne Modell prüft das
Regelwerk allein und kennzeichnet das Ergebnis.

> **Im Netzwerk betreiben:** `API_KEY` setzen – dann verlangt jeder Endpunkt
> außer `/health` den Header `X-API-Key`. Alle Einstellungen und Hinweise zum
> Betrieb: [`docs/BETRIEB.md`](docs/BETRIEB.md).

---

## Was geprüft wird

| Problem in der Praxis | Lösung im Agent |
|---|---|
| Fehlende Pflichtangaben kosten den Vorsteuerabzug (§ 15 UStG) | Alle Angaben nach § 14 Abs. 4 UStG einzeln geprüft, Abzug mit Rechtsfolge je Mangel, Korrekturanforderung an den Lieferanten per Klick |
| Hybride E-Rechnungen: PDF und XML weichen ab | XML-Datensatz ist maßgeblich (BMF 15.10.2024, Rz. 36) – deterministisch geparst, Abgleich mit dem Bildteil, ohne Sprachmodell |
| KI-Beschaffung kann Hochrisiko-Pflichten auslösen (Anhang III) | Einstufung nach Art. 5/6/50 mit automatischer Anhang-III-Eskalation; begründete Übersteuerung durch die Prüfperson (Art. 14) |
| Cloud-KI und personenbezogene Daten | Pseudonymisierung im Backend vor jedem Cloud-Aufruf; das Mapping verlässt den Server nie |
| Prüfungen müssen auch Jahre später nachvollziehbar sein (GoBD) | Hash-verkettetes Prüfprotokoll mit Ed25519-signierten Prüfer-Einträgen und Prüfdatenpaket (ZIP) mit offline prüfbarem, signiertem Manifest |
| KI-Anbieter sind überlastet oder offline | Wiederholung mit Backoff, Ausweichmodell, Ausweich-Schlüssel, lokales Modell – zuletzt das Regelwerk, gekennzeichnet in UI und Ledger |

**So entsteht der Score:** Er wird aus festen, versionierten Regeln berechnet
(Regelwerk 2026.7); das Sprachmodell liefert nur Eingaben wie die gelesenen
Rechnungsfelder. Ab 85 Punkten grün, 60–84 gelb, unter 60 rot (Revisionssperre).
Grün gibt es nur ohne Mangel – eine fehlende Pflichtangabe sperrt die Freigabe
auch bei hohem Score. Alle Abzüge mit Rechtsfolge:
[Compliance-Scorecard](docs/FUNKTIONEN.md#compliance-scorecard-0100).

**Rechtsgrundlagen:** § 14 UStG und § 33 UStDV · EN 16931 und BMF-Schreiben
vom 15.10.2024 (E-Rechnung) · VO (EU) 2024/1689 (EU AI Act) mit VO (EU)
2026/1744 · DSGVO · GoBD und § 147 AO. Umsetzung je Norm:
[Rechtsnormen im Überblick](docs/FUNKTIONEN.md#rechtsnormen-im-überblick) ·
Fundstellen: [`docs/RECHTSQUELLEN.md`](docs/RECHTSQUELLEN.md).

---

## Oberfläche

Drei Ansichten in der Kopfzeile – **Prüfung**, **Copilot** und **Protokoll**;
alle bleiben geöffnet, ein Wechsel bricht weder eine Prüfung noch ein Gespräch
ab. Oberfläche und Berichte gibt es auf Deutsch, Englisch und Spanisch.

| Copilot | Protokoll |
|---|---|
| ![Copilot mit Antwort, Zeilenverweisen und hervorgehobener Belegzeile](docs/screenshots/copilot.png) | ![Prüfprotokoll mit Hash-Kette, Ed25519-Status, Kopf-Hash, Schlüssel-Fingerabdruck und Regelwerk](docs/screenshots/protokoll.png) |
| **Laufende Prüfung mit Job-Monitor** | **Einstellungen: Ausweich-Kaskade** |
| ![Job-Monitor in der Kopfzeile, Phasen, Restzeit und Hinweis auf automatischen Neuversuch](docs/screenshots/job-monitor.png) | ![Zweispaltige Einstellungen mit effektiver Kaskade, Ausweich-Schlüsseln und Cloud-Tageslimit](docs/screenshots/einstellungen-kaskade.png) |

**Prüfzertifikat** als A4-PDF: Ergebnis, Kurzbefund je Bereich und Siegel der
Prüfperson auf Seite 1, ab Seite 2 alle Prüfpunkte und der Prüfpfad.

![Prüfzertifikat als PDF: Score 100 von 100, Freigabeempfehlung, Kurzbefunde zu § 14 UStG, Rechenprüfung, EU AI Act und DSGVO, Siegel der Prüfperson](docs/screenshots/pruefzertifikat.png)

Bedienung im Detail, Tastaturkürzel und Exporte:
[Oberfläche im Detail](docs/FUNKTIONEN.md#oberfläche-im-detail).

---

## Architektur

```mermaid
flowchart TB
    U[Upload PDF / XML<br/>einzeln oder Batch] --> J[Job-Warteschlange<br/>Fortschritt · Abbruch]
    J --> P1[Text-Layer & XML-Vorrang]
    P1 -- E-Rechnung --> X[EN-16931-Parser<br/>ohne KI]
    P1 --> V[PII-Scanner &<br/>Privacy Vault]
    V --> K{KI-Kaskade}
    K -. alle Stufen ausgefallen .-> H[Regelwerk-Audit<br/>gekennzeichnet]
    K --> P4[§ 14 UStG · EU AI Act<br/>Scorecard]
    X --> P4
    H --> P4
    P4 --> S[Prüfperson<br/>Siegel · Übersteuerung]
    P4 --> L[(Hash-Kette<br/>SHA-256 · Ed25519)]
    S --> L
    L --> ZIP[Prüfdatenpaket<br/>ZIP + signiertes Manifest]
```

| Ebene | Technik |
|---|---|
| **Backend** | Python 3.12 · FastAPI · Pydantic v2 · SQLAlchemy 2.0 Core · httpx · pdfplumber/pypdfium2 · defusedxml · ReportLab · cryptography (Fernet, Ed25519) |
| **Frontend** | Next.js 15 · React 19 · Tailwind CSS 4 · TypeScript (strict) · Schriften lokal über `@fontsource` |
| **Inferenz** | Ollama (`qwen2.5:14b-instruct`, auf Geräten ohne GPU z. B. `7b`/`3b`) · Google Gemini · Anthropic Claude · OpenAI – reines HTTP, kein SDK, kein Agenten-Framework |
| **Persistenz** | SQLite (Default) · PostgreSQL über `DATABASE_URL` |
| **Qualität** | 545 pytest-Tests ohne LLM und ohne Netz · ESLint · `next build` · CI für Backend, Frontend und Docker |
| **Betrieb** | Ein-Klick-Starter für Windows · Docker Compose · Non-Root-Container mit Healthchecks · JSON-Logs mit `request_id` |

Pipeline, KI-Kaskade, Jobs und Prüfprotokoll im Detail:
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Abgrenzung und Architektur-Scope

Das System liefert eine **technische Vorprüfung** zur Entscheidungsunterstützung
nach Art. 14 EU AI Act – keine Rechts- oder Steuerberatung. Maßgeblich bleibt
die Freigabe durch die Prüfperson.

* **Nur Belege mit Text-Layer:** PDFs werden über ihren eingebetteten Text bzw.
  das XML gelesen; reine Bild-Scans ohne Text-Layer werden mit Hinweis
  abgewiesen. Keine vollständige Schematron-Validierung (siehe Prüfumfang oben).
* **Regelbasierte Pseudonymisierung:** Privacy Vault und DLP-Gateway arbeiten
  mit Mustern, Kontextankern und Prüfsummen, ohne Erkennungsmodell (NER); Namen
  ohne Anrede oder Rolle können unerkannt bleiben. Das Regelwerk-Audit als
  letzte Kaskadenstufe stuft konservativ ein und ist in UI und Protokoll
  gekennzeichnet.
* **Systemsignatur statt persönlicher Signatur:** Ed25519-Signaturen und das
  Prüfdatenpaket sichern die technische Unveränderbarkeit; für eine
  personenbezogene Identitätsbindung im Produktivbetrieb gehören OIDC/SSO bzw.
  ein qualifiziertes Siegel nach eIDAS davor. Die VIES-Abfrage ist eine
  Momentaufnahme; die qualifizierte Bestätigung nach § 18e UStG erteilt das BZSt.
* **Ein Prozess:** Warteschlange, Fortschritt und Rate-Limit leben im
  Prozessspeicher; für mehrere Worker lassen sie sich hinter derselben Job-API
  in Redis oder Celery auslagern.

---

## Dokumentation

| Für | Dokument |
|---|---|
| **Fachprüfung** (Steuern, E-Rechnung, AI Act, Datenschutz) | [Funktionen und Prüfregeln](docs/FUNKTIONEN.md) · [Prüfmatrix typischer Rechnungen](docs/PRUEFMATRIX.md) · [Rechtsquellen](docs/RECHTSQUELLEN.md) · [Rechtliche Analyse 2026](docs/RECHTLICHE_ANALYSE_2026.md) |
| **Betrieb und Entwicklung** | [Installation, Konfiguration, API, Tests](docs/BETRIEB.md) · [Architektur](docs/ARCHITECTURE.md) · [Changelog](CHANGELOG.md) · [Sicherheit](SECURITY.md) |

## Lizenz

[MIT](LICENSE) © 2026 Lutz Zarske · Testbelege Dritter in `tests/fixtures/official`
unter Apache 2.0 ([NOTICE](tests/fixtures/NOTICE)) · Änderungen je Version im
[Changelog](CHANGELOG.md) · Sicherheitslücken bitte vertraulich melden
([SECURITY.md](SECURITY.md)).
