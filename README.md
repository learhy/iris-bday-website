# iris-bday-website

FEMA/CDC Emergency Portal — Sector 7. A single-page interactive birthday
experience for Iris's 13th (June 2026), set in a post-cordyceps-pandemic
Bainbridge Island in 2126.

## What's in here

- `index.html` — the whole thing. Self-contained: HTML + CSS + vanilla JS,
  no build step, no framework. Two CDN deps: Google Fonts (Public Sans,
  Roboto Mono, VT323) and Sortable.js (drag-to-reorder triage challenge).
- `install` — bash script that syncs this repo to `/var/www/iris`, the
  directory served by Caddy at `dev.learhy.net/iris`.

## Install / deploy

```bash
./install
```

Behavior:
- If you're root, runs directly.
- If you're not root and `sudo -n` succeeds (passwordless sudo configured),
  re-execs itself under sudo.
- If you're not root and passwordless sudo is not configured, prompts for
  the sudo password and re-execs itself.

Safe to run repeatedly. It will `git pull --ff-only` and rsync the repo
contents over `/var/www/iris` (preserving any non-repo files there, since
we only manage `index.html` and any future tracked files — `.git`,
`install`, `README.md` are excluded).

## Local dev

```bash
# serve locally on :8080
python3 -m http.server 8080
# → open http://localhost:8080

# to reset state mid-testing (or just hit ?reset in the browser):
# → http://localhost:8080/?reset
# to fast-forward past testing:
# → http://localhost:8080/?results
```

The state machine persists to `localStorage` under the key
`iris_cdc_v2_2126` — clear it to start over.

## Easter eggs

- Type `FEMA2126` anywhere on the page to skip the swab step.
- The DC District 4 zombie movie is a vibe reference, not a coincidence.

## Physical scavenger hunt order

The girls move through these in sequence. Codes are stenciled in
UV-reactive tracer compound on real surfaces; the UV beacon reveals them.

1. **07** — exterior access point (front door area)
2. triage challenge (drag-to-reorder 6 Bainbridge neighborhoods)
3. **11** — outer yard, red deteriorating structure
4. **14** — orchard, fruiting trees
5. **17** — triggers the logic puzzle (Wing Point, Port Madison,
   Fort Ward, Rolling Bay, Lynnwood Lakely, Winslow)
6. **03** — upper-floor bathroom mirror
7. paper-pass challenge (Protocol 11.2)
8. **21** — garage apartment door frame → completion + broadcast

The antidote is Starbucks drinks. They have earned it.
