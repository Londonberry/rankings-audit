# rankings-audit

A public audit of the opaque ranking systems that decide who makes the high school playoffs.

Most state athletic associations defer playoff seeding to a proprietary commercial ranking. The formula is not published. The inputs are not released in full. Even administrators applying the numbers cannot show their work. This site reproduces those numbers in the open — column by column, team by team, state by state — using the [open-bethel](https://github.com/Londonberry/open-bethel) ranking engine.

The audit publishes:

- **The proprietary number** as it appeared on the state association's official rankings page.
- **An open reproduction** computed from public game results using a published, peer-reviewed algorithm.
- **The delta** — where the two agree, where they disagree, and (when possible) which assumption drives the gap.
- **Verification columns** — opponent record, opponent's-opponent record, classification, schedule connectivity — that the proprietary system either does not show or shows without a derivation.

## Status

Early. The first cell of the matrix — Florida high school baseball — runs end-to-end. The architecture is being widened to cover all 50 states × ~10 high-profile sports × all classifications.

## How it works

```
state HS org websites  →  state-specific scrapers  →  canonical game results (Postgres)
                                                              │
                                                              ▼
                                                      open-bethel engine
                                                              │
                                                              ▼
                                            per-cell + per-team JSON  →  Cloudflare R2
                                                              │
                                                              ▼
                                                     static frontend (Cloudflare Pages)
                                                              │
                                                              ▼
                                                     rankingsaudit.com/[state]/[sport]/[class]
```

The engine itself lives in a separate repo so it can be adopted independently by any state HS org or tournament director who wants to run their own playoff seeding. This repo is the *consumer* — scrapers, orchestration, frontend, and audit-specific verification.

## Local development

```bash
# Install the engine in editable mode from a sibling checkout
pip install -e ../open-bethel

# Install this project's deps
pip install -e .

# Regenerate the FL frontend dataset
python frontend/build.py
python -m http.server --directory frontend/public 8000
# → http://localhost:8000
```

## License

MIT. See [`LICENSE`](LICENSE).
