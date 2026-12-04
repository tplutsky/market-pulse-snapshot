# Market Pulse snapshot (public, market-only)

Versioned JSON used by Todd’s private trading portal for a **free weekday refresh**.

This file is **market-wide data only**. It does **not** include holdings, account information, or API keys. The private portal keeps positions in its bundled copy and ignores any `positions` field served from this repository.

`generated_at` is an ISO 8601 timestamp in America/Los_Angeles. The portal uses a newer `generated_at` from this file when the fetch succeeds, and falls back to its bundled snapshot otherwise.

Public URLs:

- https://cdn.jsdelivr.net/gh/tplutsky/market-pulse-snapshot@main/snapshot.json
- https://raw.githubusercontent.com/tplutsky/market-pulse-snapshot/main/snapshot.json

Information only. Todd makes all allocation decisions. This is not a recommendation and not an offer to transact in any security.
