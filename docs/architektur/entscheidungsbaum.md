# Entscheidungsbaum
**Thema:** Anwendungsarchitektur – Zusammenstellungen, Sessions und Speicherung
**Fragerunde:** 12
**Sitzungsstatus:** abgeschlossen

## Aktuelle Frontier

- `D9` [offen] Welcher Teil des in OpenCode geführten Chatverlaufs soll auch bei einem Ausfall in IndexedDB lesbar sein?
- **Prüfaufgabe `F5`.** Eine OpenCode-Session aus dem Vue-Arbeitsbereich anlegen, im zugeordneten Arbeitsverzeichnis nutzen und nach einem Neustart fortsetzen. [OpenCode-Abnahme](opencode-integration.md#verbindliche-abnahme-mit-opencode)

## Entscheidungsbaum
- `D1` [geklärt] Wie sollen Chats und eine benannte Zusammenstellung zusammenhängen?
  - Antwortoptionen:
    - Ein Chat pro Session (Empfohlen in der ersten Runde).
    - Mehrere Chats pro Session.
    - Freitext
  - Ergebnis: Eine Zusammenstellung ist eine wiederverwendbare Vorlage. Sie kann mehrere unabhängige Sessions erzeugen. Bestehende Sessions lassen sich öffnen und umbenennen.
  - Folgefragen:
    - `D2` [geklärt] Wie sollen Änderungen an einer Zusammenstellung bestehende Sessions betreffen?
      - Gilt, wenn: Eine Vorlage erzeugt mehrere unabhängige Sessions.
      - Antwortoptionen:
        - Unabhängige Kopie (Empfohlen): Neue Sessions übernehmen den aktuellen Stand. Bestehende Sessions verwenden ihre eigene Kopie.
        - Gemeinsame Vorlage: Änderungen gelten auch in bestehenden Sessions.
        - Änderung beim Öffnen einer bestehenden Session anbieten.
        - Freitext
      - Ergebnis: Jede neue Session erhält eine unabhängige Kopie der Zusammenstellung.
      - Folgefragen:
        - `D3` [geklärt] Darf eine Session ihre Kopie der Zusammenstellung nach dem Start verändern?
          - Gilt, wenn: Die Session erhält eine eigene Kopie.
          - Antwortoptionen:
            - Ja (Empfohlen): Die Session kann individuell angepasst werden.
            - Nein: Die Session-Konfiguration bleibt fest.
            - Freitext
          - Ergebnis: Ja. App-Platzierungen, Layout und ausgewählte MCP-Verbindungen können in der einzelnen Session verändert werden.
          - Folgefragen:
            - `D4` [geklärt] Soll die angepasste Konfiguration einer Session als neue Zusammenstellung gespeichert werden können?
              - Gilt, wenn: Eine Session-Konfiguration darf verändert werden.
              - Antwortoptionen:
                - Ja (Empfohlen): Die angepasste Konfiguration kann erneut verwendet werden.
                - Nein: Änderungen gelten für diese Session.
                - Freitext
              - Ergebnis: Ja. Die angepasste Konfiguration einer Session kann als neue Zusammenstellung gespeichert und wiederverwendet werden.
    - `D5` [geklärt] Welche Angaben sind beim Anlegen einer Zusammenstellung Pflicht?
      - Gilt, wenn: Zusammenstellungen lassen sich unabhängig von einzelnen Sessions anlegen.
      - Antwortoptionen:
        - Nur der Name.
        - Name plus mindestens eine App.
        - Freitext
      - Ergebnis: Ein Name und mindestens eine App sind Pflicht.
    - `D6` [geklärt] Soll der Prototyp als Vue-Anwendung mit Vite starten oder von Beginn an ein Framework mit integriertem Backend verwenden?
      - Gilt, wenn: Eine wiederverwendbare Zusammenstellung und eigenständige Sessions sollen in der Vue-Anwendung umgesetzt werden.
      - Antwortoptionen:
        - Vue mit Vite (Empfohlen): Ein schlanker Ausgangspunkt, solange ein integriertes Backend nicht vorausgesetzt wird.
        - Framework mit integriertem Backend.
        - Freitext
      - Ergebnis: Vue mit Vite.
    - `D7` [geklärt] Ist die erste nutzbare Version ein lokales Einzelplatzwerkzeug oder ein gemeinsam genutzter Arbeitsbereich?
      - Gilt, wenn: Zusammenstellungen und Sessions sollen gespeichert und erneut geöffnet werden können.
      - Antwortoptionen:
        - Lokales Einzelplatzwerkzeug (Empfohlen): Begrenzt den ersten Umfang, wenn gemeinsame Nutzung noch nicht erforderlich ist.
        - Gemeinsam genutzter Arbeitsbereich.
        - Freitext
      - Ergebnis: Zunächst ein lokales Einzelplatzwerkzeug. Ein User-Login mit Persistierung ist für später vorgesehen.
      - Folgefragen:
        - `D8` [geklärt] Ab welchem Schritt und wo sollen Zusammenstellungen, Sessions und Chatverläufe dauerhaft gespeichert werden?
          - Gilt, wenn: D7 ist geklärt
          - Antwortoptionen:
            - Ab der ersten nutzbaren Version im Browser, etwa in IndexedDB (Empfohlen): Zusammenstellungen und Sessions bleiben nach einem Neustart im selben Browser verfügbar, ohne ein Backend vorauszusetzen.
            - Ab der ersten nutzbaren Version in einem lokalen Backend oder einer lokalen Datenbank.
            - Dauerhafte Speicherung erst später; bis dahin gehen Daten beim Schließen verloren.
            - Freitext
          - Ergebnis: Zusammenstellungen, Sessions und Chatverläufe werden ab der ersten nutzbaren Version im Browser mit IndexedDB gespeichert.
          - Präzisierung für OpenCode. IndexedDB speichert die Session mit ihrer OpenCode-Zuordnung. OpenCode führt den maßgeblichen Chatverlauf. Der in D8 vorgesehene lokale Chatverlauf ist als Lesekopie geplant. [Session-Zuordnung](opencode-integration.md#wie-session-und-opencode-session-zusammenhängen)
          - Folgefragen:
            - `D9` [offen] Welcher Umfang des gespeicherten Chatverlaufs soll ohne Verbindung zu OpenCode lesbar sein?
              - Vorschlag. Den zuletzt geladenen Verlauf je OpenCode-Session als Lesekopie in IndexedDB halten, bei Wiederverbindung neu abgleichen und bei einem Ausfall als zuletzt geladenen Stand kennzeichnen.
              - Anforderung. Die Verbindung zu OpenCode führt über dieselbe gespeicherte Zuordnung. Eine fehlende OpenCode-Session oder ein abweichendes Arbeitsverzeichnis muss der Arbeitsbereich anzeigen. Die Oberfläche bietet erst nach einer bewussten Entscheidung eine neue Zuordnung an.

## Fakten
- `F1` [ermittelt] Für Vue gibt es einen Chat-Client im AI SDK.
  - Quelle / Suchbereich: https://ai-sdk.dev/docs/migration-guides/migration-guide-5-0
  - Ergebnis: `@ai-sdk/vue` stellt eine Chat-Klasse bereit. Die sichtbare Oberfläche kann separat gewählt werden.
- `F2` [ermittelt] Vue stellt mit create-vue ein offizielles Vite-Setup bereit.
  - Quelle / Suchbereich: https://vuejs.org/guide/quick-start.html und https://vuejs.org/guide/scaling-up/testing.html
  - Ergebnis: TypeScript, Router, Pinia, Vitest und Playwright können direkt eingerichtet werden. Für Vue-Komponenten gibt es Vue Test Utils.
- `F3` [ermittelt] Welchen Technologieansatz verwendet das Beispielprojekt?
  - Quelle / Suchbereich: `C:/Users/gomanza/git/mcp_arbeitsbereich_frontend_sample1/package.json`, `vite.config.ts`, `docs/variante-a-spezifikation.md`.
  - Ergebnis: Der implementierte Prototyp verwendet React und Vite. Die separate Spezifikation nennt Vue 3, TypeScript und Vite als Ziel-Stack. Express ist als Abhängigkeit aufgeführt; eine Backend-Integration ist dadurch nicht nachgewiesen.
- `F4` [ermittelt] Wie verwaltet das Beispielprojekt Sessions und Chatverläufe?
  - Quelle / Suchbereich: `C:/Users/gomanza/git/mcp_arbeitsbereich_frontend_sample1/src/components/workspace/InteractivePrototypeView.tsx`, `src/data/mockData.ts`, `src/logic/workspaceEngine.ts` und Suche im Verzeichnis `src`.
  - Ergebnis: Das React-Sample initialisiert Sessions aus Beispieldaten und hält sie im React-Zustand. Die Suche fand keine dauerhafte Browserspeicherung oder Netzwerkanbindung. Der Chat verwendet simulierte Antworten. Ein gemeinsamer Betrieb ist nicht nachgewiesen. „In Vorlage sichern“ setzt den Änderungsstatus zurück und zeigt eine Meldung, speichert aber keine Zusammenstellung.
- `F5` [nicht ermittelbar] Bleiben Chatverlauf und Arbeitsverzeichnis im Vue-Arbeitsbereich an dieselbe OpenCode-Session gebunden?
  - OpenCode V2 dokumentiert das Anlegen, Abfragen und Fortsetzen einer OpenCode-Session sowie das Laden des Chatverlaufs. V2.4.3 unterstützt vorgegebene Session- und Nachrichten-IDs für wiederholbare Aufrufe. [OpenCode HTTP API](https://opencode.ai/docs/api) · [Session-API in v2.4.3](https://github.com/anomalyco/opencode/blob/v2.4.3/packages/protocol/src/groups/session.ts)
  - Der Laufzeitnachweis steht aus. Zwei Sessions mit getrennten Arbeitsverzeichnissen anlegen. Beim Wiederöffnen nach Browser- und OpenCode-Neustart dieselben IDs, Arbeitsverzeichnisse und Nachrichten prüfen. Unterbrochene Aufrufe wiederholen und prüfen, dass keine doppelten Sessions oder Nachrichten entstehen. [Verbindliche OpenCode-Abnahme](opencode-integration.md#verbindliche-abnahme-mit-opencode)
