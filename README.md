# MCP-Arbeitsbereich mit Vue

Planungsstand vom 1. Dezember 2026. Das Repository enthält die Produktplanung für einen Vue-Arbeitsbereich mit KI-Chat und MCP-Apps. Die Umsetzung beginnt mit einer startbaren Vue-Oberfläche und führt über eine Demo zur Camunda-Anbindung.

## Dokumente

| Dokument | Einstieg für | Bezug zum ursprünglichen Entscheidungsbaum |
|---|---|---|
| [Frontend-Entscheidungsbaum](docs/frontend/entscheidungsbaum.md) | Arbeitsfläche, Chat, App-Platzierung und Bedienung | Sichtbarer Teil von D1, D12, D13, D24 |
| [Design-Prompt](docs/frontend/prompts/layout-design.md) | Zwei bis vier vergleichbare Entwürfe für die App-Anordnung | Ergänzung zur Frontend-Planung |
| [Architektur-Entscheidungsbaum](docs/architektur/entscheidungsbaum.md) | Zusammenstellungen, Sessions, Speicherung und Zuschnitt von Frontend und Backend | D2–D5, D8, D14–D16 |
| [MCP-Entscheidungsbaum](docs/mcp-integration/entscheidungsbaum.md) | Server, App-Host, Kontextübergabe, Creator und Camunda-Anbindung | D6, D7, D9–D11, D17–D23 |

Die ursprünglichen Kennungen in der rechten Spalte beziehen sich auf Commit `d0df8cc`. Die Kennungen in den einzelnen Entscheidungsbäumen gelten jeweils für das betreffende Dokument. Jeder Baum beginnt mit den Fragen, die in seiner nächsten Gesprächsrunde anstehen.

## Nächste Planungsrunde

