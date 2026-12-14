# Funktionen und Prüfregeln

Fachliche Details zum Prüfumfang: was die Oberfläche zeigt, welche Rechtsnormen
umgesetzt sind, wie der Score entsteht und wie Protokoll, Datenschutz und
KI-Kaskade arbeiten. Kurzfassung und Schnellstart: [`README.md`](../README.md) ·
Installation und Betrieb: [`BETRIEB.md`](BETRIEB.md) · Technik:
[`ARCHITECTURE.md`](ARCHITECTURE.md).

## Oberfläche im Detail

* **Prüfung:** KPI-Leiste, Belegliste (Suche, Filter, Batch-Prüfung,
  `J`/`K`), Scorecard mit vier Kacheln und Rechtsfolgen-Tooltips, Inspektor mit
  Fundstellen-Kopplung (Kriterium ↔ Belegzeile) im 4-Farben-Schema: Grün
  konform, Gelb Prüfhinweis, Rot Verstoß, Indigo PII.
* **Copilot:** Fragen zum Beleg mit Live-Arbeitsschritten und
  Laufzeit, Denkstufe (knapp/standard/gründlich), Markdown-Antworten mit
  klickbaren Zeilenverweisen `[Z. 4]`, Hinweise bei Neuversuch oder Wechsel
  auf ein Ausweichmodell. Prominent: die **Korrekturanforderung nach § 14 UStG**
  an den Lieferanten als editierbarer Entwurf, ohne Sprachmodell.
* **Protokoll:** vollständige Hash-Kette mit Filtern (alle, dieser
  Beleg, Systemereignisse), Kopf-Hash und Schlüssel-Fingerabdruck und das
  Regelwerk.
* **Export-Dialog:** Prüfzertifikat (PDF), GoBD-Prüfdatenpaket (ZIP) mit
  Prüfbefehl im ⓘ, Audit-JSON, Verfahrensdokumentation als Word-Datei zum
  Ergänzen, Compliance-Memo sowie Freigabe und Siegel.
* **Kopfzeile & Darstellung:** Job-Monitor nur während einer Prüfung, Hinweise nur bei
  Handlungsbedarf (z. B. „Lokale KI aus“ mit Start-Knopf, wenn lokal das
  Hauptmodell ist; für Ollama als reine Cloud-Reserve zeigt die Ausweich-Kaskade
  den Zustand), Offline-Hinweis, Modellname mit Zustand (Lokal, Cloud, Aus)
  und Statuspunkt; Dark, Light oder System sowie **DE / EN / ES**-Sprachschalter
  unter **Einstellungen › Darstellung** (inkl. `?lang=de|en|es` für
  Berichte, GoBD-Verfahrensdokumentation und Copilot).

| Taste | Wirkung |
|---|---|
| `J` / `K`, `↓` / `↑` | Nächstes / vorheriges Dokument |
| `1` – `5` | Inspektor-Reiter § 14 UStG · AI Act · PII · Kerndaten · XML (nur E-Rechnung) |
| `Strg` + `Enter` (macOS `⌘` + `Enter`) | Siegel-Dialog öffnen; im Dialog versiegeln |
| `?` | Übersicht der Tastaturkürzel |
| `Esc` | Dialog, Menü oder Tour schließen; laufende Copilot-Anfrage stoppen |

Kürzel greifen nie, solange ein Eingabefeld den Fokus hat oder ein Dialog offen
ist. Designprinzipien: ruhige, statische Flächen (Karten reagieren nicht auf den
Zeiger), semantische Farbtokens, WCAG-AA-Kontraste in beiden Themes, Inter mit
Tabellenziffern für alle Zahlen, JetBrains Mono nur für Hashes, XML und
Beleg-Rohtext. Ist das Backend nicht erreichbar, erscheint ein Hinweis mit
Handlungsanweisung – **es werden nie Ersatzdaten angezeigt.**

## Rechtsnormen im Überblick


