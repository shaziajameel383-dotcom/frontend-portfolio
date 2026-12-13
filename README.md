# Shazia Jameel — Frontend Developer Portfolio

A single-page portfolio for Shazia Jameel’s frontend work. It features three live website projects, skills, education, independent experience, a CV area, and direct contact links with an embedded map of Pasrur.

## Run locally

The project uses React, Vite, CSS, and Lucide icons. Use Node.js 22.12 or newer.

```sh
npm ci
npm run dev
```

## Deploy

Netlify installs the locked dependencies with `npm ci --include=dev`, runs `npm run build`, and publishes `dist`, as configured in `netlify.toml`. Including development dependencies makes Vite available even when deployment starts without a dependency install or uses production npm defaults. Navigation uses section anchors, so no SPA redirect is necessary. The portfolio has no backend and does not require environment variables.

## Update the portfolio

- Edit project descriptions, links, and contact details in `src/content.js`.
- Keep portraits and actual project screenshots in `public/img/` as optimized WebP files.
- To update the CV preview and download, replace `public/shazia-jameel-cv.pdf`. If you change the filename, update `cvFile` in `src/content.js` as well.
- The GitHub URL is preserved as supplied but returned a 404 when checked. Update it in `src/content.js` once a working public profile URL is confirmed.
