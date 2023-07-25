## Simple Vue Project without cli (Intro Basic)
Eine Demo, wie die Vue Library über CDN eingebunden werden kann.
Gut zum Einstieg, erklärt, wie Vue auf DOM zugreift und Templates rendert.<br/>
https://www.youtube.com/watch?v=YrxBCBibVo0 <br/>
https://github.com/iamshaunjp/Vue-3-Firebase

## Create Vue Project with CLI
(Die Vue CLI ist ein Toolkit für die Arbeit mit Vue im Terminal. `vue create` z.Bsp. kreiert ein neues Projekt)<br/>
NetNinja Tutorial 3 bis 5 gibt einen guten Einblick: <br/>
https://www.youtube.com/watch?v=GWRvrSqnFbM

# Walk Through Create Project 
## Node.js installieren
(falls noch nicht installiert)
https://nodejs.org/en/download/

## Terminal
`npm install -g @vue/cli` die CLI global installieren<br/>
`cd ins directory` Tipp für den Pfad: Ordner ins Terminal ziehen<br/>
`vue create <deinprojektname>`<br/>

## VSCode
Projekt in VSCode öffnen<br/>
`npm run serve` um den Entwicklungsserver zu starten
`npm run build` um einen build Prozess auszulösen

***
# Include Tailwind 
`npm install -D tailwindcss@latest postcss@latest autoprefixer@latest`<br/>
tailwind.config.js generieren:<br/>
`npx tailwindcss init -p`<br/>
im tailwind.config.js die Pfade angeben, die Tailwind einschliessen soll. Achtung, Fileendung .vue einschliessen
```js
/** @type {import('tailwindcss').Config} */
module.exports = {
    purge: ['./index.html', './src/**/*.{vue,js,ts,jsx,tsx}'],
    theme: {
        extend: {},
    },
    plugins: [],
}
```
Einen Folder 'styles' anlegen und darin app.css generieren: <br/>
`mkdir src/styles && touch src/styles/app.css`
In app.css die @tailwind directive einfügen:
```css
/* ./src/styles/app.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```
Styles im main.js importieren:<br/>
```js
import './styles/app.css';
```
Server starten:<br/>
`
npm run serve
`
<br/>Falls dieser Error kommt, hast du eine Version von Vue, die noch kein PostCSS 8 unterstützt.<br/>
`
Error: PostCSS plugin tailwindcss requires PostCSS 8.<br/>
`
Eine Version von Tailwind mit PostCSS 7 installieren:<br/>
`
npm uninstall tailwindcss postcss autoprefixer
npm install -D tailwindcss@npm:@tailwindcss/postcss7-compat @tailwindcss/postcss7-compat postcss@^7 autoprefixer@^9
`
<br/><br/>
Der Befehl `npm run build` generiert einen Build im 'dist' directory, das ist das Projekt, das deployt (=geliefert) werden kann. Damit wird auch das fertige .css mit allen benötigten Tailwind Styles erstellt. 
Der Schritt mit dem File-Watcher (Tailwind ohne Vue), um das PostCSS zu generieren, enfällt hier.
***
Extras:
## JSON Server installieren für Zugriff auf Datenbank (simuliert, lokal)
`
npm install json-server -s
`
## GSAP (Greensock) installieren falls benoetigt
`npm install gsap -s`



## Live Server starten
`npx json-server --watch data/db.json` <br/>(allenfalls Pfad zum File anpassen)

## Walkthrough Projekt Tutorial
https://youtu.be/GWRvrSqnFbM?t=483 