| Rechtsgrundlage | Was das System prüft bzw. umsetzt | Stand |
|---|---|---|
| **EU AI Act** – VO (EU) 2024/1689 | Risikoklassen (Art. 5, Art. 6 Abs. 2 i. V. m. Anhang III, Art. 50), Anhang-III-Eskalation, Hinweis auf Art. 6 Abs. 3, Betreiberpflichten (Art. 26), Logging (Art. 12), menschliche Aufsicht (Art. 14) inkl. begründeter Übersteuerung (Art. 14 Abs. 4 lit. d) | Anhang-III-Pflichten ab **02.12.2027**, Anhang I ab 02.08.2028 nach **VO (EU) 2026/1744** (Digital Omnibus) |
| **§ 14 Abs. 4 UStG** | Pflichtangaben Nr. 1–8 einzeln, Kleinbetragsrechnung (§ 33 UStDV), Vorsteuerrisiko (§ 15 UStG) | gültig |
| **USt-IdNr.** – VIES, § 18e UStG | Live-Abfrage der USt-IdNr. des Ausstellers (BT-31) auf Klick; Momentaufnahme ohne Score-Einfluss. Die qualifizierte Bestätigung erteilt das BZSt | VIES-REST-Schnittstelle |
| **E-Rechnung** – § 14 Abs. 1 UStG, EN 16931 | XML aus ZUGFeRD/Factur-X-PDFs und reine XRechnung (CII/UBL); Profil aus BT-24; XRechnung-Version; Pflichtfelder, Leistungszeitraum (BT-72, BG-14, BG-26) und Geschäftsregeln (BR-CO-10/13/14/15, BR-DE-2, BR-DE-15, BR-DE-TMP-32) | Empfangspflicht seit 01.01.2025; Ausstellungspflicht 2027/2028 |
| **XML-Vorrang** – BMF-Schreiben vom 15.10.2024, Rz. 36 | Bei hybriden Rechnungen ist der XML-Teil maßgeblich; Abgleich von acht Kernwerten mit dem Bildteil | präzisiert durch BMF-Schreiben vom 15.10.2025 |
| **B2G** – § 5 Abs. 1 Nr. 1 ERechV, BR-DE-15 | Leitweg-ID bei öffentlichen Auftraggebern: Aufbau und Prüfziffer (ISO/IEC 7064, MOD 97-10) | KoSIT-Formatspezifikation 2.0.2 |
| **§ 12 / § 14c UStG** | Zulässige Steuersätze, Steuerberechnung, Hinweis auf EuGH C-378/21 | BMF-Schreiben vom 27.02.2024 |
| **DSGVO** – Art. 4 Nr. 5, 9, 25, 32 | Pseudonymisierung vor Cloud-Aufrufen, Art.-9/10-Erkennung, maskierte Speicherung, drei Schwärzungsstufen | – |
| **GoBD / § 147 AO, § 14b UStG** | Unveränderbares, hash-verkettetes Prüfprotokoll; Prüfdatenpaket je Beleg; Aufbewahrungsende je Rechnung | Rechnungen 8 Jahre (BEG IV, Finanzsektor 10); Verfahrensdokumentation 10 Jahre |
| **GoBD Rz. 151–155** | Verfahrensdokumentation in vier Teilen (Rz. 153) als Entwurf aus dem Systemzustand | BMF-Schreiben vom 28.11.2019 in der jeweils geltenden Fassung |

Quellen: [`docs/RECHTSQUELLEN.md`](RECHTSQUELLEN.md) ·
Einordnung: [`docs/RECHTLICHE_ANALYSE_2026.md`](RECHTLICHE_ANALYSE_2026.md).

## Funktionsumfang


