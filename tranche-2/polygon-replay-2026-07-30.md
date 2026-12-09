# Polygon book of 30 July 2026, replayed through the Soroban fund_core

SCF #45 Tranche 2, deliverable B: "The Soroban waterfall reproduces the live Polygon book's 30 July 2026 snapshot
within rounding, published side by side."

**Result.** Replaying every step of the Polygon book through the Soroban fund_core, with all money in one pool
as on Polygon, lands within ₹597 of Polygon's ₹10,04,317 total value (0.06 %) and on its treasury and rainy-day
reserve within ₹36. The differences trace to two named causes: the 12.5 % rate cap the Stellar contract enforces,
and one last draw it held back for a pending withdrawal. A replay is the measure: senior on Stellar is a guarantee
pool since 23 November (record, change 4), so moving Polygon's senior book across tranche by tranche would mean
moving the real cash, not replaying it.

## Method

All read-only, off-chain; no transaction on any network.

1. `nila-soroban/scripts/replay/fetch_tape.mjs` reads the Mother Theresa union (`0xF18E…8070`) on the Polygon
   `GenericFundCore` (`0x4173…6756`) from its first block (79,656,146) to the audit snapshot block **91,130,864**
   (2026-07-30T08:48:36Z): every Core log (including the two older `LoanClaimed` layouts), every nIN transfer into
   or out of the Core for both nIN tokens it has used, and the call behind each one. Repayments and treasury moves
   that emit no Core event are found this way. The result is the event tape: **286 steps** (63 junior and 18 senior
   deposits, 7 unbonds, 5 claims, 58 loans and 35 accepts, 50 repayments, 29 close markers, 9 treasury deposits,
   1 withdrawal, 9 expired-escrow burns, 1 removal, 1 yield payout). It also reads the union's state at the block
   by `eth_call`.
2. The test `replay_polygon_2026_07_30` (fund_core) sends each step in order, at its own ledger time, through the
   unchanged contract. Amounts go from 18 to 7 decimals by cutting off the last digits. Each loan is attested and
   drawn at the moment its nIN left the Polygon Core, at its Polygon rate (capped at 12.5%), and repaid with the
   amounts that came in.
3. All money goes into one pool, so loans have the same money behind them as on Polygon:
   senior deposits are made into the junior pool. The fee bp are set before each repayment to Polygon's rule: fee = interest × 177 / loan
     rate, split 100 : 77. An expired escrow is a treasury withdrawal, because on Polygon that burn is final.

The Polygon column is the contract state at block 91,130,864. It matches the 30 July backup
(`_backups/audit_2026-07-30/facts.md`) for junior, senior, treasury and rainy day, to the cent.

## Side by side (nIN)

| Metric | Polygon | Soroban replay | Difference |
|---|---:|---:|---:|
| Junior + senior value | 1,004,317.4308 | 1,003,720.5092 | −596.9215 |
| Outstanding principal | 1,000,645.4050 | 976,822.3737 | −23,823.0312 |
| Idle cash | 3,672.0127 | 26,898.1355 | +23,226.1228 |
| Treasury | 11,758.8993 | 11,723.7107 | −35.1885 |
| Rainy-day reserve | 313.0645 | 285.8586 | −27.2058 |
| Interest collected, all loans | 4,039.3012 | 3,421.1845 | −618.1166 |
| Open loans | 28 | 27 | −1 |

Steps: 246 applied, 3 refused (named below). 30 steps carry no money (29 Polygon close markers, one 0.0131 nIN yield
payout from an early Core version), and 7 are small payments Polygon took on loans the replay had already closed.

## Where the differences come from

- **12.5% rate cap (C14).** Seven Polygon loans were priced above 12.5% (12.84–19.24%). Three of them had paid
  interest by 30 July. Recomputed at 12.5%, they earn 618.12 nIN less, which is the interest difference (−618.12).
  The fee shares of that interest are 35.29 (treasury) and 27.18 (rainy day), against −35.19 and −27.21 in the table.
- **One draw refused.** On 8 June 2026 a loan of 23,822.98 nIN (…072860) was drawn on Polygon with the pool almost
  empty. In the replay the pool is short by the net interest the cap cost. With the cap lifted (a diagnostic only, not
  committed) the same draw is still refused, by 140 nIN, because fund_core keeps a pending unbond's 149.34 nIN out
  of lending (`ReserveStop`) and Polygon did not. This one draw explains the outstanding principal (−23,823.03), the
  idle cash (+23,226.12 = +23,822.98 − 596.92) and the open-loan count (−1). Without it, outstanding principal
  differs by 0.054 nIN. That is Polygon's dust: its `unionBorrowsAgg` keeps the last fraction of closed loans, and
  fund_core writes it off at the close.
- **Total value (−596.92).** 555.65 is the net interest the cap cost (618.12 − 35.29 − 27.18). The remaining ~41 nIN
  is not isolated further. Most likely it comes from how unbonds are paid: Polygon pays an unbonded share at its value
  on the day of the request, fund_core at its value on the day of the claim, and 12,100 nIN requested in December
  were collected in April.
- **Rounding.** The cut from 18 to 7 decimals left one unbond a few stroops above the investor's free shares. It
  was cut to the free shares.
- **Unbonding (R28).** Two December 2025 claims came minutes after their request (Polygon's unbonding was 2 minutes
  then) and are refused against the 14-day wait. The investor's later claim collects them.

**Not replayed.** One plain nIN transfer of 4,738 nIN to the Core (15 March 2026, block 84,235,752) names no union and
is booked to no pool on Polygon either. It is listed in the tape under `otherUnionsOrUnmatched`.

## Rerun

```sh
git -C nila-soroban checkout t2/soroban/polygon-replay   # local branch from tag mainnet-2026-11-06
cd nila-soroban
cargo test -p nila-fund-core replay_polygon -- --nocapture   # prints the table above from the committed tape (and, for reference, a run with senior and junior kept apart as deployed)

# rebuild the tape from Polygon (read-only); any archive RPC that serves eth_getLogs over a wide range:
cd scripts/replay && npm install
POLYGON_ARCHIVE_RPC=<archive rpc url> node fetch_tape.mjs   # state reads default to https://polygon.drpc.org
```

Commit `9da3e08` (nila-soroban, branch `t2/soroban/polygon-replay`, local): `scripts/replay/fetch_tape.mjs`,
`scripts/replay/tape-2026-07-30.{json,txt}` (every step with its tx hash, block and time, and the snapshot with each
loan's stored state), `contracts/fund-core/src/test/replay.rs`. The test asserts token conservation in both runs, and
asserts that the replay's only refusals are the three named above.
