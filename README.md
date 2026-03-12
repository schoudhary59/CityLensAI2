# CityLens AI — Vercel Deployment

## Exact GitHub Repo Structure Required

Your GitHub repo must look exactly like this (files at ROOT level):

```
CityLens-AI/          ← repo root
├── index.html        ← ✅ at root, NOT in /public/
├── api/
│   ├── generate.js   ← ✅ at api/, NOT nested deeper
│   └── translate.js
├── vercel.json
├── package.json
├── .gitignore
└── .env.example
```

## Deploy Steps

### 1. Upload these files to GitHub
Go to your repo → "Add files" → Upload ALL files from this zip.
Make sure `index.html` and `api/` are at the ROOT of the repo.

### 2. Connect to Vercel
- vercel.com → New Project → Import your GitHub repo
- Framework: **Other** (not Next.js, not Vite)
- Build Command: leave BLANK
- Output Directory: leave BLANK
- Click Deploy

### 3. Add your API key
Vercel Dashboard → Your Project → Settings → Environment Variables
- Key: `ANTHROPIC_API_KEY`
- Value: `sk-ant-xxxx` (your key from console.anthropic.com)
- Environments: check Production + Preview + Development
- Save → Redeploy

### 4. Done — your app is live!

## Open Without Vercel (instant, no setup)

Just double-click `index.html` in any browser.
Works immediately using local AI classification.
No server, no npm, no build step needed.
