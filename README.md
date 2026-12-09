# Verify Chat landing page

Responsive static landing page based on the approved dark neon design (option 2). Russian and English translations are built in. All access CTAs open a localized contact modal with `evgenzt@gmail.com`. Navigation links scroll to the corresponding sections. No backend, model calls, analytics, external assets or dependencies.

## Preview / local development

Open `index.html` directly, or serve the folder:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000`. Use the RU/EN switch, or `?lang=ru` / `?lang=en` links. The default language follows the browser when no selection has been saved.

## Private GitHub repository

Create a private repository named `verify-landing` under your GitHub account. If using the GitHub CLI, authenticate first (`gh auth login`), then run these commands from this folder:

```sh
git init -b main
git add index.html README.md
git commit -m "Create bilingual Verify Chat landing page"
gh repo create verify-landing --private --source=. --remote=origin --push
```

To publish, connect the private repository to a static hosting provider (e.g. Cloudflare Pages or Vercel) and select the root folder as the static output, with no build command. Repository privacy and website access are separate settings. If using GitHub Pages, private-repository support depends on the GitHub plan; check site visibility before publishing. The repository has not been created or deployed by this package.

## Content notes

The example answer and critiques are explicitly marked as simulated, not actual responses from the named models. The site is a static introduction to Verify Chat, not a live verification client. Model symbols are simplified SVG illustrations; no official brand assets are required.
