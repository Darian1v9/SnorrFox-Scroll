# SnorrFox Scroll

Scroll-Landingpage für SnorrFox: ein ganzer Jagdtag als eine durchgehende Kamerafahrt, von der Ankunft im Dunkeln bis zum Ofen in der Lodge. Gebaut mit dem Skill scroll-craft.

## Aufbau

- `index.html` – die Seite (Markup, Styles, Jagdtagebuch, DE/EN-Texte)
- `scrollcraft.js`, `scrollcraft.css` – Scroll-Engine (nicht anpassen, nur über Tokens thematisieren)
- `assets/` – Clips (`legN.mp4` Desktop, `legN-m.mp4` Handy), Poster (`pN.webp`), Logo
- `fonts/` – Archivo und Source Serif 4, selbst gehostet (keine Google-Fonts-Einbindung, DSGVO)
- `BRIEF.md` – Briefing, Gefühlskurve, Höhepunkt, Signature Move

## Lokal ansehen

Die Clips brauchen einen Webserver (nicht per Doppelklick öffnen):

```bash
npx serve .
# oder
python3 -m http.server 8000
```

## Mit der Suche verknüpfen

„Revier finden“ zeigt bis zur Verknüpfung nur die zusammengestellte Suche. In `index.html` die Zeile

```js
var SEARCH_URL = '';
```

auf die Suchseite der Plattform setzen. Übergeben werden die Parameter `lang`, `jagdart`, `wildart`, `personen`, `unterkunft`.

## GitHub Pages

Settings → Pages → Branch `main`, Ordner `/ (root)`. Die Seite ist danach unter `https://darian1v9.github.io/SnorrFox-Scroll/` erreichbar.
