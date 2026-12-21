# Studium Autopilot – Zentrale Daten (`ecoba-daten`)

Offene, stündlich geprüfte JSON-Daten für die App [Studium Autopilot](https://github.com/studium-autopilot/app) an der
Universität Tübingen: Semestertermine, Fristen, Prüfungsphasen, Fachschafts- und Uni-Veranstaltungen sowie Übungs- und
Tutoriengruppen.

- Eine Pipeline gleicht öffentliche Quellen der Universität, der Fachbereiche und der Fachschaften stündlich ab;
  Änderungen werden regelbasiert, auf personenbezogene Daten und per KI geprüft und hier unter `v1/` veröffentlicht.
- Die App (wie zuvor ihr Vorgänger, die Obsidian-Vorlage [`ecoba`](https://github.com/studium-autopilot/ecoba)) lädt
  ausschließlich diese JSON-Daten, niemals Programmcode.
- **Format:** [FORMAT.md](FORMAT.md) beschreibt jede Datei in `v1/` und ändert sich im selben Commit wie die Daten.
- **Personenbezug:** Namen von Übungs- und Tutoriumsleitungen erscheinen nur in `v1/gruppen.json` und nur, wenn die
  Universität sie selbst öffentlich nennt (Alma-Vorlesungsverzeichnis, Lehrstuhlseite).

**Kein offizielles Angebot der Universität Tübingen. Keine Gewähr – maßgeblich sind Alma, ILIAS, das Prüfungsamt und die
jeweilige Prüfungsordnung.**

Fehler gefunden oder ein Name soll entfernt werden? Bitte ein [Issue im App-Repository](https://github.com/studium-autopilot/app/issues)
öffnen oder an [studiumautopilot@duck.com](mailto:studiumautopilot@duck.com) schreiben — ein Namenseintrag wird sofort
entfernt.

Lizenz: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de) – Philip Walter ([@pdotwalt](https://github.com/pdotwalt))
