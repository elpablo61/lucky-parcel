# Lucky Parcel — Gnome Tavern Hackathon

**Tagline:** Tavern gifts on Gno.land — lock GNOT in a parcel, friends grab a share; the luckiest grab wins the biggest slice.

**Realm:** `gno.land/r/<deployer>/luckparcel` (Onyx testnet, chain `onyx-1`)
**Status:** building — toolchain installed (gno v1.8.1), concept locked, code in progress.

## Why this concept (originality)

Checked 20+ concepts against live gno.land / Onyx realms (8 Dec 2026). Taken:
agent registries (deeds, aegis_attest, receipt), bounty boards (questboard,
gnomeboard2, questmaster, tavernquests, taproom, gild), ROSCA (arisan,
arisanku, CirclePot, Putaran), bets/games (tavernwagers, duels, liarsdice,
survivor2, bubblerumble), streaming/subs (trickle, patron, tipjar,
subscriptions), prediction (oracleboard, clarity, pool), crowdfund (moul +
Onyx), inheritance (heirrealm, Heirloom), commitment (promisebond), netting,
multisig (moul, strongbox, quorumvault), time capsule (moul), quadratic
funding (quorumcraft), merkle airdrop (merkledrop v0/v1, gnomic_airdrop,
launchpad), event tickets (admitone, gnoradio, eventix), name registry
(handles, r/sys/users, gnopm), insurance (Waag bank, Backstop/solvency),
lending (Waag bank, GnoLend, keel, ale_lend), auctions (hushbid house,
englishauction, dutchauction, Onyx auction), order book (GnoSwap limit,
game33), DAO (GnoSwap governance, hearthcouncil, flowdao, commondao),
quadratic voting (qvote), secret santa (yulecircle — itself a Gnome Tavern
entry, urim), notary (Sealbook), realm index (tavernindex, 35 projects).

**Free: red-packet / lucky-money gifts.** No realm on gno.land or Onyx does
grab-a-random-share gifting. Nearest neighbours are proofly3 (a quest-platform
raffle with staking — different mechanic and purpose) and bubblerumble (a
game). Lucky Parcel is a gifting primitive, not a game or a raffle: the
creator chooses the recipients' universe (open to anyone, one grab per
address), the pot is split, and nothing is staked or wagered.

## Mechanics

### Parcels (core)
- `CreateParcel(message, shares, mode, expiryUnix)` + send GNOT. Returns parcel id.
  - `mode 0 = Equal`: every grab gets floor(pot/shares); integer-division
    dust goes to the final grabber.
  - `mode 1 = Lucky`: each grab gets a random share of what is left:
    if it is the last share, it takes the remainder; otherwise a uniform
    random amount in [1, 2*remaining/sharesLeft] (twice the running average,
    the classic red-packet rule). Every grab is >= 1 ugnot and the grabs sum
    to exactly the pot — no dust is ever stranded.
  - Bounds: shares 1..100, pot >= shares ugnot, expiry 1h..30d from now,
    message <= 280 chars.
- `Grab(parcelID) int64` — one grab per address per parcel; pays immediately
  through the banker; returns the amount grabbed. Panics when the parcel is
  finished, expired, missing, or the caller already grabbed.
- `Cancel(parcelID)` — creator only, before the first grab: full refund.
- `Reclaim(parcelID)` — creator only, after expiry: unclaimed remainder back.
- Randomness is a transparent hash of (parcelID, grab index, block height,
  block time, creator). It is NOT a VRF and is documented as such — same
  honesty as proofly3 / yulecircle: anyone can recompute it once the draw
  block is known. Testnet gifts, small stakes.

### Sealed gifts (gift cards)
- `CreateGift(secretHash, message, expiryUnix)` + send GNOT. `secretHash` is
  the 64-hex sha256 of a secret phrase. Returns gift id.
- `ClaimGift(giftID, secret)` — sha256(secret) must equal the stored hash;
  pays the whole amount to the claimer, once only.
- `ReclaimGift(giftID)` — creator only, after expiry.
- `HashSecret(secret) string` — read-only helper so a giver computes the hash
  as a free query. Never execute it on-chain with the real secret (same
  pattern as yulecircle's CommitOf).

### Read-only + Render
- `Parcel(id)`, `Gift(id)`, `GrabbedOf(parcelID, addr)`, `Stats()` (parcels
  created, grabs, GNOT gifted, luckiest grab).
- `Render(path)`: home (open parcels, recent grabs, luckiest grab board),
  `/parcel/<id>`, `/gift/<id>`, `/help`.

## Money invariants (the product)
- `totalEscrow == sum(unclaimed parcel remainders) + sum(unclaimed gifts)`
  at all times; realm balance is asserted >= totalEscrow before every payout.
- State is updated BEFORE coins move (checks-effects-interactions).
- Funds accepted only from a direct user call (OriginSend guard) — a realm
  cannot spoof the sender.
- No admin key, no fee, no owner backdoor. A creator can only reclaim their
  own unclaimed funds, and only after expiry (or before the first grab).
- One grab per address per parcel — one wallet cannot drain a lucky parcel.
- Lucky-split math guarantees every grab >= 1 ugnot and all grabs sum to
  exactly the pot.

## Files
- `realm/luckparcel.gno` — the realm (stdlib + banker only, no exotic imports)
- `realm/luckparcel_test.gno` — tests: equal split sums to pot; lucky grabs
  sum to pot; double-grab panics; expired reclaim; gift wrong-secret panics;
  gift double-claim panics; HashSecret matches sha256.
- `README.md` — how it works, how to call it, demo transcript
- `DEMO.md` — demo video script + screenshots
- `SUBMISSION.md` — DoraHacks fields (name, tagline, repo, live link, video)

## Build log
- 8 Dec ~12:15 WIB — concept search done, 20+ concepts checked, red packet free.
- 8 Dec ~12:20 WIB — gno/gnokey/gnodev/gnoweb v1.8.1 installed, sha256 verified.
- 8 Dec ~12:25 WIB — cloning gnolang/gno v1.8.1 source for exact APIs + local tests.
- 8 Dec ~12:40 WIB — realm written (luckparcel.gno, ~600 lines). Key APIs
  verified against live Onyx realms: `chain`, `chain/banker`,
  `chain/runtime/unsafe`, `gno.land/p/nt/avl/v0` (Get returns 1 value, not 2).
- 8 Dec ~12:50 WIB — deploy key `luckparcel` created:
  `g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3` (mnemonic + passphrase in ~/,
  mode 600). Balance 0 — faucet claim needed (hCaptcha → browser/sayang).
- 8 Dec ~12:55 WIB — local RPC proxy `/tmp/gno-rpc-proxy.py` built + running
  on 127.0.0.1:26657 (gnokey ignores the egress proxy; official RPC hangs on
  POST abci_query from this VM — proxy forwards to Hazen's public Onyx RPC,
  verified: `gnokey query bank/balances/...` works).
- 8 Dec ~13:00 WIB — **`gno test` GREEN: 11/11 PASS** (run with
  `GNOROOT=/tmp/gno-src` from inside the checkout copy). Lessons: SetRealm /
  SetOriginSend must be called directly in the test body (frame-scoped);
  AbortsWithMessage matches the exact panic string.
- Next: faucet funding → deploy to Onyx → demo video → submit by 18 Dec 08:00 WIB.
