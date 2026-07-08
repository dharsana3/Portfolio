# Dharsana K — Portfolio

Personal portfolio site built with plain HTML/CSS/JS (no framework, no build step).

## Structure

```
dharsana-portfolio/
├── index.html
└── README.md
```

## Run locally

No build tools needed — it's a single static HTML file.

**Option A: Just open it**
Double-click `index.html` to open it in your browser.

**Option B: VS Code + Live Server (recommended)**
1. Open this folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index.html` → **Open with Live Server**.
4. It'll open in your browser and auto-refresh whenever you save changes.

## Deploy to Vercel

**Via CLI**
```bash
npm i -g vercel
cd dharsana-portfolio
vercel
```
Accept the default prompts. Run `vercel --prod` once you're happy with the preview, to push it live.

**Via dashboard (no CLI)**
1. Push this folder to a GitHub repo.
2. In Vercel: **Add New → Project → Import** that repo.
3. Vercel auto-detects it as a static site — no config needed. Click **Deploy**.

## Editing

All content, styles, and scripts live in `index.html`. Key sections, top to bottom:

- **Nav** — sticky header with links to each section
- **Hero** — headline, intro, CTA buttons
- **About** — bio + stat cards
- **Skills** — grouped skill chips
- **Projects** — project cards with stack tags and links
- **Education** — timeline of degrees
- **Contact** — email, phone, GitHub, LinkedIn, LeetCode links

## Contact

- Email: dharsanadurai3@gmail.com
- GitHub: [github.com/dharsana3](https://github.com/dharsana3)
- LinkedIn: [linkedin.com/in/dharsana-k-760712291](https://www.linkedin.com/in/dharsana-k-760712291/)
