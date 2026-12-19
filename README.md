# Game designer roadmap

A 12-month, self-paced study plan for becoming a game designer, with a parallel C++ / Unreal Engine track. The content is in Spanish.

**Live site:** https://gabo5612.github.io/game-designer-roadmap/

- **Roadmap** (`roadmap.html`): 44 topics in 6 phases, each with what to learn, how to practise it and where to start.
- **Study plan** (`plan.html`): 21 modules with a specific video (and the exact section to watch) for each topic, a self-grading quiz, a practical goal and your own notes.
- **Home** (`index.html`): progress summary, a link to the next pending module, and backup / restore.

## Your progress

Progress and notes are stored in the browser's `localStorage`; nothing is sent to a server. They do not sync between devices, so use **Descargar progreso** and **Restaurar copia** on the home page to move or back them up.

## Editing

Plain HTML, CSS and JavaScript, with no build step or dependencies. Open `index.html`, or run `python3 -m http.server`. Every push to `main` is published by GitHub Pages.

- Plan modules are the `M` array in `plan.html`. Progress is keyed by module `id`, so never reuse or rename one.
- Roadmap topics are the `P` array in `roadmap.html`. Progress is keyed by **position**: only append topics at the end of a phase, or saved progress will shift.
- If the number of topics or modules changes, update the counts in `index.html` and here.
