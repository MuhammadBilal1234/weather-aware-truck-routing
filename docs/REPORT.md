# Delivery report

## Links (paste into the questionnaire)

| What | Link |
|---|---|
| GitHub repository | https://github.com/MuhammadBilal1234/weather-aware-truck-routing |
| Hosted app | https://weather-aware-truck-routing-three-kappa.vercel.app |
| Walkthrough video (5 min 14 s) | https://www.loom.com/share/2b9a0136ccf74d49bc9cd9b6d9b57efa |

Questionnaire: https://careers.spotter.ai/questionnaires/8d5ef42c-ebc7-4b53-adcb-f33a5eb4f866/736b8814-7380-47a3-8ff1-58f4436a72cc (not submitted; paste the links above).

The same video is in the repo at [`docs/walkthrough.mp4`](walkthrough.mp4). Narration script: [WALKTHROUGH_SCRIPT.md](WALKTHROUGH_SCRIPT.md).

## Hosting

- **Vercel (Hobby, free, no card).** `vercel.json` serves the React build as static files, and `api/index.py` wraps the Django WSGI app as one Python function for `/api/*`. Pushes to `main` redeploy.
- **Docker image:** `ghcr.io/muhammadbilal1234/weather-aware-truck-routing:latest` (public, built by CI). It runs on any container host: `docker run -p 8000:8000 ghcr.io/muhammadbilal1234/weather-aware-truck-routing`.
- **Tried first and dropped:**
  - Render asked for a card.
  - Koyeb's dashboard accepted no new deployments.
  - Cloud Run's service account lacked permissions.
  - Back4App could only pull from Docker Hub or needed extra GitHub app access.

## Tests

| Layer | Where | Result |
|---|---|---|
| Backend unit (risk bands and every edge, load rules, sampling, ETA, ranking) | `backend/routing/tests` | 74 passed, 1 skipped (the opt-in live smoke) |
| Backend API (endpoint, errors, upstream parsing, detours, heatmap) | `backend/routing/tests/test_api.py` | (included above) |
| Live smoke (real OSRM/Nominatim/Open-Meteo, opt-in `LIVE_SMOKE=1`) | `test_live_smoke.py` | Hosted API checked live instead: 6/6 passed (below) |
| Frontend components (Vitest) | `frontend/src/**/*.test.ts(x)` | 14 passed |
| End-to-end (Playwright, fixture API) | `frontend/e2e` | 5 passed |
| Browser QA, local | Scripted Chrome session | Dallas→Atlanta: 3 routes, popups, slider. Frames median 16.7 ms / p95 18.4 ms (751 frames). |
| Browser QA, hosted | Scripted Chrome session | 3 route cards and the recommendation; dot and row popups; 10 mi re-plan (33 → 80 checkpoints); slider to +48 h; Play at **16.7 ms median / 17.6 ms p95** (600 frames); no console errors; no overflow at 390 px |

**Hosted API (live, 6/6).** Dallas→Atlanta at 25 mi and Chicago→Denver at 10 mi each returned 3 routes. Checks that passed:
- Checkpoints at every interval plus the destination, with strictly increasing ETAs.
- Risk miles sum to the route distance (within 0.04 mi).
- The recommended route is rank 1, and the heatmap has 49 hours.
- An unknown place, a 15 mi interval and a departure 10 days out each return 400.
- `/api/health/` returns JSON to a browser.

CI (GitHub Actions) runs the backend tests and the frontend lint, tests and build on every push, then publishes the image.

## Reviews

- **Code review:** at three milestones: backend, frontend and deploy.
- **Browser QA:** scripted Chrome sessions against the local and hosted app.
- **Outcome:** every valid finding was fixed with a regression test where it applied. Each rejection has a one-line reason.
- **Full list:** [DECISIONS.md → Review log](DECISIONS.md#review-log).

**Backend.** 10 findings, all fixed (one sub-point rejected). Examples:
- A tiny No Travel tail was rounded away in the ranking.
- The heatmap index returned the No Travel value at the inclusive Severe edge.
- Non-JSON upstream bodies caused 500 errors.
- Same-place trips crashed.
- A truncated forecast caused an index error.
- One failed detour request aborted the whole plan.

**Frontend.** 9 findings, all fixed:
- Map clicks fired several handlers at once.
- Interval re-plans skipped form validation.
- Very small risk-mile values rendered as 0.0.
- Truck marker bugs.
- Mobile layout overflowed.
- Slider used stale state.
- Low text contrast on yellow.
- Load input accepted decimals.
- Docker didn't pass SIGTERM to gunicorn.

**Deploy.** 9 findings, all fixed:
- DEBUG was on by default.
- Opening `/api/*` in a browser returned a 500.
- A slow router could exceed the serverless time limit (fixed with a detour time budget).
- `.dockerignore` missed `.env` files in subfolders.
- Security settings.
- GHCR image tag broke for uppercase owners.
- Recorder race condition.
- `build.sh` error handling.
- `.vercel/` was not ignored.

Rejected, with reasons in the log: CSRF middleware, HSTS, concurrent weather batches.

**Browser QA bugs.** 3, all fixed:
- A rate-limited detour aborted the remaining detours.
- A degenerate detour (fewer than 2 points) crashed the planner.
- Table rows used unstable keys.

**Hosted QA bugs.** 3, two fixed:
- Checkpoint rows were not keyboard-accessible (fixed).
- A repeat click on the same row didn't reopen its popup (fixed).
- Rejected: routes can fall off-screen after resizing from desktop to phone width, because re-fitting on resize would undo the driver's own pan and zoom.

## Known limitations

- OSRM's public server only has a **car profile**: no truck height, weight or hazmat restrictions. ETAs cap speed at 65 mph, and hours-of-service breaks are not modelled.
- **Weather resolution:** each checkpoint uses the nearest 0.25° forecast node at the nearest hour.
- **Free-API quotas:**
  - Open-Meteo allows about 10k location-calls per day per IP, and a plan uses about 200–300.
  - Vercel functions share outbound IPs, so heavy use can return "rate limited, retry in a minute".
  - OSRM and Nominatim are best-effort public servers.
- **Detour alternatives** come from via points when OSRM returns fewer than 3 routes. They are real drivable routes but can be less natural.
- **US only;** departure must be within 7 days.
- **Serverless cache:** cold starts lose the in-process cache, so the first plan after idle is slower.
