# Entscheidungsbaum
**Thema:** MCP-Integration – Server, App-Host und Camunda
**Fragerunde:** 12
**Sitzungsstatus:** läuft

Technische Grundlage für die nächste Grilling-Runde. [MCP-Apps-Referenz](mcp-apps-referenz.md)

## Aktuelle Frontier

- `D11` [offen]: Soll das Platzieren einer MCP-App nur ihre Oberfläche laden oder bereits das zugehörige MCP-Tool ausführen?
- `D12` [offen]: Soll der Creator vorhandene Oberflächen katalogisieren oder auch MCP-App-Hüllen für diese Oberflächen erzeugen?
- `D13` [offen]: Wie ordnet der Host eine im Chat erkannte Absicht einer verfügbaren MCP-App zu?
- **Prüfaufgabe `F13` [offen].** Kann der Agent über ein App-Tool in der vorhandenen Camunda-Cockpit-Ansicht eine Prozessinstanz gezielt auswählen? [Prüfablauf](../frontend/umsetzungsplan.md#offene-prüfaufgabe-zur-camunda-steuerung)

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
        - `D4` [geklärt] Welche Zusatzangaben zur URL sind beim Anlegen eines MCP-Servers Pflicht?
          - Gilt, wenn: Die Serverkonfiguration enthält Zusatzangaben.
          - Antwortoptionen:
            1. Anzeigename ist Pflicht (Empfohlen). Ein eigener Name macht Verbindungen zu verschiedenen Umgebungen mit ähnlichen URLs unterscheidbar. Die Beschreibung ist optional.
            2. Zusatzangaben sind optional. Der Host kann einen Namen aus dem Hostnamen der URL oder aus Serverdaten vorschlagen.
            3. Freitext
          - Ergebnis: Beim Anlegen sind URL und Anzeigename Pflicht. Die Beschreibung ist optional.
    - `D5` [geklärt] Darf ein MCP-Server mehreren Zusammenstellungen zugeordnet werden?
      - Gilt, wenn: Zentral konfigurierte Server werden von Zusammenstellungen ausgewählt.
      - Antwortoptionen:
        - In mehreren Zusammenstellungen nutzbar.
        - Exklusiv einer Zusammenstellung zugeordnet.
        - Freitext
      - Ergebnis: Ein MCP-Server kann in mehreren Zusammenstellungen verwendet werden.
      - Folgefragen:
        - `D6` [geklärt] Welche Änderungen an einer zentralen MCP-Verbindung sollen für bereits bestehende Sessions gelten?
          - Gilt, wenn: Mehrere Zusammenstellungen oder Sessions können dieselbe zentrale Verbindung verwenden.
          - Ausgangspunkt: Die Session hat ihre eigene Auswahl von Verbindungen. In beiden Vorschlägen gelten zentrale Änderungen an Anzeigename und Beschreibung sofort. Eine zentrale Deaktivierung sperrt weitere Aufrufe auch in bestehenden Sessions. [Architekturentscheidungen D2 und D3](../architektur/entscheidungsbaum.md#entscheidungsbaum)
          - Antwortoptionen:
            1. Neue URL pro Session bestätigen (Empfohlen). Bestehende Sessions übernehmen eine neue URL erst nach Bestätigung. Das macht einen Wechsel etwa von Entwicklung zu Test vor dem nächsten Aufruf sichtbar.
            2. Neue URL zentral übernehmen. Eine zentral bestätigte Rotation für denselben Server gilt für alle zugeordneten Sessions. Das spart eine erneute Bestätigung in jeder Session.
            3. Freitext
          - Ergebnis: Eine zentral bestätigte URL-Änderung für denselben Server gilt für alle zugeordneten Sessions. Zentrale Änderungen an Anzeigename und Beschreibung gelten sofort. Eine zentrale Deaktivierung sperrt weitere Aufrufe auch in bestehenden Sessions.
    - `D7` [geklärt] Wie erhält der Chat Kenntnis von der in einer App ausgewählten Prozessinstanz?
      - Gilt, wenn: Der Camunda-Arbeitsbereich verwendet Apps und einen je Zusammenstellung auswählbaren MCP-Server für die Log-Analyse.
      - Antwortoptionen:
        - Automatisch (Empfohlen): Die App stellt die aktuelle Auswahl als Kontext bereit.
        - Nach Bestätigung: Die Auswahl wird auf ausdrückliche Aktion übernommen.
        - Freitext
      - Ergebnis: Die aktuelle Auswahl soll automatisch als Chat-Kontext bereitstehen. Ob und wie Camunda Cockpit sie melden kann, wird bei der Integration überprüft.
      - Folgefragen:
        - `D8` [geklärt] Welche Prozessinstanz gilt im Chat als Kontext, wenn mehrere Kacheln eine Auswahl melden oder eine Auswahl aufgehoben wird?
          - Gilt, wenn: Auswahlen gelangen automatisch in den Kontext der Session.
          - Prüffall: In Kachel A wird Instanz 1 gewählt, danach in B Instanz 2. Anschließend wird B geschlossen. Der Host ordnet jede Meldung ihrer Session und Quellplatzierung zu. Die View muss eine neue Auswahl von einer beim Laden wiederhergestellten Auswahl unterscheidbar melden.
          - Antwortoptionen:
            1. Letzte Auswahl, danach leer (Empfohlen). Eine bewusste Auswahl gilt sofort im Chat. Wird sie aufgehoben oder ihre Kachel geschlossen, wartet der Chat auf eine neue Auswahl. Eine Folgefrage nach dem Schließen von B braucht im Prüffall eine neue Auswahl.
            2. Auf frühere Auswahl zurückfallen. Der Chat zeigt und verwendet nach dem Schließen von B die jüngste Auswahl einer anderen geöffneten Kachel, im Prüffall Instanz 1.
            3. Freitext
          - Ergebnis: Die letzte bewusst in der Session gewählte Prozessinstanz gilt sofort im Chat. Wird diese Auswahl aufgehoben oder ihre Kachel geschlossen, leert der Host den Kontext bis zur nächsten bewussten Auswahl.
        - `D9` [gesperrt durch: F3, F4] Wie soll Camunda Cockpit eingebunden werden, damit sowohl das Login als auch die Auswahl der Prozessinstanz funktionieren?
          - Gilt, wenn: Die automatische Kontextweitergabe soll mit dem bestehenden Cockpit funktionieren.
        - `D10` [gesperrt durch: F5] Wie soll der Chat Log-Daten für eine ausgewählte Prozessinstanz abrufen?
          - Gilt, wenn: Der Chat verwendet eine ausgewählte Prozessinstanz zur Log-Analyse.
    - `D11` [offen] Soll das Platzieren einer MCP-App nur ihre Oberfläche laden oder bereits das zugehörige MCP-Tool ausführen?
      - Gilt, wenn: Die MCP-Anbindung umfasst eine erste App, die auf der Arbeitsfläche platziert werden kann.
      - Ausgangspunkt: Der Host unterscheidet eine neue Platzierung aus der Sidebar von Fokuswechsel und Wiederherstellung. Der lokale MCP-Machbarkeitsnachweis sieht einen lesenden Aufruf für beide Einstiege vor. Die Frage betrifft die Startregel für Apps im Arbeitsbereich. [Frontend-Umsetzungsplan](../frontend/umsetzungsplan.md#folgepaket-mit-einer-echten-mcp-app)
      - Prüffall: Der Server stellt für die Camunda-Instanzauswahl eine HTML-Ressource bereit. Die View kann mit einem Suchdialog beginnen und erst bei der Suche Instanzen laden. Eine View, die für ihren Start eine Instanzliste aus einem Tool-Ergebnis braucht, erhält diese Daten nach der Initialisierung vom Host. [Ressourcensuche](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#resource-discovery) · [Datenübergabe](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#data-passing)
      - Antwortoptionen:
        1. View ohne automatisches Start-Tool (Empfohlen). Der Host lädt die HTML-Ressource in der Sandbox. Die View muss ohne Tool-Ergebnis starten können und kann nach einer Nutzeraktion Daten laden. Platzieren bleibt damit eine Layout-Aktion.
        2. Lesendes Start-Tool je App erlauben. Bei einer neuen Platzierung darf der Host ein für diese App hinterlegtes und geprüftes Start-Tool ausführen. So erhält eine View, die ein Tool-Ergebnis erwartet, ihre Startdaten. Der Host braucht dafür je App eine Freigabe und muss einen fehlgeschlagenen Start anzeigen können.
        3. Freitext
    - `D12` [offen] Soll der Creator vorhandene Oberflächen katalogisieren oder auch MCP-App-Hüllen für diese Oberflächen erzeugen?
      - Gilt, wenn: Ein Creator soll zusätzliche Apps für den Arbeitsbereich verfügbar machen.
      - Prüffall: Für eine bereits bereitgestellte MCP-Instanzauswahl referenziert der Katalogeintrag die Verbindung und die UI-Ressource. Für eine vorhandene Web-Oberfläche kann ein Grundgerüst den HTML-Build, die Tool- und Ressourcenregistrierung sowie die Bridge vorbereiten. Bei Cockpit brauchen Keycloak-Login und die Weitergabe der tatsächlichen Auswahl weiterhin die Nachweise aus `F3` und `F4`. [MCP-Apps-Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html) · [MCP-Apps-Referenz](mcp-apps-referenz.md#camunda-cockpit-und-vorhandene-web-oberflächen)
      - Antwortoptionen:
        1. Vorhandene MCP-Views katalogisieren (Empfohlen). Der Creator nimmt bereits angebundene und im Host geprüfte Views in den Katalog auf. Das Team kann die erste App mit den vorhandenen SDK-Werkzeugen vorbereiten.
        2. Zusätzlich MCP-App-Hüllen erzeugen. Der Creator erzeugt für unterstützte Oberflächen ein bearbeitbares Grundgerüst mit MCP-Tool, UI-Ressource und Bridge. Damit eine Session es verwenden kann, braucht die App einen Build und eine passende Registrierung auf einem erreichbaren MCP-Server. Einbettung, Anmeldung und Auswahlübergabe sind je App zu prüfen.
        3. Freitext
    - `D13` [offen] Wie ordnet der Host eine im Chat erkannte Absicht einer verfügbaren MCP-App zu?
      - Gilt, wenn: Zentral konfigurierte MCP-Server werden je Zusammenstellung ausgewählt und der Host soll für eine Anfrage eine passende App in der aktiven Session öffnen.
      - Zielbild: Bei „Ich möchte eine Camunda-Prozessinstanz auswählen“ erkennt der Chat die gewünschte Aktion. Der Host löst sie gegen den App-Katalog der aktiven Session und ihre verfügbaren Verbindungen auf. Eine bereits geöffnete App wird wiederverwendet.
      - Prüffall: „Warum ist diese Camunda-Prozessinstanz fehlgeschlagen?“ ist eine fachliche Frage zur Instanz im Kontext. „Ich möchte eine Camunda-Prozessinstanz auswählen“ ist ein Öffnungswunsch. Die Instanzauswahl selbst erfolgt in der App und gelangt nach `D7` in den Chat-Kontext.
      - Prüffall mit mehreren Treffern: Bieten zwei berechtigte Verbindungen dieselbe Instanzauswahl an, kann der Chat die Anzeigenamen aus `D4` zur Auswahl zeigen, zum Beispiel „Camunda Entwicklung“ und „Camunda Test“. Der Host prüft die gewählte Verbindung und fokussiert bei identischer App und Verbindung die vorhandene Platzierung.
      - Antwortoptionen:
        1. Fachliche Aktion im Katalog hinterlegen (Empfohlen). Der Chat erkennt die Aktion „Prozessinstanz auswählen“. Der Host findet passende Katalogeinträge anhand der dafür gepflegten Zuordnung. So bleibt die Auswahl auch bei ähnlichen Tool-Beschreibungen überprüfbar.
        2. Passendes Tool dynamisch ermitteln. Das Modell schlägt anhand der Tool-Beschreibungen eine verfügbare, modellsichtbare Öffnungsfunktion mit UI-Referenz vor. Der Host löst das vorgeschlagene Tool über seine Verbindung zur App auf. Neue Apps können mit weniger manuell gepflegten Zuordnungen hinzukommen. Ähnliche Beschreibungen erschweren die eindeutige Auswahl.
        3. Freitext
      - Beide Vorschläge sehen vor: Der Host prüft Verbindung und Berechtigung für die aktive Session. Einen Treffer öffnet oder fokussiert er. Bei mehreren zulässigen Treffern zeigt der Chat eine Auswahl. Bei keinem meldet er, dass die App in dieser Session nicht verfügbar ist.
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
- `F6` [ermittelt] Welche Verbindungsdaten erfasst und prüft das Frontend-Sample?
  - Quelle / Suchbereich: Einstellungen und Typen im Sample bei `ef6c609`. [App- und Session-Typen](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/types/workspace.ts#L3-L18) · [MCP-Initialisierung](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle#initialization)
  - Ergebnis: Das Sample kennt feste App-IDs und Katalogmetadaten. Ein Modell oder Formular für MCP-Verbindungen fehlt. Ein MCP-Server kann nach erfolgreicher Initialisierung einen eigenen Titel und eine Beschreibung melden. Welche Angaben der Vue-Host schon beim Anlegen verlangt, ist eine Produktentscheidung.
- `F7` [ermittelt] Was übernimmt eine Session aus der Verbindungskonfiguration, und welche Änderungen liest sie nachträglich?
  - Quelle / Suchbereich: [Demo-Sessions](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/data/mockData.ts#L269-L306) · [Zustandsverwaltung](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/InteractivePrototypeView.tsx#L57-L109) · [Architekturentscheidungen D2 und D3](../architektur/entscheidungsbaum.md#entscheidungsbaum)
  - Ergebnis: Das Sample erzeugt Sessions aus Beispieldaten und hält sie im React-Zustand. Es gibt keine zentrale Verbindungskonfiguration, deren Änderung sich beobachten ließe. Für den Zielhost ist die unabhängige Kopie der Zusammenstellung bereits beschlossen. D6 betrifft die zentralen Verbindungen, auf die eine Session verweist.
- `F8` [ermittelt] Wie verwaltet das Sample die Prozessinstanz für den Chat und wie geht es mit konkurrierenden Meldungen um?
  - Quelle / Suchbereich: [Auswahl und Schließen](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L230-L277) · [Kontext im Chat entfernen](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/InteractivePrototypeView.tsx#L628-L645) · [Demo-Antwort](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L283-L336) · [Kontextmeldung in MCP Apps](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#requests-view--host)
  - Ergebnis: Die Camunda-Kachel ersetzt ihre Prozess-ID im Kontext der aktiven Session. Der Chat verwendet sie für die allgemeine, simulierte Antwort. Das × entfernt den Chat-Kontext. Beim Schließen der Kachel kann der Chat die ID weiterverwenden. Das Sample öffnet jede App-ID höchstens einmal. MCP Apps beschreibt das Ersetzen des Kontexts einer View. Welche Prozess-ID bei mehreren Quellplatzierungen gilt, entscheidet der Host.
- `F9` [ermittelt] Welche Arbeit löst die Platzierung einer App im Sample aus?
  - Quelle / Suchbereich: [Platzierung im Session-Zustand](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L186-L225) · [Lokale Komponenten](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/WorkspaceStage.tsx#L51-L74) · [UI-Ressource im Protokoll](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#resource-discovery)
  - Ergebnis: Die Demo ändert die Session-Ansicht und rendert eine lokale React-Komponente. Im Zielhost sind `resources/read` zum Abruf des View-HTML und `tools/call` zwei eigene Vorgänge. Der Host kann das HTML vorab abrufen. Damit die View eigenständig startet, muss sie ohne Ergebnis des Einstiegstools bedienbar sein.
- `F10` [ermittelt] Wie nimmt der Creator bestehende Oberflächen auf?
  - Quelle / Suchbereich: [App-Einstieg](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/App.tsx#L11-L14) · [Fester Katalog](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/data/mockData.ts#L10-L41) · [Seitendarstellung](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/SidebarCatalog.tsx#L144-L152) · [MCP-Apps-Referenz](mcp-apps-referenz.md#camunda-cockpit-und-vorhandene-web-oberflächen)
  - Ergebnis: Das Sample stellt einen im Code festgelegten Katalog dar. Creator, Import und Erzeugung von MCP-App-Hüllen fehlen. Für eine bestehende Web-Oberfläche setzt eine Hülle voraus, dass die Oberfläche eingebettet werden kann und den erforderlichen Datenaustausch unterstützt.
- `F11` [ermittelt] Wie erkennt und öffnet der Chat im Sample eine passende App?
  - Quelle / Suchbereich: [Stichwortregeln](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L27-L59) · [Öffnen in der aktiven Session](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/InteractivePrototypeView.tsx#L128-L175) · [Wiederverwendung einer App-ID](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L186-L225)
  - Ergebnis: Priorisierte Stichwortregeln wählen eine feste App-ID, die der Host öffnet oder fokussiert. Deshalb wird auch eine fachliche Frage mit „Camunda-Prozessinstanz“ als Öffnungswunsch behandelt. Mehrere Treffer, verfügbare Server und Berechtigungen löst die Demo nicht auf.
- `F12` [nicht ermittelbar] Funktionieren Start und Kontextübergabe einer echten MCP-View im Vue-Zielhost?
  - Quelle / Suchbereich: Quellensuche im Arbeitsbereich und [Frontend-Umsetzungsplan zum Machbarkeitsnachweis](../frontend/umsetzungsplan.md#folgepaket-mit-einer-echten-mcp-app).
  - Ursache: Der dokumentierte Nachweis im Vue-Host steht aus. Zu prüfen sind der Start aus Sidebar und Chat, die Einbettung per Sandbox-Proxy und AppBridge, die Zuordnung zur berechtigten Verbindung und die Übergabe von `DEMO-001` aus der Quellplatzierung an den nächsten Chat-Schritt derselben Session. Die React-Demo verwendet lokale Daten und Session-Zustand.
- `F13` [nicht ermittelbar] Kann der Agent die vorhandene Cockpit-Ansicht über ein App-Tool steuern?
  - Quelle / Suchbereich: Camunda-Entwicklungsumgebung mit Keycloak, die in dieser Umgebung verfügbaren Cockpit-Schnittstellen und der [App-Tool-Aufruf im MCP-Apps-Entwurf](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx#app-provided-tools).
  - Ursache: `select_instance` ist für die Skybridge-Testansicht geplant. Für die vorhandene Cockpit-Ansicht steht der Nachweis eines unterstützten Integrationspunkts für eingehende Aufrufe aus. `F4` prüft die Gegenrichtung von Cockpit zum Chat.
  - Nachweis: Die ID einer berechtigten Testinstanz als Argument an das App-Tool übergeben. Festhalten, welche Schnittstelle den Aufruf entgegennimmt, ob die reale Cockpit-Ansicht die Instanz sichtbar auswählt und welches Tool-Ergebnis der Host erhält. [Prüfablauf im Frontend-Umsetzungsplan](../frontend/umsetzungsplan.md#offene-prüfaufgabe-zur-camunda-steuerung)

## Entwicklungswerkzeuge

- Für den Entwurf und die Implementierung eines MCP-Servers kommt Anthropics `mcp-builder` infrage. [Anthropic Skills](https://github.com/anthropics/skills/blob/main/skills/mcp-builder/SKILL.md)
- Für interaktive MCP-Apps steht das `mcp-apps`-Plugin des MCP-Apps-SDKs für Claude Code bereit. `create-mcp-app` eignet sich für eine neue App, `add-app-to-server` für eine Oberfläche an einem vorhandenen MCP-Server und `convert-web-app` für eine bestehende Web-App. [MCP Apps Agent Skills](https://apps.extensions.modelcontextprotocol.io/api/documents/agent-skills.html)
- Für eine App-View, die als einzelne HTML-Datei ausgeliefert werden soll, `vite-plugin-singlefile` prüfen. Das Plugin bindet JavaScript und CSS ein. Weitere Assets und die Einbettung im Host mit dem resultierenden Build testen. [vite-plugin-singlefile](https://github.com/richardtallent/vite-plugin-singlefile)
