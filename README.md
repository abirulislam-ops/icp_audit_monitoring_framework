# ICP Audit Monitoring — Vercel (static)

A single-file, self-contained dashboard for the 8 SBU ICP Audits (Two Gates, One Key).
No build step, no database, no framework. Just static HTML + CSS + JS.

## Files
- `index.html` — the whole app (data, styles and logic in one file)
- `vercel.json` — Vercel config (clean URLs)
- `README.md` — this file

## Deploy to Vercel

### Option A — Vercel dashboard (easiest)
1. Go to https://vercel.com/new
2. Drag this **whole folder** into the upload box (or "Import" → Upload).
3. Framework preset: **Other** (it auto-detects as static).
4. Build command / output: leave blank.
5. Click **Deploy**. Done — you get a `https://….vercel.app` URL.

### Option B — Git + auto-deploy
1. Push this folder to a GitHub repo.
2. In Vercel, **Add New → Project → Import** that repo.
3. Framework preset **Other**, no build command, output directory empty.
4. Deploy. Every `git push` redeploys automatically.

### Option C — CLI
```
npm i -g vercel
vercel        # from inside this folder, then follow the prompts
vercel --prod
```

## Editing the data
Everything lives inside `index.html`. The data is the `const SBUS = [ ... ]` array near
the top of the `<script>` block — 8 objects, one per SBU. Edit the text there and redeploy.
Status updates are saved in the visitor's browser (localStorage) and can be exported as CSV.

## Local preview
Just double-click `index.html`, or run:
```
npx serve .
```
