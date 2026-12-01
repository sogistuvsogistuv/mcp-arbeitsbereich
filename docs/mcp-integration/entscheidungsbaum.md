# Entscheidungsbaum
**Thema:** MCP-Integration – Server, App-Host und Camunda
**Fragerunde:** 11
**Sitzungsstatus:** pausiert

Technische Grundlage für die nächste Grilling-Runde. [MCP-Apps-Referenz](mcp-apps-referenz.md)

## Aktuelle Frontier
- `D4` [offen]: Welche Zusatzangaben zur URL sind beim Anlegen eines MCP-Servers Pflicht?
- `D6` [offen]: Welche Änderungen an einer zentralen MCP-Verbindung sollen für bereits bestehende Sessions gelten?
- `D8` [offen]: Welche Prozessinstanz gilt im Chat als Kontext, wenn mehrere Kacheln eine Auswahl melden oder eine Auswahl aufgehoben wird?
- `D11` [offen]: Soll das Platzieren einer MCP-App nur ihre Oberfläche laden oder bereits das zugehörige MCP-Tool ausführen?
- `D12` [offen]: Soll der Creator vorhandene Oberflächen katalogisieren oder auch MCP-App-Hüllen für diese Oberflächen erzeugen?
- `D13` [offen]: Wie ordnet der Host eine im Chat erkannte Absicht einer verfügbaren MCP-App zu?

## Entscheidungsbaum
- `D1` [geklärt] Wie werden konfigurierte MCP-Server einer Zusammenstellung zugeordnet?
  - Antwortoptionen:
    - Auswahl pro Zusammenstellung (Empfohlen): Server werden zentral konfiguriert und passend ausgewählt.
    - Alle Server: Jede Zusammenstellung nutzt alle konfigurierten Server.
    - Freitext
  - Ergebnis: MCP-Server werden zentral konfiguriert und je Zusammenstellung ausgewählt.
  - Folgefragen:
    - `D2` [geklärt] Sind MCP-Server beim Anlegen Pflicht oder optional?
      - Gilt, wenn: Server können je Zusammenstellung ausgewählt werden.
      - Antwortoptionen:
        - Pflicht.
        - Optional.
        - Freitext
      - Ergebnis: MCP-Server sind für Zusammenstellungen und Sessions optional.
    - `D3` [geklärt] Welche Angaben gehören in die zentrale Konfiguration eines MCP-Servers?
      - Gilt, wenn: MCP-Server werden zentral konfiguriert.
      - Antwortoptionen:
        - Nur eine URL.
        - URL und Zusatzangaben wie Anzeigename oder Beschreibung.
        - Freitext
      - Ergebnis: Die Konfiguration enthält eine URL und Zusatzangaben wie Anzeigename oder Beschreibung.
      - Folgefragen:
        - `D4` [offen] Welche Zusatzangaben zur URL sind beim Anlegen eines MCP-Servers Pflicht?
          - Gilt, wenn: Die Serverkonfiguration enthält Zusatzangaben.
    - `D5` [geklärt] Darf ein MCP-Server mehreren Zusammenstellungen zugeordnet werden?
      - Gilt, wenn: Zentral konfigurierte Server werden von Zusammenstellungen ausgewählt.
      - Antwortoptionen:
        - In mehreren Zusammenstellungen nutzbar.
        - Exklusiv einer Zusammenstellung zugeordnet.
        - Freitext
      - Ergebnis: Ein MCP-Server kann in mehreren Zusammenstellungen verwendet werden.
      - Folgefragen:
        - `D6` [offen] Welche Änderungen an einer zentralen MCP-Verbindung sollen für bereits bestehende Sessions gelten?
          - Gilt, wenn: Mehrere Zusammenstellungen oder Sessions können dieselbe zentrale Verbindung verwenden.
    - `D7` [geklärt] Wie erhält der Chat Kenntnis von der in einer App ausgewählten Prozessinstanz?
      - Gilt, wenn: Der Camunda-Arbeitsbereich verwendet Apps und einen je Zusammenstellung auswählbaren MCP-Server für die Log-Analyse.
      - Antwortoptionen:
        - Automatisch (Empfohlen): Die App stellt die aktuelle Auswahl als Kontext bereit.
        - Nach Bestätigung: Die Auswahl wird auf ausdrückliche Aktion übernommen.
        - Freitext
      - Ergebnis: Die aktuelle Auswahl soll automatisch als Chat-Kontext bereitstehen. Ob und wie Camunda Cockpit sie melden kann, wird bei der Integration überprüft.
      - Folgefragen:
        - `D8` [offen] Welche Prozessinstanz gilt im Chat als Kontext, wenn mehrere Kacheln eine Auswahl melden oder eine Auswahl aufgehoben wird?
          - Gilt, wenn: Auswahlen gelangen automatisch in den Kontext der Session.
        - `D9` [gesperrt durch: F3, F4] Wie soll Camunda Cockpit eingebunden werden, damit sowohl das Login als auch die Auswahl der Prozessinstanz funktionieren?
          - Gilt, wenn: Die automatische Kontextweitergabe soll mit dem bestehenden Cockpit funktionieren.
        - `D10` [gesperrt durch: F5] Wie soll der Chat Log-Daten für eine ausgewählte Prozessinstanz abrufen?
          - Gilt, wenn: Der Chat verwendet eine ausgewählte Prozessinstanz zur Log-Analyse.
    - `D11` [offen] Soll das Platzieren einer MCP-App nur ihre Oberfläche laden oder bereits das zugehörige MCP-Tool ausführen?
      - Gilt, wenn: Die MCP-Anbindung umfasst auch eine erste App, die im Raster platziert werden kann.
    - `D12` [offen] Soll der Creator vorhandene Oberflächen katalogisieren oder auch MCP-App-Hüllen für diese Oberflächen erzeugen?
      - Gilt, wenn: Ein Creator soll zusätzliche Apps für den Arbeitsbereich verfügbar machen.
