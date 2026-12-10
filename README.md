# Portfolio

Personal site for Michael Oogwu: developer tooling, CI diagnostics, agent systems.

Plain HTML and CSS. No framework, no build step, no webfonts, no analytics.
The whole thing is `index.html` and `styles.css`.

## Local

Open `index.html`, or:

```bash
npx serve .
```

## Deploy

Hosted on Vercel as a static site, connected to this repository, so a push to
`main` goes to production on its own.

Live: https://portfolio-michaelfx.vercel.app

`vercel.json` sets clean URLs, a short cache for the stylesheet, and three
security headers. A manual deploy is still possible:

```bash
vercel --prod
```

## Notes

- Content mirrors the CV: profile, selected work, upstream contributions, skills, education.
- Dark mode follows `prefers-color-scheme`.
- Print stylesheet included, so the page prints like a document rather than a screenshot.
- Links point at the repositories and the specific upstream PR or issue each claim rests on.
