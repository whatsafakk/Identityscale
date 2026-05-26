# Mode · Identität · Kommunikation — V16

Quellengewichtetes Analyse-Tool für Outfit-, Kostüm- und Anime-/Filmkontext.

## Nutzung

### Lokal
Ordner herunterladen und `index.html` im Browser öffnen.  
*Hinweis: Service Worker funktioniert nur über einen lokalen Server oder GitHub Pages, nicht direkt per Doppelklick.*

Schneller lokaler Server (Terminal):
```bash
cd mik-tool
python3 -m http.server 8080
```
Dann im Browser: `http://localhost:8080`

### GitHub Pages
1. Repository erstellen
2. Diesen Ordner hochladen
3. In den Repository-Einstellungen → Pages → Branch `main` / `root` aktivieren
4. Die App ist dann unter `https://deinname.github.io/repo-name/` erreichbar

## Ordnerstruktur
```
mik-tool/
├── index.html          ← Hauptdatei
├── manifest.json       ← PWA-Manifest
├── sw.js               ← Service Worker (Offline-Cache)
├── README.md
├── assets/
│   ├── app.js          ← Gesamte App-Logik
│   └── style.css       ← Styling
└── icons/
    ├── icon-192.png    ← App-Icon (Android)
    ├── icon-512.png    ← App-Icon (groß)
    └── apple-touch-icon.png  ← App-Icon (iPhone)
```

## Icons ersetzen
Die mitgelieferten Icons sind transparente Platzhalter.  
Ersetze sie durch eigene PNGs in den angegebenen Größen.

## Methodisches Grundmodell
Beobachtung → Gestaltungswirkung → Kontextlesart  
Keine fixen Symboltabellen. Bedeutung entsteht durch Kombination und Kontext.
