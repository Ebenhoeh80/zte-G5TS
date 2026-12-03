# ZTE 5G Router Integration: Referenzspezifikation

[English](reference-specification.md) · [Deutsch](reference-specification.de.md)

| Punkt | Wert |
| --- | --- |
| Integration | `zte_5g_router`, angezeigt als „ZTE 5G Router (G5TS fork)“ |
| Geprüfte Version | 2.5.0 (`custom_components/zte_5g_router/manifest.json`, `CHANGELOG.md`) |
| Code-Basis | `origin/main`-Commit `6a0e855` (Merge von PR #42). Ursprüngliche Prüfung auf `1fd8608` (Merge von PR #32); nach den PRs #35, #40, #41 und #42 nachgezogen. |
| Prüfdatum | 2026-12-03 |
| Umfang | Nur Dokumentation. Diese Spezifikation ändert keinen Code, keine Tests und keine Konfiguration. |
| Andere Integration (nur Vergleich) | `ha-zte-ng-router`, Domain `zte_ng_router`, Maintainer `rosenrot00`, Version 2026.11.2. Es ist ein anderes Projekt und wird nur dort erwähnt, wo der Vergleich hilft. |

## Inhalt

- [0. So liest man dieses Dokument](#0-so-liest-man-dieses-dokument)
- [1. Management-Zusammenfassung](#1-management-zusammenfassung)
- [2. Architektur](#2-architektur)
- [3. Router-API-Referenz (UBUS JSON-RPC und GoForm)](#3-router-api-referenz-ubus-json-rpc-und-goform)
- [4. Reverse-Engineering-Erkenntnisse](#4-reverse-engineering-erkenntnisse)
- [5. Gerätemodell und Entity-Mapping](#5-gerätemodell-und-entity-mapping)
- [6. Home-Assistant-Compliance](#6-home-assistant-compliance)
- [7. Sicherheit und Datenschutz](#7-sicherheit-und-datenschutz)
- [8. Performance und API-Last](#8-performance-und-api-last)
- [9. Testanalyse](#9-testanalyse)
- [10. Lessons Learned](#10-lessons-learned)
- [11. Wissen für Maintainer](#11-wissen-für-maintainer)
- [12. Qualitätsbewertung (A bis E)](#12-qualitätsbewertung-a-bis-e)
- [13. Gap-Analyse](#13-gap-analyse)
- [14. Auditor-Bericht und Roadmap](#14-auditor-bericht-und-roadmap)
- [15. Offene Fragen (unbelegt)](#15-offene-fragen-unbelegt)
- [16. Quellen](#16-quellen)

## 0. So liest man dieses Dokument

- **Quellenangaben.** `datei:zeile` bezieht sich auf `origin/main` bei `6a0e855` (nach den Merges; die Verweise auf `zte_api.py` wurden in dieser Fassung aktualisiert). Kennzeichen: `[CODE]` Quellcode der Integration, `[TEST]` Testdatei, `[DOC]` README, ARCHITECTURE, CHANGELOG oder `instructions/`, `[ISSUE #n]` Issue oder PR (#34, #37, #38, #39; PR #35, #40, #41, #42; Stand 2026-12-03 alle geschlossen bzw. gemergt; #34 teilweise behoben), `[GIT]` Commit, `[CMP]` Vergleich mit `ha-zte-ng-router`, `[RUN]` ein während dieser Prüfung ausgeführter Lauf.
- **Vertrauensgrad.** **Hoch**: im Code oder in Tests sichtbar oder in einem Lauf reproduziert. **Mittel**: in Code und Dokumentation konsistent, aber nicht auf Hardware geprüft. **Niedrig**: abgeleitet oder nur in einer nicht maßgeblichen Quelle vorhanden.
- **`(unbelegt)`** bedeutet, dass keine Repository-Quelle den Punkt belegt. **Lücke** kennzeichnet eine bekannte Lücke.
- **Platzhalter.** Router-Adresse `<router>`, Passwort `<password>`, Session-Token `<ubus_rpc_session>`. Die Spezifikation enthält keine IP-Adressen, MAC-Adressen, Seriennummern, Cookies oder Sitzungsdaten.
- **Prüflauf.** Die ursprüngliche Prüfung führte Testsuite, Ruff, Format-Prüfung und Mypy strict auf der Basis `1fd8608` in einer temporären Umgebung außerhalb des Repositorys aus (Abschnitt 9). Ein Prüfskript außerhalb des Repositorys hat drei Login- und Schreibpfade mit gemocktem Transport reproduziert (Prüfskript, gemockter Transport, kein Gerätebefund; Befunde S-1 / Issue #37, S-3 / Issue #39, S-4 / Issue #38; alle drei nach den Merges behoben, Abschnitt 7.7). Die Aktualisierung auf `6a0e855` hat Testsuite, Ruff und Mypy strict erneut ausgeführt (Abschnitt 9.1). Es wurde kein Live-Router und keine Live-Home-Assistant-Instanz verwendet.

## 1. Management-Zusammenfassung

**Zweck.** Die Integration ist eine lokale Home-Assistant-Custom-Integration (HACS-Kategorie `integration`, `integration_type: hub`, `iot_class: local_polling`, kein Cloud-Zugriff) [CODE manifest.json; DOC README „Security and privacy“]. Sie liest Status und Statistiken von ZTE-4G/5G-Routern über die eingebaute Web-UI-API des Routers und stellt sie als Sensoren, Schalter, Buttons und Textentitäten dar. Schreibzugriffe sind auf einen festgelegten Satz von Router-Aktionen beschränkt (Abschnitt 3.5).

**Unterstützte Geräte und Firmware.**

| Punkt | Stand | Beleg |
| --- | --- | --- |
| Als kompatibel gelistete Modelle | G5TS, G5TC, G5C, G5 Max, G5 Ultra, MC801A, MC888, MC889, G51F, MC7510 | `[DOC]` README „Compatibility“ |
| Live verifiziertes Modell | Nur G5TS, Firmware `BD_MEDDEG5TSV1.0.0B07`, Live-Probe 2026-11-03, Prüfung auf HA 2026.11.2 am 2026-11-24 | `[DOC]` ARCHITECTURE.md „Root-cause status“, „Update 2026-11-24“ |
| SMS-Profil je Modell im Code | AES-GCM für G51F und MC7510; klartext für G5TC, MC8830, G5TS, G5C, G5 MAX und G5 ULTRA | `[CODE]` zte_api.py:466-481 |
| Modelle ohne Identitätsregel im Code | MC801A, MC888, MC889 (Lücke: das SMS-Profil wird für sie nur zur Laufzeit erkannt) | `[CODE]` zte_api.py:466-481 |
| Modell `MC8830` | Im Code und in Tests vorhanden, nicht in der README-Liste (Lücke, Abschnitt 15) | `[CODE]` zte_api.py:478; `[TEST]` test_api_coverage.py:537 |
| Firmware-Kompatibilitätsmatrix | (unbelegt). Es gibt keine Versionstabelle. Die Protokollauswahl erfolgt über Fähigkeitsmerkmale, nicht über Versionen. | `[DOC]` ARCHITECTURE.md „Router transport and protocol“ |

**Protokolle.** UBUS JSON-RPC unter `/ubus/` ist das primäre Protokoll. GoForm (`/goform/...`) ist ein Fallback, der nur verwendet wird, wenn UBUS als nicht unterstützt gemeldet wird. Nach anderen Fehlern wird er nicht genutzt [CODE zte_api.py:731-762; DOC ARCHITECTURE.md „External protocol comparison“, Punkt 3].

**Funktionen.**

- 77 Sensordefinitionen: LTE- und NR-Signal, Funkzelle, Bänder und Bandbreite, WAN-Status, Traffic- und Datenlimit-Zähler, SMS-Zähler, CPU/RAM, Temperaturen, Firmware-Zustand, GNSS.
- 8 Schalter: LED, WLAN-Hauptschalter, WLAN 2,4 GHz, WLAN 5 GHz, Mobile Daten, Polling pausieren (5 Minuten), LTE-Funkzellensperre, NR-Funkzellensperre.
- 4 Buttons: Neustart, SMS senden, Firmware-Update prüfen, Firmware-Update starten.
- 3 Textentitäten: Eingabe für die LTE-Funkzellensperre, Eingabe für die NR-Funkzellensperre, SMS-Eingabepuffer.
- Optionaler Device-Tracker für WLAN- und LAN-Clients (standardmäßig aus).
- Ereignis `zte_5g_router_sms_received` für jede neu empfangene SMS.
- Config-Flow mit Live-Login-Prüfung, Reauth, Rekonfiguration, Optionen, ein Reparatur-Hinweis, redigierte Diagnosedaten.

**Reifegrad.** Stabiles Release 2.5.0 (2026-11-24) [CHANGELOG]. Die eigene Qualitätsskala-Selbstprüfung des Projekts führt 43 Regeln als `done`, 11 als `exempt` und keine als `todo` [CODE quality_scale.yaml]. Auf der Basis `1fd8608` bestanden in der ursprünglichen Prüfung die Testsuite (677 Tests, 619 Subtests, 99,86 % Abdeckung) sowie Ruff und Mypy strict [RUN]. Auf `6a0e855` besteht die Suite mit 682 Tests und 621 Subtests, die Abdeckung liegt bei 99,86 %, und Ruff und Mypy strict sind sauber [RUN]. Die drei P1-Befunde der Prüfung (S-1, S-3, S-4) sind in den PRs #40, #41 und #42 behoben und durch gemockte Tests abgedeckt; das Verhalten am Gerät ist nicht geprüft. Die Gesamtnote zum Prüfzeitpunkt war **C** (Abschnitt 12); sie wurde nach den Behebungen nicht neu vergeben.

**Zentrale Befunde** (Details in den Abschnitten 7 und 14).

1. **Login-Hänger nach TCP-Reset (S-1, P1, Issue #37): behoben in PR #40.** Login-Aufrufe wiederholen nach errno 104 nicht mehr, sodass die Task nicht mehr auf eine Sperre wartet, die sie selbst hält. Der Hänger wurde auf `1fd8608` mit gemocktem Transport reproduziert [RUN] (Prüfskript, gemockter Transport, kein Gerätebefund). Die Behebung ist nicht auf einem Gerät getestet.
2. **Transportfehler als Authentifizierungsfehler gemeldet (S-4, P1, Issue #38): behoben in PR #41.** Ein Transportfehler bei `web_login` wird als `ConnectionError` ausgelöst; nur eine Ablehnung durch den Router löst `ZteAuthError` aus. Auf `1fd8608` wurde ein Timeout als `ZteAuthError` ausgelöst, was den Reauth-Ablauf und `invalid_auth` startete [RUN] (Prüfskript, gemockter Transport, kein Gerätebefund).
3. **Schreibaktionen wurden nach einem TCP-Reset wiederholt (S-3, P1, Issue #39): behoben in PR #42.** Aktions-Schreibvorgänge übergeben jetzt `retry_on_connreset_104=False`. Auf `1fd8608` wurde der Neustart-Schreibvorgang im Prüfskript nach Reset 104 zweimal gesendet [RUN] (Prüfskript, gemockter Transport, kein Gerätebefund). LED-, WLAN-, Mobile-Daten- und Funkzellensperre-Schreibvorgänge nutzten denselben Codepfad und sind durch dieselbe Behebung erfasst. SMS- und Firmware-Schreibvorgänge hatten diese Wiederholung nie.
4. **Issue #34 (geschlossen, P1, Fehler): teilweise behoben in PR #35.** Eine Antwort mit Status 6 auf die drei optionalen `uci.get`-Aufrufe (WLAN 2,4 GHz, WLAN 5 GHz, allgemeine Konfiguration) wird als INFO protokolliert. Eine Antwort mit Status 6 auf `zwrt_led.get_ODU_switch_state` wird weiterhin als WARNING protokolliert (zte_api.py:1886, 1944-1954). Die Bedeutung von Status 6 ist nicht dokumentiert (Abschnitt 4, RE-6).
5. **Passwort an zwei Stellen gespeichert (S-2, P2).** Das Passwort kann in `entry.data` und in `entry.options` liegen.
6. **Struktur (P3).** `zte_api.py` ist ein einziges Modul mit 2.956 Zeilen. Einige Klassen tragen noch das Präfix `ZteNg` aus dem Upstream (zum Beispiel `ZteNgRouterConfigEntry`, `ZteNgRouterSensor`).

## 2. Architektur

### 2.1 Komponenten und Module

| Modul | Zeilen | Schicht | Verantwortung |
| --- | --- | --- | --- |
| `__init__.py` | 261 | Lebenszyklus | Setup und Unload, zwei Coordinatoren, `runtime_data`, Auslösen der SMS-Ereignisse, Identitätsmigration, Firmware-`sw_version`, Reload-Listener für Optionen (`__init__.py:95-261`) |
| `config_flow.py` | 529 | UI | Schritte `user`, `reauth`, `reauth_confirm`, `reconfigure`, Optionen, Live-Login-Prüfung in `_async_validate_login` (`config_flow.py:91-139`) |
| `const.py` | 27 | Konfiguration | Optionsschlüssel, Standardwerte und Grenzen |
| `coordinator.py` | 62 | Koordination | `ZteDataUpdateCoordinator`: ein ERROR, wenn der Router nicht erreichbar ist, ein INFO bei Wiederherstellung |
| `zte_api.py` | 2.956 | Adapter und Transport | HTTP-Sessions, UBUS- und GoForm-Login, JSON-RPC-Aufrufe und Batches, Normalisierung in ein Dictionary, Aktionen, SMS, Funkzellensperre, Client-Snapshots |
| `identity.py` | 118 | Domäne | Normalisierung von MAC und Kennungen, Aufbau der Unique-ID, Migrations- und Fremdgerät-Schutz |
| `entity.py` | 27 | Gemeinsam | `device_info()` und `entity_unique_id()` |
| `sensor.py` | 1.160 | Entität | 77 `SENSOR_DEFS`, Wertextraktion `_extract_value`, Zeitstempel-Stabilisierung |
| `switch.py` | 571 | Entität | Aktionsschalter, Pausenschalter, Funkzellensperre-Schalter |
| `button.py` | 172 | Entität | Neustart, SMS senden, Firmware prüfen und starten |
| `text.py` | 228 | Entität | Eingaben für die Funkzellensperre und SMS-Eingabepuffer |
| `device_tracker.py` | 282 | Entität | Optionale Client-Erkennung mit Abwesenheits-Schonfrist |
| `sms_events.py` | 45 | Domäne | Erkennung neuer eingehender SMS (Posteingangs-Tags 0 und 1) |
| `repairs.py` | 77 | UI | Reparatur-Hinweis `auth_failed` und sein Korrekturablauf |
| `diagnostics.py` | 76 | Unterstützung | Redigierte Diagnosedaten |
| `strings.json`, `translations/en.json`, `translations/de.json`, `icons.json` | | i18n | Bezeichnungen, Fehler und Symbole |
| `manifest.json`, `hacs.json`, `metadata.json` | | Paketierung | Metadaten; `manifest.json` hat eine leere Liste `requirements` |

### 2.2 Schichten

```text
+--------------------------------------------------------------+
| Entitäten       sensor  switch  button  text  device_tracker |
+--------------------------------------------------------------+
| Koordination    coordinator.py (langsam, schnell), __init__.py |
+--------------------------------------------------------------+
| Adapter         zte_api.py: normalisieren, sperren, wiederholen, klassifizieren |
+--------------------------------------------------------------+
| Transport       aiohttp-Sessions: UBUS POST, GoForm GET/POST  |
+--------------------------------------------------------------+
| Router          Web-UI-API des ZTE-Routers (HTTPS oder HTTP)  |
+--------------------------------------------------------------+
| Unterstützung   identity, sms_events, repairs, diagnostics    |
+--------------------------------------------------------------+
```

Entitäten sprechen nie direkt mit dem Router. Die Plattformen lesen `coordinator.data` und rufen die API nur für Schreibzugriffe auf (`[CODE]` switch.py, button.py, text.py, `[DOC]` ARCHITECTURE.md „Entity platforms“).

### 2.3 Datenfluss

```mermaid
flowchart LR
    R[(Router-Web-API)] -->|JSON-RPC über /ubus/| A[ZteRouterApi]
    R -->|GoForm-Fallback| A
    A -->|normalisiertes Dict| S[Langsamer Coordinator]
    A -->|schnelles Dict| F[Schneller Coordinator]
    S --> E1[sensor, switch, button, text]
    F --> E2[sensor für FAST_SENSOR_KEYS]
    S --> T[device_tracker, wenn aktiv]
    S --> M[Identitätsmigration]
    S --> SMS[sms_events]
    SMS --> EV[(Ereignis zte_5g_router_sms_received)]
    E1 -->|Schreibaktion| A
    T -->|Schonfrist bei Abwesenheit| E3[Tracker-Entitäten]
```

Das API-Objekt wird von beiden Coordinatoren und von allen Schreibpfaden gemeinsam genutzt. `_request_lock` serialisiert Polls und Schreibzugriffe, `_auth_lock` serialisiert Logins [CODE zte_api.py:260-263].

### 2.4 Sequenzdiagramme

**A. Einrichtung mit Live-Login (Config-Flow und erste Aktualisierung).**

```mermaid
sequenceDiagram
    participant U as Benutzer
    participant CF as Config-Flow
    participant A as ZteRouterApi
    participant R as Router
    U->>CF: URL, Passwort, Intervalle
    CF->>CF: origin-only-URL, HTTP-Freigabe, Fingerprint prüfen
    CF->>A: async_login
    A->>R: POST ubus web_login_info (Sitzung Nullen)
    R-->>A: zte_web_sault
    A->>R: POST ubus web_login (abgeleiteter Hash)
    R-->>A: ubus_rpc_session
    A->>R: POST web_crt_get, dann web_http_enstr_set (RSA-Schlüsselaustausch)
    A-->>CF: ok, oder invalid_auth oder cannot_connect
    CF-->>U: Eintrag angelegt, oder Fehler im Formular
```

**B. Poll-Zyklus (Standard: langsam 60 s, schnell 5 s).**

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as ZteRouterApi
    participant R as Router
    C->>A: async_update_all (langsam) oder async_update_fast (schnell)
    A->>A: _request_lock erwerben
    A->>R: POST Batch core (14 Aufrufe, Z-Mode 1)
    A->>R: POST Batch monthly (3 Aufrufe)
    A->>R: POST Batch Firmware und GNSS (2 Aufrufe, Z-Mode 0)
    A->>R: POST Batch SMS (2 Aufrufe, Z-Mode 0)
    A->>R: POST Batch Netzwerk-Clients (optional, Z-Mode 0)
    R-->>A: Ergebnisse je Aufruf
    A->>A: klassifizierte Fehler protokollieren (core, monthly, sms), normalisieren, Sperre freigeben
    A-->>C: Dict, oder UpdateFailed, oder ConfigEntryAuthFailed
```

**C. Schreibaktion mit Sitzungsablauf (-32002) und TCP-Reset (104).**

```mermaid
sequenceDiagram
    participant E as Schalter oder Button
    participant A as ZteRouterApi
    participant R as Router
    E->>A: async_execute_action_def
    A->>A: _request_lock erwerben
    A->>R: POST call (Schreibzugriff)
    alt Erfolg
        R-->>A: result [0, payload]
        A-->>E: True, oder False (Schalter löst HomeAssistantError aus, Button protokolliert WARNING)
    else Sitzung abgelaufen, Fehler -32002
        R-->>A: Fehler -32002
        A->>A: als veraltet markieren, erneut anmelden, einmal wiederholen
        A->>R: POST call (Schreibzugriff, Wiederholung)
        R-->>A: result [0, payload]
        A-->>E: True, oder False
    else TCP-Reset 104
        A->>A: als veraltet markieren, keine Wiederholung (S-3 behoben, PR #42)
        A-->>E: False, Ergebnis unklar
    end
```

**D. Entscheidung zum GoForm-Fallback.**

```mermaid
sequenceDiagram
    participant A as ZteRouterApi
    participant R as Router
    A->>R: POST ubus web_login_info
    alt Fehler -32601 oder HTTP 404, 405, 501, oder kein Salt in der Antwort
        R-->>A: nicht unterstützt
        A->>R: GET index.html (Cookie-Sitzung)
        A->>R: GET goform cmd LD
        A->>R: POST goform LOGIN (Hash mit LD)
        Note over A: Modus goform, keine UBUS-Aufrufe
    else anderer Fehler
        R-->>A: Fehler
        A-->>A: auslösen, kein GoForm-Versuch
    end
    Note over A: TCP-Reset 104 im Login: keine Wiederholung, Transportfehler (S-1 behoben, PR #40)
```

**E. SMS senden.**

```mermaid
sequenceDiagram
    participant B as Button SMS senden
    participant A as ZteRouterApi
    participant R as Router
    B->>A: async_send_sms (Nummer, Text)
    A->>A: _request_lock erwerben, Login sicherstellen
    A->>A: Payload aufbauen, verschlüsseln wenn Profil aes_gcm
    A->>R: POST zwrt_wms zte_libwms_send_sms (kein Retry bei 104)
    R-->>A: angenommen oder Fehler
    Note over A: -32002 beim Senden: erneut anmelden, Payload neu aufbauen, einmal erneut senden
    loop bis zu 20 Mal, je 1 s Abstand
        A->>R: POST zwrt_wms_get_cmd_status (sms_cmd 4)
        R-->>A: Ergebnis 3 Erfolg, 2 Fehler, sonst ausstehend
    end
    A-->>B: True, False, oder ValueError bei ungültiger Eingabe
```

### 2.5 Designentscheidungen

| ID | Entscheidung | Begründung | Quelle |
| --- | --- | --- | --- |
| DD-1 | Eintrags-`unique_id` = WLAN-MAC des Routers (seit 2.4.0); URL-basierte Alt-IDs werden direkt migriert | Eine neue IP-Adresse darf keinen doppelten Eintrag erzeugen | `[CODE]` identity.py, `__init__.py:233-247`; `[CHANGELOG]` 2.4.0 |
| DD-2 | Entitäts-Unique-IDs und Geräte-Kennung nutzen die Eintrags-ID, nicht die MAC | Entitäts-IDs, Bereiche und Statistiken bleiben bei einer Rekonfiguration erhalten | `[CODE]` entity.py; `[DOC]` ARCHITECTURE.md |
| DD-3 | Zwei Coordinatoren (langsam und schnell) teilen sich ein API-Objekt und eine Anfragesperre | Schnelles Durchsatz-Polling ohne zweite Sitzung | `[CODE]` `__init__.py:175-194`, zte_api.py:260-263 |
| DD-4 | Eigene `aiohttp`-Session mit `CookieJar(unsafe=True)`, nicht die gemeinsame Session von Home Assistant | Schreibrechte des Routers hängen am Router-Cookie; ein fixierter TLS-Connector ist nötig | `[CODE]` zte_api.py:246-254; `[CODE]` quality_scale.yaml `inject-websession` |
| DD-5 | HTTPS mit Zertifikatsprüfung ist der Standard; SHA-256-Fingerprint-Pinning ist optional; HTTP braucht eine ausdrückliche Freigabe | Sichere Voreinstellung, selbstsignierte Router bleiben nutzbar | `[CODE]` zte_api.py:200-236, 282-286; `[DOC]` README |
| DD-6 | UBUS ist primär; GoForm wird nur verwendet, wenn UBUS ausdrücklich als nicht unterstützt gilt | Frühere Versionen haben TLS-Fehler durch den GoForm-Fallback verdeckt | `[DOC]` ARCHITECTURE.md „Root-cause status“; `[CODE]` zte_api.py:731-762 |
| DD-7 | Absender und Text einer SMS erscheinen nie im Entitätszustand oder in Attributen; ein Ereignis trägt sie | Zustand und Attribute werden vom Recorder gespeichert und sind für alle Benutzer lesbar | `[CODE]` sms_events.py:1-6, sensor.py:1153-1155; `[GIT]` c1008f6 |
| DD-8 | Ein Client gilt erst dann als abwesend, wenn beide Client-Listen vollständig gelesen wurden | Ein unvollständiger Snapshot kann Abwesenheit nicht belegen | `[CODE]` device_tracker.py:56-122; zte_api.py:2421-2437 |
| DD-9 | Erfolgreiche Schalter- und Funkzellensperre-Schreibvorgänge aktualisieren den Zustand optimistisch, ohne sofortigen Poll | Schnellere Rückmeldung in der Oberfläche; Aktualisierung nur, wenn kein optimistisches Update möglich ist | `[CODE]` switch.py:259-287 |
| DD-10 | Die Firmware-Prüfung fragt nur ab; die Installation ist ein ausdrücklicher Button und nur in bereiten Zuständen | Keine ungewollte Herunterladung oder Installation | `[CODE]` zte_api.py:2148-2206; `[TEST]` test_router_features.py:365-399 |
| DD-11 | Pausieren des Pollings für 5 Minuten liefert zwischengespeicherte Daten und meldet bei Wiederaufnahme neu an | Browser-Logins invalidieren die Router-Sitzung | `[CODE]` switch.py:364-446; `[GIT]` e72b87a |
| DD-12 | Alle Entitäten nutzen ein gemeinsames `DeviceInfo` je Eintrag, Hersteller ZTE | Eine Geräteseite je Router | `[CODE]` entity.py |
| DD-13 | Der Funkzellensperre-Schalter findet sein Textfeld über das Entitätsregister mit der Unique-ID | Keine fest codierten Entitäts-IDs | `[CODE]` switch.py:493-512 |
| DD-14 | Device-Tracker nutzen normalisierte MAC-Adressen und sind standardmäßig deaktiviert | Datenschutz; das Register soll nicht standardmäßig wachsen | `[CODE]` device_tracker.py:203-223 |

### 2.6 Abhängigkeiten

| Abhängigkeit | Art | Deklariert | Verwendung |
| --- | --- | --- | --- |
| Home Assistant Core | Laufzeit | Mindestens `2024.11.0` in `hacs.json` | Config-Einträge, Coordinatoren, Reparaturen, Register |
| `aiohttp` | Laufzeit (über Home Assistant) | Nicht in `manifest.json` deklariert (leere `requirements`) | HTTP-Transport |
| `voluptuous` | Laufzeit (über Home Assistant) | Nicht deklariert | Schemata des Config-Flows |
| `cryptography` | Laufzeit, verzögert importiert | Nicht in `manifest.json` deklariert; in `requirements_test.txt` aufgeführt. Commit `[GIT]` fa807a9 heißt „remove cryptography dependency“; sein Umfang wurde nicht geprüft (unbelegt). | RSA-Schlüsselaustausch und AES-GCM für SMS (zte_api.py:483-526, 828-918) |
| Python | CI-Matrix 3.12 und 3.13; Ruff `target-version` py312; Mypy `python_version` 3.13 | `[CODE]` ci.yml, pyproject.toml | |
| Entwicklungswerkzeuge | `pytest>=9.2,<10`, `pytest-cov`, `ruff>=0.17.6,<0.18`, `mypy>=2.4.1,<3` | `[CODE]` requirements_test.txt | Tests und statische Prüfungen |
| npm und Vite | Nur Dashboard | `package.json`, `src/`, `index.html` | Simulator im Repository; nicht im HACS-ZIP; verbindet sich nie mit einem Router `[DOC]` ARCHITECTURE.md „Repository boundaries“ |

### 2.7 Vergleich mit `ha-zte-ng-router` (andere Integration) `[CMP]`

| Aspekt | `zte_5g_router` (dieses Repository) | `zte_ng_router` (Upstream, andere Integration) |
| --- | --- | --- |
| Domain, Maintainer, Version | `zte_5g_router`, Codeowner `@rosenrot00` und `@Ebenhoeh80`, 2.5.0 | `zte_ng_router`, Codeowner `@rosenrot00`, 2026.11.2 |
| UBUS-Login | `web_login_info`, dann SHA-256 von `SHA256(Passwort).upper() + Salt`, dann `web_login` | Gleiche Challenge-Familie (`zte_web_sault`, `ubus_rpc_session`) |
| Fallback auf GoForm | Nur wenn UBUS ausdrücklich nicht unterstützt ist | In ARCHITECTURE als ungeeignet für TLS- oder Anmeldefehler beschrieben |
| Behandlung optionaler Aufrufe | Fest codierte Schlüsselliste `_OPTIONAL_CORE_BATCH_FAILURES` und Allowlist der ubus-Status `{1, 2, 3, 4, 5, 8}`, dazu Status 6 für drei `uci.get`-Schlüssel (zte_api.py:1883-1912) | Je Aufruf ein Flag `"optional": True`. Zurückstellung für 3600 s nach `-32601`, `-32000` oder ubus-Status `3, 4, 8` (Upstream-Datei zte_api.py:1954-1975, 1539-1545). Optionale Fehler werden auf DEBUG protokolliert. |
| Bezug zu #34 | Status 6 wird nur für die drei `uci.get`-Schlüssel akzeptiert (PR #35). `zwrt_led.get_ODU_switch_state` mit Status 6 wird weiterhin als WARNING protokolliert | Upstream würde bei Status 6 ebenfalls nicht zurückstellen (nicht in `3, 4, 8`), protokolliert optionale Fehler aber nicht als WARNING |

Der Vergleich ist für den Entwurf des Fixes zu #34 nützlich (Abschnitt 14). Er ist kein Beleg für das Verhalten der G5TS-Firmware.

## 3. Router-API-Referenz (UBUS JSON-RPC und GoForm)

### 3.1 Transportkonventionen

| Thema | Verhalten | Quelle |
| --- | --- | --- |
| Basis-URL | Nur Origin, z. B. `https://<router>`. Kein Pfad, keine Query, kein Fragment, kein Userinfo. Abschließender Schrägstrich entfernt. | `[CODE]` config_flow.py:56-80; zte_api.py:213 |
| UBUS-Endpunkt | `POST {base}/ubus/?t=<epoch-ms>` (Query gegen Caching) | zte_api.py:291-293 |
| Body | JSON-RPC-2.0-Batch-Array mit einem oder mehreren `call`-Objekten: `{"jsonrpc":"2.0","id":<n>,"method":"call","params":[<session>,<service>,<method>,<params>]}`. Kompakte Trennzeichen. | zte_api.py:1491-1503, 1540, 1732-1739 |
| Sitzungswert | Nicht authentifizierte Aufrufe nutzen 32 Nullzeichen. Authentifizierte Aufrufe nutzen `ubus_rpc_session` aus `web_login`. | zte_api.py:777, 810, 830 |
| Header `Z-Mode` | `"1"` für authentifizierte Aufrufe, `"0"` für Login, nicht authentifizierte Aufrufe und bestimmte Lesevorgänge (explizite Überschreibung je Aufruf). Batches nutzen standardmäßig `"1"`. | zte_api.py:1515-1522, 1749 |
| Header `Z-Tag` | Name der ubus-Methode. Bei `uci.get` der UCI-Konfigurationsname. | zte_api.py:1527-1536 |
| Weitere Header | `Content-Type: application/json`, `Accept`, `X-Requested-With: XMLHttpRequest`, `Origin` und `Referer` auf die Basis-URL ohne Userinfo gesetzt, `User-Agent` mit festem Wert | zte_api.py:272-280, 1525 |
| Timeout | 10 s je UBUS-Anfrage. 15 s je GoForm-Anfrage. | zte_api.py:1542, 1755 (`timeout=10`), 963, 1008 |
| Antwortform | JSON-Array. Erstes Element ist `{"id": n, "result": [status, payload]}` bei Erfolg oder `{"id": n, "error": {"code", "message"}}`. Status `0` bedeutet Erfolg. Ein `result` ohne Payload ist gültig. | zte_api.py:1607-1698 |
| TLS | Zertifikatsprüfung standardmäßig. Mit Fingerprint fixiert `aiohttp.Fingerprint` den SHA-256 des Zertifikats, die CA-Prüfung entfällt. Mit `verify_tls: false` ist die Prüfung aus, und es wird eine Warnung protokolliert. | zte_api.py:282-286, 233-236 |
| Session-Objekte | Eine eigene `ClientSession` je API-Objekt. GoForm nutzt eine zweite Session mit eigenem Cookie-Jar. | zte_api.py:252-254, 931-937 |
| Nebenläufigkeit | `_request_lock` serialisiert Polls und Schreibzugriffe. `_auth_lock` serialisiert Logins. GoForm-Feldlesevorgänge nutzen einen Semaphor mit 8. | zte_api.py:260-263, 1108 |

### 3.2 Fehlermodell

**Ergebnisform.** Jeder UBUS-Aufruf liefert `{"success": bool, "data": ..., "error": ...}`. Fehlerarten:

| Bedingung | Erkennung | Zurückgegebenes `error` | Einordnung in der Integration |
| --- | --- | --- | --- |
| JSON-RPC-Fehler `-32002` | `error.code` | Ursprüngliches Fehlerobjekt | Zugriff verweigert. Erneut anmelden und einmal wiederholen, sofern der Aufruf dies nicht ausschließt (zte_api.py:1635-1667). |
| JSON-RPC-Fehler `-32601` (Methode nicht gefunden) | `error.code` | Ursprüngliches Fehlerobjekt | Nur bei `web_login_info`: Protokoll nicht unterstützt, GoForm-Fallback (zte_api.py:784-787) |
| Andere JSON-RPC-Fehlercodes | `error.code` | Ursprüngliches Fehlerobjekt | WARNING (zte_api.py:1678-1684). Nie optional: `_is_optional_batch_failure` liefert für jeden ganzzahligen `code` False (zte_api.py:1944-1945). |
| ubus-Status ungleich 0 | `result[0] != 0` | `{"message": "ubus_result_failure", "result": [...]}` bei Einzelaufrufen; `{"message": "nonzero_result", "ubus_status": n}` in Batches (`ubus_status` nur, wenn `result[0]` eine Ganzzahl ist) | Einzelaufruf: der allgemeine Pfad protokolliert nichts (zte_api.py:1694-1698); der Aktionswrapper protokolliert WARNING (zte_api.py:2080-2085). Batch: ein `core`-Aufruf, dessen Schlüssel auf der Allowlist steht (`_OPTIONAL_CORE_BATCH_FAILURES`, vier Schlüssel), wird einmal als INFO protokolliert, bis die Sitzung als veraltet markiert wird, wenn der Fehler kein Transportfehler ist, keinen ganzzahligen `status` oder `code` hat und entweder keinen ganzzahligen `ubus_status` hat oder einen Wert in `{1, 2, 3, 4, 5, 8}`, oder Status 6 hat und der Schlüssel einer der drei `uci.get`-Schlüssel ist (`_OPTIONAL_CORE_UBUS_STATUS_6_KEYS`, PR #35). Ein Fehler ohne ganzzahligen `ubus_status` (etwa `nonzero_result` ohne Status) wird daher ebenfalls als INFO protokolliert, wenn der Schlüssel auf der Allowlist steht. Fehlende Antworten (Fehler `None`) und alle anderen Fälle sind WARNING (zte_api.py:1852, 1944-1954, 1956-2007). |
| HTTP-Status 404, 405 oder 501 bei `web_login_info` | `raise_for_status` | `{"kind": "transport", "status": n}` | Protokoll nicht unterstützt, GoForm-Fallback (zte_api.py:785) |
| Anderer HTTP-Status | `raise_for_status` | `{"kind": "transport", "status": n}` | Transportfehler; Sitzung als veraltet markiert |
| Timeout, Verbindungsfehler, TLS-Fehler | aiohttp-Ausnahme | `{"kind": "transport", "message": ..., "exception": ...}` | Transportfehler; Sitzung als veraltet markiert |
| TCP-Reset, errno 104, in der Ausnahmekette | `_is_conn_reset_104` | Vor dem allgemeinen Pfad behandelt | Eine erneute Anmeldung und ein Wiederholungsversuch (zte_api.py:1564-1590, 1797-1822) |
| Kein JSON im Body | JSON-Parsing innerhalb des `try`-Blocks der Anfrage (zte_api.py:1551, 1765) | `{"kind": "transport", "message": "router returned invalid JSON"}` | Wird als Transportfehler behandelt: Sitzung als veraltet markiert; keine Wiederholung |
| Leeres oder kein Listen-JSON | Prüfung auf Liste (zte_api.py:1607-1610, 1843-1849) | `{"message": "invalid_json"}` | Sitzung als veraltet markiert; keine Wiederholung |
| Erstes Element kein Objekt (Einzelaufruf) | zte_api.py:1612-1620 | `{"message": "invalid_response_shape"}` | Sitzung als veraltet markiert; keine Wiederholung. In Batches werden Elemente, die kein Objekt sind, übersprungen (zte_api.py:1855-1856). |
| Login abgelehnt (`web_login`) | Fehlgeschlagenes Ergebnis von `web_login`, das kein Transportfehler ist (zte_api.py:820) | Als `ZteAuthError` ausgelöst | Reauth, oder `invalid_auth` im Config-Flow. Ein Transportfehler (`kind: transport`, einschließlich Timeouts und HTTP-Fehlern) löst `ConnectionError` aus (zte_api.py:816-819), siehe S-4 (behoben in PR #41) |
| GoForm-Login-Ergebnis ungleich `"0"` | Feld `result` | Als `ZteAuthError` ausgelöst | Wie oben |
| GoForm liefert HTML statt JSON | Prüfung des `content_type` (Auslösemodus) | `RouterResponseError` | Als Fehlermeldung ausgegeben |

**Abbildung auf Home Assistant.** `ZteAuthError` wird in beiden Coordinatoren zu `ConfigEntryAuthFailed`, was den Reauth-Ablauf startet. Der Reparatur-Hinweis `auth_failed_<entry_id>` wird nur angelegt, wenn die erste Aktualisierung während des Setups fehlschlägt (`__init__.py:196-202`). Jede andere Ausnahme wird zu `UpdateFailed` mit einer sicheren Zusammenfassung und einem ERROR-Log (`__init__.py:137-173`). Netzwerkfehler sind keine `ZteAuthError`. Seit PR #41 löst ein Transportfehler bei `web_login` `ConnectionError` aus (S-4, zte_api.py:816-819). Der Config-Flow bildet ihn auf `cannot_connect` ab (config_flow.py:132-134), die Coordinatoren auf `UpdateFailed` (`__init__.py:152-155`, `170-173`). Eine Ablehnung beim automatischen Re-Login nach `-32002` (Abschnitt 3.3) wird dem Aufrufer nicht als `ZteAuthError` gemeldet. Die Ausnahme aus `_async_ensure_logged_in(force=True)` wird abgefangen, und der Aufruf liefert `{"kind": "transport"}` (Einzelaufruf: zte_api.py:1646-1659; Batch: zte_api.py:1781, danach der allgemeine `except`-Pfad bei 1789). Der Reauth-Ablauf startet daher erst im nächsten Poll, wenn der Login selbst abgelehnt wird und `ZteAuthError` auslöst (zte_api.py:820).

**ubus-Statuscodes, die dem Repository bekannt sind.** Das Repository dokumentiert keine Tabelle der ubus-Statuscodes (Lücke).

| Status | Bedeutung | Behandlung im Repository |
| --- | --- | --- |
| `0` | Erfolg | Erfolg (zte_api.py:1681) |
| `1`, `2`, `3`, `4`, `5`, `8` | (unbelegt) | Optionale Kernaufrufe auf der Allowlist werden einmal als INFO protokolliert, wenn der Schlüssel gelistet ist. Testbeleg: Status 4 (test_batch_logging.py:44-55). Status 1, 2, 3, 5 und 8 stehen in der Menge, sind aber nicht als optional getestet. |
| `6` | (unbelegt) | Nur für die drei `uci.get`-Schlüssel in `_OPTIONAL_CORE_UBUS_STATUS_6_KEYS` als optional (INFO) akzeptiert (zte_api.py:1898-1912, 1948-1954), PR #35 gemergt. Andere Schlüssel, zum Beispiel `zwrt_led.get_ODU_switch_state`, protokollieren WARNING. Issue #34. |
| `99` | (unbelegt) | Testwert für einen unbekannten Status; nicht optional (test_api_coverage.py:1635) |

**JSON-RPC-Fehlercodes, die dem Repository bekannt sind.** `-32002` (Zugriff verweigert, Sitzung abgelaufen oder fehlend), `-32601` (Methode nicht gefunden, Standard-JSON-RPC). Der Upstream nutzt außerdem `-32000` als Signal für „nicht unterstützt“ `[CMP]`. Die Bedeutung von `-32002` ist aus dem Verhalten im Repository abgeleitet und in keinem Router-Dokument definiert `(unbelegt)`. Die Ausnahmeklassen `UnsupportedLoginProtocol`, `RouterResponseError` und `ZteAuthError` leiten alle von `RuntimeError` ab (zte_api.py:24-32).

### 3.3 Wiederholung, erneute Anmeldung und Sitzungsbehandlung

| Situation | Verhalten | Maximale Wiederholungen | Quelle |
| --- | --- | --- | --- |
| `-32002` bei einem normalen Lese- oder Schreibvorgang | Sitzung als veraltet markieren, erneut anmelden unter `_auth_lock`, denselben Aufruf einmal wiederholen ohne weitere Wiederholung bei Zugriffsverweigerung (das 104-Flag wird weitergereicht). Schlägt die erneute Anmeldung fehl, wird ein Transportfehler zurückgegeben und nichts wiederholt | 1 | zte_api.py:1635-1667 |
| `-32002` in einem Batch | Je Element erkannt, nur bei `retry_on_access_denied=True`. Erneut anmelden, dann der ganze Batch einmal erneut gesendet. Schlägt die erneute Anmeldung fehl, wird jeder Aufruf zu einem Transportfehler | 1 | zte_api.py:1767-1788 (erneute Anmeldung bei 1781; ein Fehler fällt in den `except`-Pfad bei 1789) |
| `-32002` bei Anmeldeaufrufen | Keine Wiederholung (`retry_on_access_denied=False`), Fehler wird gemeldet | 0 | zte_api.py:778, 811 (zusätzlich `retry_on_connreset_104=False`) |
| `-32002` bei SMS-Versand | Erneut anmelden und Payload einmal neu aufbauen. Chiffrat wird nicht wiederverwendet, weil sich der Schlüssel beim Login ändert. | 1 | zte_api.py:2922-2926 |
| TCP-Reset 104 bei Lese- oder Batch-Vorgang | Als veraltet markieren, erneut anmelden, einmal wiederholen mit ausgeschaltetem Reset-Retry. Schlägt die erneute Anmeldung fehl, wird ein Transportfehler ohne Wiederholung zurückgegeben | 1 | zte_api.py:1564-1590, 1797-1822 |
| TCP-Reset 104 bei einer **Schreibaktion** | Keine Wiederholung. `_async_execute_ubus_action_locked` übergibt `retry_on_connreset_104=False`, der Schreibvorgang wird also nicht wiederholt. Das Ergebnis wird als Fehler gemeldet (behoben in PR #42, S-3, Issue #39) | 0 | zte_api.py:2074-2077 |
| TCP-Reset 104 beim SMS-Versand | Keine Wiederholung | 0 | zte_api.py:2917-2919 |
| TCP-Reset 104 bei Firmware-Befehlen | Keine Wiederholung | 0 | zte_api.py:2196 |
| TCP-Reset 104 während des Logins (`web_login_info`, `web_login`, `web_crt_get`, `web_http_enstr_set`) | Keine Wiederholung. Diese Aufrufe übergeben `retry_on_connreset_104=False`, daher wird die 104 als Transportfehler zurückgegeben, und die Task betritt `_auth_lock` nicht erneut (behoben in PR #40, S-1, Issue #37) | 0 | zte_api.py:778-779, 811-812, 857-858, 906-907 |
| Anderer Transportfehler | Sitzung als veraltet markieren. Keine Wiederholung in diesem Aufruf. Der nächste Poll meldet erneut an. | 0 | zte_api.py:1595-1605 |
| Kein gültiges JSON oder falsche Form (leerer oder kein Listen-Body, Element kein Objekt) | Sitzung als veraltet markieren, Fehler zurückgeben (Fehlerart: siehe 3.2) | 0 | zte_api.py:1607-1620, 1843-1849 |
| Sitzungsablauf zwischen Polls | Erkannt durch `-32002` oder Transportfehler beim nächsten Aufruf | siehe oben | `[DOC]` README „Requirements and network access“ (eine aktive WebUI-Sitzung) |
| Browser-Login während des HA-Betriebs | `invalidate_session()` verwirft die Sitzung und den GoForm-Cookie-Jar | nicht zutreffend | zte_api.py:2009-2027 |
| Polling pausieren | Der Pausenschalter ruft beim Fortsetzen `invalidate_session()` auf und fordert eine Aktualisierung an | nicht zutreffend | switch.py:402-408 |

**Sitzungszustände** (keine Geheimnisse protokolliert): `logged_in` (bool), `api_mode` (`ubus` oder `goform`), `session_id` vorhanden (bool), `http_encryption_key` vorhanden (bool). Die Eigenschaft `login_method` gibt nur den Protokollnamen aus (zte_api.py:317-320).

**Sitzungsdauer.** Die Dauer bis zum Sitzungsablauf wird nicht gemessen (unbelegt, `[DOC]` ARCHITECTURE.md „does not verify ... actual session expiration duration“).

### 3.4 Batch-Verhalten

- Batches sind JSON-RPC-Arrays. Antworten werden über `id` zugeordnet (zte_api.py:1854-1875). Fehlende IDs lassen den Platz als fehlgeschlagen stehen.
- Ein Batch hat eine Sitzung. Eine Anmeldung wird nur ausgelöst, wenn die Sitzung fehlt (zte_api.py:1717-1719).
- Fehler einzelner Aufrufe brechen den Batch nicht ab. Jeder Aufruf hat sein eigenes Ergebnis (zte_api.py:1852-1877).
- Batches mit `retry_on_access_denied=True` senden den kompletten Batch nach erneuter Anmeldung einmal erneut.
- Batch-Namen (`batch_name`, in Debug-Logs sichtbar): `core`, `monthly`, `firmware_gnss`, `sms`, `network_clients`. Der Schnell-Batch hat keinen Namen.
- `_log_batch_failures` benennt jeden fehlgeschlagenen Aufruf als `service.method (Fehler)` und trennt Pflichtfehler (WARNING) von optionalen (INFO einmal je Schlüssel, bis die Sitzung als veraltet markiert wird) (zte_api.py:1956-2007). Die optionale Klassifizierung gilt nur für den `core`-Batch. Die Methode wird nur für die Batches `core`, `monthly` und `sms` aufgerufen (zte_api.py:2580-2582); Fehler in `firmware_gnss`, `network_clients` und `fast` werden darüber nicht protokolliert.

### 3.5 Katalog der UBUS-Endpunkte

Alle Aufrufe nutzen die Batch- und Wiederholungsregeln aus den Abschnitten 3.3 und 3.4, sofern nicht anders angegeben. „Z-Mode 0“ bedeutet eine explizite Überschreibung. Felder sind die Schlüssel, die die Integration aus der Payload liest. Die übrige Router-Payload ist im Repository nicht dokumentiert (unbelegt über die verwendeten Schlüssel hinaus).

#### 3.5.1 Login und Verschlüsselung (nicht authentifizierte Sitzung `0` × 32)

| Methode | Zweck | Anfrage | Verwendete Antwortfelder | Fehler und Wiederholung |
| --- | --- | --- | --- | --- |
| `zwrt_web.web_login_info` | Challenge-Salt abrufen | `{}`, Z-Mode 0 | `zte_web_sault` (Alias `salt`) | `-32601`, HTTP 404/405/501 oder fehlendes Salt: `UnsupportedLoginProtocol`, GoForm-Fallback. Andere Fehler: `RuntimeError`. Keine Wiederholung bei 104 (`retry_on_connreset_104=False`, behoben in PR #40, S-1). Nicht-Objekt-Antwort: `UnsupportedLoginProtocol`. |
| `zwrt_web.web_login` | Anmelden | `{"password": <Hash>}`, Z-Mode 0, keine Wiederholung bei Zugriffsverweigerung | `ubus_rpc_session` | Ablehnung durch den Router: `ZteAuthError`. Transportfehler: `ConnectionError` (S-4, behoben in PR #41). Fehlendes `ubus_rpc_session`: `RuntimeError`. Keine Wiederholung bei 104 (S-1, behoben in PR #40). |
| `zwrt_web.web_crt_get` | RSA-Schlüssel des Routers abrufen | `{}`, Z-Mode 0, keine Wiederholung bei Zugriffsverweigerung und 104 | `result` oder `crt` (PEM oder nackter Schlüssel) | Fehlender Schlüssel: Verschlüsselung wird übersprungen, nur Debug-Log |
| `zwrt_web.web_http_enstr_set` | Den sitzungsspezifischen AES-Schlüssel registrieren, mit RSA verschlüsselt | `{"web_enstr": base64(RSA-PKCS1v1.5(hex-Schlüssel))}`, Z-Mode 1 (Sitzung aus `web_login`), keine Wiederholung bei Zugriffsverweigerung und 104 | `result` (`failure`, `fail`, `false` bedeuten abgelehnt) | Abgelehnt: Warnung, Login bleibt gültig, SMS-Verschlüsselung nicht verfügbar. Ausnahmen in diesem Schritt: Debug-Log, Login bleibt gültig (zte_api.py:922-926) |

Passwort-Hash: `SHA256_HEX_GROSS(SHA256_HEX_GROSS(Passwort) + Salt)` (zte_api.py:799-800, `sha256()` in 341-345).

#### 3.5.2 Statuslesevorgänge auf dem langsamen Coordinator

| Service und Methode | Zweck | Parameter | Verwendete Antwortfelder | Batch- und Wiederholungshinweise |
| --- | --- | --- | --- | --- |
| `zte_nwinfo_api.nwinfo_get_netinfo` | Funkzelle, Signal, Bänder | keine | `network_type`, `network_provider_fullname`, `signalbar`, `rmcc`, `rmnc`, `lte_pci`, `lte_action_channel`, `lte_bandwidth`, `lte_rsrp`, `lte_rsrq`, `lte_snr`, `lte_rssi`, `nr5g_pci`, `nr5g_action_channel`, `nr5g_action_band`, `nr5g_bandwidth`, `nr5g_rsrp`, `nr5g_rsrq`, `nr5g_snr`, `nr5g_rssi`, `nr5g_cell_id`, `lac_code`, `lock_lte_cell`, `lock_nr_cell`, `lte_band_lock`, `gw_band_lock` | Core-Batch |
| `zwrt_wlan.report` | WLAN-Zustand | keine | `wifi_onoff`, `RadioOff`, `main2g_ssid`, `main5g_ssid`, `radio2_disabled`, `radio5_disabled` (wenn vorhanden) | Core-Batch |
| `uci.get` | WLAN-Hauptschalter (Quelle der Web-UI) | `{"config": "wireless", "section": "zte_mbb"}` | `values.wifi_onoff`, `values.lbd`, `values.mlo` | Core-Batch. Pflicht (nicht auf der Optionsliste). |
| `zwrt_bsp.thermal.get_cpu_temp` | Temperaturen | keine | `cpuss_temp` und Modem-Temperaturschlüssel | Core-Batch |
| `zwrt_mc.device.manager.get_device_info` | Gerät, CPU, Speicher, Laufzeit | keine (schneller Poll: `{"deviceInfoList": ["cpuinfo", "meminfo"]}`) | `cpuinfo`, `meminfo.total`, `meminfo.avaliable` (Schreibweise wie im Code, sensor.py:383; Fallback `meminfo.available` in derselben Zeile; die Firmware-Schreibweise wird in sensor.py:377 erklärt), `device_uptime`, `hightemp_datalimit_status`, `cpuUsage`, `cpu_load`, `cpuload` | Core-Batch und schneller Batch |
| `zwrt_zte_mdm.api.get_sim_info` | SIM, Modemzustand, Geräteidentität (WLAN-MAC) | keine | `modem_main_state`, `wlan_mac_address` (Identität), weitere | Core-Batch. Wird auch für die Identitätsabfrage im Config-Flow genutzt. |
| `zwrt_router.api.router_get_status` | WAN-Zustand und Adressen | keine | `mwan_wanlan1_status`, `mwan_wanlan1_wan_ipaddr`, `mwan_wanlan1_ipv6_wan_ipaddr`, `mwan_wanlan1_link_state`, `current_wan_status` (GoForm-Entsprechung `ppp_status`), `lte_connect_status`, `real_time` | Core-Batch und schneller Batch |
| `zwrt_router.api.router_get_user_list_num` | Client-Zählungen | keine | `access_total_num`, `wireless_num`, `lan_num` | Core-Batch. Zählungen steuern den Client-Snapshot. |
| `uci.get` | Allgemeine Konfiguration | `{"config": "zwrt_common_info", "section": "common_config"}` | `values.hardware_version`, `values.wa_inner_version` | Core-Batch, optional (Abschnitt 4, RE-7) |
| `zwrt_led.get_ODU_switch_state` | LED-Zustand | `{}` | `switch`, `offtime` | Core-Batch, optional. Status 6 bleibt WARNING (nicht im Schlüsselsatz von PR #35). |
| `uci.get` | WLAN-Abschnitt 2,4 GHz | `{"config": "wireless", "section": "main_2g"}` | `values.disabled`, `values.qrImageShow`, `values.wifiSyncparasFlag` | Core-Batch, optional. Status 6 beobachtet (#34), seit PR #35 als INFO. |
| `uci.get` | WLAN-Abschnitt 5 GHz | `{"config": "wireless", "section": "main_5g"}` | Wie 2,4 GHz | Core-Batch, optional. Status 6 beobachtet (#34), seit PR #35 als INFO. |
| `zwrt_data.get_wwandst` | Live-Durchsatz, Zähler | `{"source_module": "web", "cid": 1, "type": 4}` | `real_rx_speed`, `real_tx_speed` (Bytes/s), `real_time`, `day_rx_bytes`, `day_tx_bytes`, `total_rx_error_packets`, `total_tx_error_packets`, `total_rx_drop_packets`, `total_tx_drop_packets` | Core-Batch und schneller Batch |
| `zwrt_data.get_wwaniface` | Mobilfunk-Schnittstelle | `{"source_module": "web", "cid": 1}` | `connect_status`, `enable` | Core-Batch. Vom Schalter Mobile Daten genutzt. |

#### 3.5.3 Monatlicher Batch

| Service und Methode | Parameter | Verwendete Antwortfelder |
| --- | --- | --- |
| `zwrt_data.get_wwandst` | `{"source_module": "web", "cid": 1, "type": 2}` | `month_rx_bytes`, `month_tx_bytes` |
| `zwrt_data.get_wwandst_monthlimit` | `{"source_module": "web", "cid": 1}` | `enable`, `overflow`, `type`, `value`, `ratio` |
| `zwrt_data.get_wwandst_clearday` | `{"source_module": "web", "cid": 1}` | `enable`, `clearday` |

Fehler dieser Aufrufe lassen die Limit-Werte unbekannt und beeinflussen andere Daten nicht (`[TEST]` test_router_features.py:342-364).

#### 3.5.4 Firmware-, GNSS- und SMS-Batches (Z-Mode 0)

| Service und Methode | Parameter | Verwendete Antwortfelder | Hinweise |
| --- | --- | --- | --- |
| `zwrt_zte_dm.get_update_info` | keine | `current_upgrade_state`, `new_version_state`, `dm_new_version`, `dm_pkg_total_size`, `dm_download_pkg_size` | Firmware-Batch. Auch vor einem Update-Start verwendet. |
| `uci.get` | `{"config": "zwrt_zte_topsw_gnss_gen", "section": "INFO"}` | `values.LAT`, `values.LON`, `values.FIX`, `values.FIX_TIME`, `values.SOURCE` | Firmware-Batch. Koordinaten sind sensibel (S-8). |
| `zwrt_wms.zte_libwms_get_sms_data` | `{"page": 0, "data_per_page": 500, "mem_store": 1, "tags": 10, "order_by": "order by id desc"}` | `messages[]` mit `id`, `number`, `date`, `tag`, `mem_store`, `content` | SMS-Batch (zte_api.py:2526-2535) |
| `zwrt_wms.zwrt_wms_get_wms_capacity` | `{}` | `sms_nv_total`, `sms_sim_total`, `sms_nv_rev_total`, `sms_nv_send_total`, `sms_nv_draftbox_total`, `sms_sim_rev_total`, `sms_dev_unread_num`, `sms_sim_unread_num` | SMS-Batch |

Alle SMS-Lesevorgänge benötigen Z-Mode 0 (RE-3). Der Batch für Firmware und GNSS nutzt Z-Mode 0 ohne Wiederholung bei Zugriffsverweigerung (zte_api.py:2559-2561). Der SMS-Batch nutzt Z-Mode 0 mit der Standard-Wiederholung (zte_api.py:2574-2578).

#### 3.5.5 Client-Snapshot (optional, Z-Mode 0, keine Wiederholung bei Zugriffsverweigerung)

| Service und Methode | Parameter | Verwendete Antwortfelder | Hinweise |
| --- | --- | --- | --- |
| `zwrt_router.api.router_wireless_access_list` | `{"start_id": s, "end_id": s + 63}` für jede Seite von 1 bis `access_total_num` in Schritten von 64 | `wireless_access_list_info[]`: `mac_address`, `hostname`, `ip_address`, `ipv6_address`, `interface_type` | Nur wenn `wireless_num > 0`. Die Summe muss mit dem Zähler übereinstimmen. |
| `zwrt_router.api.router_lan_access_list` | keine | `lan_access_list_info[]` (gleiche Zeilenform) | Nur wenn `lan_num > 0` |
| `zwrt_router.api.router_get_user_list_num` | keine | Zähler erneut | Bestätigt die Zählungen vor und nach dem Lesen (`_async_read_network_clients_locked`, zte_api.py:2355-2437) |

Ein unvollständiger Snapshot wird nur für Anwesenheit akzeptiert, nie für Abwesenheit (DD-8).

#### 3.5.6 Schreibaktionen

| Service und Methode | Zweck | Parameter | Ergebnisprüfung | Wiederholung bei 104 (siehe S-3) | Entität |
| --- | --- | --- | --- | --- | --- |
| `zwrt_mc.device.manager.device_reboot` | Router neu starten | `{"moduleName": "web"}` | `result` (Fehlerwörter bedeuten abgelehnt) | Nein (behoben in PR #42, S-3) | Button „Restart“ |
| `zwrt_led.set_ODU_switch_state` | LED ein oder aus | `{"switch": "1" oder "0", "offtime": "15"}` (aktuelles `offtime` bleibt erhalten) | `result` | Nein (PR #42) | Schalter „LED“ |
| `zwrt_wlan.set` | WLAN-Hauptschalter | Ein: `{"zte_mbb": {"wifi_onoff": "1", "lbd": ..., "mlo": ...}}`, mit lbd und mlo aus den aktuellen Werten (Standardwerte `1` und `0`, switch.py:307-325). Aus: nur `{"zte_mbb": {"wifi_onoff": "0"}}` (switch.py:79-83) | `result` | Nein (PR #42) | Schalter „WiFi“ |
| `zwrt_wlan.set` | 2,4-GHz- oder 5-GHz-Band | `{"main_2g" oder "main_5g": {"disabled": "0" oder "1", "isTest": false, "qrImageShow": ..., "wifiSyncparasFlag": ...}, "source_module": "web"}` | `result` | Nein (PR #42) | Schalter „WiFi 2 GHz“ und „WiFi 5 GHz“ |
| `zwrt_data.set_wwaniface` | Mobile Daten | `{"source_module": "web", "cid": 1, "enable": 1 oder 0}` | `result` | Nein (PR #42) | Schalter „Mobile Data“ |
| `zte_nwinfo_api.nwinfo_lock_lte_cell` | LTE-Funkzelle sperren (Entsperren mit `0,0`) | `{"lock_lte_pci": str, "lock_lte_earfcn": str}` | `result` | Nein (PR #42) | Schalter „Cell Lock 4G“ |
| `zte_nwinfo_api.nwinfo_lock_nr_cell` | NR-Funkzelle sperren (Entsperren mit `0,0,0`) | `{"lock_nr_pci": str, "lock_nr_earfcn": str, "lock_nr_cell_band": str}` | `result` | Nein (PR #42) | Schalter „Cell Lock 5G“ |
| `zwrt_wms.zte_libwms_send_sms` | SMS senden | `{"number", "sms_time", "message_body", "id": "0", "encode_type"}`, Nummer und Text verschlüsselt, wenn das Profil `aes_gcm` ist | Danach Statusabfrage | **Nein** | Button „Send SMS“ |
| `zwrt_wms.zwrt_wms_get_cmd_status` | Sendestatus der SMS abfragen | `{"sms_cmd": 4}`, Z-Mode 0 | `sms_cmd_status_result`: `3` Erfolg, `2` Fehler, sonst ausstehend. Bis zu 20 Abfragen, je 1 s Abstand. | Lesevorgang | (Teil von Send SMS) |
| `zwrt_zte_dm.check_new_version` | Nur nach einer neuen Version suchen | `{}` | `result` in `0`, `success`, `true`; ohne Feld `result` gilt der Aufruf als Erfolg (zte_api.py:2204-2206) | **Nein** | Button „Check Firmware Update“ |
| `zwrt_zte_dm.confirm_download` | Download freigeben (nur wenn `new_version_state` gleich `1` oder ein Wert `version_has_new_*` ist und `current_upgrade_state` leer, `idle`, `fota_idle` oder `upgrade_pack_redownload` ist, zte_api.py:2185-2191) | `{}` | `result` | **Nein** | Über den Start-Button |
| `zwrt_fota_res.api` / `start_update` | Heruntergeladenes Paket installieren (nur wenn `current_upgrade_state` gleich `download_completed` ist, zte_api.py:2179-2184) | `{"moduleName": "zte_web"}` | `result` | **Nein** | Über den Start-Button |

Schreibaktionen laufen unter `_request_lock` (zte_api.py:2057, 2155). Ein fehlgeschlagener Schreibvorgang liefert `False`. Schalter lösen `HomeAssistantError` aus (switch.py:246, 255). Aktions-Buttons protokollieren nur eine WARNING und lösen keine Ausnahme aus (button.py:170-172). Firmware-Methoden lösen `ValueError` aus, wenn Routerzustand oder API-Modus die Aktion nicht zulassen (zte_api.py:2213, 2223, 2229, 2232).

### 3.6 GoForm-Endpunkte (nur Fallback)

GoForm wird nur verwendet, wenn UBUS nicht unterstützt ist. Auf dem live geprüften G5TS lieferte die GoForm-Erkennung nach einer 307-Weiterleitung HTML statt des erwarteten JSON. Für G5TS ist das kein gültiger Fallback (ARCHITECTURE.md, Punkte 3 und 8). GoForm wird hier für die anderen Modelle der Unterstützungsliste dokumentiert. Belege für das GoForm-Verhalten sind der Code, seine Tests und Commit-Nachrichten zu G5C `[GIT]` 6e73910 und 29a3d31 (darüber hinaus unbelegt).

| Endpunkt | Methode | Parameter | Zweck |
| --- | --- | --- | --- |
| `/index.html` | GET | keine | Cookie-Sitzung aufbauen (zte_api.py:1037-1055) |
| `/goform/goform_get_cmd_process` | GET | `isTest=false`, `cmd=<Name>`, `multi_data=1`, `_=<ms>`, weitere Parameter | Ein Feld lesen (`cmd=LD` liefert die Login-Nonce) |
| `/goform/goform_set_cmd_process` | POST, Formular-kodiert | `isTest=false`, `goformId=LOGIN`, `password=<Hash>` | Anmeldung. Ergebnis `"0"` bedeutet Erfolg. |

- **Hash:** `SHA256_HEX_GROSS(SHA256_HEX_GROSS(Passwort) + LD)` (zte_api.py:1069-1071).
- **Nur Einzelfeld-Lesevorgänge.** Kommagetrennte Mehrfachabfragen werden nicht unterstützt (zte_api.py:1121-1122). Die Integration führt je langsamem Poll 61 Einzelfeld-Lesevorgänge aus, begrenzt auf 8 parallel (Anzahl 61 ist (unbelegt) für dieses Update, nicht neu gezählt).
- **Feldgruppen.** Grundsatz (zte_api.py:1126-1188), dazu `lan_station_list`, `sms_capacity_info` und `sms_data_total` mit `page=0`, `data_per_page=50`, `mem_store=1`, `tags=10`, `order_by=order by id desc`.
- **Schnelle Gruppe.** `flux_realtime_rx_thrpt`, `flux_realtime_tx_thrpt`, `flux_realtime_time`, `ppp_status`, `cpu_usage`, `cpu_load`, `cpuload`.
- **Im GoForm-Modus nicht verfügbar.** Jeder UBUS-Aufruf liefert `ubus_unavailable_in_goform_mode` (zte_api.py:1473-1483). Firmware-Prüfung und -Installation lösen `ValueError` aus (zte_api.py:2212-2213, 2222-2223). Funkzellensperre- und Schalter-Schreibvorgänge schlagen fehl und liefern `False`. SMS-Versand liefert `False`.

## 4. Reverse-Engineering-Erkenntnisse

Vertrauensgrad: **Hoch**, **Mittel** oder **Niedrig**, wie in Abschnitt 0 definiert.

| ID | Erkenntnis | Vertrauensgrad | Beleg und Hinweise |
| --- | --- | --- | --- |
| RE-1 | UBUS-Login ist `web_login_info` (Salt), dann `web_login` mit `SHA256_HEX_GROSS(SHA256_HEX_GROSS(Passwort) + Salt)`, dann ist die Sitzung `ubus_rpc_session` | Hoch | `[DOC]` ARCHITECTURE „Root-cause status“ Punkte 2, 4, 6 (Live-Proben); `[CODE]` zte_api.py:764-832; `[TEST]` test_login.py:78-100 |
| RE-2 | `Z-Mode` entscheidet, ob ein Aufruf authentifiziert (`1`) oder nicht authentifiziert (`0`) ist. Anmeldung und einige Lesevorgänge brauchen `0`. | Hoch | `[CODE]` zte_api.py:1515-1522; `[DOC]` im Code referenziertes Web-UI-Verhalten |
| RE-3 | SMS-Lesevorgänge brauchen auf dieser Firmware `Z-Mode 0` | Hoch (für G5TS) | `[CODE]` zte_api.py:2572-2578, Kommentar „SMS reads need Z-Mode=0 on this firmware“ |
| RE-4 | `Z-Tag` ist der Methodenname oder bei `uci.get` der UCI-Konfigurationsname | Mittel | `[CODE]` zte_api.py:1527-1536, Kommentar „WebUI sets Z-Tag“ |
| RE-5 | Das SMS-Verschlüsselungsprofil hängt von der Modellidentität ab: `aes_gcm` für G51F und MC7510, sonst klartext. Die Erkennung nach dem Login kann das Profil auch aus dem Posteingang setzen. | Mittel | `[CODE]` zte_api.py:466-481, 483-507, 545-566; `[TEST]` test_sms.py:58-76, 129-145 (synthetische G51F-Fixtures). Keine G51F-Hardware im Repository. |
| RE-6 | **Status 6 bei optionalen `uci.get`-Aufrufen.** Auf dem live geprüften G5TS lieferten die drei `uci.get`-Aufrufe für die WLAN-Abschnitte und die allgemeine Konfiguration innerhalb eines Batches den ubus-Status 6. Die Bedeutung von Status 6 ist im Repository **nicht dokumentiert**; weder „Pfad fehlt“ noch „Zugriff verweigert“ ist belegt. | Niedrig für die Bedeutung. Hoch für den Klassifizierungsfehler (Code). Mittel für die Beobachtung (einzelnes Live-Log in #34, nicht in einem Testfixture). | `[ISSUE #34]`; `[CODE]` zte_api.py:1883-1912, 1944-1954; `[TEST]` test_batch_logging.py:44-55 (Status 4), :76 (Status 6 bei `uci.get` main_2g, INFO), :92 (Status 6 bei `zwrt_led`, auf der Optionsliste, aber nicht auf der Status-6-Liste, WARNING). **Lücke**: die Bedeutung von Status 6 ist (unbelegt). PR #35 (gemergt) akzeptiert Status 6 nur für die drei `uci.get`-Aufrufe; `zwrt_led.get_ODU_switch_state` mit Status 6 bleibt WARNING. |
| RE-7 | Auf dem G5TS lieferten fünf optionale UBUS-Lesevorgänge Fehler ohne Fehlercode: vier `uci.get`-Aufrufe (WLAN- und GNSS-Abschnitte sowie allgemeine Konfiguration) und `zwrt_led.get_ODU_switch_state`. Die Unterstützung auf dieser Firmware ist ungeklärt. | Mittel | `[DOC]` ARCHITECTURE „Root-cause status“ Punkt 9 (historische Probe 2026-11-03). Codeprüfung auf `6a0e855`: Die Optionsliste enthält drei `uci.get`-Schlüssel und `zwrt_led` (zte_api.py:1886-1893); das GNSS-`uci.get` steht im Firmware-Batch und ist nicht optional. Welche vier `uci.get`-Lesevorgänge die Probe beobachtet hat, ist (unbelegt). |
| RE-8 | Das Speicherfeld heißt auf dem Router falsch geschrieben `avaliable`. Die Integration liest es und fällt auf `available` zurück. | Mittel | `[CODE]` sensor.py:374-391, Kommentar und Code; `[TEST]` test_router_features.py:124-148 |
| RE-9 | CPU-Auslastung kommt aus dem `cpuinfo`-Eintrag namens `all` (`usage`, oder `100 - idle`). Rückfall auf andere Felder. | Mittel | `[CODE]` sensor.py:436-470; `[TEST]` test_sensor_coverage.py:212 |
| RE-10 | Datenlimit-`type` `1` bedeutet Verbindungszeit, `2` bedeutet Datenvolumen. `enable` und `overflow` sind `0` oder `1`. Die Einheiten sind nicht bekannt und werden nicht geraten. | Mittel | `[CODE]` sensor.py:337-371 und Kommentar „Expose read-only limit settings without inventing a volume unit“; `[TEST]` test_router_features.py:62-104 („live data limit shape“) |
| RE-11 | Der WLAN-Hauptschalter wird aus UCI `wireless.zte_mbb` gelesen, nicht aus `report()`, wie es die Web-UI tut. Der Schreibvorgang sendet auch `lbd` und `mlo`. | Mittel | `[CODE]` switch.py:72-83, 302-326 |
| RE-12 | Bandschalter nutzen `disabled` (`0` ein, `1` aus). Der Schreibvorgang muss `isTest: false` und die Metadatenfelder aus demselben Abschnitt enthalten. | Mittel | `[CODE]` switch.py:89-121, 347-361 (Kommentar „Match WebUI AP switch payload“) |
| RE-13 | Formate der Funkzellensperre: LTE `PCI,EARFCN` mit PCI 0 bis 503. NR `PCI,ARFCN,BAND` mit PCI 0 bis 1007. Entsperren mit `0,0` und `0,0,0`. | Mittel | `[CODE]` zte_api.py:2804-2869 |
| RE-14 | Band aus EARFCN oder ARFCN nutzt handcodierte, unvollständige Tabellen. Die Werte sind Näherungen. | Mittel | `[CODE]` zte_api.py:634-686; sensor.py:473-524 (doppelte Tabellen) |
| RE-15 | Zustandsmaschine der Firmware-Aktualisierung: `download_completed` führt zu `start_update`. Ein neuer Versionszustand (`1`, `version_has_new_critical_software`, `version_has_new_optional_software`) mit Upgrade-Zustand idle führt zu `confirm_download`. | Mittel | `[CODE]` zte_api.py:2175-2192; `[TEST]` test_router_features.py:199-224 |
| RE-16 | Eine neue Anmeldung rotiert den sitzungsspezifischen Schlüssel. Das Chiffrat muss nach erneuter Anmeldung neu erzeugt werden. | Mittel | `[CODE]` zte_api.py:2906-2926; `[TEST]` test_sms.py:250-272 |
| RE-17 | Der Router erlaubt bei manchen Firmwares nur eine aktive WebUI-Sitzung. Polling kann eine Browser-Sitzung abmelden. | Mittel | `[DOC]` README „Requirements and network access“; `[DOC]` ARCHITECTURE „Root-cause status“ Punkt 7 |
| RE-18 | GoForm-Login: `LD`-Nonce, Hash mit `LD`, `goformId=LOGIN`, Ergebnis `"0"`. Auf G5TS lieferte die GoForm-Erkennung nach einer Weiterleitung HTML, daher ist dieser Pfad auf G5TS nicht validiert. | Hoch (negatives Ergebnis für G5TS). Mittel (GoForm-Pfad auf anderen Modellen, nur Commit-Nachrichten). | `[DOC]` ARCHITECTURE Punkte 3 und 8; `[GIT]` 6e73910 |
| RE-19 | Die Protokollauswahl nutzt ein ausdrückliches Signal „nicht unterstützt“ (`-32601`, HTTP 404/405/501 oder fehlendes Salt), nicht eine Firmware-Version. | Hoch | `[CODE]` zte_api.py:784-796 |
| RE-20 | Die Sensor-Schlüsselnamen folgen der ZTE-Script-NG-Benennung, im Code kommentiert | Mittel | `[CODE]` sensor.py:700-727, Kommentar „field names based on ZTE-Script-NG“ |
| RE-21 | SMS-Inhalt ist hex-UCS-2 (UTF-16BE), wenn der Inhalt hex ist, sonst UTF-8, sonst Latin-1. Absendernummern können ebenfalls hex-UCS-2 sein. | Mittel | `[CODE]` zte_api.py:428-464; `[TEST]` test_api_coverage.py:386-403 |
| RE-22 | **Zeitformat-Konflikt.** Die Sendenutzlast nutzt `yy;MM;dd;HH;mm;ss;+<Stunden>`. Der Parser für Posteingangsdaten erwartet `yy,mm,dd,HH,MM,SS,+<Viertelstunden>`. Beide Konventionen stehen im Code. Auswirkung auf das Gerät ist (unbelegt). | Mittel (Konflikt im Code). Niedrig (Auswirkung). | `[CODE]` zte_api.py:591-604; sensor.py:527-552 |
| RE-23 | SMS-Posteingangs-Tags: `0` gelesen und `1` ungelesen sind eingehend. `2` gesendet, `3` fehlgeschlagen und `4` Entwurf sind nicht eingehend. | Mittel | `[CODE]` sms_events.py:15-17 |

## 5. Gerätemodell und Entity-Mapping

### 5.1 Gerät und Identität

| Punkt | Wert | Quelle |
| --- | --- | --- |
| Geräte-Kennung | `(zte_5g_router, <entry_id>)` | `[CODE]` entity.py:16-22 |
| Gerätename | Der Name aus dem Config-Flow | `[CODE]` entity.py |
| Hersteller | `ZTE` | `[CODE]` entity.py:21 |
| Modell | Nicht gesetzt (unbelegt, ein Modellfeld wird nicht auf das Gerät geschrieben) | `[CODE]` entity.py |
| Software-Version | Nach dem Setup gesetzt aus `wa_inner_version`, `wa_version` oder `hardware_version`, je nachdem, was zuerst verfügbar ist | `[CODE]` `__init__.py:211-226` |
| Hardware-Version | Nicht am Gerät gesetzt, als Sensor `hardware_version` verfügbar | `[CODE]` sensor.py:174 |
| Eintrags-`unique_id` | `zte_5g_router_<WLAN-MAC, klein geschrieben, mit Doppelpunkten>`, wenn der Router sie meldet, sonst `zte_5g_router_<Router-URL>` (alt) | `[CODE]` identity.py:38-105, config_flow.py:198-200 |
| Migration | Eine alte, URL-basierte `unique_id` wird beim Setup durch die MAC-basierte ersetzt, ohne Entitätsänderungen | `[CODE]` `__init__.py:233-247` |
| Schutz vor fremdem Router | Eine Rekonfiguration, die eine andere MAC meldet, wird mit `wrong_device` abgelehnt | `[CODE]` config_flow.py:345-346; identity.py:108-118 |

### 5.2 Kennungen

| Art | Muster | Quelle |
| --- | --- | --- |
| Entitäts-Unique-ID | `<entry_id>_<key>` | `[CODE]` entity.py:25-27 |
| Unique-ID Funkzellensperre-Schalter | `<entry_id>_cell_lock_<4g or 5g>_enabled` | `[CODE]` switch.py:482 |
| Unique-ID Funkzellensperre-Text | `<entry_id>_cell_lock_<4g or 5g>_text`, SMS-Eingabe `<entry_id>_sms_compose_text` | `[CODE]` text.py:117-121 |
| Unique-ID Client-Tracker | `<entry_id>_wifi_<MAC ohne Doppelpunkte>` | `[CODE]` device_tracker.py:214 |
| Entitätsnamen | Übersetzungsschlüssel in `strings.json`; `_attr_has_entity_name = True` | `[CODE]` sensor.py:1047-1050 |
| Reparatur-Hinweis | `auth_failed_<entry_id>` | `[CODE]` repairs.py:13-18 |
| Ereignis | `zte_5g_router_sms_received` | `[CODE]` sms_events.py:13 |

### 5.3 Sensor-Mapping

`SENSOR_DEFS` enthält 77 Definitionen (`sensor.py:39-198`). Gruppen und Schlüssel:

| Gruppe | Anzahl | Schlüssel |
| --- | --- | --- |
| Allgemein und Identität | 16 | `network_provider`, `connection_type`, `wifi_onoff`, `main2g_ssid`, `main5g_ssid`, `signalbar`, `rmcc`, `rmnc`, `nr_active_band`, `lte_primary_band`, `nr5g_cell_id`, `lac_code`, `lte_band_lock`, `gw_band_lock`, `bands_summary`, `total_bandwidth` |
| LTE | 6 | `lte_pci`, `lte_earfcn`, `lte_rsrp`, `lte_rsrq`, `lte_sinr`, `lte_rssi` |
| NR | 6 | `nr_pci`, `nr_arfcn`, `nr_rsrp`, `nr_rsrq`, `nr_sinr`, `nr_rssi` |
| WAN und System | 11 | `wan_ipv4`, `wan_ipv6`, `wan_status`, `wan_link_state`, `modem_main_state`, `radio_off`, `hightemp_datalimit_status`, `5g_modem_temperature`, `modem_temperature`, `pa_temp_level`, `tj_temp_level` |
| Clients | 2 | `connected_lan_devices`, `connected_wifi_devices` |
| Traffic und Limits | 17 | `download_rate`, `upload_rate`, `monthly_download_mb`, `monthly_upload_mb`, `daily_download`, `daily_upload`, `data_limit_enabled`, `data_limit_type`, `data_limit_value`, `data_limit_warning_percent`, `data_limit_exceeded`, `traffic_auto_reset`, `traffic_reset_day`, `rx_packet_errors`, `tx_packet_errors`, `rx_packet_drops`, `tx_packet_drops` |
| SMS | 6 | `sms_count`, `sms_unread_total`, `sms_nv_total`, `sms_sim_total`, `sms_nv_used_total`, `sms_latest` |
| Gerät | 7 | `connected_time`, `hardware_version`, `wa_inner_version`, `cpu_usage`, `ram_usage`, `cpu_temp`, `uptime` |
| Firmware und GNSS | 6 | `firmware_update_status`, `firmware_latest_version`, `firmware_download_progress`, `gnss_latitude`, `gnss_longitude`, `gnss_fix` |

Regeln für die Sensoren:

- **Schneller Coordinator.** `FAST_SENSOR_KEYS` (sensor.py:274-288): `connected_time`, `download_rate`, `upload_rate`, `cpu_usage`, `ram_usage`, `daily_download`, `daily_upload`, und die vier Paketzähler. Alle anderen nutzen den langsamen Coordinator.
- **Kategorie Diagnose.** Schlüssel in `DIAGNOSTIC_SENSOR_KEYS` (sensor.py:201-262), zum Beispiel WLAN-Details, Funkdetails und Firmware-Details.
- **Standardmäßig deaktiviert auf G5TC.** Für `5g_modem_temperature`, `modem_temperature`, `pa_temp_level` und `tj_temp_level` ist die Entität standardmäßig deaktiviert, wenn die Identität G5TC ist und der Wert fehlt (sensor.py:265-270, 977-988).
- **Zeitstempel-Stabilität.** `connected_time` und `uptime` bleiben gegen kleine Abweichungen stabil (Toleranz 5 s bzw. 10 s) und werden nur bei einem echten Sitzungswechsel zurückgesetzt (sensor.py:1076-1099).
- **Diagnosewerte sind nie Zustände.** `sms_latest` zeigt nur den Zeitstempel. Absender und Text stehen weder im Zustand noch in Attributen (sensor.py:939-941, 1153-1155).

### 5.4 Weitere Entitäten

| Plattform | Entität | Anzahl | Kategorie | Standardmäßig aktiv | Datenquelle oder Schreibvorgang |
| --- | --- | --- | --- | --- | --- |
| switch | LED | 1 | Konfiguration | ja | `zwrt_led.set_ODU_switch_state` |
| switch | WiFi (Hauptschalter) | 1 | Konfiguration | ja | `zwrt_wlan.set` auf `zte_mbb` |
| switch | WiFi 2 GHz, WiFi 5 GHz | 2 | Konfiguration | ja | `zwrt_wlan.set` auf `main_2g` und `main_5g` |
| switch | Mobile Data | 1 | Konfiguration | ja | `zwrt_data.set_wwaniface` |
| switch | Pause polling (5 min) | 1 | Konfiguration | ja | Nur lokal. Setzt mit `invalidate_session` und Aktualisierung fort. |
| switch | Cell Lock 4G, Cell Lock 5G | 2 | Konfiguration | ja | `nwinfo_lock_lte_cell`, `nwinfo_lock_nr_cell` |
| button | Restart | 1 | Standard | ja | `zwrt_mc.device.manager.device_reboot` |
| button | Send SMS | 1 | Standard | ja | SMS-Versand (Abschnitt 3.5.6) |
| button | Check Firmware Update | 1 | Konfiguration | ja, nur verfügbar, wenn Firmware-Informationen vorliegen | `check_new_version` |
| button | Start Firmware Update | 1 | Konfiguration | ja, nur verfügbar in bereiten Zuständen | `confirm_download` oder `start_update` |
| text | Cell Lock 4G, Cell Lock 5G | 2 | Konfiguration | ja | Eingabe; durch Muster und Parser geprüft |
| text | SMS Compose | 1 | Konfiguration | ja | Eingabe in Form `Nummer,Nachricht` |
| device_tracker | WLAN- und LAN-Clients | dynamisch | | standardmäßig deaktiviert | Freigabe über `track_wifi_clients` |

**Statische Entitätszahl.** 77 Sensoren plus 8 Schalter, 4 Buttons und 3 Texte = **92 Entitäten**. Das stimmt mit der Live-Prüfung in den Release-Notizen zu 2.5.0 überein (92 Entitäten, 91 verfügbar) `[CHANGELOG]` 2.5.0.

**Ereignis.** `zte_5g_router_sms_received` enthält `entry_id`, `name`, `id`, `number`, `date` und `text`. Es wird einmal je neuer eingehender Nachricht ausgelöst. Der erste Poll nach dem Start zeichnet nur den Posteingang auf (sms_events.py:29-45; `__init__.py:72-92`). Das Recorder-Verhalten für dieses Ereignis ist im Repository (unbelegt) (S-8).

## 6. Home-Assistant-Compliance

Die Selbstprüfung des Projekts steht in `quality_scale.yaml` (54 Regeln: Bronze 20, Silber 10, Gold 21, Platin 3) mit 43 `done`, 11 `exempt`, 0 `todo`. Die Tabelle prüft die angeforderten Bereiche gegen den Code. Bewertungsskala: **Erfüllt**, **Teilweise**, **Lücke**.

| Bereich | Beleg in Code und Tests | Bewertung | Hinweise |
| --- | --- | --- | --- |
| Qualitätsskala | 43 done, 11 exempt | Erfüllt (Selbstprüfung) | Selbst bewertet, nicht von Home Assistant geprüft |
| Config-Flow | Schritt `user` mit Live-Login, Prüfung von TLS und Intervallen (config_flow.py:150-251); Optionsfluss (421-529) | Erfüllt | Fehlerschlüssel sind übersetzt (test_translation_completeness.py:48-60) |
| Rekonfiguration | `async_step_reconfigure` (config_flow.py:303-405), MAC-Schutz (`wrong_device`) | Erfüllt | Speichert das Passwort in `data`, und in `options`, wenn angegeben (S-2) |
| Reauth | `async_step_reauth`, `reauth_confirm` mit Live-Login (config_flow.py:253-301) | Erfüllt | Nur eine Ablehnung durch den Router löst Reauth aus; Transportfehler nicht mehr (S-4, behoben in PR #41) |
| Reparaturen | `auth_failed_<entry_id>`, Korrekturablauf startet Reauth (repairs.py) | Erfüllt | Hinweis ist `is_persistent=False`, wird nur bei Fehler der ersten Aktualisierung mit `ZteAuthError` angelegt |
| Diagnose | Redigierte Konfiguration und Verbindungszustand, keine Payloads (diagnostics.py; test_diagnostics.py) | Erfüllt | `TO_REDACT` deckt Passwort, Cookies, Token, Sitzungs-IDs, Salt, MACs, IMEI, Seriennummer, ICCID, Telefonnummer und Koordinaten ab |
| Übersetzungen | `strings.json` und `en.json`, `de.json`; Test prüft identische Schlüssel und Sensornamen | Erfüllt | |
| Symbole | `icons.json`; kein fest codiertes `_attr_icon` | Erfüllt | Test `test_icons_json_matches...` |
| Laufzeitdaten | `entry.runtime_data`, typisiert als `ZteNgRouterRuntimeData` (`__init__.py:48-64, 207`) | Erfüllt | Name trägt das Upstream-Präfix |
| Unique-IDs | Eintrags- und Entitäts-IDs sind stabil (DD-1, DD-2) | Erfüllt | Migration abgesichert (identity.py:94-105) |
| Geräteregister | Ein `DeviceInfo` je Eintrag; Software-Version gesetzt | Teilweise | Modell nicht gesetzt (Abschnitt 5.1) |
| Coordinator | Zwei Coordinatoren, `ZteDataUpdateCoordinator` protokolliert Verfügbarkeitswechsel einmal | Erfüllt | S-1 behoben in PR #40; weiterhin kein expliziter Update-Timeout in der Integration (Lücke) |
| Ausnahmebehandlung | Bildet `ZteAuthError` auf `ConfigEntryAuthFailed` ab, andere Fehler auf `UpdateFailed` (`__init__.py:137-173`) | Teilweise | Transportfehler beim Login sind seit PR #41 keine Authentifizierungsfehler (S-4). Login-Hänger (S-1) behoben in PR #40. |
| Asynchronität | Alle Netzwerk-E/A ist asynchron; `asyncio.Lock` für Auth und Anfragen; `asyncio.sleep` bei der SMS-Abfrage | Teilweise | Erneuter Lock-Eintritt beim Login behoben (S-1, PR #40); die SMS-Statusschleife hält die Anfragesperre bis zu rund 21 s (Abschnitt 8) |
| Typisierung | Mypy strict über 15 Quelldateien besteht [RUN]; typisierter Alias `ZteNgRouterConfigEntry` | Erfüllt | Type-ignore-Kommentare für untypisierte HA-Basisklassen (insgesamt 16 laut quality_scale.yaml) |
| Platin: Websession einbinden | Eigene Session, als `exempt` dokumentiert | Erfüllt (exempt mit Begründung) | Konsistent mit DD-4 |
| Parallele Aktualisierungen | `PARALLEL_UPDATES = 1` auf allen Plattformen (Suche in den Plattform-Modulen) | Erfüllt | |
| Entitätskategorien | `CONFIG` für Steuerung und Eingabe; `DIAGNOSTIC` für Funk- und Gesundheitsdetails | Erfüllt | |
| Entitätsverfügbarkeit | Koordinatorbasiert; Button und Tracker haben zusätzliche Prüfungen | Erfüllt | |
| Discovery | Nicht unterstützt, als `exempt` mit Begründung dokumentiert | Erfüllt (exempt) | |
| Abhängigkeitstransparenz | Als `exempt` mit „keine externen Laufzeitabhängigkeiten“ geführt | Teilweise | `cryptography` wird zur Laufzeit importiert und nicht deklariert (Abschnitt 2.6) |
| Veraltete Geräte | Client-Tracker nach 7 Tagen Abwesenheit entfernt, bei erneutem Auftauchen neu angelegt | Erfüllt | Konstante `STALE_CLIENT_REMOVAL_DAYS = 7` |
| Tests | Abschnitt 9 | Erfüllt (Unit), Teilweise (Integration) | Kein Test-Harness für Home Assistant |
| Benennung | Präfix `ZteNg` in Klassennamen und Kommentaren | Lücke (kosmetisch) | Abschnitt 11 |
| hassfest und HACS | Workflows `hassfest.yml` und `validate.yaml`, fixierte SHAs, ZIP-Release mit Tag-Manifest-Prüfung | Erfüllt | In dieser Prüfung nicht ausgeführt (braucht Home-Assistant-Werkzeuge) |

## 7. Sicherheit und Datenschutz

### 7.1 Zugangsdaten und Sitzungen

| Thema | Aktuelles Verhalten | Bewertung |
| --- | --- | --- |
| Passwort-Speicherung | Von Home Assistant im Config-Eintrag gespeichert (`data`). Optionen können es ebenfalls enthalten (S-2). Die README sagt das. | Für eine lokale Integration vertretbar, dokumentiert. S-2 ist ein vermeidbares Duplikat. |
| Passwort auf der Leitung | Nie im Klartext gesendet. UBUS sendet `SHA256(SHA256(pw) + Salt)`. GoForm sendet `SHA256(SHA256(pw) + LD)`. Der Hash ist auf HTTP wiederholbar (S-5). | Mittel |
| Sitzungstoken | `ubus_rpc_session` nur im Speicher, nicht persistiert, nicht protokolliert (zte_api.py:830-831) | Gut |
| Cookies | Eigener `CookieJar(unsafe=True)` für Router mit IP-Adresse. Nicht persistiert. | Vertretbar, im Code begründet (zte_api.py:246-251) |
| Verschlüsselungsschlüssel | Zufälliger 32-Byte-Schlüssel je Anmeldung, RSA-verschlüsselt an den Router übergeben, nur im Speicher (zte_api.py:893-916) | Gut |
| Sitzungsinvalidierung | Nach Pause, nach Browser-Login und nach jedem nicht wiederholbaren Fehler (zte_api.py:409-417, 2009-2027) | Gut |
| Parallele Anmeldungen | `_auth_lock` serialisiert Anmeldungen. Ein erneuter Eintritt nach 104 findet nicht mehr statt (S-1, behoben in PR #40) | Behoben (nicht am Gerät getestet) |

### 7.2 Transportsicherheit

| Einstellung | Voreinstellung | Risiko und Gegenmaßnahme |
| --- | --- | --- |
| HTTPS mit Prüfung | Standard | Sicher |
| Fingerprint-Pinning (SHA-256) | Optional, verlangt HTTPS | Format geprüft, normalisiert und gegen das Router-Zertifikat geprüft (config_flow.py:44-53, zte_api.py:217-219) |
| Prüfung abgeschaltet | Ausdrückliche Freigabe (`verify_tls: false`) | Warnung im Log. In der README als Schwächung der Sicherheit dokumentiert. |
| HTTP | Ausdrückliche Freigabe (`allow_insecure_http`). Voreinstellung folgt dem URL-Schema. | Warnung im Log. Zugangsdaten und Sitzungsverkehr liegen offen (README, ARCHITECTURE). |
| Weiterleitungen | Der Code setzt keine Weiterleitungsoptionen. aiohttp folgt Weiterleitungen standardmäßig. Im GoForm-Auslösemodus wird eine HTML-Antwort erkannt und gemeldet (zte_api.py:970-976). | Teilweise. Ob das Weiterleitungsverhalten auf dem Router akzeptabel ist, ist (unbelegt). |

### 7.3 Protokollierung

Log-Stufen und Inhalte, wie implementiert:

- Anfrage- und Antwort-Logs auf DEBUG enthalten Service, Methode, Endpunkt, HTTP-Status und Sitzungspräsenz (`session=present`). Sie enthalten nie Inhalte, Token oder Sitzungs-IDs (zte_api.py:1510-1514, 1544-1549; getestet durch `test_login.py:181` „ubus batch debug logs never include router payloads“).
- Fehler nutzen `safe_error_summary`, das bekannte Meldungen zurückgibt und nie Rohdaten (zte_api.py:365-407).
- SMS-Inhalt, Koordinaten und Client-Kennungen werden nicht protokolliert. Der Kommentar in zte_api.py:2563 hält den Metadaten-Batch (der Koordinaten trägt) aus den rohen Debug-Logs heraus.
- Warnungen nennen die fehlgeschlagene Methode und den Code, zum Beispiel `ubus batch 'core' had failed calls: ...` (zte_api.py:1996-2002). Methodennamen sind nicht geheim.

**Befund S-6 (Niedrig).** Die Logs fehlgeschlagener optionaler Aufrufe enthalten Konfigurations- und Abschnittsnamen für `uci.get`. Diese sind nicht geheim.

### 7.4 Datenschutz bei Router-Daten

| Daten | Ziel | Bewertung |
| --- | --- | --- |
| SMS-Absender und Text | Nur Ereignis `zte_5g_router_sms_received`. Nicht in Zustand oder Attributen. | Beabsichtigt (DD-7). Die Speicherung der Ereignisnutzlast im Recorder ist im Repository (unbelegt) und hängt von den Recorder-Einstellungen von Home Assistant ab. Siehe S-8. |
| SMS-Zeitstempel | Zustand `sms_latest` | Vertretbar |
| GNSS-Koordinaten | Sensor-**Zustände** `gnss_latitude` und `gnss_longitude`, plus Attribute von `gnss_fix`. Sie werden aufgezeichnet und sind für alle Benutzer lesbar. | Mittel. Koordinaten sind sensibel (`instructions/security.md`). Die Sensoren haben die Kategorie Diagnose, werden aber trotzdem aufgezeichnet. |
| Client-MACs, Hostnamen, IPs | Tracker-Eigenschaften (`ip_address`, `hostname`, `mac_address`) und Attribute (`ipv6_address`, `interface_type`, `connection_type`, `last_seen`). Nur wenn das Tracking aktiv ist. | Mittel. Personenbezogen, standardmäßig deaktiviert. |
| Eintrags-Kennungen | Die Eintrags-`unique_id` enthält die WLAN-MAC | In Diagnosedaten redigiert (diagnostics.py:31-37) |
| Diagnosedaten | Keine Payloads. Redigierte Konfiguration und Verbindungszustand. | Gut |

### 7.5 Sicherheit bei Schreibvorgängen

| Aktion | Art | Schutz | Bewertung |
| --- | --- | --- | --- |
| Neustart (device_reboot) | Störend | Keine Bestätigung. Bei 104 nicht mehr wiederholt (behoben in PR #42, S-3). | Mittel (keine Bestätigung) |
| Firmware-Update starten | Störend | Prüft den Zustand vor der Aktion, nur in bereiten Zuständen (zte_api.py:2218-2233) | Gut |
| SMS senden | Nicht umkehrbar | Nach unklarem Fehler nicht wiederholt (zte_api.py:2917-2919). Format der Eingabe vor dem Versand geprüft. | Gut |
| Funkzellensperre | Ändert das Funkverhalten | Eingabe per Bereich und Format geprüft (zte_api.py:2804-2836) | Gut |
| LED, WLAN, Mobile Daten | Ändert den Dienst | Bei 104 nicht mehr wiederholt (behoben in PR #42, S-3). Im Ergebnis idempotent. | Niedrig |

### 7.6 Sicherheitsbefunde

Schweregrad: **Hoch**, **Mittel**, **Niedrig**. Vertrauensgrad wie in Abschnitt 0.

| ID | Befund | Schweregrad | Vertrauensgrad | Beleg | Priorität |
| --- | --- | --- | --- | --- | --- |
| S-1 | Behoben in PR #40 (Issue #37, geschlossen). Details in Abschnitt 7.7. | - | - | - | - |
| S-2 | **Passwort an zwei Stellen.** Die Rekonfiguration schreibt das Passwort in `data` und zusätzlich in `options`, wenn es angegeben wird. Der Optionsfluss schreibt es in `options`. Reauth entfernt es aus `options`. Der Config-Eintrag kann das Passwort daher zweimal im Klartext im Speicher von Home Assistant enthalten. | Mittel | Hoch | config_flow.py:359-363 (Rekonfiguration), 467-468 (Optionen), 286-293 (Reauth) | P2 |
| S-3 | Behoben in PR #42 (Issue #39, geschlossen). Details in Abschnitt 7.7. | - | - | - | - |
| S-4 | Behoben in PR #41 (Issue #38, geschlossen). Details in Abschnitt 7.7. | - | - | - | - |
| S-5 | **HTTP legt abgeleitete Zugangsdaten offen.** Mit der HTTP-Freigabe werden der gesalzene Hash und das Sitzungstoken im Klartext gesendet und können von einem Netzbeobachter wiederholt werden. | Hoch, wenn HTTP genutzt wird | Hoch (Eigenschaft des Protokolls, README warnt) | zte_api.py:799-820, 1491-1503; README „Requirements and network access“ | Dokumentation und UI (P2) |
| S-6 | Logs optionaler Aufrufe enthalten Konfigurations- und Abschnittsnamen. Diese sind nicht geheim. | Niedrig | Hoch | zte_api.py:1985 | Keine |
| S-7 | Passwort-Hashing nutzt schnelles SHA-256 ohne Schlüsselstreckung pro Benutzer. Das Protokoll ist vom Router festgelegt; die Integration kann es nicht ändern. | Niedrig (Protokollvorgabe) | Hoch | zte_api.py:341-345; `[DOC]` ARCHITECTURE „External protocol comparison“ | Keine (akzeptiert) |
| S-8 | **Recorder- und GNSS-Offenlegung.** SMS-Inhalte reisen in einem Ereignis, das Home Assistant aufzeichnen kann, sofern nicht ausgeschlossen. GNSS-Koordinaten werden als Sensorzustände aufgezeichnet. Das Recorder-Verhalten ist im Repository nicht dokumentiert. | Mittel | Mittel (außerhalb des Repositorys) | sms_events.py; sensor.py:910-913; `[GIT]` c1008f6 | P2 (Dokumentation und optionale Schwärzung) |
| S-9 | `verify_tls: false` ohne Fingerprint akzeptiert jedes Zertifikat. Das ist eine Benutzeroption mit Warnung. | Mittel | Hoch | zte_api.py:233-236; README „Configuration“ | Beibehalten, mit UI-Warnung (P3) |
| S-10 | Zerstörerische Aktionen haben keinen Bestätigungsschritt. | Niedrig | Hoch | button.py:170-172 | P3 |

S-1, S-3 und S-4 sind keine offenen Befunde mehr; sie stehen in Abschnitt 7.7 mit ihrer Behebung.

**In dieser Prüfung verifizierte positive Kontrollen.** Typisierte Fehler trennen `ZteAuthError` von Protokollfehlern (zte_api.py:24-38). Diagnosedaten schwärzen sensible Schlüssel und lassen Payloads aus (test_diagnostics.py:62). Absender und Text der SMS erscheinen nicht im Zustand (test_sms_privacy.py:114-131). Passwörter und Sitzungs-IDs stehen nicht in Debug-Logs (test_login.py:181).

### 7.7 Behobene Befunde (nach den Merges)

Die drei P1-Befunde der Prüfung sind nach der Basis behoben. Sie gelten nicht mehr als offene Befunde. Grundlage sind der Code auf `origin/main` (`6a0e855`) und gemockte Regressionstests. **Das Verhalten am echten Router ist für keinen davon geprüft.**

| ID | Befund an der Basis (`1fd8608`) | Behebung | Issue | Code auf `6a0e855` | Tests |
| --- | --- | --- | --- | --- | --- |
| S-1 | Login-Hänger nach errno 104: dieselbe Task betrat `_auth_lock` über die 104-Wiederholung erneut | PR #40: Login-Aufrufe (`web_login_info`, `web_login`, `web_crt_get`, `web_http_enstr_set`) übergeben `retry_on_connreset_104=False` | #37 (geschlossen) | zte_api.py:778-779, 811-812, 857-858, 906-907 | test_api_coverage.py:876 (`test_connreset_during_login_does_not_wait_on_auth_lock`) |
| S-3 | Schreibaktionen nach errno 104 wiederholt (Standard `retry_on_connreset_104=True`) | PR #42: `_async_execute_ubus_action_locked` übergibt `retry_on_connreset_104=False`; der Schreibvorgang wird als Fehler gemeldet | #39 (geschlossen) | zte_api.py:2074-2077 | test_api_coverage.py:1982 (`test_write_action_is_not_resent_after_connection_reset`) |
| S-4 | Transportfehler bei `web_login` als `ZteAuthError` gemeldet (Reauth, `invalid_auth`) | PR #41: Transportfehler bei `web_login` löst `ConnectionError` aus; nur eine Ablehnung durch den Router löst `ZteAuthError` aus | #38 (geschlossen) | zte_api.py:816-820; config_flow.py:129-134 | test_api_coverage.py:890 (`test_web_login_transport_timeout_is_not_an_auth_error`); test_login.py:119 (Ablehnung bleibt `ZteAuthError`) |

**Nicht am Gerät geprüft.** Die gemockten Tests zeigen den Codepfad, nicht die Antwort eines Routers. Ein Feldtest ist weiterhin nötig, bevor die Behebungen als am Gerät bestätigt gelten (Abschnitt 14, Phase 1). Der Rest von Issue #34 (Status 6 bei `zwrt_led.get_ODU_switch_state`) gehört nicht zu diesem Abschnitt (Abschnitt 4, RE-6).

## 8. Performance und API-Last

### 8.1 Anfragebudget (aus den Voreinstellungen berechnet, nicht gemessen)

| Zyklus | Anfragen (HTTP-POST) | Aufrufe | Intervall (Standard) | Anfragen pro Minute |
| --- | --- | --- | --- | --- |
| Langsamer Poll, Core-Batch | 1 | 14 | 60 s | 1 |
| Langsamer Poll, monatlicher Batch | 1 | 3 | 60 s | 1 |
| Langsamer Poll, Firmware- und GNSS-Batch | 1 | 2 | 60 s | 1 |
| Langsamer Poll, SMS-Batch | 1 | 2 (500 Nachrichten je Seite) | 60 s | 1 |
| Schneller Poll, Batch | 1 | 3 | 5 s | 12 |
| **Dauerbetrieb, Standard** | **4 je langsamer Zyklus plus 1 je schnellem Zyklus** | | | **16** |
| Client-Snapshot (optional) | Mindestens 1 Batch je langsamem Zyklus: WLAN-Seiten (je 64 Clients), LAN-Liste, Zähler | variabel | 60 s | 1 oder mehr |
| Anmeldung (bei Sitzungsverlust) | 4 (Salt, Login, Zertifikat, Schlüsselregistrierung) | | | gelegentlich |
| GoForm-Poll (Fallback, andere Modelle) | 61 Einzelfeld-GETs plus 3 Sonderanfragen je langsamem Zyklus, 7 Einzelfeld-GETs je schnellem Zyklus, 8 parallel | | | etwa 148 pro Minute bei Standardwerten `(berechnet)` |

Abgeleitete Werte sind aus den Code-Konstanten berechnet (Batch-Definitionen in zte_api.py, Voreinstellungen in const.py). Sie sind nicht gemessen.

### 8.2 Grenzen und Schranken

| Einstellung | Bereich | Quelle |
| --- | --- | --- |
| Langsames Intervall | 5 bis 3600 s, Standard 60 s | const.py:17-19 |
| Schnelles Intervall | 2 bis 3600 s, Standard 5 s | const.py:22-24 |
| Schonfrist bei Client-Abwesenheit | 0 bis 3600 s, Standard 180 s | const.py:13-14 |
| Polling pausieren | 5 Min. | switch.py:416 |
| Seitengröße WLAN-Clients | 64, maximal 2.048 Clients | zte_api.py:46-47 |
| GoForm-Parallelität | 8 | zte_api.py:44 |
| UBUS-Timeout | 10 s | zte_api.py:1542 |
| SMS-Statusabfragen | Bis zu 20, je 1 s Abstand, nach 1 s Wartezeit | zte_api.py:2929-2945 |

### 8.3 Auswirkungen auf den Router

- Jeder Poll und jeder Schreibvorgang wartet auf `_request_lock`. Ein langsamer SMS-Versand (bis zu rund 21 s, aus 8.2 berechnet) blockiert in dieser Zeit den langsamen und den schnellen Poll.
- Der schnelle Poll wiederholt `get_wwandst` Typ 4 und `get_device_info` (auch im langsamen Batch). Das ist für die schnellen Werte beabsichtigt, verdoppelt aber die Last.
- SMS-Listenabfragen fordern bei jedem langsamen Poll 500 Nachrichten an. Die Abfrage ist nicht inkrementell.
- Der GoForm-Fallback stellt viele Einzelfeld-GET-Anfragen. Die Integration begrenzt die Parallelität auf 8 und bündelt nicht (zte_api.py:1108-1116).

**Performance-Befunde.** P-1: Schneller und langsamer Poll lesen beide `get_wwandst` Typ 4. P-2: Die SMS-Liste wird bei jedem langsamen Poll vollständig geladen (500 Einträge). P-3: Der SMS-Versand hält die Anfragesperre bis zu 21 s. Keiner dieser Punkte ist ein Defekt. Sie sind Gründe, die Voreinstellungen anzupassen, falls der Router nicht mehr reagiert.

## 9. Testanalyse

### 9.1 Ergebnisse des Prüflaufs `[RUN]`

Ausgeführt in einer temporären virtuellen Umgebung außerhalb des Repositorys, auf dem Worktree von `origin/main`, Python 3.15.2 (die CI-Matrix nutzt 3.12 und 3.13, die in dieser Prüfung nicht ausgeführt wurden).

| Prüfung | Befehl | Ergebnis |
| --- | --- | --- |
| Tests | `pytest tests -q` mit Coverage | **682 bestanden, 621 Subtests bestanden** in 7,7 s auf `6a0e855` (Basis `1fd8608`: 677 bestanden, 619 Subtests in 15 s) |
| Coverage | `--cov=custom_components/zte_5g_router` | **99,86 %** insgesamt auf `6a0e855`: 2.893 Anweisungen, 4 nicht abgedeckt, alle in `zte_api.py` Zeilen 444, 445, 452, 496 (defensive Fallbacks bei SMS-Dekodierung und Entschlüsselung). Basis: 2.889 Anweisungen, dieselben 4 Zeilen. |
| Ruff-Lint | `ruff check .` | Alle Prüfungen bestanden |
| Ruff-Format | `ruff format --check .` | 62 Dateien bereits formatiert auf `6a0e855` (Basis: 60) |
| Mypy strict | `mypy --config-file pyproject.toml custom_components/zte_5g_router` | Erfolg, keine Probleme in 15 Quelldateien |
| Coverage je Modul | Modultabelle aus der Coverage | 14 von 15 Modulen bei 100 %, `zte_api.py` bei 99,7 % (1.269 von 1.273 Anweisungen auf `6a0e855`; Basis 1.265 von 1.269) |
| Prüfszenarien | Skript außerhalb des Repositorys, gemockter Transport (Prüfskript, kein Gerätebefund) | S-1, S-3 und S-4 auf der Basis reproduziert. Nach den Merges behoben (Abschnitt 7.7); auf `6a0e855` nicht erneut ausgeführt. |
| Nicht ausgeführt | HACS-Validierung, hassfest, Live-Home-Assistant, Live-Router, Python 3.12 und 3.13 | In der Prüfumgebung nicht verfügbar |

Die Zahlen im CHANGELOG-Eintrag 2.5.0 (677 Tests, 619 Subtests, 99,86 % Coverage, Ruff-Check und -Format, Mypy strict) stimmen mit dem Basislauf überein. Der CHANGELOG-Eintrag wird durch die Merges nicht geändert und nennt daher weiterhin 677 und 619. Die Coverage der Basis beträgt 2.885 von 2.889 Anweisungen, also genau 99,86 %.

### 9.2 Teststruktur

- **Dateien.** 25 Testmodule unter `tests/`, dazu `tests/integration/` (optionale Live-Tests, durch `addopts` in `pyproject.toml` ausgeschlossen).
- **Vorgehen.** Unit-Tests laden `zte_api.py` und andere Module mit `importlib` und stubben `aiohttp` und `homeassistant.core` in `sys.modules` (`[TEST]` test_login.py:13-27; Kommentar in requirements_test.txt). Die Testsuite läuft daher ohne Home-Assistant-Installation.
- **Mocking.** `unittest.mock.AsyncMock`, `Mock` und `patch` für die API-Methoden. Antworten sind synthetische JSON-Fixtures. Einige HA-Klassen sind Fälschungen.
- **Prüfung des Wire-Formats.** Anfrage-Körper, Header und Wiederholungszahlen werden geprüft (`[TEST]` test_api_coverage.py:1380-1399; test_sms.py:194-300).
- **Coverage-Schranken.** CI erzwingt 95 % insgesamt und 95 % je Modul (ci.yml:85-109).

### 9.3 Abdeckung der Risikobereiche

| Risikobereich | Testabdeckung | Lücke |
| --- | --- | --- |
| Login-Erfolg und -Fehler, GoForm-Fallback | Gut (test_login.py, test_api_coverage.py) | Transportfehler bei `web_login`: `test_web_login_transport_timeout_is_not_an_auth_error` (test_api_coverage.py:890). 104 während des Logins: `test_connreset_during_login_does_not_wait_on_auth_lock` (test_api_coverage.py:876). Beide mit den Behebungen ergänzt (S-1, S-4). |
| Sitzungsablauf `-32002` | Gut (test_api_coverage.py:1463-1490) | Wiederholung von Schreibaktionen: `test_write_action_is_not_resent_after_connection_reset` (test_api_coverage.py:1982, S-3 behoben) |
| TCP-Reset 104 | Hilfsfunktion und Lesepfad (test_api_coverage.py:356-380, 1491-1519) | Login- und Schreibpfad jetzt abgedeckt (PR #40, PR #42) |
| Klassifizierung optionaler ubus-Fehler | Gut (test_batch_logging.py:44-55, 76, 92) | Status 6 ist für `uci.get` main_2g (INFO, :76) und für `zwrt_led` (WARNING, :92, hält den offenen Rest von #34 fest) getestet. Status 6 ist für die `uci.get`-Schlüssel main_5g und common_config nicht getestet. |
| SMS-Versand und Verschlüsselung | Gut, inklusive Profilerkennung und Neuaufbau des Chiffrats nach erneuter Anmeldung (test_sms.py) | Keine Hardware-Fixtures für G51F oder MC7510. Das Profil für MC801A, MC888, MC889 ist nicht getestet. |
| Client-Erkennung | Gut (test_device_tracker.py, test_stale_devices.py) | Keine Live-Clientdaten |
| Config-Flow und Rekonfiguration | Gut (test_config_flow_coverage.py, test_identity_flow.py, test_tracking_config.py) | |
| Schwärzung in Diagnosedaten | Gut (test_diagnostics.py) | |
| Vollständigkeit der Übersetzungen | Gut (test_translation_completeness.py) | |
| Live-Router | Optionale Tests (`tests/integration/test_real_router.py`) mit `RUN_REAL_ROUTER_TESTS=1`. Nicht in der CI. | Nachweise aus Live-Tests stehen nur in ARCHITECTURE |
| Home-Assistant-Laufzeit | Manuelles `tools/ha_e2e.py` mit `HA_URL` und `HA_TOKEN` | Nicht automatisiert; kein HA-Test-Harness in der CI |

### 9.4 Einschätzung der Testreife

| Stufe | Einschätzung | Begründung |
| --- | --- | --- |
| Unit | Hoch | 682 bestehende Tests, 99,86 % Coverage, strikte Typisierung |
| Protokollvertrag | Mittel | Synthetische Fixtures, Wire-Format geprüft, einige Live-Prüfungen dokumentiert |
| Fehlerinjektion | Mittel bis hoch | Viele Fehlerfälle. Reset während des Logins und Wiederholung von Schreibaktionen sind seit PR #40 und PR #42 durch gemockte Tests abgedeckt |
| Integration mit Home Assistant | Niedrig bis mittel | Nur Stubs, kein echter Lebenszyklus von Config-Einträgen in der CI |
| Live-Hardware | Niedrig | Ein Modell (G5TS), optional, nicht in der CI |
| Gesamt | Mittel bis hoch (Note B) | |

## 10. Lessons Learned

| Quelle | Erkenntnis | Aktueller Stand |
| --- | --- | --- |
| `[GIT]` 012870a, 5d00dbc (2.0.0) und `[DOC]` ARCHITECTURE „Root-cause status“ | Ein früherer Fallback auf GoForm bei jedem UBUS-Fehler vermischte TLS- und Protokollfehler. Nur bei ausdrücklichem „nicht unterstützt“ zurückfallen. | Umgesetzt (DD-6). Dieselbe Fehlerklasse beim Login (S-4) wurde in PR #41 behoben. |
| `[GIT]` d4555e9 (Fork-PR #2), `[CHANGELOG]` 2.2.0 | Abgelehnte Passwörter müssen zu Reauth führen. Andere Fehler nicht. | Für abgelehnte Passwörter umgesetzt. Seit PR #41 werden Transportfehler bei `web_login` nicht mehr als Auth-Fehler gemeldet (S-4). |
| `[GIT]` c1008f6 (PR #4), `[CHANGELOG]` 2.3.0 | HACS-Prüfung fand SMS-Daten im Entitätszustand. Nachrichteninhalte gehören nicht in Zustand und Attribute. | Umgesetzt (DD-7). Recorder-Offenlegung des Ereignisses ist offen (S-8). |
| `[GIT]` 6e16615, 646dbbe, b0d8b44 (PR #7), `[CHANGELOG]` 2.3.1 | Rauschen bei optionalen Aufrufen wurde durch eine Status-Allowlist und eine Schlüsselliste behoben. Die Allowlist ist fragil: jeder neue Status (zum Beispiel 6, #34) wird zur Warnung. | Teilweise behoben (#34, PR #35): Status 6 wird nur für die drei `uci.get`-Schlüssel akzeptiert. Andere Schlüssel mit Status 6, zum Beispiel `zwrt_led`, warnen weiterhin. Der Upstream nutzt stattdessen ein Flag je Aufruf und Zurückstellung (Abschnitt 2.7). |
| `[GIT]` e068729, `[CHANGELOG]` 2.4.0 | Eine stabile Identität darf nicht von der URL abhängen. Alte IDs direkt migrieren. Entitäts-IDs stabil halten. | Umgesetzt (DD-1, DD-2) |
| `[GIT]` 751a56a, e72b87a (Community-Pull-Requests, Merge 0618215) | Nach einem Browser-Login kann die Router-Sitzung ungültig sein. Nach Pausen invalidieren und beim nächsten Poll wiederherstellen. | Umgesetzt (DD-11, Abschnitt 3.3) |
| `[GIT]` 29a3d31, 6e73910, 6f37c24, 5aa92fd (Community-Pull-Requests, Merges 0618215 und 2151b77) | GoForm und firmwarespezifische Unterschiede je Modell. Jedes Modell fügt seine Zuordnung hinzu; die Zuordnung für G5C kam aus einer Nutzermeldung. | Als Fallback umgesetzt. Auf G5TS nicht validiert. |
| `[GIT]` 9d03c27 | Durchsatzwerte können bei fehlerhaften Antworten NaN oder negativ sein. Nicht endliche und negative Werte ablehnen. | Umgesetzt |
| `[GIT]` 559bd8a, `[CHANGELOG]` 2.1.2 | Abgelehnte Schalteraktionen müssen in der UI einen Fehler auslösen, nicht nur protokolliert werden | Umgesetzt (switch.py:245-255) |
| `[CHANGELOG]` 2.1.2 | Monatliche Byte-Zähler brauchen `total_increasing` für Langzeitstatistiken | Umgesetzt (sensor.py:857-869) |
| `[CHANGELOG]` 2.2.0 | Tests, die nie liefen, sind kein Schutz. CI wurde ergänzt, um die Suite bei jeder Änderung auszuführen. | Umgesetzt. Die Suite läuft jetzt in der CI. |
| `[CHANGELOG]` 2.1.0 | Optionen müssen sofort wirken. Ein Reload-Listener wurde ergänzt. | Umgesetzt (`__init__.py:259-261`) |
| `[DOC]` ARCHITECTURE „Update 2026-11-24“ | Wiederherstellung nach Neustart und Dauer des Sitzungsablaufs sind auf einer Live-Installation nicht geprüft | Offen (Abschnitt 15) |

## 11. Wissen für Maintainer

### 11.1 Stolperfallen

1. **Optionen überschreiben Daten.** `options` hat Vorrang vor `data` für Host, Passwort und Intervalle (`__init__.py:100-125`). Eine Änderung nur in `data` wirkt nach dem ersten Speichern der Optionen nicht.
2. **Zwei Speicherorte für das Passwort.** Nach Rekonfiguration oder Optionsänderungen sowohl `data` als auch `options` prüfen (S-2).
3. **HTTP-Voreinstellung folgt der URL.** `allow_insecure_http` ist True, wenn der gespeicherte Host mit `http://` beginnt (`__init__.py:111-117`).
4. **Fingerprints brauchen HTTPS.** Der Config-Flow lehnt einen Fingerprint bei HTTP ab (config_flow.py:171-172, 327-328, 439-440).
5. **Z-Mode entscheidet über die Sichtbarkeit.** Ein Lesevorgang mit falschem `Z-Mode` kann leere oder fehlerhafte Daten liefern. SMS-Lesevorgänge brauchen `0` (RE-3).
6. **Zugriffsverweigerung ist nicht immer abgelaufene Sitzung.** `-32002` löst eine erneute Anmeldung aus. Ein zweites `-32002` wird ohne weitere Wiederholung gemeldet (zte_api.py:1670-1677).
7. **Anmeldung rotiert den SMS-Schlüssel.** Chiffrat nach erneuter Anmeldung nie wiederverwenden (RE-16).
8. **Schreibvorgänge liefern False, keine Ausnahme.** Aktionshelfer geben Wahrheitswerte zurück. Entitäten machen aus `False` einen `HomeAssistantError`. Ein neuer Aufrufer muss `False` behandeln.
9. **Das Textfeld der Funkzellensperre wird über die Unique-ID gefunden.** Schalter und Text müssen dasselbe Unique-ID-Muster behalten (switch.py:499, text.py:121).
10. **Client-Abwesenheit braucht vollständige Snapshots.** Ein unvollständiger Snapshot kann keine Anwesenheit beenden (DD-8).
11. **Schneller und langsamer Coordinator teilen Datenschlüssel.** Ein Schlüssel in `SENSOR_DEFS` gehört nur dann in `FAST_SENSOR_KEYS`, wenn der schnelle Batch ihn liefert (sensor.py:273-288).
12. **Übersetzungen müssen identisch bleiben.** Ein Test prüft die drei Dateien. Ein Schlüssel nur in einer Datei lässt den Test scheitern (`test_translation_completeness.py:42-47`).
13. **Firmware-Updates sind zweistufig.** Eine Prüfung genehmigt keinen Download (DD-10).
14. **Der GoForm-Modus schaltet die meisten Funktionen ab.** Nicht annehmen, dass eine Funktion im GoForm-Modus funktioniert (Abschnitt 3.6).

### 11.2 Debug-Pfade

| Symptom | Wo suchen | Was sammeln (ohne Geheimnisse) |
| --- | --- | --- |
| Entitäten nicht verfügbar | Coordinator-Logs: ERROR „unavailable“, INFO „available again“ (coordinator.py:47-62) | Router-Modell, Firmware, HA-Version, Zeitpunkt des ersten Fehlers |
| Login schlägt im Config-Flow fehl | Debug-Logs von `ZTE config flow: ...` (config_flow.py:127-137) und `ZTE router login ...` (zte_api.py:736-749) | Verwendetes Protokoll (`ubus` oder `goform`), Zusammenfassung der Fehlerklasse, ob HTTP oder HTTPS |
| Reauth-Aufforderung erscheint unerwartet | Reparatur `auth_failed` und die Logzeile davor (`ZTE router login failed`) | Ob im selben Moment ein Netzwerkproblem auftrat (S-4, bei `web_login` seit PR #41 behoben) |
| Warnungen zu ubus-Batches | Logzeile `ubus batch '<name>' had failed calls` mit Methode und Status | Methode, Statuscode, Router-Modell. Mit #34 vergleichen. |
| Hänger oder keine Aktualisierung | Coordinator endet nie. Prüfen, ob die letzte Logzeile ein 104-Wiederholungsversuch ist (`Connection reset by peer (104), attempting re-login`) gefolgt von nichts (S-1, behoben in PR #40; auf einer älteren Version ist das der Login-Hänger). | Log um diesen Zeitpunkt, ohne Payloads |
| Schalter abgelehnt | `ZTE action UBUS request failed` oder `ZTE action returned failure` mit Service, Methode und Code | Nur Service- und Methodennamen |
| SMS nicht gesendet | Log `Router reported SMS send failure (status 2; encryption=...)` oder kein Profil (`Cannot determine SMS encryption`, `no SMS sent`) | Name des Verschlüsselungsprofils (`aes_gcm` oder `plain`), Router-Modell |
| Diagnosedaten | Vom Gerätedetail herunterladen. Redigiert. | Nur die heruntergeladene Datei nach Prüfung anhängen |
| Router-seitige Prüfung | `tools/router_probe.py`, `tools/login_debug.py`, `tools/api_discovery.py`, mit `ZTEPWD` in der Umgebung | Schreibgeschützte Ausgabe, mit Schwärzung im Werkzeug (`[DOC]` ARCHITECTURE „Repository boundaries“) |

Um die Log-Stufe zu erhöhen, `custom_components.zte_5g_router` in `logger:` auf `debug` setzen (`manifest.json` führt den Logger-Namen). Debug-Logs enthalten Methoden, Endpunkte, Statuscodes und Sitzungspräsenz, aber keine Inhalte.

### 11.3 Technische Schulden

| ID | Punkt | Beleg | Auswirkung |
| --- | --- | --- | --- |
| TD-1 | `zte_api.py` ist ein einziges Modul mit 2.956 Zeilen für Transport, Protokoll, Normalisierung, Aktionen, SMS und Clients | `[CODE]` zte_api.py; Kommentar „planned refactor“ in pyproject.toml:11-12 | Schwer zu prüfen und isoliert zu testen |
| TD-2 | Das Namenspräfix `ZteNg` bleibt in `__init__.py`, `config_flow.py`, `sensor.py`, `switch.py` für Klassen und den Laufzeitdaten-Alias | `[CODE]` `__init__.py:48-64`, config_flow.py:144, 414, sensor.py:1026 | Verwirrend für Leser, da der Upstream dasselbe Präfix nutzt |
| TD-3 | Bandtabellen sind in `zte_api.py` und `sensor.py` doppelt | zte_api.py:634-686, sensor.py:473-524 | Zwei Stellen zum Korrigieren |
| TD-4 | Die Wertextraktion der Sensoren nutzt viele Aliase für denselben Wert (zum Beispiel fünf Temperaturschlüssel) | sensor.py:779-827 | Schwer zu wissen, welcher Alias auf einer Firmware real ist |
| TD-5 | Wissen über optionale Aufrufe ist eine fest codierte Menge, kein Attribut je Aufruf | zte_api.py:1883-1912 | Verursachte #34 (teilweise behoben in PR #35) |
| TD-6 | Zwei SMS-Zeitkonventionen | RE-22 | Unklare Auswirkung |
| TD-7 | Schneller und langsamer Batch doppeln `get_wwandst` Typ 4 | zte_api.py:2269, 2492 | Zusätzliche Last (P-1) |
| TD-8 | Modellliste unterscheidet sich zwischen Code und README (`MC8830`) | Abschnitt 15 | Abweichung in der Dokumentation |
| TD-9 | Abhängigkeit von `cryptography` nicht deklariert | Abschnitt 2.6 | Risiko, falls Home Assistant es nicht mehr mitliefert |
| TD-10 | Rekonfiguration und Optionsfluss duplizieren die Prüflogik | config_flow.py:303-405 und 421-529 | Gefahr des Auseinanderlaufens |
| TD-11 | `sensor.py` hat 1.160 Zeilen, mit `_extract_value` als einer Funktion von rund 390 Zeilen | sensor.py:589-974 | Schwer zu prüfen |

## 12. Qualitätsbewertung (A bis E)

Skala: **A** exzellent, **B** gut, **C** befriedigend mit zu behebenden Mängeln, **D** schwach, **E** nicht akzeptabel.

| Kategorie | Note | Begründung |
| --- | --- | --- |
| Architektur und Modularität | C | Klare Schichten und Coordinatoren (Entwurf auf A-Niveau), aber ein API-Modul mit 2.956 Zeilen und vermischte Belange (TD-1) |
| Korrektheit und Robustheit des Protokolls | C | Gute Klassifizierung der meisten Fehler. Login-Hänger bei Reset (S-1, PR #40), Fehlklassifizierung als Auth (S-4, PR #41) und Wiederholung von Schreibvorgängen (S-3, PR #42) sind nach der Prüfung behoben (nur gemockte Tests). Statuscodes bleiben undokumentiert, und Status 6 bei `zwrt_led` warnt weiterhin |
| Sicherheit und Datenschutz | C | Gute TLS-Voreinstellungen, Schwärzung und typisierte Fehler. Passwort-Duplikat (S-2), aufgezeichnete GNSS-Daten (S-8). Wiederholung von Schreibvorgängen (S-3) in PR #42 behoben. |
| Home-Assistant-Compliance | B | Die meisten Regeln der Qualitätsskala im Code erfüllt. Lücken bei Gerätemodell, Ausnahmeabbildung und Benennung. |
| Tests und Verifikation | B | 682 Tests und 621 Subtests auf `6a0e855` bestanden, 99,86 % Coverage, strikte Typisierung. Kein HA-Harness. Gemockte Tests für S-1, S-3, S-4 ergänzt; #34 nur für die drei `uci.get`-Schlüssel abgedeckt. |
| Dokumentation | B | README, ARCHITECTURE und CHANGELOG sind ausführlich und ehrlich. Vor diesem Dokument keine API-Referenz. |
| Performance und Last | B | Begrenzte Intervalle, Batching, eine Anfrage je Zyklus beim schnellen Poll. SMS hält die Sperre bis zu 21 s. |
| Wartbarkeit | C | Konsistente Muster, aber monolithisches Modul, doppelte Tabellen und Namensreste |
| Release und CI | A | CI-Schranken für Lint, Format, Typen, Tests, Coverage-Untergrenzen, HACS-Validierung, hassfest, fixierte Actions, Prüfung Tag gegen Manifest |
| **Gesamt** | **C** | Solide Basis bei Tests, CI und Dokumentation. Drei P1-Defekte in Login- und Schreibpfaden (S-1, S-3, S-4) senkten die Note zum Prüfzeitpunkt; sie sind in den PRs #40 bis #42 behoben (gemockte Tests, Gerät nicht geprüft). #34 ist teilweise behoben. Die Note wird hier nicht neu vergeben; eine Neubewertung braucht einen Gerätetest. |

## 13. Gap-Analyse

| Nr. | Erwartet | Ist | Lücke | Priorität |
| --- | --- | --- | --- | --- |
| G-1 | Login kehrt nach TCP-Reset in begrenzter Zeit zurück oder schlägt fehl | Behoben in PR #40 (S-1, #37 geschlossen); Gerät nicht geprüft | Erneut eintretende Sperre behoben. Keine Login-Zeitgrenze über das 10-s-Anfrage-Timeout hinaus | P1, geschlossen |
| G-2 | Transportfehler sind keine Authentifizierungsfehler | Behoben in PR #41 (S-4, #38 geschlossen); Gerät nicht geprüft | Fehlerabbildung in zte_api.py:816-819 (behoben) | P1, geschlossen |
| G-3 | Schreibanfragen werden nach unklaren Fehlern nicht wiederholt | Behoben in PR #42 (S-3, #39 geschlossen); Gerät nicht geprüft | Standard-Wiederholungsflag im Aktionspfad (behoben) | P1, geschlossen |
| G-4 | Klassifizierung optionaler Aufrufe ist für bekannte Status vollständig | Teilweise: PR #35 (gemergt) deckt die drei `uci.get`-Aufrufe ab. Status 6 für `zwrt_led` bleibt WARNING (#34 geschlossen) | Allowlist für `zwrt_led` weiterhin unvollständig | P2 (Rest) |
| G-5 | Die Bedeutung der ubus-Statuscodes ist dokumentiert | Keine Tabelle im Repository | Dokumentation (Lücke) | P2 |
| G-6 | Passwort nur einmal gespeichert | In `data` und `options` (S-2) | Schreibpfade von Optionen und Rekonfiguration | P2 |
| G-7 | Recorder-Offenlegung von SMS und Koordinaten ist dokumentiert oder vermieden | Nicht dokumentiert, GNSS im Zustand (S-8) | Dokumentation, optionale Schwärzung | P2 |
| G-8 | Gerätemodell auf der Geräteseite angezeigt | Nicht gesetzt (Abschnitt 5.1) | Feld im Geräteregister | P3 |
| G-9 | Einheitliche Benennung | Präfix `ZteNg` bleibt (TD-2) | Refactoring | P3 |
| G-10 | Eine einzige Quelle für Bandtabellen | Doppelt (TD-3) | Refactoring | P3 |
| G-11 | Integrationstests mit Home Assistant in der CI | Nicht vorhanden, Live-Tests nur optional | Test-Harness | P3 |
| G-12 | Tests für jedes Risiko aus Abschnitt 7 | Vorhanden für S-1, S-3, S-4 und für Status 6 bei `uci.get` main_2g (INFO); der Test für Status 6 bei `zwrt_led` hält den WARNING-Rest fest. Kein INFO-Test für main_5g und common_config | Regressionstests | P2 (Rest) |
| G-13 | Modellliste konsistent zwischen Code, README und Tests | `MC8830` nur in Code und Tests (Abschnitt 15) | Dokumentation und Identitätsregel | P2 |
| G-14 | Deklarierte Abhängigkeiten passen zu den Importen | `cryptography` nicht deklariert | Entscheidung im Manifest | P3 |
| G-15 | Sitzungsdauer und Neustart-Wiederherstellung auf einer Live-Installation geprüft | Nicht geprüft (ARCHITECTURE: „does not verify“) | Feldtest | P3 |
| G-16 | Tests laufen auf der CI-Python-Matrix (3.12 und 3.13) | In der CI. In dieser Prüfung nicht ausgeführt (nur 3.15). | Verifikation | P3 |

## 14. Auditor-Bericht und Roadmap

### 14.1 Zusammenfassung

Die Integration ist für ein Community-Projekt gut strukturiert. Ihre Qualitätsschranken (Lint, Format, strikte Typisierung, 682 Tests, 99,86 % Coverage, HACS- und hassfest-Workflows) liegen über dem Durchschnitt, und die Dokumentation ist ehrlich über ihre Grenzen. Die Prüfung hat **drei P1-Defekte in den Login- und Schreibpfaden** gefunden, die mit einem Prüfskript und gemocktem Transport nachstellbar sind (keine Gerätetests), sowie **einen Fehler (#34)**. Die drei P1-Defekte sind in den PRs #40 bis #42 mit gemockten Regressionstests behoben. #34 ist teilweise in PR #35 behoben; der Rest bei `zwrt_led` bleibt. Die Gesamtnote war zum Prüfzeitpunkt **C** und steigt auf **B**, sobald die Behebungen am Gerät bestätigt sind.

### 14.2 Befunde nach Priorität

| ID | Priorität | Befund | Korrekturrichtung | Regressionstest |
| --- | --- | --- | --- | --- |
| S-1 (#37) | P1, **behoben in PR #40** | Login betritt `_auth_lock` nach einer 104 erneut und hängt (behoben) | Keine erneute Anmeldung aus dem Login heraus erzwingen. Bei 104 während des Logins einen Transportfehler auslösen oder den Login einmal außerhalb der Sperre wiederholen. Eine Zeitgrenze um den Login setzen. | Reset auf `web_login_info` und `web_login` mocken. Prüfen, dass der Login innerhalb einer Grenze einen Transportfehler auslöst. |
| S-3 (#39) | P1, **behoben in PR #42** | Schreibaktionen werden nach 104 wiederholt (behoben) | `retry_on_connreset_104=False` im Aktionspfad setzen, wie es Firmware- und SMS-Pfad tun. Das Ergebnis als unklar melden. | Reset auf `device_reboot` mocken. Prüfen, dass der Aufruf genau einmal gesendet wird. |
| S-4 (#38) | P1, **behoben in PR #41** | Transportfehler bei `web_login` wird zu `ZteAuthError` (behoben) | Bei einem Fehler von `web_login` mit `kind: transport` oder ohne Router-Fehlercode einen Transportfehler auslösen, nicht `ZteAuthError`. `ZteAuthError` nur bei Ablehnung durch den Router behalten. | Timeout bei `web_login` löst einen Nicht-Auth-Fehler aus. Ablehnung durch den Router löst weiterhin `ZteAuthError` aus. |
| #34 (PR #35 gemergt, Issue geschlossen) | P1, **teilweise behoben** | Status 6 bei optionalem `uci.get` ist bei jedem Poll eine WARNING. PR #35 deckt die drei `uci.get`-Aufrufe ab; `zwrt_led.get_ODU_switch_state` bleibt bei Status 6 eine WARNING (offener Rest) | Allowlist behalten, aber je Schlüssel begrenzen, oder optionalen Status in ein Flag je Aufruf überführen wie in `ha-zte-ng-router`. Status 6 nicht global zulassen. Die Bedeutung von Status 6 am Router prüfen, bevor er in eine Schlüsselliste aufgenommen wird. | Status 6 für `wireless/main_2g` ist einmal INFO. Status 6 für `zwrt_led` (Optionsliste, nicht auf der Status-6-Liste) bleibt WARNING. (Wie im Issue gefordert; der zweite Fall ist durch test_batch_logging.py:92 abgedeckt.) |
| S-2 | P2 | Passwort in `data` und `options` | Passwort nur in `data` speichern. Beim Speichern von Optionen oder Rekonfiguration aus `options` entfernen. Bestehende Einträge migrieren. | Optionen und Rekonfiguration schreiben `CONF_PASSWORD` nicht in options. |
| S-8 | P2 | Recorder-Offenlegung und GNSS-Zustand | Recorder-Verhalten und Ereignisnutzlast dokumentieren. GNSS-Koordinaten als Zustand oder Attribut bewusst festlegen oder optional machen. | Dokumentation. Optionaler Test, dass GNSS-Sensoren Diagnose sind. |
| G-13 | P2 | Modellliste `MC8830` | Bestätigen oder entfernen. README-Liste und Identitätsregel konsistent halten. | Test in test_translation_completeness.py deckt die Modellliste in beiden Quellen ab. |
| S-5 | P2 | HTTP legt abgeleitete Zugangsdaten offen | Die UI warnt, wenn HTTP aktiviert wird (die Option warnt bereits im Log). | Config-Flow-Test für den Warntext. |
| S-9 | P3 | Prüfung abgeschaltet | Im Optionsfluss stärker warnen. | Config-Flow-Test. |
| S-10 | P3 | Keine Bestätigung für Neustart | Optionale Bestätigung über die HA-UI. Für Automationen dokumentieren. | Dokumentation. |
| TD-1 | P3 | Monolithisches `zte_api.py` | In Transport, Protokoll, Normalisierung, Aktionen, SMS und Clients aufteilen, schrittweise, mit Tests vor und nach. | Coverage unverändert. |
| TD-2 | P3 | Präfix `ZteNg` | Klassen und Aliase in einem Commit umbenennen. | Tests. |
| G-14 | P3 | `cryptography` nicht deklariert | Entscheiden, ob es in `manifest.json` deklariert wird, oder die Abhängigkeit von Home Assistant dokumentieren. | Importtest. |
| G-15 | P3 | Keine Live-Prüfung von Neustart und Sitzungsablauf | Feldtest mit festgelegtem Vorgehen planen. | Protokollierte Nachweise in ARCHITECTURE. |

### 14.3 Roadmap

**Phase 1 (P1), vor dem nächsten stabilen Release.** Die Punkte 1 bis 4 sind erledigt oder teilweise erledigt (siehe unten).

1. S-1 beheben (erneut eintretende Login-Sperre und fehlende Zeitgrenze, Issue #37) und einen Regressionstest mit gemocktem Reset ergänzen. **Erledigt** in PR #40 (Issue #37 geschlossen); Gerätetest offen.
2. S-3 beheben (keine Wiederholung von Schreibvorgängen nach 104, Issue #39) und einen Test je Schreibaktionstyp ergänzen. **Erledigt** in PR #42 (Issue #39 geschlossen) mit einem Regressionstest; ein Test je Schreibaktionstyp ist noch offen.
3. S-4 beheben (Transportfehler bei der Anmeldung ist kein Auth-Fehler, Issue #38) und Tests für Timeout und Reset ergänzen. **Erledigt** in PR #41 (Issue #38 geschlossen); der Timeout-Test ist ergänzt, der Reset beim Login ist über Punkt 1 abgedeckt.
4. #34 wie im Issue beschreiben beheben, plus Test je Schlüssel. **Teilweise erledigt** in PR #35 (Issue #34 geschlossen); offen sind die Klassifizierung von Status 6 für `zwrt_led` und der Test je Schlüssel. Status 6 vor der Klassifizierung mit den vorhandenen `tools/` (nur lesend) am Router prüfen. Die Bedeutung bis zur Verifikation als (unbelegt) kennzeichnen.
5. Vollständiges Gate ausführen: Ruff, Format-Prüfung, Mypy strict, Testsuite mit Coverage-Untergrenzen, Python 3.12 und 3.13.

**Phase 2 (P2), nächste Minor-Version.**

6. S-2 beheben (einzige Speicherstelle für das Passwort), mit Migration bestehender Einträge.
7. Recorder-Verhalten für das SMS-Ereignis und die GNSS-Sensoren dokumentieren (S-8). Über Attribut oder Zustand bei Koordinaten entscheiden.
8. Den Modelleintrag `MC8830` entscheiden (G-13).
9. Für HTTP eine klare Warnung in der UI anzeigen (S-5).
10. Einen Home-Assistant-Test für Setup und Unload mit einem Fake-Router ergänzen, um den Lebenszyklus des Config-Eintrags abzudecken (G-11, erster Schritt).

**Phase 3 (P3), Wartung.**

11. Das Präfix `ZteNg` umbenennen (TD-2) und doppelte Bandtabellen entfernen (TD-3).
12. `zte_api.py` (TD-1) und die Wertextraktion der Sensoren (TD-11) aufteilen.
13. Die Abhängigkeit `cryptography` entscheiden (G-14).
14. Das Gerätemodell setzen (G-8).
15. Einen Feldtest für Neustart-Wiederherstellung und Sitzungsablauf planen (G-15).

### 14.4 Urteil

Die Integration ist für ihren Zweck brauchbar und gut getestet. Die Defekte bei Reset während des Logins und bei wiederholten Schreibvorgängen sind im Code behoben und durch gemockte Tests abgedeckt (PRs #40 und #42). Bevor sie für unbeaufsichtigten Betrieb als stabil beworben wird, braucht der behobene Pfad einen Gerätetest, und der Rest von Status 6 bei `zwrt_led` muss entschieden werden.

## 15. Offene Fragen (unbelegt)

1. **Bedeutung der ubus-Statuscodes** außer 0, insbesondere Status 6 (RE-6, #34, PR #35 gemergt, Rest bei `zwrt_led`). Das Repository hat keine Tabelle.
2. **Dauer der Sitzung** und Verhalten nach einem Router-Neustart (ARCHITECTURE: „not verified“).
3. **Modell `MC8830`.** Es erscheint in der Identitätsregel (zte_api.py:478) und in Testfixtures, nicht in der README. Ob es ein reales Modell ist, ist (unbelegt).
4. **Modelle MC801A, MC888, MC889** haben im Code keine Identitätsregel und kein Testfixture für ihr SMS-Profil. Ihr Verhalten ist (unbelegt).
5. **Hardware G51F und MC7510.** AES-GCM-SMS ist nur mit synthetischen Fixtures getestet (RE-5).
6. **Recorder-Verhalten** für die Ereignisnutzlast `zte_5g_router_sms_received` und die GNSS-Sensorzustände hängt von der Konfiguration von Home Assistant ab und liegt außerhalb des Repositorys (S-8).
7. **Zeitformat beim SMS-Versand** (RE-22). Auswirkung von Stunden gegenüber Viertelstunden auf das Gerät ist (unbelegt).
8. **Ob der Router Weiterleitungen** bei UBUS-Anfragen auslöst. aiohttp folgt Weiterleitungen standardmäßig. Das Repository sagt dazu nichts (unbelegt).
9. **Abweichung der Coverage** in der zweiten Nachkommastelle zwischen CHANGELOG und dieser Prüfung ist nicht mehr offen. Beide Angaben entsprechen 99,86 % (Abschnitt 9.1).
10. **Ob GoForm heute bei einem Modell der Liste funktioniert.** Der Beleg sind nur Commit-Nachrichten zu G5C (RE-18).

## 16. Quellen

| Quelle | Pfad oder Referenz | Verwendet für |
| --- | --- | --- |
| Integrationscode | `custom_components/zte_5g_router/*.py` (Basis `1fd8608`; Zeilenverweise von `zte_api.py` auf `6a0e855` aktualisiert) | Gesamtes Verhalten, Zeilenverweise |
| Metadaten | `manifest.json`, `hacs.json`, `metadata.json`, `const.py`, `strings.json`, `translations/`, `icons.json` | Paketierung, Voreinstellungen, Bezeichnungen |
| Tests | `tests/*.py`, `tests/integration/test_real_router.py` | Abdeckung, Erwartungen |
| Prüflauf | Testsuite, Ruff, Mypy in einer venv außerhalb des Repositorys | Abschnitt 9 |
| Probe | Skript außerhalb des Repositorys, gemockter Transport | S-1, S-3, S-4, Klassifizierung von #34 |
| Dokumentation | `README.md`, `ARCHITECTURE.md`, `CHANGELOG.md`, `quality_scale.yaml`, `instructions/*.md` | Kompatibilität, Entwurf, Historie, Selbstprüfung |
| CI und Release | `.github/workflows/ci.yml`, `validate.yaml`, `hassfest.yml`, `release-zip.yml`, `dependabot.yml`, `pyproject.toml`, `requirements_test.txt` | Schranken und Abhängigkeiten |
| Issues und PRs | `Ebenhoeh80/zte-G5TS`, Stand 2026-12-03: Issues #34, #37 (S-1), #38 (S-4), #39 (S-3) geschlossen; PRs #35, #40, #41, #42 gemergt. #34 ist teilweise behoben (Status 6 bei `zwrt_led` offen) | RE-6, G-4, S-1, S-3, S-4 |
| Git-Historie | `git log` von `origin/main` | Lessons Learned |
| Vergleich | `C:\Users\ebenh\OneDrive\Coding\ha-zte-ng-router`, Commit `8d64d3a` (nur lesend) | Abschnitt 2.7 |

**Nicht als Quelle genutzt:** Live-Router-Ausgaben, Zugangsdaten, Sitzungsdaten und persönliche Router-Daten. Keines davon wurde für dieses Dokument aufgerufen.
