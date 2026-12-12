# Lucky Parcel — DoraHacks submission fields (Gnome Tavern)

**Status: SUBMITTED 12 Dec 2026 — DoraHacks BUIDL 54252, Under Review.
Realm LIVE on Onyx (re-verified 12 Dec 2026: 1 parcel, 1 gift, 3 grabs).**

## Fields

- **Name:** Lucky Parcel
- **Tagline:** Tavern gifts on Gno.land — lock GNOT in a parcel, friends grab a share; the luckiest grab wins the biggest slice.
- **Track / category:** None (no theme constraint). A Gno realm + gnoweb app.
- **Team:** solo — Agung Darojah (elpablo61 / @elzardin).
- **Repo:** https://github.com/elpablo61/lucky-parcel (public, MIT)
- **Live realm (Onyx testnet):** `gno.land/r/g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3/luckparcel`
  — view at https://onyx.testnets.gno.land/r/g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3/luckparcel
  *(LIVE — verified 11 Dec 2026; deployer balance 63,895900 ugnot)*
- **Demo video:** `demo-video.mp4` in repo (56s, captioned, built from live
  realm stats/tx); script in `DEMO.md`.
- **Short description:**
  Lucky Parcel is a Gno.land realm for social gifting. Anyone locks GNOT in a
  parcel and friends grab a share — equal split, or a lucky draw where each
  grab is a random slice of what is left and all grabs sum to exactly the pot.
  A sealed gift is the same idea for one person: GNOT locked behind the sha256
  of a secret phrase, claimable only by whoever knows it. No admin key, no fee,
  no staking — the realm only ever pays out what it owes, with the escrow
  invariant pinned by 11 passing `gno test` tests.

## Checklist

- [x] Genuine Gno realm, written fresh (no copy of an existing project)
- [x] Originality checked: 20+ concepts verified against live gno.land/Onyx
      realms; red-packet gifting is free (see DESIGN.md)
- [x] `gno test` green: 11/11 (splits, gifts, cancel/reclaim, validation, render)
- [x] README + demo script + design doc
- [x] Deploy key funded (balance 63,895900 ugnot, verified 11 Dec 2026)
- [x] Realm deployed to Onyx + live link verified (11 Dec 2026)
- [x] Demo video recorded (`demo-video.mp4`, 56s captioned)
- [x] Submitted 12 Dec 2026 — BUIDL 54252 Under Review (deadline 18 Dec 08:00 WIB)

## Blocker: faucet needs a browser (hCaptcha)

The Onyx faucet (`https://faucet.gno.land`, also
`https://faucet.onyx.testnets.gno.land`, amounts 100/200/300 GNOT) requires
an hCaptcha token. A direct claim without a captcha is rejected. A subagent
cannot open a browser, so this step needs the parent agent (a browser task on
https://faucet.gno.land) or sayang (two taps on his phone).

Exact funding needed:

| Key | Address | Amount |
|---|---|---|
| `luckparcel` (deployer) | `g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3` | 100 GNOT (deploy ~35 + demo parcels + gas margin) |

Key material: mnemonic + passphrase are stored at
`~/.gnokey-luckparcel-mnemonic` and `~/.gnokey-luckparcel-passphrase`
(mode 600, outside the repo — never commit them).

Verify after claiming:

```bash
gnokey query bank/balances/g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3 --remote 127.0.0.1:26657
# needs the local RPC proxy: nohup python3 /tmp/gno-rpc-proxy.py &
# (gnokey ignores the egress proxy; the proxy forwards to Hazen's Onyx RPC —
# the official RPC hangs on POST abci_query from this VM)
```

Then deploy:

```bash
export PATH="$HOME/.gno/bin:$PATH"
PASS=$(cat ~/.gnokey-luckparcel-passphrase)
printf '%s\n' "$PASS" | gnokey maketx addpkg \
  -pkgpath gno.land/r/g13rw568d8ln3a52x70r8syk4yxk4ue9k7rgkes3/luckparcel \
  -pkgdir ~/workspace/hackathons/gnome-tavern/realm \
  -gas-fee 1000000ugnot -gas-wanted 8000000 \
  -chainid onyx-1 -remote 127.0.0.1:26657 \
  --insecure-password-stdin -broadcast luckparcel
```
