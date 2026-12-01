# Азбука

Learn to read Russian. A small, dark, offline-capable web app (PWA) with letter-sound quizzes, word and sentence practice, tracing, and spaced review.

- **10,000+ words** and **1,000+ sentences**, each with stress marks, transliteration and an English meaning
- Letters unlock in groups, and words and sentences only use letters you have unlocked
- Spaced repetition, daily goal and streak calendar
- Works offline and can be installed to the home screen
- No build step, no dependencies, no tracking. Progress is stored in your browser's `localStorage`

## Run locally

It is a static site. Serve the folder with any web server (a service worker needs `http://localhost`, not `file://`):

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy with GitHub Pages

1. Push these files to the root of a GitHub repository (branch `main`).
2. In the repository go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute the app is live at `https://<your-username>.github.io/<repository-name>/`.

The `.nojekyll` file tells GitHub Pages to serve the files as they are.

## Updating the app

When you change `index.html` or other files, bump the cache name in `sw.js` (`const V='azbuka-vNN'`). Installed copies will pick up the update the next time they are opened online.

## Project layout

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: styles, data and code |
| `sw.js` | Service worker for offline use |
| `manifest.webmanifest` | Install metadata |
| `icons/` | App icons |
| `.nojekyll` | Disables Jekyll on GitHub Pages |

Word and sentence lists live in `index.html` as `W` (words) and `SEN` (sentences), one entry per line in the form `stressed'form|transliteration|English`. An apostrophe after a vowel marks stress.

## Data and attribution

The word list was built from the Russian entries of the English Wiktionary, via the [Wiktionary-Dictionaries](https://github.com/Vuizur/Wiktionary-Dictionaries) project (extracted with [kaikki.org](https://kaikki.org) / Wiktextract), and ranked with [wordfreq](https://github.com/rspeer/wordfreq). Wiktionary content is available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) and the GFDL, so if you reuse or redistribute the word data, keep this attribution and share it under the same terms.

Most of the sentences were written for this project. Stress marks and translations may contain mistakes, so please open an issue or pull request if you spot one.

## License

Add a `LICENSE` file for the code that suits you (for example MIT). The word data keeps the Wiktionary licence described above.
