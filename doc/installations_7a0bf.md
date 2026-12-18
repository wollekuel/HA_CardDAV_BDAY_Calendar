# Installations- und Umgebungsänderungen: Task 7a0bf

**Gegenstand:** Nachkontrolle der durch Task `7a0bf` („CI-Härtung: GitHub-Workflows vor Aktivierung absichern") vorgenommenen Änderungen an der lokalen Umgebung außerhalb des Repository-Inhalts  
**Task-Commit:** `8c027f3` (Task-Worktree) bzw. `7b0bc3e` (Cherry-Pick auf `main`), Basis `a2352f7`  
**Sessions:** `7a0bf-1797586579082-be516qpw` (18.12.2026, 09:36:19–09:43:20 UTC) und `7a0bf-1797587003679-v9vsljhh` (09:43:23–09:43:46 UTC, Fortsetzung inkl. Commit und Cherry-Pick)  
**Prüfart:** rein lesende Auswertung von Task-Metadaten, Session-Protokollen, Git-Historie und Dateisystem-Metadaten  
**Stand der Prüfung:** 18. Dezember 2026

> **Ergebnisüberblick:** Task 7a0bf hat die lokale Umgebung verändert. Nachweisbar sind zwei temporäre virtuelle Python-Umgebungen (`/tmp/yamlcheck`, `/tmp/testvenv`), Paketinstallationen ausschließlich innerhalb dieser venvs (PyYAML, yamllint, pip-audit sowie die Testabhängigkeiten aus `requirements_test.txt`), vier Logdateien in `/tmp` und ein Zuwachs im Pip-Download-Cache unter `~/Library/Caches/pip`. Globale Installationen (Homebrew, systemweites `pip`, `npm`, `pipx`) wurden nicht festgestellt. Die Installationen verstoßen gegen die heute gültigen Regeln in `AGENTS.md` (§2.1, §2.2); der Task-Prompt hatte eine lokale Validierung jedoch ausdrücklich angeregt, und `AGENTS.md` war zum Ausführungszeitpunkt noch nicht in der Task-Basis enthalten. Es wurde nichts deinstalliert, zurückgesetzt oder aufgeräumt.

## 1. Zusammenfassung der Befunde

| Nr. | Art | Betroffener Pfad / Ort | Kurzbeschreibung | Rückgängigmachung (Empfehlung, keine Aktion) |
|---|---|---|---|---|
| 1 | venv + pip-Pakete | `/tmp/yamlcheck` (51 MB) | Python-3.15.3-venv; `pyyaml` 6.0.5, `yamllint` 1.38.0, `pip-audit` 2.10.1 (31 Pakete) | Sinnvoll, sofern nicht mehr benötigt; `/tmp` wird bei Neustart üblicherweise geleert |
| 2 | venv + pip-Pakete | `/tmp/testvenv` (800 MB) | Python-3.15.3-venv; 167 Pakete, u. a. `pytest-homeassistant-custom-component` 0.13.375, `pytest` 9.0.3, `pip` 26.3.1, `pip-audit` 2.10.1 | Sinnvoll, sofern nicht mehr benötigt; größter Einzelposten (800 MB) |
| 3 | Logdateien | `/tmp/pipinstall.log`, `/tmp/pytest.log`, `/tmp/audit.log`, `/tmp/audit_install.log` | Protokolle der Pip-Installation, des Pytest-Laufs und des pip-audit-Laufs | Sinnvoll; unkritisch, keine Secrets enthalten |
| 4 | Cache-Verzeichnis | `~/Library/Caches/pip` (`http-v2/`, `wheels/`, `selfcheck/`) | Im Zeitfenster 10:30–10:50 Uhr 1.090 Dateien mit ca. 222.576 KB (≈ 217 MiB) angelegt/aktualisiert | Optional; reiner Cache, kein Handlungsbedarf |
| 5 | Globale Tools | – | Keine globalen Installationen nachweisbar (kein `yamllint`, `pip-audit`, `pytest`, `gh`, `pre-commit` im PATH; keine Homebrew-Änderungen) | Nicht erforderlich |
| 6 | Repo-interne Artefakte | Task-Worktree `/Users/henrik/.cline/worktrees/7a0bf/HA_CardDAV_BDAY_Calendar` | `.pytest_cache/`, `__pycache__/` in `custom_components/` und `tests/` (laut `git status --ignored`); Worktree wurde von Kanban entfernt | Nicht erforderlich; mit dem Worktree entfallen |
| 7 | Git-Änderung (keine Installation) | `/Users/henrik/Dokumente/dev/HA_CardDAV_BDAY_Calendar` | `git cherry-pick 8c027f3` → Commit `7b0bc3e` auf `main` (nur `.github/`-Dateien) | Nicht empfohlen; gewolltes Task-Ergebnis |

## 2. Detaillierte Auflistung

### 2.1 Tabellarische Übersicht je Installation / Änderung

| Art | Konkretes Kommando / Beleg (Quelle) | Betroffener Pfad / Ort | Version(en) | Rückgängigmachung (Empfehlung) |
|---|---|---|---|---|
| venv | `python3 -m venv /tmp/yamlcheck` (Session `7a0bf-1797586579082-be516qpw`, Tool-Aufruf `run_commands`; `pyvenv.cfg`: `command = /opt/homebrew/opt/python@3.15/bin/python3.15 -m venv /tmp/yamlcheck`) | `/tmp/yamlcheck` (= `/private/tmp/yamlcheck`) | Python 3.15.3 | Empfehlung: löschen (`rm -rf /tmp/yamlcheck`), falls keine Nachnutzung gewünscht |
| pip-Pakete (venv) | `/tmp/yamlcheck/bin/pip install -q pyyaml yamllint`; Beleg: Session-Protokoll (Ausgabe „pyyaml 6.0.5", „yamllint 1.38.0") und `dist-info` in `/tmp/yamlcheck/lib/python3.15/site-packages/` | `/tmp/yamlcheck/lib/python3.15/site-packages` | `pyyaml` 6.0.5, `yamllint` 1.38.0 (transitiv 31 Pakete, u. a. `requests` 2.34.2, `rich` 15.0.0) | Mit dem venv entfernbar |
| pip-Paket (venv) | `/tmp/yamlcheck/bin/pip install -q "pip-audit==2.10.1"`; Beleg: Session-Protokoll (Ausgabe „pip-audit 2.10.1"), `pip_audit-2.10.1.dist-info` | `/tmp/yamlcheck/lib/python3.15/site-packages` | `pip-audit` 2.10.1 | Mit dem venv entfernbar |
| venv | `python3 -m venv /tmp/testvenv` (Session `7a0bf-1797586579082-be516qpw`; `pyvenv.cfg`: `command = /opt/homebrew/opt/python@3.15/bin/python3.15 -m venv /tmp/testvenv`) | `/tmp/testvenv` (= `/private/tmp/testvenv`) | Python 3.15.3 | Empfehlung: löschen (`rm -rf /tmp/testvenv`), falls keine Nachnutzung gewünscht (800 MB) |
| pip-Paket (venv) | `/tmp/testvenv/bin/python -m pip install -q -U pip`; Beleg: Session-Protokoll, `pip-26.3.1.dist-info` | `/tmp/testvenv/lib/python3.15/site-packages` | `pip` 26.3.1 (zuvor 26.3) | Mit dem venv entfernbar |
| pip-Pakete (venv) | `cd /Users/henrik/.cline/worktrees/7a0bf/HA_CardDAV_BDAY_Calendar && nohup /tmp/testvenv/bin/python -m pip install -r requirements_test.txt > /tmp/pipinstall.log`; Beleg: Session-Protokoll, `/tmp/pipinstall.log` (Zeile `Successfully installed …`, 154 Pakete) | `/tmp/testvenv/lib/python3.15/site-packages` | `pytest-homeassistant-custom-component` 0.13.375, `pytest` 9.0.3, `Pillow` 12.3.0, `PyYAML` 6.0.3, `aiohttp` 3.14.5, `Jinja2` 3.1.6 u. a.; insgesamt 167 `dist-info`-Verzeichnisse | Mit dem venv entfernbar |
| pip-Paket (venv) | `/tmp/testvenv/bin/python -m pip install --disable-pip-version-check -q "pip-audit==2.10.1"`; Beleg: Session-Protokoll, `/tmp/testvenv/bin/pip-audit`, `pip_audit-2.10.1.dist-info` | `/tmp/testvenv/lib/python3.15/site-packages` | `pip-audit` 2.10.1 | Mit dem venv entfernbar |
| Logdatei | Umleitung `> /tmp/pipinstall.log 2>&1`; Beleg: Datei vorhanden (57.886 Bytes, 10:41 Uhr) | `/tmp/pipinstall.log` | – | Empfehlung: löschen; enthält nur Paketnamen/Installationsausgabe |
| Logdatei | Umleitung `> /tmp/pytest.log 2>&1`; Beleg: Datei vorhanden (671 Bytes, 10:41 Uhr), Inhalt „49 passed, 32 warnings in 0.55s" | `/tmp/pytest.log` | – | Empfehlung: löschen; unkritisch |
| Logdatei | Umleitung `> /tmp/audit.log 2>&1`; Beleg: Datei vorhanden (2.005 Bytes, 10:42 Uhr), Inhalt: pip-audit-Befunde zu `pillow 12.3.0`, `exit=1` | `/tmp/audit.log` | – | Empfehlung: löschen; enthält nur CVE-/GHSA-Kennungen und Paketversionen |
| Logdatei | Umleitung `> /tmp/audit_install.log 2>&1`; Beleg: Datei vorhanden (0 Bytes, 10:42 Uhr) | `/tmp/audit_install.log` | – | Empfehlung: löschen; leer |
| Cache-Verzeichnis | Pip-Downloads und Wheel-Builds aus obigen Installationen; Beleg: `ls -la ~/Library/Caches/pip` (Unterverzeichnisse `selfcheck` 10:37, `wheels` 10:40, `http-v2` aktualisiert); `find … -newermt '2026-12-18 10:30' ! -newermt '2026-12-18 10:50'`: 1.090 Dateien, zusammen ca. 222.576 KB | `/Users/henrik/Library/Caches/pip` (Bestand seit 29.04.2026, Gesamtgröße 259 MB) | – | Optional: `pip cache purge` oder gezieltes Löschen; nicht erforderlich, da reiner Cache |
| globales Tool | Kein Beleg für Installation; Gegenprüfung: `command -v yamllint pip-audit pytest gh pre-commit` ohne Treffer, `ls -d /opt/homebrew/lib/python*/site-packages/{yamllint,pyyaml,pip_audit}*` ohne Treffer, keine Änderungen in `/opt/homebrew/Cellar` bzw. `/opt/homebrew/bin` im Zeitfenster 10:30–10:50 | – | – | Nicht erforderlich |
| Repo-Artefakte | `pytest -q` erzeugte `.pytest_cache/` und `__pycache__/`; Beleg: Session-Protokoll (`git status --short --ignored`), Worktree `/Users/henrik/.cline/worktrees/7a0bf` existiert nicht mehr | Task-Worktree (entfernt) | – | Nicht erforderlich |
| Git-Commit außerhalb des Task-Worktrees | `cd /Users/henrik/Dokumente/dev/HA_CardDAV_BDAY_Calendar && git cherry-pick 8c027f3844b789620d7b604992ad33f802c75860`; Beleg: Session-Protokoll, Commit `7b0bc3e` auf `main` | Haupt-Checkout `/Users/henrik/Dokumente/dev/HA_CardDAV_BDAY_Calendar` | – | Nicht empfohlen (gewollte Übernahme der Workflow-Härtung) |

### 2.2 Durchgeführte Installationskommandos im Wortlaut

Alle Installationen fanden ausschließlich in den beiden temporären venvs unter `/tmp` statt (`include-system-site-packages = false`). Belege stammen aus den Session-Protokollen unter `~/.cline/data/sessions/7a0bf-*/`.

1. `python3 -m venv /tmp/yamlcheck >/dev/null 2>&1 && /tmp/yamlcheck/bin/pip install -q pyyaml yamllint`
2. `/tmp/yamlcheck/bin/pip install -q "pip-audit==2.10.1"`
3. `python3 -m venv /tmp/testvenv >/dev/null 2>&1 && /tmp/testvenv/bin/python -m pip install -q -U pip`
4. `cd /Users/henrik/.cline/worktrees/7a0bf/HA_CardDAV_BDAY_Calendar && (nohup /tmp/testvenv/bin/python -m pip install -r requirements_test.txt > /tmp/pipinstall.log 2>&1 < /dev/null & …)`
5. `/tmp/testvenv/bin/python -m pip install --disable-pip-version-check -q "pip-audit==2.10.1"`

Zusätzlich ausgeführt (keine Installation, aber lokale Prüfung): `/tmp/yamlcheck/bin/yamllint …`, `/tmp/testvenv/bin/python -m pytest -q`, `/tmp/testvenv/bin/python -m pip_audit --progress-spinner off --skip-editable`.

### 2.3 Geprüfte, aber nicht betroffene Bereiche

- **Homebrew:** keine Änderungen in `/opt/homebrew/Cellar` oder `/opt/homebrew/bin` im Zeitfenster 18.12.2026 10:30–10:50; keine `brew install`-Kommandos in den Sessions.
- **npm/pnpm/yarn:** keine Kommandos in den Sessions; `~/.npm` unverändert (Mtime 18.10.).
- **pipx:** kein Kommando; §2.1 von `AGENTS.md` nennt pipx nur als Beispiel.
- **uv:** nicht verwendet; `~/.cache/uv` unverändert (Mtime 02.09.).
- **`~/.local`:** unverändert (Mtime 25.03.2026).
- **Shell-History:** `~/.zsh_history` (1.449 Zeilen) enthält keine Einträge zu `yamlcheck`/`testvenv`; die Agent-Kommandos liefen nicht interaktiv und werden dort nicht protokolliert.

### 2.4 Bezug zu AGENTS.md

- `AGENTS.md` §2.1 verbietet Paketinstallationen, virtuelle Environments und globale Tool-Installationen; §2.2 verbietet lokale Test-, Lint- und Validierungsläufe.
- Task 7a0bf hat beides durchgeführt (venv-Anlage, `pip install`, `pytest`, `yamllint`, `pip-audit`).
- Zeitliche Einordnung: Die Task-Basis `a2352f7` enthielt noch kein `AGENTS.md`. Die Datei wurde parallel von Task `9d71e` erstellt und am 18.12.2026 um 10:42:58 Uhr als Commit `20ba1a8` abgelegt; die Installationen erfolgten zwischen 10:37 und 10:42 Uhr.
- Der Task-Prompt selbst verlangte eine lokale Validierung („YAML-Syntax … prüfen (z. B. Python yaml.safe_load oder yamllint, falls verfügbar)", „Wenn möglich lokal prüfen, dass die Testsuite weiterhin lauffähig ist (pip install -r requirements_test.txt und pytest)").
- Bewertung: Gemessen an den heute gültigen Regeln sind die Änderungen regelwidrig. Ursächlich waren der explizit auf lokale Validierung ausgerichtete Task-Prompt und das Fehlen von `AGENTS.md` in der Task-Basis, nicht eine eigenmächtige Erweiterung des Auftrags.

## 3. Prüfmethodik und Grenzen

### 3.1 Eingesehene Quellen

| Quelle | Verwendung |
|---|---|
| `~/.cline/kanban/workspaces/ha-carddav-bday-calendar/board.json` | Task-Prompt und Status von `7a0bf` |
| `~/.cline/data/sessions/7a0bf-1797586579082-be516qpw/*` | Vollständiges Session-Protokoll (68 Nachrichten, inkl. aller Tool-Aufrufe und -Ergebnisse) |
| `~/.cline/data/sessions/7a0bf-1797587003679-v9vsljhh/*` | Fortsetzungs-Session mit Commit und Cherry-Pick |
| Git-Historie (`git log`, `git show --stat`) | Commits `a2352f7`, `552e20f`, `8c027f3`, `4674738`, `7b0bc3e`, `20ba1a8`; geprüfte Dateien (nur `.github/`) |
| Dateisystem-Metadaten (`ls`, `du`, `find`, `pyvenv.cfg`, `dist-info`, `METADATA`) | Bestand, Größe und Versionen der venvs, Logs und Cache-Dateien |
| Gegenprüfung aller Sessions vom 18.12.2026 | Nur Task `7a0bf` und die laufende Prüfsession `2e909` führten `venv`/`pip install`-Kommandos aus; andere Treffer stammen aus Workflow-Inhalten oder Task-Prompts |

### 3.2 Grenzen

- Die Prüfung ist rein lesend und stützt sich auf protokollierte Tool-Aufrufe sowie auf Dateisystem-Metadaten. Eine vollständige Prozess- oder Netzwerkanalyse fand nicht statt.
- Der Task-Worktree `/Users/henrik/.cline/worktrees/7a0bf` wurde von Kanban entfernt. Die dort entstandenen Artefakte (`.pytest_cache/`, `__pycache__/`) sind nur über das Session-Protokoll belegt, nicht mehr am Dateisystem prüfbar.
- Die Zuordnung der 1.090 Cache-Dateien (≈ 217 MiB) zu Task 7a0bf erfolgt über das Zeitfenster 10:30–10:50 Uhr. Der Pip-Cache existierte bereits vorher (Bestand seit 29.04.2026), eine inhaltliche Einzelzuordnung jeder Datei wurde nicht vorgenommen.
- Die Shell-History ist kein Nachweis: Agent-Kommandos laufen nicht interaktiv und erscheinen nicht in `~/.zsh_history`. Das Fehlen von Einträgen dort ist daher erwartbar und kein Widerspruch zu den Session-Belegen.
- Systembereiche außerhalb der genannten Pfade (`/tmp`, `~/Library/Caches/pip`, Homebrew, `~/.npm`, `~/.local`, `~/.cache`) wurden nicht umfassend geprüft; es gibt keine Hinweise auf Änderungen dort.
- GitHub-Actions-Läufe wurden nicht betrachtet; sie sind nicht Gegenstand der lokalen Umgebungsänderungen.
- Es wurden keine Installations-, Deinstallations- oder Aufräumkommandos ausgeführt.

## 4. Empfehlungen (nur Hinweis, keine Aktion)

- `/tmp/yamlcheck` (51 MB) und `/tmp/testvenv` (800 MB) können gelöscht werden, sofern sie nicht anderweitig benötigt werden; macOS leert `/tmp` üblicherweise beim Neustart.
- Die Logdateien `/tmp/pipinstall.log`, `/tmp/pytest.log`, `/tmp/audit.log` und `/tmp/audit_install.log` können gelöscht werden; sie enthalten keine Zugangsdaten.
- Der Pip-Cache kann optional geleert werden (`pip cache purge`); erforderlich ist das nicht.
- Eine Rückgängigmachung globaler Tools ist nicht nötig, da keine globalen Installationen erfolgt sind.
- Präventiv empfiehlt sich, Task-Prompts mit lokalem Validierungsauftrag mit `AGENTS.md` abzugleichen und in Task-Prompts auf die Regel „Prüfungen nur über GitHub-CI" hinzuweisen.

