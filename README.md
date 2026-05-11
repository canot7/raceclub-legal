# raceclub-legal

Legal documents for the RaceClub iOS app, served via GitHub Pages.

## Setup (once)

```bash
cd /Users/arthurqueval/xcode/raceclub-legal
git init
git add .
git commit -m "Initial legal docs (privacy + terms FR/EN)"

# Create a public repo on github.com named 'raceclub-legal', then:
git remote add origin git@github.com:<your-username>/raceclub-legal.git
git branch -M main
git push -u origin main
```

Then on github.com:
1. Open the `raceclub-legal` repo → **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / folder: **/ (root)**
4. Save. URLs appear within ~1 minute.

## URLs (replace `<your-username>`)

- Landing: `https://<your-username>.github.io/raceclub-legal/`
- Privacy EN: `https://<your-username>.github.io/raceclub-legal/privacy-en.html`
- Privacy FR: `https://<your-username>.github.io/raceclub-legal/privacy-fr.html`
- Terms EN: `https://<your-username>.github.io/raceclub-legal/terms-en.html`
- Terms FR: `https://<your-username>.github.io/raceclub-legal/terms-fr.html`

Use the Privacy URL in App Store Connect (required field).

## Updating

Edit the Markdown files, update the "Last updated" date, commit and push. GitHub Pages rebuilds automatically.
