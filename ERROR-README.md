# ERROR — Manhwa Website

A responsive, static webtoon-style website for GitHub Pages. The eight supplied artworks are already included in `assets/`.

## Files
- `index.html` — website structure and Chapter 01 story
- `style.css` — responsive dark-academia design
- `script.js` — reading progress, light reading theme, and focus mode
- `assets/panel-01.jpg` … `panel-08.jpg` — your artwork panels

## Publish with GitHub Pages
1. Sign in to GitHub and create a **Public** repository named `ERROR-Manhwa` (or any name you like).
2. Extract this ZIP on your phone/computer.
3. Upload **all contents inside the ERROR-Manhwa folder** to the repository's main/root branch. Keep the `assets` folder and its images in place.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then press **Save**.
7. Wait a minute or two. GitHub will show your website URL in the Pages section.

## Add another chapter
Duplicate the reader section in `index.html`, add the new panel images to `assets/`, and update the image paths. Keep image files inside `assets/`.

This is a static site: no server or paid hosting is required. The Google Fonts connection is optional; the page still works with fallback fonts if offline.
