# GitHub Radar

A daily scan of GitHub for projects **you can actually use** on a Mac or iPhone
without touching a terminal.

## What it does, step by step

1. **Collects candidates** from five GitHub searches (brand-new repos gaining
   stars fast, plus repos tagged Mac app / menu bar / iPhone app) and a public
   "GitHub trending" RSS feed. GitHub has no official trending feed.
2. **Enriches each one** with its stars, weekly star gain (GitHub's official
   star-history endpoint), release files and README.
3. **Rule filter** throws out anything with no download and no website.
4. **AI gate** reads the README of what's left and answers one question: can a
   non-technical person use this *today*? It must find either a Mac app to
   double-click, an App Store / TestFlight link, or a live website. Anything
   needing Terminal, Docker, Xcode or building from source is rejected.
5. **Stores everything** in `data/radar.sqlite`, so the archive builds up day
   after day and nothing is judged twice.
6. **Writes** `out/digest-YYYY-MM-DD.md` (today's finds) and `out/INDEX.md`
   (everything ever found, newest first).

## Files

- `radar.py` — the whole pipeline.
- `run_daily.sh` — what the daily scheduled job runs.
- `data/radar.sqlite` — the growing archive of every repo seen and its verdict.
- `out/digest-*.md` — one file per day.
- `out/INDEX.md` — the all-time list of usable finds.

## Handy commands

```bash
PY=/Users/shondeepbanerji/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python
$PY radar.py scan            # run today's scan and print the digest
$PY radar.py scan --fresh    # re-judge repos already seen (after changing the gate)
$PY radar.py scan --max-judge 40   # judge more candidates (default 20)
$PY radar.py stats           # counts by verdict / platform
$PY radar.py index           # rebuild out/INDEX.md
```

## If you want to tune it

- The AI gate's rules live in the `JUDGE_SYS` text near the top of `radar.py`.
- Candidate searches live in `collect()` in `radar.py`.
- The AI used is DeepSeek (pennies a day); the local model is the fallback.
