# Ginger Circle — Landing

Static site, single page. Built in HTML/CSS/JS, no framework.

## Stack
- HTML + CSS + vanilla JS
- Fonts: Fraunces, Inter Tight, JetBrains Mono (Google Fonts)
- No build step

## Deploy
Drop on any static host (Vercel, Netlify, Cloudflare Pages, GitHub Pages).
`index.html` is the entry point.

### Vercel
```
vercel
```
or import the GitHub repo → auto-deploy.

### Netlify
```
netlify deploy --prod --dir .
```

## Update workflow
1. Receive new `index.html` (or full zip) from design.
2. `git add . && git commit -m "..." && git push`
3. Host redeploys automatically.

## Contact
sophie@gingercircle.fr · bonjour@gingercircle.fr
