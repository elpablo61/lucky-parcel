# Lucky Parcel — demo video script

**Length target:** 2–3 minutes. **Format:** screen recording, gnoweb + terminal.
Record AFTER the Onyx deploy (needs faucet funding first). No voiceover
needed — on-screen captions carry it; keep the terminal visible so every
claim is checkable.

## 0:00 — Hook (gnoweb home, 15s)
- Open the realm page. Caption: "Lucky Parcel — tavern gifts on Gno.land."
- Point at the stats line: parcels, grabs, GNOT gifted, escrowed.
- Point at the luckiest-grab line.

## 0:15 — Create a lucky parcel (terminal, 30s)
- `gnokey maketx call ... -func CreateParcel -args "tavern night" -args 5 -args 1 -args <expiry> -send 10000000ugnot ...`
- Show the returned parcel id. Caption: "10 GNOT locked in parcel #1 — 5 lucky shares."
- Refresh the gnoweb home: parcel #1 listed, "10 GNOT left, 0/5 grabbed, lucky".

## 0:45 — Grabs (terminal, 45s)
- Three different keys call `Grab(1)`. Show each returned amount on screen.
- Caption: "One grab per address. Random shares — they sum to exactly the pot."
- Refresh the parcel page: grab list with three different amounts, "3 / 5".

## 1:30 — Sealed gift (terminal + gnoweb, 30s)
- `HashSecret("open-sesame")` as a free query → copy the hex.
- `CreateGift(<hex>, "for alice", <expiry>) -send 5000000ugnot` → gift #1.
- Wrong secret: `ClaimGift(1, "open-sesam")` → show the abort ("wrong secret").
- Right secret: `ClaimGift(1, "open-sesame")` → 5,000,000 ugnot paid.
- Gift page shows "claimed".

## 2:00 — Equal split + dust (terminal, 20s)
- Create an equal parcel: 10,000,001 ugnot, 3 shares. Grab with three keys.
- Show the third grab is 3,333,335 (dust goes to the last grabber) and the
  escrow is now 0. Caption: "No dust is ever stranded."

## 2:20 — Close (gnoweb home, 10s)
- Home page: updated stats, recent grabs, luckiest grab.
- Caption: "Lucky Parcel — no admin key, no fee. Code + tests on GitHub."

## Shots to capture as stills (for the submission page)
1. Home page with an open parcel.
2. Parcel page with 3+ grabs listed.
3. Terminal: three Grab outputs with different amounts.
4. Terminal: wrong-secret abort + successful ClaimGift.
5. `gno test` output: 11/11 PASS.

## If the deploy is still blocked at record time
Record the local test run instead (`GNOROOT=/tmp/gno-src gno test -v ./realm`
— all 11 tests, including the exact-sum lucky property and the balance
reconciliation), plus a walkthrough of the code. Label it clearly as a
pre-deploy demo; re-record the on-chain version once the faucet funds the key.
