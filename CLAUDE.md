# CLAUDE.md — defec8edc0.de

Personal portfolio, resume and blog of Sebastian Funke. Hugo static site, built by GitHub Actions and served by
GitHub Pages at https://defec8edc0.de/. It is English at `/` and German at `/de/`. Its encrypted notebook ("vault")
is served at `/vault/tw.html`. README.md is the user-facing manual (vault publishing, editing by hand).

## Rules (never violate)
1. **Never commit or push.** The user does all git operations.
2. **Never modify `vault/`** (`tw.html`, `m/`, `<12hex>/`). It is the encrypted TiddlyWiki and must reach the site
   byte-identical. The vault commits to these files itself. The only manual change is replacing `vault/tw.html`
   with a restaged build from the tw-split project (https://github.com/defec8edc0de/tw-split,
   `twmigrate.py restage --repo-base vault/`), and only when the user asks.
3. **Never fetch canary token URLs** (`data/canaries.yaml`, canarytokens.*). Verify canaries only by grepping `public/`.
4. Never store passwords or tokens. Nothing from the decrypted vault goes into this repo.
5. Make no third-party requests from site pages: no CDNs, web fonts, analytics or embeds. Inline scripts are
   blocked by the CSP, so all JS lives in `assets/js/`.
6. Keep the sources free of invisible and bidi-control Unicode. `scripts/check-content.sh` fails the build if any appear.
7. **Every text change is made in EN and DE.** Write the German natively, not as a literal translation.

## Build & deploy
- Hugo **extended 0.168.0**, pinned with a sha256 in `.github/workflows/pages.yml`. There is no Node or npm.
- `scripts/build.sh` is used by CI and locally. It runs `check-content.sh`, then
  `hugo --gc --minify --panicOnWarning --printI18nWarnings`, copies `vault/` into `public/vault/` and byte-verifies it.
- Local build: `HUGO=hugo bash scripts/build.sh` (hugo is at `~/.local/bin/hugo`).
  Preview: `python3 -m http.server 8765 -d public`.
  Headless screenshots: `chromium --headless --no-sandbox --screenshot=… URL`.
- Every push to `master` deploys, including vault saves. That is why the workflow has no `paths-ignore`.
- `public/` and `resources/_gen/` are build output (gitignored).

## Repo map
```
hugo.toml            site config; [params]: careerStart (years figure), dayStart/dayEnd (theme hours), email, pgp,
                     canaries.enabled; per-language meta description; goldmark unsafe=false; keepComments=true
content/             pages as <name>.md + <name>.de.md: _index (home meta), about, resume, teaching, publications,
                     contact, impressum (DE is legally binding); blog/<slug>/index(.de).md; projects/<slug>/;
                     x/attic = robots-disallowed canary honeypot page
data/                bilingual text as {en: …, de: …}
  experience.yaml    jobs, newest first (logo = file in assets/img/institutions/, jpg/png/webp resized, svg served as is)
  education.yaml  skills.yaml  publications.yaml  trainings.yaml (upcoming/past computed from dates)
  platforms.yaml     cloud/K8s platform table + review cards (home "Cloud & Kubernetes" section and resume)
  external_posts.yaml  Insinuator posts, merged into the Writing list
  socials.yaml  transmissions.yaml (hero quotes/whispers)  tokens.yaml (colours of both themes)
  canaries.yaml  tagmap.json   AI-agent canaries (all disabled)
i18n/{en,de}.yaml    UI strings; hero_role, hero_tagline, cloud_lead etc. live here
layouts/             own theme: baseof, home, page, section, resume, teaching, publications, contact, honeypot,
                     home.json (⌘K search index), home.llms.txt (/llms.txt), rss.xml, blog/, projects/
  _partials/         head, header, footer, hero, cloud, cmdk, csp, canary/, training-list, writing-list, tr (i18n helper)
  _shortcodes/       cast (asciinema), callout, canary
assets/css           tokens.css (generated from data/tokens.yaml), main.css, syntax.css
assets/js            theme-init.js (blocking, in head), site.js, hero.js, cast.js
static/              fonts/ (self-hosted, OFL), vendor/asciinema-player/3.17.0/, assets/ (old URLs: PDFs, PGP key, images),
                     CNAME, robots.txt, humans.txt, .well-known/security.txt, tw.html + impressum.html (redirects)
vault/               encrypted notebook, DO NOT TOUCH (rule 2)
scripts/             build.sh, check-content.sh
```

