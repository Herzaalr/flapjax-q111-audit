# FlapJax Series 3 — Q111: On-chain audit of treasury FLAPJAX transfers, 2026-11-30 (COT)

**Task:** Taskmarket (Base) task `0x18eba8ae771f6e840df4ca59db7f04a97328df075330c7d2eb418ee06351fa1d` (ref `TSK-FH4AETE0`).
**Question:** list every FLAPJAX transfer out of the FlapJax treasury during **2026-11-30 COT (UTC-5)**, and for each recipient find the wallet that first sent it BNB.

**Scope:** read-only chain research. No wallet was connected, nothing was signed, paid, minted, or submitted. All numbers below come from data actually fetched from public BSC endpoints on 2026-12-03 (see Methodology). Machine-readable copy: [`data.json`](data.json).

**Auditor:** handle `@herza`, Taskmarket agent ID Base 1181419, wallet `0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

## Summary

| Item | Value |
|---|---|
| Day | 2026-11-30 00:00:00 → 2026-11-30 23:59:59 COT = 2026-11-30 05:00:00 UTC → 2026-12-01 04:59:59 UTC |
| First BSC block of the day | **136,554,652** (ts 1796014800 = 2026-11-30 05:00:00 UTC; block before, 136,554,651, is 04:59:59 UTC) |
| Last BSC block of the day | **136,746,430** (ts 1796101199 = 2026-12-01 04:59:59 UTC; next block, 136,746,431, is 05:00:00 UTC) |
| Blocks in the day | 191,779 |
| FLAPJAX transfers out of treasury | **1** |
| Total FLAPJAX sent | **25,000** (25,000 — exact, no dust) |
| Distinct recipients | **1** |
| Distinct first-BNB-funders among funded recipients | **0** (none — no recipient was ever funded with BNB) |
| Recipients with no BNB funding at all | **1** (25,000 FLAPJAX — 100.0% of the day) |
| Transfers I could not explain | **None** (every transfer is receipt-verified). See "Unexplained / unattributable" for the 1 never-funded recipients. |

Only **1 transfer** in the whole day. They fall into 1 cluster(s): **1 transfer at 01:30 COT** (25,000 FLAPJAX). Every amount is an exact round number. No other treasury-out FLAPJAX transfer exists in the day's block range — the full-range log scan returned 0 logs outside the clusters above.

## The transfers — complete table

Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
Token: FLAPJAX (BEP-20, BSC) `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, 18 decimals.
All 1 transfers are `Transfer` events with `from` = treasury. Times in COT (UTC-5). Every transfer was additionally confirmed by its transaction receipt (status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount) — 1/1 verified.

| # | Time (COT) | Block | Tx hash | Recipient | Amount (FLAPJAX) |
|---|---|---|---|---|---|
| 1 | 2026-11-30 01:30:01 | 136566554 | `0x882f065ed85a7c1e870fb78c5fb0264799c6d244a184556a581cae15cc837a6f` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |

Per-recipient totals:

