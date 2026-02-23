<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/101a71d6-ab36-4f1b-b1f4-80f4d7fec882

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Run the app:
   `npm run dev`

## Deploy to GitHub Pages

Use the built `dist` output, not source files from `src`.

1. Build the app:
   `npm run build`
2. In GitHub repo settings, configure Pages to serve from the branch/folder where `dist` is published (commonly `gh-pages` branch root).
3. If deploying from GitHub Actions, upload the `dist` folder as the Pages artifact.

If you deploy the project root directly, `index.html` references `/src/main.tsx` (dev entry), which causes a blank page / 404 on Pages.
