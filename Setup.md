# Setup

Der erste Meilenstein ist eine startbare Vue-Oberfläche. Die Prozess-Demo nutzt feste Beispieldaten. MCP, Modellzugriff und Camunda werden in den Integrationsschritten angebunden. [Prototyp-Plan](README.md#reihenfolge-für-den-prototyp)

## Entwicklungsumgebung

| Voraussetzung | Verwendung |
|---|---|
| Git | Repository auschecken und Änderungen versionieren. |
| Node.js und npm | Für das Vue-Grundgerüst eignet sich Node.js 24 LTS ab 24.12 mit dem mitgelieferten npm. [Vue Quick Start](https://vuejs.org/guide/quick-start.html) · [Node.js-Releases](https://nodejs.org/en/about/previous-releases) |
| Browser | Oberfläche und später die eingebettete MCP-View lokal prüfen. Die Zielbrowser sind Teil der Frontend-Entscheidung. [Frontend-Entscheidungsbaum](docs/frontend/entscheidungsbaum.md#aktuelle-frontier) |

```sh
git --version
node --version
npm --version
```

### Vue-Grundgerüst

Wenn die Entscheidung auf Vue mit Vite fällt, das Grundgerüst mit `create-vue` erzeugen und TypeScript auswählen. Der Aufruf fragt nach einem Projektordner. [Vue Quick Start](https://vuejs.org/guide/quick-start.html) · [Architektur-Entscheidungsbaum](docs/architektur/entscheidungsbaum.md#aktuelle-frontier)

```sh
npm create vue@latest
```

Im erzeugten App-Verzeichnis die Abhängigkeiten installieren und den Entwicklungsserver starten.

```sh
npm install
npm run dev
```

`npm run build` prüft den Produktionsbuild. Für die Typprüfung das im Projekt definierte `type-check`-Skript mit `vue-tsc` verwenden. Sobald ein `package-lock.json` vorliegt, installiert `npm ci` die festgeschriebenen Abhängigkeiten in einem bestehenden Checkout. [Vue Quick Start](https://vuejs.org/guide/quick-start.html) · [vue-tsc](https://github.com/vuejs/language-tools/blob/master/packages/tsc/README.md) · [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/)

## Erste MCP-App

Das offizielle Repository enthält das SDK, die Spezifikation und lauffähige Beispiele. Für eigene Implementierungen ist es die Referenz für Server, View und Host. [modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps) · [MCP-Apps-Referenz für den Arbeitsbereich](docs/mcp-integration/mcp-apps-referenz.md)

| Einsatz | Pakete und Werkzeuge |
|---|---|
| View und eigener Host | Bei `ext-apps` 2.x gehören `@modelcontextprotocol/ext-apps`, `@modelcontextprotocol/client` 2.x und `zod` ab 4.2 innerhalb der 4.x-Reihe zusammen. Der Host verwendet `AppBridge` aus `@modelcontextprotocol/ext-apps/app-bridge`. [SDK-Releases](https://github.com/modelcontextprotocol/ext-apps/releases) · [MCP TypeScript SDK](https://ts.sdk.modelcontextprotocol.io/v2/) |
| Eigener MCP-Server | Bei SDK 2.x zusätzlich `@modelcontextprotocol/server` 2.x und den Adapter für den gewählten Transport. Das offizielle Node-HTTP-Beispiel nutzt `@modelcontextprotocol/node`, `@modelcontextprotocol/express` und Express. [MCP Apps Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html) |
| Build der View | `vite-plugin-singlefile` kommt für einen eigenständigen HTML-Build der View infrage. `cross-env` ist für npm-Skripte sinnvoll, wenn sie Umgebungsvariablen unter Windows und Unix setzen müssen. [MCP Apps Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html) |

Für einen ersten Test die Beispiel-App aus dem Quickstart als MCP-Server starten und im `basic-host` öffnen. Der Referenz-Host erwartet den Beispielserver standardmäßig unter `http://localhost:3001/mcp`. Mit dem MCP Inspector lassen sich die Verbindung, Tools und Ressourcen separat prüfen. Der `basic-host` dient zur Prüfung der interaktiven View. [MCP Apps Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html) · [Basic Host](https://github.com/modelcontextprotocol/ext-apps/blob/main/examples/basic-host/README.md) · [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector)

Der Inspector lässt sich bei Bedarf lokal starten.

```sh
npx @modelcontextprotocol/inspector
```

## Skills für die Entwicklung

Die folgenden Skills unterstützen den Coding-Agenten bei der jeweiligen Aufgabe. Für Projektentscheidungen verweist die Grilling-Session auf die MCP-Apps-Referenz. [Projektanweisungen](AGENTS.md)

| Skill | Einsatz |
|---|---|
| `create-mcp-app` | Eine erste MCP-App mit Tool und interaktiver View aufsetzen. [MCP Apps Agent Skills](https://apps.extensions.modelcontextprotocol.io/api/documents/agent-skills.html) |
| `add-app-to-server` | Ein bestehendes MCP-Tool um eine View ergänzen. [MCP Apps Agent Skills](https://apps.extensions.modelcontextprotocol.io/api/documents/agent-skills.html) |
| `convert-web-app` | Eine bestehende Web-Oberfläche für die View und ihre Bridge anpassen. [MCP Apps Agent Skills](https://apps.extensions.modelcontextprotocol.io/api/documents/agent-skills.html) |
| `mcp-builder` | Einen MCP-Server, seine Tools und deren Validierung entwerfen. [Anthropic MCP Builder](https://github.com/anthropics/skills/blob/main/skills/mcp-builder/SKILL.md) |

Die MCP-Apps-Dokumentation bietet folgenden Installer für kompatible Agenten. Für Claude Code führt dieselbe Anleitung auch den Weg über den Plugin-Marktplatz auf. [Installation der MCP Apps Agent Skills](https://apps.extensions.modelcontextprotocol.io/api/documents/agent-skills.html#install-the-skills)

```sh
npx skills add modelcontextprotocol/ext-apps
```

## Zugänge für die Integration

| Schritt | Benötigter Zugang |
|---|---|
| Chat mit KI-Modell verbinden | Zugang zum gewählten Modell und eine Konfiguration für das Backend, sobald der Modellanbieter feststeht. [Architektur-Entscheidungsbaum](docs/architektur/entscheidungsbaum.md) |
| Camunda Cockpit einbinden | Erreichbare Cockpit-Entwicklungsumgebung und ein nutzbarer Keycloak-Zugang. Einbettung, Login und Weitergabe der Prozessinstanz im Zielbrowser prüfen. [MCP-Apps-Referenz](docs/mcp-integration/mcp-apps-referenz.md#camunda-cockpit-und-vorhandene-web-oberflächen) |
| Logs im Chat abrufen | Die Verbindung zum vorgesehenen Log-MCP-Server mit Transport und benötigtem Zugriff einrichten. Vor der Integration prüfen, welche Tools oder Ressourcen eine Abfrage nach Prozessinstanz anbieten. [MCP-Entscheidungsbaum](docs/mcp-integration/entscheidungsbaum.md#fakten) |
