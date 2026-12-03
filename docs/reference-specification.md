# ZTE 5G Router Integration: Reference Specification

[English](reference-specification.md) · [Deutsch](reference-specification.de.md)

| Item | Value |
| --- | --- |
| Integration | `zte_5g_router`, displayed as "ZTE 5G Router (G5TS fork)" |
| Version under review | 2.5.0 (`custom_components/zte_5g_router/manifest.json`, `CHANGELOG.md`) |
| Code baseline | `origin/main` commit `1fd8608` (merge of PR #32) |
| Review date | 2026-12-03 |
| Scope | Documentation only. This specification does not change code, tests or configuration. |
| Other integration (comparison only) | `ha-zte-ng-router`, domain `zte_ng_router`, maintainer `rosenrot00`, version 2026.11.2. It is a different project and is referenced only where it helps the comparison. |

## Contents

- [0. How to read this document](#0-how-to-read-this-document)
- [1. Executive summary](#1-executive-summary)
- [2. Architecture](#2-architecture)
- [3. Router API reference (UBUS JSON-RPC and GoForm)](#3-router-api-reference-ubus-json-rpc-and-goform)
- [4. Reverse-engineering findings](#4-reverse-engineering-findings)
- [5. Device model and entity mapping](#5-device-model-and-entity-mapping)
- [6. Home Assistant compliance](#6-home-assistant-compliance)
- [7. Security and privacy](#7-security-and-privacy)
- [8. Performance and API load](#8-performance-and-api-load)
- [9. Test analysis](#9-test-analysis)
- [10. Lessons learned](#10-lessons-learned)
- [11. Maintainer knowledge](#11-maintainer-knowledge)
- [12. Quality rating (A to E)](#12-quality-rating-a-to-e)
- [13. Gap analysis](#13-gap-analysis)
- [14. Auditor report and roadmap](#14-auditor-report-and-roadmap)
- [15. Open questions (unbelegt)](#15-open-questions-unbelegt)
- [16. Sources](#16-sources)

## 0. How to read this document

- **Source references.** `file:line` points to the baseline commit. Tags: `[CODE]` integration source, `[TEST]` test file, `[DOC]` README, ARCHITECTURE, CHANGELOG or `instructions/`, `[ISSUE #34]` open issue, `[GIT]` commit, `[CMP]` comparison with `ha-zte-ng-router`, `[RUN]` a run performed during this review.
- **Confidence.** **High**: visible in code or tests, or reproduced in a run. **Medium**: consistent across code and documentation, but not verified on hardware. **Low**: inferred, or present in one non-authoritative source only.
- **`(unbelegt)`** means no repository source establishes the point. **Lücke** marks a known gap.
- **Placeholders.** Router address `<router>`, password `<password>`, session token `<ubus_rpc_session>`. The specification contains no IP addresses, MAC addresses, serial numbers, cookies or session data.
- **Review run.** The test suite, Ruff, the format check and Mypy strict were executed on the baseline in a temporary environment outside the repository (Section 9). A probe script outside the repository reproduced three login and write paths with a mocked transport (probe script, mocked transport, not a device test; Section 7, findings S-1 / issue #37, S-3 / issue #39, S-4 / issue #38). No live router or Home Assistant instance was used.

## 1. Executive summary

**Purpose.** The integration is a local Home Assistant custom integration (HACS category `integration`, `integration_type: hub`, `iot_class: local_polling`, no cloud access) [CODE manifest.json; DOC README "Security and privacy"]. It reads status and statistics from ZTE 4G/5G routers through the router's own web-UI API and exposes them as sensors, switches, buttons and text entities. Writes are limited to a defined set of router actions (Section 3.5).

**Supported devices and firmware.**

| Item | Status | Evidence |
| --- | --- | --- |
| Models listed as compatible | G5TS, G5TC, G5C, G5 Max, G5 Ultra, MC801A, MC888, MC889, G51F, MC7510 | `[DOC]` README "Compatibility" |
| Live-verified model | G5TS only, firmware `BD_MEDDEG5TSV1.0.0B07`, live probe 2026-11-03, HA 2026.11.2 check 2026-11-24 | `[DOC]` ARCHITECTURE.md "Root-cause status", "Update 2026-11-24" |
| SMS profile by model in code | AES-GCM for G51F and MC7510; plain for G5TC, MC8830, G5TS, G5C, G5 MAX and G5 ULTRA | `[CODE]` zte_api.py:466-481 |
| Models without identity rule in code | MC801A, MC888, MC889 (Lücke: the SMS profile for them is detected at runtime only) | `[CODE]` zte_api.py:466-481 |
| Model `MC8830` | Present in code and tests, not in the README list (Lücke, Section 15) | `[CODE]` zte_api.py:478; `[TEST]` test_api_coverage.py:537 |
| Firmware compatibility matrix | (unbelegt). No version table exists. Protocol selection is capability-based, not version-based. | `[DOC]` ARCHITECTURE.md "Router transport and protocol" |

**Protocols.** UBUS JSON-RPC at `/ubus/` is the primary protocol. GoForm (`/goform/...`) is a fallback that is used only when UBUS is reported as unsupported. It is not used after any other error [CODE zte_api.py:731-762; DOC ARCHITECTURE.md "External protocol comparison", item 3].

**Features.**

- 77 sensor definitions: LTE and NR signal, serving cell, bands and bandwidth, WAN status, traffic and data-limit counters, SMS counters, CPU/RAM, temperatures, firmware state, GNSS.
- 8 switches: LED, Wi-Fi master, Wi-Fi 2.4 GHz, Wi-Fi 5 GHz, mobile data, pause polling (5 minutes), LTE cell lock, NR cell lock.
- 4 buttons: restart, send SMS, check for firmware update, start firmware update.
- 3 text entities: LTE cell lock input, NR cell lock input, SMS compose buffer.
- Optional device tracker for WLAN and LAN clients (off by default).
- Event `zte_5g_router_sms_received` for each newly received SMS.
- Config flow with live login check, reauth, reconfigure, options, one repair issue, redacted diagnostics.

**Maturity.** Stable release 2.5.0 (2026-11-24) [CHANGELOG]. The project's own quality-scale audit lists 43 rules as `done`, 11 as `exempt` and none as `todo` [CODE quality_scale.yaml]. In this review the test suite passes (677 tests, 619 subtests, 99.86 % coverage), and Ruff and Mypy strict are clean [RUN]. Two issues found in this review affect the stable line (S-1 and S-3, Section 7): a hang during login after a TCP reset, and a replay of write actions after a TCP reset. Overall grade: **C** (Section 12).

**Key findings** (details in Sections 7 and 14).

1. **Login hang after TCP reset (S-1, P1, issue #37).** A TCP reset (errno 104) during the login sequence makes the login wait forever on a lock that the same task already holds. Reproduced with a mocked transport [RUN] (probe script, not a device test). No timeout exists in the integration for this case.
2. **Transport failure reported as authentication failure (S-4, P1, issue #38).** A timeout during `web_login` is raised as `ZteAuthError`. This triggers the reauth flow and the `invalid_auth` error in the config flow [RUN] (probe script, not a device test).
3. **Write actions are replayed after a TCP reset (S-3, P1, issue #39).** In the probe script the restart write was sent twice after reset 104 [RUN] (probe script, not a device test). The LED, Wi-Fi, mobile-data and cell-lock writes use the same code path (zte_api.py:2050), so they are affected by the same code, although they were not run separately. SMS and firmware writes do not have this behavior.
4. **Issue #34 (open, P1, bug).** A status-6 reply to an optional `uci.get` is logged as WARNING on every poll. The classification cause is confirmed in code. The meaning of status 6 is not documented (Section 4, RE-6).
5. **Password held in two places (S-2, P2).** The password can be stored in `entry.data` and in `entry.options`.
6. **Structure (P3).** `zte_api.py` is one module of 2,929 lines. Several classes still carry the upstream prefix `ZteNg` (for example `ZteNgRouterConfigEntry`, `ZteNgRouterSensor`).

## 2. Architecture

### 2.1 Components and modules

| Module | Lines | Layer | Responsibility |
| --- | --- | --- | --- |
| `__init__.py` | 261 | Lifecycle | Setup and unload, two coordinators, `runtime_data`, SMS event firing, identity migration, firmware `sw_version`, options reload listener (`__init__.py:95-261`) |
| `config_flow.py` | 529 | UI | `user`, `reauth`, `reauth_confirm`, `reconfigure`, options flow, live login check in `_async_validate_login` (`config_flow.py:91-139`) |
| `const.py` | 27 | Configuration | Option keys, defaults and limits |
| `coordinator.py` | 62 | Coordination | `ZteDataUpdateCoordinator`: one ERROR when the router becomes unavailable, one INFO on recovery |
| `zte_api.py` | 2,929 | Adapter and transport | HTTP sessions, UBUS and GoForm login, JSON-RPC calls and batches, normalisation into one dictionary, actions, SMS, cell lock, client snapshots |
| `identity.py` | 118 | Domain | MAC and identifier normalisation, unique-ID construction, migration and other-router guard |
| `entity.py` | 27 | Shared | `device_info()` and `entity_unique_id()` |
| `sensor.py` | 1,160 | Entity | 77 `SENSOR_DEFS`, value extraction `_extract_value`, timestamp stabilisation |
| `switch.py` | 571 | Entity | Action switches, pause switch, cell-lock switches |
| `button.py` | 172 | Entity | Restart, SMS send, firmware check and start |
| `text.py` | 228 | Entity | Cell-lock inputs and SMS compose buffer |
| `device_tracker.py` | 282 | Entity | Optional client tracking with absence grace period |
| `sms_events.py` | 45 | Domain | Detection of new incoming SMS (inbox tags 0 and 1) |
| `repairs.py` | 77 | UI | Repair issue `auth_failed` and its fix flow |
| `diagnostics.py` | 76 | Support | Redacted diagnostics |
| `strings.json`, `translations/en.json`, `translations/de.json`, `icons.json` | | i18n | Labels, errors and icons |
| `manifest.json`, `hacs.json`, `metadata.json` | | Packaging | Metadata; `manifest.json` has an empty `requirements` list |

### 2.2 Layers

```text
+--------------------------------------------------------------+
| Entities        sensor  switch  button  text  device_tracker |
+--------------------------------------------------------------+
| Coordination    coordinator.py (slow, fast), __init__.py      |
+--------------------------------------------------------------+
| Adapter         zte_api.py: normalise, lock, retry, classify  |
+--------------------------------------------------------------+
| Transport       aiohttp sessions: UBUS POST, GoForm GET/POST  |
+--------------------------------------------------------------+
| Router          web UI API of the ZTE router (HTTPS or HTTP)  |
+--------------------------------------------------------------+
| Support         identity, sms_events, repairs, diagnostics    |
+--------------------------------------------------------------+
```

Entities never talk to the router. Platforms read `coordinator.data` and call the API only for writes (`[CODE]` switch.py, button.py, text.py, `[DOC]` ARCHITECTURE.md "Entity platforms").

### 2.3 Data flow

```mermaid
flowchart LR
    R[(Router web API)] -->|JSON-RPC over /ubus/| A[ZteRouterApi]
    R -->|GoForm fallback| A
    A -->|normalised dict| S[Slow coordinator]
    A -->|fast dict| F[Fast coordinator]
    S --> E1[sensor, switch, button, text]
    F --> E2[sensor for FAST_SENSOR_KEYS]
    S --> T[device_tracker, if enabled]
    S --> M[identity migration]
    S --> SMS[sms_events]
    SMS --> EV[(zte_5g_router_sms_received event)]
    E1 -->|write action| A
    T -->|absence grace| E3[tracker entities]
```

The API object is shared by both coordinators and by all write paths. `_request_lock` serialises polls and writes. `_auth_lock` serialises logins [CODE zte_api.py:260-263].

### 2.4 Sequence diagrams

**A. Setup with live login (config flow and first refresh).**

```mermaid
sequenceDiagram
    participant U as User
    participant CF as Config flow
    participant A as ZteRouterApi
    participant R as Router
    U->>CF: URL, password, intervals
    CF->>CF: validate origin-only URL, HTTP opt-in, fingerprint
    CF->>A: async_login
    A->>R: POST ubus web_login_info (session zeros)
    R-->>A: zte_web_sault
    A->>R: POST ubus web_login (derived hash)
    R-->>A: ubus_rpc_session
    A->>R: POST web_crt_get, then web_http_enstr_set (RSA key exchange)
    A-->>CF: ok, or invalid_auth or cannot_connect
    CF-->>U: entry created, or error in form
```

**B. Poll cycle (defaults: slow 60 s, fast 5 s).**

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as ZteRouterApi
    participant R as Router
    C->>A: async_update_all (slow) or async_update_fast (fast)
    A->>A: acquire _request_lock
    A->>R: POST batch core (14 calls, Z-Mode 1)
    A->>R: POST batch monthly (3 calls)
    A->>R: POST batch firmware and GNSS (2 calls, Z-Mode 0)
    A->>R: POST batch SMS (2 calls, Z-Mode 0)
    A->>R: POST batch network clients (optional, Z-Mode 0)
    R-->>A: per-call results
    A->>A: log classified failures (core, monthly, sms), normalise, release lock
    A-->>C: dict, or UpdateFailed, or ConfigEntryAuthFailed
```

**C. Write action with session expiry (-32002) and TCP reset (104).**

```mermaid
sequenceDiagram
    participant E as Switch or button
    participant A as ZteRouterApi
    participant R as Router
    E->>A: async_execute_action_def
    A->>A: acquire _request_lock
    A->>R: POST call (write)
    alt session expired, error -32002
        R-->>A: error -32002
        A->>A: mark stale, force re-login, retry once
        A->>R: POST call (write, retry)
    else TCP reset 104
        A->>A: mark stale, force re-login, retry once (also for writes, S-3)
        A->>R: POST call (write, replay)
    end
    R-->>A: result [0, payload]
    A-->>E: True, or False (switch raises HomeAssistantError, button logs WARNING)
```

**D. GoForm fallback decision.**

```mermaid
sequenceDiagram
    participant A as ZteRouterApi
    participant R as Router
    A->>R: POST ubus web_login_info
    alt error -32601 or HTTP 404, 405, 501, or no salt in reply
        R-->>A: unsupported
        A->>R: GET index.html (cookie session)
        A->>R: GET goform cmd LD
        A->>R: POST goform LOGIN (hash with LD)
        Note over A: mode goform, no UBUS calls
    else any other error
        R-->>A: error
        A-->>A: raise, no GoForm attempt
    end
    Note over A: TCP reset 104 on web_login_info hangs in the login (S-1, issue #37), not shown
```

**E. SMS send.**

```mermaid
sequenceDiagram
    participant B as Send SMS button
    participant A as ZteRouterApi
    participant R as Router
    B->>A: async_send_sms (number, text)
    A->>A: acquire _request_lock, ensure login
    A->>A: build payload, encrypt if profile is aes_gcm
    A->>R: POST zwrt_wms zte_libwms_send_sms (no retry on 104)
    R-->>A: accepted or error
    Note over A: -32002 on send: re-login, rebuild payload, send once more
    loop up to 20 times, 1 s apart
        A->>R: POST zwrt_wms_get_cmd_status (sms_cmd 4)
        R-->>A: result 3 success, 2 failure, other pending
    end
    A-->>B: True, False, or ValueError on invalid input
```

### 2.5 Design decisions

| ID | Decision | Rationale | Source |
| --- | --- | --- | --- |
| DD-1 | Entry `unique_id` = router WLAN MAC (since 2.4.0); legacy URL-based IDs are migrated in place | A new IP address must not create a duplicate entry | `[CODE]` identity.py, `__init__.py:233-247`; `[CHANGELOG]` 2.4.0 |
| DD-2 | Entity unique IDs and device identifier use the entry ID, not the MAC | Entity IDs, areas and statistics survive reconfiguration | `[CODE]` entity.py; `[DOC]` ARCHITECTURE.md |
| DD-3 | Two coordinators (slow and fast) share one API object and one request lock | Fast throughput polling without a second session | `[CODE]` `__init__.py:175-194`, zte_api.py:260-263 |
| DD-4 | Dedicated `aiohttp` session with `CookieJar(unsafe=True)`, not Home Assistant's shared session | Router write ACLs depend on the router cookie; a pinned TLS connector is needed | `[CODE]` zte_api.py:246-254; `[CODE]` quality_scale.yaml `inject-websession` |
| DD-5 | HTTPS with certificate verification is the default; SHA-256 fingerprint pinning is optional; HTTP needs an explicit opt-in | Secure default, self-signed routers still supported | `[CODE]` zte_api.py:200-236, 282-286; `[DOC]` README |
| DD-6 | UBUS is primary; GoForm is used only when UBUS is explicitly unsupported | Earlier versions masked TLS errors by falling back to GoForm | `[DOC]` ARCHITECTURE.md "Root-cause status"; `[CODE]` zte_api.py:731-762 |
| DD-7 | SMS sender and text never appear in entity state or attributes; an event carries them | State and attributes are stored by the recorder and readable by all users | `[CODE]` sms_events.py:1-6, sensor.py:1153-1155; `[GIT]` c1008f6 |
| DD-8 | A client counts as absent only after both client lists are read completely | A partial snapshot cannot prove absence | `[CODE]` device_tracker.py:56-122; zte_api.py:2394-2410 |
| DD-9 | Successful switch and cell-lock writes update state optimistically without an immediate poll | Faster UI feedback; a refresh is requested only when no optimistic update is possible | `[CODE]` switch.py:259-287 |
| DD-10 | Firmware check only queries; installation is an explicit button and only for ready states | No unrequested download or installation | `[CODE]` zte_api.py:2148-2206; `[TEST]` test_router_features.py:365-399 |
| DD-11 | Pause polling for 5 minutes returns cached data and re-logs in when resumed | Browser logins invalidate the router session | `[CODE]` switch.py:364-446; `[GIT]` e72b87a |
| DD-12 | All entities use one shared `DeviceInfo` per entry, manufacturer ZTE | One device page per router | `[CODE]` entity.py |
| DD-13 | Cell-lock switch finds its companion text entity through the entity registry, using the unique ID | Avoids hard-coded entity IDs | `[CODE]` switch.py:493-512 |
| DD-14 | Device trackers use normalised MAC addresses and are disabled by default | Privacy, and the registry should not grow by default | `[CODE]` device_tracker.py:203-223 |

### 2.6 Dependencies

| Dependency | Kind | Declared | Use |
| --- | --- | --- | --- |
| Home Assistant core | Runtime | Minimum `2024.11.0` in `hacs.json` | Config entries, coordinators, repairs, registries |
| `aiohttp` | Runtime (through Home Assistant) | Not declared in `manifest.json` (empty `requirements`) | HTTP transport |
| `voluptuous` | Runtime (through Home Assistant) | Not declared | Config-flow schemas |
| `cryptography` | Runtime, imported lazily | Not declared in `manifest.json`; listed in `requirements_test.txt`. Commit `[GIT]` fa807a9 is titled "remove cryptography dependency"; its scope was not inspected (unbelegt). | RSA key exchange and AES-GCM for SMS (zte_api.py:483-526, 828-918) |
| Python | CI matrix 3.12 and 3.13; Ruff `target-version` py312; Mypy `python_version` 3.13 | `[CODE]` ci.yml, pyproject.toml | |
| Dev tooling | `pytest>=9.2,<10`, `pytest-cov`, `ruff>=0.17.6,<0.18`, `mypy>=2.4.1,<3` | `[CODE]` requirements_test.txt | Tests and static checks |
| npm and Vite | Dashboard only | `package.json`, `src/`, `index.html` | Simulator in the repository; not in the HACS zip; never connects to a router `[DOC]` ARCHITECTURE.md "Repository boundaries" |

### 2.7 Comparison with `ha-zte-ng-router` (different integration) `[CMP]`

| Aspect | `zte_5g_router` (this repository) | `zte_ng_router` (upstream, different integration) |
| --- | --- | --- |
| Domain, maintainer, version | `zte_5g_router`, codeowners `@rosenrot00` and `@Ebenhoeh80`, 2.5.0 | `zte_ng_router`, codeowner `@rosenrot00`, 2026.11.2 |
| UBUS login | `web_login_info`, then SHA-256 of `SHA256(password).upper() + salt`, then `web_login` | Same challenge family (`zte_web_sault`, `ubus_rpc_session`) |
| Fallback to GoForm | Only when UBUS is explicitly unsupported | Documented in ARCHITECTURE as not suitable for TLS or credential errors |
| Optional-call handling | Hard-coded key set `_OPTIONAL_CORE_BATCH_FAILURES` and allowlist of ubus statuses `{1, 2, 3, 4, 5, 8}` (zte_api.py:1875-1928) | Per-call `"optional": True` flag. Back-off of 3600 s after `-32601`, `-32000`, or ubus status `3, 4, 8` (zte_api.py:1954-1975, 1539-1545 in the upstream file). Optional failures are logged at DEBUG. |
| Relevance to #34 | Status 6 is not in the allowlist | Upstream would not back off on status 6 either (not in `3, 4, 8`), but it does not log optional failures as WARNING |

The comparison is useful for the #34 fix design (Section 14). It is not evidence about the G5TS firmware.

## 3. Router API reference (UBUS JSON-RPC and GoForm)

### 3.1 Transport conventions

| Topic | Behavior | Source |
| --- | --- | --- |
| Base URL | Origin only, for example `https://<router>`. No path, query, fragment or userinfo. Trailing slash removed. | `[CODE]` config_flow.py:56-80; zte_api.py:213 |
| UBUS endpoint | `POST {base}/ubus/?t=<epoch-ms>` (cache-busting query) | zte_api.py:291-293 |
| Body | JSON-RPC 2.0 batch array with one or more `call` objects: `{"jsonrpc":"2.0","id":<n>,"method":"call","params":[<session>,<service>,<method>,<params>]}`. Compact separators. | zte_api.py:1483-1496, 1532, 1724-1731 |
| Session value | Unauthenticated calls use 32 zero characters. Authenticated calls use `ubus_rpc_session` from `web_login`. | zte_api.py:808, 1511 |
| `Z-Mode` header | `"1"` for authenticated calls, `"0"` for login, unauthenticated calls and specific reads (explicit override per call). Batches default to `"1"`. | zte_api.py:1507-1514, 1741 |
| `Z-Tag` header | Name of the ubus method. For `uci.get` it is the UCI config name. | zte_api.py:1519-1526 |
| Other headers | `Content-Type: application/json`, `Accept`, `X-Requested-With: XMLHttpRequest`, `Origin` and `Referer` set to the base URL without userinfo, `User-Agent` set to a fixed value | zte_api.py:272-280, 1517 |
| Timeout | 10 s per UBUS request. 15 s per GoForm request. | zte_api.py:1534, 1747 (`timeout=10`), 955, 1000 |
| Response shape | JSON array. First element is `{"id": n, "result": [status, payload]}` on success, or `{"id": n, "error": {"code", "message"}}`. Status `0` means success. A `result` without a payload is valid. | zte_api.py:1599-1690 |
| TLS | Certificate validation by default. With a fingerprint, `aiohttp.Fingerprint` pins the SHA-256 of the certificate and the CA check is replaced. With `verify_tls: false` validation is off and a warning is logged. | zte_api.py:282-286, 233-236 |
| Session objects | One dedicated `ClientSession` per API object. GoForm uses a second session with its own cookie jar. | zte_api.py:252-254, 923-929 |
| Concurrency | `_request_lock` serialises polls and writes. `_auth_lock` serialises logins. GoForm field reads use a semaphore of 8. | zte_api.py:260-263, 1100 |

### 3.2 Error model

**Result shape.** Every UBUS call returns `{"success": bool, "data": ..., "error": ...}`. Error kinds:

| Condition | Detection | Returned `error` | Classification in the integration |
| --- | --- | --- | --- |
| JSON-RPC error `-32002` | `error.code` | Original error object | Access denied. Re-login and one retry, unless the call disables it (zte_api.py:1627-1659). |
| JSON-RPC error `-32601` (method not found) | `error.code` | Original error object | On `web_login_info` only: unsupported protocol, GoForm fallback (zte_api.py:780-785) |
| Other JSON-RPC error codes | `error.code` | Original error object | WARNING (zte_api.py:1670-1676). Never optional: `_is_optional_batch_failure` returns False for any integer `code` (zte_api.py:1921-1922). |
| ubus status not 0 | `result[0] != 0` | `{"message": "ubus_result_failure", "result": [...]}` for single calls; `{"message": "nonzero_result", "ubus_status": n}` in batches (`ubus_status` only if `result[0]` is an integer) | Single call: the generic path logs nothing (zte_api.py:1686-1690); the action wrapper logs WARNING (zte_api.py:2051-2058). Batch: a `core` call whose key is on the allowlist (`_OPTIONAL_CORE_BATCH_FAILURES`, four keys) is INFO once until the session is marked stale, if the error is not a transport error, has no integer `status` or `code`, and either has no integer `ubus_status` or has one in `{1, 2, 3, 4, 5, 8}`. An error without an integer `ubus_status` (for example `nonzero_result` without a status) is therefore INFO as well, if the key is on the allowlist. Missing responses (error `None`) and all other cases are WARNING (zte_api.py:1864-1867, 1921-1930, 1962-1983). |
| HTTP status 404, 405 or 501 on `web_login_info` | `raise_for_status` | `{"kind": "transport", "status": n}` | Unsupported protocol, GoForm fallback (zte_api.py:785) |
| Other HTTP status | `raise_for_status` | `{"kind": "transport", "status": n}` | Transport failure; session marked stale |
| Timeout, connection error, TLS error | aiohttp exception | `{"kind": "transport", "message": ..., "exception": ...}` | Transport failure; session marked stale |
| TCP reset, errno 104, in the exception chain | `_is_conn_reset_104` | Handled before the generic path | One re-login and one retry (zte_api.py:1556-1582, 1789-1814) |
| Non-JSON body | JSON parse inside the request `try` block (zte_api.py:1543, 1757) | `{"kind": "transport", "message": "router returned invalid JSON"}` | Handled as a transport failure: session marked stale; no retry |
| Empty or non-list JSON | List check (zte_api.py:1599-1602, 1835-1841) | `{"message": "invalid_json"}` | Session marked stale; no retry |
| First item not an object (single call) | zte_api.py:1605-1612 | `{"message": "invalid_response_shape"}` | Session marked stale; no retry. In batches, non-object items are skipped (zte_api.py:1847-1848). |
| Login rejected (`web_login`) | Any failed `web_login` result, including transport errors and HTTP errors (zte_api.py:811-814) | Raised as `ZteAuthError` | Reauth, or `invalid_auth` in the config flow (see S-4, issue #38) |
| GoForm login result not `"0"` | `result` field | Raised as `ZteAuthError` | Same as above |
| GoForm HTML instead of JSON | `content_type` check (raise mode) | `RouterResponseError` | Surfaced as an error message |

**Mapping to Home Assistant.** `ZteAuthError` becomes `ConfigEntryAuthFailed` in both coordinators, which starts the reauth flow. The repair issue `auth_failed_<entry_id>` is created only when the first refresh fails during setup (`__init__.py:196-202`). Any other exception becomes `UpdateFailed` with a safe summary and an ERROR log (`__init__.py:137-173`). Network errors are not `ZteAuthError`, except for the case in S-4. A rejected automatic re-login after `-32002` (Section 3.3) is not reported to the caller as `ZteAuthError`. The exception from `_async_ensure_logged_in(force=True)` is caught and the call returns `{"kind": "transport"}` (single call: zte_api.py:1638-1651; batch: zte_api.py:1773-1786, through the generic `except` path). Reauth therefore starts only on the next poll, when the login itself is rejected and raises `ZteAuthError` (zte_api.py:811-814).

**ubus status codes known to the repository.** The repository does not document a table of ubus status codes (Lücke).

| Status | Meaning | Repository treatment |
| --- | --- | --- |
| `0` | Success | Success (zte_api.py:1681) |
| `1`, `2`, `3`, `4`, `5`, `8` | (unbelegt) | Optional core calls on the allowlist are logged once at INFO. Test evidence: status 4 (test_batch_logging.py:44-55). Status 1, 2, 3, 5 and 8 are in the set but not tested as optional. |
| `6` | (unbelegt) | Not in the status set `{1, 2, 3, 4, 5, 8}`, so logged as WARNING on every poll, also for allowlisted keys (zte_api.py:1924-1928). Issue #34. PR #35 (open) adds status 6 only for the three `uci.get` calls. |
| `99` | (unbelegt) | Test value for an unknown status; not optional (test_api_coverage.py:1611) |

**JSON-RPC error codes known to the repository.** `-32002` (access denied, session expired or missing), `-32601` (method not found, standard JSON-RPC). The upstream integration also uses `-32000` as an unsupported signal `[CMP]`. The meaning of `-32002` is taken from the repository behavior and is not defined in a router document `(unbelegt)`. The exception classes `UnsupportedLoginProtocol`, `RouterResponseError` and `ZteAuthError` all derive from `RuntimeError` (zte_api.py:24-32).

### 3.3 Retry, re-login and session handling

| Situation | Behavior | Maximum retries | Source |
| --- | --- | --- | --- |
| `-32002` on a normal read or write | Mark session stale, force re-login under `_auth_lock`, retry the same call once without further access-denied retries (the 104 flag is passed on). If the re-login fails, a transport error is returned and nothing is retried | 1 | zte_api.py:1627-1659 |
| `-32002` in a batch | Detected per item, only when `retry_on_access_denied=True`. Re-login, then the whole batch is resent once. A failed re-login turns every call into a transport error | 1 | zte_api.py:1759-1790 (re-login failure: 1781-1786) |
| `-32002` on login calls | No retry (`retry_on_access_denied=False`), error is reported | 0 | zte_api.py:777-779, 808-810 |
| `-32002` on a SMS send | Re-login and rebuild the payload once. Ciphertext is not replayed, because the key changes on login. | 1 | zte_api.py:2894-2899 |
| TCP reset 104 on a read or batch | Mark stale, force re-login, retry once with the reset-retry flag off. A failed re-login returns a transport error without retry | 1 | zte_api.py:1556-1582, 1789-1814 |
| TCP reset 104 on a **write action** | Same as above (`retry_on_connreset_104` defaults to True in `_async_execute_ubus_action_locked`) | 1 | zte_api.py:2050, 1556-1582 (see S-3) |
| TCP reset 104 on SMS send | No retry | 0 | zte_api.py:2891 |
| TCP reset 104 on firmware commands | No retry | 0 | zte_api.py:2169 |
| TCP reset 104 during login (`web_login_info`, `web_login`, and `web_crt_get` or `web_http_enstr_set` inside the login) | Force re-login from inside the login that holds `_auth_lock`. The task waits for a lock it already holds: deadlock (S-1, issue #37). | Not applicable, never returns | zte_api.py:1556-1562 with 828-918 |
| Other transport error | Mark session stale. No retry in this call. Next poll logs in again. | 0 | zte_api.py:1587-1597 |
| Invalid JSON or wrong shape (empty or non-list body, non-object item) | Mark session stale, return error (error kind: see 3.2) | 0 | zte_api.py:1599-1607, 1835-1841 |
| Session expiry between polls | Detected by `-32002` or transport error on the next call | see above | `[DOC]` README "Requirements" (single active WebUI session) |
| Browser login during HA operation | `invalidate_session()` drops the session and the GoForm cookie jar | n/a | zte_api.py:1985-2003 |
| Pause polling | Pause switch calls `invalidate_session()` on resume and requests refresh | n/a | switch.py:402-408 |

**Session states** (no secrets logged): `logged_in` (bool), `api_mode` (`ubus` or `goform`), `session_id` present (bool), `http_encryption_key` present (bool). The `login_method` property exposes only the protocol name (zte_api.py:317-320).

**Session lifetime.** The session expiry duration is not measured (unbelegt, `[DOC]` ARCHITECTURE.md "does not verify ... actual session expiration duration").

### 3.4 Batch behavior

- Batches are JSON-RPC arrays. Responses are matched back by `id` (zte_api.py:1846-1867). Missing ids leave the slot as failed.
- A batch has one session. Login is triggered only if the session is missing (zte_api.py:1709-1711).
- Per-call errors do not abort the batch. Each call has its own result (zte_api.py:1844-1869).
- Batches with `retry_on_access_denied=True` resend the complete batch once after re-login.
- Batch names (`batch_name`, shown in debug logs): `core`, `monthly`, `firmware_gnss`, `sms`, `network_clients`. The fast batch has no name.
- `_log_batch_failures` names each failed call as `service.method (failure)` and separates required failures (WARNING) from optional ones (INFO once per key until the session is marked stale) (zte_api.py:1932-1983). Optional classification applies only to the `core` batch. The method is called only for the `core`, `monthly` and `sms` batches (zte_api.py:2553-2555); failures in `firmware_gnss`, `network_clients` and `fast` are not logged through it.

### 3.5 UBUS endpoint catalogue

All calls use the batch and retry rules of Sections 3.3 and 3.4 unless noted. "Z-Mode 0" means an explicit override. Fields are the keys the integration reads from the payload. The router payload is not otherwise documented in the repository (unbelegt beyond the keys used).

#### 3.5.1 Login and encryption (unauthenticated session `0` × 32)

| Method | Purpose | Request | Response fields used | Errors and retry |
| --- | --- | --- | --- | --- |
| `zwrt_web.web_login_info` | Get the challenge salt | `{}`, Z-Mode 0 | `zte_web_sault` (alias `salt`) | `-32601`, HTTP 404/405/501, or missing salt: `UnsupportedLoginProtocol`, GoForm fallback. Other errors: `RuntimeError`. Retry on 104 is enabled (no flag passed), which causes the deadlock (S-1, issue #37). A non-object response: `UnsupportedLoginProtocol`. |
| `zwrt_web.web_login` | Authenticate | `{"password": <hash>}`, Z-Mode 0, no access-denied retry | `ubus_rpc_session` | Any failed result, including transport errors: `ZteAuthError` (S-4, issue #38). Missing `ubus_rpc_session`: `RuntimeError`. Retry on 104 is enabled, which causes the deadlock (S-1). |
| `zwrt_web.web_crt_get` | Get the router's RSA key | `{}`, Z-Mode 0, no access-denied retry | `result` or `crt` (PEM or bare key) | Missing key: encryption is skipped, debug log only |
| `zwrt_web.web_http_enstr_set` | Register the per-session AES key, encrypted with RSA | `{"web_enstr": base64(RSA-PKCS1v1.5(hex key))}`, Z-Mode 1 (session from `web_login`), no access-denied retry | `result` (`failure`, `fail`, `false` mean rejected) | Rejected: warning, login stays valid, SMS encryption unavailable. Exceptions in this step: DEBUG log, login stays valid (zte_api.py:914-918) |

Password hash: `SHA256_HEX_UPPER(SHA256_HEX_UPPER(password) + salt)` (zte_api.py:796-798, `sha256()` at 341-345).

#### 3.5.2 Status reads on the slow coordinator

| Service and method | Purpose | Parameters | Response fields used | Batch and retry notes |
| --- | --- | --- | --- | --- |
| `zte_nwinfo_api.nwinfo_get_netinfo` | Serving cell, signal, bands | none | `network_type`, `network_provider_fullname`, `signalbar`, `rmcc`, `rmnc`, `lte_pci`, `lte_action_channel`, `lte_bandwidth`, `lte_rsrp`, `lte_rsrq`, `lte_snr`, `lte_rssi`, `nr5g_pci`, `nr5g_action_channel`, `nr5g_action_band`, `nr5g_bandwidth`, `nr5g_rsrp`, `nr5g_rsrq`, `nr5g_snr`, `nr5g_rssi`, `nr5g_cell_id`, `lac_code`, `lock_lte_cell`, `lock_nr_cell`, `lte_band_lock`, `gw_band_lock` | Core batch |
| `zwrt_wlan.report` | Wi-Fi state | none | `wifi_onoff`, `RadioOff`, `main2g_ssid`, `main5g_ssid`, `radio2_disabled`, `radio5_disabled` (when present) | Core batch |
| `uci.get` | Wi-Fi master (WebUI source) | `{"config": "wireless", "section": "zte_mbb"}` | `values.wifi_onoff`, `values.lbd`, `values.mlo` | Core batch. Required (not on the optional list). |
| `zwrt_bsp.thermal.get_cpu_temp` | Temperatures | none | `cpuss_temp` and modem temperature keys | Core batch |
| `zwrt_mc.device.manager.get_device_info` | Device, CPU, memory, uptime | none (fast poll: `{"deviceInfoList": ["cpuinfo", "meminfo"]}`) | `cpuinfo`, `meminfo.total`, `meminfo.avaliable` (spelling as in the code, sensor.py:383; fallback `meminfo.available` on the same line; the firmware spelling is explained at sensor.py:377), `device_uptime`, `hightemp_datalimit_status`, `cpuUsage`, `cpu_load`, `cpuload` | Core batch and fast batch |
| `zwrt_zte_mdm.api.get_sim_info` | SIM, modem state, device identity (WLAN MAC) | none | `modem_main_state`, `wlan_mac_address` (identity), others | Core batch. Also used by config flow identity probe. |
| `zwrt_router.api.router_get_status` | WAN state and addresses | none | `mwan_wanlan1_status`, `mwan_wanlan1_wan_ipaddr`, `mwan_wanlan1_ipv6_wan_ipaddr`, `mwan_wanlan1_link_state`, `current_wan_status` (GoForm equivalent `ppp_status`), `lte_connect_status`, `real_time` | Core batch and fast batch |
| `zwrt_router.api.router_get_user_list_num` | Client counts | none | `access_total_num`, `wireless_num`, `lan_num` | Core batch. Counts gate the client snapshot. |
| `uci.get` | Common configuration | `{"config": "zwrt_common_info", "section": "common_config"}` | `values.hardware_version`, `values.wa_inner_version` | Core batch, optional (Section 4, RE-7) |
| `zwrt_led.get_ODU_switch_state` | LED state | `{}` | `switch`, `offtime` | Core batch, optional |
| `uci.get` | Wi-Fi 2.4 GHz section | `{"config": "wireless", "section": "main_2g"}` | `values.disabled`, `values.qrImageShow`, `values.wifiSyncparasFlag` | Core batch, optional. Status 6 seen (#34). |
| `uci.get` | Wi-Fi 5 GHz section | `{"config": "wireless", "section": "main_5g"}` | Same as 2.4 GHz | Core batch, optional. Status 6 seen (#34). |
| `zwrt_data.get_wwandst` | Live throughput, counters | `{"source_module": "web", "cid": 1, "type": 4}` | `real_rx_speed`, `real_tx_speed` (bytes/s), `real_time`, `day_rx_bytes`, `day_tx_bytes`, `total_rx_error_packets`, `total_tx_error_packets`, `total_rx_drop_packets`, `total_tx_drop_packets` | Core batch and fast batch |
| `zwrt_data.get_wwaniface` | Cellular interface | `{"source_module": "web", "cid": 1}` | `connect_status`, `enable` | Core batch. Used by the mobile-data switch. |

#### 3.5.3 Monthly batch

| Service and method | Parameters | Response fields used |
| --- | --- | --- |
| `zwrt_data.get_wwandst` | `{"source_module": "web", "cid": 1, "type": 2}` | `month_rx_bytes`, `month_tx_bytes` |
| `zwrt_data.get_wwandst_monthlimit` | `{"source_module": "web", "cid": 1}` | `enable`, `overflow`, `type`, `value`, `ratio` |
| `zwrt_data.get_wwandst_clearday` | `{"source_module": "web", "cid": 1}` | `enable`, `clearday` |

Failures of these calls leave the limit values unknown, and do not affect other data (`[TEST]` test_router_features.py:342-364).

#### 3.5.4 Firmware, GNSS, SMS batches (Z-Mode 0)

| Service and method | Parameters | Response fields used | Notes |
| --- | --- | --- | --- |
| `zwrt_zte_dm.get_update_info` | none | `current_upgrade_state`, `new_version_state`, `dm_new_version`, `dm_pkg_total_size`, `dm_download_pkg_size` | Firmware batch. Also used before starting an update. |
| `uci.get` | `{"config": "zwrt_zte_topsw_gnss_gen", "section": "INFO"}` | `values.LAT`, `values.LON`, `values.FIX`, `values.FIX_TIME`, `values.SOURCE` | Firmware batch. Coordinates are sensitive (S-8). |
| `zwrt_wms.zte_libwms_get_sms_data` | `{"page": 0, "data_per_page": 500, "mem_store": 1, "tags": 10, "order_by": "order by id desc"}` | `messages[]` with `id`, `number`, `date`, `tag`, `mem_store`, `content` | SMS batch (zte_api.py:2499-2508) |
| `zwrt_wms.zwrt_wms_get_wms_capacity` | `{}` | `sms_nv_total`, `sms_sim_total`, `sms_nv_rev_total`, `sms_nv_send_total`, `sms_nv_draftbox_total`, `sms_sim_rev_total`, `sms_dev_unread_num`, `sms_sim_unread_num` | SMS batch |

All SMS reads require Z-Mode 0 (RE-3). The firmware and GNSS batch uses Z-Mode 0 without access-denied retry (zte_api.py:2532-2534). The SMS batch uses Z-Mode 0 with the default retry (zte_api.py:2547-2551).

#### 3.5.5 Client snapshot (opt-in, Z-Mode 0, no access-denied retry)

| Service and method | Parameters | Response fields used | Notes |
| --- | --- | --- | --- |
| `zwrt_router.api.router_wireless_access_list` | `{"start_id": s, "end_id": s + 63}` for each page from 1 to `access_total_num` in steps of 64 | `wireless_access_list_info[]`: `mac_address`, `hostname`, `ip_address`, `ipv6_address`, `interface_type` | Only if `wireless_num > 0`. Total must match the counter. |
| `zwrt_router.api.router_lan_access_list` | none | `lan_access_list_info[]` (same row shape) | Only if `lan_num > 0` |
| `zwrt_router.api.router_get_user_list_num` | none | Counters again | Confirms the counts before and after reading (`_async_read_network_clients_locked`, zte_api.py:2328-2410) |

A partial snapshot is accepted only for presence, never for absence (DD-8).

#### 3.5.6 Write actions

| Service and method | Purpose | Parameters | Result check | Retry on 104 (see S-3) | Entity |
| --- | --- | --- | --- | --- | --- |
| `zwrt_mc.device.manager.device_reboot` | Restart the router | `{"moduleName": "web"}` | `result` (failure words mean rejected) | Yes (defect) | Button "Restart" |
| `zwrt_led.set_ODU_switch_state` | LED on or off | `{"switch": "1" or "0", "offtime": "15"}` (current `offtime` is preserved) | `result` | Yes | Switch "LED" |
| `zwrt_wlan.set` | Wi-Fi master | On: `{"zte_mbb": {"wifi_onoff": "1", "lbd": ..., "mlo": ...}}`, with lbd and mlo from current values (defaults `1` and `0`, switch.py:307-325). Off: `{"zte_mbb": {"wifi_onoff": "0"}}` only (switch.py:79-83) | `result` | Yes | Switch "WiFi" |
| `zwrt_wlan.set` | 2.4 GHz or 5 GHz band | `{"main_2g" or "main_5g": {"disabled": "0" or "1", "isTest": false, "qrImageShow": ..., "wifiSyncparasFlag": ...}, "source_module": "web"}` | `result` | Yes | Switches "WiFi 2 GHz" and "WiFi 5 GHz" |
| `zwrt_data.set_wwaniface` | Mobile data | `{"source_module": "web", "cid": 1, "enable": 1 or 0}` | `result` | Yes | Switch "Mobile Data" |
| `zte_nwinfo_api.nwinfo_lock_lte_cell` | Lock LTE cell (unlock with `0,0`) | `{"lock_lte_pci": str, "lock_lte_earfcn": str}` | `result` | Yes | Switch "Cell Lock 4G" |
| `zte_nwinfo_api.nwinfo_lock_nr_cell` | Lock NR cell (unlock with `0,0,0`) | `{"lock_nr_pci": str, "lock_nr_earfcn": str, "lock_nr_cell_band": str}` | `result` | Yes | Switch "Cell Lock 5G" |
| `zwrt_wms.zte_libwms_send_sms` | Send SMS | `{"number", "sms_time", "message_body", "id": "0", "encode_type"}`, number and body encrypted if the profile is `aes_gcm` | Then status polling | **No** | Button "Send SMS" |
| `zwrt_wms.zwrt_wms_get_cmd_status` | Poll SMS send status | `{"sms_cmd": 4}`, Z-Mode 0 | `sms_cmd_status_result`: `3` success, `2` failure, other pending. Up to 20 polls, 1 s apart. | Read | (part of Send SMS) |
| `zwrt_zte_dm.check_new_version` | Check for a new version only | `{}` | `result` in `0`, `success`, `true`; without a `result` field the call counts as success (zte_api.py:2177-2179) | **No** | Button "Check Firmware Update" |
| `zwrt_zte_dm.confirm_download` | Approve download (only when `new_version_state` is `1` or a `version_has_new_*` value, and `current_upgrade_state` is empty, `idle`, `fota_idle` or `upgrade_pack_redownload`, zte_api.py:2158-2164) | `{}` | `result` | **No** | Via start button |
| `zwrt_fota_res.api` / `start_update` | Install a downloaded package (only when `current_upgrade_state` is `download_completed`, zte_api.py:2151-2157) | `{"moduleName": "zte_web"}` | `result` | **No** | Via start button |

Write actions are executed under `_request_lock` (zte_api.py:2033, 2128). A failed write returns `False`. Switches raise `HomeAssistantError` (switch.py:246, 255). Action buttons only log a WARNING and do not raise (button.py:170-172). Firmware methods raise `ValueError` when the router state or API mode does not allow the action (zte_api.py:2186, 2196, 2202, 2205).

### 3.6 GoForm endpoints (fallback only)

GoForm is used only when UBUS is unsupported. On the live G5TS the GoForm discovery returned HTML after a 307 redirect instead of the expected JSON. This is not a valid fallback for G5TS (ARCHITECTURE.md, items 3 and 8). GoForm is documented here for the other models in the supported list. Evidence for GoForm behavior is the code, its tests and commit messages for G5C `[GIT]` 6e73910 and 29a3d31 (`(unbelegt)` beyond these).

| Endpoint | Method | Parameters | Purpose |
| --- | --- | --- | --- |
| `/index.html` | GET | none | Establish cookie session (zte_api.py:1029-1047) |
| `/goform/goform_get_cmd_process` | GET | `isTest=false`, `cmd=<name>`, `multi_data=1`, `_=<ms>`, extra params | Read one field (`cmd=LD` returns the login nonce) |
| `/goform/goform_set_cmd_process` | POST, form encoded | `isTest=false`, `goformId=LOGIN`, `password=<hash>` | Login. Result `"0"` means success. |

- **Hash:** `SHA256_HEX_UPPER(SHA256_HEX_UPPER(password) + LD)` (zte_api.py:1061-1063).
- **Single-field reads only.** Comma-separated multi-field queries are not supported (zte_api.py:1113-1114). The integration issues 61 single-field reads per slow poll, bounded to 8 in parallel.
- **Field groups.** Basic set (zte_api.py:1118-1180), plus `lan_station_list`, `sms_capacity_info` and `sms_data_total` with `page=0`, `data_per_page=50`, `mem_store=1`, `tags=10`, `order_by=order by id desc`.
- **Fast set.** `flux_realtime_rx_thrpt`, `flux_realtime_tx_thrpt`, `flux_realtime_time`, `ppp_status`, `cpu_usage`, `cpu_load`, `cpuload`.
- **Unavailable in GoForm mode.** Any UBUS call returns `ubus_unavailable_in_goform_mode` (zte_api.py:1465-1475). Firmware checks and installs raise `ValueError` (zte_api.py:2185-2186, 2195-2196). Cell-lock and switch writes fail and return `False`. SMS send returns `False`.

## 4. Reverse-engineering findings

Confidence: **High**, **Medium** or **Low**, as defined in Section 0.

| ID | Finding | Confidence | Evidence and remarks |
| --- | --- | --- | --- |
| RE-1 | UBUS login is `web_login_info` (salt), then `web_login` with `SHA256_HEX_UPPER(SHA256_HEX_UPPER(password) + salt)`, then the session is `ubus_rpc_session` | High | `[DOC]` ARCHITECTURE "Root-cause status" items 2, 4, 6 (live probes); `[CODE]` zte_api.py:764-826; `[TEST]` test_login.py:78-100 |
| RE-2 | `Z-Mode` decides whether a call is authenticated (`1`) or not (`0`). Login and some reads need `0`. | High | `[CODE]` zte_api.py:1507-1514; `[DOC]` WebUI behavior referenced in code comments |
| RE-3 | SMS reads require `Z-Mode 0` on this firmware | High (for G5TS) | `[CODE]` zte_api.py:2545-2551 comment "SMS reads need Z-Mode=0 on this firmware" |
| RE-4 | `Z-Tag` is the method name, or the UCI config name for `uci.get` | Medium | `[CODE]` zte_api.py:1519-1526 comment "WebUI sets Z-Tag" |
| RE-5 | The SMS encryption profile depends on the model identity: `aes_gcm` for G51F and MC7510, otherwise plain. Detection after login may also set the profile from the inbox. | Medium | `[CODE]` zte_api.py:466-481, 483-507, 545-566; `[TEST]` test_sms.py:58-76, 129-145 (synthetic G51F fixtures). No G51F hardware in the repository. |
| RE-6 | **Status 6 on optional `uci.get` calls.** On the live G5TS the three `uci.get` calls for the Wi-Fi sections and the common config returned ubus status 6 inside a batch. The meaning of status 6 is **not documented** in the repository, neither "path missing" nor "access denied" is established. | Low for meaning. High for the classification defect (code). Medium for the observation (single live log in #34, not in a test fixture). | `[ISSUE #34]`; `[CODE]` zte_api.py:1875-1928; `[TEST]` test_batch_logging.py:44-55 (status 4 only). **Lücke**: the meaning of status 6 is (unbelegt). PR #35 (open) adds status 6 for the three `uci.get` calls only. |
| RE-7 | On the G5TS, five optional UBUS reads returned errors without an error code: four `uci.get` calls (wireless and GNSS sections, and the common config) and `zwrt_led.get_ODU_switch_state`. Support on this firmware is unresolved. | Medium | `[DOC]` ARCHITECTURE "Root-cause status" item 9 (historic probe 2026-11-03) |
| RE-8 | The memory field is misspelled `avaliable` on the router. The integration reads it and falls back to `available`. | Medium | `[CODE]` sensor.py:374-391 comment and code; `[TEST]` test_router_features.py:124-148 |
| RE-9 | CPU usage comes from the `cpuinfo` entry named `all` (`usage`, or `100 - idle`). Fallback to other fields. | Medium | `[CODE]` sensor.py:436-470; `[TEST]` test_sensor_coverage.py:212 |
| RE-10 | Data-limit `type` `1` is connection time, `2` is data volume. `enable` and `overflow` are `0` or `1`. Units are not known and are not guessed. | Medium | `[CODE]` sensor.py:337-371 and comment "Expose read-only limit settings without inventing a volume unit"; `[TEST]` test_router_features.py:62-104 ("live data limit shape") |
| RE-11 | The Wi-Fi master switch is read from UCI `wireless.zte_mbb`, not from `report()`, as the WebUI does. The write also sends `lbd` and `mlo`. | Medium | `[CODE]` switch.py:72-83, 302-326 |
| RE-12 | Band switches use `disabled` (`0` on, `1` off). The write must include `isTest: false` and the metadata fields read from the same section. | Medium | `[CODE]` switch.py:89-121, 347-361 (comment "Match WebUI AP switch payload") |
| RE-13 | Cell-lock formats: LTE `PCI,EARFCN` with PCI 0 to 503. NR `PCI,ARFCN,BAND` with PCI 0 to 1007. Unlock uses `0,0` and `0,0,0`. | Medium | `[CODE]` zte_api.py:2777-2842 |
| RE-14 | Band from EARFCN or ARFCN uses hand-coded, partial tables. Values are approximations. | Medium | `[CODE]` zte_api.py:634-686; sensor.py:473-524 (duplicate tables) |
| RE-15 | Firmware update state machine: `download_completed` leads to `start_update`. A new version state (`1`, `version_has_new_critical_software`, `version_has_new_optional_software`) with idle upgrade state leads to `confirm_download`. | Medium | `[CODE]` zte_api.py:2149-2165; `[TEST]` test_router_features.py:199-224 |
| RE-16 | A new login rotates the per-session key. Ciphertext must be rebuilt after re-login. | Medium | `[CODE]` zte_api.py:2888-2899; `[TEST]` test_sms.py:250-272 |
| RE-17 | The router allows one active WebUI session in some firmware. Polling can log out a browser session. | Medium | `[DOC]` README "Requirements and network access"; `[DOC]` ARCHITECTURE "Root-cause status" item 7 |
| RE-18 | GoForm login: `LD` nonce, hash with `LD`, `goformId=LOGIN`, result `"0"`. On G5TS the GoForm discovery returned HTML after a redirect, so this path is not validated on G5TS. | High (G5TS negative result). Medium (GoForm path on other models, commit messages only). | `[DOC]` ARCHITECTURE items 3 and 8; `[GIT]` 6e73910 |
| RE-19 | Protocol selection uses an explicit "unsupported" signal (`-32601`, HTTP 404/405/501, or missing salt), not a firmware version. | High | `[CODE]` zte_api.py:780-794 |
| RE-20 | Sensor key names follow the ZTE-Script-NG naming, cited in code comments | Medium | `[CODE]` sensor.py:700-727 comment "field names based on ZTE-Script-NG" |
| RE-21 | SMS content is hex UCS-2 (UTF-16BE) when the content is hex, then UTF-8, then Latin-1. Sender numbers can also be hex UCS-2. | Medium | `[CODE]` zte_api.py:428-464; `[TEST]` test_api_coverage.py:386-403 |
| RE-22 | **Time format conflict.** The send payload uses `yy;MM;dd;HH;mm;ss;+<hours>` with hours. The inbox date parser expects `yy,mm,dd,HH,MM,SS,+<quarter hours>`. Both conventions are in the code. Effect on the device is (unbelegt). | Medium (conflict in code). Low (effect). | `[CODE]` zte_api.py:591-604; sensor.py:527-552 |
| RE-23 | SMS inbox tags: `0` read and `1` unread are inbound. `2` sent, `3` failed and `4` draft are not inbound. | Medium | `[CODE]` sms_events.py:15-17 |

## 5. Device model and entity mapping

### 5.1 Device and identity

| Item | Value | Source |
| --- | --- | --- |
| Device identifier | `(zte_5g_router, <entry_id>)` | `[CODE]` entity.py:16-22 |
| Device name | The name given in the config flow | `[CODE]` entity.py |
| Manufacturer | `ZTE` | `[CODE]` entity.py:21 |
| Model | Not set (unbelegt, a model field is not written to the device) | `[CODE]` entity.py |
| Software version | Set after setup from `wa_inner_version`, `wa_version` or `hardware_version`, whichever is first available | `[CODE]` `__init__.py:211-226` |
| Hardware version | Not set on the device, exposed as sensor `hardware_version` | `[CODE]` sensor.py:174 |
| Config-entry `unique_id` | `zte_5g_router_<WLAN MAC, lowercase, colon separated>` when the router reports it, otherwise `zte_5g_router_<router URL>` (legacy) | `[CODE]` identity.py:38-105, config_flow.py:198-200 |
| Migration | A legacy URL-based `unique_id` is replaced by the MAC-based one on setup, no entity changes | `[CODE]` `__init__.py:233-247` |
| Other-router guard | A reconfigure that reports another MAC is refused with `wrong_device` | `[CODE]` config_flow.py:345-346; identity.py:108-118 |

### 5.2 Identifiers

| Kind | Pattern | Source |
| --- | --- | --- |
| Entity unique ID | `<entry_id>_<key>` | `[CODE]` entity.py:25-27 |
| Cell-lock switch unique ID | `<entry_id>_cell_lock_<4g or 5g>_enabled` | `[CODE]` switch.py:482 |
| Cell-lock text unique ID | `<entry_id>_cell_lock_<4g or 5g>_text`, SMS compose `<entry_id>_sms_compose_text` | `[CODE]` text.py:117-121 |
| Client tracker unique ID | `<entry_id>_wifi_<MAC without colons>` | `[CODE]` device_tracker.py:214 |
| Entity names | Translation keys in `strings.json`; `_attr_has_entity_name = True` | `[CODE]` sensor.py:1047-1050 |
| Repair issue | `auth_failed_<entry_id>` | `[CODE]` repairs.py:13-18 |
| Event | `zte_5g_router_sms_received` | `[CODE]` sms_events.py:13 |

### 5.3 Sensor mapping

`SENSOR_DEFS` contains 77 definitions (`sensor.py:39-198`). Groups and keys:

| Group | Count | Keys |
| --- | --- | --- |
| General and identity | 16 | `network_provider`, `connection_type`, `wifi_onoff`, `main2g_ssid`, `main5g_ssid`, `signalbar`, `rmcc`, `rmnc`, `nr_active_band`, `lte_primary_band`, `nr5g_cell_id`, `lac_code`, `lte_band_lock`, `gw_band_lock`, `bands_summary`, `total_bandwidth` |
| LTE | 6 | `lte_pci`, `lte_earfcn`, `lte_rsrp`, `lte_rsrq`, `lte_sinr`, `lte_rssi` |
| NR | 6 | `nr_pci`, `nr_arfcn`, `nr_rsrp`, `nr_rsrq`, `nr_sinr`, `nr_rssi` |
| WAN and system | 11 | `wan_ipv4`, `wan_ipv6`, `wan_status`, `wan_link_state`, `modem_main_state`, `radio_off`, `hightemp_datalimit_status`, `5g_modem_temperature`, `modem_temperature`, `pa_temp_level`, `tj_temp_level` |
| Clients | 2 | `connected_lan_devices`, `connected_wifi_devices` |
| Traffic and limits | 17 | `download_rate`, `upload_rate`, `monthly_download_mb`, `monthly_upload_mb`, `daily_download`, `daily_upload`, `data_limit_enabled`, `data_limit_type`, `data_limit_value`, `data_limit_warning_percent`, `data_limit_exceeded`, `traffic_auto_reset`, `traffic_reset_day`, `rx_packet_errors`, `tx_packet_errors`, `rx_packet_drops`, `tx_packet_drops` |
| SMS | 6 | `sms_count`, `sms_unread_total`, `sms_nv_total`, `sms_sim_total`, `sms_nv_used_total`, `sms_latest` |
| Device | 7 | `connected_time`, `hardware_version`, `wa_inner_version`, `cpu_usage`, `ram_usage`, `cpu_temp`, `uptime` |
| Firmware and GNSS | 6 | `firmware_update_status`, `firmware_latest_version`, `firmware_download_progress`, `gnss_latitude`, `gnss_longitude`, `gnss_fix` |

Rules that apply to the sensors:

- **Fast coordinator.** `FAST_SENSOR_KEYS` (sensor.py:274-288): `connected_time`, `download_rate`, `upload_rate`, `cpu_usage`, `ram_usage`, `daily_download`, `daily_upload`, and the four packet counters. All others use the slow coordinator.
- **Diagnostic category.** Keys in `DIAGNOSTIC_SENSOR_KEYS` (sensor.py:201-262), for example Wi-Fi details, radio details, and firmware details.
- **Disabled by default on G5TC.** For `5g_modem_temperature`, `modem_temperature`, `pa_temp_level` and `tj_temp_level`, the entity is disabled by default when the identity is G5TC and the value is missing (sensor.py:265-270, 977-988).
- **Timestamp stability.** `connected_time` and `uptime` are kept stable against small drift (tolerance 5 s and 10 s), and reset only on a real session change (sensor.py:1076-1099).
- **Diagnostic values are never states.** `sms_latest` exposes only the timestamp. Sender and text are not in state or attributes (sensor.py:939-941, 1153-1155).

### 5.4 Other entities

| Platform | Entity | Count | Category | Default enabled | Data source or write |
| --- | --- | --- | --- | --- | --- |
| switch | LED | 1 | config | yes | `zwrt_led.set_ODU_switch_state` |
| switch | WiFi (master) | 1 | config | yes | `zwrt_wlan.set` on `zte_mbb` |
| switch | WiFi 2 GHz, WiFi 5 GHz | 2 | config | yes | `zwrt_wlan.set` on `main_2g` and `main_5g` |
| switch | Mobile Data | 1 | config | yes | `zwrt_data.set_wwaniface` |
| switch | Pause polling (5 min) | 1 | config | yes | Local only. Resumes with `invalidate_session` and refresh. |
| switch | Cell Lock 4G, Cell Lock 5G | 2 | config | yes | `nwinfo_lock_lte_cell`, `nwinfo_lock_nr_cell` |
| button | Restart | 1 | default | yes | `zwrt_mc.device.manager.device_reboot` |
| button | Send SMS | 1 | default | yes | SMS send (Section 3.5.6) |
| button | Check Firmware Update | 1 | config | yes, available only when firmware info is present | `check_new_version` |
| button | Start Firmware Update | 1 | config | yes, available only in ready states | `confirm_download` or `start_update` |
| text | Cell Lock 4G, Cell Lock 5G | 2 | config | yes | Input; validated by pattern and parser |
| text | SMS Compose | 1 | config | yes | Input in `number,message` form |
| device_tracker | WLAN and LAN clients | dynamic | | disabled by default | Opt-in through `track_wifi_clients` |

**Static entity count.** 77 sensors plus 8 switches, 4 buttons and 3 texts = **92 entities**. This matches the live check in the 2.5.0 release notes (92 entities, 91 available) `[CHANGELOG]` 2.5.0.

**Event.** `zte_5g_router_sms_received` carries `entry_id`, `name`, `id`, `number`, `date` and `text`. It fires once per new inbound message. The first poll after startup only records the inbox (sms_events.py:29-45; `__init__.py:72-92`). Recorder behavior for this event is (unbelegt) in the repository (S-8).

## 6. Home Assistant compliance

The project's self-audit is in `quality_scale.yaml` (54 rules: Bronze 20, Silver 10, Gold 21, Platinum 3) with 43 `done`, 11 `exempt`, 0 `todo`. The table checks the requested areas against the code. Verdict scale: **Met**, **Partly**, **Gap**.

| Area | Evidence in code and tests | Verdict | Remarks |
| --- | --- | --- | --- |
| Quality scale | 43 done, 11 exempt | Met (self-audit) | Self-assessed, not reviewed by Home Assistant |
| Config flow | `user` step with live login, TLS and interval validation (config_flow.py:150-251); options flow (421-529) | Met | Error keys are translated (test_translation_completeness.py:48-60) |
| Reconfigure | `async_step_reconfigure` (config_flow.py:303-405), MAC guard (`wrong_device`) | Met | Stores password in `data`, and also in `options` when supplied (S-2) |
| Reauth | `async_step_reauth`, `reauth_confirm` with live login (config_flow.py:253-301) | Met | Triggered also by transport errors during login (S-4) |
| Repairs | `auth_failed_<entry_id>`, fix flow starts reauth (repairs.py) | Met | Issue is `is_persistent=False`, created on first refresh failure with `ZteAuthError` |
| Diagnostics | Redacted config and connection state, no payloads (diagnostics.py; test_diagnostics.py) | Met | `TO_REDACT` covers password, cookies, tokens, session IDs, salt, MACs, IMEI, serial, ICCID, phone number and coordinates |
| Translations | `strings.json` and `en.json`, `de.json`; test checks identical keys and sensor names | Met | |
| Icons | `icons.json`; no hard-coded `_attr_icon` | Met | Test `test_icons_json_matches...` |
| Runtime data | `entry.runtime_data` typed as `ZteNgRouterRuntimeData` (`__init__.py:48-64, 207`) | Met | Name carries upstream prefix |
| Unique IDs | Entry and entity IDs are stable (DD-1, DD-2) | Met | Migration guarded (identity.py:94-105) |
| Device registry | One `DeviceInfo` per entry; software version set | Partly | Model not set (Section 5.1) |
| Coordinator | Two coordinators, `ZteDataUpdateCoordinator` logs availability transitions once | Met | No explicit update timeout in the integration (see S-1, Lücke) |
| Exception handling | Maps `ZteAuthError` to `ConfigEntryAuthFailed`, other errors to `UpdateFailed` (`__init__.py:137-173`) | Partly | Transport errors during login can become auth errors (S-4). Login hang (S-1). |
| Async | All network I/O is async; `asyncio.Lock` for auth and requests; `asyncio.sleep` in SMS polling | Partly | Lock re-entry during login (S-1); SMS status loop holds the request lock for up to about 21 s (Section 8) |
| Typing | Mypy strict over 15 source files passes [RUN]; `ZteNgRouterConfigEntry` typed alias | Met | Type-ignore comments for HA untyped bases (16 in total per quality_scale.yaml) |
| Platinum: inject websession | Dedicated session, documented as `exempt` | Met (exempt with reason) | Consistent with DD-4 |
| Parallel updates | `PARALLEL_UPDATES = 1` on all platforms (grep of platform modules) | Met | |
| Entity categories | `CONFIG` for control and input; `DIAGNOSTIC` for radio and health details | Met | |
| Entity availability | Coordinator-based; button and tracker add extra checks | Met | |
| Discovery | Not supported, documented as `exempt` with reasons | Met (exempt) | |
| Dependency transparency | Declared as `exempt` with "no external runtime dependencies" | Partly | `cryptography` is imported at runtime and not declared (Section 2.6) |
| Stale devices | Client trackers removed after 7 days absence, re-created when seen again | Met | Constant `STALE_CLIENT_REMOVAL_DAYS = 7` |
| Tests | Section 9 | Met (unit), Partly (integration) | No Home Assistant test harness |
| Naming | Prefix `ZteNg` in class names and comments | Gap (cosmetic) | Section 11 |
| hassfest and HACS | Workflows `hassfest.yml` and `validate.yaml`, pinned SHAs, zip release with tag-manifest check | Met | Not run in this review (requires Home Assistant tooling) |

## 7. Security and privacy

### 7.1 Credentials and sessions

| Topic | Current behavior | Assessment |
| --- | --- | --- |
| Password storage | Stored in the config entry by Home Assistant (`data`). Options can hold it too (S-2). The README says so. | Acceptable for a local integration, documented. S-2 is an avoidable duplicate. |
| Password on the wire | Never sent in clear. UBUS sends `SHA256(SHA256(pw) + salt)`. GoForm sends `SHA256(SHA256(pw) + LD)`. The hash is replayable on HTTP (S-5). | Medium |
| Session token | `ubus_rpc_session` in memory, not persisted, not logged (zte_api.py:824-826) | Good |
| Cookies | Dedicated `CookieJar(unsafe=True)` for IP-addressed routers. Not persisted. | Acceptable, documented in code (zte_api.py:246-251) |
| Encryption key | Random 32-byte key per login, RSA-wrapped to the router, held in memory (zte_api.py:884-908) | Good |
| Session invalidation | After pause, after browser login, and after any non-retryable failure (zte_api.py:409-417, 1985-2003) | Good |
| Concurrent logins | `_auth_lock` serialises logins, but re-entry deadlocks (S-1) | Defect |

### 7.2 Transport security

| Setting | Default | Risk and mitigation |
| --- | --- | --- |
| HTTPS with validation | Default | Secure |
| Fingerprint pinning (SHA-256) | Optional, requires HTTPS | Validated format, normalised, and checked against the router certificate (config_flow.py:44-53, zte_api.py:217-219) |
| Verification off | Explicit opt-in (`verify_tls: false`) | Warning logged. Documented as weakening security (README). |
| HTTP | Explicit opt-in (`allow_insecure_http`). Default follows the URL scheme. | Warning logged. Credentials and session traffic are exposed (README, ARCHITECTURE). |
| Redirects | The code does not set redirect options. aiohttp follows redirects by default. In GoForm raise mode an HTML response is detected and reported (zte_api.py:964-968). | Partly. Whether the redirect behavior is acceptable on the router is (unbelegt). |

### 7.3 Logging

Log levels and content, as implemented:

- Request and response logs at DEBUG contain service, method, endpoint, HTTP status and session presence (`session=present`). They never contain bodies, tokens or session IDs (zte_api.py:1502-1506, 1536-1541; tested by `test_login.py:181` "ubus batch debug logs never include router payloads").
- Errors use `safe_error_summary`, which returns known messages and never raw payloads (zte_api.py:365-407).
- SMS content, coordinates and client identifiers are not logged. The code comment at zte_api.py:2536 states that the metadata batch (which carries coordinates) is kept out of raw debug logs.
- Warnings name the failed method and code, for example `ubus batch 'core' had failed calls: ...` (zte_api.py:1971-1976). Method names are not secret.

**Finding S-6 (Low).** The optional-call failure logs include the config and section names for `uci.get`. These are not secret.

### 7.4 Privacy of router data

| Data | Where it goes | Assessment |
| --- | --- | --- |
| SMS sender and text | Event `zte_5g_router_sms_received` only. Not in state or attributes. | Intended (DD-7). Recorder storage of the event payload is (unbelegt) in the repository and depends on the Home Assistant recorder settings. See S-8. |
| SMS timestamp | `sms_latest` state | Acceptable |
| GNSS coordinates | `gnss_latitude` and `gnss_longitude` sensor **states**, plus `gnss_fix` attributes. They are recorded and readable by all users. | Medium. Coordinates are sensitive (`instructions/security.md`). The sensors are diagnostic-category but still recorded. |
| Client MACs, hostnames, IPs | Tracker entity properties (`ip_address`, `hostname`, `mac_address`) and attributes (`ipv6_address`, `interface_type`, `connection_type`, `last_seen`). Only if tracking is enabled. | Medium. Personal data, disabled by default. |
| Entry identifiers | Entry `unique_id` contains the WLAN MAC | Redacted in diagnostics (diagnostics.py:31-37) |
| Diagnostics | No payloads. Redacted configuration and connection state. | Good |

### 7.5 Write safety

| Action | Nature | Protection | Assessment |
| --- | --- | --- | --- |
| Restart (device_reboot) | Disruptive | No confirmation. Replayed after 104 (S-3). | Medium |
| Start firmware update | Disruptive | Re-checks state before action, only for ready states (zte_api.py:2191-2206) | Good |
| SMS send | Irreversible | Not retried after ambiguous failure (zte_api.py:2891). Compose format validated before send. | Good |
| Cell lock | Changes radio behavior | Input validated by range and format (zte_api.py:2777-2809) | Good |
| LED, Wi-Fi, mobile data | Changes service | Replayed after 104 (S-3). Idempotent in effect. | Low to Medium |

### 7.6 Security findings

Severity: **High**, **Medium**, **Low**. Confidence: as in Section 0.

| ID | Finding | Severity | Confidence | Evidence | Priority |
| --- | --- | --- | --- | --- | --- |
| S-1 | **Login hang after TCP reset (issue #37).** During login (`_auth_lock` held), a 104 on any login call makes the same task call `_async_ensure_logged_in(force=True)`, which waits for `_auth_lock` again. The task never returns. Polls and writes then wait on `_request_lock`. | High (availability) | High (code; probe script with mocked transport [RUN], not a device test: login did not return within 3 s) | zte_api.py:260 (lock definition), 1427-1449 (`_async_ensure_logged_in`), 1556-1562 (104 handler), 2050, 2891 (writes), 828-918 (encryption setup inside login) | P1 |
| S-2 | **Password in two places.** Reconfigure writes the password to `data` and also to `options` when supplied. The options flow writes it to `options`. Reauth removes it from `options`. The config entry therefore can hold the password twice, in plain text in Home Assistant storage. | Medium | High | config_flow.py:359-363 (reconfigure), 467-468 (options), 286-293 (reauth) | P2 |
| S-3 | **Write actions replayed after reset 104 (issue #39).** `_async_execute_ubus_action_locked` uses the default `retry_on_connreset_104=True`. The restart button can reboot twice if the first request reached the router. SMS and firmware writes are explicitly excluded. | Medium | High (code); probe script with mocked transport [RUN]: `device_reboot` sent 2 times, not a device test | zte_api.py:2050; 1556-1582; contrast 2169, 2891 | P1 |
| S-4 | **Transport failure during `web_login` reported as authentication failure (issue #38).** Any failed `web_login` result, including timeouts and connection errors, is raised as `ZteAuthError`. This shows `invalid_auth` in the config flow and starts the reauth flow when it happens during a poll. | Medium (user-visible false reauth) | High (code); probe script with mocked transport [RUN]: timeout gives `ZteAuthError`, not a device test | zte_api.py:811-814; config_flow.py:129-131; `__init__.py:149-151`. No test covers a transport error at this step (test_login.py:119-130 covers only the error-without-kind case). | P1 |
| S-5 | **HTTP exposes derived credentials.** With the HTTP opt-in, the salted hash and the session token are sent in clear, and can be replayed by a network observer. | High when HTTP is used | High (protocol property, README warns) | zte_api.py:801-814, 1497; README "Requirements" | Documentation and UI (P2) |
| S-6 | Optional-call logs include config and section names. These are not secret. | Low | High | zte_api.py:1961 | None |
| S-7 | Password hashing uses fast SHA-256 without per-user key stretching. The protocol is fixed by the router; the integration cannot change it. | Low (protocol constraint) | High | zte_api.py:341-345; `[DOC]` ARCHITECTURE "External protocol comparison" | None (accepted) |
| S-8 | **Recorder and GNSS exposure.** SMS payloads travel in an event, which Home Assistant may record unless excluded. GNSS coordinates are recorded as sensor states. Repository does not document the recorder behavior. | Medium | Medium (outside the repository) | sms_events.py; sensor.py:910-913; `[GIT]` c1008f6 | P2 (documentation and optional redaction) |
| S-9 | `verify_tls: false` without a fingerprint accepts any certificate. This is a user option with a warning. | Medium | High | zte_api.py:233-236; README "Configuration" | Keep, with UI warning (P3) |
| S-10 | Destructive actions have no confirmation step. | Low | High | button.py:170-172 | P3 |

**Positive controls verified in this review.** Typed errors separate `ZteAuthError` from protocol errors (zte_api.py:24-38). Diagnostics redact sensitive keys and omit payloads (test_diagnostics.py:62). SMS sender and text do not appear in state (test_sms_privacy.py:114-131). Passwords and session IDs are not in debug logs (test_login.py:181).

## 8. Performance and API load

### 8.1 Request budget (computed from defaults, not measured)

| Cycle | Requests (HTTP POST) | Calls | Interval (default) | Requests per minute |
| --- | --- | --- | --- | --- |
| Slow poll, core batch | 1 | 14 | 60 s | 1 |
| Slow poll, monthly batch | 1 | 3 | 60 s | 1 |
| Slow poll, firmware and GNSS batch | 1 | 2 | 60 s | 1 |
| Slow poll, SMS batch | 1 | 2 (500 messages per page) | 60 s | 1 |
| Fast poll, batch | 1 | 3 | 5 s | 12 |
| **Steady state, default** | **4 per slow cycle plus 1 per fast cycle** | | | **16** |
| Client snapshot (opt-in) | At least 1 batch per slow cycle: wireless pages (64 clients each), LAN list, counter | variable | 60 s | 1 or more |
| Login (on session loss) | 4 (salt, login, certificate, key registration) | | | occasional |
| GoForm poll (fallback, other models) | 61 single-field GETs plus 3 special requests per slow cycle, 7 single-field GETs per fast cycle, 8 in parallel | | | about 148 per minute at defaults `(computed)` |

Derived values are computed from code constants (zte_api.py batch definitions, const.py defaults). They are not measured.

### 8.2 Limits and bounds

| Setting | Range | Source |
| --- | --- | --- |
| Slow interval | 5 to 3600 s, default 60 s | const.py:17-19 |
| Fast interval | 2 to 3600 s, default 5 s | const.py:22-24 |
| Client absence grace | 0 to 3600 s, default 180 s | const.py:13-14 |
| Pause polling | 5 min | switch.py:416 |
| Wireless client page size | 64, maximum 2,048 clients | zte_api.py:46-47 |
| GoForm concurrency | 8 | zte_api.py:44 |
| UBUS timeout | 10 s | zte_api.py:1534 |
| SMS status polls | Up to 20, 1 s apart, after a 1 s wait | zte_api.py:2902-2917 |

### 8.3 Effects on the router

- Every poll and every write waits on `_request_lock`. A slow SMS send (up to about 21 s, computed from 8.2) blocks the slow and fast polls for that time.
- The fast poll repeats `get_wwandst` type 4 and `get_device_info` (also in the slow batch). This is intentional for the fast values, but it duplicates load.
- SMS list reads request 500 messages per slow poll on every cycle. The read is not incremental.
- The GoForm fallback issues many single-field GETs. The integration bounds parallelism to 8 and does not batch (zte_api.py:1100-1108).

**Performance findings.** P-1: fast poll and slow poll both read `get_wwandst` type 4. P-2: SMS list is fetched in full at every slow poll (500 entries). P-3: SMS send holds the request lock for up to 21 s. None of these is a defect. They are the reasons to tune the defaults if the router becomes unresponsive.

## 9. Test analysis

### 9.1 Results of the review run `[RUN]`

Run in a temporary virtual environment outside the repository, on the worktree of `origin/main`, Python 3.15.2 (the CI matrix uses 3.12 and 3.13, which were not run in this review).

| Check | Command | Result |
| --- | --- | --- |
| Tests | `pytest tests -q` with coverage | **677 passed, 619 subtests passed** in 15 s |
| Coverage | `--cov=custom_components/zte_5g_router` | **99.86 %** total, 2,889 statements, 4 missed, all in `zte_api.py` lines 444, 445, 452, 496 (defensive fallbacks in SMS decoding and decryption) |
| Ruff lint | `ruff check .` | All checks passed |
| Ruff format | `ruff format --check .` | 60 files already formatted |
| Mypy strict | `mypy --config-file pyproject.toml custom_components/zte_5g_router` | Success, no issues in 15 source files |
| Per-module coverage | Module table from coverage | 14 of 15 modules at 100 %, `zte_api.py` at 99.7 % (1,265 of 1,269 statements) |
| Probe scenarios | Script outside the repository, mocked transport (probe script, not a device test) | S-1, S-3 and S-4 reproduced in the probe. See Section 7. |
| Not run | HACS validation, hassfest, live Home Assistant, live router, Python 3.12 and 3.13 | Not available in the review environment |

The numbers in the CHANGELOG 2.5.0 entry (677 tests, 619 subtests, 99.86 % coverage, Ruff check and format, Mypy strict) match the run. The coverage is 2,885 of 2,889 statements covered, which is exactly 99.86 %.

### 9.2 Test structure

- **Files.** 25 test modules under `tests/`, plus `tests/integration/` (opt-in live tests, excluded by `addopts` in `pyproject.toml`).
- **Approach.** Unit tests load `zte_api.py` and other modules with `importlib` and stub `aiohttp` and `homeassistant.core` in `sys.modules` (`[TEST]` test_login.py:13-27; requirements_test.txt comment). The test suite therefore runs without a Home Assistant installation.
- **Mocking.** `unittest.mock.AsyncMock`, `Mock` and `patch` for the API methods. Responses are synthetic JSON fixtures. Some HA classes are fakes.
- **Assertions on wire format.** Request bodies, headers and retry counts are asserted (`[TEST]` test_api_coverage.py:1356-1376; test_sms.py:194-300).
- **Coverage gates.** CI enforces 95 % total and 95 % per module (ci.yml:85-109).

### 9.3 Coverage of the risk areas

| Risk area | Test coverage | Gap |
| --- | --- | --- |
| Login success and failure, GoForm fallback | Good (test_login.py, test_api_coverage.py) | No case for transport error at `web_login` (S-4). No case for 104 during login (S-1). |
| Session expiry `-32002` | Good (test_api_coverage.py:1439-1466) | Replay of write actions is not asserted (S-3) |
| TCP reset 104 | Helper function and read path (test_api_coverage.py:356-382, 1467-1496) | No test for login path, none for writes |
| Optional ubus classification | Good (test_batch_logging.py) | Status 6 is not tested (#34). Only status 4 is tested as optional. |
| SMS send and encryption | Good, including profile detection and ciphertext rebuild after relogin (test_sms.py) | No hardware fixtures for G51F or MC7510. Profile for MC801A, MC888, MC889 is not tested. |
| Client tracking | Good (test_device_tracker.py, test_stale_devices.py) | No live client data |
| Config flow and reconfigure | Good (test_config_flow_coverage.py, test_identity_flow.py, test_tracking_config.py) | |
| Diagnostics redaction | Good (test_diagnostics.py) | |
| Translation completeness | Good (test_translation_completeness.py) | |
| Live router | Opt-in tests (`tests/integration/test_real_router.py`) with `RUN_REAL_ROUTER_TESTS=1`. Not run in CI. | Evidence from live tests is recorded in ARCHITECTURE only |
| Home Assistant runtime | Manual `tools/ha_e2e.py` with `HA_URL` and `HA_TOKEN` | Not automated; no HA test harness in CI |

### 9.4 Test maturity estimate

| Level | Estimate | Reason |
| --- | --- | --- |
| Unit | High | 677 passing tests, 99.86 % coverage, strict typing |
| Protocol contract | Medium | Synthetic fixtures, wire format asserted, some live checks documented |
| Failure injection | Medium | Many failure cases, but not the reset-during-login path |
| Integration with Home Assistant | Low to medium | Stubs only, no real config entry lifecycle in CI |
| Live hardware | Low | One model (G5TS), opt-in, not in CI |
| Overall | Medium to high (grade B) | |

## 10. Lessons learned

| Source | Lesson | Current status |
| --- | --- | --- |
| `[GIT]` 012870a, 5d00dbc (2.0.0) and `[DOC]` ARCHITECTURE "Root-cause status" | An earlier fallback to GoForm on any UBUS error combined TLS and protocol failures. Only fall back on explicit "unsupported". | Implemented (DD-6). S-4 shows the same class of problem for login errors. |
| `[GIT]` d4555e9 (PR #2), `[CHANGELOG]` 2.2.0 | Rejected passwords must map to reauth. Other errors must not. | Implemented for rejected passwords. Transport errors still map to auth (S-4). |
| `[GIT]` c1008f6 (PR #4), `[CHANGELOG]` 2.3.0 | HACS review found SMS data in entity state. Keep message data out of state and attributes. | Implemented (DD-7). Recorder exposure of the event is open (S-8). |
| `[GIT]` 6e16615, 646dbbe, b0d8b44 (PR #7), `[CHANGELOG]` 2.3.1 | Optional-call noise was fixed by a status allowlist and key list. The allowlist is fragile: any new status (for example 6, #34) becomes a warning. | Open (#34). The upstream integration uses a per-call flag and back-off instead (Section 2.7). |
| `[GIT]` e068729, `[CHANGELOG]` 2.4.0 | A stable identity must not depend on the URL. Migrate legacy IDs in place. Keep the entity IDs stable. | Implemented (DD-1, DD-2) |
| `[GIT]` 751a56a, e72b87a (community pull requests, merge 0618215) | After a browser login the router session can be invalid. Invalidate after pause and recover on the next poll. | Implemented (DD-11, Section 3.3) |
| `[GIT]` 29a3d31, 6e73910, 6f37c24, 5aa92fd (community pull requests, merges 0618215 and 2151b77) | GoForm and per-model firmware differ. Each model adds its own mapping, and the mapping for the G5C was added from a user report. | Implemented as a fallback. Not validated on G5TS. |
| `[GIT]` 9d03c27 | Throughput values can be NaN or negative from malformed responses. Reject non-finite and negative values. | Implemented |
| `[GIT]` 559bd8a, `[CHANGELOG]` 2.1.2 | Rejected switch actions must raise an error in the UI, not only log | Implemented (switch.py:245-255) |
| `[CHANGELOG]` 2.1.2 | Monthly byte counters need `total_increasing` for long-term statistics | Implemented (sensor.py:857-869) |
| `[CHANGELOG]` 2.2.0 | Tests that never ran are not protection. CI was added to run the suite on every change. | Implemented. The suite now runs in CI. |
| `[CHANGELOG]` 2.1.0 | Options must apply immediately. A reload listener was added. | Implemented (`__init__.py:259-261`) |
| `[DOC]` ARCHITECTURE "Update 2026-11-24" | Restart recovery and session-expiry duration are not verified on a live installation | Open (Section 15) |

## 11. Maintainer knowledge

### 11.1 Pitfalls

1. **Options override data.** `options` takes precedence over `data` for host, password and intervals (`__init__.py:100-125`). A change in `data` alone has no effect after the first options save.
2. **Two password locations.** After reconfigure or options changes, check both `data` and `options` (S-2).
3. **HTTP default follows the URL.** `allow_insecure_http` defaults to True when the stored host starts with `http://` (`__init__.py:111-117`).
4. **Fingerprints need HTTPS.** Config flow rejects a fingerprint with HTTP (config_flow.py:171-172, 327-328, 439-440).
5. **Z-Mode decides visibility.** A read with the wrong `Z-Mode` can return empty or failing data. SMS reads need `0` (RE-3).
6. **Access denied is not always expired session.** `-32002` triggers one re-login. A second `-32002` is reported without further retry (zte_api.py:1662-1669).
7. **Login rotates the SMS key.** Never reuse ciphertext after re-login (RE-16).
8. **Writes return False, not an exception.** Action helpers return booleans. Entities turn `False` into `HomeAssistantError`. A new caller must handle `False`.
9. **Cell-lock text entity is found by unique ID.** The switch and the text must keep the same unique-ID pattern (switch.py:499, text.py:121).
10. **Client absence needs complete snapshots.** A partial snapshot cannot end a presence (DD-8).
11. **Fast and slow coordinators share data keys.** A key added to `SENSOR_DEFS` must be in `FAST_SENSOR_KEYS` only if the fast batch provides it (sensor.py:273-288).
12. **Translations must stay identical.** A test checks the three files. Adding a key to one file alone fails the test (`test_translation_completeness.py:42-47`).
13. **Firmware updates are two-step.** A check does not approve a download (DD-10).
14. **GoForm mode disables most functions.** Do not assume a feature works in GoForm mode (Section 3.6).

### 11.2 Debugging paths

| Symptom | Where to look | What to collect (without secrets) |
| --- | --- | --- |
| Entities unavailable | Coordinator logs: ERROR "unavailable", INFO "available again" (coordinator.py:47-62) | Router model, firmware, HA version, time of first error |
| Login fails in the config flow | Debug logs from `ZTE config flow: ...` (config_flow.py:127-137) and `ZTE router login ...` (zte_api.py:737-749) | Protocol used (`ubus` or `goform`), error class summary, whether HTTP or HTTPS |
| Reauth prompt appears unexpectedly | Repair `auth_failed`, and the log line before it (`ZTE router login failed`) | Whether a network problem happened in the same minute (S-4) |
| Warnings about ubus batch | Log line `ubus batch '<name>' had failed calls` with method and status | Method, status code, router model. Compare with #34. |
| Deadlock or no updates | Coordinator never completes. Check whether the last log line is a 104 retry (`Connection reset by peer (104), attempting re-login`) followed by nothing (S-1). | Log around the time, no payloads |
| Switch rejected | `ZTE action UBUS request failed` or `ZTE action returned failure` with service, method and code | Service and method names only |
| SMS not sent | Log `Router reported SMS send failure (status 2; encryption=...)`, or no profile (`Cannot determine SMS encryption`, `no SMS sent`) | Encryption profile name (`aes_gcm` or `plain`), router model |
| Diagnostics | Download from the device page. Redacted. | Attach only the downloaded file after review |
| Router-side probing | `tools/router_probe.py`, `tools/login_debug.py`, `tools/api_discovery.py`, with `ZTEPWD` in the environment | Read-only output, with redaction in the tool (`[DOC]` ARCHITECTURE "Repository boundaries") |

To raise the log level, set `custom_components.zte_5g_router` to `debug` in `logger:` (`manifest.json` lists the logger name). Debug logs contain methods, endpoints, status codes and session presence, but no bodies.

### 11.3 Technical debt

| ID | Item | Evidence | Impact |
| --- | --- | --- | --- |
| TD-1 | `zte_api.py` is one module of 2,929 lines with transport, protocol, normalisation, actions, SMS and client logic | `[CODE]` zte_api.py; ruff config comment "planned refactor" (pyproject.toml:11-12) | Hard to review and test in isolation |
| TD-2 | Name prefix `ZteNg` remains in `__init__.py`, `config_flow.py`, `sensor.py`, `switch.py` for classes and the runtime data alias | `[CODE]` `__init__.py:48-64`, config_flow.py:144, 414, sensor.py:1026 | Confusing for readers, since the upstream integration uses the same prefix |
| TD-3 | Band tables are duplicated in `zte_api.py` and `sensor.py` | zte_api.py:634-686, sensor.py:473-524 | Two places to fix |
| TD-4 | Sensor value extraction uses many aliases for the same value (for example five temperature keys) | sensor.py:779-827 | Hard to know which alias is real on a firmware |
| TD-5 | Optional-call knowledge is a hard-coded set, not a per-call attribute | zte_api.py:1875-1928 | Causes #34 |
| TD-6 | Dual SMS time conventions | RE-22 | Unclear effect |
| TD-7 | Fast batch and slow batch duplicate `get_wwandst` type 4 | zte_api.py:2238-2250, 2465-2467 | Extra load (P-1) |
| TD-8 | Model list differs between code and README (`MC8830`) | Section 15 | Documentation drift |
| TD-9 | Dependency on `cryptography` not declared | Section 2.6 | Risk if Home Assistant stops shipping it |
| TD-10 | Reconfigure and options flows duplicate the validation logic | config_flow.py:303-405 and 421-529 | Divergence risk |
| TD-11 | `sensor.py` is 1,160 lines, with `_extract_value` as one function of about 390 lines | sensor.py:589-974 | Hard to review |

## 12. Quality rating (A to E)

Scale: **A** excellent, **B** good, **C** adequate with defects to fix, **D** weak, **E** unacceptable.

| Category | Grade | Basis |
| --- | --- | --- |
| Architecture and modularity | C | Clear layers and coordinators (A-level design), but a 2,929-line API module and mixed concerns (TD-1) |
| Protocol correctness and robustness | C | Good classification of most errors, but reset-during-login hang (S-1), auth misclassification (S-4), write replay (S-3), undocumented status codes |
| Security and privacy | C | Good TLS defaults, redaction and typed errors. Password duplication (S-2), replay (S-3), recorded GNSS (S-8). |
| Home Assistant compliance | B | Most quality-scale rules met in code. Gaps in device model, exception mapping and naming. |
| Tests and verification | B | 677 tests and 619 subtests pass, 99.86 % coverage, strict typing. No HA harness, no test for S-1, S-3, S-4, #34. |
| Documentation | B | README, ARCHITECTURE, CHANGELOG are detailed and honest. No API reference before this document. |
| Performance and load | B | Bounded intervals, batching, one request per cycle for fast poll. SMS holds the lock for up to 21 s. |
| Maintainability | C | Consistent patterns, but monolithic module, duplicate tables and naming remnants |
| Release and CI | A | CI gates for lint, format, types, tests, coverage floors, HACS validation, hassfest, pinned actions, tag-manifest check |
| **Overall** | **C** | Strong test, CI and documentation foundation. Three P1 defects in the login and write paths (S-1, S-3, S-4) and one open bug (#34) lower the grade. With these fixed the grade would be B. |

## 13. Gap analysis

| # | Expected | Actual | Gap | Priority |
| --- | --- | --- | --- | --- |
| G-1 | Login returns or fails within a bounded time after a TCP reset | Hangs forever (S-1, #37) | Re-entrant lock in login path; no timeout | P1 |
| G-2 | Transport errors are not authentication errors | Timeouts at `web_login` become `ZteAuthError` (S-4, #38) | Error mapping at zte_api.py:811-814 | P1 |
| G-3 | Write requests are not replayed after ambiguous failures | Action writes are replayed after 104 (S-3, #39) | Default retry flag on action path | P1 |
| G-4 | Optional-call classification is complete for known statuses | Status 6 is a WARNING on every poll (#34). PR #35 (open) covers only the three `uci.get` calls | Allowlist is incomplete and global | P1 |
| G-5 | The meaning of ubus status codes is documented | No table in repository | Documentation (Lücke) | P2 |
| G-6 | Password stored once | Stored in `data` and `options` (S-2) | Options and reconfigure write paths | P2 |
| G-7 | Recorder exposure of SMS and coordinates is documented or avoided | Not documented, GNSS in state (S-8) | Documentation, optional redaction | P2 |
| G-8 | Device model shown on the device page | Not set (Section 5.1) | Device registry field | P3 |
| G-9 | Single naming convention | `ZteNg` prefix remains (TD-2) | Refactor | P3 |
| G-10 | Single source of truth for band tables | Duplicated (TD-3) | Refactor | P3 |
| G-11 | Integration tests with Home Assistant in CI | Not present, live tests opt-in only | Test harness | P3 |
| G-12 | Tests for each risk in Section 7 | Missing for S-1, S-3, S-4, #34 | Regression tests | P1 (with fixes) |
| G-13 | Model list consistent between code, README and tests | `MC8830` only in code and tests (Section 15) | Documentation and identity rule | P2 |
| G-14 | Declared dependencies match imports | `cryptography` not declared | Manifest decision | P3 |
| G-15 | Session expiry duration and restart recovery verified on a live installation | Not verified (ARCHITECTURE "does not verify") | Field test | P3 |
| G-16 | Tests run on the CI Python matrix (3.12 and 3.13) | Run in CI. Not run in this review (3.15 only). | Verification | P3 |

## 14. Auditor report and roadmap

### 14.1 Summary

The integration is well structured for a community project. Its quality gates (lint, format, strict typing, 677 tests, 99.86 % coverage, HACS and hassfest workflows) are above average, and the documentation is honest about limits. The review found **three P1 defects in the login and write paths** that can be reproduced with a probe script and a mocked transport (not device tests), and **one open bug (#34, with PR #35 open)**. None of them is covered by tests. The overall grade is **C**. The grade rises to **B** with the P1 fixes and regression tests.

### 14.2 Findings with priority

| ID | Priority | Finding | Fix direction | Regression test |
| --- | --- | --- | --- | --- |
| S-1 (#37) | P1 | Login re-enters `_auth_lock` after a 104 and hangs | Do not force re-login from inside the login. For 104 during login, raise a transport error or retry the login once outside the lock. Add a timeout around the login. | Mock reset on `web_login_info` and `web_login`. Assert the login raises a transport error within a bound. |
| S-3 (#39) | P1 | Action writes are replayed after 104 | Pass `retry_on_connreset_104=False` on the action path, as the firmware and SMS paths do. Report the outcome as unclear. | Mock reset on `device_reboot`. Assert the call is sent once. |
| S-4 (#38) | P1 | Transport error at `web_login` becomes `ZteAuthError` | Raise a transport error (not `ZteAuthError`) when `web_login` fails with `kind: transport`, or with no router error code. Keep `ZteAuthError` for router rejection only. | Timeout at `web_login` raises a non-auth error. Router rejection still raises `ZteAuthError`. |
| #34 (PR #35 open) | P1 | Status 6 on optional `uci.get` is a WARNING every poll. PR #35 covers only the three `uci.get` calls; `zwrt_led.get_ODU_switch_state` stays WARNING for status 6 | Keep the allowlist but scope it per key, or move optional status to a per-call flag as in `ha-zte-ng-router`. Do not allow status 6 globally. Probe the meaning of status 6 before adding it to a key list. | Status 6 for `wireless/main_2g` is INFO once. Status 6 for an unlisted key stays WARNING. (As requested in the issue.) |
| S-2 | P2 | Password in `data` and `options` | Store the password only in `data`. Remove the password from `options` when saving options or reconfigure. Migrate existing entries. | Options and reconfigure do not write `CONF_PASSWORD` to options. |
| S-8 | P2 | Recorder exposure and GNSS state | Document the recorder behavior and the event payload. Consider making GNSS coordinates attributes-free or optional. | Documentation. Optional test that GNSS sensors are diagnostic. |
| G-13 | P2 | Model list `MC8830` | Confirm or remove. Keep the README list and the identity rule consistent. | Test in test_translation_completeness.py covers model list in both places. |
| S-5 | P2 | HTTP exposes derived credentials | Warn in the UI when HTTP is enabled (the option already warns in the log). | Config flow test for the warning text. |
| S-9 | P3 | Verification disabled | Show a stronger warning in the options flow. | Config-flow test. |
| S-10 | P3 | No confirmation for restart | Optional confirmation through the HA UI. Document for automations. | Documentation. |
| TD-1 | P3 | Monolithic `zte_api.py` | Split into transport, protocol, normalisation, actions, SMS and clients, one step at a time, with tests before and after. | Coverage unchanged. |
| TD-2 | P3 | `ZteNg` prefix | Rename classes and aliases in one commit. | Tests. |
| G-14 | P3 | `cryptography` not declared | Decide whether to declare it in `manifest.json` requirements, or document reliance on Home Assistant. | Import test. |
| G-15 | P3 | No live verification of restart and session expiry | Plan a field test with a defined procedure. | Logged evidence in ARCHITECTURE. |

### 14.3 Roadmap

**Phase 1 (P1), before the next stable release.**

1. Fix S-1 (re-entrant login lock and missing bound, issue #37) and add a regression test with mocked reset.
2. Fix S-3 (no replay of writes after 104, issue #39) and add a test for each write action type.
3. Fix S-4 (transport error at login is not an auth error, issue #38) and add tests for timeout and reset.
4. Fix #34 as described in the issue, plus a per-key test. PR #35 (open) covers only the three `uci.get` calls; the status 6 classification of other keys remains open. Probe status 6 on the router with the existing `tools/` (read-only) before deciding the classification. Keep the meaning marked as (unbelegt) until verified.
5. Run the full gate: Ruff, format check, Mypy strict, test suite with coverage floors, Python 3.12 and 3.13.

**Phase 2 (P2), next minor release.**

6. Fix S-2 (single password location), with a migration for existing entries.
7. Document recorder behavior for the SMS event and GNSS sensors (S-8). Decide on attribute or state exposure of coordinates.
8. Decide the `MC8830` model entry (G-13).
9. Show a clear warning in the UI for HTTP (S-5).
10. Add a Home Assistant test for setup and unload with a fake router, to cover config-entry lifecycle (G-11, first step).

**Phase 3 (P3), maintenance.**

11. Rename the `ZteNg` prefix (TD-2) and remove duplicate band tables (TD-3).
12. Split `zte_api.py` (TD-1) and `sensor.py` value extraction (TD-11).
13. Decide the `cryptography` dependency (G-14).
14. Set the device model (G-8).
15. Plan a field test for restart recovery and session expiry (G-15).

### 14.4 Verdict

The integration is usable and well tested for its purpose. It is **not yet robust** against a reset during login and against replayed writes. Phase 1 should be completed before advertising the release as stable for unattended use.

## 15. Open questions (unbelegt)

1. **Meaning of ubus status codes** other than 0, and specifically status 6 (RE-6, #34, PR #35). The repository has no table.
2. **Session expiry duration** and behavior after a router restart (ARCHITECTURE "not verified").
3. **Model `MC8830`.** It appears in the identity rule (zte_api.py:478) and in test fixtures, not in the README. Whether it is a real model is (unbelegt).
4. **Models MC801A, MC888, MC889** have no identity rule in code and no test fixture for their SMS profile. Their behavior is (unbelegt).
5. **G51F and MC7510 hardware.** AES-GCM SMS is tested with synthetic fixtures only (RE-5).
6. **Recorder behavior** for the `zte_5g_router_sms_received` event payload and GNSS sensor states depends on Home Assistant configuration and is outside the repository (S-8).
7. **Time format in SMS send** (RE-22). Effect of hours versus quarter hours on the device is (unbelegt).
8. **Whether the router redirects** UBUS requests. aiohttp follows redirects by default. The repository does not state this (unbelegt).
9. **Coverage difference** in the second decimal place between CHANGELOG and this review (Section 9.1).
10. **Whether GoForm works on any model** in the list today. Evidence is commit messages for G5C only (RE-18).

## 16. Sources

| Source | Path or reference | Used for |
| --- | --- | --- |
| Integration code | `custom_components/zte_5g_router/*.py` (commit `1fd8608`) | All behavior, line references |
| Metadata | `manifest.json`, `hacs.json`, `metadata.json`, `const.py`, `strings.json`, `translations/`, `icons.json` | Packaging, defaults, labels |
| Tests | `tests/*.py`, `tests/integration/test_real_router.py` | Coverage, expectations |
| Review run | Test suite, Ruff, Mypy in a venv outside the repository | Section 9 |
| Probe | Script outside the repository, mocked transport | S-1, S-3, S-4, #34 classification |
| Documentation | `README.md`, `ARCHITECTURE.md`, `CHANGELOG.md`, `quality_scale.yaml`, `instructions/*.md` | Compatibility, design, history, self-audit |
| CI and release | `.github/workflows/ci.yml`, `validate.yaml`, `hassfest.yml`, `release-zip.yml`, `dependabot.yml`, `pyproject.toml`, `requirements_test.txt` | Gates and dependencies |
| Issues and PRs | `Ebenhoeh80/zte-G5TS`, checked 2026-12-03: issues #34, #37 (S-1), #38 (S-4), #39 (S-3) open; PR #35 open (status 6, three `uci.get` calls only) | RE-6, G-4, S-1, S-3, S-4 |
| Git history | `git log` of `origin/main` | Lessons learned |
| Comparison | `C:\Users\ebenh\OneDrive\Coding\ha-zte-ng-router`, commit `8d64d3a` (read only) | Section 2.7 |

**Not used as a source:** live router output, credentials, session data and personal router data. None was accessed for this document.
