# Glossar des MCP-Arbeitsbereichs

Die Projekttexte verwenden die Begriffe aus der ersten Spalte. Die Spalte **Mehrdeutige Bezeichnung** ordnet externe und frühere Formulierungen den Projektbegriffen zu. Die technischen Details zur Einbettung stehen in der [MCP-Apps-Referenz](docs/mcp-integration/mcp-apps-referenz.md).

## Arbeitsbereich und Sessions

| Begriff | Bedeutung | Mehrdeutige Bezeichnung |
|---|---|---|
| **Arbeitsbereich** | Die gesamte Anwendung, in der Nutzer Apps, Chat und MCP-Verbindungen kombinieren. | Workspace |
| **Arbeitsfläche** | Die sichtbare Oberfläche einer Session mit Sidebar, App-Bereich und Chat. | Arbeitsansicht, Arbeitsbereich für das Layout einer Session |
| **App-Bereich** | Der Teil der Arbeitsfläche, der App-Platzierungen in Tabs oder im Split anzeigt. | Bühne, Raster |
| **Zusammenstellung** | Eine benannte Vorlage mit mindestens einer App, ihrem Layout und optional ausgewählten MCP-Verbindungen. | Projekt, Claude Project als Vergleich für eine benannte Vorlage, Session |
| **Session** | Eine konkrete Nutzung des Arbeitsbereichs mit eigener Kopie der Zusammenstellung, Arbeitsfläche und Chat. Bei Nutzung des KI-Chats hat sie eine zugeordnete OpenCode-Session. | Arbeitsstand, Claude Chat oder Conversation als Vergleich für das Gespräch, Zusammenstellung |
| **OpenCode-Session** | Das in OpenCode geführte Gespräch mit seinen Agenten- und Tool-Aufrufen im zugeordneten Arbeitsverzeichnis. | `Session` in der OpenCode-API |
| **OpenCode-Instanz** | Der konfigurierte OpenCode-Dienst mit seinem dauerhaften Datenspeicher für OpenCode-Sessions. | OpenCode-Server für den laufenden Prozess oder dessen URL |
| **App-Katalog** | Das Verzeichnis der verfügbaren Apps, das die Sidebar anzeigt. | Katalog |
| **Katalogeintrag** | Ein Eintrag für eine verfügbare App, identifiziert durch eine `appId`. | App-Kachel |
| **App-Platzierung** | Ein konkretes Vorkommen einer App in einer Session, identifiziert durch eine `placementId`. | Kachel, Quellplatzierung, App-ID |
| **MCP-Verbindung** | Eine zentral konfigurierte Anbindung an einen MCP-Server, die Zusammenstellungen und Sessions verwenden können. | MCP-Server für die Anbindung, Serververbindung, Claude Connector |

