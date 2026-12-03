# Evolution — v0.2

Cloudflare Workers: https://evolution.yosuke-gw.workers.dev/

Japanese mobile-first browser game. Five origins, different entry prices and initial attributes, uncapped integer stat upgrades, form-specific gains per 1,000 units, branching evolution and deterministic PvE bosses. No-scroll screen navigation and illustrated seven-axis radar selector. Game economy and progress remain a local, explicitly marked trial; no actual shared currency is debited. Guest and authenticated trial storage are isolated.

## KGS identity
Dedicated server-to-server KGS Evolution audience, using attendance number and existing personal PIN, separate credential and token digest scope. KGS login/verify/logout endpoints are maintained on KGS01 migration/cloudflare-workers (commit 2f56575d8bc07bdcbe4bda8a2a3c7491a409c8bb). Shared KGS rate limiting, revocation and session expiry are retained. Secure HttpOnly SameSite=Strict cookie; fixed HTTPS upstream with redirects rejected; no PIN or secret in the repo. No registration, admin access or class API access. Authenticated profile keys are pseudonymous, and guest progress is not promoted. Authenticated gameplay is still client-only trial, not authoritative game state.

## Deployment
The self-contained `worker.mjs` is uploaded to Cloudflare via API, with `global_fetch_strictly_public` and `fetch_redirect_error`. Provision `KGS_EVOLUTION_INTEGRATION_SECRET` as a dedicated server-side secret on both Workers, never in source. Current app source commit e63d0da6607dfcecfac291298424df816e03c6b1. KGS CI succeeded. A public browser probe with a synthetic invalid session was rejected as authentication required after HTTPS transport correction; no real account credential was used. Successful real-user login and physical device rendering still require verification.

## Production wallet gate
Before enabling actual spending or shared game data, use an authorized, idempotent atomic ledger operation with server-calculated amounts and authoritative state. Preserve balances and histories. No direct privileged DB access or client-reported balances. Use isolated fixtures for security and transaction tests. Do not promote localStorage progress to production.
