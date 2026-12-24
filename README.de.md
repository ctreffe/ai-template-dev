# AI Dev Template

[![Status](https://img.shields.io/badge/status-stable-green)](VERSION)
[![Version](https://img.shields.io/github/v/tag/ctreffe/ai-template-dev?label=version)](CHANGELOG.md)
[![License](https://img.shields.io/github/license/ctreffe/ai-template-dev)](LICENSE)

> [!NOTE]
> **KI-Zusammenarbeit**
>
> Dieses Repository wird in Mensch-KI-Zusammenarbeit entwickelt und gepflegt.
> Die fachliche Kontrolle bleibt beim Maintainer.
>
> Dieses Repository pflegt das AI Dev Template.
>
> Das AI Dev Template ist die entwicklungsorientierte Spezialisierung des generischen AI Project Template.
>
> Das Kollaborationsmodell dokumentiert Engineering-Praktiken, KI-gestützte Entwicklungsworkflows und Repository-Konventionen für entwicklungsorientierte Projekte.
>
> Das Kollaborationsmodell wird in [COLLABORATION.md](COLLABORATION.md) gepflegt.

<br>

**[Link to the English README](README.md)**

<br>

## Inhalt

- [Überblick](#überblick)
- [Kernprinzip](#kernprinzip)
- [AI Templateverse](#ai-templateverse)
- [Wann dieses Template geeignet ist](#wann-dieses-template-geeignet-ist)
- [Projektinitialisierung](#projektinitialisierung)
- [Skills für die Zusammenarbeit](#skills-für-die-zusammenarbeit)
- [Externe Dateien und Quellen](#externe-dateien-und-quellen)
- [Temporäre Arbeitsdateien](#temporäre-arbeitsdateien)
- [Projektmaterialien](#projektmaterialien)
- [Empfohlener Workflow](#empfohlener-workflow)
- [Git-Index und geschützte Git-Aktionen](#git-index-und-geschützte-git-aktionen)
- [Decision Records](#decision-records)
- [Repository-Struktur](#repository-struktur)
- [Template- und abgeleitete Projektdateien](#template--und-abgeleitete-projektdateien)
- [Verwendung dieses Templates](#verwendung-dieses-templates)
- [Tool-Setup für Maintainer](#tool-setup-für-maintainer)
- [Kontinuierliche Verbesserung](#kontinuierliche-verbesserung)
- [Lizenz](#lizenz)

## Überblick

Die [Template-Mission](PHILOSOPHY.md#template-mission) beschreibt Zweck,
angestrebte Ergebnisse und Grenzen. Konkrete Projektziele bleiben beim Maintainer.

Das AI Dev Template ist der Ausgangspunkt für entwicklungsorientierte Projekte mit Code, Skripten, Automatisierung, technischer Architektur, Validierung, Releases und benutzerorientierter technischer Dokumentation. Es stellt eine wiederverwendbare Repository-Grundlage und Kollaborationsmethode bereit, kein Programmierframework oder Anwendungsgerüst.

Das Template verbindet die vom Maintainer definierte Intention mit Roadmap-orientierter Implementierung, kleinen prüfbaren Änderungen, expliziter Validierung, dauerhaftem Projektkontext, dokumentierten technischen Entscheidungen und repository-fertiger Übergabe. Es baut auf dem generischen AI Project Template auf und ergänzt Engineering-spezifische Anforderungen an Codelesbarkeit, sensible Inputs, erzeugte Outputs und Release-Disziplin.

## Kernprinzip

Der Maintainer verantwortet Projektrichtung, Architektur und Release-Entscheidungen. Der Assistant kann beim Entwerfen, Implementieren, Testen, Dokumentieren und Prüfen helfen, muss aber die Autorität des Maintainers wahren, Annahmen und Einschränkungen sichtbar machen und darf abgeschlossenen Code, Validierungen, Commits oder Dateien niemals simulieren.

Das Repository ist der maßgebliche Engineering-Zustand. Code und Dokumentation sollen für künftige Maintainer ohne private Chatverläufe verständlich sein, und eine Änderung ist nicht abgeschlossen, nur weil sie einmal funktioniert hat.

## AI Templateverse

Die öffentlichen AI-Templates bilden ein kleines Templateverse: eine Familie verwandter Templates, die ein Repository-zentriertes, vom Maintainer geführtes Modell der Mensch-KI-Zusammenarbeit teilen und es für unterschiedliche Projekttypen spezialisieren.

- Das [AI Project Template](https://github.com/ctreffe/ai-template-project) ist der generische Ausgangspunkt für strukturierte Projektarbeit, Forschung, Planung, Konzeptarbeit, Prozessgestaltung und gemischte Projekte.
- Das [AI Dev Template](https://github.com/ctreffe/ai-template-dev) ist für entwicklungsorientierte Projekte gedacht, in denen Code, Skripte, Automatisierung, Validierung, Architektur oder Release-Workflows zentral sind.
- Das [AI Documentation Template](https://github.com/ctreffe/ai-template-docs) ist für technische Dokumentationsprojekte wie Benutzer- und Administrationshandbücher, Betriebsanweisungen, Tutorials, Migrationsleitfäden und Dokumentationswebsites gedacht.
- Das [AI Workdesk Template](https://github.com/ctreffe/ai-template-workdesk) organisiert zusammengehörige Aufgaben in einem dauerhaften Arbeitsbereich mit wiederverwendbaren Ressourcen und flexibler Werkzeugwahl.

## Wann dieses Template geeignet ist

Verwende das Dev Template, wenn Implementierungslebenszyklus, Validierung und Release-Disziplin von Beginn an zentral sind. Typische Projekte sind Kommandozeilenwerkzeuge, Skripte, Automatisierung, Integrationshilfen, Deployment-Tools, Bibliotheken, Prototypen mit validiertem Erkenntnisziel und Repositories mit technischer Konfiguration oder operativen Workflows.

Verwende das generische Project Template, wenn das Projekt noch überwiegend Discovery, Planung oder gemischte nicht-technische Arbeit ist. Ein generisches Projekt kann bewusst zu diesem Template migrieren, sobald Code, Tests, Architektur oder Releases zentral werden.

## Projektinitialisierung

Nach dem Erzeugen des Repositorys ruft der Maintainer `$start-project` auf. Der Skill liest das Repository und seine Setup-Leitlinien und führt anschließend durch die vollständige Initialisierung. Der Maintainer muss `PROJECT_SETUP.md` nicht selbst öffnen oder ausführen.

Die einfachste Anweisung an den Agenten lautet:

> `$start-project`

Es muss kein Initialisierungs-Prompt geöffnet oder in die Unterhaltung kopiert werden.
Vor dem normalen Frageblock bietet der Agent eine knappe Wahl zwischen dem
üblichen schlanken Weg und dem expliziten `$grill-me`-Weg für detaillierte
Engineering-Planung an. Die Wahl erteilt keine Zugriffs-, Abhängigkeits-, Git-
oder Release-Befugnis.

Der Agent:

1. liest die Kollaborations-, Engineering-, Setup-, Dokumentations-, Repository- und Entscheidungsregeln;
2. prüft die Repository-Baseline, ohne die Git-Historie zu verändern;
3. folgt dem gewählten Weg und stellt auf dem schlanken Weg höchstens sechs
   unbeantwortete Grundfragen zu Projektzweck, Nutzer:innen, erster nützlicher
   Fähigkeit und deren Nachweis, aktuellem Umfang und Nicht-Zielen, Quellen-
   oder Inputzugriff und Sensitivität sowie nur jetzt nötigen Engineering-
   Bedingungen;
4. fragt folgenreiche Maintainer-Entscheidungen ab, statt sie zu erfinden, und
   verschiebt Architektur-, Tooling-, Test-, Deployment- und Release-Details,
   bis konkrete Arbeit sie benötigt;
5. passt nach den Antworten README-Dateien, Projektkontext, Repository-Regeln und Projektstruktur an;
6. wendet sichere Standardwerte für Secrets, Logs, Dumps, Screenshots, Fixtures, externe Dateien und erzeugte Outputs an;
7. validiert nur das für das erste nützliche Ergebnis benötigte technische Verhalten; und
8. übergibt den initialisierten Stand mit angemessenen Prüfungen, offenen Entscheidungen und vorgeschlagenen Commit-Metadaten.

`PROJECT_SETUP.md` bleibt die ausführliche Checkliste des Agenten und dokumentiert die Methode der Initialisierung. `$start-project` ist der einzige ausführbare Einstiegspunkt, der sie aktiviert.

Soll ein Projekt lokal bleiben und keinen Remote erhalten, rufe in diesem
ausgecheckten Template ausdrücklich `$create-local-project` auf. Der Skill
prüft das Ziel, erzeugt einen unabhängigen lokalen Clone ohne Remote und ruft
anschließend `$start-project` auf; er ist keine zweite Initialisierung.
Nach erfolgreicher Initialisierung werden geerbte Template-Historien in
`CHANGELOG.md` und `TASK_HANDOFF.md` durch projektspezifischen Zustand ersetzt.
`IDEAS.md` wird ein leeres projekteigenes Backlog; bereits verfasste Projektideen
bleiben erhalten. Die Projektkopie von `$create-local-project` und ihre reinen
Template-Verweise werden entfernt. Setup-Dateien bleiben als Provenienz erhalten.

Bei der Initialisierung werden die geerbten `README.md` und `README.de.md`
zu `TEMPLATE_README.md` und `TEMPLATE_README.de.md`. Sie bleiben als angepasste
Anleitungen für Workflows, Skills und Repository-Konventionen erhalten. Neue
Projekt-READMEs in beiden Sprachen stellen das konkrete Projekt vor und verlinken
früh unter "Workflows und Skills" auf die zugehörige Anleitung. Jedes Paar hat
eigene Sprachlinks; die Anleitungen verlinken zurück zur Projektbeschreibung.

Die Anleitungen beschreiben die verbleibenden Dateien und Skills, enthalten
keine geerbten Badges und unterscheiden Template-Provenienz von Projektidentität
und Lizenzierung. Spätere ausgewählte `$sync-template`-Aktualisierungen bilden
die Quell-READMEs auf diese Anleitungen ab und bewahren Projektanpassungen sowie
Projektbeschreibungen. Bestehende Projekte übernehmen diese Struktur nur durch
bewusste Pflege. Dieses Quell-Repository behält sein ursprüngliches README-Paar.
[PROJECT_SETUP.md](PROJECT_SETUP.md) beschreibt die Initialisierung und die
Fortsetzung nach unterbrochenem Setup.

## Skills für die Zusammenarbeit

Skills sind abgegrenzte Arbeitsabläufe in [`.agents/skills/`](.agents/skills).
Sie führen den Agenten durch eine bestimmte Aufgabe und laden dafür die
passenden Repository-Leitlinien. Rufe einen Skill im Chat mit `$skill-name`
auf, zum Beispiel `$review-project`. Die verlinkten Skill-Dateien beschreiben
den vollständigen Ablauf.

- **Agent oder explizit:** Der Agent darf den Skill bei einer passenden
  Aufgabe selbst auswählen; du kannst ihn auch direkt aufrufen.
- **Explizit:** Der Skill braucht einen bewussten Aufruf oder eine
  ausdrückliche Auswahl durch den Maintainer. Ein Vorschlag des Agenten
  aktiviert ihn noch nicht.

Die Auswahl eines Skills erteilt keine zusätzliche Freigabe für geschützte
Git-Aktionen, Installation, externe Übertragung oder Veröffentlichung. Die
lokalen Zugriffs- und Fachregeln gelten für jeden Ablauf.

In `commit-changes` umfasst eine explizite Commit-Freigabe den normalen Push zum
verifizierten bestehenden Upstream dieses Repositorys. In `commit-milestone`
umfasst eine explizite Meilenstein-Commit-Freigabe zusätzlich einen passenden
annotierten Versionstag und dessen gezielten Upstream-Push. „Nur Commit“ schließt
Tags und Pushes aus; „kein Push“ behält Commit/Tag lokal; „kein Tag“ schließt Tags
aus; „kein Tag-Push“ behält den Tag lokal. Andere Git-Aktionen, Tag-Verschiebung/
Ersetzung und Release-Publikation brauchen weiterhin eine eigene Freigabe.

`reuse-fixes` liest und ergänzt ausschließlich das Fehlerwissen dieses
Repositorys. Der Skill sammelt keine Erfahrungen über Repositories hinweg
und führt kein globales Fehlergedächtnis.
Aktive Lösungen stehen mit 4–8 Zeilen pro Fall in `TROUBLESHOOTING.md`.
[Ausführliche Belege](TROUBLESHOOTING_DETAILS.md) bleiben getrennt erhalten;
lies bei Bedarf nur den passenden Detailabschnitt.

| Skill | Aufruf | Zweck |
| --- | --- | --- |
| [`start-task`](.agents/skills/start-task/SKILL.md) | Agent oder explizit | Rekonstruiert nur den Kontext für eine neue abgegrenzte Aufgabe. |
| [`handoff-task`](.agents/skills/handoff-task/SKILL.md) | Agent oder explizit | Sichert Ergebnis, Evidenz und nächsten Schritt kompakt in `TASK_HANDOFF.md`. |
| [`commit-changes`](.agents/skills/commit-changes/SKILL.md) | Agent oder explizit | Erstellt einen regulären abgegrenzten Commit und führt den normalen Upstream-Push mit expliziter Commit-Freigabe aus, sofern der Push nicht ausgeschlossen wurde. |
| [`record-decision`](.agents/skills/record-decision/SKILL.md) | Agent oder explizit | Dokumentiert eine dauerhafte Entscheidung im passenden Record-Typ; Entscheidungen des Quelltemplates werden an Governance geroutet. |
| [`record-idea`](.agents/skills/record-idea/SKILL.md) | Agent oder explizit | Hält auf klaren Erfassungswunsch vorhandene Ideen im zuständigen Backlog fest; Transferrechte bleiben separat. |
| [`refine-text`](.agents/skills/refine-text/SKILL.md) | Explizit | Überarbeitet Texte oder Abschnitte in nummerierten Runden und liefert auf ausdrücklichen Wunsch eine vollständige Neufassung. |
| [`reuse-fixes`](.agents/skills/reuse-fixes/SKILL.md) | Agent oder explizit | Verwendet bestätigte Lösungen dieses Repositorys wieder, hält knappe Vorbeugung fest und fragt nur bei fehlender Freigabe oder blockierenden Entscheidungen nach. |
| [`manage-codex-config`](.agents/skills/manage-codex-config/SKILL.md) | Agent oder explizit | Verwaltet die eigene Projektkonfiguration, gemeinsame Setup-/Schutzänderungen und Wiederherstellung. |
| [`start-project`](.agents/skills/start-project/SKILL.md) | Explizit | Initialisiert ein neues, noch nicht eingerichtetes abgeleitetes Projekt anhand der erhaltenen Setup-Leitlinien. |
| [`review-project`](.agents/skills/review-project/SKILL.md) | Explizit | Erstellt eine umfassende neutrale Bestandsaufnahme des Projektzustands und der Evidenzlücken. |
| [`review-code`](.agents/skills/review-code/SKILL.md) | Explizit | Erklärt bestehenden Code oder Änderungen in nummerierten Runden, gewöhnlich vier Blöcken, und wartet auf Rückmeldung. |
| [`test-code`](.agents/skills/test-code/SKILL.md) | Explizit | Stimmt einen abgegrenzten Testplan ab und erhält Versuche sowie Fehler in einem ignorierten lokalen Bericht. |
| [`setup-test-environment`](.agents/skills/setup-test-environment/SKILL.md) | Agent oder explizit | Definiert oder rekonstruiert eine angefragte Testumgebung; trennt Betriebsbereitschaft von operativen Tests. |
| [`manage-external-storage`](.agents/skills/manage-external-storage/SKILL.md) | Explizit | Richtet optionalen externen Speicher ein, bindet einen Host an oder prüft ausgewählte lokale Dateien. |
| [`update-session`](.agents/skills/update-session/SKILL.md) | Explizit | Aktualisiert auf ausdrücklichen Aufruf eine freigegebene Session-Kopie des aktuellen Arbeitsstands. |
| [`manage-restricted-storage`](.agents/skills/manage-restricted-storage/SKILL.md) | Explizit | Verwaltet einen gesperrten Bereich und freigegebene Metadaten unter Wahrung der Fixture-, Laufzeit- und Effektgrenzen. |
| [`investigate-question`](.agents/skills/investigate-question/SKILL.md) | Explizit | Recherchiert konkrete Projektfragen, bewertet jede verwendete Quelle und speichert einen [Recherchebericht](templates/RESEARCH_REPORT.md) mit optionalen Daten. |
| [`sync-template`](.agents/skills/sync-template/SKILL.md) | Explizit | Vergleicht ein abgeleitetes Projekt mit seinem verifizierten Quelltemplate und übernimmt ausgewählte Änderungen unter Erhalt der Projektanpassungen. |
| [`check-consistency`](.agents/skills/check-consistency/SKILL.md) | Explizit | Diagnostiziert interne Widersprüche zwischen Intention, Roadmap, Entscheidungen, Inhalten und Dokumentation und entwickelt abgegrenzte Optionen. |
| [`perform-retrospective`](.agents/skills/perform-retrospective/SKILL.md) | Explizit | Entwickelt gemeinsam aus einem vereinbarten Projektverlauf Verbesserungsideen; record-idea übernimmt die ausgewählte Erfassung. |
| [`create-local-project`](.agents/skills/create-local-project/SKILL.md) | Explizit | Erzeugt ein lokales abgeleitetes Repository aus diesem Quelltemplate und übergibt es an die Initialisierung; wird nach erfolgreichem Projektsetup entfernt. |
| [`commit-milestone`](.agents/skills/commit-milestone/SKILL.md) | Explizit | Schließt einen geprüften Meilenstein mit Metadaten, umfassenden Prüfungen, Commit, annotiertem Versionstag und gezielten Upstream-Pushes ab, sofern nicht ausgeschlossen. |

### Optionale Planungsskills

`grill-me` und `grilling` sind übernommene MIT-lizenzierte Skills von Matt
Pocock. Sie ergänzen die eigenen Repository-Skills und werden ausschließlich
nach ausdrücklicher Auswahl verwendet. Der normale schlanke
Initialisierungsweg bleibt verfügbar.

| Skill | Aufruf | Zweck |
| --- | --- | --- |
| [`grill-me`](.agents/skills/grill-me/SKILL.md) | Explizit | Startet das optionale intensive Planungsinterview und leitet an `grilling` weiter. |
| [`grilling`](.agents/skills/grilling/SKILL.md) | Explizit | Prüft einen Plan, eine Entscheidung oder Idee in ausführlichen Interviewrunden; nur nach ausdrücklicher Auswahl. |

## Externe Dateien und Quellen

Lege neu erhaltene Dateien zunächst in `input/intake/` ab, bevor über ihre Verwendung entschieden wird. Dokumentiere sichere Metadaten, Provenienz und Klassifizierung in `input/CATALOG.md`; verwende die ignorierte Datei `input/CATALOG.local.md`, wenn Dateinamen, Pfade oder andere Angaben selbst sensibel sind.

Katalogisiere unveränderte externe Dienste, Datensätze und URLs auch dann, wenn
ihre Inhalte außerhalb des Repositorys bleiben. Nutze stabile öffentliche URLs direkt.
Ordne den Sync-Projektordner über die ignorierte `storage.local.json` zu.
Verwende `input/PATHS.local.md` nur für unabhängige Quellen.

- **`input/intake/`** ist der ignorierte Eingangsbereich für noch nicht klassifizierte Dateien. Ihre bloße Anwesenheit erlaubt keinen Zugriff durch den Assistant.
- **`input/restricted/`** ist ignoriert und für Dateien bestimmt, die nur der Maintainer oder ausdrücklich freigegebene lokale Prüfungen lesen dürfen.
- **`input/local/`** ist ignoriert und enthält Dateien, die der Assistant lokal verarbeiten darf, die aber nicht in Git gelangen dürfen.
- **`input/versioned/`** enthält geprüfte externe Dateien, die versioniert werden dürfen. Verschiebe sie in einen projektspezifischen Quellen-, Fixture- oder Konfigurationsordner, wenn dieser ihre dauerhafte Rolle klarer ausdrückt, und bewahre die Provenienz im Katalog.

Assistant-Zugriff, Git-Versionierung und externe Weitergabe sind drei getrennte Entscheidungen. Eine Verschiebung dokumentiert die Klassifizierung, erweitert aber keine Berechtigung. Technisch festgelegte Laufzeitorte wie `.env`, Anwendungs-Logverzeichnisse oder lokale Datenbanken dürfen dort bleiben, wo die Software sie benötigt; ihre Klassifizierung und Ignore-Regeln sollten dennoch dokumentiert werden.

Für große, nicht in Git versionierte Dateien, die auf mehreren Rechnern
verfügbar bleiben müssen, gilt der anbieterneutrale Workflow in
[SYNCHRONIZED_STORAGE.md](SYNCHRONIZED_STORAGE.md). Synchronisierte Dateien
bleiben externer Speicher; Synchronisierung ist weder Git-Versionierung,
Backup, Assistant-Zugriff noch Publikationsfreigabe.

## Temporäre Arbeitsdateien

Temporäre Git-Worktrees bilden eine eigene Ausnahme: Sie liegen projektlokal
unter ignoriertem `temp/`, vorzugsweise `temp/worktrees/`, bewahren den Chat-Kontext und
sind von allgemeiner Bereinigung ausgenommen. Für die Versionierung ihrer
Quelldateien gilt die normale Git-Autorisierung; siehe [Worktree-Regeln](COLLABORATION.md#project-anchor-and-temporary-worktrees).
Die folgenden Regeln für Zwischendateien ersetzen diese Vereinbarung nicht.

Verwende `temp/` für wegwerfbare Engineering-Zwischendateien. Alle Inhalte
außerhalb von `temp/restricted/` sind für den Assistant lesbar; dieses
Restricted-Verzeichnis darf weder aufgelistet noch gelesen werden. Sämtliche temporären Inhalte werden
ignoriert, dürfen niemals versioniert werden und werden nicht katalogisiert.
Überführe dauerhafte Dateien bewusst nach `materials/` oder an einen
maßgeblichen Engineering-Ort.

## Projektmaterialien

Dateien in `input/` bleiben inhaltlich unverändert. Ein konvertierter Export,
eine bereinigte Reproduktionsdatei, ein zugeschnittener Screenshot, ein
Diagnoseauszug oder jede andere Inhaltsänderung ist neues Projektmaterial und
kein veränderter Input. `materials/` bewahrt solche Arbeitsdateien auf, solange
sie nützlich bleiben, aber noch keine maßgebliche Quelle, Tests, Fixtures oder
Konfiguration sind.

Jedes katalogisierte Material ist für den Assistant lesbar. Dokumentiere
Provenienz und Erstellung oder Transformation in `materials/CATALOG.md` und
verwende `Based on` mit Input- oder Material-IDs. Speichere Dateien als
**`local`** im ignorierten `materials/local/`, als **`versioned`** in
`materials/versioned/` oder als **`external`** an einem stabilen logischen Ort
im Katalog. Verwende die ignorierte `storage.local.json` für den Sync-Projektordner
und `materials/PATHS.local.md` für unabhängige Quellen.

Zugriff autorisiert weder Git-Versionierung noch Weitergabe. Überführe Material
erst dann in Source, Tests, Fixtures oder Konfiguration, wenn dieser Ort seine
dauerhafte Engineering-Rolle besser ausdrückt, und bewahre die Provenienz.
Build-Outputs, Caches und wegwerfbare Diagnosedateien gehören nicht nach
`materials/`.

Nicht die Erzeugungsweise, sondern die aktuelle Projektrolle bestimmt den
Ablageort. Bewahre eine erzeugte Datei in `materials/` auf, wenn sie als
dauerhafte Arbeits- oder Quelldatei in weitere Engineering-Schritte eingeht.
Lege sie in `output/` oder einem anderen dokumentierten Deliverable-Ort ab,
wenn sie als Projektergebnis zur Nutzung, Prüfung, Übergabe, Veröffentlichung
oder Auslieferung bestimmt ist. Wegwerfbare Erzeugungszwischenstände bleiben in
`temp/`; Source, Tests, Fixtures und Konfiguration behalten ihre maßgeblichen
Orte.

## Empfohlener Workflow

Entwicklung erfolgt in kleinen, validierten Schleifen:

```text
Intention -> Roadmap -> Implementieren -> Validieren -> Anpassen -> Dokumentieren -> Commit vorbereiten -> Fortsetzen
```

1. Ermittle die aktuelle Repository- und Working-Tree-Baseline.
2. Bestätige den aktiven Roadmap-Schritt und was er nachweisen oder liefern soll.
3. Implementiere eine logische, prüfbare Änderung.
4. Führe relevante Tests, Skripte, Linter, Renderer oder Maintainer-lokale Validierungen aus.
5. Behebe gefundene Probleme, bevor der Schritt als bereit dargestellt wird.
6. Aktualisiere Code-Kommentare, technische Dokumentation und benutzerorientierte Leitlinien, die vom Verhalten betroffen sind.
7. Dokumentiere folgenreiche Architektur-, Projekt- oder Dokumentationsentscheidungen.
8. Bereite einen regulären Arbeits-Commit mit passendem Conventional-Commit-Präfix vor.
9. Schließe einen erfüllten Milestone separat ab, indem Version, Changelog, Projektkontext und validierter Status harmonisiert werden.

Reguläre neue Aufgaben verwenden `start-task`. Rufe `$review-project` für eine
umfassende neutrale Bestandsaufnahme, `$sync-template` für die Übernahme aus
dem Quelltemplate, `$check-consistency` für interne Diagnose und
`$perform-retrospective` für eine separate Bewertung der Zusammenarbeit auf.

## Git-Index und geschützte Git-Aktionen

Der Maintainer kontrolliert die Git-Historie, normalerweise über GitHub Desktop. Assistants dürfen Status, Diffs und Logs prüfen, Working-Tree-Änderungen vorbereiten, Commit-Grenzen vorschlagen sowie Zusammenfassungen und Beschreibungen bereitstellen.

Staging und Unstaging sind Indexoperationen. Sie benötigen kein Kontrollwort, dürfen aber nur nach einer konkreten Maintainer-Anweisung oder Autorisierung des zugehörigen Commits erfolgen. Bestehende Staging-Auswahlen und nicht zusammenhängende Änderungen müssen erhalten bleiben.

Geschützte Aktionen umfassen Commits, Amendments, Tags, Pushes, Pulls, Merges, Rebases, Resets, Branch-Wechsel, Stash-Manipulationen und andere Operationen an der Git-Historie. Ein Assistant darf eine bestimmte geschützte Aktion nur ausführen, wenn die Anweisung für genau diese Aktion `explicit` oder `explicitly` auf Englisch oder die deutsche Wortfamilie `explizit` enthält. Die Freigabe von Dateiänderungen autorisiert keine Änderung der Git-Historie; andere geschützte Aktionen brauchen weiterhin eine eigene Freigabe, mit den oben beschriebenen Commit-Abläufen als gezielten Ausnahmen.

Wenn diese Regel eine Autorisierung verlangt, schlägt der Assistant eine
minimal abgegrenzte, kopierfertige Anweisung vor, die genaue Aktion,
Repository und wesentliche Konsequenz benennt. Der Vorschlag selbst ist keine
Autorisierung.

Reguläre Engineering-Commits verwenden Präfixe wie `feat:`, `fix:`, `docs:`, `refactor:` oder `test:`. Milestone-Commits verzichten auf das Präfix, nennen die abgeschlossene Version und schließen Arbeit ab, die bereits durch reguläre Commits implementiert und validiert wurde.

## Decision Records

Wähle den Record-Typ nach dem Entscheidungsgegenstand:

- **ADR — Architecture Decision Record:** Architektur, Schnittstellen, Konfigurationsformate, Lebenszyklusverhalten, Deployment, Sicherheitsgrenzen, Behandlung sensibler Inputs, Fixture-Versionierung oder Richtlinien für erzeugte Outputs.
- **PDR — Project Decision Record:** Umfang, Roadmap, Zusammenarbeit, Datenschutz, Repository-Struktur, Release-Modell oder Governance.
- **DDR — Documentation Decision Record:** Benutzerdokumentation, Referenzstruktur, Terminologie, Beispiele, Screenshots oder Dokumentations-QA.

Vorlagen befinden sich in [decisions/](decisions). Erstelle einen Record, wenn künftige Maintainer Kontext, Begründung und Konsequenzen benötigen; routinemäßige Implementierungsdetails gehören stattdessen in Code, Tests oder gewöhnliche Dokumentation.

## Repository-Struktur

### Einstiegspunkte und Projektgedächtnis

- **`README.md` und `README.de.md`** führen auf Englisch und Deutsch in das Softwareprojekt ein und erklären Setup, Konfiguration, Nutzung und Navigation.
- **`PROJECT_CONTEXT.md`** ist der primäre Wiedereinstiegspunkt für aktuelle Intention, Status, Roadmap, Baseline, Validierung und nächste Schritte. Die Datei soll den gegenwärtigen Engineering-Zustand beschreiben, nicht Changelog oder Architekturhistorie duplizieren.
- **`CHANGELOG.md` und `VERSION`** halten abgeschlossene Änderungen und die letzte abgeschlossene Version fest. Sie sind Milestone-Nachweise und dürfen keinen noch nicht validierten Release-Zustand suggerieren.

### Zusammenarbeit und Engineering-Regeln

- **`AGENTS.md`** ist der kompakte residente Sicherheits- und Routingvertrag für KI-Agenten.
- **`COLLABORATION.md`** definiert die providerneutrale Entwicklungspartnerschaft sowie Autorität, Evidenz und Abschlusskriterien.
- **`PHILOSOPHY.md`** hält die Engineering-Werte hinter dem Template fest, darunter Einfachheit, Wartbarkeit, Transparenz, validiertes Lernen und Integrität.
- **`DOCUMENTATION.md`** definiert Rollen und Qualitätsanforderungen der Projekt-, Code- und Benutzerdokumentation. Sie behandelt Dokumentation als Teil der Software.
- **`REPOSITORY.md`** definiert Benennung, Git-Workflow, Commits, Versionierung, Releases, sensible Inputs und repository-fertige Übergaben. Die Datei bleibt nach dem Setup eine aktive Projektregel.

### Setup, Fortsetzung und Review

- **`PROJECT_SETUP.md`** leitet die erste Initialisierung an und bewahrt ihre methodische Baseline. `$start-project` ist der explizite ausführbare Einstiegspunkt.
- **`.agents/skills/`** enthält die im Abschnitt
  [Skills für die Zusammenarbeit](#skills-für-die-zusammenarbeit) beschriebenen
  Arbeitsabläufe und ihre Aufrufregeln.
- **`TROUBLESHOOTING.md`** hält bestätigte Korrekturen und knappe Vorbeugung
  für `reuse-fixes` in diesem Repository fest. Hostfakten bleiben ignoriert in
  `TROUBLESHOOTING.local.md`. Andere Repositories werden nicht einbezogen.
- **`TASK_HANDOFF.md`** trägt den kompakten versionierten Aufgaben-Checkpoint
  über Sitzungen und Rechner hinweg, ohne Projekthistorie zu duplizieren.
- **`IDEAS.md`** sammelt Ideen getrennt von Roadmap und Entscheidungen.
  Neue Projekte beginnen ohne geerbte Template-Ideen mit einem eigenen Backlog;
  bestehende Projektideen bleiben erhalten. `record-idea` erfasst vorhandene
  Ideen, `perform-retrospective` entwickelt sie gemeinsam aus dem Projektverlauf.

### Entscheidungen, externe Inputs und projektspezifischer Code

- **`decisions/`** enthält wiederverwendbare ADR-, PDR- und DDR-Vorlagen und in abgeleiteten Projekten akzeptierte dauerhafte Entscheidungen. Der Ordner soll nicht zum Protokoll jeder kleinen Implementierungsentscheidung werden.
- **`input/`** stellt den inventarbasierten Eingangs- und Klassifizierungsworkflow für externe Dateien und Quellen bereit. Ignorierte Zonen halten ungeprüfte, beschränkte und nur lokale Inputs aus Git heraus.
- **`materials/`** katalogisiert dauerhafte, für den Assistant lesbare
  Engineering-Dateien in lokaler, versionierter oder externer Speicherung vor
  einer bewussten Überführung in eine maßgeblichere Projektrolle.
- **`temp/`** enthält ignorierte, niemals versionierte
  Engineering-Zwischenstände; `temp/restricted/` bildet die nicht zugängliche
  Ausnahme.
- **Projektspezifische Quellen, Tests, Skripte und Konfigurationen** werden während der Initialisierung entsprechend der vom Maintainer gewählten Technologie und Architektur ergänzt. Ihre Struktur sollte dokumentiert werden, wenn Namen und Aufbau allein für neue Mitwirkende nicht ausreichend verständlich sind.
- **Projektlokale Umgebungen und erzeugte Outputs** verwenden normalerweise ignorierte Orte wie `.venv/`, `node_modules/`, `generated/` oder `deliverables/`. Dokumentiere, ob erzeugte Outputs reproduzierbare lokale Dateien, Review-Dateien oder Release-Deliverables sind.

## Template- und abgeleitete Projektdateien

In einem abgeleiteten Entwicklungsprojekt:

- ersetze Template-Identität und Platzhalterinhalte durch konkreten Projektnamen, Zweck, Setup und Nutzung;
- fülle `PROJECT_CONTEXT.md` aus und pflege die Datei kontinuierlich;
- passe `DOCUMENTATION.md` und `REPOSITORY.md` als laufende Regeln an;
- behalte normalerweise `AGENTS.md`, `COLLABORATION.md` und `PHILOSOPHY.md` und passe sie an;
- behalte `PROJECT_SETUP.md` und die anwendbaren Repository-Skills als Provenienz und wiederholbare Betriebswerkzeuge;
- ergänze die vom Projekt benötigte Quellen-, Test-, Konfigurations- und Dokumentationsstruktur;
- erstelle echte Decision Records nur für folgenreiche Entscheidungen;
- halte die standardisierte KI-Kollaborationsnotiz sichtbar und sachlich korrekt.

Halte Source-Template-Version und -Commit, Initialisierungsstatus, letzte Harmonisierungs-Baseline und beabsichtigte Abweichungen in `PROJECT_CONTEXT.md` fest. Das getestete Verhalten und die akzeptierten Entscheidungen eines abgeleiteten Projekts bleiben gegenüber späteren generischen Template-Änderungen maßgeblich.

## Verwendung dieses Templates

1. Erzeuge ein Repository aus dem Template und rufe `$start-project` auf.
2. Wähle den normalen schlanken Weg oder ausdrücklich `$grill-me`; beantworte
   auf dem schlanken Weg höchstens sechs unbeantwortete Engineering-Grundfragen,
   während der Agent `PROJECT_SETUP.md` und die übrigen Leitlinien automatisch
   anwendet.
3. Prüfe den initialisierten Repository-Stand, die Validierungsergebnisse und den vorgeschlagenen ersten Commit.
4. Lass den Agenten die Maintainer-Intention erfassen und eine validierungsorientierte Roadmap ableiten.
5. Richte die für das konkrete Projekt benötigte Code-, Test-, Dokumentations- und lokale Toolstruktur ein.
6. Klassifiziere externe Dateien über `input/`, halte beschränkte und nur lokale Inputs außerhalb von Git und bevorzuge bereinigte Fixtures, die Verhalten ohne unnötige Offenlegung reproduzieren.
7. Implementiere jeweils eine logische Änderung und validiere sie vor einer Commit-Empfehlung.
8. Dokumentiere öffentliches Verhalten, Konfiguration, Befehle, Risiken und Fehlerbehebung, wenn sie die Nutzung beeinflussen.
9. Dokumentiere dauerhafte Entscheidungen, halte `PROJECT_CONTEXT.md` aktuell und rufe den passenden Task-, Synchronisierungs-, Konsistenz- oder Retrospektive-Skill auf.
10. Schließe Milestones erst ab, wenn Implementierung, Validierung, Dokumentation und Versionsmetadaten einen kohärenten Zustand bilden.

## Tool-Setup für Maintainer

Installiere nur die Werkzeuge, die das abgeleitete Projekt benötigt. Eine praktische Baseline für lokale Codex-gestützte Entwicklung ist:

- [Git for Windows](https://gitforwindows.org/) und [GitHub Desktop](https://desktop.github.com/download/);
- [PowerShell](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows);
- [ripgrep (`rg`)](https://github.com/BurntSushi/ripgrep/releases) oder ein anderes schnelles lokales Suchwerkzeug;
- [Python](https://www.python.org/downloads/) mit einer projektlokalen virtuellen Umgebung, falls benötigt;
- [Node.js](https://nodejs.org/en/download/) mit projektlokalen Abhängigkeiten, falls benötigt;
- projektspezifische Test-, Lint-, Render- oder Build-Werkzeuge.

Bevorzuge lokale Umgebungen wie `.venv/` und `node_modules/` gegenüber globaler Installation. Halte Umgebungsdateien, Caches, Logs, ungeprüfte Inputs und erzeugte Arbeitsdateien ignoriert, sofern das Projekt nicht bewusst eine geprüfte Datei oder einen geprüften Output versioniert.

## Kontinuierliche Verbesserung

Entwicklungsprojekte sollten bewährte Praktiken bewahren und unnötige Komplexität entfernen. Validierte negative Ergebnisse, wiederkehrende Validierungsprobleme und Wartbarkeitserkenntnisse sind legitimes Projektwissen.

Nutze `$sync-template`, um ein Projekt mit seiner verifizierten Source-Template-Baseline zu vergleichen und ausgewählte Entwicklungen zu übernehmen. Verwende `$check-consistency` getrennt für Widersprüche zwischen Implementierung, Tests, Dokumentation und Roadmap und `$perform-retrospective` für Zusammenarbeit, Engineering-Übergaben, Validierungsstrategie und Arbeitsrhythmus. Ein Befund wird erst dann zum Template-Kandidaten, wenn seine Übertragbarkeit, Wartungskosten und Auswirkungen auf unterschiedliche Entwicklungsprojekte geprüft wurden.

Der Maintainer koordiniert die templateübergreifende Weiterentwicklung in einem privaten Governance-Repository namens `ai-templateverse`. Es dokumentiert gemeinsame Konventionen, bewusste Spezialisierungen und Evidenz aus abgeleiteten Projekten. Das Repository wird bewusst nicht verlinkt, da Template-Nutzer:innen keinen Zugriff darauf benötigen.

Die Governance-Koordination erzeugt keine verborgenen Engineering-Anforderungen. Jede Änderung, die dieses Template betrifft, muss hier durch gepflegte Leitlinien, gegebenenfalls Decision Records, den Changelog und die Release-Historie abgebildet werden. Wiederverwendbare Verbesserungen müssen Code, Tests, Konfiguration und nutzerorientierte Dokumentation aufeinander abgestimmt halten und dürfen nicht eine einzelne Implementierungserfahrung überpassen.

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE).
