# Hohin Kwan · Academic homepage

Static site served at https://mrakas.github.io.

- `site/index.html` — the homepage (one self-contained file)
- `site/tuibeizi/` — 推杯子 game

Pushing `main` deploys the `site/` folder to GitHub Pages; there is no build step.
The previous Next.js site is kept on the `old-site-backup` branch.

## Blog

The blog index is `site/blog/index.html`. To publish a research note:

1. Copy `blog-post-template.html` to `site/blog/<slug>/index.html` and replace its placeholders with the approved article content. The template itself is outside the deployed directory.
2. Add a record to the `posts` array in `site/blog/index.html` with `title`, `date` (YYYY-MM-DD), `summary`, and `url` (for example `/blog/<slug>/`). The list is automatically sorted newest first. For a note already published elsewhere, use its canonical URL instead.
3. Push the article and index together to `main`; GitHub Pages deploys them without a build step. No placeholder articles are published.