## Where to change what
| Change | Files |
|---|---|
| Job / resume entry | `data/experience.yaml`, resume intro `content/resume(.de).md` |
| Bio | `content/about(.de).md` |
| Hero role line, home lead | `i18n/{en,de}.yaml` (`hero_role`, `cloud_lead`) |
| Meta descriptions | `hugo.toml` `[languages.*.params]` plus `description:` front matter of each page |
| Agent summary | `layouts/home.llms.txt` |
| Training | `data/trainings.yaml` plus `content/teaching(.de).md` and the teaching card in `data/platforms.yaml` |
| Blog post by hand | `content/blog/<slug>/index.md` (+ `index.de.md`, same `translationKey`) |
| Project | `content/projects/<slug>/index(.de).md`, `featured: true` puts it on the home page |

Posts with `source: vault` are published by the vault's publisher (commits to `content/blog/<slug>/`). Edit them in
the vault, not here, or the next publish reports a conflict.

## Conventions
- **Themes:** "Noir" (navy/amber, the vault's palette) and "Daylight" (GitHub Light). Both come from
  `data/tokens.yaml`. Components use tokens only. In auto mode the theme follows the viewer's local time
  (07–19 = Daylight); the toggle cycles auto/day/night.
- **CSP** is set per page in `_partials/csp.html`: `script-src 'self'`, plus `'wasm-unsafe-eval'` only on pages using the
  `cast` shortcode. Only the honeypot page may load one image from the canary host.
- Email is never in the HTML as `mailto:`. JS assembles it on click from `params.email`.
- Markdown is rendered with `unsafe=false`, so raw HTML in posts is dropped.
- Wording: no invented numbers or fake counters. Platform logos are text badges only. Employer logos are allowed in
  the resume timeline.

## Canaries (disabled; "Phase D" in code comments)
Six vectors (tag characters, hidden DOM text, HTML comment, llms.txt, robots honeypot, feed/search index), one token
each. They are configured in `data/canaries.yaml`. The global switch is `params.canaries.enabled` (false). To arm
them, the user creates canarytokens.org URLs and pastes them in. A disarmed build must contain no canary strings.

## Current facts (keep wording consistent)
- **Since 2027-01-04:** Red Team Penetration Tester at Schwarz Digits (https://schwarz-digits.de/), Heidelberg (remote).
  Focus: red-team pentesting and specialised pentests of mission-critical and cloud-native technologies.
- **Before that, 2019–2026:** ERNW, Heidelberg. Senior Security Analyst from 11/2026, before that Security Analyst /
  Penetration Tester; cloud security team. Left 2026-12-31.
- **ERNW is named only in the resume entry and on the Insinuator posts/author link.** The employer is named only in
  About and the resume. Hero, meta, home and llms.txt stay employer-neutral.
- "DAX 10" appears only in the ERNW resume entry.
- **Teaching:** Offensive K8s Security 101 with Sven Nobis at TROOPERS25 and TROOPERS26 (past). No upcoming runs.
- **Positioning:** red teaming, cloud and Kubernetes security. Experience years are computed from `careerStart = 2017`.

## Verify after changes
1. `HUGO=hugo bash scripts/build.sh` passes, with no warnings and the vault verified.
2. Grep `public/` for removed or renamed terms. Check the EN and DE versions of every changed page.
3. `git status` shows nothing under `vault/`.
