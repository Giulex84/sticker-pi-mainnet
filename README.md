# Sticker.pi Mainnet

## App documentation · 14 November 2026

[Privacy Policy](privacy.html) · [Terms of Service](terms.html)

The privacy notice covers public gameplay rankings and sign-in metrics. The terms describe the optional 0.01 Pi Bonus Pack.


Sticker.pi is a Pi SDK collectible skill game with daily challenges and permanent themed albums.

## Evidence and release alignment — 2026-10-31

- Technical release: 1.1.2. This is separate from Pi SDK version 2.0 and the Developer Portal listing version.
- Production source baseline: `3ac95fa851bf767ebf871109fc78206cdc122f13`; Vercel production was READY at verification. This establishes build/source mapping, not authenticated end-to-end functionality.
- User-supplied Developer Portal screenshots: Mainnet Ecosystem Listing In Review; listing version update 1.0.0 → 1.0.1 pending; PiNet Active; app-wallet application pending; multisig Pending Pi Core Team Review.
- Auction domain: stickers.pi — Claim Pending in supplied screenshots. Web URL ownership verification and PiNet activation do not establish auction-domain claim approval.
- No reviewer correction request or rejection reason has been acquired. Pending status alone does not identify a technical blocker.
- December 19, 2026 is a community-reported planning target, not an officially verified deadline.
- Portal updates require the owner's specific approval. Preserve pending requests; do not cancel them solely to equalize version labels.

## Release and deployment

- Release: **v1.1.2**
- App: https://sticker-pi-mainnet.vercel.app
- Private metrics: https://sticker-pi-mainnet.vercel.app/admin.html
- Mainnet-only repository and Vercel project. Testnet credentials, wallets and storage must remain separate.

## Play and collect

- A 30-second daily Sticker Catch challenge uses a server-issued seed and run identifier.
- Score **25 points** to earn one free pack per UTC day. Additional runs improve XP and the daily ranking.
- The free run pack belongs to the album selected when the run started.
- Each pack contains three different sticker types; repeated copies across packs become duplicates.
- Album 1, **Pioneer Collection**, contains the original 24 stickers.
- Album 2, **Ocean Wonders**, contains 24 new ocean-themed stickers and unlocks after Album 1 reaches 24/24.
- Album 3, **Cosmic Explorers**, contains 24 space-themed stickers and unlocks after Albums 1 and 2 are complete.
- Selecting Album 2 or Album 3 for the first time grants a free starter pack for that album.
- Album collections and pack inventories are separate. Switching albums preserves both.
- Each album has a one-time collector badge, +250 XP and +3 celebration packs for that album.
- English and Simplified Chinese are available. Daily quests and streak days reset at 00:00 UTC.

## Duplicate conversion

Choose a missing sticker in the Duplicates screen of the active album. Costs are 4 extra copies for common, 8 for rare, 16 for epic and 24 for legendary stickers.

The server quotes the exact copies to consume, using lower rarities first and retaining one copy of every sticker. Only duplicates from the target album can be consumed. A custom accessible confirmation dialog shows the target, sources and cost before the irreversible conversion.

A durable conversion identifier lets the client recover a lost response. The collection and receipt are written atomically with a snapshot comparison. Recovery stays bound to the target album even if another tab changes selection.

Peer-to-peer exchange, Mainnet A2U rewards and community drops are not active.

## Pi payments and compatibility

- SDK: sandbox false; login through Pi SDK and server-side /v2/me verification.
- Only user_to_app, Pi Network, 0.01 Pi payments for sticker_bonus_pack_mainnet_v1 are accepted.
- New purchases include albumId and an album-specific memo in the official payment metadata.
- Verified payment metadata determines pack delivery, even if album selection changes.
- Legacy payments without albumId and the original Sticker.pi Bonus Pack memo still deliver to Album 1.
- The backend checks user, network, direction, amount, product, memo, cancellation state and final transaction verification.
- Purchase identifiers prevent repeat fulfillment.
- The app never requests wallet passphrases, private keys or seed phrases.

## Existing-player migration

Existing collection indices 0–23 remain Album 1; new indices 24–47 belong to Album 2. Legacy packs migrate into packsByAlbum[1]. XP, levels, streaks, badges, paid-purchase records and gameplay receipts are preserved. No reset or destructive database migration is required.

activeAlbum selects the displayed inventory; packs remains a compatibility alias. New pack-opening requests include albumId. Older requests default to Album 1 and cannot consume Album 2 packs.

## Storage and environment

Redis namespace: sticker:mainnet:

Required Vercel variables:
- PI_API_KEY: paired Mainnet app key
- UPSTASH_REDIS_REST_URL
- UPSTASH_REDIS_REST_TOKEN

Optional:
- STICKER_ADMIN_USERNAME: owner username, defaults to Giulex84
- STICKER_METRICS_SECRET: HMAC key for aggregate metrics, falls back to PI_API_KEY

Never commit or print credentials.

## Metrics and public documents

