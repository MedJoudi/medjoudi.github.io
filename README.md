# Mohamed Joudi — Portfolio

A static, dependency-free portfolio site. No build step, no framework —
plain HTML/CSS/JS, deployable directly to GitHub Pages.

## Run locally

From this folder:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

Any static file server works (`npx serve`, VS Code "Live Server", etc.) —
there is no build process required.

## Deploy (GitHub Pages)

1. Push this folder's contents to the root of the `medjoudi.github.io` repo
   (replacing the current `index.html` and `assets/`).
2. Commit and push to `main`.
3. GitHub Pages serves it automatically at `https://medjoudi.github.io/`
   — no CI/CD pipeline needed for a static site like this, though one could
   be added later (e.g. a GitHub Action that runs HTML/CSS linting on push).

## Structure

```
index.html              Single-page site — all sections live here
assets/
  css/main.css           Design tokens (CSS custom properties) + components
  js/main.js              Mobile nav toggle, scroll-spy active nav state, footer year
  imgs/                   Real tool/cert logos, reused from the previous portfolio
  Mohamed-Joudi-CV.pdf    Linked from the "Download CV" button — replace this file
                          with an updated CV any time; the filename/link stay the same
```

## Updating content

Everything is hand-written HTML — there's no CMS or data file. To update:

- **Experience / certifications / skills**: edit the relevant `<section>` in
  `index.html` directly. Each section is clearly commented.
- **CV file**: replace `assets/Mohamed-Joudi-CV.pdf` with a new file of the
  same name, or update the `href` in the "Download CV" button if you rename it.
- **Colors / fonts / spacing**: all defined as CSS custom properties at the
  top of `assets/css/main.css` under `:root` — change a value once, it
  applies everywhere.

## Notes on content accuracy

This rebuild deliberately does **not** include a "Featured Projects" section
with GitHub-linked case studies. The GitHub account (`github.com/MedJoudi`)
does not currently contain original Terraform/Kubernetes/CI-CD repositories —
its real repos are the portfolio itself, a profile README, and forked
Microsoft training material (AZ-400 course repo, Generative AI course repo).
Inventing project case studies would have contradicted the brief's own
accuracy rules and would not withstand a recruiter clicking through to
GitHub. Instead, real consulting engagements (Sky, Citi, Mobilize Financial
Services) are presented in the Experience timeline, using only the
responsibilities and metrics stated in the CV.

If real IaC/Kubernetes/pipeline repositories are published in the future, a
"Featured Projects" section can be added back in following the same visual
language (see `.skill-row` / `.tl-item` patterns in `main.css` for the
existing card and timeline conventions to extend).

## Old assets not carried over

`assets/projects/` in the previous repo (Unity 2D game, "LaPoste" and
"LaitGo" website templates) was not reused — those are pre-DevOps-pivot
personal/template projects unrelated to the Azure/DevOps positioning of
this site, and including them would dilute the professional brand.
