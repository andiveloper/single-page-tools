# AGENTS.md

Sammlung kleiner Werkzeuge, jedes in genau einer HTML-Datei, veröffentlicht über GitHub Pages
(<https://andiveloper.github.io/single-page-tools/>). Diese Regeln gelten für **jedes** Tool und für die Übersichtsseite.

## Aufbau

- **Ein Tool = eine Datei:** `<ordner>/index.html` mit HTML, CSS und JS zusammen. Kein Build-Schritt, kein Backend.
- **Läuft auch heruntergeladen.** Die Datei muss per Doppelklick (`file://`) genauso funktionieren wie auf GitHub Pages.
  Also keine relativen Verweise auf andere Dateien im Repo, keine Pfade, die nur auf Pages existieren.
  Externe Quellen nur, wenn das Tool ohnehin Netz braucht (z. B. Wetterdaten), und dann nur öffentliche, kostenlose APIs
  ohne Schlüssel und mit CORS. Was ohne Netz gehen kann, soll ohne Netz gehen (Inline-SVG statt Bilddateien,
  Systemschrift statt Webfonts).
- **Übersichtsseite:** Jedes neue Tool bekommt in der [`index.html`](index.html) eine Karte mit Icon, Name,
  einem Satz Beschreibung, „Öffnen“ (`href="<ordner>/"`) und Download-Knopf
  (`href="<ordner>/index.html" download="<ordner>.html"`). Außerdem eine Zeile in der Tabelle der [`README.md`](README.md).

## Design: Apple-Stil

Ziel ist immer ein sehr cleanes, sehr einfaches Design, angelehnt an Apples eigene Apps.

- **Schrift:** Systemschrift (`-apple-system, BlinkMacSystemFont, "SF Pro Text", "Helvetica Neue", "Segoe UI", Roboto, system-ui, sans-serif`).
  Große, fette Titel (34 px, wie iOS „Large Title“), sonst 15 bis 17 px.
- **Flächen:** Karten mit großen Radien (16 bis 20 px), dezente Schatten oder Milchglas (`backdrop-filter: blur()`),
  viel Weißraum, keine Rahmen, wo ein Abstand reicht.
- **Farben:** wenige, iOS-nahe Systemfarben. Hell `#f5f5f7` / `#fff` / Text `#1d1d1f`, Dunkel `#000` / `#1c1c1e` / Text `#f5f5f7`,
  Akzent Blau `#0071e3` (dunkel `#0a84ff`), Rot `#ff453a`, Gelb `#ffd60a`, Grau für Nebensächliches.
  Hell- und Dunkelmodus über `prefers-color-scheme`, sofern das Tool nicht bewusst ein festes Farbschema hat.
- **Icons:** klare, einfache Symbole, bevorzugt eigene Inline-SVGs im Stil von SF Symbols (gleichmäßige Strichstärke, runde Enden).
  Auf der Übersichtsseite hat jedes Tool eine App-Icon-Kachel (abgerundetes Quadrat mit Farbverlauf).
- **Bedienelemente:** iOS-Muster verwenden: Pillen-Knöpfe, segmentierte Umschalter, Suchfeld mit Lupe, „Bearbeiten“ oben rechts,
  „‹ Zurück“ oben links. Mindestens 44 × 44 px Tippfläche.
- **Phone first:** zuerst für das Handy im Hochformat bauen (z. B. 412 × 915), dann Tablet und Desktop (Inhalt auf ca. 560 bis 880 px begrenzen).
  Safe Areas (`env(safe-area-inset-*)`) beachten, kein waagrechter Überlauf.
- **Texte:** Deutsch, kurz, 24-Stunden-Zeit, Zahl und Einheit mit geschütztem Leerzeichen (`12&nbsp;°C`).
- `prefers-reduced-motion` respektieren.

## Navigation: Zurück-Taste muss immer funktionieren

Jedes Tool mit mehr als einer Ansicht (Liste → Detail → Vollbild, Dialoge, Einstellungen …) trägt jeden Ansichtswechsel
in den Browser-Verlauf ein:

- Beim Öffnen einer Ansicht `history.pushState({view: …}, '')`, auf `popstate` die passende Ansicht anzeigen.
- Die Zurück-Taste des Handys geht genau eine Ebene zurück. Erst auf der Startansicht des Tools verlässt sie die Seite.
- Zurück-Knöpfe in der App rufen `history.back()` auf, damit sie sich genauso verhalten wie die Taste.
- Beim Laden mit einem Zustand im Verlauf (Neuladen, Vorwärts) die richtige Ansicht wiederherstellen oder sauber auf die Startansicht gehen.
- Jede Ansicht hat eine eigene Adresse als Hash (`#/<ort>/radar` …), damit man sie als Lesezeichen speichern kann.
  Hash statt Pfad, weil die heruntergeladene Datei per `file://` läuft. Beim Öffnen einer solchen Adresse liegt die
  Startansicht darunter im Verlauf, sodass Zurück dorthin führt.

## Daten speichern

- Alles, was der Nutzer anlegt oder einstellt (Listen, Favoriten, Einstellungen), kommt in `localStorage`.
- Schlüssel mit dem Tool-Namen beginnen (`wetter-orte`, `wetter-prefs` …), damit sich Tools auf derselben Domain nicht stören.
- Als JSON speichern, beim Lesen mit `try/catch` und sinnvollen Standardwerten, falls nichts oder Kaputtes gespeichert ist.
- Kein Login, kein Server, keine Tracker.

## Arbeitsweise

- Texte, Commits und Doku auf Deutsch.
- Vor dem Push jedes Tool im Browser im Handyformat anschauen: keine JS-Fehler in der Konsole, kein Überlauf,
  Zurück-Taste durch alle Ansichten durchgespielt, Download-Datei per `file://` geöffnet.
