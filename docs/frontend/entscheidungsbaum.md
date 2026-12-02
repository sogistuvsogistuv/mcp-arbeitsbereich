# Entscheidungsbaum
**Thema:** Frontend – Layout, Design und Bedienung
**Fragerunde:** 12
**Sitzungsstatus:** abgeschlossen

Technische Grundlage für die Fragerunde. [MCP-Apps-Referenz](../mcp-integration/mcp-apps-referenz.md)

## Aktuelle Frontier

Keine entscheidungsreifen Fragen

## Entscheidungsbaum

- `D1` [geklärt] In welcher Reihenfolge wird die bedienbare Oberfläche aufgebaut?
  - Ergebnis: Zuerst die startbare Vue-Oberfläche mit Hello World, dann die Arbeitsfläche, anschließend eine Session und danach die Sidebar mit platzierbarer Demo-App.
  - Folgefragen:
    - `D4` [geklärt] Welche Browser und Eingabearten sollen für den ersten Prototyp unterstützt und getestet werden?
      - Gilt, wenn: Die Bedienung der Arbeitsfläche wird im Browser erprobt.
      - Antwortoptionen:
        - Chrome und Edge am Desktop (Empfohlen). Maus und Tastatur bei drei Vergleichsgrößen prüfen. Die schmale Ansicht zunächst im Desktopbrowser erproben. Der Prüfaufwand bleibt auf zwei Desktopbrowser und drei Fenstergrößen begrenzt.
        - Zusätzlich Firefox. Den Ablauf mit Maus und Tastatur auch in Firefox prüfen.
        - Desktop und echte Touch-Tests. Den Desktopablauf und die schmale Ansicht auf einem Mobilgerät prüfen.
        - Freitext
      - Ergebnis: Chrome und Edge am Desktop werden mit Maus und Tastatur bei 1440 × 900, 1024 × 768 und 390 × 844 Pixeln unterstützt und getestet. Die schmale Ansicht wird im Desktopbrowser erprobt.
    - `D5` [geklärt] Wo bleibt der Chat sichtbar?
      - Gilt, wenn: Die Arbeitsfläche umfasst App-Ansicht und Chat.
      - Ergebnis: Der Chat bleibt am unteren Rand der Arbeitsansicht sichtbar. Zu ihm gehören die Eingabe und ein lesbarer Ausschnitt des Verlaufs. Variante A sieht eine separat anpassbare Chathöhe vor.
      - Folgefragen:
        - `D6` [geklärt] Welche Anordnung hält große Apps bedienbar, wenn weitere Apps hinzukommen?
          - Gilt, wenn: Der Chat bleibt unterhalb des App-Bereichs sichtbar.
          - Ergebnis: Der Nutzer hat das grundlegende Design und Vorgehen des Frontend-Samples angenommen. Variante A ist die Grundlage für den Vue-Prototyp. Apps öffnen sich in einer großen Arbeitsfläche mit Tabs. Bei ausreichendem Platz können zwei Apps bewusst nebeneinander angezeigt werden. Bei Platzmangel erfolgt der Wechsel über Tabs. [Variante A](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/docs/variante-a-spezifikation.md#1-variantenbeschreibung-variante-a)
          - Folgefragen:
            - `D2` [entfallen] Was soll beim Ablegen einer App auf einem belegten Rasterplatz passieren?
              - Gilt, wenn: Die Arbeitsfläche verwendet belegbare Rasterplätze.
              - Grund: Variante A bietet vorübergehende Platzierungsziele für Tabs und Split.
            - `D3` [geklärt] Soll der 2er-Split automatisch aufteilen oder schon im ersten Prototyp eine verstellbare Trennlinie haben?
              - Gilt, wenn: Variante A erlaubt zwei Apps nebeneinander.
              - Antwortoptionen:
                - Automatische Aufteilung (Empfohlen). Der Host verteilt den verfügbaren Platz nach den Mindestmaßen beider Apps. Die Chathöhe bleibt separat anpassbar. Das hält die Bedienung im ersten Prototyp einfach.
                - Verstellbare Trennlinie. Die Person kann die Breite beider Apps per Maus und Tastatur innerhalb ihrer Mindestmaße ändern.
                - Freitext
              - Ergebnis: Der Host verteilt den verfügbaren Platz automatisch nach den Mindestmaßen beider Apps. Die Chathöhe bleibt separat anpassbar.
    - `D7` [geklärt] Welches Zielbild gilt für das Öffnen einer App aus dem Chat?
      - Gilt, wenn: Die Session enthält Chat und platzierbare Apps.
      - Ergebnis: „Ich möchte eine Camunda-Prozessinstanz auswählen“ soll die passende verfügbare App in der aktiven Session öffnen oder wieder in den Vordergrund holen. Die Instanzauswahl geschieht in der App. Die Zuordnung verfügbarer Apps gehört zur MCP-Integration. [MCP-Entscheidungsbaum](../mcp-integration/entscheidungsbaum.md)
      - Folgefragen:
        - `D8` [geklärt] Soll die Chat-Meldung für einen neu geöffneten Tab eine Aktion „Rückgängig“ anbieten?
          - Gilt, wenn: Der Chat kann eine App in der Session öffnen.
          - Ausgangspunkt: Die Demo macht den Tab aktiv oder fokussiert die bereits geöffnete App. Der Chat zeigt die Aktion an. Der Split bleibt eine Option der Arbeitsfläche.
          - Antwortoptionen:
            - Meldung und Tab-Schließen (Empfohlen). Eine kurze Meldung nennt die App. Die Person kann den Tab über die vorhandene App-Leiste schließen. Dafür wird die vorhandene Bedienung genutzt.
            - Meldung mit „Rückgängig“. Die Aktion schließt den neu geöffneten Tab und stellt die vorherige Ansicht wieder her.
            - Freitext
          - Ergebnis: Der Chat meldet, welche App geöffnet wurde. Der neu geöffnete Tab lässt sich über die App-Leiste schließen. Eine Rückgängig-Aktion ist nicht vorgesehen.

## Fakten

- `F1` [ermittelt] Nuxt UI bietet Chat-Komponenten und unterstützt Vue mit Vite.
  - Quelle / Suchbereich: https://ui.nuxt.com/docs/getting-started/installation/vue und https://ui.nuxt.com/templates/chat
  - Ergebnis: `UChatPrompt` und `UChatMessages` sind Kandidaten für Eingabe und Verlauf im unteren Chatbereich.
- `F2` [ermittelt] Welche Grundanordnung, Platzierungsziele und Mindestmaße beschreibt Variante A?
  - Quelle / Suchbereich: [Spezifikation und Vergleichsflächen](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/docs/variante-a-spezifikation.md#L8-L55) · [Platzierungslogik](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L138-L180)
  - Ergebnis: Die erste App nutzt die volle Arbeitsfläche. Weitere Apps können als Tab oder über ein temporäres Ziel im Split geöffnet werden. Für Camunda und Logs berechnet die Demo einen Bedarf von 1048 px. Die Vergleichsfläche mit 1440 × 900 bietet 1184 px Arbeitsbreite. Bei 1024 × 768 und 390 × 844 greift für dieses App-Paar der Tab-Ausweichweg. Die Werte stammen aus den vorgegebenen Demo-Größen.
- `F3` [ermittelt] Welche Größenänderungen und Mindestmaß-Prüfungen bildet die Demo ab?
  - Quelle / Suchbereich: [Größenberechnung](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L65-L104) · [Aufteilung in der Darstellung](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/WorkspaceStage.tsx#L180-L194) · [Chat-Höhe](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/ChatDock.tsx#L43-L116)
  - Ergebnis: Die Chathöhe ist separat anpassbar. Die Demo prüft für den Split die Summe der Mindestbreiten und rechnet bei der Darstellung mit einem festen Verhältnis von 62 zu 38. Nach einem Seitentausch weist ihre Rechnung Camunda rechts bei 1184 px Arbeitsbreite rund 450 px zu. Im Katalog sind für Camunda 680 px vorgesehen. Der Vue-Host muss die tatsächlich verfügbare Breite und Höhe jeder View prüfen.
- `F4` [ermittelt] Welche Eingaben und Prüfgrößen zeigt der Entwurf?
  - Quelle / Suchbereich: [Platzierung und Tastaturbedienung](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/docs/variante-a-spezifikation.md#L157-L182) · [Tests der Zustandslogik](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.test.ts)
  - Ergebnis: Der Entwurf zeigt Drag-and-drop sowie eine Platzierung per Dialog und Tastatur. Für kleine Fenster gibt es einen App-Katalog zum Aufklappen. Alle fünf vorhandenen Logiktests sind lokal bestanden. Sie prüfen drei simulierte Fenstergrößen, Absichtserkennung und Session-Zustand. Die Auswahl der Zielbrowser und Prüfungen mit echten Eingabegeräten sind offen.
- `F5` [ermittelt] Wie öffnet oder fokussiert die Demo eine App aus dem Chat?
  - Quelle / Suchbereich: [Chat-Aktion in der Session](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/InteractivePrototypeView.tsx#L128-L175) · [Wechsel von App und Split](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L186-L225) · [Chat-Rückmeldung](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L283-L321) · [MCP-Apps-Referenz](../mcp-integration/mcp-apps-referenz.md)
  - Ergebnis: Die Demo erkennt Stichwörter, aktiviert den passenden Tab und verwendet bereits geöffnete Tabs wieder. Eine im Split verbleibende zweite App kann sichtbar bleiben. Die Aktion erscheint als Nachricht mit kurzem Hinweis. Die App-Leiste bietet Schließen an. Eine Wiederherstellung der vorherigen Ansicht ist eine zusätzliche Bedienentscheidung.
- `F6` [ermittelt] Welche Teile der Vue- und MCP-Integration zeigt das Sample?
  - Quelle / Suchbereich: [Abhängigkeiten des Samples](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/package.json) · [Vue-Umsetzungsplan](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/docs/variante-a-spezifikation.md#L195-L219) · [MCP-Apps-Referenz](../mcp-integration/mcp-apps-referenz.md)
  - Ergebnis: Das Sample ist eine React-Demo mit lokalen Beispieldaten. Die Spezifikation beschreibt den Transfer nach Vue 3, TypeScript und Vite. Für echte MCP-Views kommen im Vue-Host eine Sandbox, die Bridge sowie die Zuordnung von App, Serververbindung und Session-Kontext hinzu.
