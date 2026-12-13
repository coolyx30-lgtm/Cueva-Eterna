# Höhlen der Schwäbischen Alb

Interaktive Karte der in OpenStreetMap erfassten Höhleneingänge auf der Schwäbischen Alb.
Eine einzelne `index.html` ohne Build-Schritt – lauffähig direkt über GitHub Pages.

## Live stellen

1. Neues Repository anlegen, z. B. `alb-hoehlen`.
2. `index.html` (und optional diese `README.md`) hochladen.
3. **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`** → Save.
4. Nach ein bis zwei Minuten erreichbar unter
   `https://coolyx30-lgtm.github.io/alb-hoehlen/`

## Wie die Daten reinkommen

Die Seite fragt beim Aufruf die [Overpass API](https://overpass-api.de/) ab:

```
[out:json][timeout:180];
(
  node["natural"="cave_entrance"](47.95,8.80,48.95,10.60);
  way ["natural"="cave_entrance"](47.95,8.80,48.95,10.60);
);
out center tags;
```

Das Ergebnis wird sieben Tage im `localStorage` des Besuchers zwischengespeichert,
danach frisch geladen. Fällt der Hauptserver aus, werden zwei Spiegel probiert
(`overpass.private.coffee`, `overpass.kumi.systems`).

Vorteil: keine Datendatei im Repo, die veraltet. Nachteil: ohne Netz bzw. bei
Overpass-Wartung bleibt die Karte leer – dann erscheint ein Hinweis.

### Daten lieber fest einbacken?

Wenn du die Karte unabhängig von Overpass machen willst: Query oben einmal in
[overpass-turbo.eu](https://overpass-turbo.eu) laufen lassen, als GeoJSON
exportieren, als `hoehlen.geojson` ins Repo legen und den `fetchOverpass`-Aufruf
in `index.html` durch ein `fetch("hoehlen.geojson")` ersetzen.

## Kategorien

| Farbe | Bedeutung | Ableitung aus OSM-Tags |
|---|---|---|
| Gold | Schauhöhle | `tourism=attraction`, `fee=yes` oder `opening_hours=*` |
| Grün | frei zugänglich | kein einschränkendes `access`/`barrier` |
| Rot | gesperrt / verschlossen | `access=no\|private\|permit` oder `barrier=gate\|door` |
| Grau | ohne Namen | kein `name`-Tag |

## Einordnung

Die Schwäbische Alb gilt mit über 2.800 Höhlen als höhlenreichste Region Deutschlands.
Das vollständige **Höhlenkataster Baden-Württemberg** führt der
[Landesverband für Höhlen- und Karstforschung](https://www.lhk-bw.de/); die Koordinaten
werden aus Höhlenschutzgründen nicht veröffentlicht. Diese Karte zeigt deshalb nur die
Eingänge, die in OpenStreetMap frei erfasst sind – aktuell rund 350 im abgefragten Ausschnitt.

Viele davon liegen in der Kernzone des Biosphärengebiets Schwäbische Alb oder sind als
Fledermausquartier geschützt. Befahrung nur mit entsprechender Erfahrung, Ausrüstung und
Genehmigung; Winterruhe beachten.

## Lizenz

Kartendaten © OpenStreetMap-Mitwirkende, [ODbL](https://www.openstreetmap.org/copyright).
Die Attribution ist in der Seite enthalten und muss erhalten bleiben.
