# Umsetzungsplan für das erste Frontend

Der erste Prototyp ist ein lokal startbarer Vue-Arbeitsbereich nach Variante A. In einer Session lässt sich die Prozess-Demo aus der Sidebar und aus dem Chat öffnen. Der Chat zeigt die Auswahl von `DEMO-001` an und verwendet sie für die nächste Statusabfrage. Die Log-Demo macht den Wechsel zwischen Tabs und den Split prüfbar. Für die erste nutzbare Version muss derselbe Ablauf mit der MCP-Test-App und einer OpenCode-Session funktionieren. Die Anbindung beginnt mit dem Session-Arbeitspaket. [Frontend-Entscheidungen](entscheidungsbaum.md#entscheidungsbaum) · [OpenCode-Anforderungen](../architektur/opencode-integration.md)

Variante A, der sichtbare Chat am unteren Rand, der automatische Split, Chrome und Edge als Zielbrowser sowie die Chat-Meldung mit Schließen über die App-Leiste sind beschlossen. Der Host startet mit Vue und Vite im Verzeichnis `frontend/`. Die lokale Demo hält Sessions im Arbeitsspeicher. Für die Einzelplatzversion speichert IndexedDB die Session samt Zuordnung zur OpenCode-Session. OpenCode führt den maßgeblichen Chatverlauf. Der Entwurf für die Lesekopie in IndexedDB steht in D9. [Frontend-Entscheidungen](entscheidungsbaum.md#entscheidungsbaum) · [Architekturentscheidungen D6 bis D9](../architektur/entscheidungsbaum.md#entscheidungsbaum)

## Umsetzung im Überblick

```mermaid
flowchart TD
    R["Vorhanden · React-Sample mit Beispieldaten"] -. Designreferenz .-> V["1 · Vue-Grundgerüst"]
    V --> W["2 · Arbeitsfläche<br/>Sidebar, Tabs, Split, sichtbarer Chat"]
    W --> S["3 · Getrennte Sessions"]
    S --> D["4 · Prozess-Demo und Log-Demo<br/>DEMO-001 im lokalen Chat"]
    S -. Frühe Prüfung .-> O["OpenCode-Session anlegen und fortsetzen<br/>Chatverlauf und Arbeitsverzeichnis prüfen"]
    D --> M["5 · MCP-Test-App im Vue-Host<br/>Öffnen, anzeigen, Auswahl an Chat melden"]
    M --> A["Abnahme mit OpenCode<br/>MCP-App starten, DEMO-001 übernehmen und per App-Tool wählen"]
    O --> A
    W -. Parallel .-> P["Camunda Cockpit einbetten, Keycloak,<br/>Chat-Kontext und MCP-Verbindung für Logs prüfen"]
    P --> C["6 · Echte Camunda-Anbindung"]
    A --> C
    P -. Eigener Nachweis .-> F["F13 offen · App-Tool soll in Camunda Cockpit<br/>eine Prozessinstanz auswählen"]
```

## Werkzeuge und Einsatzzeitpunkt

| Werkzeug | Verwendung im Projekt |
|---|---|
| Node.js 24 LTS ab 24.12 und npm | Entwicklungs- und Build-Laufzeit gemäß Setup. `package-lock.json` festschreiben und in weiteren Checkouts mit `npm ci` installieren. [Projekt-Setup](../../Setup.md#entwicklungsumgebung) · [Node.js-Releases](https://nodejs.org/en/about/previous-releases) · [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/) |
| Vue 3, TypeScript und Vite | Mit `create-vue` starten. Vue-Single-File-Components mit `<script setup lang="ts">` verwenden. Vite liefert Entwicklungsserver und Produktionsbuild. `vue-tsc` prüft auch die Typen in Vue-Templates. [Vue Quick Start](https://vuejs.org/guide/quick-start.html) · [Vue TypeScript](https://vuejs.org/guide/typescript/overview.html) · [Vite](https://vite.dev/guide/) |
| Vue Router und Pinia | Ab dem Session-Schritt bestimmt die Route, welche Session angezeigt wird. Pinia hält den gemeinsamen Zustand, den Sidebar, App-Bereich und Chat bearbeiten. [Vue Router](https://router.vuejs.org/guide/essentials/history-mode.html) · [Pinia](https://pinia.vuejs.org/introduction.html) |
| CSS Grid und Flexbox, `ResizeObserver` | Die Shell legt App-Bereich und Chat an. `ResizeObserver` liefert die tatsächlichen Maße des Inhaltsbereichs bei Fenster-, Sidebar- oder Chat-Größenänderungen. [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) |
| Vitest und Vue Test Utils | Vitest prüft Zustandswechsel und Größenberechnung. Vue Test Utils prüft gezielte Komponenteninteraktionen in einer simulierten DOM-Umgebung. [Vue Testing](https://vuejs.org/guide/scaling-up/testing.html) |
| Chrome und Edge | Die Oberfläche in beiden Desktopbrowsern manuell mit Maus und Tastatur abnehmen. Mit den Entwicklertools die drei vereinbarten Größen des sichtbaren Seitenbereichs einstellen. [Chrome DevTools](https://developer.chrome.com/docs/devtools/device-mode/) · [Edge DevTools](https://learn.microsoft.com/en-us/microsoft-edge/devtools/device-mode/) |
| Nuxt UI und Tailwind CSS | Kandidaten für den Chat. Eingabe und Chatverlauf zunächst als einfache Vue-Komponente bauen. Im Vite-Projekt anschließend prüfen, ob `UChatPrompt` und `UChatMessages` in den Chat am unteren Rand passen, der Chatverlauf separat scrollt und der Tastaturfokus funktioniert. Nuxt UI bietet dafür ein Vite-Plugin für Vue. [Nuxt UI für Vue](https://ui.nuxt.com/docs/getting-started/installation/vue) · [ChatPrompt](https://ui.nuxt.com/docs/components/chat-prompt) · [ChatMessages](https://ui.nuxt.com/docs/components/chat-messages) |
| MCP Apps SDK und MCP Inspector | Ab dem Integrationsnachweis. `@modelcontextprotocol/ext-apps` liefert Bausteine für MCP-Views und Hosts, darunter `AppBridge`. Der Inspector prüft die MCP-Verbindung, das Server-Tool und die UI-Ressource. `vite-plugin-singlefile` ist eine Option für MCP-Views mit eigenem HTML-Build. `cross-env` kommt bei Skripten mit plattformübergreifenden Umgebungsvariablen infrage. [MCP Apps Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html) · [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) |
| OpenCode V2 und `@opencode/client` | Früh im Session-Arbeitspaket eine OpenCode-Session anlegen, Nachrichten senden, Ereignisse zuordnen und den Verlauf erneut laden. V2.4.3 ist der erste Kandidat für den Lauf. [OpenCode-Client](https://opencode.ai/docs/build/client/) · [OpenCode-Abnahme](../architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode) |
| TypeScript-Backend und Fastify | Das Backend vermittelt als OpenCode-Adapter Session-Aufrufe und Ereignisse sowie berechtigte MCP-Aufrufe. Es verwaltet die Zugangsdaten serverseitig. Fastify ist ein Kandidat für das Backend, `@ai-sdk/vue` für die Chat-Darstellung, sofern die Komponente den OpenCode-Nachrichtenfluss unterstützt. [Fastify mit TypeScript](https://fastify.dev/docs/latest/Reference/TypeScript/) · [AI SDK für Vue](https://ai-sdk.dev/docs/getting-started/nuxt) |

## Architektur

Das Diagramm zeigt den Zustandsfluss der lokalen Demo. Für den KI-Chat vermittelt der OpenCode-Adapter Nachrichten, Chatverlauf und Ereignisse zwischen dem Host und der zugeordneten OpenCode-Session. Der Host behält die App-Platzierungen und die AppBridge. [Architektur der OpenCode-Integration](../architektur/opencode-integration.md#wie-session-und-opencode-session-zusammenhängen)

```mermaid
flowchart TD
    Router["Vue Router"] --> Workspace["Aktive Arbeitsfläche"]
    Workspace --> Sessions["Pinia: Sessions"]
    Workspace --> Renderer["App-Renderer: Vue-Demos"]
    Sessions --> Layout["TypeScript: App-Platzierungen und Maße"]
    Renderer -->|Instanzauswahl| Sessions
    Workspace --> Chat["Chat"]
    Chat -->|Nachricht senden| Control["Chat-Steuerung"]
    Sessions -->|Chatverlauf und Chat-Kontext| Control
    Control -->|Antwort oder Öffnungswunsch| Sessions
```

| Modul | Aufgabe und Schnittstelle |
|---|---|
| Arbeitsfläche | `WorkspaceView.vue` setzt App-Katalog, Tab-Leiste, App-Bereich und Chat zusammen. Die UI meldet Aktionen wie Öffnen, Wechseln und Schließen. `useStageSize.ts` beobachtet die Fläche unter der Tab-Leiste, sobald sie im DOM steht, und beendet die Beobachtung beim Abbau der Arbeitsfläche. |
| Platzierung und Split | `layout.ts` berechnet aus angefordertem Ziel, Session-Zustand, App-Mindestmaßen und gemessenem Platz die nächste Anordnung. Ein Klick, der Dialog „Ziel …“, ein Drop und eine Chat-Aktion verwenden dieselben Platzierungsregeln. Tests rufen dieselben TypeScript-Funktionen auf wie der Session-Store. |
| Sessions | `sessionStore.ts` verwaltet Sessions und ihre Zustandswechsel. Die Route wählt per ID eine Session aus. Die Arbeitsfläche liest Layout und App-Platzierungen aus der Session. Der Chatverlauf kommt in der Demo aus dem Store und beim KI-Chat aus der zugeordneten OpenCode-Session. Für das Fokussieren einer vorhandenen App-Platzierung verwenden alle Vue-Komponenten dieselbe Regel. |
| App-Katalog und Renderer | Jeder Katalogeintrag für die Demo enthält `appId`, Name und Mindestmaße. Der Renderer erhält die aktuelle App-Platzierung und zeigt die zugehörige Vue-Komponente. Er meldet fachliche Ereignisse wie die Instanzauswahl an die Session. Der MCP-Renderer kann später dieselben Platzierungsdaten nutzen und die Ereignisse aus der Bridge übersetzen. |
| Chat-Steuerung | Nimmt beim Absenden die Chatnachricht und den aktuellen Chat-Kontext der Session auf. Im Demo-Chat liefert sie eine feste Antwort oder einen typisierten Öffnungswunsch. Im KI-Chat sendet sie an den OpenCode-Adapter. Der Host ordnet einen Start-Tool-Aufruf dem App-Katalog zu und öffnet die App-Platzierung mit derselben Session-Aktion wie die Sidebar. |

Die Struktur wächst entlang der Arbeitspakete. Jede Datei im Vorschlag entsteht, sobald sie eine konkrete Aufgabe übernimmt.

```text
frontend/
  src/
    main.ts
    App.vue
    router/
    workspace/     Arbeitsfläche, App-Katalog, App-Renderer, App-Platzierungen und Maße
    sessions/      Session-Store und Session-Übersicht
    chat/          Chat, lokaler Ablauf und Antwortregeln
    demo/          Prozess-Demo und Log-Demo mit Beispieldaten
```

### Daten pro Session

- **Session.** Eine stabile `sessionId`, ein Name und der Zustand der Arbeitsfläche mit App-Platzierungen, aktivem Tab, Split-Seiten und Chathöhe. Fenstermaße sind abgeleitete Werte. Sobald der KI-Chat genutzt wird, verweist die Session auf ihre OpenCode-Session mit OpenCode-Instanz, `openCodeSessionId` und Arbeitsverzeichnis. Der Verlauf wird über diese Zuordnung geladen. [Session-Zuordnung](../architektur/opencode-integration.md#wie-session-und-opencode-session-zusammenhängen)
- **Katalogeintrag und App-Platzierung.** `appId` identifiziert den Katalogeintrag. `placementId` identifiziert die App-Platzierung in einer Session. Die Demo verwendet höchstens eine offene App-Platzierung pro Katalogeintrag und Session. Filter, Auswahl und bei Listen die Scrollposition gehören zur App-Platzierung und bleiben beim Wechsel von Tabs und Layout erhalten. Beim Schließen entfernt der Store den Zustand der App-Platzierung. Für die MCP-Integration verweist der Katalogeintrag auf die MCP-Verbindung und die UI-Ressource. [MCP-Apps-Referenz](../mcp-integration/mcp-apps-referenz.md#was-das-für-den-vue-arbeitsbereich-bedeutet)
- **Chat-Kontext.** Die Session speichert die Prozessinstanz-ID zusammen mit der App-Platzierung, aus der die Auswahl stammt. Die Chat-Kontextzeile zeigt die Auswahl sofort. Beim Absenden verwendet der Chat den zu diesem Zeitpunkt gültigen Chat-Kontext. In der Demo gilt er auch in der Log-Demo. Bei mehreren geöffneten MCP-Views zählt die letzte bewusste Auswahl der Session. Wird sie aufgehoben oder ihre App-Platzierung geschlossen, leert der Host den Chat-Kontext und wartet auf eine neue Auswahl. [MCP-Entscheidung D8](../mcp-integration/entscheidungsbaum.md#entscheidungsbaum)
- **Zusammenstellung.** Eine benannte Vorlage umfasst bei der späteren Verwaltung mindestens eine App und kann optionale MCP-Verbindungen referenzieren. Jede neue Session erhält eine eigene Kopie der Zusammenstellung. OpenCode-Zuordnung, Chatverlauf und Instanzauswahl entstehen pro Session. Eine angepasste Konfiguration kann später als neue Zusammenstellung gespeichert werden. In der ersten Session-Übersicht lassen sich Sessions mit fester Demo-Konfiguration anlegen und wechseln. [Architekturentscheidungen](../architektur/entscheidungsbaum.md#entscheidungsbaum) · [Zuordnung der MCP-Verbindungen](../mcp-integration/entscheidungsbaum.md#entscheidungsbaum)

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

1. Kopfzeile, Platz für den App-Katalog, App-Bereich mit Tab-Leiste und Chat anlegen. Zwei Vue-Testkomponenten mit den späteren Demo-Mindestmaßen reichen für die Layoutprüfung. Der leere App-Bereich zeigt einen Einstieg zum Öffnen einer App. Platzierungsziele erscheinen beim Ziehen oder im Dialog.
2. Der erste Tab nutzt die volle App-Fläche. Die Standardaktion für weitere Apps ist ein aktiver Vollbreiten-Tab. Zwei Apps erscheinen nebeneinander, wenn der Split bewusst aktiviert wird und beide Mindestmaße erfüllt sind. Eine Schaltfläche tauscht die Seiten, eine weitere bringt die aktive App zurück auf volle Breite.
3. Den App-Inhaltsbereich unterhalb der Tab-Leiste messen. Padding, Rahmen und sonstige Bedienelemente vor der Zuteilung berücksichtigen. Mit den tatsächlichen Maßen des angeforderten App-Paars rechnen, auch nach einem Seitentausch. Beim Platzieren aus Dialog oder Drop gelten die zum Zeitpunkt der Aktion gemessenen Maße.
4. App-Katalog, App-Inhalte und Chatverlauf bekommen eigene Scrollbereiche. Die Chat-Eingabe und ein lesbarer Ausschnitt des Chatverlaufs bleiben sichtbar. Die Chathöhe lässt sich über einen horizontalen Ziehgriff und mit der Tastatur erreichbare Schaltflächen ändern. Als Ausgangswerte dienen ungefähr 212, 176 und 164 Pixel bei den jeweiligen Vergleichsgrößen. Bei 390 Pixel Breite lässt sich der App-Katalog aufklappen und der Chatverlauf über „Verlauf“ vergrößern. [Variante A, Größen und Scrollen](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/docs/variante-a-spezifikation.md#L22-L74) · [W3C zur Alternative für Ziehbewegungen](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)

### Split berechnen

Für den Prototyp sind die Mindestmaße im Split 680 × 360 Pixel für die Prozess-Demo und 360 × 240 Pixel für die Log-Demo. Beide App-Platzierungen teilen sich dieselbe verfügbare Höhe. Die CSS-Spalte zwischen ihnen ist 8 Pixel breit. Der Split ist damit für dieses Paar ab 1048 Pixel nutzbarer Breite und 360 Pixel nutzbarer Höhe möglich. Bei geringer Breite zeigt die Prozess-Demo eine Liste mit separatem Detailaufruf. [Variante A, Mindestmaße](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/docs/variante-a-spezifikation.md#L22-L55)

Die vorgeschlagene automatische Zuteilung gibt jeder App-Platzierung ihre Mindestbreite und verteilt den Rest gleichmäßig. Bei 1184 Pixel nutzbarer Breite bleiben nach Abzug der Mindestbreiten und des Abstands 136 Pixel übrig. Die Prozess-Demo bekommt 748 Pixel und die Log-Demo 428 Pixel. Beim Seitentausch nimmt jede App-Platzierung ihre nutzbare Breite mit. Die feste Aufteilung im React-Sample würde der App für Prozessinstanzen rechts weniger als 680 Pixel zuweisen. Beide Reihenfolgen gehören deshalb in die Layouttests. [Frontend-Fakt F3](entscheidungsbaum.md#fakten)

Passt ein angeforderter Split nicht, öffnet sich die Ziel-App als Tab. Die Rückmeldung nennt den Platzmangel in Breite oder Höhe. Wird ein laufender Split zu klein, wechselt die Arbeitsfläche in den Tab-Modus mit der zuletzt aktiven App. Beide Tabs und ihre Daten bleiben verfügbar. Der Split lässt sich wieder einschalten, sobald Platz vorhanden ist.

**Abnahme.** Der Chat bleibt beim Scrollen, Öffnen und Größenwechsel sichtbar. Im ausreichend großen Fenster sind beide Apps in beiden Reihenfolgen bedienbar. Unterhalb einer Mindestbreite oder Mindesthöhe zeigen die Tabs dieselben Apps mit ihren bisherigen Daten.

## 3. Sessions

1. Eine Übersicht mit „Neue Demo-Session“ und die Route `/sessions/:sessionId` anlegen. Für den lokalen Stand ist Hash-History (`/#/sessions/…`) vorgesehen, damit direkter Einstieg und Navigation auf einem statischen Host ohne URL-Umschreibung funktionieren. Eine unbekannte ID führt mit einem kurzen Hinweis zur Übersicht. [Vue Router, Hash-History](https://router.vuejs.org/guide/essentials/history-mode.html#hash-mode)
2. Eine neue Session erhält ihre eigene leere Arbeitsfläche, die feste Demo-Konfiguration und einen eigenen Chatverlauf. Bereits angelegte Sessions aus der Übersicht öffnen, wechseln und umbenennen können. In der lokalen Demo geht der Zustand beim Neuladen verloren. Die nutzbare Version stellt die gespeicherte Arbeitsfläche und die zugeordnete OpenCode-Session wieder her.
3. Sessionwechsel mit zwei Sessions und den Vue-Testkomponenten prüfen. In Session A geöffnete Tabs, Chathöhe und Testauswahl bleiben beim Wechsel zu B und zurück erhalten. Änderungen in B greifen ausschließlich auf B zu. Für später eingebundene MCP-Views ordnet der Host Nachrichten ihrer registrierten Session und App-Platzierung zu.

**Abnahme.** Zwei Sessions lassen sich anlegen, unterscheiden und wieder öffnen. Die Auswahl der Route und der in der Arbeitsfläche sichtbare Session-Zustand stimmen überein, auch bei Zurück-Navigation oder einer unbekannten ID.

### OpenCode früh anbinden

Mit dem Session-Arbeitspaket eine veröffentlichte OpenCode-V2-Version und ein Test-Arbeitsverzeichnis festlegen. Den Adapter mit Session-Erstellung, Chatnachricht, Verlauf und Wiederverbindung prüfen, während die lokale Layout-Demo entsteht. Die Prüfschritte müssen vor dem gemeinsamen Nachweis mit der MCP-Test-App funktionieren. [Setup](../../Setup.md#opencode-für-den-integrationsnachweis) · [OpenCode-Abnahme](../architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode)

Beim ersten KI-Chat die OpenCode-Zuordnung in IndexedDB speichern. Beim erneuten Öffnen über dieselbe `sessionId` das Arbeitsverzeichnis prüfen und denselben Verlauf laden. Bei zwei Sessions Eingaben, Ereignisse, Chat-Kontext und verfügbare MCP-Verbindungen der jeweiligen OpenCode-Session zuordnen. Bei einem Ausfall bleibt die Arbeitsfläche bedienbar und der Chat zeigt, ob die gespeicherte OpenCode-Session vorübergehend unerreichbar ist oder fehlt. [Architektur-Fakt F5](../architektur/entscheidungsbaum.md#fakten)

## 4. Sidebar, Prozess-Demo, Log-Demo und Chat

1. In der Sidebar „Prozessinstanzen“ und „Logs“ anbieten. Beide lassen sich per Klick, per Drag-and-drop oder über „Ziel …“ öffnen. Die Platzierungsdialoge sind mit Tab und Enter erreichbar, lassen sich mit Esc schließen und geben den Fokus an den Auslöser zurück. Bei geringer Fensterbreite dieselben Aktionen im aufklappbaren App-Katalog anbieten. Für den Tab-Wechsel in der Einzelansicht das WAI-Tastaturmuster verwenden. Im Split benennen zwei Bereiche, welche App links und rechts sichtbar ist. Beim Schließen eines fokussierten Tabs geht der Fokus zum Nachbartab oder, beim letzten Tab, zum Einstieg zum Öffnen. [WAI-Tabs](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) · [W3C zur Alternative für Ziehbewegungen](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)
2. Die Prozess-Demo zeigt aus festen Daten mindestens den Prozess „Bestellung prüfen“, die Prozessinstanz `DEMO-001` und den Status „In Bearbeitung“. Die Log-Demo zeigt wenige passende Testeinträge mit Prozessinstanz-ID. Bei geringer Fensterbreite führt in der Prozess-Demo eine Aktion von den Details zurück zur Liste. [Demo-Daten im Projekt](../../README.md#reihenfolge-für-den-prototyp)
3. Die Texteingabe „Ich möchte eine Camunda-Prozessinstanz auswählen“ löst in der lokalen Demo einen fest definierten Öffnungswunsch aus. Der Host öffnet oder aktiviert die Prozess-Demo in der aktiven Session. Beim ersten Öffnen nennt die Chat-Meldung den Namen der App. Der Tab lässt sich über die App-Leiste schließen. Bei wiederholter Anfrage aktiviert der Host den vorhandenen Tab, während der Tastaturfokus im Chat bleibt. Ist die App im Split schon sichtbar, wechselt nur die aktive App in der Arbeitsfläche.
4. Nach Auswahl von `DEMO-001` steht die ID sichtbar im Chat. Auf „Was ist hier der Status?“ antwortet die Demo anhand der ausgewählten Instanz mit „In Bearbeitung“. Ohne Auswahl bittet sie um eine Instanz. Für unbekannte Eingaben nennt sie die unterstützten Demo-Aktionen. Der Chat lässt sich vor der Auswahl und ohne konfigurierte MCP-Verbindung benutzen. [Frontend-Entscheidungen D7 und D8](entscheidungsbaum.md#entscheidungsbaum) · [MCP-Entscheidungen D2 und D7](../mcp-integration/entscheidungsbaum.md#entscheidungsbaum)

**Abnahme.** Sidebar und Chat führen zur selben Prozess-Demo in der aktiven Session. Wiederholtes Öffnen fokussiert die vorhandene App-Platzierung. Auswahl, Statusabfrage und anschließender Tab-Wechsel funktionieren in derselben Session. In einer zweiten Session ist die Auswahl erst verfügbar, wenn sie dort getroffen wurde.

## Tests und manuelle Browserabnahme

- **Vitest.** Split bei 1047 und 1048 Pixel Breite mit ausreichender Höhe prüfen, danach 359 und 360 Pixel Höhe mit ausreichender Breite. Beide Seitenzuordnungen und der Verlust von Platz sind separat prüfbar. Session-Tests decken unabhängigen Zustand, wiederholtes Öffnen derselben App und den Kontext der aktuellen Session beim Absenden ab.
- **Vue Test Utils.** Platzierung über den Dialog, Rückmeldung bei fehlendem Platz und Kontextanzeige nach der Instanzauswahl prüfen. Die Komponententests laufen in Vitest mit simulierter DOM-Umgebung. [Vue Testing](https://vuejs.org/guide/scaling-up/testing.html)

Für die manuelle Abnahme den Entwicklungsserver mit `npm run dev` starten. Die Seite in Chrome und Edge öffnen und in der flexiblen Ansicht der Entwicklertools den Gerätetyp „Desktop“ wählen. So lassen sich alle drei Vergleichsgrößen in CSS-Pixeln mit Maus und Tastatur prüfen. [Chrome DevTools](https://developer.chrome.com/docs/devtools/device-mode/) · [Edge DevTools](https://learn.microsoft.com/en-us/microsoft-edge/devtools/device-mode/)

| Fenstergröße | Erwarteter Ablauf in Chrome und Edge |
|---|---|
| 1440 × 900 | Prozess-Demo öffnen, `DEMO-001` wählen, die Log-Demo rechts platzieren und die Seiten tauschen. Beide App-Platzierungen erfüllen ihre Mindestmaße. Die Chat-Eingabe bleibt beim Scrollen erreichbar. |
| 1024 × 768 | Die Log-Demo im Tab öffnen, weil der Split mit der Prozess-Demo zu breit ist. Vom großen Fenster in diese Größe wechseln und prüfen, dass ein laufender Split endet, beide Tabs erreichbar bleiben und `DEMO-001` erhalten bleibt. |
| 390 × 844 | App-Katalog öffnen, Prozess-Demo platzieren, zwischen Liste und Details wechseln und zur Log-Demo wechseln. App-Katalog, Tabs, Chat-Kontext und Eingabe sind mit Maus und Tastatur erreichbar. |

In jeder Kombination eine neue Session anlegen. Die Prozess-Demo über den App-Katalog öffnen, den Chat-Einstieg wiederholen, `DEMO-001` wählen und den Status abfragen. Das Platzieren per Klick, Drag-and-drop und Tastaturdialog prüfen. Nach Esc und beim Schließen eines Tabs auf den Fokus achten. Beim Ändern der Chathöhe die Anzeige von Chatverlauf und Eingabe prüfen. Bei 1440 × 900 auch die Seiten tauschen. Beim Wechsel zu einer zweiten Session den getrennten Chatverlauf und Chat-Kontext prüfen. Browserversion, Seitenbereich und Ergebnis je Kombination erfassen.

Die erste Frontend-Abnahme ist erreicht, wenn Typprüfung, Build und Vitest erfolgreich sind und der manuelle Demo-Ablauf in beiden Zielbrowsern in allen drei Größen funktioniert. Bei einem Fehler in den Mindestmaßen zuerst die gemessene innere App-Fläche, den Zwischenraum und die Zuordnung zur linken oder rechten App prüfen. [Start- und Testbefehle](../../Setup.md#lokale-prüfungen)

## Folgepaket mit einer echten MCP-App

Für den Integrationsnachweis übernimmt eine lokale MCP-Test-App die Instanzauswahl mit denselben Beispieldaten wie die Prozess-Demo. Der Demo-Chat prüft die MCP-Verbindung zum Vue-Host mit einer festen Antwort. Anschließend muss der OpenCode-Chat die MCP-Test-App über das Start-Tool öffnen und die Auswahl im nächsten Chat-Schritt derselben OpenCode-Session verwenden. `F14` und `F15` prüfen die Wege zwischen OpenCode und dem Host. [MCP-Apps-Referenz](../mcp-integration/mcp-apps-referenz.md#einbinden-und-testen) · [Verbindliche OpenCode-Abnahme](../architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode)

### Framework-Wahl für die MCP-Test-App

Die Entscheidung für das Framework der MCP-Test-App ist offen.

- **Skybridge.** Der bisher ausgearbeitete Vorschlag liefert einen lokalen MCP-Server, eine MCP-View mit React und DevTools. In der MCP-View registriert `useRegisterViewTool` das App-Tool und `useModelContext` meldet die Auswahl. [Skybridge-Quickstart](https://docs.skybridge.tech/get-started/quickstart) · [App-Tool](https://github.com/alpic-ai/skybridge/blob/v2.1.2/docs/api-reference/use-register-view-tool.mdx) · [Kontextmeldung](https://github.com/alpic-ai/skybridge/blob/v2.1.2/docs/api-reference/use-model-context.mdx)
- **Offizielles MCP Apps SDK mit Vue.** `basic-server-vue` dient als Vorlage für den MCP-Server und die MCP-View mit Vue. Die MCP-View registriert das App-Tool `select_instance` mit `App.registerTool()` und meldet die Auswahl mit `App.updateModelContext()`. [Vue-Beispiel](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples/basic-server-vue) · [App-API](https://apps.extensions.modelcontextprotocol.io/api/classes/app.App.html#registertool)

Der Vue-Host bindet die MCP-Test-App über MCP und `AppBridge` ein. Der Katalogeintrag verweist auf die MCP-Verbindung, das Start-Tool und die UI-Ressource. Framework-spezifische Hooks und Build-Schritte liegen in der MCP-Test-App. Nach einem Wechsel den Katalogeintrag prüfen und den `DEMO-001`-Browsertest gegen die neue MCP-Test-App ausführen. Für beide Varianten gelten dieselbe `instanceId` in der Meldung für den Chat-Kontext und dasselbe App-Tool `select_instance` im Zusatztest. [Projektglossar](../../UBIQUITOUS_LANGUAGE.md#mcp-apps-und-oberflächen) · [AppBridge](https://apps.extensions.modelcontextprotocol.io/api/classes/app-bridge.AppBridge.html)

### MCP-Test-App in den Vue-Host einbinden

1. Am MCP-Server der MCP-Test-App ein lesendes Start-Tool für die Instanzauswahl registrieren. Das Start-Tool verweist über `_meta.ui.resourceUri` auf eine `ui://`-URI. Die UI-Ressource liefert das gebaute HTML mit dem MIME-Typ `text/html;profile=mcp-app`. Vor der Einbettung MCP-Verbindung, Start-Tool und UI-Ressource mit dem Inspector prüfen und die MCP-View im Referenz-Host öffnen. [Spezifikation zum Ressourcenformat](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#ui-resource-format) · [Referenz-Host](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples/basic-host)
2. Im Vue-Host den MCP-Renderer an der App-Platzierung einhängen. Er liest die UI-Ressource mit `resources/read`, richtet den Sandbox-Proxy auf separater Origin mit Content Security Policy ein und verbindet die MCP-View per `AppBridge`. Der Host meldet `hostCapabilities.updateModelContext`, liefert die Containermaße über `hostContext` und übergibt das Tool-Ergebnis nach der Initialisierung. Der Renderer bindet Aufrufe an die registrierte App-Platzierung, die berechtigte MCP-Verbindung und die freigegebenen Server-Tools. Beim Schließen der App-Platzierung baut er Bridge und Iframe ab. [Sandbox-Proxy](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#sandbox-proxy) · [AppBridge](https://apps.extensions.modelcontextprotocol.io/api/classes/app-bridge.AppBridge.html)
3. Beide Einstiege mit genau einer konfigurierten MCP-Test-App erproben. Für den Nachweis dürfen Sidebar und Chat dasselbe lesende Start-Tool aufrufen. Meldet die MCP-View `DEMO-001` über `ui/update-model-context`, übernimmt der Host die Prozessinstanz-ID in den Chat-Kontext der zugehörigen Session. Die ID muss im nächsten Chat-Schritt sichtbar sein und in der Statusantwort verwendet werden. Mit einer zweiten Session die korrekte Zuordnung prüfen. Je einen Fehler der MCP-Verbindung und einen Ladefehler der MCP-View mit einer verständlichen Meldung prüfen. [Kontextübergabe in der MCP-Apps-Spezifikation](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#requests-view--host) · [MCP-Apps-Referenz, gemeinsamer Machbarkeitsnachweis](../mcp-integration/mcp-apps-referenz.md#verwendung-in-grilling-sessions)

### Automatisierter Browsertest für die Kontextübergabe

Playwright startet den lokalen Vue-Host und den MCP-Server der MCP-Test-App. Der feste Datenbestand enthält `DEMO-001` mit dem Status "In Bearbeitung". Der Test nutzt den Demo-Chat und legt pro Durchlauf eine neue Session an. [Playwright-Webserver](https://playwright.dev/docs/test-webserver) · [OpenChamber-Browsertest](https://github.com/sofianbll/opencode-standards-proof/blob/b7e73c53cd16d453287b436041554051669055df/e2e/scenario.mjs)

1. **Positivtest.** Die MCP-Test-App aus der Sidebar und in einer frischen Session aus dem Chat öffnen. Jeweils prüfen, dass der Host die MCP-View aus der `ui://`-Ressource im Iframe anzeigt. `DEMO-001` in der MCP-View anklicken und auf die Prozessinstanz-ID in der Chat-Kontextzeile warten. Die Frage "Was ist hier der Status?" muss die Antwort "In Bearbeitung" ergeben.
2. **Negativkontrolle.** Den Ablauf in einer weiteren frischen Session wiederholen. Der Host quittiert im Test `ui/update-model-context` und überspringt die Übernahme in den Chat-Kontext. Die Kontrolle ist erfolgreich, wenn die MCP-View lädt, `DEMO-001` sichtbar markiert ist und der Positivtest gezielt an der fehlenden Prozessinstanz-ID in der Chat-Kontextzeile scheitert.

### Server-Tool-Aufrufe aus einer MCP-View zuordnen

Der Host leitet den Server-Tool-Aufruf einer MCP-View über die MCP-Verbindung ihrer App-Platzierung weiter. Vor der Weiterleitung prüft er, ob MCP-Verbindung und Server-Tool für diese App-Platzierung in ihrer Session freigegeben sind. Wenn ein Backend den Aufruf ausführt, prüft es die Zuordnung und Berechtigung vor der Ausführung. Für den Integrationsnachweis genügt ein lesendes Server-Tool an der festen lokalen MCP-Verbindung. [MCP-Apps-Referenz](../mcp-integration/mcp-apps-referenz.md#was-die-mcp-view-über-den-host-tun-kann)

**Prüffall.** Aus der MCP-View in Session A ein lesendes Server-Tool für den Status von `DEMO-001` aufrufen. Die Weiterleitung im Test anhalten, bis Session B sichtbar ist. Prüfen, dass der Host die MCP-Verbindung aus Session A verwendet und das Tool-Ergebnis an die App-Platzierung in A liefert, aus der der Aufruf stammt. Endet die Verbindung zur MCP-View beim Wechsel, liefert der Host einen Fehler für A. Den Aufruf eines gesperrten Server-Tools vor der Weiterleitung ablehnen.

### App-Tool-Aufrufe an die geöffnete MCP-View weiterleiten

1. **App-Tool registrieren.** Die MCP-View der MCP-Test-App registriert `select_instance` mit dem Pflichtfeld `instanceId` vom Typ String. Ein Klick in der Liste und der App-Tool-Aufruf nutzen dieselbe Auswahlfunktion. Sie prüft die Prozessinstanz-ID anhand der Beispieldaten, markiert die Zeile und meldet `structuredContent.instanceId` mit `ui/update-model-context` an den Host. Das App-Tool gibt die ID auch im Tool-Ergebnis zurück. Bei einer unbekannten ID endet der Aufruf mit `isError: true`. [Framework-Wahl für die MCP-Test-App](#framework-wahl-für-die-mcp-test-app)
2. **App-Tools für die Session anbieten.** Sobald `ui/notifications/initialized` eingeht, prüft der Vue-Host `bridge.getAppCapabilities()?.tools`. Meldet die MCP-View diese Fähigkeit, liest der Host ihre App-Tools mit `bridge.listTools({})` und lädt die Liste bei `notifications/tools/list_changed` neu. Er ordnet Name und Eingabeschema jedes freigegebenen App-Tools seiner `sessionId`, `placementId` und der konkreten Bridge zu. `F15` prüft, wie der Adapter diese freigegebenen App-Tools der zugehörigen OpenCode-Session anbietet. [App-Tools im MCP-Apps-Entwurf](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx#app-provided-tools) · [AppBridge.listTools](https://apps.extensions.modelcontextprotocol.io/api/classes/app-bridge.AppBridge.html#listtools) · [MCP-Fakten](../mcp-integration/entscheidungsbaum.md#fakten)
3. **An die zugehörige MCP-View weiterleiten.** Der Adapter ordnet den Aufruf seiner OpenCode-Session und einer Aufruf-ID zu. Der Vue-Host prüft die Freigabe und sendet `bridge.callTool({ name: "select_instance", arguments: { instanceId: "DEMO-001" } })` über die zugehörige Bridge an den Iframe. Der Adapter liefert das Tool-Ergebnis an den wartenden OpenCode-Aufruf zurück. Der Host übernimmt die separat gemeldete Auswahl in den Chat-Kontext der Session, zu der die App-Platzierung gehört. [AppBridge.callTool](https://apps.extensions.modelcontextprotocol.io/api/classes/app-bridge.AppBridge.html#calltool) · [OpenCode-Aufrufwege](../architektur/opencode-integration.md#chat-mcp-view-und-tools-in-derselben-session)
4. **App-Tools beim Schließen entfernen.** Beim Schließen entfernt der Host die App-Tools der App-Platzierung aus seiner Liste. Der Adapter aktualisiert das Tool-Angebot der zugehörigen OpenCode-Session über den in `F15` nachgewiesenen Weg. Ein verspäteter Aufruf endet mit einer verständlichen Fehlermeldung im zugehörigen Chat-Schritt.

### Abnahme der Auswahl von DEMO-001

1. **Aufruf ohne Modell.** In Session A die MCP-Test-App öffnen und warten, bis der Host das App-Tool `select_instance` anbietet. Einen festen Aufruf mit `instanceId: "DEMO-001"` über dieselbe Chat-Steuerung einspeisen, die später Modellaufrufe weiterleitet. Die MCP-View markiert `DEMO-001`, `structuredContent.instanceId` im Tool-Ergebnis enthält `DEMO-001` und die Chat-Kontextzeile zeigt die ID. Auf "Was ist hier der Status?" antwortet der Demo-Chat mit "In Bearbeitung".
2. **Chat-Befehl mit OpenCode.** In Chrome und Edge die MCP-Test-App in einer OpenCode-Session über das Start-Tool öffnen. Die Instanzauswahl ist zunächst leer. Im Chat „Wähle DEMO-001 in der Prozessansicht aus“ eingeben. Die erwarteten Ergebnisse für Markierung, Chat-Kontext und Statusantwort entsprechen Schritt 1. Zusätzlich prüfen, dass OpenCode das Ergebnis des App-Tools erhält und im nächsten Chat-Schritt derselben OpenCode-Session den aktuellen Chat-Kontext verwendet. [Verbindliche OpenCode-Abnahme](../architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode)
3. **Zwei Sessions und geschlossene App-Platzierung.** Nach der Auswahl in Session A dieselbe MCP-Test-App in Session B öffnen. Chat-Kontext und Instanzauswahl in B sind anfangs leer. Zurück in Session A die App-Platzierung schließen und prüfen, dass der Host ihr App-Tool aus dem Angebot für A entfernt. Bei aktiver Session B den zuvor erfassten Aufruf für A erneut einspeisen. Erwartet sind eine Fehlermeldung für den Chat-Schritt in A und eine leere Instanzauswahl in B.

### Offene Prüfaufgabe zur Steuerung von Camunda Cockpit

**F13.** Kann der Agent über ein App-Tool in Camunda Cockpit eine konkrete Prozessinstanz auswählen? `DEMO-001` prüft den Aufruf im Vue-Host und die Reaktion der MCP-View unserer MCP-Test-App. Die Steuerbarkeit von Camunda Cockpit ist offen. [MCP-Entscheidungsbaum](../mcp-integration/entscheidungsbaum.md#fakten)

1. In der Camunda-Entwicklungsumgebung prüfen, ob das eingebettete Camunda Cockpit eine unterstützte Schnittstelle zur Instanzauswahl anbietet und ob die Keycloak-Anmeldung und der Zugriff auf eine Prozessinstanz in dieser Einbettung funktionieren.
2. Sobald eine Schnittstelle verfügbar ist, in derselben Session das App-Tool der MCP-View mit der Prozessinstanz-ID aus der Camunda-Entwicklungsumgebung aufrufen. Prüfen, ob Camunda Cockpit genau diese Prozessinstanz sichtbar auswählt, und das Tool-Ergebnis im Host erfassen. Der Prüfumfang ist die Auswahl einer vorhandenen Prozessinstanz.
3. Einbettungsart, Schnittstelle, Prüfumgebung und beobachtetes Ergebnis festhalten. Falls der Aufruf scheitert, den Punkt benennen, an dem der Nachweis aussteht. `F4` überprüft, wie die Auswahl aus Camunda Cockpit in den Chat-Kontext gelangt. [Camunda Cockpit und vorhandene Web-Oberflächen](../mcp-integration/mcp-apps-referenz.md#camunda-cockpit-und-vorhandene-web-oberflächen)

## Entscheidungen und Aufgaben für den weiteren Ausbau

| Punkt | Wann er für die Umsetzung gebraucht wird |
|---|---|
| Browser-Persistenz gemäß Architektur D8 und D9 | Zusammenstellungen, Sessions und OpenCode-Zuordnungen in IndexedDB speichern. Den Umfang der Lesekopie des Chatverlaufs unter D9 klären. [Architekturentscheidungen](../architektur/entscheidungsbaum.md#entscheidungsbaum) |
| Textergebnis bei einem Ladefehler der MCP-View | In der OpenCode-Abnahme zeigt der Chat bei einem Ladefehler eine Meldung und das fachliche Textergebnis des Server-Tools, sofern es vorliegt. |
| Navigation und Neuladen einer MCP-View | Nach dem ersten Integrationsnachweis prüfen, wie der Host bei Iframe-Navigation und Neuladen die alte Bridge deaktiviert und laufende Aufrufe beendet. |
| MCP D11 und D13 | Vor dem Ausbau auf mehrere reale Apps klären, wann ein Start-Tool läuft und wie der Host einer Chat-Anfrage eine App zuordnet. [MCP-Entscheidungen](../mcp-integration/entscheidungsbaum.md#entscheidungsbaum) |
| MCP D9 und D10, Nachweise F3 bis F5 | In der Camunda-Entwicklungsumgebung die Einbettung von Camunda Cockpit, den Keycloak-Login und die Übergabe der Prozessinstanz-ID in den Chat-Kontext prüfen. Beim MCP-Server für Logs prüfen, welches Server-Tool oder welche Ressource Logs nach Prozessinstanz-ID liefert und welche Berechtigungen nötig sind. [MCP-Fakten](../mcp-integration/entscheidungsbaum.md#fakten) · [Einbettung von Camunda Cockpit](../mcp-integration/mcp-apps-referenz.md#camunda-cockpit-und-vorhandene-web-oberflächen) |
| MCP D12 | Den Creator planen, sobald entschieden ist, ob er vorhandene MCP-Apps katalogisiert oder zusätzlich Grundgerüste für MCP-Apps erzeugt. [MCP-Entscheidungen](../mcp-integration/entscheidungsbaum.md#entscheidungsbaum) |
