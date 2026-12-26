# Crewdesk "coming soon" site

A one-page static site (HTML + CSS + a little JS, no build step, no backend) for **crewdesk.me**.
Built locally on 26 Dec 2026. **Not published.** No repo, push or DNS change has been made.

## Files

| File | What it is |
|---|---|
| `index.html` | The page: what Crewdesk is, 4 features, approvals, "runs on your PC", waitlist |
| `assets/` | Design kit (CSS, JS, icons) the page loads. Keep the whole folder |
| `favicon.svg`, `share.jpg` | Tab icon and link-preview picture |
| `impressum.html`, `privacy.html` | **Placeholders (TODO)**: must be replaced with real legal text before publishing |
| `CNAME` | `crewdesk.me`: tells GitHub Pages which domain the site uses |
| `preview.png` | Screenshot of the page (not needed online) |
| `shots/`, `.taste-skill/` | Check outputs (not needed online; can be left out of the repo) |

## Before publishing (checklist)

1. **Written OK from the Ausländerbehörde** about self-employment. Until then: no prices, no buy buttons, no sales wording (the page has none).
2. Replace the waitlist address. Search `index.html` for `waitlist@crewdesk.example` (3 places) and put in the real address.
3. Write `impressum.html` and `privacy.html` (German Impressum duty; privacy policy for the waitlist emails).
4. In `index.html`, turn the comment `<link rel="canonical" href="https://crewdesk.me/">` into a real line.
5. Change `share.jpg` to a full URL (`https://crewdesk.me/share.jpg`) in the `og:image` line, so link previews work.

## How to publish on GitHub Pages

1. Create a new public repository on GitHub, e.g. `crewdesk-site` (Settings of GitHub Pages work on free public repos).
2. Put the contents of this `site` folder at the repository root (`index.html` at the top level, with `CNAME` and `assets/`).
   `shots/` and `.taste-skill/` can be left out.
3. Commit and push to the `main` branch.
4. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder `/ (root)`** → Save.
5. **Settings → Pages → Custom domain**: `crewdesk.me` (the `CNAME` file already sets this). Tick **Enforce HTTPS** once it is offered.
6. DNS at Namecheap (Domain List → crewdesk.me → Advanced DNS):
   - Four `A` records for host `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Optional `AAAA` records for `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - One `CNAME` record: host `www` → `<your-github-username>.github.io`
   - Remove Namecheap's default parking records for `@` and `www`.
7. Wait for DNS (minutes to a few hours). GitHub then issues the HTTPS certificate.
8. Recommended: verify the domain under GitHub **Settings (account) → Pages → Add a verified domain**, so nobody else can claim it on Pages.

Check the GitHub Pages docs for current IP addresses before step 6: https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site

## Look at it locally

Open a terminal in this folder and run `npx serve .` (or any static server), then open the printed address.
Opening `index.html` straight from the disk also works, but some animations need a server.
