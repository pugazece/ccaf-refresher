# CCA-F Refresher

Study notes for the Claude Certified Architect (Foundations) exam, as 12 standalone HTML infographics plus a 60-question practice quiz with a searchable index.

## Layout

```
index.html        Index page: sidebar navigation + full-text search
index-data.js     Search/navigation data used by index.html
sections/01–12    The section pages
sections/13       Practice quiz (6 scenarios × 10 questions)
.nojekyll         Tells GitHub Pages to serve files as-is
```

## Hosting on GitHub Pages

1. Push this repo to GitHub.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site is served at `https://<user>.github.io/<repo>/`.

All links are relative, so it also works from a local checkout by opening `index.html`.
Section pages load Tailwind and Google Fonts from CDNs, so they need an internet connection.