[Architekturentscheidungen](docs/architektur/entscheidungsbaum.md#entscheidungsbaum) · [OpenCode-Zuordnung](docs/architektur/opencode-integration.md#wie-session-und-opencode-session-zusammenhängen) · [Daten pro Session](docs/frontend/umsetzungsplan.md#daten-pro-session)

## MCP-Apps und Oberflächen

| Begriff | Bedeutung | Mehrdeutige Bezeichnung |
|---|---|---|
| **Host** | Die Anwendung, die MCP-Verbindungen nutzt, MCP-Views isoliert einbettet und Aufrufe vermittelt. | Server |
| **MCP-Server** | Der Dienst, der Tools und Ressourcen über MCP bereitstellt. | MCP-Verbindung |
| **MCP-App** | Eine Anwendung, deren MCP-Server ein Server-Tool mit einer interaktiven UI-Ressource verknüpft. | MCP App |
| **MCP-View** | Die interaktive Oberfläche einer MCP-App, die der Host aus einer UI-Ressource lädt. | View, Ansicht, MCP-App für die Oberfläche, Claude Artifact als Vergleich für interaktive Inhalte (umfasst auch Dokumente) |
| **Eigene MCP-View** | Eine MCP-View, deren Quellcode, Build und Releases wir verantworten. | Gepflegte Ansicht |
| **Externe MCP-View** | Eine MCP-View, deren Quellcode und Auslieferung ein anderes Team oder ein Anbieter verantwortet. | Fremde App für die Oberfläche |
| **UI-Ressource** | Die über eine `ui://`-URI adressierte HTML-Ressource einer MCP-View auf ihrem MCP-Server. | App-ID |
| **Prozess-Demo** | Die lokale Vue-Komponente zur Instanzauswahl mit Beispieldaten vor der MCP-Integration. | Demo-App, Prozess-App als Bezeichnung für die Demo |
| **Log-Demo** | Die lokale Vue-Komponente mit Beispieldaten für Logs. | Log-Ansicht als Bezeichnung für die Demo |
| **MCP-Test-App** | Die lokale MCP-App mit Beispieldaten für den Integrationsnachweis mit `DEMO-001`. | Test-App, Skybridge-Test-App |
| **Camunda Cockpit** | Die vorhandene Camunda-Weboberfläche zur Untersuchung von Prozessen und Prozessinstanzen. | Cockpit-Ansicht |

[MCP-Apps-Referenz](docs/mcp-integration/mcp-apps-referenz.md#grundprinzip) · [Prüfaufgabe zu Camunda Cockpit](docs/frontend/umsetzungsplan.md#offene-prüfaufgabe-zur-steuerung-von-camunda-cockpit)

## Tools und Chat-Kontext

| Begriff | Bedeutung | Mehrdeutige Bezeichnung |
|---|---|---|
| **Chat** | Der Teil der Arbeitsfläche für Nachrichten und Antworten in der Session. | Chatbereich, Chat-Dock, Session |
| **Chatverlauf** | Die bisherigen Nachrichten und Antworten einer Session. Für den KI-Chat führt ihn die zugeordnete OpenCode-Session. | Verlauf, Chat-Kontext |
| **Server-Tool** | Eine Funktion, die ein MCP-Server bereitstellt und die der Host über eine berechtigte Verbindung aufruft. | App-Tool |
| **Start-Tool** | Ein Server-Tool mit UI-Referenz, das beim Tool-gestützten Öffnen einer MCP-App aufgerufen wird. | App öffnen |
| **App-Tool** | Eine Funktion, die eine geöffnete MCP-View registriert und die der Host in dieser MCP-View aufruft. | App-Provided Tool, View-Tool |
| **Server-Tool mit Sichtbarkeit für die MCP-View** | Ein Server-Tool, das der Host bei `_meta.ui.visibility: ["app"]` ausschließlich der MCP-View anbietet. | App-only Tool |
| **Tool-Ergebnis** | Die Rückgabe eines Tool-Aufrufs, etwa Text in `content` oder strukturierte Daten in `structuredContent`. | Chat-Kontext |
| **Chat-Schritt** | Die Bearbeitung einer Chatnachricht mit ihren Modell- und Tool-Aufrufen. | Chat-Turn |
| **Chat-Kontext** | Die fachlichen Zusatzinformationen einer Session, etwa die zuletzt bewusst ausgewählte Prozessinstanz für die nächste Chatfrage. | Chatverlauf, Tool-Ergebnis |
| **Prozessinstanz** | Eine konkrete Ausführung eines Prozesses in Camunda. | Prozess |

[Server-Tools und Chat-Kontext](docs/mcp-integration/mcp-apps-referenz.md#was-die-mcp-view-über-den-host-tun-kann) · [App-Tool-Aufrufe im Frontend-Plan](docs/frontend/umsetzungsplan.md#app-tool-aufrufe-an-die-geöffnete-mcp-view-weiterleiten)

## Beziehungen

- Eine **Zusammenstellung** kann mehrere **Sessions** erzeugen. Jede Session erhält beim Anlegen ihre eigene Kopie der Vorlage.
- Eine **Session** mit KI-Chat ist genau einer **OpenCode-Session** zugeordnet. Beim Wiederöffnen lädt der Arbeitsbereich ihren **Chatverlauf** aus der **OpenCode-Instanz**.
- Eine **App-Platzierung** gehört zu genau einer **Session**. Derselbe **Katalogeintrag** kann in mehreren Sessions verwendet werden.
- Bei einem **Server-Tool-Aufruf** aus einer **MCP-View** ermittelt der **Host** die **MCP-Verbindung** aus der **App-Platzierung** und ihrer **Session**.
- Die letzte bewusst gewählte **Prozessinstanz** bestimmt den **Chat-Kontext** der Session. Beim Aufheben der Auswahl oder Schließen der zugehörigen **App-Platzierung** leert der Host diesen Kontext. [MCP-Entscheidung D8](docs/mcp-integration/entscheidungsbaum.md#entscheidungsbaum)

## Beispieldialog

> **Entwicklung fragt** "Ich wähle `DEMO-001` in der MCP-Test-App in Session A. Welcher Chat bekommt die ID?"
>
> **Fachseite antwortet** "Die MCP-View meldet sie an den Host. Er übernimmt sie in den Chat-Kontext von Session A."
>
> **Entwicklung fragt** "Welches Gespräch öffne ich nach einem Neustart?"
>
> **Fachseite antwortet** "Session A stellt ihre Arbeitsfläche wieder her und lädt den Chatverlauf aus der OpenCode-Session, die zu A gehört."
>
> **Entwicklung fragt** "Welches Tool benutzt der Agent, wenn er die Instanz in der geöffneten Liste auswählen soll?"
>
> **Fachseite antwortet** "Die MCP-View bietet dafür das App-Tool `select_instance` an. Ein Server-Tool kann anschließend Daten zu dieser Prozessinstanz abrufen."
>
> **Entwicklung fragt** "Was würden wir dabei selbst pflegen?"
>
> **Fachseite antwortet** "Eine Instanzauswahl mit eigenem Quellcode, Build und Releases ist unsere eigene MCP-View. Ob wir Camunda Cockpit steuern können, prüfen wir unter `F13`."

## Begriffe mit Verwechslungsgefahr

- **Session und OpenCode-Session.** Die Session besitzt die Arbeitsfläche und ihre App-Platzierungen. Die OpenCode-Session umfasst den Chat und seine Agenten-Aufrufe. `sessionId` bezeichnet die Session im Arbeitsbereich. `sessionID` in der OpenCode-API bezeichnet die OpenCode-Session.
- **Eigene MCP-View und Camunda Cockpit.** Eine von uns entwickelte MCP-View kann Camunda Cockpit einbetten. Die eingebettete Weboberfläche gehört zur angebundenen Camunda-Anwendung.
- **App-Tool und Server-Tool mit Sichtbarkeit für die MCP-View.** Das App-Tool läuft in der MCP-View. Das Server-Tool läuft auf dem MCP-Server, der die Berechtigung für die Ausführung prüft.
- **Framework.** Beim **Host** geht es um Vue und Vite. Bei der **MCP-Test-App** geht es um Skybridge oder das offizielle MCP Apps SDK mit Vue. [Framework-Wahl für die MCP-Test-App](docs/frontend/umsetzungsplan.md#framework-wahl-für-die-mcp-test-app)
