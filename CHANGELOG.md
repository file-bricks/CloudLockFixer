# Changelog / Änderungsprotokoll

Alle wesentlichen Änderungen an diesem Projekt werden hier dokumentiert.
Format basiert auf [Keep a Changelog](https://keepachangelog.com/de/1.1.0/).

## [Unreleased]

### Added
- **Permanent Failure Management, Resume-Garantie & CLI-Erweiterungen (Ticket T-20261108-938423777)** (2026-11-08):
  - **Resume-Garantie am Vorher-Zustand:** `worker.run_once` umschließt die gesamte Pause- und Ausführungsschleife mit einem `try/finally`-Block und registriert alle vorab laufenden Provider in `to_resume`. Selbst wenn `pause()` `False` zurückgibt (z. B. bei langsamem Beenden nach 1,5-s-Timeout) oder ein Provider eine Ausnahme wirft, wird jeder Provider im `finally`-Block garantiert wieder gestartet. Fehlgeschlagene `pause()`- und `resume()`-Aufrufe werden mit `log.warning`/`log.error` vollständig protokolliert.
  - **Dauerhafte Fehlererkennung & Idempotenter Fix-Ticket-Hook:** Nicht-sperrbedingte oder dauerhaft scheiternde Tasks (`blocked` und `failed_permanent`) werden nach der Ausführung über `_record_permanent_failure` audit-sicher in `failed.txt` im Datenordner festgehalten. Über die optionale Einstellung `on_permanent_failure` (Befehlstag mit Platzhaltern `{task_id}`, `{op}`, `{src}`, `{dst}`, `{error}`) kann ein externer Fix-Ticket-Writer angebunden werden. Durch das Feld `failure_reported: bool = False` auf `Task` erfolgt die Meldung pro Task strikt idempotent (höchstens einmal).
  - **CLI-Befehle `clf cancel` und `clf list --failed`:** Ergänzung von `clf cancel <task-id>` zum sicheren Abbrechen hängender Aufgaben (setzt Status atomar auf `failed`, `last_outcome = "permanent"` und `failure_reported = True`, kein manuelles Editieren von `queue.json` mehr nötig). `clf list` um `--failed` (Filter auf `failed` und `blocked`) sowie `--status <status>` erweitert.
  - **Internationalisierung (Tier-2):** Vollständige 6-Sprachen-Übersetzungen (DE, EN, ES, JA, RU, ZH) für alle neuen CLI-Hilfetexte und Aufgabenmeldungen in `i18n.py` und synchronisiert in `locales/translations.json`.
  - **Testsuite:** 14 neue hermetische Unit-Tests in `tests/test_permanent_failures_and_cli.py` mit Fake-Providern (Gesamtsuite auf 443 gesammelte Tests ausgebaut).
- **Software Pipeline Wartung & Git-Hygiene (T-20260926-455218633 / GITHUB-POLICY.md §4)** (2026-11-07):
  - Git-Hygiene: `MARKETING-LOG.txt` aus Git-Tracking entfernt (`git rm --cached`) und `.gitignore` um Ausschlussregeln für interne Logs (`MARKETING-LOG.txt`, `CHECKS-LOG.txt`) gehärtet.
  - GitHub Governance: `.github/dependabot.yml` angelegt (Security-Only Updates für Pip-Ökosystem mit `open-pull-requests-limit: 0` und Gruppierung).
  - Universal-Launcher: `START.bat` um Erkennung von `dist\CloudLockFixer\CloudLockFixer.exe`, `dist\CloudLockFixer.exe` und `C:\_Local_DEV\CloudLockFixer\CloudLockFixer.exe`, Argumentweiterleitung (`%*`) und Pythonw-/Python-Fallback erweitert.
  - Executable-Generierung: Standalone Windows-Binary `dist\CloudLockFixer\CloudLockFixer.exe` und `C:\_Local_DEV\CloudLockFixer\CloudLockFixer.exe` via PyInstaller aus aktuellem Stand v0.2.3 gebaut und verifiziert.
  - Vertragstests: `tests/test_metadata.py` um `test_internal_logs_not_tracked`, `test_start_bat_launcher` und `test_dependabot_configuration` erweitert; Gesamtsuite auf 436 gesammelte Tests ausgebaut (100% grün).
  - Dokumentation & Metadaten: `README.md`, `README.de.md`, `README.es.md`, `llms.txt`, `TODO.md` und `AUFGABEN.txt` auf 436 Tests und Prüfdatum 2026-11-07 synchronisiert.
- **Windows Store Release Target & Tier-2 6-Sprachen-Harmonisierung (TW-CLF-12 / Store Release)** (2026-11-05):
  - Metadaten- & Manifest-Harmonisierung: Deklaration aller 6 Zielsprachen (`de-DE`, `en-US`, `es-ES`, `zh-CN`, `ja-JP`, `ru-RU`) in `store_package.json` und `releases/windowsstore/store_settings.json`; vollständige Deklaration von `<Resource Language="..." />` für alle 6 Sprachen (`de-de`, `en-us`, `es-es`, `zh-cn`, `ja-jp`, `ru-ru`) in `store_package/CloudLockFixer/AppxManifest.xml`.
  - Multilinguale Store-Listings: `STORE_LISTING.md` um vollständige Abschnitte für `## Español`, `## 简体中文`, `## 日本語` und `## Русский` erweitert (Kurzbeschreibungen <= 100 Zeichen, strukturierte Feature-Übersichten, Zero-Egress-Garantien und strikt maximal 7 suchbegriffskonforme Keywords <= 30 Zeichen je Sprache gemäß Microsoft Store Richtlinie 10.1.3).
  - Staging-Dateien synchronisiert: `store_listing_es.md`, `store_listing_zh.md`, `store_listing_ja.md`, `store_listing_ru.md` in `releases/windowsstore/` angelegt; `store_settings.json` um `keywords_es`, `keywords_zh`, `keywords_ja`, `keywords_ru` erweitert.
  - Store-Readiness-Audit: `scripts/check_store_readiness.py` erweitert um Validierung aller 6 Tier-2 Sprachen in `store_package.json`, `AppxManifest.xml`, `STORE_LISTING.md` und `releases/windowsstore/`.
  - Testsuite: 4 neue Vertragstests in `tests/test_store_readiness.py` (`test_store_package_json_has_six_tier2_languages`, `test_store_listing_has_tier2_six_languages`, `test_appx_manifest_has_six_tier2_languages`, `test_releases_windowsstore_staging_has_six_languages`); Gesamtsuite auf 433 gesammelte Tests ausgebaut.
- **Volume-Label-Erkennung & Netzlaufwerke-Härtung (TW-CLF-05 / Task 167)** (2026-11-05):
  - Normalisierung von Volume-Labels (`_normalize_volume_label`): Bereinigung von C-Nullbyte-Puffern (`\x00`), Unicode-BOM (`\ufeff`), Zero-Width-Spaces (`\u200b`..`\u200d`), Non-Breaking Spaces (`\xa0`, `\u202f`, `\u3000`) und Whitespace-Kollabierung bei durchgehendem Casefolding.
  - Erweiterte Label-Parität (`_volume_label_matches`): Unterstützung von Laufwerksbuchstaben-Suffixen in Klammern (`"Google Drive (G:)"`, `"pCloud Drive (P:)"`) synchron zum abgefragten Laufwerksbuchstaben; Unterstützung von Multi-Account-Google-Drive-Labels (`"Google Drive - <account>"`) und konsolidierten Varianten (`"googledrive"`).
  - Strikter Prozessschutz vor Fehlpausierungen: Nicht verwandte oder modifizierte Labels (`"My Google Drive"`, `"Google Drive Backup"`, `"pCloud Archive Disk"`) bleiben strikt ausgeschlossen (Fail-Safe Invariante gemäß `RELEASE_GATE.md`).
  - Härtung der Win32-Laufwerksabfrage (`_get_volume_label`): Defensive Eingabereinigung für Laufwerksbuchstaben auf `[A-Z]`, garantierte Fehler-Modus-Wiederherstellung im `finally`-Block, Unterdrückung blockierender Systemdialoge via `_SEM_FAILCRITICALERRORS`, Filterung auf `DRIVE_FIXED` und `DRIVE_REMOTE` (Ausschluss von `REMOVABLE`, `CDROM`, `RAMDISK`, `UNKNOWN`), und lautlose Fehlerbehandlung bei nicht erreichbaren Netzlaufwerken (`WinError 53`, `WinError 67`, `ERROR_NOT_READY`).
  - Testsuite: 10 neue hermetische Vertragstests in `tests/test_volume_label_hardening.py` (Gesamtsuite auf 429 gesammelte Tests ausgebaut).
- **Translation Management CLI Gate & Atomic Durability (TW-CLF-11)** (2026-11-03):
  - Eigenständiges CLI- und Validierungs-Werkzeug `manage_translations.py` mit `--check` (Exit 0/1 CI-Gate), `--stats` (Formatierte Statistik-Tabelle je Sprache mit Abdeckungsgrad), `--scan` (Auto-Scanner für Quelltexte), `--dir` und `--json` nach Policy P-006 Tier-2 (DE, EN, ES, ZH, JA, RU).
  - Modulare Fassaden-APIs (`load_translations`, `save_translations`, `validate_catalog`, `get_catalog_stats`, `print_catalog_stats`, `find_german_strings`, `scan_and_update`, `resolve_translation_file`).
  - Package-Fassade `src/cloudlockfixer/manage_translations.py` für nahtlosen programmatischen Import.
  - Crash-feste, atomare Persistenz in `manage_translations.py` (`save_translations`) und `src/cloudlockfixer/i18n.py` (`export_catalog_json`) via Staging-Datei (`.tmp.<pid>_<uuid>`), `flush()` und `fsync()` vor `os.replace` mit `stat.S_IWRITE` zum Schutz vor Dateibeschädigung und Schreibfehlern.
  - Defensives Windows UTF-8 Konsolen-Encoding via `sys.stdout.reconfigure` / `sys.stderr.reconfigure`.
  - Smoke-Gate: `tests/source_platform_smoke.py` um `test_translation_parity_gate` erweitert.
  - CI-Workflow: `.github/workflows/tests.yml` um Schritt `Run translation parity gate` (`python manage_translations.py --check`) ergänzt.
  - Testsuite: 16 neue hermetische Vertragstests in `tests/test_manage_translations.py` (Gesamtsuite auf 419 gesammelte Tests ausgebaut).
  - Aufgaben-Synchronisation: `AUFGABEN.txt` neu angelegt und mit `TODO.md` und `ROADMAP.md` synchronisiert.
- WCAG 2.1 AA / BITV 2.0 Barrierefreiheit, Tastatur-Ergonomie & Dialog-Härtung (2026-11-02):
  - Menü-Accessibility: `TrayApp.menu` mit deklariertem `accessibleName` ("CloudLockFixer Hauptmenü") und `accessibleDescription` ("Verwaltung von Cloud-Sync-Dateisperren, Queue-Abarbeitung und Systemeinstellungen") ausgestattet; Untermenüs für Intervall, Fehlversuche und Sprache mit barrierefreien Namen versehen.
  - Tastatur-Ergonomie & Accelerators: Globale Tastaturkürzel auf allen Primäraktionen (`Ctrl+O` Task hinzufügen, `F5` Jetzt ausführen, `Ctrl+Shift+F5` Mit Sync-Pause, `Ctrl+R` Fehlgeschlagene wiederholen, `Ctrl+D` Datenordner öffnen, `Ctrl+S` Snapshot exportieren, `F1` Tastaturkürzel & Hilfe, `Shift+F1` Über CloudLockFixer, `Ctrl+Q` Beenden).
  - Barrierefreier Tastaturkürzel-Referenzdialog (`ShortcutsDialog`): Hierarchischer `QTreeWidget`-Dialog in 4 Kategoriengruppen (Queue & Warteschlange, Verzeichnisse & Export, Hilfe & Information, System & Navigation) mit barrierefreien Namen, Standard-Schließen-Button und Escape-Taste-Handler nach WCAG 2.1 AA / BITV 2.0.
  - Strukturierter Über-Dialog (`AboutDialog`): Modaler Dialog mit Version 0.2.3, MIT-Lizenz, 100% Local-First / Zero-Egress Reassurance und Barrierefreiheitsdeklaration inklusive Escape-Schließlogik.
  - Dynamische Live-Neuübersetzung (`retranslate_ui()`): Sofortige Umschaltung aller A11y-Attribute und Beschriftungen bei Sprachwechsel ohne Neustart.
  - Tier-2 6-Sprachen-Parität (Policy P-006): 23 neue Lokalisierungsschlüssel in `src/cloudlockfixer/i18n.py` und `locales/translations.json` mit 100% Parität über Deutsch, Englisch, Spanisch, Chinesisch, Japanisch und Russisch (124/124 Schlüssel, `manage_translations.py --check` bestanden).
  - Automatisierte Vertragstests (`tests/test_ui_accessibility.py`): 8 hermetische Vertragstests für Barrierefreiheit, Shortcuts, Dialoge, dynamische Neuübersetzung, Parität und echte deutsche Umlaute implementiert (8/8 passed).
- Test-Count-Parität & Dokumentations-Vertrag (2026-11-01):
  - `README.es.md` auf aktuellen Stand von 395 gesammelten Tests (`403 pasadas`) synchronisiert.
  - `tests/test_docs_contract.py` um Prüfung von `README.es.md` erweitert (dauerhafte 3-Sprachen-Parität DE/EN/ES gegen Testcount-Drift).
- Windows Store Readiness Audit & Packaging-Staging (2026-10-31):
  - WACK-Runner `scripts/run_windows_wack.py` implementiert (generiert hermetische Preflight-Berichte und validiert Manifest, runFullTrust, Kacheln, 16:9-Screenshots und Store-Policy 10.1.3).
  - WACK-Preflight-Reports `releases/windowsstore/test_reports/wack_preflight_20261031.xml` und `.json` erzeugt (6 PASS / 0 FAIL / 0 WARN).
  - `releases/windowsstore/store_settings.json` um `keywords_de` und `keywords_en` (je 7 richtlinienkonforme Keywords gemäß Partner Center Policy 10.1.3), `package_version` und `languages` gehärtet.
  - `releases/windowsstore/WACK_PROTOCOL.md` mit den aktuellen Preflight-Prüfergebnissen aktualisiert.
  - Store-Vertragstests in `tests/test_store_readiness.py` erweitert (WACK-Reports, Keywords & Staging-Integrität).
- Web-Companion & Read-only Snapshot-Export (Task 170):
  - Modul `cloudlockfixer.snapshot`: Erzeugung und atomarer Export des `cloudlockfixer-snapshot-v1` Schemas.
  - CLI: Neuer Subcommand `clf export-snapshot [-o PATH] [--pretty]`.
  - Tray: Menüeintrag "Snapshot exportieren..." mit Benachrichtigungs-Feedback.
  - Spezifikation `EXPORTFORMAT.md` für das kanonische Snapshot-Schema.
  - PWA Web-Companion unter `web_companion/`: 100% Local-First / Zero-Egress, Offline-Cache (Service Worker), 6 Sprachen (DE/EN/ES/ZH/JA/RU), Dashboard, filterbarer Queue-Monitor, Provider-Übersicht und Einstellungen.
  - 10 neue automatisierte Tests in `tests/test_snapshot_export.py` und `tests/test_web_companion.py`.


### Repository-Hygiene, CI-Matrix-Härtung, PEP 621 Metadaten & Governance-Vertragstest-Erweiterung (Pfad A) (2026-10-30)
- **CI-Matrix-Härtung:** `.github/workflows/tests.yml` (`tests-linux` Job) um Python 3.13 Matrix (`["3.12", "3.13"]`) erweitert; `.github/workflows/source-platform-smoke.yml` um Matrix-Strategie (`os: [ubuntu-latest, macos-latest]`, `python-version: ["3.11", "3.12"]`) gehärtet unter strikter Wahrung von Concurrency (`cancel-in-progress: true`) und expliziten Timeouts.
- **PEP 621 Metadaten:** `pyproject.toml` um `maintainers` (`open-bricks maintainers <maintainers@open-bricks.org>`) und Sprachklassifikatoren (`Natural Language :: German/English/Spanish`) erweitert.
- **Vertragstest-Erweiterung (tests/test_metadata.py):** Neue Tests `test_all_ten_governance_invariants_enumerated_and_verified` und `test_platform_test_execution_split`. Schließt die in `ISSUES-KNOWN.txt` vermerkte Prüflücke durch lückenlose Zähler- und Inhaltsprüfung aller 10 Governance-Invarianten (`INV-LOCAL-01` bis `INV-SLA-10`) über `README.md`, `README.de.md`, `README.es.md`, `MARKETING-LOG.txt` und `THIRD_PARTY_LICENSES.md`.
- **Testsuite & Badge-Synchronisation:** Test-Suite von 383 auf 385 gesammelte Items erweitert (381 bestanden, 4 Plattform-Skips unter unprivilegiertem Windows, 100% grün auf Linux CI). Pytest-Status-Badges in allen 3 READMEs auf `tests-385 passed | 100%` synchronisiert.
- **Version-Freeze-Disziplin:** Version `0.2.3` per `T-20260920-167562623` unverändert beibehalten.

### Added / Ergänzt
- **Discoverability, Test-Count-Parität, Badge-Currency & Level 1 SBOM Re-Audit (Pfad B) (2026-10-11):**
  * Shields.io Pytest-Status-Badges in allen drei Dokumentationen (`README.md`, `README.de.md`, `README.es.md`) auf 383 passed | 100% grün synchronisiert (`tests-383 passed | 100%`, `tests-383 grün | 100%`, `tests-383 pasados | 100%`), exakt abgestimmt auf die aktuelle Testsuite-Ausführung (383 Items erfasst, 379 bestanden, 4 Plattform-Skips).
  * Aktualisierung der Verifizierungs-Badges auf Stand 2026-10-11 (`Verified-2026--10--11-blue`, `Gepr%C3%BCft-2026--10--11-blue`, `Verificado-2026--10--11-blue`) über alle drei Sprachvarianten.
  * Level 1 SBOM Re-Audit in `THIRD_PARTY_LICENSES.md` & `THIRD_PARTY_LICENSES.txt` Stand 2026-10-11 mit Re-Zertifizierung aller 10 Invarianten INV-LOCAL-01 bis INV-SLA-10, unprivilegiertem `RunAsInvoker`-Modus und PySide6 LGPL-3.0 § 4 dynamischer Verlinkungsisolation.
  * RAG- und Kontext-Synchronisation in `llms.txt` (Stand: 2026-10-11) mit 377 Passing-Tests Baseline und 18-Punkte-Navigationsparität.
  * Lokales Marketing-Register `MARKETING-LOG.txt` um Pfad-B-Revisionsabschnitt Stand 2026-10-11 erweitert mit 3 nicht-automatisierten strategischen Empfehlungen.
  * Vertragstest-Erweiterung in `tests/test_metadata.py`: Neuer Test `test_readme_test_count_badges_parity` und Recency-Paritätsprüfung für 2026-10-11.
  * Strikte Version-Freeze-Disziplin: Version `0.2.3` per `T-20260920-167562623` unverändert beibehalten.
- **Discoverability, Vier-Sichten-ASCII-Topologie & Bilinguale Contributing-Guidelines (Pfad B) (2026-10-03):**
  * Standardisierte Section 5 ASCII-Architektur-Topologie ([VIEW 1: CALLER RUNTIMES, USER INTERACTION & INGESTION CHANNELS], [VIEW 2: CLOUDLOCKFIXER SOVEREIGN ENGINE & QUEUE ORCHESTRATOR], [VIEW 3: RUNTIME PERSISTENCE, EVIDENCE LEDGERS & STORAGE TIERS], [VIEW 4: AIR-GAP DEFENSE PERIMETER, RUNASINVOKER & ZERO-EGRESS BOUNDARY]; deutsche Fassung [SICHT 1]..[SICHT 4], spanische Fassung [VISTA 1]..[VISTA 4]) projiziert über alle 10 Invarianten INV-LOCAL-01..INV-SLA-10.
  * Bilinguale `CONTRIBUTING.md` Richtlinien (EN/DE) mit Spezifikation aller 10 Invarianten, unprivilegiertem `RunAsInvoker`-Modus (INV-PRIV-02), Plan D Klon-Workflow (`C:\_Local_DEV\repos\CloudLockFixer`), 4 Verifikations-Gates (`pytest`, `ruff`, `compileall`, `git diff --check`), Version-Freeze-Disziplin (`v0.2.3` eingefroren per `T-20260920-167562623`), gesetzlichem Haftungsausschluss (§ 521 BGB Gefälligkeitsrecht) und verbindlicher 48h Security Response SLA.
  * Level 1 SBOM Re-Audit in `THIRD_PARTY_LICENSES.md` & `THIRD_PARTY_LICENSES.txt` Stand 2026-10-03 mit Bestätigung von dynamic linking für PySide6 LGPL-3.0 § 4, Zero-Copyleft und Zero-Egress.
  * PEP 621 URLs für Contributing, Level 1 SBOM, Level 1 SBOM (Text) und Plain-Text License in `pyproject.toml` registriert.
  * Shields.io Badges für Contributing Guidelines in allen 3 READMEs synchronisiert; Verified/Geprüft/Verificado Badges auf Stand 2026-10-03 aktualisiert.
  * Automatisierte Contract-Tests in `tests/test_metadata.py` für ASCII-Topologie in 3 Sprachen, bilinguale Contributing-Guidelines, PEP 621 URLs und SBOM Re-Audit-Currency.
- Reproducible native Windows source-tray smoke with a private queue and
  singleton key, temporary filesystem operations, registry readback and Quit.
  Evidence covers source execution; login and release acceptance remain separate.
- `clf review-legacy-retries --queue <queue.json>` reports potential historical
  five-attempt failures without loading settings, importing TXT tasks, or writing logs.
  Ambiguous legacy/default limits require an explicit decision via the existing retry command.
- Rein lesender Review historischer Fünfer-Limit-Fehler mit Task-Fortschritt und
  Queue-Hash; keine automatische Reaktivierung. 15 neue Regressionen.

### Fixed / Behoben
- Hardened file operations (`delete`, `move`, `rename`), TXT parser, and CLI against empty paths,
  current working directory (`.`, `""`), and filesystem root anchors to prevent catastrophic directory deletion.
- Pfad-Resilienz und Eingabe-Validierung für Dateisystem-Operationen (`delete`, `move`, `rename`),
  TXT-Parser und CLI gehärtet gegen leere Pfade, CWD-Auflösung und Dateisystem-Wurzeln.
- Capped retry backoff no longer overflows at high persisted attempt counts.
  The worker continues later tasks and saves pending retries with their next attempt time.
- Gedeckeltes Retry-Backoff bleibt bei hohen persistierten Versuchszählern stabil;
  nachfolgende Tasks werden weiterverarbeitet und Wiederholungen gespeichert.
- **Code review 2026-10-06 / Code-Review 2026-10-06:**
  * Linux/macOS: sync clients are now detected and paused by exact process name
    (`pgrep -x`/`pkill -x`, `/proc/<pid>/comm`) instead of a command-line substring.
    `pkill -f box` previously also hit Dropbox/VirtualBox or an editor with `~/Box/...` open.
    Sync-Clients werden unter Linux/macOS per exaktem Prozessnamen erkannt und pausiert,
    statt per Teilstring der Kommandozeile fremde Prozesse zu beenden.
  * Deleting a symlink no longer reports success while the link remains; links and
    junctions are removed without touching their target, and the locked-file fallback
    never descends into linked directories.
    Symlinks werden tatsächlich entfernt (ohne das Ziel anzufassen); der Lock-Fallback
    folgt keinen Verzeichnis-Links mehr.
  * Linux/macOS: read-only directory trees can be deleted again; the permission fix
    only adds owner bits instead of resetting the mode to `0o200` (which removed
    read/execute from directories). Schreibgeschützte Bäume lassen sich unter POSIX löschen.
  * A task added via `clf add` while the tray worker runs is no longer overwritten by
    the worker's final save. Parallel hinzugefügte Tasks gehen nicht mehr verloren.
  * `clf run-now` processes deferred tasks immediately unless `--backoff` is given
    (it previously always applied backoff). The documented `--initial-delay`,
    `--backoff-multiplier` and `--max-delay` flags now exist; the multiplier is also
    configurable via `backoff_multiplier` in `settings.json`. Undocumented jitter and
    the non-existent `clf diagnose` were removed from the docs.
    `run-now` schiebt nur noch mit `--backoff` auf; dokumentierte Backoff-Flags umgesetzt.
  * Worker errors are no longer swallowed by a `TypeError` fallback that re-ran the
    whole queue. Ein TypeError im Worker löst keinen zweiten Lauf mehr aus.
  * Linux Nautilus scripts and macOS Quick Actions now invoke the launcher correctly
    (the generated Nautilus script executed the launcher path as a command).
    Nautilus-Skripte und macOS-Quick-Actions rufen den Launcher korrekt auf.
  * `python -m cloudlockfixer <args>` runs the CLI; the tray's "open data folder"
    works on Linux/macOS; `clf list` and the run summary are localized and report
    blocked tasks.
  * `scripts/check_store_readiness.py` runs on Python 3.10 again (no `tomllib` there);
    the Windows 3.10 CI job was red on `main` because of this import.
    Store-Readiness-Skript läuft wieder unter Python 3.10.
  * Windows-only tests are platform-pinned or skipped so the suite also passes on
    Linux/macOS. Windows-spezifische Tests laufen jetzt auch unter Linux/macOS.
- **Bugsweep & Resilienz-Härtung (2026-10-09):**
  * `providers.py`: `provider_for(path)` und `SyncProvider.owns_path(p)` gehärtet gegen `None`, Leerstrings sowie Pfadangaben auf das aktuelle Arbeitsverzeichnis (`.`, `./`, `.\\`). `GoogleDriveProvider._detect_roots()` erkennt nun auch unter Windows Standard-Home-Ordner (`Google Drive`, `GoogleDrive`, `My Drive`). `GoogleDriveProvider.resume()` berücksichtigt moderne Installationspfade (`C:\Program Files\Google\Drive` und 32-Bit-Pendants).
  * `settings.py` & `tray.py`: `get_interval_min(cfg)` und `set_interval_min(cfg, val)` mit strikter Validierung (positiver Integer, Ausschluss von bool/ungültigen Typen) implementiert; verwaiste `.json.tmp`-Dateien bei Schreibfehlern in `save()` werden zuverlässig via `finally`-Block aufgeräumt.
  * `models.py`: `Task.from_dict` fängt `chain=None` und nicht-dictionarische Elemente defensiv ab. `Queue.load` parst Tasks einzeln und verhindert, dass ein isolierter korrupter Task-Eintrag die gesamte `queue.json` verwirft. `parse_txt_line` weist `.` / `./` / `.\\` als Quelle oder Ziel für `move`-Operationen mit `ValueError` ab.
  * `cli.py`: `clf add --move` validiert Quelle und Ziel gegen Arbeitsverzeichnisbezeichner (`.`, `./`, `.\\`) mit Exit-Code 2.
  * `ops.py`: `_payload_signature` bezieht Verzeichnisstrukturen (inklusive leerer Ordner) ein (`D:<relpath>\0`). `_do_move` erkennt und finalisiert unterbrochene Case-Renames aus vorangegangenen `.clf_tmp_*`-Zwischenschritten und behandelt gebrochene Symlinks resilient.
- The verification contract reflects the current unreleased source state: 451 collected tests (last recorded Linux run on Python 3.11: 448 passed, 3 skipped).

## [0.2.3] - 2026-09-10

### Discoverability, Visuelle Übersicht & Screenshots-Showcase (Pfad B) (2026-09-30)
- **Visuelle Übersicht & Interface-Tour (`README.md`, `README.de.md`, `README.es.md`):** Einbettung einer 2x2 Screenshot-Galerie in Section 10 mit hochauflösenden Visuals aus `screenshots/store/` (01 Tray Queue Management, 02 Multi-Cloud Provider Support, 03 Preventive Watcher & Exponential Backoff Settings, 04 Cross-Platform Architecture & MSIX Store Readiness) inklusive detaillierter Beschriftungen und responsiver Tabellenstruktur.
- **Saturierung moderner Kernfeatures in Dokumentation & Discovery:** Vollständige Abbildung des konfigurierbaren exponentiellen Backoffs mit Jitter (`--initial-delay`, `--backoff-multiplier`, `--max-delay`, `--ignore-backoff`), der nativen plattformübergreifenden Kontextmenüs (Windows HKCU, Linux Nautilus/Dolphin, macOS Finder) und der Windows Store MSIX Desktop Bridge Pipeline in den Abschnitten Features, Architektur, CLI-Nutzung und `llms.txt`.
- **Badges & Governance-Synchronisation:** Aktualisierung der Shields.io `Verified` / `Geprüft` / `Verificado` Badges auf Stand `2026-09-30`; Re-Zertifizierung der 10 Governance-Invarianten `INV-LOCAL-01` bis `INV-SLA-10`, des unprivilegierten `RunAsInvoker`-Modus und der Zero-Egress Isolation in `MARKETING-LOG.txt`.
- **Automatisierte Vertragstests (`tests/test_metadata.py`):** Erweiterung der Contract-Testsuite um Verifikationsprüfungen für eingebettete Store-Screenshots, aktuelle `2026-09-30`-Verifikations-Badges und Dokumentation der CLI-Backoff-Parameter.
- The verification contract reflects the current unreleased source state: 342 passing tests.

### Konfigurierbares Retry-Verhalten mit exponentiellem Backoff (Task 172) (2026-09-29)
- **Konfigurierbares exponentielles Backoff (`src/cloudlockfixer/settings.py`, `models.py`, `worker.py`):** Einführung von `DEFAULT_BACKOFF_BASE_SEC = 60` und `DEFAULT_BACKOFF_MAX_SEC = 3600` sowie Getter/Setter-Funktionen mit Validierung; deterministische Berechnung des nächsten Wiederholungsversuchs (`next_try_at`) mit $2^{(\text{retry\_count}-1)} \times \text{base\_sec}$, gedeckelt auf `max_sec`.
- **Fälligkeitsprüfung & Deferral-Tracking (`is_due()`, `Queue.retry_task()`, `Queue.retry_all()`):** Nicht fällige Tasks werden im Hintergrund-Worker nicht vorzeitig wiederholt (`deferred`-Zähler) und lösen keine unnötige Provider-Pausierung aus; manuelle Retry-Befehle setzen `next_try_at` sofort zurück.
- **CLI & Tray-Integration (`src/cloudlockfixer/cli.py`, `tray.py`):** `clf list` zeigt den nächsten geplanten Wiederholungsversuch (`nächster Versuch: ...`) an; `clf run-now` unterstützt `--backoff` und `--ignore-backoff` / `--force`; System-Tray nutzt Backoff für periodische Hintergrund-Durchläufe und führt manuelle Aktionen sofort aus.
- **Tier-2 Mehrsprachigkeit (i18n):** Vollständige Lokalisierung aller neuen Meldungen und Parameterbeschreibungen für Deutsch, Englisch, Spanisch, Chinesisch, Japanisch und Russisch mit 100% Translations-Parität (88 Keys).
- **Automatisierte Testsuite (`tests/test_retry_backoff.py`):** 7 neue Tests für Backoff-Berechnung, Fälligkeitsfilterung, Provider-Pause-Ausschluss, Settings-Persistenz und CLI-Flags.
- The verification contract reflects the current unreleased source state: 313 passing tests.

### Repository-Hygiene, CI Lifecycle Workflows, Lock Defense & NOTICE Attribution (Pfad A) (2026-09-28)
- **Kanonische NOTICE Attributionsdatei:** Root `NOTICE`-Datei formalisiert mit Urheberrechtsattribution für Lukas Geiger, file-bricks und open-bricks Umbrella unter MIT-Lizenz mit Querverweisen auf `LICENSE`, `THIRD_PARTY_LICENSES.md` und `THIRD_PARTY_LICENSES.txt`.
- **CI/CD Lifecycle Workflows (`auto-assign.yml`, `label-sync.yml`, `.github/labels.yml`):** Bereitstellung von `.github/workflows/auto-assign.yml` (`actions/github-script@v7`, `timeout-minutes: 5`, Concurrency `cancel-in-progress: true`), `.github/workflows/label-sync.yml` (`EndBug/label-sync@v2`, `timeout-minutes: 5`) und `.github/labels.yml` mit 11 Standard-Labels gemäß GOVERNANCE.md §4.2; Härtung von `tests.yml` mit globalem Compileall-Gate (`python -m compileall -q .`).
- **Multi-Host Cloud-Sync-, Lock- und Cache-Schutz in `.gitignore`:** Erweiterung um Multi-Host Sync-Muster (`*-MacBook*`, `*-IDEAPAD*`, `*_WORKSTATION*`, `*_WORKSTATION-LG*`, `*-WORKSTATION.*`, `*-WORKSTATION-LG.*`), kanonische Locks (`LOCK.user.*`, `LOCK.until.*`, `LOCK.condition.*`, `.automation-lock`), Test- und Coverage-Caches (`.pytest_temp/`, `.pytest_tmp*/`, `.tox/`) und OS-Dateien (`Desktop.ini`).
- **PEP 621 Standardisierung in `pyproject.toml`:** 20/20 gesättigte Keywords synchron mit GitHub-Topics; `license-files = ["LICENSE", "NOTICE", "THIRD_PARTY_LICENSES.md", "THIRD_PARTY_LICENSES.txt"]`; URLs für `Notice` und `Third-Party Licenses (Text)` in `[project.urls]` registriert; `[tool.pytest.ini_options]` mit `addopts = "-ra -v --basetemp=.pytest_temp"` und gehärtetem `norecursedirs` mit `.pytest_temp`, `.hypothesis`, `.turbo`, `.nyc_output`, `.tox`.
- **Level 1 SBOM & Lizenzaudit in `THIRD_PARTY_LICENSES.md` & `THIRD_PARTY_LICENSES.txt`:** Re-Audit Stand 2026-09-28 mit formalem Querverweis auf `NOTICE`, Bestätigung aller 10 Governance-Invarianten `INV-LOCAL-01` bis `INV-SLA-10`, unprivilegierter `RunAsInvoker` Non-Elevation Zertifizierung und 100% permissiver/LGPL dynamischer Verlinkungsisolation.
- **Dokumentations- und Kontext-Parität (`README.md`, `README.de.md`, `README.es.md`, `llms.txt`, `MARKETING-LOG.txt`):** Shields.io Badges für `Attribution: NOTICE` und `Verified: 2026-09-28` / `Geprüft: 2026-09-28` harmonisiert; `llms.txt` aktualisiert; `MARKETING-LOG.txt` Pfad A Revisionsbericht Stand 2026-09-28 ergänzt.
- **Automatisierte Vertragstests (`tests/test_metadata.py`):** Erweiterung um dedizierte Contract-Tests für kanonische NOTICE-Attribution, PEP 621 license-files und 20/20 Keywords, pytest Optionen und norecursedirs, erweiterte .gitignore Multi-Host/Lock-Muster, auto-assign und label-sync Workflows Concurrency/Timeouts/Permissions sowie Level 1 SBOM Recency und Querverweis.
- The verification contract reflects the current unreleased source state: 306 passing tests.

### Cross-Platform Prozessmanagement-Abstraktion (Task 169 / Phase 1) (2026-09-26)
- **Dedizierte Prozessmanagement-Abstraktion (`src/cloudlockfixer/process.py`):** Kapselung plattformspezifischer Prozessüberwachungs-, Beendigungs- und Startmechanismen für Windows, Linux und macOS in einem eigenständigen, modularen Subsystem (`check_process`, `kill_process`, `launch_process`, `get_posix_patterns`, `ProcessManager`).
- **Objektorientierte Fassade (`ProcessManager`):** Bereitstellung einer sauberen API für Lifecycle-Steuerung (`is_running`, `terminate`, `launch`) mit Unterstützung für Windows-Executables, macOS-Applikationen (`open -a`) und Linux-Binaries (`shutil.which`).
- **Refaktorisierung der Sync-Provider (`src/cloudlockfixer/providers.py`):** Migration der prozessbezogenen Prüfungen und Beendigungen auf das neue `process`-Modul unter vollständiger Abwärtskompatibilität für bestehende Test-Mocks.
- **Automatisierte Testsuite (`tests/test_process_cross_platform.py`, `tests/source_platform_smoke.py`):** 13 neue dedizierte Unit-Tests für Prozess-Erkennung, Taskkill/Pkill, Launch-Kandidaten, Proc-Fallback und Manager-Fassade sowie Smoke-Test in `source_platform_smoke.py`.
- The verification contract reflects the current unreleased source state: 298 passing tests.

### Windows Store Readiness & MSIX Desktop Bridge Packaging (2026-09-23)
- **Windows Store Packaging-Manifest (`store_package.json`):** Deklaration der vollständigen Publisher-Identität (`CN=52596601-BAB4-4F3F-B182-E8F3F273B202`), Identity `Geiger.CloudLockFixer`, Version `0.2.3.0`, `runFullTrust`-Capability, MIT-Lizenz und validierter HTTPS-URLs für Datenschutz und Support.
- **Desktop Bridge Manifest (`store_package/CloudLockFixer/AppxManifest.xml`):** Bereitstellung des kanonischen AppxManifest mit `TargetDeviceFamily Windows.Desktop` (10.0.17763.0 bis 10.0.26100.0), mehrsprachigen Ressourcen (`de-de`, `en-us`) und vollständigen Tile-Logos.
- **Store-Kacheln & Logo-Assets (`store_assets/`, `store_package/`, `releases/windowsstore/`):** Bereitstellung von `icon_44x44.png`, `icon_50x50.png`, `icon_150x150.png`, `icon_310x150.png`, `icon_310x310.png` und `StoreLogo.png` (50x50) mit validierten PNG-Signaturen.
- **Bilinguale Store-Listings & Microsoft Store Policy 10.1.3:** Erstellung von `STORE_LISTING.md` sowie `store_listing_de.md` und `store_listing_en.md` mit strikter Begrenzung auf maximal 7 suchbegriffskonforme Keywords ohne Fremdmarkenverletzungen.
- **Datenschutz & Support-Governance (`PRIVACY_POLICY.md`, `SUPPORT.md`, `WINDOWS_STORE_PREP.md`):** Zero-Egress Datenschutzrichtlinie nach DSGVO, Support-Leitfaden mit Sicherheits-Reporting und WACK-Zertifizierungsprotokoll (`releases/windowsstore/WACK_PROTOCOL.md`, `BUILD.md`, `store_settings.json`).
- **Store-Screenshot-Generator (`scripts/generate_store_screenshots.py`):** Automatisierte Erzeugung von 4 hochauflösenden 16:9-Präsentationsframes (1920x1080) für Partner Center und Dokumentation.
- **Automatisiertes Store-Readiness-Audit & Tests (`scripts/check_store_readiness.py`, `tests/test_store_readiness.py`):** 8 neue automatisierte Tests zur Überprüfung von Dokumenten, Kachelgrößen, Manifesten, Screenshots, URLs und Richtlinien-Konformität.
- The verification contract reflects the current unreleased source state: 285 passing tests.

### Cross-Platform Kontextmenü-Abstraktion (Task 170 / Phase 3) (2026-09-21)
- **Plattformübergreifende Kontextmenü-Abstraktion (`src/cloudlockfixer/contextmenu.py`):** Erweiterung des bisher Windows-spezifischen Kontextmenü-Moduls (`is_installed()`, `install()`, `uninstall()`) um native Unterstützung für Linux und macOS bei vollständiger Beibehaltung der bestehenden Windows-HKCU-Logik.
- **Linux-Desktop-Integration (GNOME/Nautilus & KDE/Dolphin):** Erzeugung von 3 ausführbaren Shell-Skripten (`01_delayed_rename.sh`, `02_delayed_move.sh`, `03_delayed_delete.sh`) in `$XDG_DATA_HOME/nautilus/scripts/CloudLockFixer/` mit Ausführungsrechten (`0o755`) und Argument-Verarbeitung (`$NAUTILUS_SCRIPT_SELECTED_FILE_PATHS` und `$@`) sowie Erstellung von `cloudlockfixer.desktop` unter `$XDG_DATA_HOME/kio/servicemenus/` für KDE/Dolphin mit korrekter Befehls- und Pfadquotierung.
- **macOS-Dienste & Schnellaktionen (`~/Library/Services`):** Automatisierte Erstellung von 3 `.workflow`-Bündeln (`CloudLockFixer - Delayed Rename.workflow`, `Move.workflow`, `Delete.workflow`) mit `Contents/Info.plist` (`NSServices`, `runWorkflowAsService`) und `Contents/document.wflow` (`RunShellScript`-Automator-Aktion via `plistlib`).
- **Automatisierte Testsuite & Smoke-Integration (`tests/test_contextmenu_cross_platform.py`, `tests/source_platform_smoke.py`):** 5 neue automatisierte Tests für Linux- und macOS-Installations-/Deinstallations-Roundtrips, Dateirechte, XML-Plist-Validierung, Exec-Quotierung und nicht-unterstützte Plattformen sowie headless Smoke-Validierung in CI-Workflows.
- The verification contract reflects the current unreleased source state: 277 passing tests.

### Discoverability, Visual Architecture & SBOM-Audit (Pfad B) (2026-09-18)
- **18-Punkte bilinguale Schnellnavigation & Anker-Parität (`README.md`, `README.de.md`):** Etablierung einer 1:1 symmetrischen 18-Punkte Schnellnavigation mit wechselseitigen HTML-Anker-IDs (`id="1-features"`, `id="features"` bis `id="18-security-policy--statutory-notice"`), dualer Sprachumschaltung und lückenloser Querverlinkung.
- **Zielgruppen-Personas & High-Intent SEO:** Vollständige Dokumentation von 4 Stakeholder-Personas (`[PERSONA-01]` bis `[PERSONA-04]`) sowie zweisprachigen High-Intent-Suchbegriffen zur gezielten Auffindbarkeit bei `cldflt.sys`-, OneDrive-, Dropbox- und Cloud-Sync-Sperren.
- **10-Dimensionen Vergleichsmatrix:** Strukturierte Differenzierung gegenüber 4 Alternativen (Windows Explorer/PowerShell, Kernel-Unlocker wie LockHunter/Unlocker, Ad-hoc-Skripte, Cloud-Web-UIs) mit direkter Zuordnung zu den Invarianten `INV-LOCAL-01` bis `INV-SLA-10`.
- **Duale Mermaid-Diagramme:** Ausbau des Systemarchitektur-Flussdiagramms (`flowchart TD`) und des End-to-End Task-Lifecycle-Sequenzdiagramms (`sequenceDiagram`) mit automatischer Nummerierung, Erkennung von `cldflt`-Treiber-Sperren, SHA-256 Digest-Abgleich und selektiver Provider-Pause/Resume-Logik.
- **SBOM & Drittanbieter-Lizenzinventar (`THIRD_PARTY_LICENSES.md`):** Erstellung eines vollständigen Software Bill of Materials (SBOM) mit SPDX-Identifikatoren für PySide6 (LGPL-3.0-only), shiboken6, PyInstaller, Pillow, pytest und ruff. Zertifizierung der dynamischen Bindung, des unprivilegierten Betriebs (`RunAsInvoker`) und der Zero-Copyleft-Isolation.
- **Gesetzlicher Haftungsausschluss (§ 521 BGB Gefälligkeitsrecht):** Verankerung des standardisierten Haftungsausschlusses für unentgeltliche Open-Source-Bereitstellung in `README.de.md`.
- **PEP 621 Projekt-URLs (`pyproject.toml`):** Ergänzung von `"Third-Party Licenses"` unter `[project.urls]`.
- **LLM-Kontext- & Log-Synchronisation (`llms.txt`, `MARKETING-LOG.txt`):** Aktualisierung der Zeitstempel auf 2026-09-18, Nachweis der 18-Punkte-Navigationsstruktur und Registrierung des Pfad B Audits.
- Verifikationsstand nach Pfad B: 272 bestandene Tests.

### Bugfix & Tokenizer-Härtung (Bugsweep Lauf #13) (2026-09-19)
- **Windows-Pfadtreue & Quote-Parsing in `parse_txt_line` (`src/cloudlockfixer/models.py`):** Ersatz des POSIX-spezifischen `shlex.split` durch dedizierte Tokenizer- und Ketten-Parser-Funktionen (`_split_chained_parts`, `_split_command_tokens`). Behebt das ersatzlose Löschen von Windows-Backslashes (`\`) in unquotierten Pfaden, Syntaxfehler (`ValueError: No closing quotation`) bei Pfadargumenten mit abschließendem Backslash in Anführungszeichen (z. B. `"C:\Data\Folder\"`) und fehlerhafte Ketten-Splits bei `&&` innerhalb von Anführungszeichen.
- **TDD-Regressionstests (`tests/test_bugsweep_regressions.py`):** Drei automatisierte Regressionstests (`test_parse_txt_line_unquoted_windows_paths`, `test_parse_txt_line_trailing_backslash_in_quotes`, `test_parse_txt_line_chained_with_ampersand_in_quotes`) hinzugefügt.

### Repository-Hygiene & CI-Workflow-Härtung (Pfad A) (2026-09-16)
- **CI-Workflow-Härtung (`tests.yml` & `source-platform-smoke.yml`):** Explizite `timeout-minutes: 15` auf allen Matrix-Jobs und Bestätigung von `cancel-in-progress: true` Concurrency Guardrails verankert.
- **Automatisierte Stale- & Welcome-Workflows (`stale.yml` & `welcome.yml`):** Tägliche Stale-Automation (`actions/stale@v10`, 30 Tage Inaktivität, 7 Tage Gnadenfrist, least-privilege `issues: write`, `pull-requests: write`, `timeout-minutes: 10`) und Begrüßungsworkflow (`actions/first-interaction@v3`, `timeout-minutes: 5`) mit Concurrency-Cancellation eingerichtet.
- **Erweiterte Multi-Host- & Cloud-Sync-Absicherung (`.gitignore`):** Zusätzliche Ignoriermuster für Windows-, Linux- & macOS-Konfliktdateien (`*conflicted copy*`, `* (Kopie)*`, `* (Copy)*`, `*-ASUS*`, `*-LAPTOP*`, `*-Mac Studio*`), Editor- und Merge-Backups (`*.orig`, `*.rej`), Test- & Tool-Caches (`.hypothesis/`, `.turbo/`, `.nyc_output/`) sowie Lock-Preservation (`!package-lock.json`).
- **PEP 621 Metadaten- & Tool-Standardisierung (`pyproject.toml`):** `[project.urls]` um `"LLM Ready"` und `"Marketing Log"` erweitert; `[tool.pytest.ini_options]` um `minversion = "7.0"` und `norecursedirs = [".git", ".pytest_cache", "__pycache__", "build", "dist"]` ergänzt.
- **Marketing- & Governance-Register (`MARKETING-LOG.txt`):** Kanonisches Marketing-, Discovery- und Governance-Register nach file-bricks Standard mit 4 Ziel-Personas, High-Intent-Suchbegriffen (EN/DE), 10 Governance- & Laufzeit-Invarianten (INV-LOCAL-01 bis INV-SLA-10) und aktuellem Pfad A Audit-Log (Stand 2026-09-16) etabliert.
- **Metadaten- & Kontext-Parität (`llms.txt`, `README.md`, `README.de.md`, `README.es.md`):** `llms.txt` Last-checked Timestamp auf 2026-09-16 synchronisiert, Test-Badges und Dokumentationsangaben auf 262 bestandene Tests angeglichen und `MARKETING-LOG.txt` verlinkt.
- **Automatisierte Vertragstests erweitert (`tests/test_metadata.py`):** 3 neue Vertragstests für CI-Workflow-Timeouts & Concurrency (`test_ci_concurrency_and_timeout_guardrails`), erweiterte `.gitignore` Multi-Host Schutzmuster (`test_gitignore_multihost_and_lock_defense`) und `MARKETING-LOG.txt` Governance-Integrität (`test_marketing_log_recent_hygiene_entry`) verankert.
- The verification contract reflects the current unreleased source state: 262 passing tests.

### GitHub- & Upstream-Synchronisation [SOFTWARE_GITHUB] (2026-09-14)
- **Upstream Fast-Forward (PR #1):** PR #1 (`5f030f5`) von `origin/main` via `git pull --ff-only` übernommen; Dokumentation der Arbeitsbaum-Historie und Taskwriter-Review in `ROADMAP.md` und `TODO.md` integriert.
- **Privacy- & Secret-Audit:** Verifikation von 0 hardcodierten Benutzerpfaden (`C:\Users\lukas`, `/home/lukas`), 0 API-Keys/Tokens/Secrets und sauberem Git-Tracking über alle Projektdateien.
- **Repository- & Metadatenpflege:** `llms.txt` Last-checked auf 2026-09-14 aktualisiert und Vertragstest in `tests/test_metadata.py` angeglichen.
- **Test- & Qualitätsverifikation:** 259/259 Pytest-Tests grün (100 %), `ruff check .` 0 Warnungen, Bytecode-Kompilierung fehlerfrei.
- The verification contract reflects the current unreleased source state: 259 passing tests.

### Bugfix Dateisystem-Operationen (Bug #12-2) (2026-09-12)
- **Hardlink-Move über Verzeichnisgrenzen hinweg (`ops.py`):** In `_do_move` prüfte die Case-Only-Rename-Erkennung fälschlicherweise nur `src.samefile(dst) and src.resolve().name == dst.name`. Bei Hardlinks in unterschiedlichen Ordnern mit gleichem Dateinamen führte dies dazu, dass der Move vorzeitig mit `"bereits am Ziel"` abbrach und die Quelle nicht entfernt wurde. Die Bedingung wurde präzise auf denselben kanonischen Pfad `src.resolve() == dst.resolve()` eingegrenzt, sodass dateisystemübergreifende Moves via `_verify_copy` verifiziert und die Quelle sauber unlinked wird.
- **Automatisierte Regressionstests (`tests/test_bugsweep_regressions.py`):** 2 neue Tests für Cross-Directory Hardlink Unlink und Task-Chain-Ausführung hinzugefügt.
- The verification contract reflects the current unreleased source state: 259 passing tests.

### Retry-Limit-Konfiguration & System-Toast-Benachrichtigungen (2026-09-11)
- **Konfigurierbare Retry-Limits (`settings.py` / `worker.py` / `cli.py` / `tray.py`):** Persistierbare Begrenzung von Wiederholungsversuchen (`max_retries`) in `settings.json` mit Hilfsfunktionen `get_max_retries()` und `set_max_retries()`. Standardmäßig unbegrenzt (Fire-and-Forget). CLI-Unterstützung via `clf run-now --max-retries N` und dynamisches Tray-Menü ("Max. Wiederholungen" mit Optionen Unbegrenzt, 3, 5, 10, 20).
- **System-Toast-Benachrichtigungen bei Dauerfehlern (`tray.py`):** Native Benachrichtigungen bei dauerhaft fehlgeschlagenen Tasks (`failed_permanent` nach Erreichen des Retry-Limits) und blockierten Tasks (`blocked` wegen Zielkonflikten). Konfigurierbar und persistierbar über Tray-Menü ("Desktop-Benachrichtigungen", `notifications_enabled`).
- **Tier-2 i18n-Erweiterung (`i18n.py` / `locales/translations.json`):** 7 neue Übersetzungsschlüssel für Benachrichtigungen, Menüeinträge und CLI-Hilfetexte mit 100 % Parität über alle 6 Sprachen (DE, EN, ES, ZH, JA, RU).
- **Automatisierte Vertragstests erweitert (`tests/test_notifications_and_retries.py`):** 8 neue automatisierte Unittests für Retry-Defaults, Persistenz, Validierung, Benachrichtigungs-Trigger, Unterdrückung bei Deaktivierung und CLI-Integration.

### Internationalisierung & Tier-2-Expansion (P-006) (2026-09-10)
- **4-stufige deterministische Fallback-Kette (`i18n.py`):** `t()` auf den Standard `target -> en -> de -> key` gemäß Policy P-006 erweitert. Export der kanonischen Konstanten `SUPPORTED_LANGUAGES`, `DEFAULT_LANGUAGE`, `FALLBACK_CHAIN` und `LANGUAGE_DISPLAY_NAMES`.
- **Translations-Manager & CI-Auditor (`manage_translations.py`):** Neuer CLI- und CI-Scanner zur automatischen Konsistenz- und Paritätsprüfung über alle 6 Sprachen (DE, EN, ES, ZH, JA, RU) mit `--check` und `--export-json`.
- **JSON-Katalog (`locales/translations.json`):** Maschinell lesbarer Übersetzungskatalog mit 100 % Parität für alle 79 Schlüssel exportiert und verifiziert.
- **Spanische Gesamtdokumentation (`README.es.md`):** Vollständige spanische Dokumentation mit 1:1 struktureller Parität, übersetzten Mermaid-Diagrammen und Ökosystem-Matrix (Tier-2).
- **Mehrsprachige Umschalter:** Sprachleiste in `README.md`, `README.de.md` und `README.es.md` auf `English | Deutsch | Español` standardisiert; `llms.txt` aktualisiert.
- **Automatisierte Vertragstests erweitert (`tests/test_i18n.py`):** 5 neue Tests für 4-Stufen-Fallback, Konstanten, JSON-Parität, Auditor-Check und spanische Dokumentations-Parität hinzugefügt.
- Verifikationsstand nach Tier-2-Expansion: 249 bestandene Tests.

### Technische Hygiene & CI-Härtung (Pfad A) (2026-09-10)
- **Patch-Versionsanhebung:** Version auf `0.2.3` angehoben und repositoryweit synchronisiert (`pyproject.toml`, `cloudlockfixer.__version__`, `RELEASE_GATE.md`, `README.md`, `README.de.md`, `llms.txt`).
- **Standardisierung der Pytest-Optionen:** `pyproject.toml` auf `addopts = "-ra -v"` standardisiert für detaillierte und reproduzierbare Testzusammenfassungen.
- **CI-Workflow-Härtung (`tests.yml`):** Bytecode-Kompilierungsschritt (`python -m compileall -q src tests`) integriert und Pytest-Aufruf auf `-ra -v` standardisiert.
- **Sicherheitsrichtlinie & SLA präzisiert (`SECURITY.md`):** Zweisprachige 48-Stunden-Reaktionszeit um eine verbindliche Triage-Zusage innerhalb von 5 Werktagen geschärft.
- **Versionskontroll-Härtung (`.gitignore`):** Multi-Host-Sync-Konfliktmuster (`*-WORKSTATION*`, `*-conflict-*`, `*.sync-conflict-*`, `* (kopie)*`, `* (copy)*`), Multi-Agent-Locks (`LOCK`, `LOCK.*`, `uv.lock`) sowie Coverage- und Cache-Artefakte (`.coverage.*`, `.wheel-smoke/`, `wheelhouse/`) abgesichert.
- **Automatisierte Vertragstests erweitert (`tests/test_metadata.py`):** 4 neue automatisierte Vertragstests für `.gitignore`-Hygiene, Pytest-Flags, CI-Compileall-Schritte und Changelog-Pfad-A-Eintrag verankert.

### Bugfix: Provider-Pfad-Sicherheit & Existenzprüfung (Bug #12-1) (2026-09-09)
- **Verhinderung relativer CWD-Pfade bei fehlendem APPDATA/LOCALAPPDATA (`providers.py`):** Behebung einer Schwachstelle (CWE-426 Untrusted Search Path), bei der nicht gesetzte Umgebungsvariablen `APPDATA`/`LOCALAPPDATA` zu relativen Pfaden führten und versehentlich Dateien im aktuellen Arbeitsverzeichnis als Provider-Konfigurationen geladen oder relative Binaries ausgeführt werden konnten.
- **Validierung und Filterung von Sync-Roots (`providers.py`):** `NextcloudProvider`, `DropboxProvider` und `OneDriveProvider` validieren nun gefundene Verzeichnisse strikt auf `p.is_absolute() and p.exists()`, um veraltete oder gelöschte Pfade nicht mehr als aktive Sync-Roots zu registrieren.
- **Regressionstest-Suite erweitert (`tests/test_bugsweep_regressions.py`):** 3 neue Regressionstests gegen relative CWD-Pfadübernahmen, nicht-existente Sync-Roots und relative Resume-Binaries verankert.
- Verifikationsstand nach Bugfix #12-1: 240 bestandene Tests.

### Plattform-Transfer: Provider-Abstraktion Linux & macOS (Phase 1) (2026-09-08)
- **Plattformübergreifende Prozessverwaltung (`providers.py`):** `_check_process()` und `_kill_process()` von reinem Windows-`tasklist`/`taskkill` auf Cross-Platform-Erkennung (`pgrep -f`, POSIX `/proc` Fallback, `pkill -f` mit Timeout und Verifikation) und Namens-Aliase für Linux/macOS umgestellt.
- **Provider-Erkennung auf macOS & Linux (`providers.py`):** Native Pfaderkennung für macOS (`~/Library/CloudStorage/` für OneDrive, Google Drive, Box, Dropbox; `~/Library/Mobile Documents/com~apple~CloudDocs` für iCloud; `~/Library/Preferences/Nextcloud/nextcloud.cfg` für Nextcloud; `~/Library/Application Support/` für Dropbox & Synology Drive) und Linux (`~/.config/Nextcloud/nextcloud.cfg`, `~/.dropbox/info.json`, `~/.SynologyDrive`, `~/pCloudDrive`) implementiert.
- **Plattformübergreifendes Resume:** Native Relaunch-Mechanismen für macOS (`open -a`) und Linux (Executable-Suche per `shutil.which`) für alle unterstützten Provider verankert.
- **Cross-Platform Vertragstests (`tests/test_providers_cross_platform.py` & `tests/source_platform_smoke.py`):** 17 neue Vertragstests für Prozessabstraktion, POSIX-Signalbehandlung, Pfad-Erkennung und Resume-Mechanismen implementiert.

### Standard-App-Icons, Multi-Layer ICO & Store-Readiness (2026-09-08)
- **Multi-Layer Windows-Icon & Desktop-Parität:** Hochauflösendes 7-Layer Windows ICO (`CloudLockFixer.ico`, `DesktopIcon.ico`, `resources/icon.ico`, `assets/icon.ico`) mit Standardauflösungen 16x16, 24x24, 32x32, 48x48, 64x64, 128x128 und 256x256 sowie Master-PNGs (1024x1024) in Root, `resources/` und `assets/` bereitgestellt.
- **PWA- & Mobile-Iconsuite (`mobile_icons/`):** Vollständige Mobile-/PWA-Icons (`icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon.png`, `favicon.ico`) inklusive standardkonformer `manifest.json`.
- **Windows Store Readiness Assets (`store_assets/`):** Standardkachel- und Store-Icons (`icon_44x44.png`, `icon_50x50.png`, `icon_150x150.png`, `icon_310x150.png` [Breitkachel], `icon_310x310.png` [Großkachel]) nach Windows-Store-Spezifikation erzeugt.
- **Vertragstestsuite für Icons & Assets (`tests/test_assets_and_icons.py`):** 5 neue Vertragstests für Master-Icons, Multi-Layer-ICO-Parität, PWA-Manifest und Store-Asset-Dimensionen verankert.

### Sicherheits- & Lizenzaudit (Software Security & License Audit) (2026-09-08)
- **Abhängigkeits-Schwellenwerte gehärtet (Vulnerability Floors):** Build-Abhängigkeit `Pillow` auf `>=12.3.0` angehoben (behebt 26 bekannte Sicherheitslücken in <=12.2.0, u. a. OS Command Injection via `WindowsViewer.get_command()` GHSA-4x4j-2g7c-83w6 und Decompression-Bomb-Bypass GHSA-45hq-cxwh-f6vc). `PySide6` auf `>=6.7.0` vereinheitlicht. `pyproject.toml` um `[project.optional-dependencies]` für `test` (`pytest>=9.1.1` gegen CVE-2025-7117 / GHSA-6w46-j5rx-g56g), `lint` (`ruff>=0.9.0`) und `build` (`PyInstaller>=6.0`, `Pillow>=12.3.0`) ergänzt.
- **Vollständiges Drittanbieter-Lizenzinventar (`THIRD_PARTY_LICENSES.txt`):** Drittanbieter-Inventar von 4 Zeilen auf alle direkten und transitiven Laufzeit-, Build-, Test- und Lint-Abhängigkeiten (`PySide6`, `shiboken6`, `PyInstaller`, `Pillow`, `altgraph`, `pyinstaller-hooks-contrib`, `packaging`, `pytest`, `pluggy`, `iniconfig`, `ruff`) erweitert, inklusive Upstream-URLs, Lizenztyp und MIT-Gültigkeitsgrenzen (LGPL-3.0 dynamische Bindung, PyInstaller Special Exception).
- **Härtung der Versionskontrolle (`.gitignore`):** Cloud-Sync-Konfliktkopienmuster (`*-WORKSTATION-LG*`, `*-ASUS-GEI*`, `*.conflict`, `*.sync-conflict-*`) explizit in `.gitignore` verankert.
- **Sicherheits- & Lizenzvertrags-Testsuite (`tests/test_security_license_contract.py`):** 6 neue Vertragstests für Schwachstellenschwellenwerte, Lizenzvollständigkeit, `.gitignore`-Muster, Ausschluss von Hardcoded-Entwicklerpfaden/Secrets, Zero-Egress-Offline-Hermetizität und zweisprachige 48h-SLA-Sicherheitsrichtlinie.

### Marketing, Design & Auffindbarkeit (Pfad B) (2026-09-06)
- **Interaktive Mermaid-Architektur- und Ablaufdiagramme:** Aufnahme zweier interaktiver Mermaid-Diagramme (`flowchart TD` für Ingestion-Kanäle, Queue-Orchestrierung, Cloud-Provider-Sensorik und Ausführung mit SHA-256-Kopieüberprüfung; `sequenceDiagram` für End-to-End-Tasklebenszyklus, Sperrerkennung und Fallback-Auflösung) in `README.md` und `README.de.md`.
- **Zweisprachige Schnellnavigation & Kernfähigkeiten-Tabelle:** 14-Punkte-Schnellnavigation mit Direktankern sowie tabellarische Übersicht der Kernfähigkeiten und Governance-/Sicherheitsgarantien (`copy+delete`-Fallback, atomare Mehrschrittketten, Multi-Cloud-Provider-Sensorik, Zero-Egress, Least Privilege und idempotente Retry-Engine).
- **Geschwister-Ökosystem-Matrix:** Verknüpfungsmatrix zu Partner-Repositories innerhalb von `file-bricks`, `open-bricks`, `ellmos-ai`, `dev-bricks` und `doc-bricks`.
- **Sicherheitsrichtlinie & Unterstützte Versionen:** Aufnahme der formalen Versionstabelle (`0.2.x`, `< 0.2.0`) in `SECURITY.md` in Deutsch und Englisch.
- **Metadaten- & Vertragstestsuite erweitert:** 4 neue Vertragstests in `tests/test_metadata.py` für Mermaid-Diagramme, Geschwister-Ökosystem, Schnellnavigation und Versionstabelle.
- The verification contract reflects the current unreleased source state: 215 passing tests.

### Behoben / Fixed (2026-08-29)
- **Terminal fehlende Move-/Rename-Quellen:** Sicher fehlende aktuelle Quellen werden aus der Provider-Eskalation ausgeschlossen. Die normale Ausführung entscheidet danach race-sicher zwischen idempotentem Erfolg und terminaler Blockierung. Bestehende v1-Queues werden beim nächsten Lauf ohne Schemawechsel idempotent aktualisiert.
- **Provider-Eskalation:** Für die Pause werden nur noch Pfade des aktuell anstehenden Kettenschritts betrachtet. Erfolgreiche Move-/Delete-Abläufe und retryfähige Cloud-Sperren behalten ihr bisheriges Verhalten.

### Behoben / Fixed (Bugsweep 2026-08-24)
- **Case-Only Rename/Move auf case-insensitiven Dateisystemen (`ops.py`):** Behebung eines Fehlers, bei dem reine Groß-/Kleinschreibungsänderungen (z. B. `foo.txt` → `FOO.TXT` oder `dir` → `DIR`) auf NTFS/macOS fälschlich als `bereits am Ziel` bewertet wurden, ohne die Namensschreibweise auf dem Datenträger zu aktualisieren. `_do_move` unterscheidet nun echten Gleichstand von Case-Only-Umbenennungen und wendet die Umbenennung direkt via `os.replace` bzw. über einen zweistufigen Zwischenschritt an.
- **Regressionstestsuite (`tests/test_bugsweep_regressions.py`):** 6 neue Testfälle für Datei- und Ordner-Case-Renames, Direkt-Rename, Zwischenschritt-Fallback bei Locks, `same_case`-Idempotenz und Worker-Task-Abarbeitung hinzugefügt.
- Gesamte Testsuite auf **199 Tests** erweitert (100% grün).

### Technische Hygiene & CI-Härtung (Pfad A) (2026-08-24)
- **CI-Matrix & Concurrency-Härtung:** GitHub Actions CI-Workflows (`.github/workflows/tests.yml` und `.github/workflows/source-platform-smoke.yml`) um Concurrency-Steuerung (`cancel-in-progress: true`), standardisierte Actions (`actions/checkout@v4`, `actions/setup-python@v5`), Python 3.10-3.13 Matrix und `ruff check .` Lint-Gate erweitert.
- **PEP 621 Standard Classifiers & URLs:** `pyproject.toml` um standardisierte Keywords, `[tool.ruff.lint]` und vollständige `[project.urls]` (Homepage, Documentation, Repository, Bug Tracker, Changelog, Security Policy, Parent Org, Umbrella Ecosystem) gehärtet.
- **Sicherheitsrichtlinie (SECURITY.md):** Doppelten Header-Block bereinigt, direkten Dachverband-Sicherheitskontakt `lukas@open-bricks.org` neben `security@ellmos.ai`, `support@lukasgeiger.com` und `info@file-bricks.org` verankert, direkten GitHub Security Advisories Link ergänzt und Zero-Egress-/Local-First-Invarianten bekräftigt.
- **Automatisierte Metadaten- & Invarianten-Vertragstestsuite:** Neue Testsuite in `tests/test_metadata.py` mit 8 Contract-Tests implementiert (PEP 621 Metadaten, URLs, Sicherheitsrichtlinie, CI Matrix & Concurrency, Zero-Egress/Offline Standardbibliotheks-Hermetizität, zweisprachige README-Parität, llms.txt Integrität, Versions-Parität).
- **Badges & Doku-Synchronisation:** `README.md`, `README.de.md` und `llms.txt` auf Python 3.10-3.13, CI-Status, Security-Policy und 199 verifizierte Tests synchronisiert.
- 199/199 verifizierte Pytest-Tests (100% grün).

### Hinzugefügt / Added
- **Task-Wiederaufnahme & Retry-Steuerung (P1):** Neue CLI-Befehle `clf retry <id>`
  und `clf retry-all` zur atomaren Wiederaufnahme fehlgeschlagener (`failed`) oder
  blockierter (`blocked`) Aufgaben zurück in den `pending`-Zustand (`retry_count = 0`,
  `last_outcome = "retryable"`). Partieller Fortschritt (`step_index`, `Step.copied`)
  und Fehlerprotokolle bleiben erhalten.
- **Wiederaufnahme-Aktion im Tray:** Kontextsensitive Menüaktion („Fehlgeschlagene wiederholen“ /
  „Retry failed tasks“) mit Zähler-Anzeige im Tray-Menü, die bei fehlgeschlagenen Tasks
  aktiviert wird und per Klick die Queue reaktiviert und sofort ausführt.
- **Queue-Methoden `retry_task()` und `retry_all()`:** Atomare, thread-sichere Methoden in
  `src/cloudlockfixer/models.py` für die gezielte und gesammelte Wiederaufnahme.
- **Tier-2 I18N-Expansion (Policy P-006):** Vollständige Unterstützung für 6 Sprachen
  (Deutsch `de`, Englisch `en`, Spanisch `es`, Chinesisch `zh`, Japanisch `ja`,
  Russisch `ru`) über alle 78 Übersetzungsschlüssel im strukturierten Dict-Katalog
  in `src/cloudlockfixer/i18n.py`.
- Erweiterte Spracherkennung in `i18n.detect_language()` und `settings.resolve_language()`
  für `es`, `zh`, `ja` und `ru`.
- Neues Sprachauswahl-Menü in `src/cloudlockfixer/tray.py` mit direkter Umschaltung
  aller 6 Sprachen inklusive Neustart-Hinweis.
- **Synology Drive & Daemon-Fallback:** `SynologyDriveProvider.resume()` startet nun
  auch `SynologyDrive.exe` als Fallback, falls die `cloud-drive-ui.exe`-GUI nicht
  vorhanden ist.

### Hinzugefügt / Added
- PEP 621 `pyproject.toml` mit Paketmetadaten, Pytest-Konfiguration und CLI-Entrypoint.
- Shields.io Badges (Tests, Python-Versionen, Lizenz, LLM-Ready) und LLM-Integrationshinweis in `README.md`.

### Geändert / Changed
- Worker-Ausgänge sind jetzt persistiert als `done`, `retryable`, `blocked`
  oder `permanent`. Ein bestehendes Ziel wird als sichtbarer `blocked`-Konflikt
  behandelt; nachweislich fehlende Move-/Rename-Quellen ohne vorhandenes Ziel
  werden terminal blockiert.
- Copy+delete-Retries behandeln eine bereits vollständig vorhandene Zielkopie
  nicht mehr als Zielkonflikt, falls das `copied`-Flag vor der Persistenz
  verloren ging; die Quelle wird dann idempotent entfernt.
- ROADMAP und TASKPLAN-Readback auf den verifizierten Retry-Vertrag (unbegrenzter
  Standard, 168 Tests) korrigiert.
- Retryfähige Aufgaben bleiben standardmäßig unbegrenzt `pending`, statt nach
  fünf Versuchen als dauerhaft fehlgeschlagen verworfen zu werden. Ein
  endliches Limit bleibt als expliziter Worker-Parameter verfügbar; eine
  Regression deckt mindestens sechs Fehlversuche ab.
- Volume-Label-Erkennung für Google Drive und pCloud verwendet nun eine
  normalisierte Exakt-Allowlist statt einer unsicheren Teilstring-Suche; frei
  umbenannte Laufwerke werden dadurch nicht als Cloud-Mount fehlklassifiziert.
- `RELEASE_GATE.md` hält die kanonische Source-Version 0.2.2, den historischen
  v1.0.0-Tag und die offenen Windows-/Security-Gates getrennt fest.
- `llms.txt` mit `Last-checked: 2026-08-24` Header versehen.
- Technische Hygiene & Doku-Wartung (Pfad A): 193/193 Pytest-Tests verifiziert und `llms.txt` Verification Timestamp auf 2026-08-24 aktualisiert.
- Development now follows Plan D: the verified Git working tree lives outside
  OneDrive, while OneDrive keeps the project pointer and documentation. GitHub
  remains the canonical code and synchronization source.
- `llms.txt` now reflects the current unreleased source state: 199 passing
  tests, the cross-platform data directory and Linux/macOS autostart contracts,
  the source-platform smoke test entry point, and the expanded provider set
  through Box, Nextcloud, pCloud and Synology Drive.
- Tray wording now says `Open data folder` / `Datenordner öffnen` instead of
  `Open queue/log`, because the action opens the local app folder with
  `queue.txt` and log files rather than a dedicated queue/log view.
- README.md, README.de.md and the roadmap/TODO notes now use the live 199-test
  suite count and distinguish packaged Windows scope from Linux/macOS source
  support and the implemented Linux XDG/macOS LaunchAgent integrations.

### Hinzugefügt / Added
- **macOS LaunchAgent autostart:** `autostart.py` now atomically writes,
  validates, refreshes and removes
  `~/Library/LaunchAgents/com.cloudlockfixer.agent.plist`. `plistlib` preserves
  argument boundaries and XML escaping. Three focused contracts plus the
  `macos-latest` source-platform smoke cover roundtrip, stale/malformed plist
  repair and paths with spaces or XML metacharacters. This is source-level
  evidence; a real Mac login/launchctl and GUI/cloud-client run remain open.
- **Linux XDG autostart:** `autostart.py` now writes, validates, refreshes and
  removes `cloudlockfixer.desktop` below `$XDG_CONFIG_HOME/autostart` (or
  `~/.config/autostart`) with an escaped `Exec` command and atomic replacement.
  Three focused contracts plus the Linux source-platform smoke cover roundtrip,
  stale-entry refresh and escaping; a real Ubuntu/WSL roundtrip also passed.
- `tests/test_docs_contract.py` verifies that `llms.txt` keeps the release
  version in sync with `cloudlockfixer.__version__` and that the published test
  count in the README files, `llms.txt` and `CHANGELOG.md` matches the actual
  collected pytest suite size.
- **Cross-platform data directory abstraction:** `paths.data_dir()` now uses
  the Windows `%LOCALAPPDATA%\CloudLockFixer` location, macOS
  `~/Library/Application Support/CloudLockFixer`, and Linux
  `$XDG_DATA_HOME/cloudlockfixer` with `~/.local/share/cloudlockfixer` fallback.
  Five focused path tests cover the platform branches without target hardware.
- **Cross-platform source support revalidated:** Linux/macOS source support is
  now treated as done at source-smoke level, backed by
  `tests/source_platform_smoke.py`, the existing GitHub Actions matrix for
  `ubuntu-latest` and `macos-latest`, and a fresh local 76-test verification.
  Native packages and real target-platform integration remain release scope.
- **Synology Drive provider (Windows):** root auto-discovery via the official
  default sync folder `~/SynologyDrive`, process detection via
  `cloud-drive-ui.exe`, and resume support via the local
  `%LOCALAPPDATA%\\SynologyDrive\\SynologyDrive.app\\bin\\cloud-drive-ui.exe`
  installation path. Covered by focused provider discovery, routing and resume
  tests.
- **Synology custom sync roots (Windows):** `SynologyDriveProvider` now scans
  local Synology app-data config files (`*.json` / `*.conf` / `*.cfg`) for
  `local_path` / `localPath` entries and accepts existing custom sync folders
  in addition to the default `~/SynologyDrive` root. Covered by focused JSON-
  and line-format provider tests.
- **pCloud provider (Windows):** `PCloudProvider` erkennt pCloud Drive als virtuellen
  Laufwerks-Mount (`mount_type="virtual"`) per `GetVolumeInformationW`-Volume-Label-Scan
  (Label muss "pCloud" enthalten). Prozesssteuerung via `pCloud.exe`; Resume sucht in
  `%LOCALAPPDATA%\Programs\pCloud\`, `C:\Program Files\pCloud\` und
  `C:\Program Files (x86)\pCloud\`. Da `mount_type="virtual"`, wird der Provider
  korrekt vom Pause-Guard ausgeschlossen. 9 neue Tests in `test_providers_multi.py`.
- **Box provider (Windows):** root auto-discovery via `~/Box` plus optional `CustomBoxLocation` registry path, process detection via `Box.exe`, and pause/resume support.
- **Nextcloud provider (Windows):** root auto-discovery via `%APPDATA%\\Nextcloud\\nextcloud.cfg` plus default `~/Nextcloud`, process detection via `nextcloud.exe`, and pause/resume support.
- README.md, README.de.md and `llms.txt`: added discovery/search context for
  OneDrive access-denied, `cldflt.sys`, Windows Cloud Files filter, error
  `0x8007016A`, and cloud-sync locked-folder retry workflows.

### Behoben / Fixed
- **Sichere Einzelwiederholung:** `clf retry <id>` lehnt nun erledigte und bereits
  laufende Aufgaben ab, statt sie still wieder in die Queue zu stellen. Die CLI
  nennt den aktuellen Status, sodass ausschließlich fehlgeschlagene oder blockierte
  Aufgaben wiederholt werden können.
- **Tray-Einstellungsfehler sind erklärt:** Wenn Windows Autostart oder das
  Explorer-Kontextmenü nicht anlegen beziehungsweise entfernen kann, setzt die
  App das Häkchen weiterhin auf den tatsächlichen Zustand zurück und zeigt nun
  zusätzlich eine fokussierbare, lokalisierte Fehlermeldung. Ein
  Regressionstest deckt beide abgewiesenen Umschalter ab.
- **Failed-Tasks sind im Status sichtbar:** Tasks, die nach dem Retry-Cap auf
  `status="failed"` stehen, werden jetzt von `models.status_counts()` separat
  gezählt und bleiben dadurch im Tray-Status sowie in der CLI-Run-Zusammenfassung
  sichtbar, statt bei leerer Pending-Queue als "keine offenen Aufgaben" zu
  verschwinden. 3 neue Regressionstests decken Counter, Tray-Status und
  i18n-Formatierung ab.
- **Review-Fixes (2026-07-12):**
  - **Virtual-Mount-Guard im Präventiv-Wächter:** `PreventiveWatcher.tick()`
    pausiert virtuelle Provider (Google Drive, pCloud) nie mehr; `tray.py`
    registriert für sie gar keinen Wächter — sonst risse der Prozess-Kill den
    Laufwerks-Mount ab.
  - **Robuster Laufwerks-Scan:** `_get_volume_label()` umschließt die Abfrage mit
    `SetThreadErrorMode(SEM_FAILCRITICALERRORS)` (verhindert die blockierende
    „Kein Datenträger"-Dialogbox) und fragt via `GetDriveTypeW` nur `DRIVE_FIXED`
    und `DRIVE_REMOTE` ab — Wechseldatenträger/CD-ROMs werden übersprungen.
  - **Retry-Cap statt Endlos-Retry:** dauerhaft scheiternde Tasks werden nach
    `DEFAULT_MAX_RETRIES` (5) auf `status="failed"` gesetzt (mit aussagekräftiger
    Fehlermeldung, i18n de/en) und nicht mehr aufgegriffen.
  - **Watcher/Worker-Race behoben:** jede Provider-Instanz hat einen eigenen
    `threading.RLock`, der `pause()`/`resume()` zwischen Wächter- und
    Worker-Thread serialisiert (kein globales Lock; Parallelität verschiedener
    Provider bleibt erhalten).
  - README/README.de: Provider-Liste um pCloud + Synology Drive ergänzt,
    Testzahl auf 144 aktualisiert. 12 neue Regressionstests in
    `tests/test_review_fixes_2026_07_12.py`.
- **Tray task dialog now supports files as well as folders:** the GUI no longer
  forces source selection through a folder-only picker, so delayed rename/move/delete
  actions cover the same file/folder scope that the product documentation promises.
- **Autostart in packaged builds:** PyInstaller/Frozen builds now register the
  packaged executable instead of the source-tree `clf_launcher.pyw`.
- `tests/source_platform_smoke.py`: headless Smoke-Tests für Linux und macOS — prüft Modul-Import, Version, `ops`-Operationen (rename/move/delete), `models.Queue`-Persistenz, `paths.data_dir()` und `worker.run_once()` ohne Cloud-Client oder GUI.
- `.github/workflows/source-platform-smoke.yml`: CI-Matrix für `ubuntu-latest` und `macos-latest`, die die Smoke-Tests bei jedem Push/PR auf `main` ausführt.

### Behoben / Fixed
- **Copy-Verifikation vor Löschen:** Der Copy+Delete-Fallback prüfte bislang nur
  Dateizahl und Gesamtgröße. Eine beschädigte Kopie mit identischer Größe konnte
  deshalb als vollständig gelten und das Löschen der Quelle freigeben.
  `_payload_signature()` berücksichtigt jetzt einen streamingfähigen SHA-256-
  Inhaltsdigest inklusive relativer Dateinamen; der Regressionstest deckt zwei
  gleich große Dateien mit abweichenden Bytes ab.
- **Bug #BW-1 — GoogleDriveProvider.resume() semantische Versionssortierung:**
  `sorted(glob("*/GoogleDriveFS.exe"), reverse=True)` nutzte lexikografische Sortierung;
  Versionsordner wie `"9.0.0"` rangierten dabei über `"62.0.1"` (`'9' > '6'`
  zeichenweise). Fix: neue Hilfsfunktion `_gdrive_version_key(p)` parst den
  Verzeichnisnamen als Integer-Tupel; `_RESUME_BASE` als Klassenattribut ermöglicht
  zudem sauberes Monkeypatching in Tests. Betrifft nur Installationen mit mehreren
  parallelen Google-Drive-Versionen (z. B. nach unvollständigem Update). Test:
  `test_googledrive_version_sort_key_is_semantic`, `test_googledrive_resume_picks_highest_semantic_version`.
- **Bug #BW-2 — PreventiveWatcher.tick() ignorierte resume()-Rückgabewert:**
  `self.provider.resume()` wurde ohne Prüfung des Rückgabewerts aufgerufen. Bei
  Fehlschlag (z. B. Prozess-Start verweigert) blieb `_paused_by_us=False` und
  `_last_activity=None` — der Watcher lief keinen neuen Cooldown, der Provider
  pausierte dauerhaft bis zum App-Neustart. Symmetrisch zum bereits in v0.2.2
  behobenen `pause()`-Bug. Fix: bei `resume() == False` werden `_paused_by_us=True`
  und `_last_activity=self._time()` wiederhergestellt, um nach dem nächsten
  Cooldown einen Retry zu ermöglichen. Test: `test_watcher_tick_retries_resume_after_failure`.
- **Robustheit #BW-R — _check_process() Groß-/Kleinschreibungsvergleich:**
  `exe_name in out` war case-sensitiv; Windows' `tasklist` gibt Prozessnamen in der
  tatsächlichen Binär-Schreibweise zurück (z. B. `Nextcloud.exe`, nicht
  `nextcloud.exe`). Fix: `exe_name.lower() in out.lower()`. Test:
  `test_check_process_case_insensitive_exe_name`.

### Behoben / Fixed
- **Bug 4 — falsches „completed" bei leerem Verzeichnis mit gesperrtem Eigen-Handle:**
  `_delete_dir_skip_locked()` meldete Erfolg anhand von `len(locked) == 0`. Ein
  LEERER Ordner, dessen eigenes Handle gesperrt ist (kein gesperrtes Kind, sondern
  der Ordner selbst — z. B. von `SearchIndexer.exe` gehalten), hat keine gesperrte
  Innendatei; das verschluckte `p.rmdir()`-`OSError` wurde so fälschlich als gelöscht
  gewertet. Folge: Der Worker markierte den Task „completed" und verwarf ihn, statt
  ihn erneut zu versuchen — der Ordner blieb für immer liegen. Fix: Erfolg wird jetzt
  am echten FS-Zustand gemessen (`not p.exists()`); `_delete_path()` liefert für den
  Eigen-Handle-Lock eine eigene Retry-Meldung. Tests: `TestEmptyDirOwnHandleLocked`
  (4 Tests). Ursache empirisch bestätigt (Windows Search Indexer, 2026-06-13).
- Guard in `_refresh_status()` against race between queue reload and worker thread.
- Thread-safe dict snapshot in `_watcher_tick` (tray).
- `tick_all()` helper extracted; real snapshot test added.

## [0.2.2] - 2026-06-06

### Behoben / Fixed
- Context menu command broken when app was installed from a PyInstaller `.exe`
  (resolved path used for registry key; now uses the correct exe path).
- `UnicodeDecodeError` in `_ingest_txt` now caught and skipped.
- `isinstance`-guard added for Dropbox section fields in provider detection.
- Unknown step fields in `Task.from_dict` are now filtered out silently.
- `ValueError` raised instead of `json.JSONDecodeError` for UTF-8-corrupted
  settings/models files.
- `pause()` return value now checked in watcher; `_paused_by_us` reset on failure.

## [0.2.1] - 2026-06-05

### Behoben / Fixed
- EBUSY-safe directory deletion and lock-error detection in `ops.py`.
- `is_installed()` now checks all `_BASES`, not only the first one — prevents
  false negatives when `BASES[0]` was removed but `BASES[1]` was still present.
- `--chain` now catches `ValueError` from `parse_txt_line` and returns exit code 2
  instead of an unhandled traceback.
- `DropboxProvider._detect_roots` guarded against non-dict JSON.
- `_ingest_txt` writes `queue.txt` atomically (tmp + replace).
- `Settings.load()` returns default when JSON root is not a dict.
- `Settings` write path uses atomic tmp-replace.
- Watcher timer now starts after the first watch-dir is added (tray fix).
- Double backslash in registry verb-key paths (context menu) corrected.
- `Queue.load` tolerates non-dict JSON root (prevents `AttributeError`).

## [0.2.0] - 2026-05-30

### Hinzugefügt / Added
- **Windows Multicloud Support:** Google Drive, Dropbox, and iCloud providers —
  auto-detection of roots, pause/resume support.
- **i18n support:** German and English UI, auto-detected from system locale.
- **GitHub Actions workflow** for Windows smoke tests on Python 3.10, 3.11, and 3.12.
- `llms.txt` with canonical machine-readable project context.
- `docs/DESIGN.md`, `ROADMAP.md`, `PORTIERUNGSPLAN.md`, `TODO.md`.
- Three core bug fixes after first real-world test: verify-cleanup,
  watcher-resume, queue-race.

### Geändert / Changed
- Locale detection no longer uses Python's deprecated `locale.getdefaultlocale()`.
- Roadmap and README updated to reflect current i18n and multicloud implementation.
- Tests: **88 passing** (core + P2/P3 + i18n + multicloud regressions).

## [1.0.0] - 2026-05-30

### Erstveröffentlichung / Initial release

- **Core:** Delayed file operations (rename / move / delete) with copy+delete as
  universal primitive, bypasses the Windows Cloud Files filter (`cldflt`). /
  Verzögerte Datei-Operationen mit copy+delete als Primitive.
- **Chains:** 1–4 steps per task; destructive steps only after preceding step
  succeeds (no data loss). / Ketten aus 1–4 Schritten; sicher geordnet.
- **Worker:** runs on start, periodically (default 2 h), and on demand, with retry.
- **CLI:** `clf add --rename|--move|--delete|--chain`, `list`, `run-now`.
- **queue.txt:** Human/LLM-readable input format.
- **Tray (PySide6):** task dialog, "Run now", interval, autostart.
- **OneDrive provider:** pause/restart sync client during operation.
- **Explorer context menu (P2):** delayed rename/move/delete, opt-in via tray toggle.
- **Preventive watcher (P3):** monitors change rate of configured folders and
  pauses/resumes the sync client (stat-only, opt-in).
- 17 passing tests.
