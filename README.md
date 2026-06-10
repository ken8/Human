# The Human Use of Human Beings — A Complete Learning Course

A self-paced interactive course on **Norbert Wiener's *The Human Use of Human Beings*** (1950 first edition), built for new and intermediate college students, GIS / asset-management professionals, and anyone preparing to teach the material to others.

**Live app:** _add your GitHub Pages URL here after enabling Pages (see below)_

---

## What's in this repository

| File / folder | What it is |
|---|---|
| `index.html` | The interactive learning app — a single self-contained file. Open it in any modern browser. |
| `The_Human_Use_of_Human_Beings_Course_Companion.docx` | Long-form 67-page reading companion (Word). Same material, professionally formatted. |
| `The_Human_Use_of_Human_Beings_Course_Companion.pdf` | PDF rendering of the same companion document. |
| `src/content_part1.js` | Course content — Modules 0–3 (Orientation, Cybernetics, Entropy, Rigidity/Learning). |
| `src/content_part2.js` | Course content — Modules 4–8 (Language, History of Language, Individual as Word, Law, Secrecy). |
| `src/content_part3.js` | Course content — Modules 9–13 (Intellectual Role, Industrial Revolutions, Communication Machines, Voices of Rigidity, Capstone). |
| `src/app_head.html` | The HTML scaffold and full CSS design system used to build the app. |
| `src/app_logic.js` | Render logic for the interactive app (router, quiz engine, progress tracking). |
| `src/build_docx.js` | Node script that generates the Word companion document from the same content. |

---

## What the course covers

Fourteen modules — every chapter of the 1950 first edition plus a synthesizing capstone:

- **00** — Orientation: Wiener, Cybernetics, and Why This Book Matters
- **01** — What Is Cybernetics?
- **02** — Progress and Entropy
- **03** — Rigidity and Learning: Two Patterns of Communicative Behavior
- **04** — The Mechanism of Language
- **05** — The History of Language
- **06** — The Individual as the Word
- **07** — Law and Communication
- **08** — Communication and Secrecy in the Modern World
- **09** — Role of the Intellectual and the Scientist
- **10** — The First and the Second Industrial Revolution
- **11** — Some Communication Machines and Their Future
- **12** — Voices of Rigidity
- **13** — Capstone: Synthesis, Modern Relevance, and Teaching the Book

Each module includes an overview, key ideas to retain, two worked examples (the second is always a GIS / asset-management spotlight), a hands-on exercise, a five-question quiz with the correct answer marked and an explanation for each, and a teach-back prompt.

---

## Running the app locally

No build step required. Just open `index.html` in a browser — Chrome, Edge, Firefox, Safari all work. The app uses Google Fonts (loaded at runtime); if you're offline, fallback fonts are used and everything still works.

Progress is saved automatically in your browser's local storage.

---

## Hosting it on GitHub Pages

1. In this repository on GitHub, go to **Settings → Pages**.
2. Under "Build and deployment", set **Source** to `Deploy from a branch`.
3. Set **Branch** to `main` and folder to `/ (root)`.
4. Click **Save**.
5. GitHub will give you a URL like `https://<your-username>.github.io/<repo-name>/` — usually live within a minute.

That URL serves `index.html` directly, so the learning app loads as soon as someone visits.

---

## Rebuilding the Word / PDF companion

```bash
npm install -g docx
node src/build_docx.js
```

This regenerates `The_Human_Use_of_Human_Beings_Course_Companion.docx`. To get a PDF, convert with LibreOffice:

```bash
soffice --headless --convert-to pdf The_Human_Use_of_Human_Beings_Course_Companion.docx
```

---

## Source and copyright

Based on **Norbert Wiener, *The Human Use of Human Beings: Cybernetics and Society*** (Houghton Mifflin, 1950, first edition — twelve chapters).

All explanatory text in this course is **original educational material** written for teaching. No passages from the book itself are reproduced. If you fall in love with the material, buy the book.

---

## License

The original explanatory content in this repository is released for educational use. Wiener's own work is referenced but not reproduced.
