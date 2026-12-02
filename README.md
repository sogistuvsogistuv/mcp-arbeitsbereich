# MCP-Arbeitsbereich mit Vue

Planungsstand vom 2. Dezember 2026. Das Repository enthält die Produktplanung für einen Vue-Arbeitsbereich, der die Agenten- und Tool-Funktionen von OpenCode mit MCP-Apps in derselben Session verbindet. Der Plan prüft die Anbindung an OpenCode früh und führt über die MCP-Test-App zur Camunda-Anbindung.

## Dokumente

| Dokument | Einstieg für | Bezug zum ursprünglichen Entscheidungsbaum |
|---|---|---|
| [Setup.md](Setup.md) | Entwicklungsumgebung, MCP-SDKs, Skills und Testserver | Vorbereitung der Umsetzung |
| [Projektglossar](UBIQUITOUS_LANGUAGE.md) | Gemeinsame Begriffe für Arbeitsbereich, Sessions und MCP-Apps | Referenz für die Projektdokumentation |
| [Frontend-Entscheidungsbaum](docs/frontend/entscheidungsbaum.md) | Arbeitsfläche, Chat, App-Platzierung und Bedienung | Sichtbarer Teil von D1, D12, D13, D24 |
| [Frontend-Umsetzungsplan](docs/frontend/umsetzungsplan.md) | Vue-Grundgerüst, Modulgrenzen, Arbeitspakete und Abnahme | Umsetzung der Frontend-Entscheidungen |
| [Design-Prompt](docs/frontend/prompts/layout-design.md) | Zwei bis vier vergleichbare Entwürfe für die App-Anordnung | Ergänzung zur Frontend-Planung |
| [Architektur-Entscheidungsbaum](docs/architektur/entscheidungsbaum.md) | Zusammenstellungen, Sessions, Speicherung und Zuschnitt von Frontend und Backend | D2–D5, D8, D14–D16 |
| [OpenCode-Integration](docs/architektur/opencode-integration.md) | Session-Zuordnung, MCP-Aufrufe, Stand von OpenCode #10884 und verbindliche Abnahme | Ergänzt die Session- und MCP-Anforderungen |
| [MCP-Entscheidungsbaum](docs/mcp-integration/entscheidungsbaum.md) | Server, App-Host, Kontextübergabe, Creator und Camunda-Anbindung | D6, D7, D9–D11, D17–D23 |

Die ursprünglichen Kennungen in der rechten Spalte beziehen sich auf Commit `d0df8cc`. Die Kennungen in den einzelnen Entscheidungsbäumen gelten jeweils für das betreffende Dokument. Jeder Baum beginnt mit den Fragen, die in seiner nächsten Gesprächsrunde anstehen.

## Nächste Schritte

