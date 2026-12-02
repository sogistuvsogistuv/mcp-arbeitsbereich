# Umsetzungsplan für das erste Frontend

Der erste nutzbare Stand ist ein lokal startbarer Vue-Arbeitsbereich nach Variante A. In einer Session lässt sich die Prozess-Demo aus der Sidebar und aus dem Chat öffnen. Der Chat zeigt die Auswahl von `DEMO-001` an und verwendet sie für die nächste Statusabfrage. Eine zweite Demo-Ansicht für Logs macht den Wechsel zwischen Tabs und den Split prüfbar. Die erste echte MCP-App folgt als eigener Integrationsnachweis mit demselben Ablauf. [Frontend-Entscheidungen](entscheidungsbaum.md#entscheidungsbaum) · [Reihenfolge im Projekt](../../README.md#reihenfolge-für-den-prototyp)

Variante A, der sichtbare Chat am unteren Rand, der automatische Split, Chrome und Edge als Zielbrowser sowie die Chat-Meldung mit Schließen über die App-Leiste sind beschlossen. Für den lokalen Durchstich gilt als **Arbeitsannahme** eine Vite-SPA im Verzeichnis `frontend/` dieses Repositories. Sessions bleiben für diesen Stand im Arbeitsspeicher. Framework- und Betriebsform für die erste dauerhaft nutzbare Version ergeben sich aus den offenen Architekturentscheidungen D6 bis D8. [Frontend-Entscheidungen](entscheidungsbaum.md#entscheidungsbaum) · [Architekturentscheidungen](../architektur/entscheidungsbaum.md#entscheidungsbaum)

## Werkzeuge und Einsatzzeitpunkt

| Werkzeug | Verwendung im Projekt |
|---|---|
| Node.js 24 LTS ab 24.12 und npm | Entwicklungs- und Build-Laufzeit gemäß Setup. `package-lock.json` festschreiben und in weiteren Checkouts mit `npm ci` installieren. [Projekt-Setup](../../Setup.md#entwicklungsumgebung) · [Node.js-Releases](https://nodejs.org/en/about/previous-releases) · [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/) |
| Vue 3, TypeScript und Vite | Mit `create-vue` starten. Vue-Single-File-Components mit `<script setup lang="ts">` verwenden. Vite liefert Entwicklungsserver und Produktionsbuild. `vue-tsc` prüft auch die Typen in Vue-Templates. [Vue Quick Start](https://vuejs.org/guide/quick-start.html) · [Vue TypeScript](https://vuejs.org/guide/typescript/overview.html) · [Vite](https://vite.dev/guide/) |
| Vue Router und Pinia | Ab dem Session-Schritt bestimmt die Route, welche Session angezeigt wird. Pinia hält den gemeinsamen Zustand, den Sidebar, App-Bereich und Chat bearbeiten. [Vue Router](https://router.vuejs.org/guide/essentials/history-mode.html) · [Pinia](https://pinia.vuejs.org/introduction.html) |
| CSS Grid und Flexbox, `ResizeObserver` | Die Shell legt App-Bereich und Chat an. `ResizeObserver` liefert die tatsächlichen Maße des Inhaltsbereichs bei Fenster-, Sidebar- oder Chat-Größenänderungen. [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) |
| Vitest und Vue Test Utils | Vitest prüft Zustandswechsel und Größenberechnung. Vue Test Utils prüft gezielte Komponenteninteraktionen in einer simulierten DOM-Umgebung. [Vue Testing](https://vuejs.org/guide/scaling-up/testing.html) |
| Chrome und Edge | Die Oberfläche in beiden Desktopbrowsern manuell mit Maus und Tastatur abnehmen. Mit den Entwicklertools die drei vereinbarten Größen des sichtbaren Seitenbereichs einstellen. [Chrome DevTools](https://developer.chrome.com/docs/devtools/device-mode/) · [Edge DevTools](https://learn.microsoft.com/en-us/microsoft-edge/devtools/device-mode/) |
| Nuxt UI und Tailwind CSS | Kandidaten für den Chat. Eingabe und Verlauf zunächst als einfache Vue-Ansicht bauen. Im Vite-Projekt anschließend `UChatPrompt` und `UChatMessages` prüfen, wenn sie sich in den festen Chatbereich mit eigenem Verlaufsscrollen und definiertem Tastaturfokus einfügen. Nuxt UI bietet dafür ein Vite-Plugin für Vue. [Nuxt UI für Vue](https://ui.nuxt.com/docs/getting-started/installation/vue) · [ChatPrompt](https://ui.nuxt.com/docs/components/chat-prompt) · [ChatMessages](https://ui.nuxt.com/docs/components/chat-messages) |
| MCP Apps SDK und MCP Inspector | Ab dem Integrationsnachweis. `@modelcontextprotocol/ext-apps` liefert die View- und Host-Bausteine einschließlich `AppBridge`. Der Inspector prüft die Serververbindung, das Tool und die Ressource. `vite-plugin-singlefile` ist eine Option für Views mit eigenem HTML-Build. `cross-env` kommt bei Skripten mit plattformübergreifenden Umgebungsvariablen infrage. [MCP Apps Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html) · [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) |
| AI SDK für Vue und Fastify | Kandidaten für den anschließenden Modellanschluss. `@ai-sdk/vue` kann die Übertragung und gestreamte Antworten im Chat übernehmen. Ein TypeScript-Backend, etwa mit Fastify, verantwortet Modellaufrufe, berechtigte Serververbindungen und Zugangsdaten. [AI SDK für Vue](https://ai-sdk.dev/docs/getting-started/nuxt) · [Fastify mit TypeScript](https://fastify.dev/docs/latest/Reference/TypeScript/) |

## Architektur

```mermaid
flowchart TD
    Router["Vue Router"] --> Workspace["Aktive Arbeitsfläche"]
    Workspace --> Sessions["Pinia: Sessions"]
    Workspace --> Renderer["App-Renderer: Vue-Demos"]
    Sessions --> Layout["TypeScript: Platzierung und Maße"]
    Renderer -->|Instanzauswahl| Sessions
    Workspace --> Chat["Chat-Dock"]
    Chat -->|Nachricht senden| Control["Chat-Steuerung"]
    Sessions -->|Verlauf und Kontext| Control
    Control -->|Antwort oder Öffnungswunsch| Sessions
```

| Modul | Aufgabe und Schnittstelle |
|---|---|
| Arbeitsfläche | `WorkspaceView.vue` setzt Katalog, Tab-Leiste, App-Bereich und Chat-Dock zusammen. Die UI meldet Aktionen wie Öffnen, Wechseln und Schließen. Die Berechnung der Maße liegt in `useStageSize.ts`. Es beobachtet den App-Inhaltsbereich, sobald er im DOM steht, und beendet die Beobachtung beim Abbau der Ansicht. |
| Platzierung und Split | `layout.ts` berechnet aus angefordertem Ziel, Session-Zustand, App-Mindestmaßen und gemessenem Platz die nächste Anordnung. Ein Klick, der Dialog „Ziel …“, ein Drop und eine Chat-Aktion verwenden dieselben Platzierungsregeln. Tests rufen dieselben TypeScript-Funktionen auf wie der Session-Store. |
| Sessions | `sessionStore.ts` verwaltet Sessions und ihre Zustandswechsel. Die Route wählt per ID eine Session aus. Die Arbeitsfläche liest Layout, Chat und App-Zustand aus diesem Datensatz. So hängt eine Regel wie „bereits geöffnete App aktivieren“ weder vom Einstieg noch von einer einzelnen Vue-Ansicht ab. |
| App-Katalog und Renderer | Der feste Demo-Katalog gibt jeder App eine `appId`, einen Namen und ihre Mindestmaße. Der Renderer erhält die aktuelle Platzierung und zeigt die zugehörige Vue-Ansicht. Er meldet fachliche Ereignisse wie die Instanzauswahl an die Session. Der MCP-Renderer kann später dieselben Platzierungsdaten nutzen und die Ereignisse aus der Bridge übersetzen. |
| Chat-Steuerung | Nimmt beim Absenden Nachrichten und Instanzauswahl der aktuellen Session auf. Der Demo-Chat liefert eine feste Antwort oder einen typisierten Öffnungswunsch. Die Steuerung löst diesen über den Demo-Katalog auf und nutzt zum Öffnen dieselbe Session-Aktion wie die Sidebar. Die Chat-Ansicht zeigt Verlauf, Kontext, Eingabe und Rückmeldung. |

Die Struktur wächst entlang der Arbeitspakete. Jede Datei im Vorschlag entsteht, sobald sie eine konkrete Aufgabe übernimmt.

```text
frontend/
  src/
    main.ts
    App.vue
    router/
    workspace/     Arbeitsfläche, Katalog, App-Renderer, Platzierung und Maße
    sessions/      Session-Store und Session-Übersicht
    chat/          Chat-Dock, lokaler Ablauf und Antwortregeln
    demo/          Vue-Ansichten für Prozessinstanzen und Logs mit Beispieldaten
```

### Daten pro Session

- **Session.** Eine stabile `sessionId`, ein Name und ein Chatverlauf. Die Session enthält ihre geöffneten Platzierungen, den aktiven Tab, bei Bedarf die beiden Split-Seiten und die Chathöhe. Fenstermaße sind abgeleitete Werte. Der Layoutmodus kennt Einzelansicht und Split mit zwei verschiedenen geöffneten Platzierungen.
- **App und Platzierung.** `appId` benennt den Katalogeintrag. `placementId` benennt das konkrete Vorkommen in einer Session. Die Demo verwendet höchstens eine offene Platzierung pro App und Session. Filter, Auswahl und bei Listen die Scrollposition hängen an der Platzierung. Sie bleiben beim Wechsel von Tabs und Layout erhalten. Beim Schließen entfernt der Store den Zustand der Platzierung. Für die spätere MCP-Anbindung lässt sich die App über Verbindungs-ID und Ressourcen-URI einem konkreten Server zuordnen. [MCP-Apps-Referenz](../mcp-integration/mcp-apps-referenz.md#was-das-für-den-vue-arbeitsbereich-bedeutet)
- **Chat-Kontext.** Die Prozessauswahl speichert die Instanz-ID mit ihrer Quellplatzierung in der Session. Die Chat-Kontextzeile zeigt die Auswahl sofort. Beim Absenden verwendet der Chat den Kontext zu diesem Zeitpunkt. In der Demo bleibt er beim Wechsel zu Logs gültig. Wird die Auswahl aufgehoben oder ihre Platzierung geschlossen, entfernt die Session die zugehörige Kontextangabe. Bei mehreren auswählenden Views gilt die letzte bewusste Auswahl der Session. Wird sie aufgehoben oder ihre Platzierung geschlossen, wartet der Chat auf eine neue Auswahl. [MCP-Entscheidung D8](../mcp-integration/entscheidungsbaum.md#entscheidungsbaum)
- **Zusammenstellung.** Eine benannte Vorlage umfasst bei der späteren Verwaltung mindestens eine App und kann optionale Serververbindungen referenzieren. Jede daraus erzeugte Session erhält eine eigene Kopie der Konfiguration. Chatverlauf und Instanzauswahl entstehen pro Session. Eine angepasste Konfiguration kann später als neue Zusammenstellung gespeichert werden. Die Aufgabe der ersten Session-Ansicht ist das Anlegen und Wechseln von Arbeitsständen mit fester Demo-Konfiguration. [Architekturentscheidungen](../architektur/entscheidungsbaum.md#entscheidungsbaum) · [MCP-Entscheidungen zur Serverauswahl](../mcp-integration/entscheidungsbaum.md#entscheidungsbaum)

## 1. Vue-Grundgerüst

Im Hauptrepository `npm create vue@latest` aufrufen und als Projektverzeichnis `frontend` wählen. TypeScript, Router, Pinia und Vitest auswählen. Bei der End-to-End-Option „No“ wählen. Zuerst den Einstieg mit „Hello World“ verdrahten. Router und Store werden für die Session-Ansicht benötigt, die Tests nutzen ab dem nächsten Schritt die ersten Layoutregeln. Den Sample-Stand als Design- und Testreferenz verwenden. [Vue Quick Start](https://vuejs.org/guide/quick-start.html) · [Variante A am geprüften Sample-Stand](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/docs/variante-a-spezifikation.md)

```sh
npm create vue@latest
cd frontend
npm install
npm run type-check
npm run build
npm run dev
```

**Abnahme.** Ein frischer Checkout startet nach `npm ci` mit „Hello World“. Typprüfung und Produktionsbuild sind erfolgreich. Eine kurze Startanleitung nennt den Arbeitsordner, die Node-Version und die Skripte. [Projekt-Setup](../../Setup.md#vue-grundgerüst)

## 2. Arbeitsfläche nach Variante A

1. Kopfzeile, Platz für den App-Katalog, App-Bereich mit Tab-Leiste und Chat-Dock anlegen. Zwei Testansichten mit den späteren Demo-Mindestmaßen reichen für die Layoutprüfung. Die leere Bühne zeigt einen Einstieg zum Platzieren. Drop-Ziele erscheinen beim Ziehen oder im Dialog.
2. Der erste Tab nutzt die volle App-Fläche. Die Standardaktion für weitere Apps ist ein aktiver Vollbreiten-Tab. Zwei Apps erscheinen nebeneinander, wenn der Split bewusst aktiviert wird und beide Mindestmaße erfüllt sind. Eine Schaltfläche tauscht die Seiten, eine weitere bringt die aktive App zurück auf volle Breite.
3. Den App-Inhaltsbereich unterhalb der Tab-Leiste messen. Padding, Rahmen und sonstige Bedienelemente vor der Zuteilung berücksichtigen. Mit den tatsächlichen Maßen des angeforderten App-Paars rechnen, auch nach einem Seitentausch. Beim Platzieren aus Dialog oder Drop gelten die zum Zeitpunkt der Aktion gemessenen Maße.
4. App-Katalog, App-Inhalte und Chatverlauf bekommen eigene Scrollbereiche. Die Chat-Eingabe und ein lesbarer Ausschnitt des Verlaufs bleiben sichtbar. Die Chathöhe lässt sich über einen horizontalen Ziehgriff und mit der Tastatur erreichbare Schaltflächen ändern. Als Ausgangswerte dienen ungefähr 212, 176 und 164 Pixel bei den jeweiligen Vergleichsgrößen. Bei 390 Pixel Breite lässt sich der Katalog aufklappen und der Verlauf über „Verlauf“ vergrößern. [Variante A, Größen und Scrollen](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/docs/variante-a-spezifikation.md#L22-L74) · [W3C zur Alternative für Ziehbewegungen](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)

### Split berechnen

Für den Prototyp sind die Mindestmaße im Split 680 × 360 Pixel für Camunda und 360 × 240 Pixel für Logs. Beide Bereiche teilen sich dieselbe verfügbare Höhe. Die CSS-Spalte zwischen ihnen ist 8 Pixel breit. Der Split ist damit für dieses Paar ab 1048 Pixel nutzbarer Breite und 360 Pixel nutzbarer Höhe möglich. Die schmale Camunda-Einzelansicht erhält eine Liste mit separatem Detailaufruf. [Variante A, Mindestmaße](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/docs/variante-a-spezifikation.md#L22-L55)

Die vorgeschlagene automatische Zuteilung gibt jeder App ihre Mindestbreite und verteilt den Rest gleichmäßig. Bei 1184 Pixel nutzbarer Breite bleiben nach Abzug der Mindestbreiten und des Abstands 136 Pixel übrig. Camunda bekommt 748 Pixel, Logs 428 Pixel. Beim Seitentausch nimmt jede App ihre nutzbare Breite mit. Die feste Aufteilung der React-Demo würde Camunda auf der rechten Seite weniger als 680 Pixel zuweisen. Beide Reihenfolgen gehören deshalb in die Layouttests. [Frontend-Fakt F3](entscheidungsbaum.md#fakten)

Passt ein angeforderter Split nicht, öffnet sich die Ziel-App als Tab. Die Rückmeldung nennt den Platzmangel in Breite oder Höhe. Wird ein laufender Split zu klein, wechselt die Arbeitsfläche in den Tab-Modus mit der zuletzt aktiven App. Beide Tabs und ihre Daten bleiben verfügbar. Der Split lässt sich wieder einschalten, sobald Platz vorhanden ist.

**Abnahme.** Der Chat bleibt beim Scrollen, Öffnen und Größenwechsel sichtbar. Im ausreichend großen Fenster sind beide Apps in beiden Reihenfolgen bedienbar. Unterhalb einer Mindestbreite oder Mindesthöhe zeigen die Tabs dieselben Apps mit ihren bisherigen Daten.

## 3. Sessions

1. Eine Übersicht mit „Neue Demo-Session“ und die Route `/sessions/:sessionId` anlegen. Für den lokalen Stand ist Hash-History (`/#/sessions/…`) vorgesehen, damit direkter Einstieg und Navigation auf einem statischen Host ohne URL-Umschreibung funktionieren. Eine unbekannte ID führt mit einem kurzen Hinweis zur Übersicht. [Vue Router, Hash-History](https://router.vuejs.org/guide/essentials/history-mode.html#hash-mode)
2. Eine neue Session erhält ihre eigene leere Arbeitsfläche, die feste Demo-Konfiguration und einen eigenen Chat. Bereits angelegte Sessions aus der Übersicht öffnen, wechseln und umbenennen können. Die UI macht den lokalen Charakter kenntlich. Nach einem Neuladen beginnt ein neuer Arbeitsstand.
3. Session-Wechsel mit zwei Arbeitsständen und den Testansichten prüfen. In Session A geöffnete Tabs, Chathöhe und Testauswahl bleiben beim Wechsel zu B und zurück erhalten. Änderungen in B greifen ausschließlich auf B zu. Nachrichten aus einer später eingebundenen View werden über ihre registrierte Session und Platzierung zugeordnet.

**Abnahme.** Zwei Sessions lassen sich anlegen, unterscheiden und wieder öffnen. Die Auswahl der Route und der in der Arbeitsfläche sichtbare Session-Zustand stimmen überein, auch bei Zurück-Navigation oder einer unbekannten ID.

## 4. Sidebar, Demo-Apps und Chat

1. In der Sidebar „Prozessinstanzen“ und „Logs“ anbieten. Beide lassen sich per Klick, per Drag-and-drop oder über „Ziel …“ öffnen. Die Platzierungsdialoge sind mit Tab und Enter erreichbar, lassen sich mit Esc schließen und geben den Fokus an den Auslöser zurück. Bei schmaler Ansicht dieselben Aktionen im aufklappbaren Katalog anbieten. Für den Tab-Wechsel in der Einzelansicht das WAI-Tastaturmuster verwenden. Im Split benennen zwei Bereiche, welche App links und rechts sichtbar ist. Beim Schließen eines fokussierten Tabs geht der Fokus zum Nachbartab oder, beim letzten Tab, zum Einstieg zum Öffnen. [WAI-Tabs](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) · [W3C zur Alternative für Ziehbewegungen](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)
2. Die Prozess-Demo zeigt aus festen Daten mindestens den Prozess „Bestellung prüfen“, die Instanz `DEMO-001` und den Status „In Bearbeitung“. Logs zeigt wenige passende Testeinträge mit Instanz-ID. In der schmalen Prozessansicht führt eine Aktion von der Detailansicht zurück zur Liste. [Demo-Daten im Projekt](../../README.md#reihenfolge-für-den-prototyp)
3. Die Texteingabe „Ich möchte eine Camunda-Prozessinstanz auswählen“ löst in der lokalen Demo einen fest definierten Öffnungswunsch aus. Der Host öffnet oder aktiviert die Prozess-Demo in der aktiven Session. Beim ersten Öffnen nennt die Chat-Meldung den Namen der App. Der Tab lässt sich über die App-Leiste schließen. Bei wiederholter Anfrage aktiviert der Host den vorhandenen Tab, während der Tastaturfokus im Chat bleibt. Ist die App im Split schon sichtbar, wechselt nur die aktive App in der Arbeitsfläche.
4. Nach Auswahl von `DEMO-001` steht die ID sichtbar im Chat. Auf „Was ist hier der Status?“ antwortet die Demo anhand der ausgewählten Instanz mit „In Bearbeitung“. Ohne Auswahl bittet sie um eine Instanz. Für unbekannte Eingaben nennt sie die unterstützten Demo-Aktionen. Der Chat lässt sich vor der Auswahl und ohne konfigurierte MCP-Verbindung benutzen. [Frontend-Entscheidungen D7 und D8](entscheidungsbaum.md#entscheidungsbaum) · [MCP-Entscheidungen D2 und D7](../mcp-integration/entscheidungsbaum.md#entscheidungsbaum)

**Abnahme.** Sidebar und Chat führen zur selben Prozess-Demo in der aktiven Session. Wiederholtes Öffnen erzeugt keinen weiteren Tab. Auswahl, Statusabfrage und anschließender Tab-Wechsel funktionieren im selben Arbeitsstand. In einer zweiten Session ist die Auswahl erst verfügbar, wenn sie dort getroffen wurde.

## Tests und manuelle Browserabnahme

- **Vitest.** Split bei 1047 und 1048 Pixel Breite mit ausreichender Höhe prüfen, danach 359 und 360 Pixel Höhe mit ausreichender Breite. Beide Seitenzuordnungen und der Verlust von Platz sind separat prüfbar. Session-Tests decken unabhängigen Zustand, wiederholtes Öffnen derselben App und den Kontext der aktuellen Session beim Absenden ab.
- **Vue Test Utils.** Platzierung über den Dialog, Rückmeldung bei fehlendem Platz und Kontextanzeige nach der Instanzauswahl prüfen. Die Komponententests laufen in Vitest mit simulierter DOM-Umgebung. [Vue Testing](https://vuejs.org/guide/scaling-up/testing.html)

Für die manuelle Abnahme den Entwicklungsserver mit `npm run dev` starten. Die Seite in Chrome und Edge öffnen und in der flexiblen Ansicht der Entwicklertools den Gerätetyp „Desktop“ wählen. So lassen sich alle drei Vergleichsgrößen in CSS-Pixeln mit Maus und Tastatur prüfen. [Chrome DevTools](https://developer.chrome.com/docs/devtools/device-mode/) · [Edge DevTools](https://learn.microsoft.com/en-us/microsoft-edge/devtools/device-mode/)

| Fenstergröße | Erwarteter Ablauf in Chrome und Edge |
|---|---|
| 1440 × 900 | Prozess-Demo öffnen, `DEMO-001` wählen, Logs rechts platzieren und die Seiten tauschen. Beide App-Inhalte erfüllen ihre Mindestmaße. Die Chat-Eingabe bleibt beim Scrollen erreichbar. |
| 1024 × 768 | Logs im Tab öffnen, weil der Split mit Camunda zu breit ist. Vom großen Fenster in diese Größe wechseln und prüfen, dass ein laufender Split endet, beide Tabs erreichbar bleiben und `DEMO-001` erhalten bleibt. |
| 390 × 844 | Katalog öffnen, Prozess-Demo platzieren, zwischen Liste und Details wechseln und zu Logs wechseln. Katalog, Tabs, Chat-Kontext und Eingabe sind mit Maus und Tastatur erreichbar. |

In jeder Kombination eine neue Session anlegen. Die Prozess-Demo über den Katalog öffnen, den Chat-Einstieg wiederholen, `DEMO-001` wählen und den Status abfragen. Platzierung per Klick, Drag-and-drop und Tastaturdialog prüfen. Nach Esc und beim Schließen eines Tabs auf den Fokus achten. Beim Ändern der Chathöhe die Anzeige von Verlauf und Eingabe prüfen. Bei 1440 × 900 auch die Seiten tauschen. Beim Wechsel zu einer zweiten Session den getrennten Verlauf und Kontext prüfen. Browserversion, Seitenbereich und Ergebnis je Kombination erfassen.

Die erste Frontend-Abnahme ist erreicht, wenn Typprüfung, Build und Vitest erfolgreich sind und der manuelle Demo-Ablauf in beiden Zielbrowsern in allen drei Größen funktioniert. Bei einem Fehler in den Mindestmaßen zuerst die gemessene innere App-Fläche, den Zwischenraum und die Zuordnung zur linken oder rechten App prüfen. [Start- und Testbefehle](../../Setup.md#lokale-prüfungen)

## Folgepaket mit einer echten MCP-App

Für den Integrationsnachweis übernimmt eine Skybridge-Test-App die Instanzauswahl mit denselben Beispieldaten wie die lokale Vue-Demo. Der lokale Chat kann die von der Skybridge-Ansicht gemeldete Instanz-ID für die nächste feste Antwort verwenden. Für diesen Ablauf genügt der Demo-Chat. [Reihenfolge im Projekt](../../README.md#reihenfolge-für-den-prototyp) · [MCP-Apps-Referenz](../mcp-integration/mcp-apps-referenz.md#einbinden-und-testen)

1. Im lokalen Skybridge-Server ein lesendes Start-Tool für die Instanzauswahl mit der React-Ansicht verknüpfen. Das Tool verweist über `_meta.ui.resourceUri` auf eine `ui://`-URI. Die Ressource liefert das von Skybridge gebaute HTML mit dem MCP-App-MIME-Typ `text/html;profile=mcp-app`. Vor dem Einbau Verbindung, Tool und Ressource mit dem Inspector prüfen und die View im Referenz-Host ausführen. [Skybridge-Quickstart](https://docs.skybridge.tech/get-started/quickstart) · [Spezifikation zum Ressourcenformat](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#ui-resource-format) · [Referenz-Host](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples/basic-host)
2. Im Vue-Host den MCP-Renderer an der App-Platzierung einhängen. Er liest die UI-Ressource mit `resources/read`, richtet den Sandbox-Proxy auf separater Origin mit Content Security Policy ein und verbindet die View per `AppBridge`. Der Host meldet `hostCapabilities.updateModelContext`, liefert die Containermaße über `hostContext` und übergibt das Tool-Ergebnis nach der Initialisierung. Der Renderer bindet Anfragen an die registrierte Platzierung, die erlaubte Serververbindung und die freigegebenen Tools. Beim Schließen der Platzierung baut er Bridge und Iframe ab. [Sandbox-Proxy](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#sandbox-proxy) · [AppBridge](https://apps.extensions.modelcontextprotocol.io/api/classes/app-bridge.AppBridge.html) · [Skybridge-Kontextübergabe](https://github.com/alpic-ai/skybridge/blob/v2.1.2/docs/api-reference/use-model-context.mdx)
3. Beide Einstiege mit genau einer konfigurierten Test-App erproben. Für den Nachweis dürfen Sidebar und Chat denselben lesenden Tool-Aufruf nutzen. Meldet die View `DEMO-001` über `ui/update-model-context`, übernimmt der Host die ID in die Session der Quellplatzierung. Die ID muss im nächsten Chat-Schritt sichtbar sein und in der Statusantwort verwendet werden. Mit einer zweiten Session die korrekte Zuordnung prüfen. Je einen fehlerhaften Verbindungs- und View-Start mit einer verständlichen Meldung prüfen. [Kontextübergabe in der MCP-Apps-Spezifikation](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#requests-view--host) · [MCP-Apps-Referenz, gemeinsamer Machbarkeitsnachweis](../mcp-integration/mcp-apps-referenz.md#verwendung-in-grilling-sessions)

### App-Tool-Aufrufe an die geöffnete Ansicht weiterleiten

1. **Tool in der Ansicht registrieren.** Die Skybridge-Ansicht registriert mit `useRegisterViewTool` das Tool `select_instance` mit dem Pflichtfeld `instanceId` vom Typ String. Ein Klick in der Liste und der Tool-Aufruf nutzen dieselbe Auswahlfunktion. Sie prüft die ID anhand der Beispieldaten, markiert die Zeile und meldet `structuredContent.instanceId` über `useModelContext` an den Host. Der Tool-Handler gibt die ID auch im Aufrufergebnis zurück. Bei einer unbekannten ID bricht er die Auswahl mit `isError: true` ab. [Skybridge-Tool-Registrierung](https://github.com/alpic-ai/skybridge/blob/v2.1.2/docs/api-reference/use-register-view-tool.mdx)
2. **Tool für den Chat anbieten.** Sobald `ui/notifications/initialized` eingeht, prüft der Vue-Host `bridge.getAppCapabilities()?.tools`. Meldet die Ansicht diese Fähigkeit, liest der Host ihre Tools mit `bridge.listTools({})` und lädt die Liste bei `notifications/tools/list_changed` neu. Die Chat-Steuerung bietet dem Modell die freigegebenen Tools samt Eingabeschema für die Session an, aus der die Chat-Nachricht stammt. Sie ordnet jedem eindeutigen Modell-Toolnamen den Namen in der Ansicht, die `sessionId`, die `placementId` und die konkrete Bridge zu. [App-Provided Tools im MCP-Apps-Entwurf](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx#app-provided-tools) · [AppBridge.listTools](https://apps.extensions.modelcontextprotocol.io/api/classes/app-bridge.AppBridge.html#listtools)
3. **An die Zielansicht weiterleiten.** Beim Aufruf prüft der Vue-Host, ob das Tool für diese Session und die verbundene Platzierung weiterhin verfügbar ist. Er sendet `bridge.callTool({ name: "select_instance", arguments: { instanceId: "DEMO-001" } })` über die zugeordnete Bridge an den Iframe. Läuft das Modell im Backend, leitet der Chat-Kanal den Aufruf an den Browser und das Ergebnis mit derselben `toolCallId` zurück an den laufenden Chat-Turn. Der Vue-Host übernimmt die separate Kontextmeldung der Ansicht in die Session der Quellplatzierung. [AppBridge.callTool](https://apps.extensions.modelcontextprotocol.io/api/classes/app-bridge.AppBridge.html#calltool)
4. **Geschlossene Ansichten aus dem Tool-Angebot entfernen.** Beim Schließen entfernt der Host die Tool-Zuordnung der Platzierung. Ein verspäteter Aufruf für diese Platzierung endet mit einer verständlichen Fehlermeldung im zugehörigen Chat-Turn.

### Abnahme der Auswahl von DEMO-001

1. **Aufruf ohne Modell.** In Session A die Skybridge-Ansicht öffnen und warten, bis der Host `select_instance` anbietet. Einen festen Aufruf mit `instanceId: "DEMO-001"` über dieselbe Chat-Steuerung einspeisen, die später Modellaufrufe weiterleitet. Die Ansicht markiert `DEMO-001`, `structuredContent.instanceId` im Tool-Ergebnis enthält `DEMO-001` und die Chat-Kontextzeile zeigt die ID. Auf "Was ist hier der Status?" antwortet der Demo-Chat mit "In Bearbeitung".
2. **Chat-Befehl nach dem Modellanschluss.** In Chrome und Edge jeweils mit einer frisch geöffneten Ansicht ohne Auswahl beginnen. Im Chat "Wähle DEMO-001 in der Prozessansicht aus" eingeben. Den tatsächlichen Tool-Aufruf mit dieser ID prüfen. Für Markierung, Chat-Kontext und Statusantwort gilt das erwartete Ergebnis aus Schritt 1.
3. **Zwei Sessions und geschlossene Ansicht.** Nach der Auswahl in Session A dieselbe App in Session B öffnen. Chat-Kontext und Instanzauswahl in B sind anfangs leer. Zurück in Session A die Ansicht schließen und prüfen, dass der Host ihr Tool aus dem Angebot für A entfernt. Bei aktiver Session B den zuvor erfassten Aufruf für A erneut einspeisen. Erwartet sind eine Fehlermeldung für den Chat-Turn in A und eine leere Instanzauswahl in B.

### Offene Prüfaufgabe zur Camunda-Steuerung

**F13.** Kann der Agent über ein App-Tool in der vorhandenen Camunda-Cockpit-Ansicht eine konkrete Prozessinstanz auswählen? `DEMO-001` prüft den Aufruf im Vue-Host und die Reaktion der eigens gebauten Skybridge-Testansicht. Die Steuerbarkeit von Cockpit ist offen. [MCP-Entscheidungsbaum](../mcp-integration/entscheidungsbaum.md#fakten)

1. In der Camunda-Entwicklungsumgebung prüfen, ob die eingebettete Cockpit-Ansicht eine unterstützte Schnittstelle für die Instanzauswahl anbietet und ob die Keycloak-Anmeldung und die Berechtigung für eine Testinstanz in dieser Einbettung greifen.
2. Wenn ein Integrationspunkt verfügbar ist, aus derselben Vue-Session einen App-Tool-Aufruf mit der echten Testinstanz-ID an die geöffnete Ansicht senden. In Cockpit prüfen, ob es genau diese Instanz sichtbar auswählt, und das Tool-Ergebnis im Host erfassen. Der Prüfumfang ist die Auswahl einer vorhandenen Instanz.
3. Einbettungsart, Schnittstelle, Prüfumgebung und beobachtetes Ergebnis festhalten. Falls der Aufruf scheitert, den Punkt benennen, an dem der Nachweis aussteht. Die Rückmeldung einer Auswahl aus Cockpit an den Chat wird unter `F4` geprüft. [Camunda Cockpit und vorhandene Web-Oberflächen](../mcp-integration/mcp-apps-referenz.md#camunda-cockpit-und-vorhandene-web-oberflächen)

## Entscheidungen für den weiteren Ausbau

| Offener Punkt | Wann er für die Umsetzung gebraucht wird |
|---|---|
| Architektur D6 bis D8 | D6 entscheidet den Framework-Zuschnitt. D7 klärt Einzelplatz- oder Teamnutzung. Auf dieser Grundlage legt D8 fest, ab welchem Schritt und wo der Arbeitsstand dauerhaft gespeichert wird. [Architekturentscheidungen](../architektur/entscheidungsbaum.md#entscheidungsbaum) |
| MCP D11 und D13 | Vor dem Ausbau auf mehrere reale Apps klären, wann ein Start-Tool läuft und wie der Host einer Chat-Anfrage eine App zuordnet. [MCP-Entscheidungen](../mcp-integration/entscheidungsbaum.md#entscheidungsbaum) |
| MCP D9 und D10, Nachweise F3 bis F5 | Camunda Cockpit in der Entwicklungsumgebung auf Einbettung, Keycloak-Login und Übergabe der aktuellen Instanz prüfen. Beim Log-Server nachweisen, welches berechtigte Tool oder welche Ressource Logs nach Instanz-ID liefert. [MCP-Fakten](../mcp-integration/entscheidungsbaum.md#fakten) · [Einbettung von Cockpit](../mcp-integration/mcp-apps-referenz.md#camunda-cockpit-und-vorhandene-web-oberflächen) |
| MCP D12 | Den Creator planen, sobald entschieden ist, ob er vorhandene Oberflächen katalogisiert oder zusätzlich MCP-App-Hüllen erzeugt. [MCP-Entscheidungen](../mcp-integration/entscheidungsbaum.md#entscheidungsbaum) |
