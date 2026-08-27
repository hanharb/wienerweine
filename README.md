# wienerweine.com – Under Construction

Statische Platzhalterseite für wienerweine.com. Zeigt nur die Traube, den Schriftzug „Wiener Weine reifen – neue Seiten kommen.“ und unten klein einen Link auf www.harborth.at.

## Deployment via GitHub Pages

1. Neues Repository anlegen (z. B. `wienerweine-com`) und diesen Ordnerinhalt (`index.html`, `assets/`) in den `main`-Branch (Root) pushen.
2. Im Repo unter **Settings → Pages**: Source auf `Deploy from a branch`, Branch `main`, Ordner `/root` stellen.
3. Falls die Domain wienerweine.com direkt zeigen soll: unter **Settings → Pages → Custom domain** `wienerweine.com` eintragen und beim Domain-Registrar einen CNAME/A-Record auf GitHub Pages setzen (GitHub legt dabei automatisch eine `CNAME`-Datei im Repo an).

## Struktur

```
index.html
assets/
  trauben.png
  schriftzug.png
```

Reines HTML/CSS, keine Build-Schritte, keine Abhängigkeiten.
