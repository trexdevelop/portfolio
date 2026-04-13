# Portfolio Website - Lucas Wessel

Modernes, responsives Developer-Portfolio mit **HTML**, **CSS**, **JavaScript** und **Webpack**.

## Über das Projekt

Diese Website präsentiert Lucas Wessel als Softwareentwickler mit Fokus auf Java, Python und moderne Frontend-Technologien.

Highlights:
- DE/EN Sprachumschaltung
- Dynamische Anzeige der neuesten öffentlichen GitHub-Repositories
- Modernes Gradient-Design mit Animationen
- Mobile Navigation und responsive Layouts
- Lokale Skill-Badges ohne externe Icon-CDN-Abhängigkeit

## Tech Stack

- HTML5
- CSS3
- JavaScript (Vanilla)
- Webpack 5
- GitHub REST API (öffentliche Repositories)

## Features

- Onepage-Struktur: Hero, About, Skills, Projects, Contact
- Dynamische Projektkarten aus GitHub (`trexdevelop`)
- Sprachumschaltung zwischen Deutsch und Englisch
- Scroll-Reveal-Effekte via `IntersectionObserver`
- Fokus auf Accessibility (Skip-Link, Fokusstile, semantisches HTML)

## Lokale Entwicklung

```bash
npm install
npm start
```

Dev-Server startet mit Live-Reload über `webpack-dev-server`.

## Production Build

```bash
npm run build
```

Der fertige Build liegt danach im Ordner `dist/`.

## Projektstruktur

```text
.
|- index.html
|- css/
|  \- style.css
|- js/
|  \- app.js
|- img/
|  \- dev-hero.svg
|- webpack.common.js
|- webpack.config.dev.js
\- webpack.config.prod.js
```

## Wichtige Anpassungen

- Inhalte und Sektionen: `index.html`
- Design/Farben/Layout: `css/style.css`
- Interaktionen, Sprache, GitHub-API: `js/app.js`

### GitHub-Projekte ändern

In `js/app.js` den Wert von `githubUser` anpassen:

```js
const githubUser = 'trexdevelop';
```

## Go-Live Checkliste (DE)

- Impressum und Datenschutz final gegenlesen: `impressum.html`, `datenschutz.html`
- OSS-Infos pruefen: `oss-hinweise.html`
- Footer-Links testen: Impressum, Datenschutz, OSS-Hinweise
- GitHub-API-Laden im Browser pruefen (Projekte sichtbar)
- Build und Dist-Output pruefen

## Hinweis zu Drittressourcen

Die UI nutzt lokale Projektdateien plus Font Awesome Free (CDN) fuer Skill-Icons. GitHub-Projektdaten werden zur Laufzeit ueber die oeffentliche GitHub API geladen.

## Lizenz

Projektcode: `MIT` (siehe `package.json`).