| Bereich | Umsetzung |
|---|---|
| **Extraktion** | Zwei fokussierte Modellaufrufe (Extraktion, Compliance-Audit) mit striktem Pydantic-Vertrag und Reparaturrunde bei Schemaverletzung |
| **§ 14 Abs. 4 UStG** | Alle Pflichtangaben (Nr. 1–8) einzeln, doppelt belegt (Modell bzw. XML und Regex), inkl. Kleinbetragsrechnung nach § 33 UStDV |
| **E-Rechnung (EN 16931)** | ZUGFeRD-/Factur-X-Anhang und reine XRechnung (CII, UBL); Profil-Erkennung; Business Terms; Abgleich XML ↔ Bildteil; Leitweg-ID. **Deterministisch, ohne Sprachmodell** |
| **Finanzmathematik** | IBAN-Prüfziffer (ISO 13616, MOD-97-10), zulässiger Steuersatz, Netto + USt = Brutto, USt = Netto × Satz |
| **EU AI Act** | Risikostufe, automatische Eskalation bei belegter Anhang-III-Kategorie, Pflichtenliste; Übersteuerung durch die Prüfperson mit Begründung, Rechtsnorm und neu berechnetem Score |
| **DSGVO** | Modellbefund plus Regex-Zweitmeinung, Art.-9/10-Erkennung, Maskierungszwang vor dem Speichern, drei Schwärzungsstufen |
| **Compliance-Score** | Deterministisch 0–100, vier Kacheln, Deckelung bei Hochrisiko, Freigabeempfehlung, Ein-Satz-Risikoerklärung je Abzug |
| **KI-Kaskade** | Retries mit Backoff, Ausweichmodell, bis zu sechs Ausweich-Schlüssel (auch mehrere Keys eines Anbieters), Anbieter-Fallbacks, lokales Modell, Regelwerk; jeder Wechsel als `provider_failover` in der Hash-Kette |
| **Hintergrund-Jobs** | Sofortige Annahme, Warteschlange, vier Phasen, Fortschritt und geglättete Restzeit, Abbruch, Batch-Prüfung, Erkennung hängender Jobs |
| **Lokale KI** | Ollama und LM Studio erkennen; Ollama per Klick starten (Flash Attention, 8-Bit-KV-Cache) und stoppen – nur direkt am Server |
| **Compliance Copilot** | Dokumentbezogene Fragen mit Zeilen- und Normverweisen, Live-Arbeitsschritten und Denkstufe; Regelwerk-Antwort, wenn keine KI erreichbar ist; Korrekturanforderung an den Lieferanten |
| **Prüfprotokoll** | Append-only mit SHA-256-Hash-Kette für alle Einträge (auch `analysis` und `provider_failover`), DB-Trigger gegen UPDATE/DELETE, zusätzlich Ed25519-Signaturen für Prüfer- und Steuerungsereignisse (`sign_off`, `human_override`, `model_change`, `archive`/`unarchive`, `release_update`), Kettenprüfung per API |
| **Prüfzertifikat & Prüfdatenpaket** | Direktes A4-PDF (Ergebnis, Kennzahlen und Siegel auf Seite 1, laufende Seitenzahlen), A4-HTML-Druckansicht, Markdown-Memo, JSON; ZIP mit Original, XML, Ledger-Auszug, Zertifikat (PDF + HTML), Verfahrensdokumentation (PDF + HTML) und signiertem Manifest; Offline-Prüfung mit `scripts/verify_pruefpaket.py` |
| **Verfahrensdokumentation** | Entwurf nach GoBD Rz. 153 aus dem echten Systemzustand plus Anhang je Beleg; als Word-Datei (.docx) mit gelb markierten Platzhaltern zum Ergänzen oder direkt als A4-PDF |
| **DLP-Gateway** | `POST /api/v1/redact`: endgültige Schwärzung für andere Anwendungen vor jedem Cloud-LLM-Aufruf |
| **Release-Assistent** | Neue Version per `git fetch --tags` prüfen und per Klick installieren – mit automatischer Datenbanksicherung, Erhalt aller lokalen Daten und Ledger-Eintrag |
| **Musterdaten** | Vier Referenzbelege (gültig, Steuerfalle, KI-Recruiting nach Anhang III, ZUGFeRD an eine Kommune), sofort nutzbar ohne Modell. Alle Firmen, Personen, Adressen, Steuernummern und IBANs darin sind frei erfunden. |

## Ausfallsichere KI-Kaskade


Eine Dokumentprüfung bricht nie mit einem `503` ab. Jede Stufe wiederholt bei
HTTP 408, 429, 500, 502, 503, 504, Verbindungsfehler oder Zeitüberschreitung
zuerst selbst (Standard nach 2 s und 5 s), dann übernimmt die nächste:

