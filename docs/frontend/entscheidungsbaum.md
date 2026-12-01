# Entscheidungsbaum
**Thema:** Frontend – Layout, Design und Bedienung
**Fragerunde:** 11
**Sitzungsstatus:** pausiert

## Aktuelle Frontier
- `D2` [offen]: Was soll beim Ablegen einer App auf einem belegten Rasterplatz passieren?
- `D3` [offen]: Welche Größenänderungen soll das Raster im ersten Prototyp anbieten?
- `D4` [offen]: Welche Browser und Eingabearten sollen für den ersten Prototyp unterstützt und getestet werden?
- `D6` [offen]: Welche Anordnung hält große Apps bedienbar, wenn weitere Apps hinzukommen, und welche Rolle spielen dabei feste Rasterplätze?
- `D8` [offen]: Wie zeigt die Oberfläche eine aus dem Chat geöffnete App an, wenn die Arbeitsfläche bereits belegt ist?

## Entscheidungsbaum
- `D1` [geklärt] In welcher Reihenfolge wird die bedienbare Oberfläche aufgebaut?
  - Ergebnis: Zuerst die startbare Vue-Oberfläche mit Hello World, dann die Arbeitsfläche, anschließend eine Session und danach die Sidebar mit platzierbarer Demo-App. Das ursprünglich vorgesehene 3×2-Raster mit mehrfeldigen Bereichen ist die Vergleichsbasis für `D6`.
  - Folgefragen:
    - `D2` [offen] Was soll beim Ablegen einer App auf einem belegten Rasterplatz passieren?
      - Gilt, wenn: Der Prototyp platziert Apps per Drag-and-drop im Raster.
    - `D3` [offen] Welche Größenänderungen soll das Raster im ersten Prototyp anbieten?
      - Gilt, wenn: Das Raster soll Bereiche über mehrere Felder darstellen können.
    - `D4` [offen] Welche Browser und Eingabearten sollen für den ersten Prototyp unterstützt und getestet werden?
      - Gilt, wenn: Das Raster und seine Bedienung sollen im Browser geprüft werden.
- `D5` [geklärt] Wo bleibt der Chat sichtbar?
  - Ergebnis: Der Chat bleibt am unteren Rand der Arbeitsansicht sichtbar. Zu ihm gehören die Eingabe und ein lesbarer Ausschnitt des Verlaufs. Die genaue Höhe und ihr Verhalten bei kleineren Fenstern sind Teil des Layoutvergleichs.
  - Folgefrage:
    - `D6` [offen] Welche Anordnung hält große Apps bedienbar, wenn weitere Apps hinzukommen, und welche Rolle spielen dabei feste Rasterplätze?
      - Entscheidungshilfe: [Design-Prompt für zwei bis vier vergleichbare Entwürfe](prompts/layout-design.md).
- `D7` [gewünscht] Soll eine eindeutige Absicht im Chat die passende App öffnen?
  - Zielbild: „Ich möchte eine Camunda-Prozessinstanz auswählen“ öffnet eine passende, verfügbare Camunda-MCP-App in der aktiven Session. Eine bereits geöffnete App kann erneut in den Vordergrund kommen. Die Auswahl der Instanz erfolgt in der App.
  - Folgefrage:
    - `D8` [offen] Wie meldet die Oberfläche das Öffnen, und wo erscheint die App bei bereits belegter Arbeitsfläche?
      - Vorschlag: Die Arbeitsfläche zeigt die App, der Chat meldet den Schritt mit einer kurzen Rückmeldung und bietet „Rückgängig“ für neu geöffnete Apps. Bei Unklarheit fragt der Chat nach.
  - Zuständigkeit für App-Zuordnung und Verfügbarkeit. [MCP-Integration](../mcp-integration/entscheidungsbaum.md)

## Vorschlag für den ersten Layoutentwurf

Der Chat erhält einen eigenen Bereich am unteren Rand. Oberhalb davon teilen sich Apps den verfügbaren Platz. Beim Platzieren macht die Oberfläche passende Positionen sichtbar. Im normalen Betrieb genügt eine Aktion „App hinzufügen“.

Eine große App bekommt ihre bedienbare Mindestbreite und -höhe. Ist daneben Platz für die zweite App, erscheinen beide in einer geteilten Ansicht. Sonst erhält die zweite App einen Tab mit Namen und erkennbarem Zustand. Ein Klick oder eine Tastaturaktion wechselt den Fokus. Die vorherige App behält ihre Auswahl, etwa die gewählte Prozessinstanz. Auf schmalen Fenstern bleibt jeweils eine App oberhalb des Chats sichtbar.

Die Mindestgrößen sollten die tatsächliche Bedienung abbilden. Für den Prototyp genügen Annahmen, die mit der Prozess-Demo erprobt werden. Der Designvergleich soll zeigen, wann Tabs, geteilte Ansichten oder eine andere Anordnung den Arbeitsablauf am besten unterstützen.

## Fakten
- `F1` [ermittelt] Nuxt UI bietet Chat-Komponenten und unterstützt Vue mit Vite.
  - Quelle / Suchbereich: https://ui.nuxt.com/docs/getting-started/installation/vue und https://ui.nuxt.com/templates/chat
  - Ergebnis: `UChatPrompt` und `UChatMessages` sind Kandidaten für Eingabe und Verlauf im unteren Chatbereich.
