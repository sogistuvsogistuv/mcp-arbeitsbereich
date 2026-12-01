# Entscheidungsbaum
**Thema:** Anwendungsarchitektur – Zusammenstellungen, Sessions und Speicherung
**Fragerunde:** 11
**Sitzungsstatus:** pausiert

## Aktuelle Frontier
- `D6` [offen]: Soll der Prototyp als Vue-Anwendung mit Vite starten oder von Beginn an ein Framework mit integriertem Backend verwenden?
- `D7` [offen]: Ist die erste nutzbare Version ein lokales Einzelplatzwerkzeug oder ein gemeinsam genutzter Arbeitsbereich?

## Entscheidungsbaum
- `D1` [geklärt] Wie sollen Chats und eine benannte Zusammenstellung zusammenhängen?
  - Antwortoptionen:
    - Ein Chat pro Session (Empfohlen in der ersten Runde).
    - Mehrere Chats pro Session.
    - Freitext
  - Ergebnis: Eine Zusammenstellung ist eine wiederverwendbare Vorlage. Sie kann mehrere unabhängige Chat-Sessions erzeugen. Bestehende Sessions lassen sich öffnen und umbenennen.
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
        - `D3` [geklärt] Darf eine Session ihre eigene Zusammenstellung nach dem Start verändern?
          - Gilt, wenn: Die Session erhält eine eigene Kopie.
          - Antwortoptionen:
            - Ja (Empfohlen): Die Session kann individuell angepasst werden.
            - Nein: Die Session-Konfiguration bleibt fest.
            - Freitext
          - Ergebnis: Ja. App-Platzierungen, Layout und ausgewählte Verbindungen können in der einzelnen Session verändert werden.
          - Folgefragen:
            - `D4` [geklärt] Soll eine angepasste Session als neue Zusammenstellung gespeichert werden können?
              - Gilt, wenn: Eine Session-Konfiguration darf verändert werden.
              - Antwortoptionen:
                - Ja (Empfohlen): Die angepasste Konfiguration kann erneut verwendet werden.
                - Nein: Änderungen gelten für diese Session.
                - Freitext
              - Ergebnis: Ja. Eine angepasste Session kann als neue Zusammenstellung gespeichert und wiederverwendet werden.
    - `D5` [geklärt] Welche Angaben sind beim Anlegen einer Zusammenstellung Pflicht?
      - Gilt, wenn: Zusammenstellungen lassen sich unabhängig von einzelnen Sessions anlegen.
      - Antwortoptionen:
        - Nur der Name.
        - Name plus mindestens eine App.
        - Freitext
      - Ergebnis: Ein Name und mindestens eine App sind Pflicht.
    - `D6` [offen] Soll der Prototyp als Vue-Anwendung mit Vite starten oder von Beginn an ein Framework mit integriertem Backend verwenden?
      - Gilt, wenn: Eine wiederverwendbare Zusammenstellung und eigenständige Sessions sollen in der Vue-Anwendung umgesetzt werden.
    - `D7` [offen] Ist die erste nutzbare Version ein lokales Einzelplatzwerkzeug oder ein gemeinsam genutzter Arbeitsbereich?
      - Gilt, wenn: Zusammenstellungen und Sessions sollen gespeichert und erneut geöffnet werden können.
      - Folgefragen:
        - `D8` [gesperrt durch: D7] Ab welchem Schritt und wo sollen Zusammenstellungen, Sessions und Chatverläufe dauerhaft gespeichert werden?
          - Gilt, wenn: D7 ist geklärt

## Fakten
- `F1` [ermittelt] Für Vue gibt es einen Chat-Client im AI SDK.
  - Quelle / Suchbereich: https://ai-sdk.dev/docs/migration-guides/migration-guide-5-0
  - Ergebnis: `@ai-sdk/vue` stellt eine Chat-Klasse bereit. Die sichtbare Oberfläche kann separat gewählt werden.
- `F2` [ermittelt] Vue stellt mit create-vue ein offizielles Vite-Setup bereit.
  - Quelle / Suchbereich: https://vuejs.org/guide/quick-start.html und https://vuejs.org/guide/scaling-up/testing.html
  - Ergebnis: TypeScript, Router, Pinia, Vitest und Playwright können direkt eingerichtet werden. Für Vue-Komponenten gibt es Vue Test Utils.
