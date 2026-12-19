# Schachcoach (PWA)

Statische App, kein Build nötig. Fortschritt liegt im Browser (localStorage), funktioniert offline.

- `public/index.html` der Coach (Level 1 bis 5)
- `public/spickzettel/` die Checkliste vor jedem Zug
- `public/sw.js` Offline-Modus, `public/manifest.webmanifest` Installierbarkeit

Lokal testen: `python3 -m http.server -d public 8123`

Deployment: Vercel-Projekt auf dieses Repo, kein Framework, Output `public`. Bei neuer Version in `sw.js` die Zahl bei `V` erhöhen.