1. Mit dem Vue-Grundgerüst beginnen. Variante A und die Bedien- und Testfragen für den ersten Prototyp sind beschlossen. [Frontend-Umsetzungsplan](docs/frontend/umsetzungsplan.md#1-vue-grundgerüst)
2. Früh gegen eine veröffentlichte OpenCode-V2-Version prüfen, wie der Arbeitsbereich eine OpenCode-Session anlegt, im richtigen Arbeitsverzeichnis nutzt und nach einem Neustart fortsetzt. [OpenCode-Abnahme](docs/architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode)
3. Den Ablauf mit der Prozess-Demo im Browser prüfen. Danach den Chat, die Instanzauswahl und den App-Tool-Aufruf in derselben OpenCode-Session mit der MCP-Test-App nachweisen. [Frontend-Umsetzungsplan](docs/frontend/umsetzungsplan.md#folgepaket-mit-einer-echten-mcp-app) · [MCP-Integration](docs/mcp-integration/entscheidungsbaum.md#aktuelle-frontier)

Für die erste Layoutprobe genügen fiktive Prozessdaten. Parallel lassen sich die Einbettung von Camunda Cockpit, die Anmeldung mit Keycloak und die MCP-Verbindung für Logs prüfen. Sobald die Anbindung steht, kann derselbe Ablauf mit einer echten Prozessinstanz durchgespielt werden.

## Ziel und erster Anwendungsfall

Der Arbeitsbereich ist eine Vue-Anwendung, in der sich ein über OpenCode geführter Chat, Apps und MCP-Verbindungen für eine konkrete Aufgabe kombinieren lassen. Eine Zusammenstellung lässt sich benennen, speichern und für mehrere unabhängige Sessions verwenden.

Im Beispiel **Camunda-Analyse** kann die Anfrage im Chat die passende App zur Instanzauswahl öffnen. Nach der Auswahl beantwortet der Chat eine Frage wie „Was ist hier der Status?“ anhand der Prozessinstanz und kann zugehörige Logs abrufen. Der Ablauf verbindet die Anfrage, die Interaktion mit der App und die Analyse innerhalb derselben Session. [Frontend](docs/frontend/entscheidungsbaum.md#entscheidungsbaum) · [MCP-Integration](docs/mcp-integration/entscheidungsbaum.md#entscheidungsbaum)

## Arbeitsfläche und App-Katalog

Variante A ist die Grundlage für die Arbeitsfläche. Sie zeigt App-Platzierungen in Tabs oder im Split und den Chat am unteren Rand. [Frontend-Entscheidungsbaum](docs/frontend/entscheidungsbaum.md#entscheidungsbaum)

Ein **Creator** soll den App-Katalog erweitern. Eine MCP-App könnte zum Beispiel eine vorhandene Oberfläche zum Starten von Camunda-Prozessinstanzen einbinden. Der Arbeitsbereich würde damit auch den Schritt vor der Analyse abdecken. [Offene Fragen zur MCP-Integration](docs/mcp-integration/entscheidungsbaum.md#aktuelle-frontier)

## Zusammenstellungen und Sessions

| Begriff | Bedeutung |
|---|---|
| **Zusammenstellung** | Vorlage für einen wiederverwendbaren Arbeitsbereich. |
| **Session** | Eine Kopie der Zusammenstellung mit eigener Arbeitsfläche und Zuordnung zur OpenCode-Session, sobald der KI-Chat genutzt wird. |
| **OpenCode-Session** | Das von OpenCode geführte Gespräch mit seinen Agenten- und Tool-Aufrufen im zugeordneten Arbeitsverzeichnis. |
| **Katalogeintrag** | Ein Eintrag für eine bekannte App mit stabiler `appId`. |
| **App-Platzierung** | Ein konkretes Vorkommen einer App in einer Session. Variante A zeigt sie als Tab oder auf einer Seite des Splits. |
| **MCP-Verbindung** | Eine zentral gepflegte Serverkonfiguration, die mehreren Zusammenstellungen zur Verfügung stehen kann. |

Zusammenstellungen geben wiederkehrenden Aufgaben einen gemeinsamen Ausgangspunkt. Einzelne Prozessanalysen laufen in eigenen Sessions. Die erste nutzbare Version muss beim Wiederöffnen derselben Session die Arbeitsfläche und den Chatverlauf aus derselben OpenCode-Session laden. Der Arbeitsbereich speichert dazu die Zuordnung mit der eigenen Session. OpenCode führt den maßgeblichen Chatverlauf. [Architektur](docs/architektur/entscheidungsbaum.md#entscheidungsbaum) · [Session-Zuordnung im Detail](docs/architektur/opencode-integration.md#wie-session-und-opencode-session-zusammenhängen)

## MCP-Server, MCP-Apps und Chat-Kontext

Eine **MCP-Verbindung** kann den Zugriff auf einen MCP-Server für Logs ermöglichen. Der MCP-Server kann eine Suche als Server-Tool oder die Daten als MCP-Ressource anbieten. Welche Möglichkeit der vorgesehene MCP-Server bietet, prüfen wir anhand seiner Schnittstelle. Für eine **MCP-App** zeigt der Host zusätzlich eine interaktive MCP-View im App-Bereich.

Im MCP-Apps-Protokoll verweist das Start-Tool über `_meta.ui.resourceUri` auf eine UI-Ressource wie `ui://weather/forecast`. Der Katalogeintrag hat eine stabile `appId` und ordnet ihr die MCP-Verbindung und die Ressourcen-URI zu. Damit kann der Host die App-Platzierungen einer Session wiederherstellen.

Die Regeln zur Serverkonfiguration, Kontextübergabe und Camunda-Einbettung stehen im [MCP-Entscheidungsbaum](docs/mcp-integration/entscheidungsbaum.md#entscheidungsbaum).

## Begriffe im Arbeitsbereich

Das [Projektglossar](UBIQUITOUS_LANGUAGE.md) definiert die Begriffe des Arbeitsbereichs und ordnet Bezeichnungen aus Claude und der MCP-Dokumentation zu.

## Reihenfolge für den Prototyp

1. **Startbare Vue-Anwendung.** Als erster sichtbarer Stand genügt „Hello World“. Start, Build und TypeScript-Prüfung sollen funktionieren.
2. **Arbeitsfläche.** Die App-Anordnung und den unten sichtbaren Chat aus Variante A im Vue-Prototyp erproben.
3. **Sessions und früher OpenCode-Nachweis.** Eine Session anlegen und ihre Arbeitsfläche anzeigen. Parallel das Erstellen, Ansprechen und Wiederöffnen einer OpenCode-Session mit einer festgehaltenen Version prüfen. Beim weiteren Ausbau Zusammenstellungen wiederverwenden, bestehende Sessions öffnen und umbenennen. [OpenCode im Frontend-Plan](docs/frontend/umsetzungsplan.md#opencode-früh-anbinden)
4. **Sidebar und Prozess-Demo.** Eine einfache Vue-Demo aus der Sidebar in der Arbeitsfläche platzieren. Die App zeigt diese Beispieldaten:

   | Feld | Beispiel |
   |---|---|
   | Prozess | Bestellung prüfen |
   | Instanz-ID | `DEMO-001` |
   | Status | In Bearbeitung |

   Die Demo verwendet feste Daten. Mit ihr lassen sich Platzierung, Mindestgröße und der Wechsel zwischen Apps erproben.

5. **MCP-Test-App.** Eine lokale MCP-Test-App mit einem lesenden Start-Tool und einer MCP-View zur Instanzauswahl erstellen. Die MCP-View zeigt die Beispieldaten aus Schritt 4. Die MCP-Test-App aus der Sidebar und per Chatnachricht öffnen. Zur Wahl stehen Skybridge mit React und das offizielle MCP Apps SDK mit Vue. [Framework-Wahl im Frontend-Umsetzungsplan](docs/frontend/umsetzungsplan.md#framework-wahl-für-die-mcp-test-app)

   Der Vue-Host lädt die MCP-View in einem isolierten Iframe und bindet sie über `AppBridge` an. Bei der Initialisierung meldet er `hostCapabilities.updateModelContext`. Die MCP-View übergibt die gewählte Prozessinstanz-ID mit `ui/update-model-context`. Der Host übernimmt sie in den Chat-Kontext der Session, zu der die App-Platzierung gehört. [Frontend-Umsetzungsplan](docs/frontend/umsetzungsplan.md#folgepaket-mit-einer-echten-mcp-app)

   **Verbindlicher Nachweis mit OpenCode.** Der Agent führt das Start-Tool aus. Der Host öffnet die MCP-Test-App in der zugehörigen Session und `DEMO-001` erreicht den nächsten Chat-Schritt derselben OpenCode-Session. Für die Gegenrichtung ruft der Agent das App-Tool `select_instance` der geöffneten MCP-View auf und erhält das Tool-Ergebnis. Wie die veröffentlichte OpenCode-Version die App-Aufrufe und das Angebot der App-Tools unterstützt, prüfen `F14` und `F15`. [App-Tool-Aufrufe im Frontend-Plan](docs/frontend/umsetzungsplan.md#app-tool-aufrufe-an-die-geöffnete-mcp-view-weiterleiten) · [OpenCode-Abnahme](docs/architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode)

6. **Camunda Cockpit.** In der Entwicklungsumgebung prüfen, wie Einbettung, Keycloak-Login und Übergabe der Auswahl funktionieren. Die Steuerung von Camunda Cockpit über ein App-Tool ist als `F13` offen. Anschließend im Chat über eine MCP-Verbindung Logs zu der gewählten Prozessinstanz abrufen. [Prüfaufgabe zu Camunda Cockpit](docs/frontend/umsetzungsplan.md#offene-prüfaufgabe-zur-steuerung-von-camunda-cockpit)

Die App zum Starten von Prozessen und der Creator bauen auf diesem Ablauf auf. Ihr Umfang wird mit den offenen Fragen präzisiert.

## Technologie und Architektur als Vorschlag

| Bereich | Vorschlag |
|---|---|
| Frontend | Vue 3, TypeScript und Vite über `create-vue`. Vue Router für direkt aufrufbare Sessions. Pinia für den Zustand, den Sidebar, App-Bereich und Chat innerhalb einer Session teilen. |
| Build | Vite für Entwicklung und Build. `cross-env` für npm-Skripte, die unter Windows und Unix Umgebungsvariablen setzen müssen. `vite-plugin-singlefile` für einen separaten HTML-Build einer MCP-App oder Offline-Demo prüfen. |
| Layout | Variante A liefert die Anordnung für App-Bereich, Tabs und Chat. Die Vue-Anwendung prüft die verfügbaren Maße für den Split und verwaltet den App-Fokus in der aktiven Session. |
| Chat-Oberfläche | `UChatPrompt` und `UChatMessages` aus Nuxt UI sind Kandidaten für Eingabe und Verlauf in einer Vite-Anwendung. `@ai-sdk/vue` kommt für die Darstellung infrage, wenn es mit dem OpenCode-Nachrichtenfluss zusammenarbeitet. |
| OpenCode und Backend | OpenCode führt den Chat und Agenten-Tools im Arbeitsverzeichnis der OpenCode-Session aus. Ein kleiner serverseitiger Adapter ordnet Requests und Ereignisse der Session zu und vermittelt berechtigte MCP-Aufrufe. Fastify ist ein Kandidat für dieses Backend. Zugangsdaten bleiben serverseitig. [OpenCode-Integration](docs/architektur/opencode-integration.md) |
| MCP-Apps-Host | Die Vue-Anwendung kapselt das Laden und Rendern einer MCP-View und die Verarbeitung der App-Nachrichten. Das offizielle `AppBridge` und der Beispiel-Host dienen als Referenz für Kommunikation und isolierte Einbettung. |
| Speicherung | Die lokale Demo hält ihren Zustand im Arbeitsspeicher. Die Einzelplatzversion speichert Zusammenstellungen, Sessions und OpenCode-Zuordnungen in IndexedDB. Für den von OpenCode geführten Chatverlauf ist dort eine Lesekopie vorgesehen. [Architekturentscheidungen D7 bis D9](docs/architektur/entscheidungsbaum.md#entscheidungsbaum) |

Die Trennung zwischen Layout und App-Renderer erlaubt, dieselbe Arbeitsfläche erst mit der Prozess-Demo und später mit einer MCP-View zu erproben. Der Adapter übergibt den Chat-Kontext beim Absenden an die zugeordnete OpenCode-Session. Die Abnahme prüft, dass OpenCode beim Chat nur die für diese Session freigegebenen MCP-Verbindungen anbietet und verwendet. [OpenCode und MCP-Apps](docs/architektur/opencode-integration.md#chat-mcp-view-und-tools-in-derselben-session)

## Teststrategie als Vorschlag

| Ebene | Konkreter Prüfablauf |
|---|---|
| Start, Build und Typen | Das Vue-Grundgerüst startet. Der Produktionsbuild und die TypeScript-Prüfung laufen erfolgreich. |
| Vitest | Die beiden Split-Reihenfolgen, die Mindestbreite und Mindesthöhe sowie den Wechsel zu Tabs prüfen. Zwei Sessions anlegen und prüfen, dass Änderungen nur die jeweilige Session betreffen. |
| Vue Test Utils | Komponenteninteraktionen wie „Session umbenennen“, Platzierung über „Ziel …“ und die Anzeige des Chat-Kontexts prüfen. |
| Manuelle Browserabnahme | Den Demo-Ablauf in Chrome und Edge bei 1440 × 900, 1024 × 768 und 390 × 844 CSS-Pixeln mit Maus und Tastatur prüfen. [Prüfablauf](docs/frontend/umsetzungsplan.md#tests-und-manuelle-browserabnahme) |
| MCP-Integration mit Demo-Chat | In der MCP-Test-App `DEMO-001` auswählen. Die ID erscheint im Chat-Kontext derselben Session und wird in der nächsten festen Statusantwort verwendet. In einer zweiten Session den getrennten Chat-Kontext prüfen. |
| OpenCode-Session | Chat im zugeordneten Arbeitsverzeichnis führen, die Arbeitsfläche neu laden und OpenCode neu starten. Der Verlauf wird über dieselbe OpenCode-Session-ID geladen. Zwei Sessions und ein Verbindungsfehler werden getrennt geprüft. [OpenCode-Abnahme](docs/architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode) |
| Server-Tool-Aufruf aus einer MCP-View | Beim Sessionwechsel die MCP-Verbindung und die Berechtigung der App-Platzierung prüfen, aus der der Aufruf stammt. [Prüffall](docs/frontend/umsetzungsplan.md#server-tool-aufrufe-aus-einer-mcp-view-zuordnen) |
| MCP-Apps mit OpenCode | OpenCode startet die MCP-Test-App. Die Auswahl von `DEMO-001` erreicht den nächsten Modellaufruf derselben OpenCode-Session. Bei einem App-Tool-Aufruf aus OpenCode markiert die MCP-View dieselbe Prozessinstanz. Beim Schließen widerruft der Host die App-Tools dieser App-Platzierung. [OpenCode-Abnahme](docs/architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode) |
| Camunda-Entwicklungsumgebung | Die tatsächliche Einbettung, die Anmeldung mit Keycloak und die Übergabe der Auswahl separat verifizieren. |

## Quellen aus der bisherigen Recherche

Die technische Machbarkeit von MCP-Apps ist Grundlage für die Grilling-Sessions. [MCP-Apps-Referenz](docs/mcp-integration/mcp-apps-referenz.md)

- Vue-Grundgerüst und Testempfehlungen. [Vue Quick Start](https://vuejs.org/guide/quick-start.html) · [Vue Testing](https://vuejs.org/guide/scaling-up/testing.html)
- Build und plattformübergreifende npm-Skripte. [Vite](https://vite.dev/guide/build) · [cross-env](https://github.com/kentcdodds/cross-env/blob/main/README.md) · [vite-plugin-singlefile](https://github.com/richardtallent/vite-plugin-singlefile)
- Bedienung ohne Ziehen. [W3C zur Alternative für Ziehbewegungen](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)
- Chat-Oberfläche und Chat-Zustand. [Nuxt UI für Vue](https://ui.nuxt.com/docs/getting-started/installation/vue) · [Nuxt UI Chat-Beispiel](https://ui.nuxt.com/templates/chat) · [AI SDK für Vue mit Nuxt-Beispiel](https://ai-sdk.dev/docs/getting-started/nuxt)
- MCP-UI-Ressourcen, Host und Datenquellen. [MCP Apps Overview](https://apps.extensions.modelcontextprotocol.io/api/documents/overview.html) · [AppBridge](https://apps.extensions.modelcontextprotocol.io/api/classes/app-bridge.AppBridge.html) · [Referenz-Host](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples/basic-host) · [MCP-Ressourcen](https://ts.sdk.modelcontextprotocol.io/v2/servers/resources)
- Backend und Anmeldung. [Fastify mit TypeScript](https://fastify.dev/docs/latest/Reference/TypeScript/) · [Keycloak JavaScript Adapter](https://www.keycloak.org/securing-apps/javascript-adapter) · [Einbettung mit CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)
- Vergleich mit Claude. [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
