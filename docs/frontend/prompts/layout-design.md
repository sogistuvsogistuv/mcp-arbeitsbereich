# Design-Prompt für die Anordnung von Apps und Chat

Kopiere den folgenden Prompt. Setze `ANZAHL` auf `2`, `3` oder `4`, je nachdem, wie viele Entwürfe du vergleichen möchtest.

---

Entwirf **genau `ANZAHL = 3` eigenständige Layoutvarianten** für einen MCP-Arbeitsbereich mit Vue 3, TypeScript und Vite. Das Ergebnis dient dazu, eine Anordnung für den ersten Prototyp auszuwählen. Verwende für alle Varianten dieselben Inhalte, dieselbe visuelle Sprache und denselben Bedienablauf, damit sich ihre Anordnung direkt vergleichen lässt.

## Zentrale Designfrage

**Wie kann ich eine weitere App öffnen, wenn eine große MCP-App bereits fast den gesamten App-Bereich braucht und der Chat unten sichtbar und lesbar bleiben soll?**

Der bisherige Entwurf hat drei Spalten und zwei Reihen. Eine App kann mehrere Felder belegen. Im Engpass belegt die große App vier von sechs Feldern. Die zwei übrigen Felder unten links braucht der Chat, damit Verlauf und Eingabe noch lesbar sind. Für eine weitere App bleibt kein freies Feld. Zeige für jede Variante genau, wo die zusätzliche App erscheint und wie ich zur großen App zurückkomme. Beurteile feste Platzhalter im normalen Betrieb und temporäre Platzierungshilfen beim Ziehen oder Hinzufügen.

## Produkt und Bedienung

- Ein Arbeitsbereich enthält den KI-Chat und sichtbare Apps. Eine benannte Zusammenstellung dient als Vorlage für mehrere eigenständige Sessions. Änderungen an der Arbeitsfläche gelten zunächst in der aktiven Session.
- Der Chat bleibt unten sichtbar. Eingabe und ein lesbarer Ausschnitt des Chatverlaufs bleiben auch beim Scrollen in der App, beim Öffnen einer weiteren App und auf einem kleineren Bildschirm erreichbar. Gib an, welcher Bereich jeweils scrollt und wie die Höhe des Chats festgelegt wird.
- Die Sidebar zeigt den App-Katalog. Zeige den manuellen Einstieg, etwa per Drag-and-drop oder über „App hinzufügen“, und eine gleichwertige Bedienung per Tastatur.
- Bei „Ich möchte eine Camunda-Prozessinstanz auswählen“ erkennt der Chat die Absicht. Der Host öffnet die MCP-App zur Instanzauswahl oder fokussiert die vorhandene App-Platzierung in der aktiven Session. Die Person wählt die Prozessinstanz in der MCP-View. Die Auswahl geht anschließend in den Chat-Kontext ein.
- Gehe von testbaren Mindestmaßen für Breite und Höhe pro App aus. Gib die angenommenen Maße an und zeige, wie Inhalte, Auswahl und Benutzbarkeit beim Wechsel zwischen Apps erhalten bleiben.

## Vergleichsszenario

1. Öffne eine Session mit sichtbarem Chat am unteren Rand. Zeige, welche Platzierungshinweise die Oberfläche vor und während des Hinzufügens anzeigt.
2. Gib die obige Camunda-Anfrage in den Chat ein. Die MCP-View braucht Platz für Prozessliste, Filter und Detailbereich. Wähle die Beispielinstanz `DEMO-001` und mache den Chat-Kontext erkennbar.
3. Öffne zusätzlich „Logs“. Zeige die App-Platzierungen direkt nach dem Öffnen, den Wechsel zurück zur MCP-View für die Instanzauswahl und den Weg, beide gleichzeitig zu sehen, sofern die Mindestgrößen der Variante es erlauben. Mache den Ausweichweg bei Platzmangel deutlich.
4. Wiederhole den Engpass bei einem kleineren Fenster. Verwende als gemeinsame Vergleichsflächen `1440 × 900` und `1024 × 768` CSS-Pixel. Beschreibe kurz das Verhalten bei `390 × 844` CSS-Pixeln.

## Erwartete Ausgabe

- Liefere pro Variante benannte Wireframes für den Desktop vor und nach dem Öffnen von „Logs“ sowie für die kleinere Fenstergröße nach dem Öffnen. Markiere Chat, aktive App-Platzierung, App-Wechsel und App-Katalog.
- Unterscheide die Varianten durch ihren Umgang mit Platzmangel. Prüfe zum Beispiel ein Raster mit Überlauf, einen großen App-Bereich mit Tabs oder eine flexible geteilte Ansicht mit einer weiteren App-Ebene. Leite daraus so viele unterschiedliche Varianten ab, wie `ANZAHL` vorgibt.
- Erkläre pro Variante die Platzierungsregel, den Fallback bei unterschrittener Mindestgröße, das Verhalten auf schmalen Fenstern und die Tastaturbedienung. Zeige, welche Aktion die zweite App öffnet und welche Aktion wieder zur ersten führt.
- Schließe mit einer Vergleichstabelle für gleichzeitige Sichtbarkeit, Bedienbarkeit großer Apps, Chat-Lesbarkeit, Aufwand für den App-Wechsel und Implementierungsaufwand. Empfiehl eine Variante für den Prototyp und begründe die Wahl anhand des Engpasses.
