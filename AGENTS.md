# AGENTS.md

Personal reading-list fork of [Thysrael/Horizon](https://github.com/Thysrael/Horizon), publishing curated digests to `https://horizon.fullstackjam.com`.
Read [HORIZON.md](HORIZON.md) for editorial scoring, feed curation, and `cron-job.org` scheduling rules; see [CONTRIBUTING.md](CONTRIBUTING.md) for upstream conventions.

## Commands

Requires Python 3.11+ and `uv` (`uv.lock`).

```bash
uv sync --frozen --extra dev                    # Install locked + dev (pytest) dependencies
uv run pytest                                   # Run full test suite
uv run pytest tests/test_rss.py -k "encoding"   # Run a targeted test
uv run python scripts/build_reading_site.py     # Build static reading site into ./public
uv run horizon --config data/reading.json --hours 24  # Local digest run (needs DEEPSEEK_API_KEY)
```

## Fork ownership vs. upstream

| Area | Paths | Rule |
| --- | --- | --- |
| Personal fork config & site | `data/reading.json`, `profiles/reading/`, `site/style.css`, `scripts/build_reading_site.py`, `HORIZON.md`, `.github/workflows/horizon.yml`, `.github/workflows/sync-upstream.yml` | Primary area for personal reading workflow changes |
| Upstream Horizon core | `src/`, `tests/`, `docs/` | Keep changes minimal, clean, and well-tested so monthly `.github/workflows/sync-upstream.yml` merges stay conflict-free |

## Critical invariants

- **Never re-add `schedule:` to `.github/workflows/horizon.yml`**: Daily execution is triggered externally via `cron-job.org` (`workflow_dispatch`). Adding GitHub Actions `schedule` causes duplicate daily runs and truncates the collection window.
- **Preserve published URLs & history**: `gh-pages` holds past `summaries/horizon-YYYY-MM-DD-zh.md` files and `last-run.json`. Keep the `horizon-YYYY-MM-DD-zh.md` naming format; when no articles reach the `7.5` threshold, keep the previously published list intact.
- **Keep full article text private**: Public pages publish only short summaries, reasons, and source links—never full scraped article bodies or personal Notion items.
- **No secrets in repo**: Never commit `.env`, `DEEPSEEK_API_KEY`, Playwright cookies, or the `cron-job.org` GitHub token.

## CI/CD & boundaries

- Pushing to `main` triggers `.github/workflows/horizon.yml` and publishes to `gh-pages` (`horizon.fullstackjam.com`).
- **Ask first**: Pushing directly to `main`, dispatching `horizon.yml` with `refresh=true`, modifying `sync-upstream.yml`, or changing the `cron-job.org` dispatch contract.

## Verification

- Code/core edits: run `uv run pytest` (or targeted tests plus full suite before delivery).
- Reading site/config edits (`site/`, `scripts/build_reading_site.py`, `data/reading.json`): validate JSON syntax and run `uv run python scripts/build_reading_site.py` to confirm clean static output.
