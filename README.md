# Pradeep Kumar — Portfolio & Resume Site (Astro + GitHub Pages)

## Quick Setup
1. Install Node.js (v18+ recommended).
2. Run `npm install` in this folder.
3. Run `npm run dev` to preview locally at `http://localhost:4321`.

## Personalize Before Publishing
- **Headshot:** Add your photo as `public/profile.jpg`, then replace the `.photo-placeholder` block in `src/pages/index.astro`.
- **Resume PDF:** Place your master resume PDF in `public/Pradeep_Kumar_Resume.pdf`.
- **Blogs & Artifacts:** Edit the arrays inside `src/pages/blog.astro` and `src/pages/work.astro` with your real blog links and artifact summaries.
- **GitHub Pages URL:** Update `site` and `base` in `astro.config.mjs`.

## Deploy to GitHub Pages
Push this repository to GitHub on the `main` branch. In **Settings → Pages**, set **Source** to **GitHub Actions**. The included `.github/workflows/deploy.yml` builds and publishes automatically.