- `D13` [offen] Wie ordnet der Host eine im Chat erkannte Absicht einer verfügbaren MCP-App zu?
  - Zielbild: Bei „Ich möchte eine Camunda-Prozessinstanz auswählen“ erkennt der Chat die gewünschte Aktion. Der Host löst sie gegen den App-Katalog der aktiven Session und ihre verfügbaren Verbindungen auf. Eine bereits geöffnete App wird wiederverwendet.
  - Offen sind die Zuordnung im Katalog, der Umgang mit mehreren Treffern und die Rückmeldung bei fehlender Verbindung oder Berechtigung. Die Nutzerin oder der Nutzer wählt die Instanz in der App. Ihre Auswahl folgt der Kontextübergabe aus `D7`.
  - Darstellung und Platzierung im [Frontend-Entscheidungsbaum](../frontend/entscheidungsbaum.md#entscheidungsbaum).

## Fakten
- `F1` [ermittelt] MCP Apps können ein Tool mit einer UI-Ressource verknüpfen.
  - Quelle / Suchbereich: https://apps.extensions.modelcontextprotocol.io/api/documents/overview.html
  - Ergebnis: Eine UI-Ressource hat eine ui://-URI. Die View kann mit dem Host kommunizieren und Modellkontext aktualisieren. Die Ressourcenreferenz ersetzt keine katalogweite App-ID.
- `F2` [ermittelt] AppBridge unterstützt die Kommunikation eines MCP-Apps-Hosts.
  - Quelle / Suchbereich: https://apps.extensions.modelcontextprotocol.io/api/classes/app-bridge.AppBridge.html und https://github.com/modelcontextprotocol/ext-apps/tree/main/examples/basic-host
  - Ergebnis: Der Referenz-Host zeigt die Einbettung einer View in einer Sandbox und die Vermittlung ihrer Nachrichten.
- `F3` [nicht ermittelbar] Lässt sich Camunda Cockpit in der konkreten Entwicklungsumgebung mit Keycloak-Login einbetten?
  - Quelle / Suchbereich: Bisheriger Chat und noch ausstehender Test in der Camunda-Entwicklungsumgebung.
  - Ursache: Keycloak ist als Login genannt. Ob die Einbettung mit der tatsächlichen Konfiguration und den Zielbrowsern funktioniert, wurde noch nicht geprüft.
  - Blockiert: `D9`
- `F4` [nicht ermittelbar] Kann die bestehende Cockpit-Oberfläche ihre ausgewählte Prozessinstanz an den Host übergeben?
  - Quelle / Suchbereich: Bisheriger Chat und noch ausstehende Prüfung der Cockpit-Integration.
  - Ursache: Es liegt noch kein geprüfter Integrationspunkt vor, über den die bestehende Oberfläche ihre Auswahl an den Host meldet.
  - Blockiert: `D9`
- `F5` [nicht ermittelbar] Welche MCP-Tools oder Ressourcen stellt der vorgesehene Log-Server bereit?
  - Quelle / Suchbereich: Bisheriger Chat und noch nicht vorliegende Schnittstelleninformationen zum Log-Server.
  - Ursache: Die konkrete Server-Schnittstelle und die Such- oder Filtermöglichkeiten für Prozessinstanzen wurden noch nicht geprüft.
  - Blockiert: `D10`

## Entwicklungswerkzeuge

- Für den Entwurf und die Implementierung eines MCP-Servers kommt Anthropics `mcp-builder` infrage. [Anthropic Skills](https://github.com/anthropics/skills/blob/main/skills/mcp-builder/SKILL.md)
- Für interaktive MCP-Apps steht das `mcp-apps`-Plugin des MCP-Apps-SDKs für Claude Code bereit. `create-mcp-app` eignet sich für eine neue App, `add-app-to-server` für eine Oberfläche an einem vorhandenen MCP-Server und `convert-web-app` für eine bestehende Web-App. [MCP Apps Agent Skills](https://apps.extensions.modelcontextprotocol.io/api/documents/agent-skills.html)
- Für eine App-View, die als einzelne HTML-Datei ausgeliefert werden soll, `vite-plugin-singlefile` prüfen. Das Plugin bindet JavaScript und CSS ein. Weitere Assets und die Einbettung im Host mit dem resultierenden Build testen. [vite-plugin-singlefile](https://github.com/richardtallent/vite-plugin-singlefile)
