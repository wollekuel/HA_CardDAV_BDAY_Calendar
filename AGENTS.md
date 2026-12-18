# Arbeitsregeln für dieses Repository (AGENTS.md)

**Gegenstand:** HA CardDAV Birthday Calendar (Home-Assistant-Custom-Integration)  
**Zielgruppe:** alle künftigen Coding-Agenten und menschlichen Beitragenden  
**Verbindlichkeit:** Diese Regeln gelten verbindlich für jede Änderung am Repository. Abweichungen sind ausschließlich nach ausdrücklicher und konkreter Anweisung des Maintainers zulässig (siehe Abschnitt „Abweichungen“).

## 1. Geltungsbereich

Diese Regeln gelten für sämtliche Arbeiten im Repository und im zugehörigen Worktree, unabhängig davon, ob ein Agent oder ein Mensch die Änderung ausführt. Sie betreffen insbesondere:

- Änderungen an Integrationscode unter `custom_components/carddav_bday_calendar/`
- Änderungen an Tests unter `tests/`
- Änderungen an CI-Workflows unter `.github/workflows/`
- Änderungen an Projekt-, HACS- und Analysedateien (`pyproject.toml`, `requirements_test.txt`, `hacs.json`, `README.md`, `doc/`)

## 2. Grundregeln

### 2.1 VERBOTEN: Installationen auf dem lokalen Rechner

- Keine Paketinstallationen: kein `pip install`, kein `pipx`, kein `npm`/`npx`, kein `brew`, kein `apt` oder vergleichbare Paketmanager.
- Keine virtuellen Environments anlegen oder aktivieren.
- Keine globalen Werkzeuge nachinstallieren (z. B. `gh`, `yamllint`).
- Keine Abhängigkeiten herunterladen oder vorhalten.
- **Ausnahme:** Eine lokale Installation ist nur dann erlaubt, wenn der Nutzer ausdrücklich und konkret darum bittet.

### 2.2 VERBOTEN: lokale Prüfungen und Validierungen

- Keine lokalen Testläufe (kein `pytest`).
- Keine lokalen Lint- oder Formatprüfungen (kein `yamllint`, kein Ruff, kein mypy o. ä.).
- Keine lokalen Import- oder Syntaxprüfungen (kein Python-Import-Check).
- Keine sonstige lokale Validierung von Änderungen.
- Verbindlicher Prüfungsweg ist ausschließlich die GitHub-CI (siehe Abschnitt 3).

### 2.3 MUSS: Änderungsumfang begrenzen

- Nur Dateien innerhalb des Repository-Worktrees bearbeiten.
- Keine Änderungen außerhalb des Repositories.
- Keine Secrets, Zugangsdaten, Tokens oder Schlüssel committen.
- Keine neuen Laufzeit- oder Test-Abhängigkeiten ohne ausdrückliche Notwendigkeit und ohne Begründung.

### 2.4 MUSS: Bestehende Referenzdokumente unverändert lassen

- `doc/analysis_results.md` und `doc/repository_analysis.md` sind Referenz- und Analyseunterlagen.
- Sie werden nicht ohne konkreten Auftrag verändert.

### 2.5 MUSS: Workflows nur bei Bedarf ändern

- Änderungen an `.github/workflows/` nur, wenn der Task es verlangt.
- Verwendete Actions müssen auf Commit-SHAs gepinnt sein.
- Token-Rechte sind minimal zu halten (`permissions: contents: read`).

## 3. GitHub-CI als einzige Prüfinstanz

Alle Prüfungen finden ausschließlich über die GitHub-CI statt. Lokale Test- oder Lint-Läufe sind nicht zulässig (siehe 2.2).

| Workflow | Datei | Zweck | Trigger |
|---|---|---|---|
| Tests | `.github/workflows/tests.yaml` | Pytest-Lauf (Python 3.13) | `push`, `pull_request`, `workflow_dispatch` |
| Validate | `.github/workflows/validate.yaml` | HACS- und Hassfest-Validierung | `push`, `pull_request`, `schedule` (wöchentlich), `workflow_dispatch` |

### 3.1 Nutzung der CI

- Änderungen werden committed und gepusht oder per Pull Request eingebracht; dies löst die Workflows aus.
- Alternativ kann ein Workflow manuell über `workflow_dispatch` gestartet werden.
- Ergebnisse und Fehler werden über die GitHub-Actions-Läufe geprüft und dort ausgewertet.

### 3.2 Einschränkungen der Agent-Umgebung

- Kann ein Agent die CI in seiner Umgebung nicht auslösen oder beobachten, dokumentiert er dies klar im Abschlussbericht.
- In diesem Fall ist weder ein lokaler Testlauf noch eine lokale Installation als Ersatz zulässig.

## 4. Grenzen und Änderungsumfang

- Es werden ausschließlich Dateien innerhalb des Repository-Worktrees bearbeitet.
- Es werden keine Änderungen außerhalb des Repositories vorgenommen.
- Secrets, Zugangsdaten, Tokens und Schlüssel dürfen nicht im Repository abgelegt oder committet werden.
- Neue Laufzeit- oder Test-Abhängigkeiten werden nur ergänzt, wenn dies ausdrücklich notwendig ist; die Notwendigkeit ist zu begründen.
- Bestehende Konventionen, Strukturen und Bibliotheken des Repositories sind zu beachten; keine Einführung nicht bestätigter Bibliotheken oder Frameworks.

## 5. Referenzdokumente

- `doc/analysis_results.md` – Sicherheitsanalyse (statisches Code-Review).
- `doc/repository_analysis.md` – erweiterte Repository-Analyse mit priorisierten Maßnahmen.
- Beide Dateien dienen als Referenz- und Analyseunterlagen und werden nicht ohne konkreten Auftrag verändert.

## 6. Abschlussbericht

Jeder abgeschlossene Task enthält einen Abschlussbericht mit:

- Zusammenfassung der vorgenommenen Änderungen.
- Hinweis auf die erwartete CI-Prüfung (Tests und/oder Validierung) bzw. darauf, dass die CI in der Agent-Umgebung nicht ausgelöst oder beobachtet werden konnte.
- Offene Punkte und getroffene Annahmen, klar benannt.

## 7. Abweichungen

Abweichungen von diesen Regeln – insbesondere lokale Installationen, lokale Prüfungen oder Änderungen an Workflows und Referenzdokumenten – sind ausschließlich nach ausdrücklicher und konkreter Anweisung des Maintainers zulässig. Ohne eine solche Anweisung sind die Regelungen dieses Dokuments verbindlich.
