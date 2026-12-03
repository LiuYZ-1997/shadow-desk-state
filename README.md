# shadow-desk-state

Read-only, sanitized snapshot of the Shadow Garden 100 USDT demo desk.

This repository is **not** a trading interface. `state.json` contains no API keys, no secrets, and no local file paths. It is overwritten when the demo desk opens or closes a position, changes a hard stop, or completes a periodic reconciliation.

Muse and other static pages may poll the stable raw URL (CORS is enabled by GitHub Raw):

https://raw.githubusercontent.com/LiuYZ-1997/shadow-desk-state/main/state.json

The JSON schema matches the desk `/api/live` payload: `account`, `open_positions`, `live_prices`, `track_1_quant`, `track_2_event`, `hard_risk_gates`, `charts`, `state_updated_at_cst`, plus `server_time_cst` and `quote_source`.

Live marks and equity in the snapshot are point-in-time. Consumers should keep overlaying public OKX prices for real-time PnL, as Muse already does.

Note: `raw.githubusercontent.com` typically caches for a few minutes (`max-age=300`), so a poll interval of 30–60 seconds may briefly see a stale file after an update.
