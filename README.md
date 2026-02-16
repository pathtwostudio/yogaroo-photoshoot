# Yogaroo — Group Photoshoot Landing Page

A standalone landing page for the Yogaroo group photoshoot event, built as a static HTML/CSS site.

---

## Deploy to Vercel

### Option A — Vercel CLI

```bash
npm i -g vercel
vercel --prod
```

Follow the prompts. The site will be live at your Vercel URL in under a minute.

### Option B — GitHub → Vercel (recommended)

1. Push this folder to a GitHub repository:
   ```bash
   git init
   git add .
   git commit -m "Initial landing page"
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```
2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Import the GitHub repo — Vercel auto-detects a static site, no configuration needed
4. Click **Deploy**

Every subsequent push to `main` triggers an automatic redeploy.

---

## Before Going Live — Placeholder Checklist

Open `index.html` and replace every item marked `[...]`:

| Placeholder | Replace with |
|---|---|
| `[DATE & TIME]` | e.g. *Saturday 14 June 2025, 9 am – 1 pm* |
| `[VENUE, CITY]` | e.g. *Botanica Studio, Melbourne VIC* |
| `[MAX X PARTICIPANTS]` | e.g. *8 participants* |
| `[INVESTMENT: $XXX]` | e.g. *$395 per person* |

Also wire up the "Book Your Spot" button (`href="#booking"`) to your preferred booking tool (e.g. TidyCal, Calendly, or a custom form).

---

## Swapping Placeholder Images

Two Unsplash images are used as placeholders:

- **Hero background** — `style.css`, search for `background-image: url(`
- **Experience section** — `index.html`, the `<img>` inside `.experience__image`

Replace both URLs with your real shoot photos for best results. Recommended dimensions:
- Hero: 1800 × 1200 px minimum
- Experience: 900 × 1100 px minimum

---

## Local Preview

No build step required. Simply open `index.html` in any browser:

```bash
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Or serve with any static server:

```bash
npx serve .
# or
python3 -m http.server 8080
```

---

## File Structure

```
landing-page/
├── index.html      # All page markup
├── style.css       # All styles (mobile-first)
├── vercel.json     # Vercel routing config (cleanUrls)
└── README.md       # This file
```

---

## Validate HTML

Paste the source at [validator.w3.org](https://validator.w3.org/) or run:

```bash
npx html-validate index.html
```
