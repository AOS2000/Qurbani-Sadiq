Portfolio Sadiq Qurbani – Aufbau

index.html      Startseite zum Runterscrollen (Start, Overview, About me mit Tools & Skills, Selected Works, Contact).
pandao.html, sparr-buddy.html, culture-in-motion.html   Je eine eigene Projektseite.
css/style.css   Das ganze Design (Farben ganz oben in :root).
ts/main.ts      Das Verhalten der Seite in TypeScript (hier bearbeiten).
js/main.js      Daraus erzeugtes JavaScript, das der Browser lädt.
tsconfig.json   Einstellungen für den TypeScript-Compiler.
assets/         Alle Bilder.

Nach einer Änderung in ts/main.ts im Ordner "portfolio" ausführen:
  npx tsc
Dann wird js/main.js neu erzeugt.

v3 (29.12.): dunkler Look nach Vorlage. Farben ganz unten in css/style.css im :root-Block (--black, --blue, --orange, --hover, --ink).