1. Mit dem Design-Prompt Varianten für denselben Camunda-Ablauf erzeugen. Das Ergebnis der Runde ist eine begründete Layoutwahl für den Prototyp samt einer klaren Regel dafür, was beim Öffnen einer weiteren App passieren soll. [Design-Prompt](docs/frontend/prompts/layout-design.md)
2. Die gewählte Variante und ihre Grenzen bei den offenen Layoutfragen festhalten. Aus dem Entwurf ein Beispiel ableiten, das sich mit der Prozess-Demo im Browser nachstellen lässt. [Frontend-Entscheidungsbaum](docs/frontend/entscheidungsbaum.md#aktuelle-frontier)
3. Die Folgen für andere Bereiche anhand des Entwurfs prüfen. Wenn ein Wechsel zwischen Apps Zustand erhalten soll, gehört der Speicherbedarf zur Architektur. Wenn der Chat eine App öffnet, gehören App-Zuordnung und Verfügbarkeit zur MCP-Integration. [Architektur](docs/architektur/entscheidungsbaum.md#aktuelle-frontier) · [MCP-Integration](docs/mcp-integration/entscheidungsbaum.md#aktuelle-frontier)

Der Layoutvergleich kann mit fiktiven Prozessdaten beginnen. Parallel lassen sich die Einbettung von Camunda Cockpit, die Anmeldung mit Keycloak und der Zugriff auf den Log-Server prüfen. Sobald die Anbindung steht, kann derselbe Ablauf mit einer echten Prozessinstanz durchgespielt werden.

## Ziel und erster Anwendungsfall

Der Arbeitsbereich ist eine Vue-Anwendung, in der sich ein KI-Chat, sichtbare Apps und MCP-Datenquellen für eine konkrete Aufgabe kombinieren lassen. Eine solche Zusammenstellung kann gespeichert, benannt und für mehrere unabhängige Chat-Sessions wiederverwendet werden.

Im Beispiel **Camunda-Analyse** kann die Anfrage im Chat die passende App zur Instanzauswahl öffnen. Nach der Auswahl beantwortet der Chat eine Frage wie „Was ist hier der Status?“ anhand der Prozessinstanz und kann zugehörige Logs abrufen. Der Ablauf verbindet die Anfrage, die Interaktion mit der App und die Analyse innerhalb derselben Session. [Frontend](docs/frontend/entscheidungsbaum.md#entscheidungsbaum) · [MCP-Integration](docs/mcp-integration/entscheidungsbaum.md#entscheidungsbaum)

## Arbeitsfläche und App-Katalog

Der unten sichtbare Chat ist eine Vorgabe für alle Entwürfe. Das 3×2-Raster ist die Vergleichsbasis für die offene Layoutfrage. [Vorschlag für den ersten Layoutentwurf](docs/frontend/entscheidungsbaum.md#vorschlag-für-den-ersten-layoutentwurf)

Ein **Creator** soll den App-Katalog erweitern. Eine MCP-App könnte zum Beispiel eine vorhandene Oberfläche zum Starten von Camunda-Prozessinstanzen einbinden. Der Arbeitsbereich würde damit auch den Schritt vor der Analyse abdecken. [Offene Fragen zur MCP-Integration](docs/mcp-integration/entscheidungsbaum.md#aktuelle-frontier)

## Zusammenstellungen und Sessions

| Begriff | Bedeutung |
|---|---|
| **Zusammenstellung** | Vorlage für einen wiederverwendbaren Arbeitsbereich. |
| **Session** | Ein Arbeitsstand mit eigenem Chatverlauf. |
| **App im Katalog** | Eine bekannte Anwendung. Der vorgeschlagene Entwurf gibt ihr eine stabile App-ID. |
| **Platzierung** | Ein konkretes Vorkommen einer App im Raster. Vorgeschlagen sind eine eigene Platzierungs-ID sowie Spalte, Zeile, Breite und Höhe. |
| **MCP-Verbindung** | Eine zentral gepflegte Serverkonfiguration, die mehreren Zusammenstellungen zur Verfügung stehen kann. |

Zusammenstellungen geben wiederkehrenden Aufgaben einen gemeinsamen Ausgangspunkt. Einzelne Prozessanalysen behalten dabei ihren Arbeitsstand. Regeln zum Anlegen, Ändern und Speichern stehen bei der [Architektur](docs/architektur/entscheidungsbaum.md#entscheidungsbaum).

## MCP-Server, MCP-Apps und Chat-Kontext

Eine **MCP-Verbindung** kann Funktionen und Daten liefern, ohne ein Feld im Raster zu belegen. Ein Log-Server könnte beispielsweise eine Suchfunktion als Tool oder Daten als MCP-Ressource anbieten. Welche dieser Möglichkeiten er tatsächlich bereitstellt, wird anhand seiner Schnittstelle geprüft. Eine **MCP-App** kann zusätzlich eine interaktive Oberfläche bereitstellen.

Im MCP-Apps-Protokoll verweist die Tool-Metadatenangabe `_meta.ui.resourceUri` auf eine UI-Ressource wie `ui://weather/forecast`. Für den eigenen Katalog sind davon getrennt eine stabile App-ID und eine Zuordnung zu Server und Ressourcen-URI sinnvoll. Damit kann eine Session ihre Platzierungen zuverlässig wiederherstellen.

Die Regeln zur Serverkonfiguration, Kontextübergabe und Camunda-Einbettung stehen im [MCP-Entscheidungsbaum](docs/mcp-integration/entscheidungsbaum.md#entscheidungsbaum).

## Begriffe bei Claude und MCP

| Begriff hier | Begriff bei Claude bzw. MCP | Überschneidung |
|---|---|---|
| Zusammenstellung | Claude **Project** | Beide geben Gesprächen einen benannten Arbeitskontext. Die frei platzierbaren Apps und das Layout gehören zum Entwurf dieses Projekts. |
| Session | Claude **Chat** bzw. **Conversation** | Ein eigenständiges Gespräch. Hier gehört zusätzlich eine eigene Kopie der Zusammenstellung zur Session. |
| MCP-Verbindung | Claude **Connector** | Eine Anbindung stellt Daten und Funktionen bereit. **Connector** ist der Produktbegriff bei Claude, **MCP-Server** der technische Begriff für einen Server, der MCP spricht. |
| Sichtbare MCP-App | **MCP App**, technisch **View** | Die View ist die interaktive Oberfläche, die der Host rendert. |
| Kleines interaktives Werkzeug | Claude **Artifact** | Interaktive Artifacts können wie kleine Werkzeuge aussehen. Der Artefaktbegriff deckt bei Claude auch Dokumente und weitere erzeugte Inhalte ab. |
| Gesamte Vue-Anwendung | **Host** | Bindet die Views ein und vermittelt ihre Kommunikation. |
| Feld im Raster | **Kachel** oder **Bereich** | Begriffe für diese Oberfläche. Im bisherigen Vergleich wurde kein direkt entsprechender Claude-Begriff gefunden. |

## Reihenfolge für den Prototyp

1. **Startbare Vue-Anwendung.** Als erster sichtbarer Stand genügt „Hello World“. Start, Build und TypeScript-Prüfung sollen funktionieren.
2. **Arbeitsfläche.** Den unten sichtbaren Chat und die App-Anordnung anhand der Layoutentwürfe erproben. Das 3×2-Raster mit mehrspaltigen Bereichen dient als Vergleichsbasis.
3. **Sessions.** Eine Session anlegen und ihre Arbeitsfläche anzeigen. Beim weiteren Ausbau Zusammenstellungen wiederverwenden, bestehende Sessions öffnen und umbenennen.
4. **Sidebar und Prozess-Demo.** Eine einfache Vue-Demo aus der Sidebar in der Arbeitsfläche platzieren. Die App zeigt diese Beispieldaten:

   | Feld | Beispiel |
   |---|---|
   | Prozess | Bestellung prüfen |
   | Instanz-ID | `DEMO-001` |
   | Status | In Bearbeitung |

   Die Demo verwendet feste Daten. Mit ihr lassen sich Platzierung, Mindestgröße und der Wechsel zwischen Apps erproben.

5. **Erste MCP-App.** Eine einfache MCP-App aus der Sidebar öffnen und im Host laden. Danach denselben Einstieg aus einer Chatnachricht mit einer Demo-App erproben. Die Kommunikation zwischen Host, Chat und Apps von Anfang an mitdenken.
6. **Camunda Cockpit.** In der Entwicklungsumgebung prüfen, wie Einbettung, Keycloak-Login und Übergabe der Auswahl funktionieren. Anschließend den Chat mit einem geeigneten Log-Server verbinden.

Die App zum Starten von Prozessen und der Creator bauen auf diesem Ablauf auf. Ihr Umfang wird mit den offenen Fragen präzisiert.

## Technologie und Architektur als Vorschlag

| Bereich | Vorschlag |
|---|---|
| Frontend | Vue 3, TypeScript und Vite über `create-vue`. Vue Router für direkt aufrufbare Sessions. Pinia für gemeinsam verwendeten Zustand, sobald etwa Sidebar, Raster und Chat dieselbe Session verwenden. |
| Build | Vite für Entwicklung und Build. `cross-env` für npm-Skripte, die unter Windows und Unix Umgebungsvariablen setzen müssen. `vite-plugin-singlefile` für einen separaten HTML-Build einer MCP-App oder Offline-Demo prüfen. |
| Layout | CSS Grid ist ein Kandidat für die 3×2-Variante. Für freie Größenänderung und Verschieben kommt GridStack infrage. Position, Größe und Fokus lassen sich als Session-Zustand modellieren, sobald die Anordnung feststeht. |
| Chat-Oberfläche | `UChatPrompt` und `UChatMessages` aus Nuxt UI sind Kandidaten für Eingabe und Verlauf in einer Vite-Anwendung. `@ai-sdk/vue` kann Zustand, Nachrichtenübertragung und gestreamte Antworten handhaben. |
| Backend | Sobald echter Chat oder MCP angebunden wird, kann ein kleines TypeScript-Backend Modellaufrufe und MCP-Verbindungen übernehmen. Fastify ist dafür ein Kandidat. Zugangsdaten werden serverseitig verwaltet. |
| MCP-Apps-Host | Die Vue-Anwendung kapselt das Laden und Rendern einer MCP-View und die Verarbeitung der App-Nachrichten. Das offizielle `AppBridge` und der Beispiel-Host dienen als Referenz für Kommunikation und isolierte Einbettung. |
| Speicherung | Der erste visuelle Prototyp kann Zustand im Speicher halten. Sobald die Daten nach einem Neuladen verfügbar sein sollen, kann eine kleine Schnittstelle die Browser-Speicherung anbinden. Dauerhafte Speicherart und Einsatz als Einzelplatz- oder Teamwerkzeug sind noch offen. |

Die Trennung zwischen Layout und App-Renderer erlaubt, dieselbe Arbeitsfläche erst mit einer Vue-Demo und später mit einer MCP-View zu erproben. Beim Chat führt der Host die aktive Session und ihren Kontext zusammen. Das Backend kann den Modellaufruf mit genau den MCP-Verbindungen ausführen, die der Session zugeordnet sind. [`mcp-builder` und `mcp-apps`](docs/mcp-integration/entscheidungsbaum.md#entwicklungswerkzeuge)

## Teststrategie als Vorschlag

| Ebene | Konkreter Prüfablauf |
|---|---|
| Start, Build und Typen | Das Vue-Grundgerüst startet. Der Produktionsbuild und die TypeScript-Prüfung laufen erfolgreich. |
| Vitest | Mit derselben Vorlage zwei Sessions erzeugen. Eine Session ändern und prüfen, dass Vorlage und zweite Session ihre Konfiguration behalten. Rastergrenzen und Kollisionen prüfen, sobald die Regeln feststehen. |
| Vue Test Utils | Komponenteninteraktionen wie „Session umbenennen“ oder eine Platzierung per Feldauswahl prüfen. |
| Playwright | Im Browser die Demo platzieren und eine weitere App hinzufügen, während eine große App geöffnet ist. Dabei prüfen, ob der Chat unten sichtbar bleibt und beide Apps ihre bedienbare Größe erreichen. Sobald die Speicherung verfügbar ist, nach einem Neuladen eine vorhandene Session öffnen. |
| MCP-Integration | Eine lokale Test-App im iFrame laden und `DEMO-001` auswählen. Prüfen, dass die ID im Chat-Kontext der richtigen Session ankommt. Feste Antworten halten den Test reproduzierbar. |
| Camunda-Entwicklungsumgebung | Die tatsächliche Einbettung, die Anmeldung mit Keycloak und die Übergabe der Auswahl separat verifizieren. |

## Quellen aus der bisherigen Recherche

Die technische Machbarkeit von MCP-Apps ist Grundlage für die Grilling-Sessions. [MCP-Apps-Referenz](docs/mcp-integration/mcp-apps-referenz.md)

- Vue-Grundgerüst und Testempfehlungen. [Vue Quick Start](https://vuejs.org/guide/quick-start.html) · [Vue Testing](https://vuejs.org/guide/scaling-up/testing.html)
- Build und plattformübergreifende npm-Skripte. [Vite](https://vite.dev/guide/build) · [cross-env](https://github.com/kentcdodds/cross-env/blob/main/README.md) · [vite-plugin-singlefile](https://github.com/richardtallent/vite-plugin-singlefile)
- GridStack und Bedienung ohne Ziehen. [GridStack Vue-Wrapper](https://github.com/gridstack/gridstack.js/tree/master/vue) · [W3C zur Alternative für Ziehbewegungen](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)
- Chat-Oberfläche und Chat-Zustand. [Nuxt UI für Vue](https://ui.nuxt.com/docs/getting-started/installation/vue) · [Nuxt UI Chat-Beispiel](https://ui.nuxt.com/templates/chat) · [AI SDK für Vue mit Nuxt-Beispiel](https://ai-sdk.dev/docs/getting-started/nuxt)
- MCP-UI-Ressourcen, Host und Datenquellen. [MCP Apps Overview](https://apps.extensions.modelcontextprotocol.io/api/documents/overview.html) · [AppBridge](https://apps.extensions.modelcontextprotocol.io/api/classes/app-bridge.AppBridge.html) · [Referenz-Host](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples/basic-host) · [MCP-Ressourcen](https://ts.sdk.modelcontextprotocol.io/v2/servers/resources)
- Backend, Browsertests und Anmeldung. [Fastify mit TypeScript](https://fastify.dev/docs/latest/Reference/TypeScript/) · [Playwright Best Practices](https://playwright.dev/docs/best-practices) · [Keycloak JavaScript Adapter](https://www.keycloak.org/securing-apps/javascript-adapter) · [Einbettung mit CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)
- Vergleich mit Claude. [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
