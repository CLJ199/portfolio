# Juan Cloete: project showcase

Portfolio, resume and live demos of my projects, on one page: https://clj199.github.io/portfolio/

Static HTML, CSS and JavaScript. No build step. Host the repository root with GitHub Pages (branch `main`, folder `/ (root)`).

## Contents
- `index.html`: landing page
- `games/`: pinball, battle game with AI opponent, two Tamagotchi versions, gear-ratio tool
- `study-guides/`: six interactive study guides with quizzes
- `intrinsic-designs/`: concept website for custom 3D prints (demo only)
- `booking-system/`: library booking prototype (demo only, data stays in the browser)
- `making/`: STL and SVG files from my CAD work

## Changes
- 2026-12-17: Teaching posts now end in August 2026 and the text is in the past tense. Added the independent client work (from August 2026) and a note on how I taught students to use AI (a building tool, not a replacement).
- 2026-12-14: Merged the separate jotbird portfolio and resume page into `index.html`: About me, Working with AI, Projects, Skills and Resume sections. The page no longer links to the jotbird page.
- 2026-12-14: Added an "AI project" card linking to Sun Desk Manager (its own site, https://clj199.github.io/sun-desk-manager/) and changed the intro line to say I am looking for AI-assisted systems work or software and web development.

## Changes from the original project files
- Intrinsic Designs: the page loaded `script.ts`, which browsers cannot run. It now loads `script.js` (same logic, types removed). The price display bug (`$$ {estimate}`) is fixed, and the quote form no longer claims to email anyone.
- Booking system: the page linked `styles.css` but the file was `style.css`, so the styling never loaded. Renamed. Added a demo-only banner and escaped book titles before showing them.
