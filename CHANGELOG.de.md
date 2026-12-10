# Changelog

[English](CHANGELOG.md) · [Deutsch](CHANGELOG.de.md)

Alle wesentlichen Änderungen an diesem Projekt werden in dieser Datei dokumentiert.

Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
dieses Projekt folgt [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Dokumentation
- Sprachleiste, Sponsoring-Block und Anker in `README.md`, `README.de.md`, `README.fr.md` und `README.es.md` angeglichen, die jetzt dieselbe Struktur haben. Französische und spanische README ergänzt; der Sponsoring-Block verwendet reguläre Markdown-Badges statt nicht geschlossenem Inline-HTML.

### Geändert
- Dashboard-Abhängigkeiten aktualisiert: `lucide-react` 1.84.0 → 1.88.0, `@vitejs/plugin-react` 6.3.0 → 6.3.1 und Vite 8.4.0 → 8.4.2. Integrationslaufzeit und Manifest-Version bleiben unverändert.

## [2.5.2] - 2026-12-04

### Geändert
- Abhängigkeiten: `lucide-react` 1.84.0, `postcss` 8.5.34 und `vite` 8.4.0 (Dependabot #33).
- Dokumentation: doppelten Support-Abschnitt am Ende von `README.md` und `README.de.md` entfernt; jede Sprache hat jetzt einen Sponsor-Block.

## [2.5.1] - 2026-12-03

### Hinzugefügt
- CI-Job `Frontend build` (`npm ci`, `npm run build`, `npm audit --audit-level=high`). Die fünf offenen npm-Major-PRs waren nur deshalb CI-grün, weil kein Workflow das Dashboard baute; lokale Verifizierung zeigte drei `npm ci`-ERESOLVE-Konflikte, einen TypeScript-7-`tsc`-Fehler und einen Tailwind-4-PostCSS-Fehler. Diese PRs bleiben offen, bis das Build-Gate durchläuft.
- Test für ein einfaches `OSError` mit `errno = 104`, das nach der Konstruktion zugewiesen wird. `OSError(104, ...)` wird unter Linux auf `ConnectionResetError` abgebildet, wodurch Zeile 359 plattformabhängig war (CI 99.83 %, Windows 99.86 %). Die Abdeckung beträgt nun auf beiden Plattformen 99.86 %.
- `pytest>=9.2,<10` sowie `-q` im CI-Testschritt, damit die dokumentierten 619 Subtests auch in der CI-Ausgabe sichtbar sind; zuvor gab CI nur die bloße Testanzahl aus.

### Geändert
- Floating-Action-Refs auf überprüfte Commit-SHAs (`hassfest@master`, `hacs/action@main`) mit Versionskommentaren festgelegt, damit Dependabot weiterhin Updates vorschlagen kann.
- Dashboard-Übersetzungen: Hardcodierte deutsche Meldungen in Einstellungen, Cell Lock, Diagnose und SMS verwenden jetzt die bestehenden `translations.ts`-Wörterbücher. Die Modusanzeige ist ausdrücklich als nur demonstrativ gekennzeichnet, da `src/` nie eine Verbindung zu einem echten Router herstellt.
- Architektur- und README-Dokumentation aktualisiert: CI-Frontend-Gate, Live-Installationsergebnis aus v2.5.0, funktionierende Inhaltsverzeichnisanker, GitHub-Sponsors-Badge in beiden README-Köpfen und eine ehrliche Formulierung zur Quality Scale im Dashboard. `.gitignore` deckt nun Release-ZIPs und Coverage-Berichte ab.

### Behoben
- Optionaler `uci`-Status 6 (#34, PR #35): Die drei optionalen `uci.get`-Aufrufe (`zwrt_common_info`/`common_config`, `wireless/main_2g` und `main_5g`) protokollierten bei jedem Poll eine WARNUNG. Status 6 wird nun nur für genau diese Aufrufe akzeptiert und als INFO protokolliert; alle anderen Status behalten ihr bisheriges Verhalten. Die Bedeutung von Status 6 ist in diesem Repo nicht dokumentiert.
- Login-Hänger nach Verbindungsreset (#37, PR #40): Die Login-Sequenz läuft unter `_auth_lock`. Ein Retry nach errno 104 bei ihren ubus-Aufrufen betrat `_async_ensure_logged_in` erneut, das auf dieselbe Sperre wartet; die Coroutine blockierte unbegrenzt. Login-Aufrufe überspringen den 104-Retry nun und liefern fehlerhaften Transport zurück.
- Fehlerklassifizierung von `web_login` (#38, PR #41): Transportfehler wie Timeouts konnten als Authentifizierungsfehler gemeldet werden und ein Reauth auslösen. Nur Ablehnungen durch den Router lösen `ZteAuthError` aus; Transportfehler lösen `ConnectionError` aus, sodass der Coordinator es erneut versucht.
- Schreibaktionen nach Verbindungsreset erneut gesendet (#39, PR #42): Neustart, LED, WLAN, Mobildaten und Cell Lock wurden nach einem Re-Login wegen errno 104 erneut gesendet. Schreibaktionen überspringen den Retry nun; Lesevorgänge behalten ihn.
- Die Fixes sind durch gemockte Tests abgedeckt. Das Verhalten an einem echten Router wurde für diese vier Änderungen nicht geprüft.

### Dokumentation
- Referenzspezifikation der Integration ergänzt (PR #36): Architektur, UBUS-/GoForm-API, Reverse-Engineering-Befunde mit Konfidenzstufen, Entitätszuordnung, Home-Assistant-Konformität, Sicherheit, Tests und eine Qualitätsbewertung. Englisch primär, deutsche Spiegelung. Nur Dokumentation.
- Referenzspezifikation an die zusammengeführten Fixes angepasst (PR #43): API-Abschnitt, Zuordnung der Re-Login-Fehler und Verweise auf die Status-6-Tests aktualisiert.

### Sicherheit
- Stats Dashboard (nicht Teil der Home-Assistant-Integration): `vite` 5.4 auf 6.4.6 und `@vitejs/plugin-react` auf 4.7 aktualisiert. Damit werden acht offene Dependabot-Warnungen geschlossen (Path Traversal und `server.fs`-Bypässe, `launch-editor`-Probleme; eine davon hoch). `npm audit` meldet 0 Schwachstellen, `tsc && vite build` besteht. Vite 5 erhält keine Patches mehr, daher war das Major-Update erforderlich. Eine `package-lock.json` wird hinzugefügt, damit Installationen und Dependabot reproduzierbar sind.
- `hassfest.yml` beschränkt den `GITHUB_TOKEN` auf `contents: read`.

### Tests
- 682 Tests plus 621 Subtests bestanden, Ruff check und format, Full-Strict-Mypy grün. Veröffentlicht als 2.5.1, weil die Fixes oben `custom_components/` ändern, sodass HACS-Nutzer eine neue Version erhalten.

## [2.5.0] - 2026-11-24

Erstes stabiles Release der 2.5.0-Linie. Alle sechs Beta-Releases wurden verifiziert und
ihre verbleibenden Befunde behoben; es sind keine bekannten offenen Punkte vorhanden.

### Hinzugefügt
- Gemeinsame `coordinator.py` und `entity.py` für Polling, Verfügbarkeitsprotokollierung,
  Geräteinformationen und Unique IDs auf allen fünf Plattformen.
- Repair/Reauth-Flow, wenn das gespeicherte Router-Passwort bei der
  ersten Aktualisierung abgelehnt wird.
- Veraltete Client-Tracker werden nach sieben Tagen
  Abwesenheit aus der Entity Registry entfernt und bei Rückkehr des Clients neu angelegt.
- Übersetzung des Config-Flow-Fehlers `wrong_device` sowie die drei fehlenden WLAN-
  Sensornamen (`wifi_onoff`, `main2g_ssid`, `main5g_ssid`) in `strings.json`,
  `en.json` und `de.json`. Neue Tests schützen alle Flow-Fehlerschlüssel, alle
  Namen aus `SENSOR_DEFS` und die unterstützten Modelllisten.

### Geändert
- Alle Entity-Icons stammen nun aus `icons.json`; `manifest.json` deklariert die
  HACS-Kategorie `computers_network.routers_network`.
- Alle 15 Quelldateien bestehen Full-Strict-mypy; die Audit-Prüfung der Quality Scale steht auf
  43 `done`, 11 `exempt`, 0 `todo`.
- CI verwendet Actions v7, erzwingt eine Gesamt- und pro-Modul-Coverage-Untergrenze von 95 % und
  prüft repo-weite `ruff check .` sowie `ruff format --check .` (59 Dateien).
- `.gitignore` ignoriert das von CI erzeugte `coverage.json`.
- Die Beschreibung des Config Flows, die README-Modelllisten und das Audit der Quality Scale nennen nun
  dieselben zehn unterstützten Modelle, einschließlich MC889, G51F und MC7510.
- `package.json` und `metadata.json` enthalten keine Upstream-/alten Versions-
  Zeichenfolgen mehr; beide identifizieren den G5TS-Fork.
- Der Release-ZIP-Workflow bricht ab, wenn das gepushte Tag nicht zur
  Manifest-Version passt.

### Tests
- 676 Tests plus 619 Subtests; Gesamt-Coverage 99.86 %, 14 von 15 Modulen bei
  100 % (`zte_api.py` 99 % mit vier unerreichbaren defensiven Zeilen).
- Unabhängige Freigabe durch Claude Sonnet 5.5 für beta.6: FREIGABE, keine offenen Punkte.
- Live-Installation geprüft auf HA 2026.11.2: Eintrag `loaded`, Sitzung
  `authenticated`, beide Poller erfolgreich, 92 Entities (91 verfügbar), keine
  Diagnoseprobleme und keine ZTE-Fehler im Logbuch. Gegenüber beta.6 wurden nur
  Übersetzungen, Docs/Metadata und die Schutzprüfung des Release-Workflows geändert; Polling
  und Entity-Verhalten sind unverändert.

## [2.5.0-beta.6] - 2026-11-24

Kosmetische Korrekturen aus der abschließenden unabhängigen Freigabe. Für den
Produktiveinsatz noch nicht empfohlen.

### Geändert
- Die Kopfzeile von `quality_scale.yaml` verweist nun auf die aktuelle Release-Version.
- Die Release-Notes beschreiben den repo-weiten Ruff-Formatierungsumfang präzise: 58
  Dateien, davon 47 Python- und 11 Markdown-Dateien.

### Tests
- Unverändert: 672 Tests plus 296 Subtests, 99.86 % Coverage, Full-Strict-mypy,
  repo-weites `ruff check .` und `ruff format --check .` sind vollständig grün.

## [2.5.0-beta.5] - 2026-11-24

Abschließende Hygiene-Pass: keine bekannten offenen Befunde. Für den
Produktiveinsatz noch nicht empfohlen.

### Geändert
- `ruff check .` und `ruff format --check .` sind nun im gesamten
  Repository sauber (58 Dateien), einschließlich `tools/`. Die beiden ASYNC109-Befunde in
  `tools/ha_e2e.py` sind dokumentierte Polling-Deadlinewerte und keine Bibliotheks-Timeouts.
- CI-Lint prüft nun das gesamte Repository (`ruff check .`) und erzwingt
  Formatierung (`ruff format --check .`) und nicht nur `custom_components` und `tests`.

### Tests
- 672 Tests plus 296 Subtests, 99.86 % Coverage, Full-Strict-mypy und Python-
  Syntaxprüfungen aller 47 Dateien bleiben grün.

## [2.5.0-beta.4] - 2026-11-24

Kleine Folgeverbesserungen nach beta.3. Für den Produktiveinsatz noch nicht empfohlen.

### Hinzugefügt
- `tests/test_device_tracker_coverage.py`: Registry-Bereinigung für fremde
  Entities, MAC-Namen-Fallback, Restore-Skips und ungültige `last_seen`-Werte.
  `device_tracker.py` hat nun 100 % Coverage; 14 von 15 Modulen liegen bei 100 %.

### Geändert
- GitHub Actions `checkout` v4 -> v7 und `setup-python` v5 -> v7 in allen
  Workflows; dadurch entfallen die Node.js-20-Abschreibungswarnungen in CI.
- `quality_scale.yaml`: Kopfzeile und Hinweis auf strikte Typisierung auf die aktuelle
  Release-Version aktualisiert, einschließlich der Information, dass die Core-`.strict-typing`-
  Registrierung für Custom Components ohne Manifest-Anforderungen N/A ist.
- `.gitignore` ignoriert nun das von CI erzeugte `coverage.json`.

### Tests
- 672 Tests plus 296 Subtests; Gesamt-Coverage 99.86 % (`zte_api.py` 99 % mit
  vier unerreichbaren defensiven Zeilen). Ruff, Full-Strict-mypy und CI bleiben grün.

## [2.5.0-beta.3] - 2026-11-24

Abschließendes Quality-Scale-Test-Release: keine `todo`-Regeln mehr vorhanden. Für den
Produktiveinsatz noch nicht empfohlen.

### Hinzugefügt
- Offline-Coverage-Tests für `zte_api.py`, `sensor.py`, `switch.py`, `button.py`,
  `config_flow.py` und `identity.py`: 668 Tests plus 289 Subtests, 99 % Gesamt-
  Coverage und mindestens 97 % in jedem Modul.
- CI erzwingt nun eine Gesamt- *und* pro-Modul-Coverage-Untergrenze von 95 % sowie
  einen vollständigen Strict-mypy-Job.

### Geändert
- Alle 15 Quelldateien bestehen
  `mypy --config-file pyproject.toml
  custom_components/zte_5g_router` mit `strict = true`; API-Payloads werden
  mit Casts und typisierten lokalen Variablen typisiert, das Verhalten bleibt unverändert.
- `quality_scale.yaml`: `test-coverage` und `strict-typing` sind nun `done` (0
  `todo`-Regeln, 43 `done`, 11 `exempt`).

### Behoben
- Eine nicht awaited `AsyncMock`-Coroutine in den API-Coverage-Tests geschlossen, sodass
  die Suite ohne Warnungen läuft.

## [2.5.0-beta.2] - 2026-11-24

Folgeverbesserungen für die Beta. Für den Produktiveinsatz noch nicht empfohlen.

### Hinzugefügt
- `categories: ["computers_network.routers_network"]` in `manifest.json`, wodurch
  die hassfest-Anmerkung "no categories" entfällt.
- Offline-Tests für `__init__.py` und `text.py` (Setup, Auth-Repair, SMS-Events,
  Pause-Verhalten, Unload, Text-Entity-Status und Eingabevalidierung).

### Behoben
- Die letzten drei festcodierten `icon=`-Werte aus den Entity-
  Beschreibungen von `text.py` entfernt; `icons.json` ist nun für jedes Entity-Icon verbindlich.

### Tests
- 151 Tests plus 97 Subtests bestehen; die Coverage stieg von etwa 56 % auf etwa 64 %.
  `__init__.py`, `text.py` und `repairs.py` haben nun 100 % Coverage.

## [2.5.0-beta.1] - 2026-11-24

Test-/Vorab-Release für die verbleibende Quality-Scale-Arbeit. Für den
Produktiveinsatz noch nicht empfohlen.

### Hinzugefügt
- `coordinator.py`: gemeinsamer `ZteDataUpdateCoordinator` mit einmaliger Protokollierung
  von Verbindungsausfall und Wiederherstellung (`log-when-unavailable`).
- `entity.py`: gemeinsame Geräteinfo- und Unique-ID-Helfer für alle Plattformen
  (`common-modules`).
- `icons.json`: alle Button-, Switch- und Text-Icons stammen aus Übersetzungsschlüsseln;
  es bleiben keine festcodierten `_attr_icon`-Zuweisungen.
- `repairs.py`: ein config-entry-gebundenes Repair mit Reauth-Fix-Flow, wenn das
  gespeicherte Router-Passwort bei der ersten Aktualisierung abgelehnt wird.
- Veraltete Client-Tracker werden nach sieben Tagen
  fortlaufender Abwesenheit aus der Entity Registry entfernt und neu angelegt, wenn der Client zurückkehrt.
- `[tool.mypy]`-Strict-Konfiguration; die neuen/gemeinsamen Module bestehen einen Strict-Lauf.

### Geändert
- Alle fünf Plattformen verwenden nun die gemeinsamen Entity-Helfer; Entity IDs und Geräte-
  identifikatoren bleiben unverändert.
- Quality-Scale-Audit aktualisiert: `common-modules`, `log-when-unavailable`,
  `icon-translations`, `repair-issues` und `stale-devices` sind `done`.
  `discovery` / `discovery-update-info` und `inject-websession` sind gemäß Audit
  dokumentiert `exempt`, mit den Begründungen aus dem Audit.
- `test-coverage` und `strict-typing` bleiben `todo` mit konkret gemessenen Lücken.

### Tests
- Neue Tests für gemeinsame Coordinator/Entity/Icon-Helfer, Repairs und Entfernung
  veralteter Clients. 132 Tests plus 95 Subtests bestehen; die CI-Coverage liegt bei etwa 56 % mit
  einer Untergrenze von 50 %.

## [2.4.1] - 2026-11-23

### Hinzugefügt
- README (en/de): Abschnitt zum Entfernen der Integration und ein datenschutzfreundliches
  Automationsbeispiel für das Event `zte_5g_router_sms_received`.

### Geändert
- Alle fünf Entity-Plattformen deklarieren jetzt `PARALLEL_UPDATES = 1`, sodass Entity-
  Updates über den gemeinsamen Coordinator serialisiert werden.
- Quality-Scale-Audit aktualisiert: `parallel-updates`, `entity-unavailable`,
  `docs-removal-instructions` und `docs-examples` sind jetzt `done`.

## [2.4.0] - 2026-11-23

### Hinzugefügt
- **Stabile Geräteidentität.** Der Config Entry wird nun anhand der eigenen WLAN-MAC-Adresse
  des Routers identifiziert (`wlan_mac_address` aus `get_sim_info`, bereits gepollt - kein zusätzlicher
  Request) statt anhand seiner URL. Beim Verschieben des Routers in eine neue IP entsteht
  kein doppelt vorhandener Eintrag. Veraltete URL-basierte Einträge werden beim nächsten
  Setup direkt migriert; Entity IDs, Bereiche und Langzeitstatistiken bleiben erhalten. Firmware-
  Versionen ohne Geräte-MAC behalten die URL-basierte ID.
- **Reconfigure-Flow** (Einstellungen → Geräte und Dienste → Neu konfigurieren) ändert
  Router-Adresse, Passwort und TLS-Einstellungen, ohne den Eintrag zu entfernen. Ein
  Endpunkt, der eine andere Geräte-MAC meldet, wird mit `wrong_device` abgelehnt.
- `quality_scale.yaml`: Alle 54 Regeln der Home-Assistant-Integrations-Quality-Scale wurden geprüft
  mit einem ehrlichen Status `done` / `todo` / `exempt` und Kommentaren.

### Sicherheit
- Diagnostics-Redaktion deckt nun auch geräteeigene Identifikatoren ab: MAC-Adressen,
  IMEI, Seriennummern, ICCID und die Eintrags-`unique_id` (die nun die
  Router-MAC enthält). Zuvor wurden nur Zugangsdaten, Tokens und Sitzungsdaten maskiert.

### Tests
- Neue Identity-Tests (MAC-Normalisierung, Priorität des Identifikators, Migration und
  Routerübergreifende Schutzprüfung) sowie Config-Flow-Tests (MAC-basierte Unique ID, URL-Fallback,
  erfolgreicher Reconfigure und `wrong_device`-Ablehnung).
- Erweiterte Diagnostics-Tests für die Identifikator-Redaktion. 123 Tests plus 63
  Subtests bestehen.

## [2.3.1] - 2026-11-23

### Behoben
- **Reduzierung von ubus-Core-Batch-Warnungen bei Firmwares, die optionale
  Endpunkte weglassen.** Sanfte Routerantworten mit ungleich null für bekannte optionale Core-Aufrufe
  (`uci.get zwrt_common_info/common_config`, `zwrt_led.get_ODU_switch_state`,
  `uci.get wireless/main_2g`, `uci.get wireless/main_5g`) werden einmal pro
  Sitzung auf INFO als optional nicht unterstützte/nicht verfügbare Aufrufe protokolliert, mit dem Hinweis, dass
  zugehörige Entities auf dieser Firmware möglicherweise nicht verfügbar sind oder Standardwerte anzeigen. Dadurch
  werden wiederholte Coordinator-WARN-Meldungen während des normalen Pollings vermieden; auf
  Home Assistants standardmäßigem WARNING-Log-Level wird die einmalige INFO-Spur nicht angezeigt.
  Die Herabstufung gilt nur für sanfte Antworten ohne Transport-/RPC-/HTTP-Fehler
  und ohne unerwartete ubus-Statuscodes (erwartet: `1,2,3,4,5,8`).
  Transportfehler, ausdrückliche RPC-/HTTP-Fehler, unerwartete ubus-Statuscodes und
  Antworten mit `error=None` bleiben WARNINGS.

### Hinzugefügt
- Regressionstests für die Klassifizierung fehlgeschlagener ubus-Batches, einschließlich optionalem
  INFO-Logging einmal pro Sitzung, echter Core-Fehler, Transport-/RPC-Fehlern,
  Nicht-Core-Batches, nicht hashbaren Params, gemischten Fehlern, `error=None` und einem
  Drift-Schutz für Definitionen optionaler Core-Aufrufe.

## [2.3.0] - 2026-11-17

### Sicherheit
- **SMS-Absendernummern und Nachrichtentexte werden nicht mehr in Entity-Status oder
  -Attribute gespeichert.** Der Sensor `Latest Received SMS` gab die Nummer des Absenders (Status)
  und Absender, Text sowie eine Vorschau von fünf Nachrichten (Attribute) in den Recorder weiter,
  wo jeder Home-Assistant-Benutzer sie lesen konnte (SMS enthalten häufig Einmalcodes).
  Gemeldet durch den HACS-Reviewer.

### Geändert
- Die Integration wird jetzt als **ZTE 5G Router (G5TS fork)** geführt (Manifest und
  HACS-Name), damit sie vom Upstream **ZTE NG Router** unterschieden werden kann, wenn beide
  installiert sind. Die Domain (`zte_5g_router`) und vorhandene Einträge bleiben unverändert.
- **Breaking:** Der Sensorstatus enthält nun nur noch den Zeitstempel der neuesten Nachricht, und die
  Attribute `latest_number`, `latest_text` und `recent_messages` werden entfernt.
  Automations, die sie auslesen, müssen auf das neue Event wechseln.

### Hinzugefügt
- Event `zte_5g_router_sms_received` für jede neu empfangene SMS (`entry_id`,
  `name`, `id`, `number`, `date`, `text`). Der beim Start vorhandene Posteingang wird nur
  aufgezeichnet, sodass ein Neustart keine alten Nachrichten erneut abspielt.
- README-Abschnitt (en/de) zur parallelen Ausführung dieser Integration neben
  [rosenrot00/ha-zte-ng-router](https://github.com/rosenrot00/ha-zte-ng-router)
  und zum Wechsel zwischen beiden.

## [2.2.0] - 2026-11-15

### Behoben
- **Authentifizierungsfehler lösen nun eine Reauthentication aus.** Ein abgelehntes Router-
  Passwort erzeugt einen typisierten `ZteAuthError`, den der Coordinator auf
  `ConfigEntryAuthFailed` abbildet. Home Assistant fordert nun zur erneuten Eingabe des Passworts auf,
  statt einen aussichtslos fehlgeschlagenen Login endlos zu wiederholen. Der Config Flow meldet
  `invalid_auth` nur bei echten Passwortablehnungen und `unknown` bei sonstigen
  unerwarteten Fehlern (zuvor wurde jeder Fehler als `invalid_auth` angezeigt).

### Hinzugefügt
- **Continuous Integration.** Ein `CI`-Workflow führt Ruff und die etwa 96 Tests umfassende Suite
  (mit einer Coverage-Untergrenze) bei jedem Push und Pull Request aus, sodass die zuvor
  ruhenden Tests Änderungen absichern. Fügt `pyproject.toml`, `requirements_test.txt`
  und Tests hinzu, die den typisierten Auth-Fehler und die Config-Flow-Fehlerzuordnung abdecken.

### Entfernt
- Den veralteten Migrationshinweis für die Aktualisierung von `zte_ng_router` aus
  README und Architektur-Dokumentation entfernt (unter dieser Domain wurde nie ein Release ausgeliefert).

## [2.1.4] - 2026-11-15

### Geändert
- Vorbereitung der Marketplace-/HACS-Einreichung: Die HACS-Validierungsaktion läuft nun ohne
  das `topics`-Ignore (Repository-Themen sind gesetzt), sodass sie sauber besteht.

## [2.1.3] - 2026-11-14

### Behoben
- `_to_bit_per_s` verwirft nun nicht endliche oder negative Durchsatzwerte
  (konsequent mit den Byte-Zählern) und schützt die Datenratensensoren vor einem
  theoretischen `OverflowError` bei fehlerhaften Routereingaben.

## [2.1.2] - 2026-11-14

### Behoben
- **Monatliche Datenzähler** verwenden jetzt `state_class = total_increasing` statt
  `measurement`, sodass Home Assistant Langzeitstatistiken für sie erfasst und
  sie in den Energie-/Verbrauchs-Dashboards anzeigt (wie bei den täglichen
  Zählern).
- **Fehlgeschlagene Switch-Aktionen werden nun in der Oberfläche angezeigt.** Beim Ein- oder Ausschalten eines Switches oder einer
  4G-/5G-Cell-Lock-Funktion, die der Router ablehnt, wird nun
  `HomeAssistantError` ausgelöst statt nur eine Logzeile zu schreiben, sodass der Benutzer sieht, warum
  der Umschalter zurückgesetzt wurde.

### Hinzugefügt
- Die erkannte Router-Firmware-Version wird als Geräte-`sw_version`
  gespeichert und auf der Home-Assistant-Geräte-Seite angezeigt.

### Geändert
- Die Portvalidierung des Config Flows ausdrücklich gemacht (keine Verhaltensänderung).

## [2.1.1] - 2026-11-14

### Hinzugefügt
- Marken-**Icon und Logo** für die Integration, angezeigt in HACS und auf der
  Seite der Home-Assistant-Integrationen: ein 5G-Router mit Antennen, Signalwellen und einem
  "5G"-Label (`custom_components/zte_5g_router/brand/`).

### Behoben
- Die `package.json`-Version (war auf `2.0.2` festgesetzt) mit der Integrations-
  Version synchronisiert.

## [2.1.0] - 2026-11-13

### Hinzugefügt
- **Verbindungstest während des Setups.** Der Config Flow führt jetzt einen echten Login
  gegen den Router aus und meldet `cannot_connect` / `invalid_auth` im Dialog,
  statt einen Eintrag anzulegen, der erst anschließend beim ersten Update fehlschlägt.
- **Reauthentication-Flow.** Wenn der Router das gespeicherte Passwort ablehnt,
  fordert Home Assistant das aktuelle Passwort (`reauth_confirm`) an und verifiziert es
  mit einem Live-Login vor dem Speichern.
- Der Options Flow verifiziert den Login mit einer Live-Anfrage erneut, sobald Host
  oder Passwort geändert werden.

### Behoben
- **Optionen werden jetzt sofort angewendet.** Ein Update Listener lädt den Config Entry
  neu, sobald sich seine Optionen ändern, sodass eine neue Host-Adresse, ein neues Passwort oder ein neues
  Polling-Intervall ohne manuelles Neuladen oder einen Neustart von Home Assistant wirksam werden.

### Geändert
- Der Options Flow wurde auf die Home-Assistant-API ab 2024.11+ modernisiert
  (`self.config_entry` statt Speicherung des Entry in `__init__`), wodurch
  ein veraltetes Muster entfällt.
- Eine minimale Home-Assistant-Version von `2024.11.0` wurde in `hacs.json` deklariert.

## [2.0.2] und frühere Versionen

Änderungen bis einschließlich 2.0.2 finden Sie in der Git-Historie und den GitHub-Releases.
