# SnorrFox Scroll

Scroll-Landingpage für SnorrFox: ein ganzer Jagdtag als eine durchgehende Kamerafahrt. Unterwegs stellt man Station für Station die Suchfilter zusammen und landet am Ende mit allem vorausgefüllt in der Revier-Suche des Prototyps. Gebaut mit dem Skill scroll-craft.

## Stationen

1. Auto: Jäger und Begleitpersonen einladen (die Sitze füllen sich)
2. Wohin und wann: Land, Jahreszeit
3. Anreise: eigenes Auto, Shuttle oder Flug + Transfer (jede Wahl spielt einen eigenen Film)
4. Unterkunft: Jagdhütte im Revier oder Unterkunft in der Nähe (eigener Film je Wahl)
5. In der Hütte: Jagdart, Waffe (eigene/Leihwaffe), Jagdführer
6. Sonnenaufgang am Hochsitz
7. Wildart per Foto
8. Trophäenklasse und Präparat
9. Abends in der Lodge: Zusammenfassung und „Die X passenden Reviere ansehen“

Das Jagdtagebuch am Rand zählt live, wie viele Reviere zur Auswahl passen (Daten aus `assets/rr-data.js`, einer Kopie von `assets/js/data.js` aus dem Prototyp).

## Aufbau

- `index.html` – die Seite (Markup, Styles, Stationen, DE/EN-Texte, Varianten-Logik)
- `scrollcraft.js`, `scrollcraft.css` – Scroll-Engine (nicht anpassen, nur über Tokens thematisieren)
- `assets/v-*.mp4` – neue Clips (Abfahrt, Anreise-Varianten, Unterkunft-Varianten, in die Hütte), `-m` = Handy
- `assets/leg2..7.mp4` – Clips ab der Pirsch bis zur Lodge
- `assets/p-*.webp`, `assets/p2..7.webp` – Poster (erstes Bild des jeweiligen Clips)
- `assets/wild/` – Wildfotos aus dem Prototyp
- `assets/rr-data.js` – Angebotsdaten (Kopie aus dem Prototyp, bei Änderungen dort mitkopieren)
- `fonts/` – Archivo und Source Serif 4, selbst gehostet (DSGVO)
- `BRIEF.md` – Briefing, Gefühlskurve, Höhepunkt

## Lokal ansehen

Die Clips brauchen einen Webserver (nicht per Doppelklick öffnen):

```bash
npx serve .
# oder
python3 -m http.server 8000
```

## Mit der Suche verknüpft

Auf snorrfox.de liegt die Seite unter `/scroll/`, der Prototyp eine Ebene darüber. „Reviere finden“ öffnet `../index.html` mit den Parametern `from`, `to`, `land`, `wild`, `art`, `trophy`, `h`, `g`, `stay`, `travel` sowie `waffe`, `fuehrer`, `anreise`, `unterkunft`, `praep`, `lang`. Die Suche des Prototyps übernimmt sie, die Angebotsseite wählt Waffe, Jagdführer, Anreise, Unterkunft, Trophäe und Präparat vor.

Auf GitHub Pages gibt es den Prototyp nicht daneben. Dort zeigt der Button nur den Hinweis, dass die Suche auf snorrfox.de läuft (siehe `SEARCH_URL` in `index.html`).

## GitHub Pages

Settings → Pages → Branch `main`, Ordner `/ (root)`. Die Seite ist danach unter `https://darian1v9.github.io/SnorrFox-Scroll/` erreichbar.
