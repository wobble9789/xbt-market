# XBT Market — notes for Claude

Handover from the long build sessions (October–November 2026). The code, `README.md`,
`docs/PROTOCOL.md` and `docs/ARCHITECTURE.md` describe *what* the app does; this file holds
what they do not: how the owner works, decisions taken, where testing stands, and traps.

## The project in one paragraph

A Nostr marketplace paid in XBT (Bitcoin BLAKE2b, the chain split from Bitcoin at block
961,640). Static Preact/Vite PWA on GitHub Pages (`https://wobble9789.github.io/xbt-market/`)
plus a small Cloudflare Worker "service" (`server/`). Listings are NIP-99, trades are NIP-17
gift-wrapped rumors whose state is a pure reducer (`src/lib/trade/protocol.js`). Payment:
2-of-3 P2WSH escrow (buyer, seller, arbiter; sighash 0x21), or direct on-chain / Lightning (NWC).

## How the owner wants to work

- **Language:** answer in Dutch, short and concrete. End every round with a numbered,
  step-by-step "Wat jij nu doet / moet testen".
- **Do everything asked.** If something cannot be done, say so in an explicit list
  ("niet gedaan / kan niet") rather than leaving it out silently.
- **Careful over fast:** "Dit is kritieke software." Check your own work, run the tests,
  then ship. Fewer test rounds for the owner is the goal.
- **Ship flow** (merging is authorised): branch `claude/repo-exploration-setup-ydttg9`
  (recreate from `origin/main` each round; GitHub deletes it on merge) → commit → PR →
  wait until all CI checks are green → merge → wait for the deploy on main → report.
- **Privacy, ask first.** Never publish anything that identifies the owner (names, e-mail,
  account names, subdomains) without asking. A NIP-05 username once leaked the Cloudflare
  account name onto public relays; see "Service" below. The bug-report e-mail address only
  ever lives in the `BUG_REPORT_EMAIL` secret, never in code or docs.
- **UI texts:** no company or app names in instructions (no "Marktplaats", "Start9",
  "Shrike", "Sparrow", "Bisq"… in help texts); generic wording for new users, not for the
  owner as tester. Import/profile fields may name the sites they are about.
- **No address reuse:** payout addresses come from the user's wallet key (xpub/descriptor),
  a fresh unused one per trade (`src/lib/payout.js`). Silent payments are not possible
  (P2WSH escrow inputs are not eligible; no BLAKE2b wallet supports them).
- **The test plan** (`public/testplan.html`, live at `…/testplan.html`) holds only what needs
  the owner's judgement or real accounts/money/sites. Everything objective goes in the e2e
  tests. Accounts are named Admin, Seller, Buyer, Arbiter, Dummy; steps per browser as
  `[Buyer]`, `[Seller]`, `[Arbiter]`; things that need something not yet set up go in dashed
  "Later" blocks with what is needed. Bump `KEY` (`xbt-testplan-vNN`) when the plan changes.
  The owner pastes results back with "Kopieer resultaten"; remove what passed and is unchanged.

## Decisions already taken (do not reopen without asking)

