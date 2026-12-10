# Provenance: New Mexico 2025 Second Special Session

This repo is the archive of one finished legislative session: **New Mexico 2025 Second Special Session**
(OpenStates session id `2025S2`, 2025-11-10 to 2025-11-17). It holds only that session's folder:

    country:us/state:nm/sessions/2025S2/

| | |
|---|---|
| Bills | 2 |
| Files | 4 |
| Bills with roll-call votes | 0 |
| OpenStates' count when copied | 2 (API 2026-11-28) |
| Source | the raw history: [`govbot-history/nm-legislation-scraper`](https://github.com/govbot-history/nm-legislation-scraper) |
| Source commit | [`ee33b77a2d213c2264e4c6f2f447f7f92fcfed52`](https://github.com/govbot-history/nm-legislation-scraper/tree/ee33b77a2d213c2264e4c6f2f447f7f92fcfed52) (2026-01-01T08:18:33+00:00) |
| Built on | 2026-12-10 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/nm/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`27278b4f655fec3692b4a368758681886427ae66`](https://github.com/chihacknight/govbot/tree/27278b4f655fec3692b4a368758681886427ae66)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (96 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.
- **No votes in the raw history**: no scrape of this session ever held a roll-call vote.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
