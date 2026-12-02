# Entscheidungsbaum
**Thema:** MCP-Integration – Server, App-Host und Camunda
**Fragerunde:** 12
**Sitzungsstatus:** läuft

Technische Grundlage für die nächste Grilling-Runde. [MCP-Apps-Referenz](mcp-apps-referenz.md)

## Aktuelle Frontier

- `D11` [offen]: Soll eine neue App-Platzierung die UI-Ressource direkt laden oder das Start-Tool aufrufen?
- `D12` [offen]: Soll der Creator vorhandene MCP-Apps katalogisieren oder auch Grundgerüste für MCP-Apps erzeugen?
- `D13` [offen]: Wie ordnet der Host eine im Chat erkannte Absicht einer verfügbaren MCP-App zu?
- **Prüfaufgabe `F13` [offen].** Kann der Agent über ein App-Tool in Camunda Cockpit eine Prozessinstanz gezielt auswählen? [Prüfablauf](../frontend/umsetzungsplan.md#offene-prüfaufgabe-zur-steuerung-von-camunda-cockpit)
- **Prüfaufgabe `F14` [offen].** Wie erhält der Vue-Host die UI-Daten zu einem OpenCode-Aufruf, und wie bleiben Berechtigungen und MCP-Verbindungen pro Session wirksam? [OpenCode-Anforderungen](../architektur/opencode-integration.md#chat-mcp-view-und-tools-in-derselben-session)
- **Prüfaufgabe `F15` [offen].** Wie bietet der Adapter OpenCode die App-Tools der geöffneten MCP-View an und liefert Ergebnisse in dieselbe OpenCode-Session zurück? [OpenCode-Abnahme](../architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode)

## Entscheidungsbaum
- `D1` [geklärt] Wie werden MCP-Verbindungen einer Zusammenstellung zugeordnet?
  - Antwortoptionen:
    - Auswahl pro Zusammenstellung (Empfohlen). Die MCP-Verbindungen werden zentral konfiguriert und je Zusammenstellung ausgewählt.
    - Alle MCP-Verbindungen. Jede Zusammenstellung nutzt alle konfigurierten MCP-Verbindungen.
    - Freitext
  - Ergebnis: MCP-Verbindungen werden zentral konfiguriert und je Zusammenstellung ausgewählt.
  - Folgefragen:
    - `D2` [geklärt] Sind MCP-Verbindungen beim Anlegen Pflicht oder optional?
      - Gilt, wenn: MCP-Verbindungen können je Zusammenstellung ausgewählt werden.
      - Antwortoptionen:
        - Pflicht.
        - Optional.
        - Freitext
      - Ergebnis: MCP-Verbindungen sind für Zusammenstellungen und Sessions optional.
    - `D3` [geklärt] Welche Angaben gehören in die zentrale Konfiguration einer MCP-Verbindung?
      - Gilt, wenn: MCP-Verbindungen werden zentral konfiguriert.
      - Antwortoptionen:
        - Nur eine URL.
        - URL und Zusatzangaben wie Anzeigename oder Beschreibung.
        - Freitext
      - Ergebnis: Die Konfiguration enthält eine URL und Zusatzangaben wie Anzeigename oder Beschreibung.
      - Folgefragen:
        - `D4` [geklärt] Welche Zusatzangaben zur URL sind beim Anlegen einer MCP-Verbindung Pflicht?
          - Gilt, wenn: Die MCP-Verbindung enthält Zusatzangaben.
          - Antwortoptionen:
            1. Anzeigename ist Pflicht (Empfohlen). Ein eigener Name macht Verbindungen zu verschiedenen Umgebungen mit ähnlichen URLs unterscheidbar. Die Beschreibung ist optional.
            2. Zusatzangaben sind optional. Der Host kann einen Namen aus dem Hostnamen der URL oder aus Serverdaten vorschlagen.
            3. Freitext
          - Ergebnis: Beim Anlegen sind URL und Anzeigename Pflicht. Die Beschreibung ist optional.
    - `D5` [geklärt] Darf eine MCP-Verbindung mehreren Zusammenstellungen zugeordnet werden?
      - Gilt, wenn: Zusammenstellungen verwenden zentral konfigurierte MCP-Verbindungen.
      - Antwortoptionen:
        - In mehreren Zusammenstellungen nutzbar.
        - Exklusiv einer Zusammenstellung zugeordnet.
        - Freitext
      - Ergebnis: Eine MCP-Verbindung kann in mehreren Zusammenstellungen verwendet werden.
      - Folgefragen:
        - `D6` [geklärt] Welche Änderungen an einer zentralen MCP-Verbindung sollen für bereits bestehende Sessions gelten?
          - Gilt, wenn: Mehrere Zusammenstellungen oder Sessions können dieselbe MCP-Verbindung verwenden.
          - Ausgangspunkt: Die Session hat ihre eigene Auswahl von MCP-Verbindungen. In beiden Vorschlägen gelten zentrale Änderungen an Anzeigename und Beschreibung sofort. Eine zentrale Deaktivierung sperrt weitere Aufrufe auch in bestehenden Sessions. [Architekturentscheidungen D2 und D3](../architektur/entscheidungsbaum.md#entscheidungsbaum)
          - Antwortoptionen:
            1. Neue URL pro Session bestätigen (Empfohlen). Bestehende Sessions übernehmen eine neue URL erst nach Bestätigung. Das macht einen Wechsel etwa von Entwicklung zu Test vor dem nächsten Aufruf sichtbar.
            2. Neue URL zentral übernehmen. Eine zentral bestätigte URL-Änderung derselben MCP-Verbindung gilt für alle zugeordneten Sessions. Das spart eine erneute Bestätigung in jeder Session.
            3. Freitext
          - Ergebnis: Eine zentral bestätigte URL-Änderung derselben MCP-Verbindung gilt für alle zugeordneten Sessions. Zentrale Änderungen an Anzeigename und Beschreibung gelten sofort. Eine zentrale Deaktivierung sperrt weitere Aufrufe auch in bestehenden Sessions.
    - `D7` [geklärt] Wie gelangt die in einer App-Platzierung gewählte Prozessinstanz in den Chat-Kontext?
      - Gilt, wenn: Die Zusammenstellung für die Camunda-Analyse verwendet Apps und eine auswählbare MCP-Verbindung für die Logs.
      - Antwortoptionen:
        - Automatisch (Empfohlen). Der Host übernimmt die gemeldete Auswahl in den Chat-Kontext.
        - Nach Bestätigung. Der Host übernimmt die Auswahl auf ausdrückliche Aktion.
        - Freitext
      - Ergebnis: Die aktuelle Auswahl soll automatisch als Chat-Kontext bereitstehen. Ob und wie Camunda Cockpit sie melden kann, wird bei der Integration überprüft.
      - Folgefragen:
        - `D8` [geklärt] Welche Prozessinstanz gilt im Chat-Kontext, wenn mehrere App-Platzierungen Auswahlen liefern oder der Nutzer eine Auswahl aufhebt?
          - Gilt, wenn: Auswahlen gelangen automatisch in den Chat-Kontext der Session.
          - Prüffall: In App-Platzierung A wird Prozessinstanz 1 gewählt, danach in App-Platzierung B Prozessinstanz 2. Anschließend schließt der Nutzer App-Platzierung B. Der Host ordnet jede Meldung ihrer Session und App-Platzierung zu. Die MCP-View meldet, ob die Auswahl neu getroffen oder beim Laden wiederhergestellt wurde.
          - Antwortoptionen:
            1. Letzte Auswahl, danach leer (Empfohlen). Eine bewusste Auswahl gilt sofort im Chat-Kontext. Wird sie aufgehoben oder ihre App-Platzierung geschlossen, wartet der Chat auf eine neue Auswahl. Eine Folgefrage nach dem Schließen von App-Platzierung B braucht im Prüffall eine neue Auswahl.
            2. Auf frühere Auswahl zurückfallen. Der Chat zeigt und verwendet nach dem Schließen von App-Platzierung B die jüngste Auswahl einer anderen geöffneten App-Platzierung, im Prüffall Prozessinstanz 1.
            3. Freitext
          - Ergebnis: Die letzte bewusst gewählte Prozessinstanz gilt sofort im Chat-Kontext der Session. Wird diese Auswahl aufgehoben oder ihre App-Platzierung geschlossen, leert der Host den Chat-Kontext bis zur nächsten bewussten Auswahl.
        - `D9` [gesperrt durch: F3, F4] Wie soll Camunda Cockpit eingebunden werden, damit sowohl das Login als auch die Auswahl der Prozessinstanz funktionieren?
          - Gilt, wenn: Die Auswahl in Camunda Cockpit soll automatisch in den Chat-Kontext gelangen.
        - `D10` [gesperrt durch: F5] Wie soll der Chat Log-Daten für eine ausgewählte Prozessinstanz abrufen?
          - Gilt, wenn: Der Chat verwendet eine ausgewählte Prozessinstanz zur Log-Analyse.
    - `D11` [offen] Soll eine neue App-Platzierung die UI-Ressource direkt laden oder das Start-Tool aufrufen?
      - Gilt, wenn: Die MCP-Integration umfasst eine erste MCP-App, die sich auf der Arbeitsfläche öffnen lässt.
      - Ausgangspunkt: Der Host unterscheidet eine neue App-Platzierung aus der Sidebar von Fokuswechsel und Wiederherstellung. Die MCP-Test-App verwendet für beide Einstiege ein lesendes Start-Tool. Die Frage betrifft die allgemeine Startregel für MCP-Apps im Arbeitsbereich. [Frontend-Umsetzungsplan](../frontend/umsetzungsplan.md#folgepaket-mit-einer-echten-mcp-app)
      - Prüffall: Der MCP-Server stellt für die Instanzauswahl eine UI-Ressource bereit. Die MCP-View kann mit einem Suchdialog beginnen und erst bei der Suche Prozessinstanzen laden. Benötigt die MCP-View eine Prozessinstanzliste aus dem Tool-Ergebnis des Start-Tools, übergibt der Host diese Daten nach der Initialisierung. [Ressourcensuche](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#resource-discovery) · [Datenübergabe](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#data-passing)
      - Antwortoptionen:
        1. UI-Ressource direkt laden (Empfohlen). Der Host lädt die UI-Ressource in der Sandbox. Die MCP-View startet eigenständig und kann nach einer Nutzeraktion Daten laden. Die App-Platzierung ist damit eine Layout-Aktion.
        2. Lesendes Start-Tool je MCP-App erlauben. Bei einer neuen App-Platzierung darf der Host das für die MCP-App hinterlegte und geprüfte Start-Tool ausführen. Die MCP-View erhält ihre Startdaten aus dem Tool-Ergebnis. Der Host braucht dafür je MCP-App eine Freigabe und muss einen fehlgeschlagenen Start anzeigen können.
        3. Freitext
    - `D12` [offen] Soll der Creator vorhandene MCP-Apps katalogisieren oder auch Grundgerüste für MCP-Apps erzeugen?
      - Gilt, wenn: Der Creator soll zusätzliche Apps für den Arbeitsbereich verfügbar machen.
      - Prüffall: Für eine MCP-App zur Instanzauswahl referenziert der Katalogeintrag die MCP-Verbindung und die UI-Ressource. Für eine vorhandene Weboberfläche kann ein Grundgerüst den HTML-Build, die Registrierung des Server-Tools und der UI-Ressource sowie die Bridge vorbereiten. Bei Camunda Cockpit brauchen Keycloak-Login und die Weitergabe der tatsächlichen Auswahl die Nachweise aus `F3` und `F4`. [MCP-Apps-Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html) · [MCP-Apps-Referenz](mcp-apps-referenz.md#camunda-cockpit-und-vorhandene-web-oberflächen)
      - Antwortoptionen:
        1. Vorhandene MCP-Apps katalogisieren (Empfohlen). Der Creator nimmt bereits angebundene und im Host geprüfte MCP-Apps in den App-Katalog auf. Das Team kann die erste MCP-App mit den vorhandenen SDK-Werkzeugen vorbereiten.
        2. Zusätzlich Grundgerüste für MCP-Apps erzeugen. Der Creator erzeugt für unterstützte Weboberflächen ein bearbeitbares Grundgerüst mit Server-Tool, UI-Ressource und Bridge. Damit eine Session die MCP-App verwenden kann, braucht sie einen Build und eine Registrierung auf einem erreichbaren MCP-Server. Einbettung, Anmeldung und Auswahlübergabe sind je MCP-App zu prüfen.
        3. Freitext
    - `D13` [offen] Wie ordnet der Host eine im Chat erkannte Absicht einer verfügbaren MCP-App zu?
      - Gilt, wenn: Zentral konfigurierte MCP-Verbindungen werden je Zusammenstellung ausgewählt und der Host soll für eine Anfrage eine passende MCP-App in der aktiven Session öffnen.
      - Zielbild: Bei „Ich möchte eine Camunda-Prozessinstanz auswählen“ erkennt der Chat die gewünschte Aktion. Der Host ermittelt den passenden Katalogeintrag anhand der verfügbaren MCP-Verbindungen der aktiven Session. Eine vorhandene App-Platzierung wird wiederverwendet.
      - Prüffall: „Warum ist diese Camunda-Prozessinstanz fehlgeschlagen?“ ist eine fachliche Frage zur Prozessinstanz im Chat-Kontext. „Ich möchte eine Camunda-Prozessinstanz auswählen“ ist ein Öffnungswunsch. Die Auswahl erfolgt in der MCP-View und gelangt nach `D7` in den Chat-Kontext.
      - Prüffall mit mehreren Treffern: Bieten zwei berechtigte MCP-Verbindungen dieselbe Instanzauswahl an, kann der Chat die Anzeigenamen aus `D4` zur Auswahl zeigen, zum Beispiel „Camunda Entwicklung“ und „Camunda Test“. Der Host prüft die gewählte MCP-Verbindung und fokussiert bei identischem Katalogeintrag und identischer MCP-Verbindung die vorhandene App-Platzierung.
      - Antwortoptionen:
        1. Fachliche Aktion im App-Katalog hinterlegen (Empfohlen). Der Chat erkennt die Aktion „Prozessinstanz auswählen“. Der Host findet passende Katalogeinträge anhand der dafür gepflegten Zuordnung. So bleibt die Auswahl auch bei ähnlichen Beschreibungen der Start-Tools überprüfbar.
        2. Passendes Start-Tool dynamisch ermitteln. Das Modell schlägt anhand der Beschreibungen ein verfügbares Start-Tool mit Sichtbarkeit für das Modell vor. Der Host ordnet es über die MCP-Verbindung dem Katalogeintrag zu. Neue MCP-Apps können mit weniger manuell gepflegten Zuordnungen hinzukommen. Ähnliche Beschreibungen erschweren die eindeutige Auswahl.
        3. Freitext
      - In beiden Vorschlägen prüft der Host MCP-Verbindung und Berechtigung für die aktive Session. Bei einem Treffer öffnet oder fokussiert er die App-Platzierung. Bei mehreren zulässigen Treffern zeigt der Chat eine Auswahl. Fehlt ein Treffer, meldet der Host, dass die MCP-App in dieser Session nicht verfügbar ist.
      - Darstellung und Platzierung im [Frontend-Entscheidungsbaum](../frontend/entscheidungsbaum.md#entscheidungsbaum).

## Fakten
- `F1` [ermittelt] MCP Apps können ein Server-Tool mit einer UI-Ressource verknüpfen.
  - Quelle / Suchbereich: https://apps.extensions.modelcontextprotocol.io/api/documents/overview.html
  - Ergebnis: Die `ui://`-URI bezeichnet die UI-Ressource auf einem MCP-Server. `appId` identifiziert den Katalogeintrag im Arbeitsbereich. Die MCP-View kann mit dem Host kommunizieren und zu dessen Chat-Kontext beitragen.
- `F2` [ermittelt] AppBridge unterstützt die Kommunikation eines MCP-Apps-Hosts.
  - Quelle / Suchbereich: https://apps.extensions.modelcontextprotocol.io/api/classes/app-bridge.AppBridge.html und https://github.com/modelcontextprotocol/ext-apps/tree/main/examples/basic-host
  - Ergebnis: Der Referenz-Host zeigt die Einbettung einer MCP-View in einer Sandbox und die Vermittlung ihrer Nachrichten.
- `F3` [nicht ermittelbar] Lässt sich Camunda Cockpit in der konkreten Entwicklungsumgebung mit Keycloak-Login einbetten?
  - Quelle / Suchbereich: Bisheriger Chat und noch ausstehender Test in der Camunda-Entwicklungsumgebung.
  - Ursache: Keycloak ist als Login genannt. Ob die Einbettung mit der tatsächlichen Konfiguration und den Zielbrowsern funktioniert, wurde noch nicht geprüft.
  - Blockiert: `D9`
- `F4` [nicht ermittelbar] Kann Camunda Cockpit die ausgewählte Prozessinstanz an den Host übergeben?
  - Quelle / Suchbereich: Bisheriger Chat und noch ausstehende Prüfung der Einbettung von Camunda Cockpit.
  - Ursache: Der Nachweis einer Schnittstelle von Camunda Cockpit zum Host für die Auswahl steht aus.
  - Blockiert: `D9`
- `F5` [nicht ermittelbar] Welche Server-Tools oder Ressourcen stellt der vorgesehene MCP-Server für Logs bereit?
  - Quelle / Suchbereich: Bisheriger Chat und noch nicht vorliegende Schnittstelleninformationen zum MCP-Server für Logs.
  - Ursache: Die Schnittstelle des MCP-Servers und die Such- oder Filtermöglichkeiten für Prozessinstanzen wurden noch nicht geprüft.
  - Blockiert: `D10`
- `F6` [ermittelt] Welche Verbindungsdaten erfasst und prüft das Frontend-Sample?
  - Quelle / Suchbereich: Einstellungen und Typen im Sample bei `ef6c609`. [App- und Session-Typen](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/types/workspace.ts#L3-L18) · [MCP-Initialisierung](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle#initialization)
  - Ergebnis: Das Sample enthält feste Katalogeinträge mit `appId` und weiteren Metadaten. Ein Modell oder Formular für MCP-Verbindungen fehlt. Ein MCP-Server kann nach erfolgreicher Initialisierung einen eigenen Titel und eine Beschreibung melden. Welche Angaben der Vue-Host beim Anlegen einer MCP-Verbindung verlangt, ist eine Produktentscheidung.
- `F7` [ermittelt] Welche MCP-Verbindungen übernimmt eine Session und welche Änderungen gelten nachträglich?
  - Quelle / Suchbereich: [Demo-Sessions](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/data/mockData.ts#L269-L306) · [Zustandsverwaltung](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/InteractivePrototypeView.tsx#L57-L109) · [Architekturentscheidungen D2 und D3](../architektur/entscheidungsbaum.md#entscheidungsbaum)
  - Ergebnis: Das Sample erzeugt Sessions aus Beispieldaten und hält sie im React-Zustand. Eine zentrale Konfiguration für MCP-Verbindungen fehlt. Für den Vue-Host ist die unabhängige Kopie der Zusammenstellung bereits beschlossen. `D6` betrifft die zentralen MCP-Verbindungen, auf die eine Session verweist.
- `F8` [ermittelt] Wie verwaltet das Sample die Prozessinstanz für den Chat und wie geht es mit konkurrierenden Meldungen um?
  - Quelle / Suchbereich: [Auswahl und Schließen](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L230-L277) · [Kontext im Chat entfernen](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/InteractivePrototypeView.tsx#L628-L645) · [Demo-Antwort](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L283-L336) · [Kontextmeldung in MCP Apps](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#requests-view--host)
  - Ergebnis: Die Auswahl in der App-Platzierung für Prozessinstanzen ersetzt die Prozessinstanz-ID im Chat-Kontext der aktiven Session. Der Chat verwendet sie für die allgemeine, simulierte Antwort. Das × entfernt den Chat-Kontext. Nach dem Schließen der App-Platzierung kann der Chat im Sample die Prozessinstanz-ID weiterverwenden. Das Sample öffnet je Katalogeintrag höchstens eine App-Platzierung pro Session. MCP Apps beschreibt, wie eine MCP-View ihren Beitrag zum Chat-Kontext ersetzt. Welche Prozessinstanz-ID aus mehreren App-Platzierungen gilt, entscheidet der Host.
- `F9` [ermittelt] Was löst eine neue App-Platzierung im Sample aus?
  - Quelle / Suchbereich: [Platzierung im Session-Zustand](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L186-L225) · [Lokale Komponenten](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/WorkspaceStage.tsx#L51-L74) · [UI-Ressource im Protokoll](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx#resource-discovery)
  - Ergebnis: Das Sample ändert die Arbeitsfläche der Session und rendert eine lokale React-Komponente. Im Vue-Host sind `resources/read` zum Abruf der UI-Ressource und `tools/call` für das Start-Tool zwei eigene Vorgänge. Der Host kann das HTML vorab abrufen. Beim direkten Laden der UI-Ressource startet die MCP-View eigenständig.
- `F10` [ermittelt] Wie nimmt der Creator bestehende MCP-Apps und Weboberflächen auf?
  - Quelle / Suchbereich: [App-Einstieg](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/App.tsx#L11-L14) · [Fester App-Katalog](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/data/mockData.ts#L10-L41) · [Seitendarstellung](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/SidebarCatalog.tsx#L144-L152) · [MCP-Apps-Referenz](mcp-apps-referenz.md#camunda-cockpit-und-vorhandene-web-oberflächen)
  - Ergebnis: Das Sample stellt einen im Code festgelegten App-Katalog dar. Creator, Import und Erzeugung von Grundgerüsten für MCP-Apps fehlen. Eine bestehende Weboberfläche muss die Einbettung und den erforderlichen Datenaustausch unterstützen, damit das Grundgerüst sie verwenden kann.
- `F11` [ermittelt] Wie erkennt und öffnet der Chat im Sample eine passende App?
  - Quelle / Suchbereich: [Stichwortregeln](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L27-L59) · [Öffnen in der aktiven Session](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/components/workspace/InteractivePrototypeView.tsx#L128-L175) · [Vorhandene App-Platzierung wiederverwenden](https://github.com/sogistuvsogistuv/mcp_arbeitsbereich_frontend_sample1/blob/ef6c609484dfa45b188e250b61979b4f5b86e75b/src/logic/workspaceEngine.ts#L186-L225)
  - Ergebnis: Priorisierte Stichwortregeln bestimmen einen Katalogeintrag per `appId`. Der Host öffnet oder fokussiert die zugehörige App-Platzierung. Deshalb behandelt das Sample auch eine fachliche Frage mit „Camunda-Prozessinstanz“ als Öffnungswunsch. Für mehrere Treffer, verfügbare MCP-Verbindungen und Berechtigungen fehlen Regeln im Sample.
- `F12` [nicht ermittelbar] Funktionieren Start und Kontextübergabe einer echten MCP-View im Vue-Zielhost?
  - Quelle / Suchbereich: Quellensuche im Arbeitsbereich und [Frontend-Umsetzungsplan zum Machbarkeitsnachweis](../frontend/umsetzungsplan.md#folgepaket-mit-einer-echten-mcp-app).
  - Ursache: Der Nachweis im Vue-Host steht aus. Zu prüfen sind der Start der MCP-Test-App aus Sidebar und Chat, die Einbettung per Sandbox-Proxy und AppBridge, die Zuordnung zur berechtigten MCP-Verbindung und die Übernahme von `DEMO-001` in den Chat-Kontext der Session, zu der die App-Platzierung gehört. Das React-Sample verwendet lokale Beispieldaten und Session-Zustand.
- `F13` [nicht ermittelbar] Kann der Agent Camunda Cockpit über ein App-Tool steuern?
  - Quelle / Suchbereich: Camunda-Entwicklungsumgebung mit Keycloak, die Schnittstellen von Camunda Cockpit in dieser Umgebung und der [App-Tool-Aufruf im MCP-Apps-Entwurf](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx#app-provided-tools).
  - Ursache: `select_instance` ist für die MCP-Test-App geplant. Für Camunda Cockpit steht der Nachweis einer Schnittstelle für eingehende Aufrufe aus. `F4` prüft die Gegenrichtung von Camunda Cockpit zum Chat-Kontext.
  - Nachweis: Die ID einer berechtigten Prozessinstanz aus der Camunda-Entwicklungsumgebung an das App-Tool übergeben. Festhalten, welche Schnittstelle den Aufruf entgegennimmt, ob Camunda Cockpit die Prozessinstanz sichtbar auswählt und welches Tool-Ergebnis der Host erhält. [Prüfablauf im Frontend-Umsetzungsplan](../frontend/umsetzungsplan.md#offene-prüfaufgabe-zur-steuerung-von-camunda-cockpit)

- `F14` [nicht ermittelbar] Öffnet der Vue-Host eine MCP-App aus einem Start-Tool-Aufruf in derselben OpenCode-Session?
  - In OpenCode #10884 ist der Ablauf für gepatchtes OpenCode und OpenChamber beschrieben. Die veröffentlichte Version v2.4.3 bietet keinen entsprechenden MCP-HTTP-Endpunkt für UI-Ressourcenabruf und Folgeaufrufe auf OpenCodes bestehender MCP-Verbindung. [Stand und Quellen der OpenCode-Integration](../architektur/opencode-integration.md#was-wir-aus-opencode-10884-übernehmen-können)
  - Mit der Zielversion UI-Fähigkeit, Aufruf-ID, MCP-Verbindung, Tool- und Ergebnis-Metadaten sowie den berechtigten Zugriff auf die UI-Ressource und Server-Tools nachweisen. Bei zwei Sessions mit verschiedenen Freigaben prüfen, welche Tools OpenCode dem Modell anbietet und welche Aufrufe ausgeführt werden. Bei einer Ablehnung darf der MCP-Server den Aufruf nicht erhalten. Für die eigene MCP-Test-App kommt eine lokale Vermittlung infrage. [Nachweis mit der eigenen MCP-Test-App](../architektur/opencode-integration.md#nachweis-mit-der-eigenen-mcp-test-app)
- `F15` [nicht ermittelbar] Kann der Agent in OpenCode ein App-Tool der geöffneten MCP-View in seiner Session aufrufen?
  - Der MCP-Apps-Entwurf beschreibt die Verbindung vom Host zur MCP-View. Offen ist die Anbindung an OpenCode samt Angebot der App-Tools pro Session und Rückgabe an den wartenden Modell-Tool-Aufruf. [App-Tools im MCP-Apps-Entwurf](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx#app-provided-tools) · [App-Tool-Aufrufe im Frontend-Plan](../frontend/umsetzungsplan.md#app-tool-aufrufe-an-die-geöffnete-mcp-view-weiterleiten)
  - In OpenCode `DEMO-001` auswählen lassen und das Ergebnis bis zur MCP-View und zurück prüfen. In einer zweiten Session eine eigene App-Platzierung öffnen. Beim Schließen der ersten App-Platzierung Tool-Angebot und Ablehnung eines verspäteten Aufrufs prüfen. Die zweite App-Platzierung darf durch den Aufruf keine Auswahl erhalten. [OpenCode-Abnahme](../architektur/opencode-integration.md#verbindliche-abnahme-mit-opencode)

## Entwicklungswerkzeuge

- Für den Entwurf und die Implementierung eines MCP-Servers kommt Anthropics `mcp-builder` infrage. [Anthropic Skills](https://github.com/anthropics/skills/blob/main/skills/mcp-builder/SKILL.md)
- Für MCP-Apps steht das `mcp-apps`-Plugin des MCP Apps SDK für Claude Code bereit. `create-mcp-app` eignet sich für eine neue MCP-App, `add-app-to-server` für eine MCP-View an einem vorhandenen MCP-Server und `convert-web-app` für die Anpassung einer bestehenden Weboberfläche. [MCP Apps Agent Skills](https://apps.extensions.modelcontextprotocol.io/api/documents/agent-skills.html)
- Für eine MCP-View, die als einzelne HTML-Datei ausgeliefert werden soll, `vite-plugin-singlefile` prüfen. Das Plugin bindet JavaScript und CSS ein. Weitere Assets und die Einbettung im Host mit dem resultierenden Build testen. [vite-plugin-singlefile](https://github.com/richardtallent/vite-plugin-singlefile)
