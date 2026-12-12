# PDF Workbench

**Open the app:** https://clearhead26.github.io/Workbench-pdf/

A small web app for PDFs. It works well on a phone.

1. **Files**: add one or more PDFs and set the order they merge in.
2. **Pages**: tap pages to keep or discard them, or type ranges like `1-3, 7, 10-`.
3. **Arrange**: drag pages into any order, mixing pages from different files. You can also rotate, duplicate, move to start or end, add blank pages, or remove pages.
4. **Save**: save one merged PDF, or split it into parts by tapping the scissors between pages (or every N pages, or one part per file). Files are named `name_1`, `name_2` and so on.

The **Convert** tab turns Word (.docx) into PDF and PDF into Word, photos into a PDF, and PDF pages into JPG or PNG images.

The **Look** button switches between the Pastel, Light sepia and Clean styles.

Everything happens in the browser. Files are never uploaded anywhere.

## Put it on GitHub Pages

1. Create a new repository on GitHub (it can be public or private with Pages enabled).
2. Upload **every file and the `lib` folder** from this folder to the root of the repository:
   `index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`, `.nojekyll`, `README.md`, `lib/`
3. Open **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the app is at `https://<your-username>.github.io/<repo-name>/`.

## Install on your phone

* **Android (Chrome):** open the link, then tap **Install** in the app's header (or ⋮ menu → *Install app*).
* **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.

After the first visit it also works offline.

## Updating

If you change any file, open `sw.js` and bump `VERSION` (e.g. `pdfwb-v2`) so phones pick up the new version.

## Libraries (included in `lib/`, no internet needed)

pdf.js 3.11.174 (Apache-2.0), pdf-lib 1.17.1 (MIT), SortableJS 1.15.2 (MIT), JSZip 3.10.1 (MIT/GPLv3), docx-preview 0.3.3 (Apache-2.0), html2canvas 1.4.1 (MIT), docx 8.5.0 (MIT).
