# Skill-Bibliothek BBS

KI-Skills für Lehrkräfte an **berufsbildenden Schulen in Niedersachsen** (Schwerpunkt
Gewerbe-Technik, einschließlich Beruflichem Gymnasium). Bezugsrahmen: Leitlinie **SchuCu-BBS 2024**,
DQR, Rahmenrichtlinien des Beruflichen Gymnasiums.

> Jeder Skill liefert einen **geprüften Entwurf**, keine fertige Entscheidung. Fachliche
> Richtigkeit, Einsatz und Freigabe verantwortet die Lehrkraft bzw. das Bildungsgangteam.

## Schnellstart

| Umgebung | Installation |
|---|---|
| **Claude Code** (empfohlen) | Ordner aus `skills/<kategorie>/` nach `~/.claude/skills/` oder `<projekt>/.claude/skills/` kopieren. |
| **Claude** (claude.ai, Desktop-App) | Paket `<skill>.zip` unter **Releases** laden, unter *Einstellungen → Fähigkeiten → Skills* hochladen (ein Skill je Upload). |
| **AIS.chat**, ChatGPT, Gemini, fobizz u. a. | `ais-chat/<kategorie>/<skill>.md`: **ANWEISUNG** als Anweisung einfügen, **ANHÄNGE** als Wissen hochladen. Viele Skills überschreiten das Zeichenlimit von AIS.chat. |

Einstieg: `unterricht-entwickeln` wählt die passenden Skills und verkettet sie.

## Skills

Geordnet nach den Kategorien von AIS.chat.

| Kategorie | Skill | Ergebnis |
|---|---|---|
| Unterrichtsplanung | `unterricht-entwickeln` | Orchestrierung: Skills wählen, über die Planungsakte verketten, Abschlussbericht |
| | `dqr-zuordnen` | DQR-Niveau bestimmen, Kompetenzen und Aufgaben abgleichen |
| | `lernsituation-dokumentieren` | Lernsituation nach SchuCu-BBS 2024 entwickeln oder überführen |
| | `unterrichtsentwurf-erstellen` | Stundenverlauf, Sequenz, Entwurf für Unterrichtsbesuch |
| | `bloom-taxonomie` | Ziele und Aufgaben einordnen, Aufgabentreppen |
| | `klausur-erstellen` | Klassenarbeit mit Erwartungshorizont, Korrekturschablone, Notenschlüssel |
| | `abiturvorschlag-erstellen` | Abiturvorschläge A/B (BG Technik, Berufliche Informatik), Ausgabe als Word |
| Material | `unterrichtsmaterial-erstellen` | Arbeitsblatt, Infotext, Karten, Raster – Schüler- und Lehrerfassung |
| | `differenzierung-erstellen` | Hilfekarten, Fundamentum/Additum, Wahlaufgaben |
| | `quizfragen-erstellen` | Quiz aus Markdown nach GIFT (Moodle) und H5P |
| | `fachdiagramm-erstellen` | Blockschaltbild, Ablauf, Regelkreis, Struktogramm, ER, UML als SVG/draw.io |
| | `technologieschema-erstellen` | Technologieschema, Schaltplanauszug, GRAFCET, FUP, Netzplan als SVG/draw.io |
| | `lernlandkarte-erstellen` | Lernlandkarte für edumaps |
| | `schuelerseiten-veroeffentlichen` | Schülerfassung ohne Lösungen als MkDocs-Seiten |
| | `material-pruefen` | Fakten-, Code-, Form-, Link- und Metadatencheck mit Ampel |
| Feedback | `lernsituation-analysieren` | Prüfbericht zu vorhandenen Lernsituationen |
| | `unterrichtsentwurf-analysieren` | Selbstcheck oder kollegiale Beratung, ohne Note |
| | `unterricht-reflektieren` | Reflexion und Nachbesprechung, ohne Note |
| KI und Prompting | `ki-chatbot-einrichten` | Systemanweisung mit Probelauf für Moodle-KI-Chat und AIS.chat |
| | `ki-kennzeichnung` | Transparenzhinweise für Word, Moodle, edumaps |
| Lernbegleitung | `agiles-lernen-mit-ki` | Lernpfad in Sprints, Probeprüfung, Rollenspiel, AIS.chat-Paket |
| Schreiben und Texte | `sprachsensibel-ueberarbeiten` | Sprachsensible Fassung, Wortspeicher, Lesbarkeitswerte |
| Fachliche Experten | `experiment-planen` | Versuchsanleitung, Gefährdungsbeurteilung als Entwurf |
| | `wokwi-simulation-erstellen` | Arduino-/ESP32-Simulation mit Testszenarien |
| | `circuitjs-schaltung-erstellen` | CircuitJS-Schaltung mit Messpunkten und Erwartungswerten |
| | `programmieraufgabe-erstellen` | C/C++, Python, G-Code mit Startcode, Tests, Musterlösung |
| Projekte | `technikfolgen-abschaetzen` | Technikfolgenabschätzung mit Quellenmappe und Rollenkarten |

