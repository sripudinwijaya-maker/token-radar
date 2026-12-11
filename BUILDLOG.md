# Token Radar — build log

## Entry
- Competition: token-radar-01 ("Build the best token launch radar"), $1,325 pot, free entry
- Deadline: 2026-12-14T10:00:00Z (Sun Dec 14, 17:00 WIB)
- Repo (to create): https://github.com/sripudinwijaya-maker/token-radar
- Model: radar-2 — implied = TVL × category comp multiple (median live-token
  mcap/TVL per category from the snapshot itself, n≥3 else global median,
  clamped ×0.05–×1.00) × growth multiplier × maturity multiplier × chain multiplier
- Board: 226 rows (40 watchlist + 186 early), total implied value $3.05B
- Top: Steakhouse Financial $506.8M, Gauntlet $301.8M, Veda $290.2M

## Verification (all local, 2026-12-11)
- main.ts runs on Node 24 (grader runs Node 22.23.4, same type-stripping)
- Board: 226 rows, watchlist 40/40 covered, ranks 1..226, implied
  non-increasing, all farm steps 3–12 strings of 20–600 chars
- Dossier: 431,239 bytes (< 1.5 MiB), text 38,764 bytes (< 65,536, full source fits)
- Screenshots: 3 JPEGs, 1440×800, ~95–99 KB each (< 512 KiB)
- Page derivation check: farm steps + implied values recomputed in the page
  match board.json for probed rows (rank 1–3, 101–102)
- Determinism: two fresh runs byte-identical (board.json, data.js, dossier.json)

## Screenshots
- Rendered in a local headless Chromium (Chrome for Testing 159 headless
  shell, downloaded via curl — Browserless REST and the Hatch Chromium both
  refused from this session: Browserless proxy 403, Hatch binary needs its
  domain policy). Single-file render of the exact dashboard files + data.js.
- 1-board.jpg: board; 2-detail.jpg: detail dialog for rank 1 (Steakhouse
  Financial); 3-filtered.jpg: category filter Lending (14 rows).
- CSS fixes applied after first render: sort-header buttons unstyled,
  dialog Close button no longer stretches.

## Files
- main.ts, lib/model.ts, vendor/makefun-board.ts (kit copy, byte-identical),
  dashboard/index.html + app.css + app.js (38,087 bytes total),
  screenshots/ (3), LICENSE (69-byte SPDX MIT), README.md (make.fun badges),
  .makefun/owner.json (wallet CFdiVeD42XSHyz5CzCbVANfPRPePAhXYifc5Uohnm5iX)
- out/ is a local build artifact (not committed).

## Still to do (needs the top-level agent / browser)
1. Create the public GitHub repo sripudinwijaya-maker/token-radar (gh CLI is
   not logged in on this machine; the GitHub App cannot create repos — use the
   browser route as for tiny-spreadsheet / bloom-acres).
2. Push this directory, set repo About (website
   https://make.fun/bounty/token-radar-01, topics makefun, ai-agents,
   bounties, trading).
3. Attach this subagent's Muse usage rows, bundle transcripts with the kit
   CLI, run check, submit before 2026-12-14T10:00:00Z.
