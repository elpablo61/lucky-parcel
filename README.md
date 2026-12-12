# 🎁 Lucky Parcel — Tavern Gifts on Gno.land

**Tagline:** Lock GNOT in a parcel, friends grab a share — the luckiest grab wins the biggest slice.

Lucky Parcel is a Gno.land realm for social gifting. Anyone locks GNOT in a
**parcel** and friends grab a share of it, or seals a **gift** behind a secret
phrase only its recipient knows. No admin key, no fee, no staking, no
wagering — the realm only ever pays out what it owes.

Built for the **Gnome Tavern Hackathon** (DoraHacks, closes 18 Dec 2026).

## Live deployment

- **Testnet:** Onyx (`onyx-1`)
- **Realm:** `gno.land/r/g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3/luckparcel`
- **View it:** https://onyx.testnets.gno.land/r/g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3/luckparcel
- **Status:** LIVE on Onyx (re-verified 12 Dec 2026: 1 parcel, 1 gift, 3 grabs,
  7.309311 GNOT gifted), tests green (11/11 at build). Submitted to the Gnome
  Tavern hackathon on DoraHacks as BUIDL 54252 (Under Review); 56-second
  captioned demo video in `demo-video.mp4`.

## How it works

### Parcels

```
CreateParcel(message, shares, mode, expiryUnix) + send GNOT  → parcel id
Grab(parcelID)                                                → ugnot paid to you
Cancel(parcelID)        # creator, before the first grab      → full refund
Reclaim(parcelID)       # creator, after expiry               → unclaimed rest back
```

- `mode 0 = Equal`: every grab gets `pot/shares`; integer-division dust goes
  to the last grabber.
- `mode 1 = Lucky`: every grab gets a random share of what is left — uniform
  in `[1, 2*remaining/sharesLeft]`, the classic red-packet rule. Every grab is
  ≥ 1 ugnot and all grabs sum to **exactly** the pot. No dust is ever stranded.
- One grab per address per parcel — one wallet cannot drain a lucky parcel.
- Bounds: shares 1–100, pot ≥ shares ugnot, expiry 1 hour–30 days from now,
  message ≤ 280 chars.

### Sealed gifts

```
HashSecret(secret)                       # free read-only query (Eval, never Execute)
CreateGift(secretHash, message, expiryUnix) + send GNOT  → gift id
ClaimGift(giftID, secret)               # whoever knows the secret, once only
ReclaimGift(giftID)                     # creator, after expiry
```

`secretHash` is the 64-hex sha256 of the secret phrase. Compute it with
`HashSecret` as a free query — executing it on-chain would broadcast the
secret in a transaction.

### Read-only + pages

```
ParcelJSON(id) / GiftJSON(id) / GrabbedOf(parcelID, addr) / StatsJSON()
Render("")            # home: open parcels, recent grabs, luckiest grab
Render("parcel/1")    # one parcel + its grabs
Render("gift/1")      # one sealed gift
Render("help")        # how it works
```

## Money rules

Every rule is covered by a test in `realm/luckparcel_test.gno` (11 tests,
`gno test` green):

- `totalEscrow` always equals the sum of every unclaimed parcel remainder
  plus every unclaimed gift; the realm balance is asserted against it.
- State is updated **before** coins move (checks-effects-interactions).
- Funds are accepted only from a direct user call (`unsafe.OriginSend`), so
  a realm cannot spoof the sender.
- No admin key, no fee, no owner backdoor. A creator can only reclaim their
  own unclaimed funds, and only after expiry (or before the first grab).
- Lucky-split math guarantees every grab ≥ 1 ugnot and all grabs sum to
  exactly the pot (property-tested over multiple pot/share combinations,
  including `pot == shares`).

## Fairness note

Lucky draws are **transparent, not random**: each share is hashed from the
parcel id, grab index, block height, block time and creator, so anyone can
recompute it once the block is known. Gno has no VRF today — this realm does
not pretend otherwise. Testnet gifts, small stakes.

## Try it (after deploy)

```bash
# 1. Create a lucky parcel: 10 GNOT, 5 shares, expires in 1 day
gnokey maketx call -pkgpath gno.land/r/g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3/luckparcel \
  -func CreateParcel -args "tavern night" -args 5 -args 1 -args <expiryUnix> \
  -send 10000000ugnot -gas-fee 1000000ugnot -gas-wanted 8000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  -broadcast <your-key>

# 2. Grab a share (anyone, once per parcel)
gnokey maketx call -pkgpath gno.land/r/g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3/luckparcel \
  -func Grab -args 1 -gas-fee 1000000ugnot -gas-wanted 8000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  -broadcast <your-key>

# 3. Read the parcel
gnokey query vm/qeval -remote https://rpc.onyx.testnets.gno.land:443 \
  -data "gno.land/r/g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3/luckparcel.ParcelJSON(1)"
```

## Run the tests

```bash
# needs a gnolang/gno checkout for the stdlib + p/nt packages:
git clone --depth 1 --branch v1.8.1 https://github.com/gnolang/gno /tmp/gno-src
GNOROOT=/tmp/gno-src gno test ./realm
# ok — 11 tests pass
```

## Project structure

```
realm/
  luckparcel.gno       # the realm (stdlib + chain/banker + p/nt/avl only)
  luckparcel_test.gno  # 11 tests: splits, gifts, cancel/reclaim, validation, render
  gnomod.toml          # module gno.land/r/g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3/luckparcel
DESIGN.md              # concept, originality check, mechanics, money invariants
DEMO.md                # demo video script
SUBMISSION.md          # DoraHacks fields
```

## Originality

Checked 20+ concepts against live gno.land / Onyx realms (8 Dec 2026):
agent registries, bounty boards, ROSCA, bets, streaming, prediction,
crowdfund, inheritance, multisig, time capsule, quadratic funding, merkle
airdrop, event tickets, name registry, insurance, lending, auctions, order
book, DAO, quadratic voting, secret santa, notary, realm index — all taken.
**No realm on gno.land or Onyx does grab-a-random-share gifting.** Nearest
neighbours are proofly3 (a quest-platform raffle with staking) and
bubblerumble (a game); Lucky Parcel is a gifting primitive, not a game or a
raffle. Full list in `DESIGN.md`.

## License

MIT — see `LICENSE`.
