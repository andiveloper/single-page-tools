# Single-Page Tools

Kleine Werkzeuge, jedes in genau einer HTML-Datei.

**Öffnen: <https://andiveloper.github.io/single-page-tools/>**

## Tools

| Tool | Beschreibung |
| --- | --- |
| ⛅ [Wetter](https://andiveloper.github.io/single-page-tools/wetter/) | Vorhersage, Regenradar und Unwetterwarnungen vom DWD. |
| 📝 [Notizen](https://andiveloper.github.io/single-page-tools/notizen/) | Markdown-Notizen in Ordnern, mit Vorschau, To-dos, Versionen und ZIP-Export. Alles bleibt im Browser. |
| 🌲 [Schwarzwald-Webcams](https://andiveloper.github.io/single-page-tools/webcams/) | Aktuelle Bilder und Temperaturen aus dem Nordschwarzwald: Mummelsee, Hornisgrinde, Seibelseckle, Ruhestein und mehr. |
| 🚄 [Zug-Gucker Achern](https://andiveloper.github.io/single-page-tools/zug-gucker/) | Wann welcher Zug am Bahnhof Achern durchfährt oder hält, als Gleisgrafik und Tagesplan (bis 14. Mai 2027), mit Logbuch für Güterzüge. |
| 🥾 [Ausflüge mit Kindern](https://andiveloper.github.io/single-page-tools/wanderwege/) | Kinderfreundliche Wanderwege bis 5 km, Ausflugsziele und Museen im Umkreis von 50 km um Kappelrodeck, mit Filter für drinnen und draußen, Route und Abhaken. „Zufall“ würfelt drei Vorschläge passend zu Wetter und Jahreszeit. |
| 🐠 [Babelfisch](https://andiveloper.github.io/single-page-tools/babelfisch/) | Französisch für den Alltag (hören, lesen, sprechen, Dialoge) und Englisch für Kinder mit Bildern. Alle Wörter sind vertont, die Datei ist deshalb gut 3 MB groß. |

Auf der Übersichtsseite lassen sich die Karten umsortieren: lange drücken und ziehen. Die Reihenfolge bleibt im Browser gespeichert.

## Idee

- **Eine Datei.** Jedes Tool ist eine einzelne `index.html` in einem eigenen Ordner.
  Auf der Übersichtsseite lässt es sich herunterladen und läuft dann auch lokal, per Doppelklick im Browser.
- **Schlicht.** Cleanes Design im Apple-Stil: Systemschrift, viel Weißraum, klare Icons, Hell- und Dunkelmodus.

## Neues Tool

1. Ordner anlegen: `mein-tool/index.html`.
2. In der [`index.html`](index.html) eine neue Karte mit „Öffnen“ und Download-Knopf ergänzen.
3. In dieser README in die Tabelle eintragen.

Die verbindlichen Regeln (Design, Zurück-Taste, Speichern) stehen in [`AGENTS.md`](AGENTS.md).

GitHub Pages veröffentlicht den Stand von `main` automatisch.
