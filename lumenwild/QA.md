# LUMENWILD 0.3.0 — Public Beta / production candidate

Released features:
- Original procedural open world; WebGL static geometry split into chunks with conservative AABB/frustum culling, spatial collision hash, day/night lighting. Canvas fallback precomputes terrain and trails, bounds remote geometry and uses compositor atmosphere. Adaptive quality, independent movement/render/network timing, modal throttling, idle/hidden tab handling.
- Presence limited to the closest 32 peers within 55 world units, optimistic position updates, movement cap, blocked-account exclusion, backoff and reduced per-heartbeat SQL work.
- Social panel refreshes relationship state every four seconds while open. Free gameplay unchanged; existing character records retained.
- Premium collection: Aurora USD 4.99, Ember USD 4.99, Starlight USD 7.99 (provisional prices only). Clothing never changes progression or combat. Server-only catalog, account-isolated ledger, checkout idempotency, verified webhook, refunds/replays, separate test/live entitlements. Checkout disabled by default and remains disabled in this release.
- Hosted login still protects profiles and state; visitors can choose Google on the hosted authentication screen. Independent game-branded Google OAuth is not available on this Sites configuration. Existing player IDs preserved.

## Verification
- 19/19 automated test groups pass (API, quest chain, social, commerce with mocked provider, replay/refund, renderer geometry and collision). Build and artifact validator pass.
- Loopback HTTP test through the actual local HTTP server with 40 independent simulated clients and ephemeral SQLite: 500 requests, 0 failed, 439 heartbeats, p50 47.6 ms, p95 110.8 ms, max 120.5 ms, bounded 32 nearby peers. Two independent clients traversed quest chain and received cooperative reward with independent progress. Run `npm run test:multiplayer`.
- Two browser tabs with dev-only isolated QA identities: both online and visible, request sent, accepted, both confirmed friendship on refresh. The initial UI did not refresh the pending state automatically; fixed in 0.3.0. Dev-only identity injection is absent in production artifact.
- Canvas software microbenchmark 960 × 540, 80 samples per version, same machine and motion sequence: old median 6.22 ms/p95 8.33 ms; new median 4.91 ms/p95 8.45 ms. Median improved ~21%; tail did not improve. This is draw-call wall time in a native software Canvas, not real hardware FPS.
- Browser tested old saved character, inventory/quest HUD, new shop with disabled purchase controls and no actual orders, graphics settings. WebGL unavailable in cloud browser; fallback used.

## Release gates
- Google provider selection through hosted identity works as offered on gateway but a completed real-user Google login and direct OAuth migration are not validated.
- Multi-user **public** production test with real authenticated accounts, long-duration load, hardware WebGL/mobile/Safari performance, backups and moderation operations remain open. No test identity in public runtime.
- Merchant account, approved policies, tax/currency handling, real provider sandbox, reconciliation and refund/dispute operational workflow required before enabling paid checkout. No payments collected. See COMMERCE_RUNBOOK.md.

## Production smoke check
Published 0.3.0 on hosted runtime; `/health` returned `{ok:true,version:"0.3.0",database:true,commerce:"off",auth:"hosted"}`. Anonymous shop access rejected. Landing and hosted Google provider selection verified. No actual payments or credentials entered.
