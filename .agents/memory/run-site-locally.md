---
name: run-site-locally
description: "About to serve or build the Jekyll site → `./serve.sh` (rbenv, port 4000, README) or `make serve` (mise, port 8080); never bare `bundle exec jekyll serve`, which fails on the system Ruby"
type: feedback
status: active
verified: false
evidence:
- migrated from Claude auto-memory feedback_make_serve.md (2026-12-01)
- README.md
- serve.sh
- Makefile
as_of: 2026-12-01
valid_to: null
---

**Serve the site with `./serve.sh` or `make serve`, never with a bare `bundle exec jekyll serve`.**

**When it applies:** testing a change to the site locally.

- `./serve.sh` (README, current): activates rbenv, installs gems on first run, serves at
  <http://127.0.0.1:4000>; `./serve.sh build` builds once into `_site/`.
- `make serve`: `mise exec -- bundle exec jekyll serve --port 8080 --livereload`.

**Why:** a bare `bundle exec` picks the system Ruby and fails on a bundler version mismatch. An
earlier note named only `make serve`; the README now documents `./serve.sh`. Which one the owner
prefers today is unverified.