## Leitlinien

1. **Code vor KI.** Was regelbasiert lösbar ist, erledigt ein Python-Skript: Formate erzeugen,
   rechnen, prüfen. Die KI schreibt Inhalte; GIFT, H5P und SVG entstehen nie von Hand.
2. **Deterministisches Verhalten.** Alle Ergebnisse folgen dem Skill-Vertrag
   (`references/skill-vertrag.md`): gleicher Dateikopf, Pflichtabschnitte, nummerierte
   Dateinamen, feste Vorlagen. Zeichnungen entstehen als SVG aus einer YAML-Spec.
3. **Editierbarkeit.** Jedes Ergebnis entsteht zuerst als Markdown. Nach der Überarbeitung
   wandelt ein Skript es ins Zielformat (bisher: GIFT/H5P, edumaps, MkDocs, draw.io, Word für
   Abiturvorschläge). Änderungen nur in der Quelle.
4. **Prüfen per Skript.** Vor der Ausgabe prüft jeder Skill sein Ergebnis. Annahmen und
   Unsicheres werden markiert (`⚠️ Annahme:`, `🔎 Prüfen:`), nichts wird erfunden.
5. **Eigenständig und kombinierbar.** Jeder Skill arbeitet allein; Ergebnisse laufen über die
   Planungsakte (`00_planungsakte.md`). Ohne Skill-Funktion wird sie von Hand weitergegeben.
6. **Keine Bewertung von Personen.** Keine Noten und keine Urteile über einzelne Lernende oder
   Lehrkräfte. Entwürfe für Unterrichtsbesuche nur als gekennzeichneter Selbstcheck.
7. **Datenschutz.** Keine personenbezogenen Daten von Lernenden in den Chat; Namen werden
   lokal pseudonymisiert. Vor dem Einsatz von Chatbots mit Lernenden die Vorgaben der Schule
   beachten.
8. **Freigabe durch die Lehrkraft.** Material für Lernende erst nach Prüfung einsetzen und als
   KI-unterstützt kennzeichnen; Versuche gibt nur die Lehrkraft frei.

## Technik

- Python 3, für Werkzeug-Skills zusätzlich PyYAML; optional `g++` und `pdftotext`.
  Ohne Code-Ausführung (z. B. AIS.chat) entfallen Prüfung und Umwandlung.
- Werkzeugmodule aus *eduwerkzeuge* liegen unter `scripts/eduwerkzeuge/` (MIT-0).

```
skills/<kategorie>/<skill>/      SKILL.md, references/, assets/, scripts/
ais-chat/<kategorie>/<skill>.md  Fassung ohne Skill-Funktion (ANWEISUNG + ANHÄNGE)
```

**Erzeugtes Repository:** Dieses Repository wird mit `bibliothek.py weitergabe` aus einem
Quellverzeichnis erzeugt, das nicht veröffentlicht ist. Gemeinsame Dateien (Skill-Vertrag,
Prüfskripte wie `zeichnungen_pruefen.py`) werden zentral gepflegt und in jeden Skill kopiert.
Jeder Lauf ersetzt alle Dateien. Pull Requests werden deshalb nicht übernommen; Änderungen
bitte als Issue.

## Rückmeldung und Lizenz

Fehler und Wünsche als **Issue**. Lehrkräfte an BBS erreichen mich auch über hubbs.schule
(Gruppe „Generische KI im Berufsfeld Elektrotechnik“). Die Bibliothek ist ein privates
Nebenprojekt in der Testphase; geschäftliche Anfragen, Zusammenarbeit oder Support sind
nicht vorgesehen.

Texte, Anleitungen und Vorlagen: **CC0 1.0**; Skripte: **MIT-0**. Keine Namensnennung nötig –
siehe [`LICENSE.md`](LICENSE.md).
