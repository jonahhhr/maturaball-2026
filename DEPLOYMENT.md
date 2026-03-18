# GitHub Pages Deployment Guide

Diese Website ist optimiert für GitHub Pages. So deployest du sie:

## 1. Auf GitHub hochladen

```bash
# Neues Repository erstellen auf GitHub
# z.B. Maturaball-2026 oder carpe-noctem-2026

# Im lokalen Verzeichnis:
git init
git add .
git commit -m "Initial commit: Carpe Noctem Maturaball 2026"
git branch -M main
git remote add origin https://github.com/DEIN-USERNAME/REPOSITORY-NAME.git
git push -u origin main
```

## 2. GitHub Pages aktivieren

1. Gehe zu deinem Repository auf GitHub
2. Settings → Pages
3. Wähle "Deploy from a branch"
4. Branch: `main`
5. Folder: `/ (root)`
6. Speichern

Nach ~1-2 Minuten ist die Website unter der folgenden URL verfügbar:
```
https://DEIN-USERNAME.github.io/REPOSITORY-NAME/
```

## 3. Benutzerdefinierte Domain (optional)

Falls du eine eigene Domain verwenden möchtest:

1. In den GitHub Pages Settings
2. Custom domain: z.B. `maturaball.salzburg.at`
3. DNS-Records bei deinem Domain-Provider anpassen:
   - CNAME → `DEIN-USERNAME.github.io`

## 4. Lokale Vorschau

```bash
# Mit Python 3:
python -m http.server 8000

# Mit Python 2:
python -m SimpleHTTPServer 8000

# Mit Node.js (http-server):
npm install -g http-server
http-server
```

Dann öffne: `http://localhost:8000`

## 5. Updates durchführen

Nachdem du Änderungen gemacht hast:

```bash
git add .
git commit -m "Update: [Beschreibung der Änderung]"
git push
```

Die Website wird automatisch aktualisiert!

## 📁 Wichtige Dateien

- `index.html` — Startseite
- `css/styles.css` — Hauptstyles
- `js/main.js` — JavaScript
- `img/` — Bilder und Logo
- `pages/` — Unterseiten

## 🚀 Performance-Tipps

1. **Bilder optimieren**: Nutze online Tools wie TinyPNG
2. **Caching**: Browser-Caching wird automatisch aktiviert
3. **CDN**: Google Fonts wird über CDN geladen

## 🔒 Sicherheit

- Sensible Daten (z.B. E-Mails) sollten nicht im Code stehen
- `.gitignore` verhindert versehentliches Hochladen von Dateien
- HTTPS ist standardmäßig aktiviert

## 📞 Support

Bei Fragen: Kontakt über `Maturaball2026@herzjesugym.at`
