# SC-90415 workflow explorer

Static site: one `index.html`, no build step.

## Deploy to Vercel

From this folder (needs Node 18+):

```bash
npx vercel          # first run: sign in in the browser, accept the defaults
npx vercel --prod   # gives the production URL, e.g. https://sc-90415-workflow.vercel.app
```

Or push this folder to a GitHub repo and import it at vercel.com/new
(Framework preset: Other, no build command, output directory: `.`).
