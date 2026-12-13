# Lebron Espera — Online Portfolio

A minimal, fast, dependency-free portfolio built with semantic HTML, modern CSS and
vanilla JavaScript. No build step, no framework, no tracking.

## Live site

**https://lebron-espera.vercel.app** — deployed on Vercel (production).

The repository `aizenaintbad/lebron-espera-portfolio` is connected to the Vercel
project, so every push to `main` deploys automatically. A manual deploy is still
possible from this folder:

```powershell
vercel deploy . --prod --yes --project lebron-espera
```

## Structure

```
portfolio/
├─ index.html            # Single-page portfolio
├─ resume.html           # Print-optimised résumé (Print → Save as PDF)
├─ assets/
│  ├─ css/styles.css     # Site design system
│  ├─ css/resume.css     # Résumé layout + @page rules
│  ├─ js/main.js         # Theme, navigation, reveal, copy-email
│  └─ img/favicon.svg    # LE monogram
└─ README.md
```

## Highlights

- **Responsive** single-column layout below 980 px, with a collapsible mobile menu.
- **Dark / light theme** toggle with the choice saved in `localStorage`.
- **Accessible**: skip link, visible focus states, ARIA labels, `aria-live` feedback,
  and `prefers-reduced-motion` support.
- **Progressive enhancement**: content is fully readable with JavaScript disabled.
- **Print-ready**: the site and the résumé page both ship with print stylesheets.
- **SEO**: descriptive meta tags, Open Graph tags and JSON-LD `Person` schema.

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```powershell
cd portfolio
python -m http.server 8080
```

Then visit <http://localhost:8080>.

## Publish (free options)

**GitHub Pages**

1. Create a repository, e.g. `lebron-portfolio`.
2. Upload the contents of this folder to the repository root.
3. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`.
4. The site appears at `https://<username>.github.io/lebron-portfolio/`.

**Netlify / Vercel**

Drag the `portfolio` folder into the Netlify dashboard, or run
`npx vercel --prod` inside the folder. No build command is required.

## Before publishing

- Replace the placeholder links in `index.html` if you add a GitHub or LinkedIn profile.
- Test the print output of `resume.html` (Chrome → Print → *Save as PDF*, A4, margins
  *Default*) and confirm it fits the page count you want.
- Verify the phone and email links on a phone.
- Optional: add a real photo by placing it in `assets/img/` and referencing it in the
  hero section — the current layout intentionally avoids stock imagery.
