# Planet Express — roadmap

Rewritten 2026-12-01 from the ideas report of that day (own portal threads, GitHub
issue #1, neighbouring mods). Each item keeps the project invariants: pure decision
math behind thin IO wrappers, multiplayer determinism, schedule-only platform
mutation, and the `docs/api-notes.md` seam gate.

Thread ids are relative to `https://mods.factorio.com/mod/planet-express/discussion/`.

## Shipped from this list

- **Multi-hop planet distances** (2.1.15) — all-pairs shortest path, so a pair with no
  direct connection has a real distance. Closes GitHub issue #1 together with the
  2.1.14 keying fix. This was Task 1 of `docs/plans/20260613-multi-stop-routes.md`.
- **Portal description corrections** (`docs/mod-portal-description.md`) — requires
  Factorio 2.1; the live ETA is in the Monitor, not the top-left panel.

- **Enroll checkbox in the Monitor** (2.1.16) — the roster lists every platform with
  a box that enrolls it. Asked in `6a32e38d5998009c24dcfc5a`. Deferred follow-up if
  clutter is reported: a "hide un-enrolled" filter.

## Next, in order

1. **Explain the controls people keep asking about** (docs + tips, no code): per-item
   "Min req" threshold for full-rocket loads, reserve `-1` as export-off, the Fastest /
   Most surplus toggle, the per-pad master switch. Three users asked for things that
   exist: `6ac15eb9c1ea3cdd42488890`, `6a3862b69d6c48c2081c753a`, `6a32e38d5998009c24dcfc5a`.
   Bring README "Known limits" (stops at v1.8) up to date in the same pass.
2. **"Unrequested cargo aboard: X" on a ship's Monitor row** — `6a507dd0471976b35c36ecaf`
   (100,000 concrete stuck aboard), `6a729e536540ec000185d8be`. Read-only; the safe
   half of the stuck-cargo complaints.
3. **Player-set wait time at a stop** — one request, `6b088d5c090bdbff8d9f363c`. Today
   hardcoded at 18000 ticks in `scripts/dispatcher.lua`; the watchdog window is derived
   from it and must move with it.

## Larger features (no outside demand found yet)

- **Multi-stop milk run** — plan `docs/plans/20260613-multi-stop-routes.md`, Tasks 2+.
  `source → dest1 → dest2 → home` when one source covers small demands on two or three
  planets. The top-up variant (two sources → one destination) stays out of scope.
- **Trade ledger / statistics tab** — bounded ring buffer of completed deliveries plus
  pure aggregation: per-planet imports/exports, per-ship trips, fleet utilization.
- **Starvation forecast in the Demand view** — EMA of each planet's consumption per
  `(item, quality)`; show "stockout in m:ss" beside the inbound ETA. Display-only first.
- **ETA on the top-left panel rows.**

## Worth exploring (design decision before any code)

- **A platform in orbit as a trade node (space hub)** — `6a483eac4e797ad39b13be4c`, answered
  "planned for v2.1". Unknown: whether a hub request can name platforms as a source
  through the runtime API; confirm that seam in-engine first.
- **Pin a source planet per item** — `6a460901ad332877d0085de4`. Reserve `-1` excludes a
  planet today; nothing selects one.
- **One-off "rush this order"** — `6a729e536540ec000185d8be`. Unknown: temporary priority
  bump vs a real one-shot order type.
- **Construction ghosts as demand** — headline of the competitor Interplanetary
  Logistics. A second demand source, so it changes "landing-pad requests are the demand".

## Declined

- **Circuit-declared or rocket-prefilled exports** (`6a8e528621b7d8041c79349f`) — a wrong
  signal sends a ship that can never fill. Workaround: one roboport plus a provider chest.
- **Auto-dumping leftover cargo** — breaks "never insert or remove", and would dump fuel
  and ammo.
- **Platform folders in the Monitor** — Space Platform Organizer - Enhanced already does
  folders, search and favourites; point users to it.
