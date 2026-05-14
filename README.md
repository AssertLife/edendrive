# EdenDrive — Support & Privacy site

Two static HTML pages ready to host on **GitHub Pages** for free. They satisfy the App Store Connect requirement for a **Privacy Policy URL** and a **Support URL** — both mandatory for submission.

## What's in here

| File | Purpose | URL after deploy |
| --- | --- | --- |
| `index.html` | Support landing page with FAQ and contact info | `https://<you>.github.io/edendrive/` |
| `privacy.html` | Privacy policy (Hebrew + English) — "Data Not Collected" | `https://<you>.github.io/edendrive/privacy.html` |

## Before you deploy

The public contact email `edennimni34@gmail.com` is already embedded in both HTML files. If you want to change it later:

```bash
cd /Users/edennimni/Documents/Eden/EdenDrive/docs
sed -i '' 's/edennimni34@gmail.com/your.new.email@example.com/g' *.html
```

## Deploying to GitHub Pages — 5 minutes

1. **Create a new GitHub repo** named `edendrive` (or anything you like). Make it **public** — GitHub Pages on free accounts requires public repos.
2. From this folder:
   ```bash
   cd /Users/edennimni/Documents/Eden/EdenDrive/docs
   git init
   git add .
   git commit -m "Initial EdenDrive support and privacy pages"
   git branch -M main
   git remote add origin https://github.com/<your-username>/edendrive.git
   git push -u origin main
   ```
3. On GitHub: repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main**, folder: **/ (root)** → Save.
4. Wait ~60 seconds. Your site is live at `https://<your-username>.github.io/edendrive/`.
5. Visit both URLs in a browser to confirm they load. Test on phone to check responsive layout.

## URLs to paste into App Store Connect

After deploying:

- **Privacy Policy URL:** `https://<your-username>.github.io/edendrive/privacy.html`
- **Support URL:** `https://<your-username>.github.io/edendrive/`

## Customizing

Both files are self-contained — all CSS is inlined, no external assets, no JavaScript. To change:
- Brand color: edit `--accent` in the `<style>` block (currently `#0E7C86` teal).
- Email: find-replace `REPLACE-WITH-YOUR-EMAIL@example.com`.
- FAQ text: edit the `<section lang="he">` and `<section lang="en">` blocks in `index.html`.