| Stufe | Was passiert | Konfiguration |
|---|---|---|
| 1 | Hauptmodell des aktiven Anbieters | Einstellungen › KI-Einrichtung |
| 2 | Ausweichmodell desselben Anbieters (z. B. `gemini-3.5-flash-lite`) | „Ausweichmodell bei Überlast“ |
| 3 | Ausweich-Schlüssel der Reihe nach – auch ein zweiter Gemini-Key | Einstellungen › KI-Einrichtung › Ausweich-Kaskade, bis zu 6 |
| 4 | Anbieter-Fallbacks, z. B. lokales Ollama | „Lokal ausweichen“ |
| 5 | Deterministisches Regelwerk (§ 14 UStG, IBAN-Prüfsumme, Regex-PII, konservative AI-Act-Einstufung) | `HEURISTIC_FALLBACK=true` |

* Alle Cloud-Stufen laufen durch **denselben Privacy Vault**; jeder Wechsel
  steht als `provider_failover` unveränderbar in der SHA-256-Hash-Kette.
* **Abgelehnte Keys (401/403) und Schemafehler** lösen bewusst keinen Wechsel
  aus – eine Fehlkonfiguration bleibt sichtbar.
* Eine lokal eingestellte Prüfung geht nie automatisch in die Cloud.
* Ein Regelwerk-Audit ist überall gekennzeichnet („Regelbasiertes
  Referenz-Audit – KI nicht verfügbar“) und lässt sich mit erreichbarem
  Modell über „Neu prüfen“ wiederholen.
* Ein Cloud-Tageslimit (Einstellungen › KI-Einrichtung › Ausweich-Kaskade)
  begrenzt die Tokens je Tag; danach übernehmen lokale Stufen bzw. das
  Regelwerk. Setzt der Server `CLOUD_DAILY_TOKEN_LIMIT`, ist das die
  Obergrenze für den Wert aus der Oberfläche.
* Neuere Modelle zeigt die Live-Modell-Liste des Anbieters als Vorschlag;
  gewechselt wird nur per Klick, dokumentiert als `model_change`.

## Compliance-Scorecard (0–100)


Der Score entsteht **nicht im Sprachmodell**, sondern in `app/scoring.py` aus
festen, versionierten Regeln (Regelwerk 2026.7).

| Kachel | Regel | Abzug |
|---|---|---|
| **Formelle Gültigkeit** (§ 14 Abs. 4 UStG, EN 16931) | Steuernummer/USt-IdNr. fehlt (Nr. 2) | −20 |
| | jede weitere fehlende Pflichtangabe (Nr. 1, 3–8) | −10 |
| | Kleinbetragsrechnung ≤ 250 € brutto: reduzierter Katalog (§ 33 UStDV) | – |
| | Hybride Rechnung: Bildteil weicht vom maßgeblichen XML ab | −10 |
| | Öffentlicher Auftraggeber ohne gültige Leitweg-ID (§ 5 ERechV) | −10 |
| **Mathematische Validität** | IBAN-Prüfziffer ungültig | −15 |
| | Netto + USt ≠ Brutto | −15 |
| | USt ≠ Netto × Satz | −10 |
| | Steuersatz nicht 19/7/0 % (07–12/2020 zusätzlich 16/5 %) | −10 |
| **Regulatorisches Risiko** (EU AI Act) | Hochrisiko ohne Konformitätsnachweis | −25, **Deckel 59** |
| | Hochrisiko mit Hinweis auf Konformitätsbewertung | −10 |
| | Begrenztes Risiko (Art. 50) | −5 |
| | Verbotene Praktik (Art. 5) | **Deckel 20** |
| **Datenschutz** (DSGVO) | Besondere Kategorien (Art. 9/10) | −10 |
| | Amtliche Kennnummern natürlicher Personen | −5 |

