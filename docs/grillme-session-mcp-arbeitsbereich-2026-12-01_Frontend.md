# Entscheidungsbaum
**Thema:** Frontend – Layout, Design und Bedienung
**Fragerunde:** 11
**Sitzungsstatus:** pausiert

## Aktuelle Frontier
- `D2` [offen]: Was soll beim Ablegen einer App auf einem belegten Rasterplatz passieren?
- `D3` [offen]: Welche Größenänderungen soll das Raster im ersten Prototyp anbieten?
- `D4` [offen]: Welche Browser und Eingabearten sollen für den ersten Prototyp unterstützt und getestet werden?

## Entscheidungsbaum
- `D1` [geklärt] In welcher Reihenfolge wird die bedienbare Oberfläche aufgebaut?
  - Ergebnis: Zuerst die startbare Vue-Oberfläche mit Hello World, dann das Raster mit drei Spalten und zwei Reihen, anschließend eine Session mit sichtbarem Raster und danach die Sidebar mit der per Drag-and-drop platzierbaren Demo-App. Bereiche können mehrere Felder belegen, etwa der Chat über die ganze untere Reihe.
  - Folgefragen:
    - `D2` [offen] Was soll beim Ablegen einer App auf einem belegten Rasterplatz passieren?
      - Gilt, wenn: Der Prototyp platziert Apps per Drag-and-drop im Raster.
    - `D3` [offen] Welche Größenänderungen soll das Raster im ersten Prototyp anbieten?
      - Gilt, wenn: Das Raster soll Bereiche über mehrere Felder darstellen können.
    - `D4` [offen] Welche Browser und Eingabearten sollen für den ersten Prototyp unterstützt und getestet werden?
      - Gilt, wenn: Das Raster und seine Bedienung sollen im Browser geprüft werden.

## Fakten
- `F1` [ermittelt] Nuxt UI bietet Chat-Komponenten und unterstützt Vue mit Vite.
  - Quelle / Suchbereich: https://ui.nuxt.com/docs/getting-started/installation/vue und https://ui.nuxt.com/templates/chat
  - Ergebnis: `UChatPrompt` und `UChatMessages` sind Kandidaten für Eingabe und Verlauf in der Chat-Kachel.
