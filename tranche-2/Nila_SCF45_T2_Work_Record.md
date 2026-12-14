# Nila — SCF #45 Tranche 2 Work Record

14 December 2026 · @NilaDAO

## Summary

**A — USDC from EVM chains by CCTP.** **Done (8 December).** nila.land/unions moves an investor's USDC from Polygon to their own Stellar account by Circle's CCTP V2. It burns with `depositForBurnWithHook` to domain 27, addressed to Circle's `CctpForwarder` (`CBZL2…DF5T`), and finishes with `mint_and_forward` on Stellar, signed in the investor's wallet. A Ledger cannot sign that call (too large), so the page then sends it from a one-time key the Ledger funds with 3 XLM and merges back; the USDC still goes only to the account named at the burn. No Nila server is involved. The senior-capital entry path is written end to end: [SENIOR_GUARANTEE_POOL.md](https://github.com/NilaDAO/nila-soroban/blob/main/docs/SENIOR_GUARANTEE_POOL.md). Two mainnet transfers on 8 December, Polygon → Stellar, fee 0: 0.25 USDC (burn [0x82492659…](https://polygonscan.com/tx/0x824926596f6dcb0a223d3dc5e1dbb3969f430316535f30b3013e33359f05e2dd), mint [88e3c6bf48…](https://stellar.expert/explorer/public/tx/88e3c6bf488d1e7c9a8ccc4835e595d9ed8f1d63f45ba79a551b29bb22f9407e)) and 1 USDC (burn [0x5916b409…](https://polygonscan.com/tx/0x5916b40938db699147547b61ae474a9392d06fb146e980e86380163c55f4e4f1), mint [8981784b68…](https://stellar.expert/explorer/public/tx/8981784b680eab0380b50f6ff2a191a6fa7dadd421fe01082849525b9a3f04eb)). The investor was accepted on senior (`set_investor`, offshore) and the cap set to 5,000 USDC by the trust's 3-of-5; the first senior deposit, 1 USDC, is [561fb34008…](https://stellar.expert/explorer/public/tx/561fb3400872efd8b35347ce595e0a2a4faf958793d8fff795c06060822faabb).

**B — Tranches, Reflector, SEP-38.** Junior and senior run on mainnet; senior is a guarantee pool (23 November). fx_pool prices mint and redemption off Reflector since 27 November, with a 15-minute staleness guard, a 3 % circuit breaker, and the attester's FBIL fix only as fallback. SEP-38 `/info` and `/prices` are built from fx_pool's rate and live on anchor.nila.land since 8 December (release anchor-v0.3.0). Polygon book on Stellar: the members' book is moved (row 10); the GroundUp book stays on Polygon until the first Stellar cycle has closed, as the proposal's staged recoup has it (TAD §7). A mint and a redemption traced to a Reflector entry: done as an LP Collect and Bring, 9 December (row 11).

**C — Ramp safety.** On-chain dispute path for cash offers (`fx_pool.dispute_offer`, `resolve_dispute` by the union's 2-of-3 board). Escrows expire after 7 days. `max_scan` raised to ₹5,00,000 by the trust's 3-of-5. 48-hour upgrade timelock on every contract since 6 November. A full SEP-24 withdrawal was completed on 9 November (T1 record).

**D — Threat model and monitoring.** [THREAT_MODEL.md](https://github.com/NilaDAO/nila-soroban/blob/main/docs/THREAT_MODEL.md), [ALERTS.md](https://github.com/NilaDAO/nila-soroban/blob/main/docs/ALERTS.md) (rules live at indexer.nila.land), and [EVENT_SCHEMA.md](https://github.com/NilaDAO/nila-soroban/blob/main/docs/EVENT_SCHEMA.md). The event indexer at indexer.nila.land keeps every Nila contract event past the RPC's 7 days, plus the full Polygon history.

**E — One chain down.** The app was checked with Polygon or Stellar refused or hanging (7 December, demo mirror of mainnet). Two bugs were found and fixed: a Stellar title holder waited on Polygon; with Stellar refused, Assets fell back to the loader in a loop and showed no failed read. Now a failed read stays named while it retries, and the total shows "…", never ₹0. Both fixes are live in the app since 9 December (v0.5.21).

**Window 2.** 16 crop loans drawn on Stellar mainnet from 4 to 13 December: ₹264,204 cash to 12 borrowers.

## Contract upgrades and settings on mainnet

Each upgrade was proposed by the trust's 3-of-5 and executed after the 48-hour timelock.

| Contract | Applied (UTC) | Wasm | Tx |
| --- | --- | --- | --- |
| fund_core | 2026-11-23 08:35 | `c34abb996465…` | [559e7843…](https://stellar.expert/explorer/public/tx/559e7843a89743c57c2de90cf2b0716e14b64ee6ee78c9e328ac12c2821991ba) |
| fund_core | 2026-11-27 15:36 | `be7731fdd4ce…` | [66c62f5e…](https://stellar.expert/explorer/public/tx/66c62f5e4b8145901421147f60d2d8b7b57641837f0cf40dd565f6a509bfe69e) |
| fx_pool | 2026-11-27 15:39 | `e421405c39bb…` | [735be692…](https://stellar.expert/explorer/public/tx/735be69271d3e56327448d246b8dac27d3937993006c4eac5dce921415a20551) |
| senior | 2026-11-27 15:42 | `11079921e11f…` | [7b63ceca…](https://stellar.expert/explorer/public/tx/7b63ceca4f740037b3295383a1bde8e2866e7f4cafb7a91e9adee37bfa096d02) |

| Setting | When (UTC) | Value | Tx |
| --- | --- | --- | --- |
| `fx_pool.set_reflector` | 2026-11-27 15:46 | Reflector FX oracle `CBKGP…CJZC` | [d4ae5d32…](https://stellar.expert/explorer/public/tx/d4ae5d3254e3651e53d47b2a485f8b65c9abcdf1b86b86bfad3724f294e7476d) |
| `fx_pool.set_max_scan` | 2026-11-27 15:49 | ₹5,00,000 | [aa623395…](https://stellar.expert/explorer/public/tx/aa62339555f5ca0fad52d91dec3ffcc9d404a7d399b8f15ee6a39e11a8d236f0) |

## Window 2: crop loans drawn on Stellar

| Drawn (UTC) | Borrower (smart account) | Cash | Tx |
| --- | --- | --- | --- |
| 2026-12-04 06:18 | `CA4LE…4SH5` | ₹8,100 | [22243961…](https://stellar.expert/explorer/public/tx/2224396103e949ab29a22ab49f4c5d8523e660fc023fbd4d4354e3ea0de55dd9) |
| 2026-12-04 13:22 | `CB6ST…F2ZF` | ₹9,450 | [3fd38ab0…](https://stellar.expert/explorer/public/tx/3fd38ab0d297d26649550431f51f3d82d164f8c02db80615e380600972f0955b) |
| 2026-12-04 14:16 | `CB6ST…F2ZF` | ₹9,800 | [5ee5a9e0…](https://stellar.expert/explorer/public/tx/5ee5a9e04c58d6ad4241c983c081cc519143c71d1cc0f5759a0ea765b87f089d) |
| 2026-12-05 05:45 | `CCU2U…ZG23` | ₹9,900 | [987189bf…](https://stellar.expert/explorer/public/tx/987189bfda5774720b6d009872b733e3d3887c9603349ea12267180aadc3dab5) |
| 2026-12-05 05:55 | `CA7PI…E5U7` | ₹7,700 | [6a2094eb…](https://stellar.expert/explorer/public/tx/6a2094ebda426324472f45bd7ec46408e98d53981c3671506a8da59305d6e7b0) |
| 2026-12-05 06:55 | `CD4UA…HTYY` | ₹9,500 | [79b63564…](https://stellar.expert/explorer/public/tx/79b63564efc1bd7c0689e69f41762b85cd410ac1d730640c7a201e66ba5ed232) |
| 2026-12-05 15:36 | `CACVR…TPTO` | ₹9,850 | [d558c88a…](https://stellar.expert/explorer/public/tx/d558c88af68d3ee639b81abc10644c7fb9bef891a3c56eeb3434947fc6a3facd) |
| 2026-12-05 16:07 | `CBHLC…L2Y5` | ₹9,800 | [9ca17f2f…](https://stellar.expert/explorer/public/tx/9ca17f2fdc315d97443419c0ccd27a4fc70ac8107bcee7ff2afe5e2a96ec8f78) |
| 2026-12-06 07:13 | `CD74S…G3HE` | ₹9,850 | [61296b85…](https://stellar.expert/explorer/public/tx/61296b85db7c8f54ba4f64d2eb0cdb8446ed249a7f8b4882c5e7767e17fdeadb) |
| 2026-12-06 18:05 | `CDLZI…ONWM` | ₹17,250 | [566c8c13…](https://stellar.expert/explorer/public/tx/566c8c13d6061b1d4d1d8481582dd80154ffacf09c2d248c392ab2563a738da5) |
| 2026-12-06 18:06 | `CDLZI…ONWM` | ₹13,600 | [693f306a…](https://stellar.expert/explorer/public/tx/693f306a5e92b27a5e46a62cd650d3ce0153be170f66fd6df7767092aaaa859d) |
| 2026-12-06 18:08 | `CBXEE…4YDB` | ₹22,700 | [61cf6947…](https://stellar.expert/explorer/public/tx/61cf694728c25494ec4d4f291032acf184f56c39da114eebe3ed086b16ac5ee8) |
| 2026-12-06 18:10 | `CBXEE…4YDB` | ₹14,154 | [ffa7b7ed…](https://stellar.expert/explorer/public/tx/ffa7b7ed6982ee0df66dbf1723eed53155d076b53d1846a0ddc46c3b29f27974) |
| 2026-12-12 14:49 | `CA733…E72Z` | ₹17,250 | [4fbe98b5…](https://stellar.expert/explorer/public/tx/4fbe98b507155e277d7e551eb88254114ae0b81390bb4ab2e52d91f73b912236) |
| 2026-12-12 14:49 | `CA733…E72Z` | ₹39,900 | [09aa0667…](https://stellar.expert/explorer/public/tx/09aa0667c02ab6ae82fb8ed5cb4f02f1f74205e556c9f09a1c6ccd4df05348f2) |
| 2026-12-13 07:37 | `CCKMU…GRWW` | ₹55,400 | [39cdebe1…](https://stellar.expert/explorer/public/tx/39cdebe1fa08a02894ed719da7e683f403a564d4c6b87ae3b7f6859537ec76ce) |

Total ₹264,204. Every loan draws against an attested crop agreement (food token) in its crop-calendar window.

## Commitments

| # | Commitment | Status | Evidence |
| --- | --- | --- | --- |
| 1, 3 | USDC EVM → Stellar by CCTP; a completed mainnet transfer | Done, 8 Dec (nila.land/unions) | burn [0x5916b409…](https://polygonscan.com/tx/0x5916b40938db699147547b61ae474a9392d06fb146e980e86380163c55f4e4f1) · mint [8981784b68…](https://stellar.expert/explorer/public/tx/8981784b680eab0380b50f6ff2a191a6fa7dadd421fe01082849525b9a3f04eb) · deposit [561fb34008…](https://stellar.expert/explorer/public/tx/561fb3400872efd8b35347ce595e0a2a4faf958793d8fff795c06060822faabb) |
| 2 | Senior-capital entry path | Done | [SENIOR_GUARANTEE_POOL.md](https://github.com/NilaDAO/nila-soroban/blob/main/docs/SENIOR_GUARANTEE_POOL.md) |
| 7 | Junior-first funding and refill | Built and tested; refill shows from the first repayments (Feb 2027) | upgrade rehearsal S3 |
| 8 | Reflector rate, staleness guard, fix override | Done | [d4ae5d32…](https://stellar.expert/explorer/public/tx/d4ae5d3254e3651e53d47b2a485f8b65c9abcdf1b86b86bfad3724f294e7476d) |
| 9 | SEP-38 quotes from Reflector | Live on anchor.nila.land, 8 Dec (anchor-v0.3.0) | nila-anchor PR #11, release anchor-v0.3.0 |
| 10 | Polygon book on Stellar | Members' book moved. GroundUp book (₹8,01,759, senior tranche) stays on Polygon until the first Stellar cycle has closed (TAD §7: the recoup is staged, not total) | Polygon, 8 Dec: junior pool 0.1 nIN, treasury and rainy-day fund 0, lent 0; ₹2,99,637 nIN sent to 0x…dEaD. Stellar: ₹1,09,727 cash counted at the union = `fx_pool.cash_at_hand`, 8 Dec · Replay of the 30 July 2026 snapshot through the Soroban fund_core, side by side: [polygon-replay-2026-07-30.md](polygon-replay-2026-07-30.md); total value within ₹597 of ₹10,04,317 (0.06 %), treasury and rainy day within ₹36; the differences come from the 12.5 % rate cap and one draw held back for a pending withdrawal |
| 11 | Mint and redemption traced to Reflector | Done, 9 Dec, as an LP Collect and Bring (change 8): Collect ₹4,100 for 44.29 USDC at 92.5713631 INR/USD = Reflector INR slot 14:20 UTC, 205 s before the accept; Bring ₹13,263 for 143.26 USDC back to the LP at 92.5797735 INR/USD = Reflector INR slot 15:20 UTC, 145 s before the accept | Collect: accept [9d466451…](https://stellar.expert/explorer/public/tx/9d466451a057746c52e96a29a25eb79f429b3cceda996bde724d9363eb854e75) · confirm [d8442232…](https://stellar.expert/explorer/public/tx/d8442232b1d0e7ff01c157985df96944b454f2410216df5fa97ff54c29b6de96) · Bring: accept [04017558…](https://stellar.expert/explorer/public/tx/0401755840b10a840f01ba1ce50c702664130d3088a0517f4bc0d92dca41be9c) · confirm [3261db62…](https://stellar.expert/explorer/public/tx/3261db622a6b873d6b022720d15b998794f8d05eb577b9197b763063fb4a021e) · [reflector-trace-2026-12-09.txt](reflector-trace-2026-12-09.txt) |
| 16 | Board dispute path | Done (27 Nov upgrade) | `fx_pool.dispute_offer` / `resolve_dispute` |
| 17 | Per-transaction cap raised | Done: ₹5,00,000 | [aa623395…](https://stellar.expert/explorer/public/tx/aa62339555f5ca0fad52d91dec3ffcc9d404a7d399b8f15ee6a39e11a8d236f0) |
| 22 | Threat model | Done | [THREAT_MODEL.md](https://github.com/NilaDAO/nila-soroban/blob/main/docs/THREAT_MODEL.md) |
| 23, 24 | Monitoring and alert rules | Done | indexer.nila.land, [ALERTS.md](https://github.com/NilaDAO/nila-soroban/blob/main/docs/ALERTS.md) |
| 25, 26 | Both-chain views degrade gracefully | Done: checked 7 Dec; the two fixes live in the app since 9 Dec (v0.5.21) | chain-down run, 7 Dec; nila-pwa release [pwa-v0.5.21](https://github.com/NilaDAO/nila-pwa/tree/pwa-v0.5.21) |
| 27 | Event schema and indexer | Done | [EVENT_SCHEMA.md](https://github.com/NilaDAO/nila-soroban/blob/main/docs/EVENT_SCHEMA.md), indexer.nila.land |
| 28 | Second disbursement window | Done: 16 loans | table above |

## Changes from the proposal

1. **Handlers and the treasury tier (rows 12–15, 20)** became LP positions (31 October). No handler holds member cash. The union's USDC backs every Bring. Offers have no expiry, so a "treasury tier on timeout" no longer exists. The full withdrawal that deliverable C asks for is the LP Bring of 9 December (row 11): behind SEP-24, an LP brought ₹13,263 to the union, the leader confirmed the cash, and 143.26 USDC was released to the LP ([accept](https://stellar.expert/explorer/public/tx/0401755840b10a840f01ba1ce50c702664130d3088a0517f4bc0d92dca41be9c) · [confirm](https://stellar.expert/explorer/public/tx/3261db622a6b873d6b022720d15b998794f8d05eb577b9197b763063fb4a021e)).
2. **The ₹10,000 per-loan limit (row 17)** is kept by the crop plan and the union agreement, not by code. `max_scan` caps a cash scan, now ₹5,00,000.
3. **The timelock (row 18)** has been on since 6 November, not from T2.
4. **Senior is a guarantee pool (23 November).** It never lends; it stands behind the voucher part of a default and earns the guarantee fees. Moving Polygon's senior book across tranche by tranche would therefore mean moving the real cash, which the proposal stages (row 10). The waterfall is shown instead by a replay of the whole 30 July 2026 book with all money in one pool, as on Polygon ([polygon-replay-2026-07-30.md](polygon-replay-2026-07-30.md)).
5. **CCTP mints into the investor's own account** through Circle's forwarder. The senior deposit is a second, separate call by the investor.
6. **Assist-mode members** hold a device key, not a Privy wallet. Privy is only for leaders and self-mode members.
7. **Unilateral reclaim (row 15)** was removed with the old code cash-out on 4 November (`request_cash_out`, `pay_out`, `reclaim_cash_out`). The cash-out is now one signed QR the leader scans as the notes are handed over (`fx_pool.cash_out_signed`), so no escrow is left waiting for a reclaim. A disagreement over a cash offer goes to the board's dispute path (row 16).
8. **No nIN mint and redemption for the FX leg (row 11).** For compliance reasons nIN is no longer minted or redeemed against USDC; it is used only to pay out vouchers. The FX contract's Reflector-priced swap is the LP position: a Collect pays USDC against cash counted at the union, and a Bring the reverse. The row 11 measure is therefore an LP Collect and an LP Bring whose rates trace to a Reflector ledger entry.

## Open before submission

None.

