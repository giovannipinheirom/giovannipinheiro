# Giovanni Pinheiro · AI Engineer

Personal portfolio site. Static HTML, CSS and JavaScript, no build step.

## Files
- `index.html` - the whole site (styles and scripts inline)
- `giovanni.jpg` - profile photo
- `favicon.svg` - tab icon
- `resume.pdf` - resume linked from the site (replace it when the resume changes)
- `vercel.json` - Vercel settings (clean URLs, image caching)

## Run locally
Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy
Import this repository on Vercel. Framework preset: **Other**. No build command, output directory is the repository root.

## Notes
- The intro animation plays once per browser (saved in `localStorage` as `gp-intro`). Use "Replay intro" in the footer to watch it again.
- All animations turn off when the visitor has "reduce motion" enabled.
