# testresults — SelfPrivacy-over-alternative-nets test result store

Separate from the code repos on purpose: results are keyed by the **code repo's commit SHA**
(`repo` + `commit` in each record), so recording a result never dirties or moves the code
commit — you can run many tests back-to-back on the same state.

- `results.jsonl` — one JSON record per run (appended). Read by `dev-dashboard/matrix.html`.
- `logs/<run_id>.log` — full output per run.
- `media/` — screenshots, the CLI's casts / GIFs / videos: **never committed** (`.gitignore`), they stay on the
  machine that recorded them (a picture cannot be looked through for real values).

**This repo is public.** Publish only with `./dash publish` (dev-dashboard req 226): it pushes only `results.jsonl` and `logs/`,
each file first rewritten with the stand-ins of the private deny list (the real domain, LAN addresses, wifi name, tailnet,
onion addresses, printed passwords and tokens), and refuses while the scan still finds a real value or while a run is going.
The history was rewritten on 2026-12-17 the same way (req 200's stand-ins; the old screenshots taken out).

Written/read by `dev-dashboard/dash` (which clones this repo into `dev-dashboard/testresults/`).
