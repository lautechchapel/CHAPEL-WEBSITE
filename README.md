# public_html

This repository contains a static website (HTML, CSS, JS and assets) located in the `public_html` folder.

## What I added

- `.gitignore` — common ignores for web projects.
- `README.md` — this file with basic publish instructions.

## How to push this to GitHub

Option A — using GitHub CLI (`gh`) (recommended if installed and authenticated):

```powershell
Set-Location -Path 'C:\Users\HomePC\Downloads\public_html'
# initialize (if not already)
git init
git add .
git commit -m "Initial commit: add .gitignore and README"
# create remote and push (public repo)
gh repo create public_html --public --source . --push --confirm
```

Option B — manual via GitHub website:

1. Create a new repository on GitHub (https://github.com/new). Name it `public_html` (or another name you prefer).
2. Then run these commands locally:

```powershell
Set-Location -Path 'C:\Users\HomePC\Downloads\public_html'
git init
git add .
git commit -m "Initial commit: add .gitignore and README"
git remote add origin https://github.com/<your-username>/public_html.git
git branch -M main
git push -u origin main
```

Notes

- If Git or GH CLI aren't installed, install them first:
  - Git: https://git-scm.com/
  - GitHub CLI: https://cli.github.com/
- If you prefer a private repo, change `--public` to `--private` or set the visibility on GitHub.

---

If you'd like, I can attempt to initialize the repo locally and push to GitHub from here (I will try `gh repo create` and report the result). If that fails, I'll show the error and next steps.
