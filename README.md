# Trace the Request — a Strapi internals adventure

A single-page browser game. You play an HTTP request travelling down through
the real layers of the Strapi 5 runtime (Koa server → middleware → permissions
engine → controller → Document Service → database → response).

No build step, no dependencies. It's one static HTML file.

## Deploy to Vercel

### Option A — drag & drop (fastest)
1. Go to https://vercel.com/new
2. Drag this whole folder onto the page (or zip it and upload).
3. Framework preset: **Other**. Leave build command empty. Output dir: `public`.
4. Deploy.

### Option B — Vercel CLI
```bash
npm i -g vercel        # if you don't have it
cd this-folder
vercel                 # preview deploy, follow prompts
vercel --prod          # production deploy
```
When asked for settings: no build command, output directory `public`.

### Option C — Git
Push this folder to a GitHub repo and "Import Project" on Vercel.
It's detected as a static site automatically.

## Structure
```
.
├── public/
│   └── index.html     ← the game
├── vercel.json        ← static config (clean URLs, basic security headers)
└── README.md
```

## Local preview
Just open `public/index.html` in a browser, or:
```bash
npx serve public
```