Bänder: **≥ 85 grün** (verkehrsfähig) · **60–84 gelb** (Nachbesserung) ·
**< 60 rot** (Revisionssperre). **Der Score misst Pflichtangaben und
Rechenwerte, die Ampel bildet die Freigabeentscheidung ab:** Grün gibt es nur
ohne Mangel und ohne Vorbehalt; eine gesperrte Freigabe („Nachforderung nötig“)
oder ein Vorbehalt zeigt höchstens Gelb, auch bei Score 100. Weist sich ein
Beleg als XRechnung aus und verletzt eine BR-DE-Regel oder nutzt eine nicht
mehr gültige XRechnung-Version, lautet die Empfehlung „Freigabe unter
Vorbehalt“ ohne Punktabzug – Eingangsplattformen öffentlicher Auftraggeber
prüfen gegen diese Regeln. Für reine EN-16931-/ZUGFeRD-Profile gilt das nicht.
Musterdaten: gültige Rechnung 100, Steuerfalle 45, KI-Recruiting-Vertrag 59
(gedeckelt), ZUGFeRD-Rechnung 100.

## Prüfprotokoll und Prüfdatenpaket


* Append-only-Tabelle `audit_trails`; `entry_hash = SHA-256(kanonisches JSON inkl. previous_hash)`.
* DB-Trigger (SQLite und PostgreSQL) verweigern `UPDATE` und `DELETE`;
  `GET /api/audit/verify` rechnet die Kette nach und prüft jede Signatur.
* Ereignisse: `analysis`, `sign_off`, `human_override`, `provider_failover`,
  `model_change`, `archive`/`unarchive`, `release_update`; ohne Beleg mit
  `document_id = "system"`.
* `GET /api/documents/{id}/export/gobd` liefert ein ZIP mit Originalbeleg,
  XML-Datensatz, Ledger-Auszug, Zertifikat, Verfahrensdokumentation und
  `manifest.json` (SHA-256 je Datei, Ed25519-Signatur). Downloads tragen
  Beleg und Datum im Namen, z. B. `Pruefdatenpaket_<Beleg>_2026-11-17.zip`.
  `python scripts/verify_pruefpaket.py paket.zip --fingerprint <fp>` prüft es
  ohne Server; den Fingerabdruck liefert `GET /api/audit/signing-key`.
* Ehrliche Einordnung: lineare Hash-Kette, kein Merkle-Baum. Den Kopf-Hash
  (`GET /api/audit/head`) regelmäßig außerhalb des Systems ablegen.

## Datenschutz und Privacy Gateway


* **Lokal als Standard.** Im Modus `local` verlässt kein Dokumentinhalt den Rechner.
* **Cloud nur mit Vault.** Jeder Cloud-Client ist vom `VaultedClient` umhüllt;
  ersetzt werden Personen (mit Anrede wie „Herr“, „Herrn“, „Frau“, „Familie“, auch mit Titel, oder mit Rolle wie
  „Ansprechpartner“, „z. Hd.“, „zu Händen“), Firmen, IBAN, EU-USt-IdNr.,
  Steuernummer, 11-stellige Steuer-ID, Ausweis-/Passnummer, SV-Nr.,
  Geburtsdatum, E-Mail, Telefon, Adressen und Beträge. Das Mapping lebt nur im
  Speicher und nur für einen Auftrag.
* **Beträge kommen aus dem Regelwerk.** Weil das Gateway im Cloud-Betrieb auch
  Beträge mit Währungsangabe durch Platzhalter ersetzt, liefert ein Modell dafür
  oft keinen Wert. Netto, Umsatzsteuer (je Steuersatz) und Gesamtbetrag ermittelt
  das Regelwerk deshalb deterministisch aus dem Belegtext hinter eindeutigen
  Summen-Bezeichnern, füllt fehlende Werte auf und gleicht widersprüchliche ab –
  jede Übernahme steht als Hinweis beim Beleg. Rechenprüfung und Score hängen
  nicht von der KI ab.
* **Rechtlich nüchtern:** Pseudonymisierte Daten bleiben personenbezogen; für
  jeden Anbieter der Kaskade sind AV-Vertrag und Transfergrundlage nötig.
* **API-Keys** Fernet-verschlüsselt, nach außen nur maskiert.
* **DLP-Gateway** (`POST /api/v1/redact`): endgültige Schwärzung von
  Zugangsdaten, vertraulichen Dateinamen, geschützten Parametern,
  Sperrbegriffen (`DLP_TERMS`, `extra_terms`) und PII für andere Anwendungen –
  kein Mapping, nichts wird gespeichert oder geloggt.
