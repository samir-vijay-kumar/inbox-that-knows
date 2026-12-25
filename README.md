<!-- Author: Samir Vijay Kumar · © 2026 Samir Vijay Kumar. All rights reserved. -->
# Inbox That Knows

A professional inbox that shows why each message is there, clears pitches without rewarding the sender, and brings quiet conversations back.

**Unofficial concept.** Not affiliated with, or endorsed by, LinkedIn. No LinkedIn logos or brand assets are used; the interface follows LinkedIn's public visual language. People and companies in the prototype are fictional.

Concept, design and prototype by **Samir Vijay Kumar**.

## What's here

| Path | What it is |
|---|---|
| `showcase/` | The story page: `index.html`, `404.html`, `assets/` (screens, wireframes, resume) |
| `app/` | The working prototype, one self-contained HTML file |
| `.github/workflows/deploy.yml` | GitHub Pages deploy: the page at the site root, the prototype at `/app/` |

Plain HTML, CSS and JavaScript. No build step, no dependencies, no API keys.

## Preview locally

```sh
rm -rf _site && mkdir -p _site/app && cp -R showcase/. _site/ && cp -R app/. _site/app/ && python3 -m http.server 8765 --directory _site
```

Then open http://localhost:8765

## Prototype modes

- `app/`: full prototype. Desktop (900px and wider) shows three panes; narrower screens show the phone layout.
- `app/?embed=1`: no top strip, used inside the story page. The page's "Try it in 5 steps" drives it through `postMessage` (same origin only).
- `app/?view=pitch|unsure|inmail|followup`: opens at that step.
- `app/?tour=1`: opens with the guided steps on screen. Phones use this from the story page.

## Rights

© 2026 Samir Vijay Kumar. All rights reserved. No licence is granted to copy, modify or redistribute this work.