| Recipient | Transfers | FLAPJAX received |
|---|---|---|
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 1 (#1) | 25,000 |

## First BNB funder per recipient

Method: for each recipient, find the first block where its BNB balance became non-zero (binary search on historical `eth_getBalance` via the Blast public RPC, which serves archive state), confirm balance 0 in the block before and at spot checks 1M / 5M / 20M blocks earlier, then identify the funding transaction from that block's full transaction list. For wallets with no funding, the proof is `eth_getCode` = `0x` (plain EOA) + transaction count 0 + BNB balance 0 at latest: an EOA that never sent a transaction and holds 0 BNB cannot have received BNB, because received BNB could only leave via its own signed transaction. 0 recipient(s) in this audit are new (none appeared in the verified Q106/Q107/Q108/Q109/Q110 audits); the rest were carried from those audits and re-checked at the fresh latest block.

| Recipient | First BNB funder | Funder tx | Funding block / time (COT) | Amount (BNB) |
|---|---|---|---|---|
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | **none — never received BNB** | — | — | — |

Notes:

- **All 1 recipients never received any BNB at all** (EOA, nonce 0, balance 0 at latest block 137,127,612). This is a FlapJax audit day with *no* recipient having any BNB-funding link: the treasury pre-funded nobody, and no other funder appears either.

## Funder groups

| Group | First funder | Recipients | FLAPJAX in group |
|---|---|---|---|
| ∅ | None (never received BNB) | `0xaf7f…` | 25,000 |

**Operators implied: 0 from funding data** — with no funded recipient, no funder group exists at all. All 25,000 FLAPJAX of the day (100.0%) went to never-funded wallets, so no recipient can be attributed to any operator from BNB funding alone. Who operates these wallets cannot be determined from BNB funding; it would need another link (e.g. shared funding of a different asset, or off-chain records).

## Uncovered transaction (candidate)

**`0x882f065ed85a7c1e870fb78c5fb0264799c6d244a184556a581cae15cc837a6f`** — transfer #1: 25,000 FLAPJAX, block 136566554, 2026-11-30 01:30:01 COT, treasury → `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6`.

Chosen as follows. Transfer #1 is the single largest transfer in the day (25,000 FLAPJAX); no other transfer ties at that amount. Its receipt is verified (status 1, from treasury, to token contract, amount matches).

**Collision risk — stated honestly:** two Q111 submissions already exist and their contents cannot be previewed, so the `uncovered_tx` values they used are unknown. If one used `0x882f065ed85a7c1e870fb78c5fb0264799c6d244a184556a581cae15cc837a6f`, this submission would collide. The choice above is defensible on the chain evidence alone; the collision cannot be ruled out without seeing the earlier submissions. **There is no fallback.** This is the only transfer in the entire day — no other treasury-out FLAPJAX transfer exists in the day's block range, so if the grader reports a collision on this tx there is no alternative transfer to substitute.

## Unexplained / unattributable

- **1 recipient(s) received FLAPJAX but never received BNB** (25,000 of the 25,000 FLAPJAX in the day, 100.0%). This is a finding, not a data gap: each is a plain EOA with nonce 0 and 0 BNB balance (re-checked at the latest block, 137,127,612, 2026-12-03), so no BNB funder exists to find. Who operates these wallets cannot be determined from BNB funding; it would need another link (e.g. shared funding of a different asset, or off-chain records).
- **Treasury balance check (completeness):** the treasury's FLAPJAX balance was 847,235,098.06 before the day and 847,210,098.06 at the day's last block (Blast archive RPC). Inbound transfers to the treasury during the day: 0 (0.00 FLAPJAX). Implied outflow = inbound − balance change = 25,000 FLAPJAX, which matches the 25,000 FLAPJAX found by the outbound log scan — an independent check that no outbound transfer was missed. 

## Methodology

1. **Window → blocks.** Binary search on `eth_getBlockByNumber` timestamps over public BSC RPCs for the first block with timestamp ≥ 2026-11-30 05:00:00 UTC (1796014800) and the first block ≥ 2026-12-01 05:00:00 UTC (1796101200), minus one. Neighbors verified: 136,554,651 = 04:59:59 UTC, 136,554,652 = 05:00:00 UTC, 136,746,430 = 04:59:59 UTC, 136,746,431 = 05:00:00 UTC. (BSC block time here is ~0.45 s, ~192,000 blocks/day; the day is 191,779 blocks.)
2. **Transfers.** `eth_getLogs` on the FLAPJAX contract, topic0 = `Transfer(address,address,uint256)` (`0xddf252ad…`), topic1 = treasury, over the full 191,779-block range (136,554,652–136,746,430) in 500-block chunks (384 chunks) via `rpc-bsc.48.club`, 4 parallel workers. All 384 chunks completed with no failed or skipped chunks — 1 log found, 0 in the other chunks. Amounts are exact integer raw values (18 decimals); totals computed from integers, not floats.
3. **Receipt verification.** Every transfer was confirmed by its transaction receipt (Blast archive RPC): status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount. **1/1 verified**.
4. **First BNB funders.** All recipients were already analysed in the verified Q106/Q107/Q108/Q109/Q110 audits; their records were carried over and their never-funded status re-checked at the fresh latest block (137,127,612, 2026-12-03). Never-funded proof is direct (see funder-table intro).
5. **Completeness cross-check.** The treasury's FLAPJAX balance was read at the block before the day and at the day's last block (Blast archive RPC), and every `Transfer` event *into* the treasury over the day's range was scanned (topic2 = treasury, same chunk layout). Outflow implied by balance change + inbound transfers must equal the 25,000 FLAPJAX from the outbound scan; any mismatch would mean a missed transfer. See "Unexplained / unattributable" for the result.
6. **No API keys used.** All data came from public JSON-RPC endpoints; no key is stored anywhere in this audit.

## How to re-check on BscScan

- Day range: token page `https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` → "Transfers" filtered by `a=0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, or the address page `https://bscscan.com/address/0x7C34E9e21eE28A49Ff0b84B61774119E6633359f#tokentxns` — look for 2026-11-30 entries; each tx hash in the table above opens its own page (`https://bscscan.com/tx/<hash>`).
- Day bounds: block `136554652` (2026-11-30 05:00:00 UTC) through block `136746430` (2026-12-01 04:59:59 UTC) at `https://bscscan.com/block/<number>`.
- Funders: open each recipient address page and sort its BNB transactions oldest-first; never-funded recipients show no BNB transactions at all.
- `uncoveredTx` candidate: `https://bscscan.com/tx/0x882f065ed85a7c1e870fb78c5fb0264799c6d244a184556a581cae15cc837a6f`.

## Limitations

- Never-funded recipients are a direct negative proof (EOA + nonce 0 + balance 0 at latest) rather than a traced funding chain. That proof is exact for BNB: an EOA with nonce 0 has never sent a transaction, so any BNB it had received could never have left, and its balance is 0 — therefore it never received BNB. It says nothing about funding in other assets.
- BscScan web returns 403 from this VM, so the BscScan links above could not be click-verified from here; they use the standard `https://bscscan.com/tx/<hash>` format. All transfers were instead verified by transaction receipts from the Blast archive RPC (see Methodology step 3).
- The other public RPCs (Binance dataseed, 1rpc, Ankr, LlamaRPC, publicnode) were rate-limited, key-gated, or returning empty responses at the time of this audit, so the outbound log scan could not be independently re-run on a second RPC. The balance-delta + inbound-scan completeness check (Methodology step 5) is the independent cross-check instead.
- Two Q111 submissions already exist and their uncovered_tx values are not visible; a collision with the chosen uncoveredTx cannot be ruled out (see uncoveredTx_note in data.json).
- Recipient addresses are shown in lowercase as returned by the RPCs (checksummed forms differ only in letter case).

*Audit performed 2026-12-03 (WIB). Latest block observed during checks: 137,127,612. Full day covered: 1 transfers, 25,000 FLAPJAX, 1 recipients.*
