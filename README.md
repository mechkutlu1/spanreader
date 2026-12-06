# SpanReader: speed reading & eye span trainer

A single-page web app (PWA) for tablets. It has no build step and no server code. After the first load it also works offline.

## Features
- **Pacer**: a highlight band moves through 1–5 lines at a time at your chosen words-per-minute, with an optional sweep guide and dimming of the surrounding text.
- **Flash (RSVP)**: 1–5 words at a time appear at one fixed point, with the focus letter marked.
- **Comprehension check** after each session: fill-in-the-blank questions generated from the passage you just read. It reports your speed, comprehension and *effective speed* (speed × comprehension).
- **Auto-progress**: a score of 80% or more raises the speed by 8%. Three good sessions in a row widen the span by one line (pacer) or one word (flash). A score below 60% lowers the speed.
- **Eye Gym**: shape tracking along 8 paths, with the range widening during the exercise. Saccade jumps. Peripheral span flashes with an adaptive distance. Schulte tables from 3×3 to 7×7.
- **Texts**: random Wikipedia articles or a search (EN/TR/DE/FR/ES/AR), any web page through the r.jina.ai reader, paste, or a .txt upload.
- **Progress**: a chart, a session history, eye-gym records, and JSON backup and restore.

## Put it on GitHub Pages
1. On github.com, create a new **public** repository, e.g. `spanreader`.
2. Choose **Add file → Upload files** and drag in `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the `icons` folder. Then commit.
3. Go to **Settings → Pages → Build and deployment**, set Source to **Deploy from a branch**, then choose branch `main` and folder `/ (root)`, and save.
4. After about a minute the app is live at `https://<your-username>.github.io/spanreader/`.
5. On the tablet, open that link and add it to the home screen:
   - iPad/Safari: Share → *Add to Home Screen*
   - Android/Chrome: ⋮ → *Install app*

   It then opens full-screen like a native app.

## Notes
- All data stays in the browser's local storage on that device. Use Progress → Export to back it up.
- Web-page import sends the URL to the free r.jina.ai reader service, because most sites block apps from reading them directly. If a page fails, copy and paste the text instead.
- After you upload a new version, the app updates the next time it is opened online. If the tablet still shows the old version, change `CACHE` in `sw.js` (e.g. to `spanreader-v2`).
