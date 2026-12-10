# New Mexico legislature: 2025 Second Special Session (2025S2)

**A finished legislative session, archived.** 2025-11-10 to 2025-11-17.
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, rebuilt from Govbot's raw scrape history (it was never in an older formatted repo), when Govbot moved to one repo per session
(Nov 2026). Nothing here is scraped again. Corrections are made as visible commits until the repo
is locked read-only.

| | |
|---|---|
| This session's data | this repo |
| The raw scrapes it was rebuilt from (its full history) | [govbot-history/nm-legislation-scraper](https://github.com/govbot-history/nm-legislation-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Every jurisdiction and repo | [catalog.json](https://getgovbot.org/catalog.json) · [llms.txt](https://getgovbot.org/llms.txt) |
| Where this copy came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- No bill text: this copy was rebuilt from the raw scrape history, which holds no bill text, and text was never extracted for it. Where a bill lists `versions` in its `metadata.json`, they link to the official text.
- No roll-call votes. This state's votes come from a separate OpenStates votes scraper that Govbot never ran, so the legislature's votes exist but are not here.
- Actions before 2025-11-27 carry 2025-11-27 as `first_seen`, not the date they happened: that is when Govbot's record of this session starts.

## Layout
`country:us/state:nm/sessions/2025S2/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is the date of the first scrape that had it.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
