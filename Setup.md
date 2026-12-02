# Setup

Der erste Meilenstein ist eine startbare Vue-Oberfläche. Die Prozess-Demo nutzt feste Beispieldaten. OpenCode wird im Session-Arbeitspaket geprüft. Danach folgt der Nachweis mit der MCP-Test-App vor der Camunda-Anbindung. [Frontend-Umsetzungsplan](docs/frontend/umsetzungsplan.md)

## Entwicklungsumgebung

| Voraussetzung | Verwendung |
|---|---|
| Git | Repository auschecken und Änderungen versionieren. |
| Node.js und npm | Für das Vue-Grundgerüst eignet sich Node.js 24 LTS ab 24.12 mit dem mitgelieferten npm. [Vue Quick Start](https://vuejs.org/guide/quick-start.html) · [Node.js-Releases](https://nodejs.org/en/about/previous-releases) |
| Chrome und Edge am Desktop | Die Oberfläche manuell mit Maus und Tastatur prüfen. Die Browser dienen später auch zur Prüfung der eingebetteten MCP-View. [Frontend-Entscheidung D4](docs/frontend/entscheidungsbaum.md#entscheidungsbaum) |

```sh
git --version
node --version
npm --version
```

### Vue-Grundgerüst

Für den lokalen Prototyp Vue mit Vite einsetzen. Den folgenden Aufruf im Hauptrepository ausführen. Als Projektordner `frontend` angeben und TypeScript, Vue Router, Pinia und Vitest auswählen. Bei der End-to-End-Option „No“ wählen. [Vue Quick Start](https://vuejs.org/guide/quick-start.html) · [Frontend-Umsetzungsplan](docs/frontend/umsetzungsplan.md#1-vue-grundgerüst)

```sh
npm create vue@latest
```

Beim ersten Einrichten die Abhängigkeiten installieren und den Entwicklungsserver starten.

```sh
cd frontend
npm install
npm run dev
```

Sobald ein `package-lock.json` vorliegt, im Verzeichnis `frontend` mit `npm ci` installieren. [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/)

### Lokale Prüfungen

Im Verzeichnis `frontend` die Typprüfung und den Produktionsbuild ausführen. [Vue TypeScript](https://vuejs.org/guide/typescript/overview.html)

```sh
npm run type-check
npm run build
```

Sobald Logik- und Komponententests vorhanden sind, mit `npm run test:unit -- --run` einen einzelnen Vitest-Lauf starten. [Vitest CLI](https://vitest.dev/guide/cli.html)

Zur manuellen Abnahme mit `npm run dev` starten und die ausgegebene Adresse in Chrome und Edge öffnen. Den sichtbaren Seitenbereich in den Entwicklertools im Gerätetyp „Desktop“ auf 1440 × 900, 1024 × 768 und 390 × 844 CSS-Pixel setzen. Die Schritte mit Maus und Tastatur prüfen und das Ergebnis je Größe und Browser festhalten. [Manueller Prüfablauf](docs/frontend/umsetzungsplan.md#tests-und-manuelle-browserabnahme) · [Chrome DevTools](https://developer.chrome.com/docs/devtools/device-mode/) · [Edge DevTools](https://learn.microsoft.com/en-us/microsoft-edge/devtools/device-mode/)

## OpenCode für den Integrationsnachweis

Für den ersten Lauf den OpenCode-V2-Release v2.4.3 mit der V2-HTTP-API und dem dazu passenden `@opencode/client` prüfen. OpenCode-Version, Test-Arbeitsverzeichnis, Modellkonfiguration und verwendeten Datenspeicher je Lauf festhalten. Für den Neustarttest verwendet OpenCode denselben Datenspeicher. [Release v2.4.3](https://github.com/anomalyco/opencode/releases/tag/v2.4.3) · [OpenCode-Client](https://opencode.ai/docs/build/client/) · [Verbindliche OpenCode-Abnahme](docs/architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode)

## Erste MCP-App

Das offizielle Repository enthält das SDK, die Spezifikation und lauffähige Beispiele für MCP-Server, MCP-Views und Hosts. [modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps) · [MCP-Apps-Referenz für den Arbeitsbereich](docs/mcp-integration/mcp-apps-referenz.md)

| Einsatz | Pakete und Werkzeuge |
|---|---|
| MCP-View und eigener Host | Bei `ext-apps` 2.x gehören `@modelcontextprotocol/ext-apps`, `@modelcontextprotocol/client` 2.x und `zod` ab 4.2 innerhalb der 4.x-Reihe zusammen. Der Host verwendet `AppBridge` aus `@modelcontextprotocol/ext-apps/app-bridge`. [SDK-Releases](https://github.com/modelcontextprotocol/ext-apps/releases) · [MCP TypeScript SDK](https://ts.sdk.modelcontextprotocol.io/v2/) |
| Eigener MCP-Server | Bei SDK 2.x zusätzlich `@modelcontextprotocol/server` 2.x und den Adapter für den gewählten Transport. Das offizielle Node-HTTP-Beispiel nutzt `@modelcontextprotocol/node`, `@modelcontextprotocol/express` und Express. [MCP Apps Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html) |
| Build der MCP-View | `vite-plugin-singlefile` kommt für einen eigenständigen HTML-Build der MCP-View infrage. `cross-env` ist für npm-Skripte sinnvoll, wenn sie Umgebungsvariablen unter Windows und Unix setzen müssen. [MCP Apps Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html) |

Für einen ersten Test den MCP-Server aus dem Quickstart starten und die zugehörige MCP-App im `basic-host` öffnen. Der Referenz-Host erwartet den MCP-Server standardmäßig unter `http://localhost:3001/mcp`. Mit dem MCP Inspector lassen sich die MCP-Verbindung, Server-Tools und Ressourcen separat prüfen. Der `basic-host` dient zur Prüfung der MCP-View. [MCP Apps Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html) · [Basic Host](https://github.com/modelcontextprotocol/ext-apps/blob/main/examples/basic-host/README.md) · [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector)

Der Inspector lässt sich bei Bedarf lokal starten.

```sh
npx @modelcontextprotocol/inspector
```

## Skills für die Entwicklung

Die folgenden Skills unterstützen den Coding-Agenten bei der jeweiligen Aufgabe. Für Projektentscheidungen verweist die Grilling-Session auf die MCP-Apps-Referenz. [Projektanweisungen](AGENTS.md)

| Skill | Einsatz |
|---|---|
| `create-mcp-app` | Eine erste MCP-App mit Start-Tool und MCP-View aufsetzen. [MCP Apps Agent Skills](https://apps.extensions.modelcontextprotocol.io/api/documents/agent-skills.html) |
| `add-app-to-server` | Ein bestehendes Server-Tool um eine MCP-View ergänzen. [MCP Apps Agent Skills](https://apps.extensions.modelcontextprotocol.io/api/documents/agent-skills.html) |
| `convert-web-app` | Eine bestehende Weboberfläche als MCP-View anbinden. [MCP Apps Agent Skills](https://apps.extensions.modelcontextprotocol.io/api/documents/agent-skills.html) |
| `mcp-builder` | Einen MCP-Server, seine Server-Tools und deren Validierung entwerfen. [Anthropic MCP Builder](https://github.com/anthropics/skills/blob/main/skills/mcp-builder/SKILL.md) |

Die MCP-Apps-Dokumentation bietet folgenden Installer für kompatible Agenten. Für Claude Code führt dieselbe Anleitung auch den Weg über den Plugin-Marktplatz auf. [Installation der MCP Apps Agent Skills](https://apps.extensions.modelcontextprotocol.io/api/documents/agent-skills.html#install-the-skills)

```sh
npx skills add modelcontextprotocol/ext-apps
```

## Zugänge für die Integration

| Schritt | Benötigter Zugang |
|---|---|
| OpenCode-Chat erproben | Eine lokale OpenCode-Instanz, ein Test-Arbeitsverzeichnis und Modellzugriff in OpenCode. Für reproduzierbare Abläufe kommt ein Testanbieter mit vorgegebenen Tool-Aufrufen infrage. [OpenCode-Abnahme](docs/architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode) |
| Camunda Cockpit einbinden | Erreichbare Camunda-Entwicklungsumgebung und ein nutzbarer Keycloak-Zugang. Einbettung, Login und Übernahme der ausgewählten Prozessinstanz in den Chat-Kontext im Zielbrowser prüfen. [MCP-Apps-Referenz](docs/mcp-integration/mcp-apps-referenz.md#camunda-cockpit-und-vorhandene-web-oberflächen) |
| Logs im Chat abrufen | Die MCP-Verbindung zum vorgesehenen MCP-Server für Logs mit Transport und benötigtem Zugriff einrichten. Vor der Integration prüfen, welche Server-Tools oder Ressourcen eine Abfrage nach Prozessinstanz anbieten. [MCP-Entscheidungsbaum](docs/mcp-integration/entscheidungsbaum.md#fakten) |
