# Provenance: Tennessee 114th Second Extraordinary Session (May 2026)

This repo is the archive of one finished legislative session: **Tennessee 114th Second Extraordinary Session (May 2026)**
(OpenStates session id `114S2`, 2026-05-05 to 2026-05-08). It holds only that session's folder:

    country:us/state:tn/sessions/114S2/

| | |
|---|---|
| Bills | 47 |
| Bills with roll-call votes | 31 |
| Roll-call votes | 97 |
| Bills with extracted text | 47 |
| Checked against | OpenStates' bulk export (generated 2026-11-27): 47 bills and 97 roll-call votes; every bill and every vote matches |
| Scraped | run [46284627626](https://github.com/govbot-archive/tn-114s2-scraper/actions/runs/46284627626), 2026-11-29, on a GitHub-hosted runner: OpenStates' `tn` scraper, `bills` |
| Raw scrape | [`govbot-archive/tn-114s2-scraper`](https://github.com/govbot-archive/tn-114s2-scraper) @ [`006667e9`](https://github.com/govbot-archive/tn-114s2-scraper/tree/006667e9fb91ac08f77962d36f8b6ee2e26ec2f1) |
| Formatted | run [46284762490](https://github.com/govbot-archive/tn-114s2/actions/runs/46284762490), Govbot's formatter (`actions/format`) at [`c254de99`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a) |
| Moved here | 2026-12-06: this repo from `govbot-data/tn-114s2`, the scraper repo from `govbot-openstates-scrapers/tn-114s2-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#337](https://github.com/chihacknight/govbot/pull/337)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/tn-114s2-scraper` and `govbot-data/tn-114s2`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-11-29 throughout.
- The extract-text workflow then downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