- Languages: English and Spanish only (`T('en', 'es')`). House style gold (#c9a227).
- Categories copy Marktplaats (36 main, 1,954 sub, models for some); synonyms per category
  in `src/lib/category-synonyms/`. Search also matches category names + synonyms.
- Chat first, then order from the chat. The order carries payment method, offer, delivery,
  and with escrow one of the seller's arbiters and the buyer's refund address. The buyer's
  shipping address comes from the account and reaches the seller **only after accept**.
- Escrow deposit: chosen by the seller on the listing (5–50 %, default 15 %), **the same for
  buyer and seller**. The seller's app refuses unequal deposits.
- Arbiters: the seller lists accepted arbiters on the listing; the buyer picks a shared one.
  Arbiters show their arbiter-profile name (never their account name), fee % and languages.
  Default trusted arbiter for every account: `DEFAULT_ARBITERS` in `src/config.js` (the project's own arbiter).
- Timers (Bisq-like): ship within 5 days (7 abroad); after shipping 10 days to arrive, then
  4 days to confirm or open a dispute; "Delivered" (or hand-over) starts the 4 days at once.
- The seller pre-signs the release when shipping, so the buyer's "Everything OK" pays out in
  one step. Tracking code is required for a carrier shipment.
- No auto-reserve after payment (the seller always accepts first); a hint offers "Mark as reserved".
- One account per browser: another tab logging in or out makes this tab follow
  (`src/lib/session.js`). Personal settings (address, country, payout, trusted arbiters…)
  are stored per account.
- Password is optional (encrypts the key on this device; asked after the browser was closed
  and before showing the nsec). Not asked on every refresh.
- Saved searches with Web Push via the service (cron every 10 min). The app only claims
  "also when closed" after the push registration really succeeded (Chrome-like browsers on
  Android without Google services cannot; Firefox can).
- AI assistant: any service that reads photos. Anthropic keys (`sk-ant-`) via the SDK,
  everything else via OpenAI-compatible `/chat/completions`; requests a service refuses from
  websites go through the service (`/api/ai`). OpenCode: address `https://opencode.ai/zen/v1`,
  key from the OpenCode console (Account → Personal API keys), a vision model.
- No manual exchange rate in the UI (fraud risk); rates from SafeTrade XBT/USDT × Coinbase.
- Import: bookmarklet (v8) + "Paste a link" via the service + eBay Seller Hub CSV.
  The "old bookmark version" warning was removed on request. "Paste copied data" removed.
  The bookmarklet does not work in Chrome-based browsers on a phone (stated in the app).

## Service (Cloudflare Worker)

- Deployed by the `build` job in `.github/workflows/pages.yml` when the secrets
  `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` exist (they do). The app is built with
  the Worker's address as `VITE_API_URL`.
- Secrets still **not** set (features off until they are): `SENDCLOUD_PUBLIC_KEY`,
  `SENDCLOUD_SECRET_KEY`, `PLATFORM_LN_ADDRESS` (labels; needs XBT-Lightning),
  `RESEND_API_KEY`, `BUG_REPORT_EMAIL` (bug e-mails), `ISSUES_TOKEN` (bug → GitHub issue).
  Without Sendcloud the app uses estimated shipping prices; `serviceInfo` (`src/lib/api.js`)
  tells the app what the service has set up.
- **Usernames are NIP-05 `name@<service domain>`, published in the user's kind 0 profile.**
  The free workers.dev address contains the Cloudflare account subdomain. The owner renamed
  that subdomain to a neutral one (Nov 2026). Profiles that still carry the old address show
  a warning in Account → Profile with "Save profile" (move) or "Remove the old address".
  Own domain: set the repository *variable* `SERVICE_DOMAIN` (e.g. `api.example.com`, on the
  Cloudflare account) and re-run the workflow; workers.dev is then switched off.

## Where testing stands (owner's manual test plan)

Passed and done: most of the plan, incl. IMP-9, AI-1, SRCH-1 (push with app closed), ACC-8.
Waiting for the owner, in this order:

1. Username migration after the subdomain rename (Account → Profile on each account).
2. Retests: USR-1 (username shown as text + Change), ZOEK-1 ("shoes" finds heels/boots),
   IMP-12 (eBay via `ebay.nl/sch/i.html?_ssn=<name>`, progress note), AI-2 (selling prompt,
   "Tell the AI about the item").
3. Real XBT with the owner's wallets: CNL-1, REAL-1 (escrow in one step), REAL-2 (direct
   on-chain), REAL-3 (dispute, arbiter rules for the honest side).
4. Later: SVC-2 (Sendcloud), SVC-3 (Resend), SVC-4 (GitHub token), BUG-2, SHP-2, and the
   Lightning block (WAL-2/3, LN-1/3/7/8) once the owner's XBT-Lightning node runs.

Known not possible / not done (tell the owner again if it comes up): silent payments;
insured shipping and automatic "delivered" from carrier tracking (needs Sendcloud);
bookmarklet in Chrome-based phone browsers; AI login with an account instead of an API key;
push on Android without Google services in Chrome-like browsers; dispute photos are not
encrypted (hard-to-guess links); Tor/.onion nodes only in Tor Browser; "Lock now" does not
lock other tabs of the same account.

## Testing

- `npm test`: unit tests (87). Must pass before every push.
- CI (`pages.yml`): unit + e2e matrix (Firefox desktop, Firefox phone, Chrome phone) ×
  shards (escrow, plan, other) against a real Bitcoin Knots regtest node. ~10 min.
  A main push whose exact tree already passed in its PR skips the tests and deploys.
- Running the e2e locally (mirrors the CI step "Build app and start …"):
  - regtest: `bitcoind -regtest -testactivationheight=blake2b@1 -rpcuser=u -rpcpassword=p
    -fallbackfee=0.0001 -txindex=1 -daemon`, a wallet `w` with 101 blocks mined;
    `KNOTS_CLI="bitcoin-cli -regtest -rpcuser=u -rpcpassword=p"` (plus `-datadir` if used).
  - `VITE_API_URL=http://127.0.0.1:8787 npm run build`, then in the background:
    `npm run sendcloud`, `ADMIN_NPUB=$(node test/e2e/testplan.e2e.mjs --admin-npub) npm run service:dev`,
    `npm run relay`, `npm run shim`, `npm run fixtures`, `npm run wallets`, `npm run blossom`,
    `npm run preview -- --port 4173 --strictPort`.
  - Test plan: build a second copy with `VITE_ADMIN_NPUB=$(node test/e2e/testplan.e2e.mjs --admin-npub)`
    into `--outDir dist-plan`, preview it on 4174, run `APP_URL=http://127.0.0.1:4174/ npm run test:plan`.
  - Browser: `CHROME=<path>` (else Firefox at `/usr/bin/firefox`); `MOBILE=1` for phone size.
- Traps:
  - Run the plan on a **fresh relay** (restart `npm run relay`): leftovers from an earlier run
    make dozens of steps fail with "Trade not found" and similar.
  - `ERR_CONNECTION_REFUSED` on every step means the local servers stopped, not a bug.
  - `pkill -f <pattern>` also kills the shell running it when the command text contains
    the pattern; stop processes in a separate command.
  - The regtest node's txindex can lag on a slow runner (the test waits up to a minute).
  - Browse must never overwrite a hash someone else navigated to (see `lastHash` in
    `src/ui/pages/Browse.jsx`); a regression there makes LST-1e flaky.

## Commit and PR conventions

Commit subjects say what changed for the user, in English. No model names in commits, PRs
or code. Use the attribution lines the session asks for.
