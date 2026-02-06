
# Valentine Single-Page Site

Files
- `index.html` — complete single-file frontend (HTML/CSS/JS). Place this at the project root.

Overview
- A playful, responsive Valentine landing page. Frontend-only, no build step required.

Two simple deploy flows for Vercel

Option A — GitHub (recommended for continuous deploy)

1. Create a local git repo and push to GitHub (PowerShell):

```powershell
cd C:\xampp\htdocs\valentine
git init
git add index.html README.md
git commit -m "Initial Valentine single-page site"
# create repo on GitHub (manual) and add remote, or use gh CLI if installed:
# gh repo create YOUR_USERNAME/valentine --public --source=. --push
# otherwise add remote manually and push:
# git remote add origin https://github.com/YOUR_USERNAME/valentine.git
# git branch -M main
# git push -u origin main
```

2. In Vercel (https://vercel.com/new) choose "Import Project" → GitHub → select your repo.

Notes:
- No build command is needed. Vercel will serve `index.html` directly.
- Every push to `main` will trigger an automatic redeploy.

Option B — Vercel CLI (deploy directly from your machine)

1. Install Node.js (if you don't have it) then install Vercel CLI:

```powershell
# Install Vercel globally
npm install -g vercel
```

2. Login & deploy from your project folder:

```powershell
cd C:\xampp\htdocs\valentine
vercel login
# follow the browser auth
vercel --prod
# follow prompts: project name (press Enter to accept), root directory: .
```

This publishes a production URL immediately. Use `vercel` (no --prod) for a preview deployment.

Quick local test

If you want to preview locally over HTTP (handy for mobile testing):

```powershell
cd C:\xampp\htdocs\valentine
python -m http.server 8000
# then open http://localhost:8000 in your phone's browser (on same network)
```

Troubleshooting & tips
- If pushing to GitHub fails, check remote URL and authentication (use `gh auth login` or set up SSH keys).
- If Vercel asks for a build command, leave it empty for this static site.
- To limit CPU/memory on low-end phones, reduce floating hearts by editing `makeHearts(n)` in `index.html`.

Privacy & costs
- The site is free to host on Vercel for hobby/personal use under their free tier. No backend, no paid domain required.

Enjoy — deploy and share your Valentine page! 💕