The owner-only dashboard reports successful sign-ins (including repeats), distinct authenticated accounts per UTC day and returning accounts seen on an earlier UTC day. A marked returning-account total is incomplete when some days have no returning-account count. Runs, purchases, conversions and album-completion analytics are historical only. Sum of daily users means active user-days, not distinct people over the period. Telemetry is best effort and is not a wallet balance or inventory audit.

Privacy: https://sticker-pi-mainnet.vercel.app/privacy.html
Terms: https://sticker-pi-mainnet.vercel.app/terms.html

## Validation

Run npm test for mocked UI, state and API tests, including migration, album isolation, starter and completion rewards, replay, lost responses, concurrency, conversion confirmation and legacy/new payment routing. Dashboard aggregation (`check-admin.cjs`) and recovery UI checks are included.

A live authenticated Pi Browser check is still required for mobile appearance and actual purchase completion on each unlocked album. Automated tests do not execute live payments.

## Gameplay XP packs (v1.1.2)

Verified run XP advances a separate 500-XP pack meter. Up to three XP packs can be earned per UTC day, in addition to the existing daily score pack. Partial progress carries to the next day; after the cap, further run XP increases the level only and does not advance the pack meter. Packs belong to the album selected at run start. Opening packs and completing albums do not advance this meter. Existing level XP is preserved and is not backfilled into the new meter.

XP packs and completed runs are gameplay state. The current admin dashboard does not report new XP-pack or run events; see the login-only analytics notes below.

Daily skill goals: complete three verified runs, reach 90% accuracy with at least 20 attempts in one run, and reach a 15-hit combo. Completing all four daily goals (including the 25-point daily pack goal) grants one additional pack per UTC day, atomically with the qualifying run, to the album bound to that run. The bonus is separate from the three-pack XP cap and grants no XP. Existing users who already completed all four goals receive the bonus on their next valid run that UTC day. The server persists the reward flag with inventory and the run receipt; retries cannot grant it twice. Existing daily and 500 XP pack rewards are unchanged. Accuracy uses the unrounded ratio, floored for display; counters reset at 00:00 UTC.


## Mainnet persistence and recovery

Player writes check both the saved snapshot and the current lock owner before committing. Expired writers cannot replace newer inventory, runs or payment delivery. A Redis command error or malformed player JSON fails closed; no default player is saved over unreadable existing data.

New pack openings retain a separate per-user durable receipt, committed atomically with inventory. The recent 20 receipts remain in the player record for compatibility. Pending client openings keep the same identifier and album across a lost reply, including recovery when the displayed pack balance is zero. Existing cached receipts remain honoured; identifiers already evicted by earlier releases cannot be reconstructed or backfilled safely.

Conversion keeps its existing atomic snapshot comparison and now also verifies lock ownership. Daily best-result comparison and ranking writes are atomic; retrying a newly recorded run repairs a ranking update that failed after player progress committed, without adding XP or rewards again. Run telemetry uses the server-selected run day across midnight. Telemetry remains best effort: a process interruption between inventory commit and telemetry may omit an event, and aggregate counts are not a financial or inventory ledger.

When payment completion cannot be confirmed, the client offers recovery of the previous payment instead of creating another purchase. A cancellation confirmed by the server lookup clears the pending request without granting inventory. Pending payment identifiers are cached for reload recovery; album delivery still depends solely on the official payment lookup validated by the server.

`npm run check:build` checks every inline script, native ESM endpoint/module and deployment JSON; this static project has no framework bundle. `REDIS_TEST_SERVER=/path/to/redis-server npm test` also runs actual Lua against a fresh local Redis process with persistence disabled. Set `REDIS_TEST_SERVER` for the full `npm test` command: the standalone Lua suite skips without it, but the attendance check in `npm test` requires it. `npm run test:redis` runs only that suite. Tests use dummy credentials and simulated Pi responses and never call Mainnet payments or storage.


## Minimal analytics release

New analytics collect successful Mainnet Pi logins, distinct daily accounts and returning accounts only. Other analytics events are ignored without storage writes. Legacy data is preserved; missing historical return counts are not reconstructed. Reports distinguish login-only collection from older activity counters. Payment receipts and gameplay persistence are unchanged.


## First-session guidance · 18 November 2026

A new player starts with one free pack. Before the first pack is opened, the dashboard highlights the existing recoverable pack-opening action. After the first opening, players can go directly to the daily challenge. The normal server-verified reward and purchase paths remain the source of truth.



## Album 3 — Cosmic Explorers · 21 November 2026

Adds 24 space-themed stickers at indices 48–71. Album 3 unlocks after both earlier albums are complete. Selecting it for the first time grants one free starter pack. Its Cosmic Collector badge, +250 XP and three celebration packs are awarded once on completion.

Packs, duplicates, conversions, run rewards and optional purchases remain bound to their album. Existing collection indices 0–47, XP, badges, purchase receipts and prior inventories are preserved; legacy players acquire an empty third inventory without resets or XP backfill. Existing daily reward caps remain shared across albums.

English and Chinese album navigation are included. Automated checks cover migration, unlock, one-time starter/completion, album-specific pack recovery/conversion, daily reward binding and simulated official payment routing. Actual Pi Browser appearance and real payment completion still require a separate live check.