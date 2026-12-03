# Evolution — v0.1 demo

Cloudflare Workers: https://evolution.yosuke-gw.workers.dev/

Japanese mobile-first browser game. Five origins, different entry prices and initial attributes, uncapped integer stat upgrades, form-specific gains per 1,000 units, branching evolution and deterministic PvE bosses of other origins with three tiers. All prices, attributes, boss formulas and branches are provisional. Demo starts with 100,000,000 fictitious units and stores progress only in localStorage. Boss wins grant completion records, not currency. No real account credentials or shared currency are accepted. `/api/status` reports demo mode; all other API routes fail closed.

## Deployment
`worker.mjs` is a self-contained ES module uploaded directly through the Cloudflare Workers API, with no external packages or storage bindings. Deployment source commit `3e4db1dd21fcbbcc686591999cfbc7ac7810272c`. Worker creation and workers.dev enablement confirmed by control-plane API. Public HTTP access and physical browser rendering were not independently verified in this environment. Logic smoke checks exercised purchases, upgrades, evolution, branching, invalid actions, boss victory and replay prevention; these are not production security or browser tests.

## Production integration gate
Use a dedicated server-to-server identity integration scoped to Evolution, with revocable sessions, secure HttpOnly cookies, rate limiting, CSRF and origin checks. Never reuse privileged credentials in the browser or publish private school data. Actual shared-wallet purchases and evolution must use an authorized, idempotent, atomic ledger operation with server-calculated amounts and authoritative state; no client-reported balances, direct privileged database access, or duplicate debits. Preserve existing balances and histories. A distinct development/fixture environment is required before enabling account login or spending. Existing systems are unchanged. No credentials are collected in the demo. Do not promote localStorage progress to production.
