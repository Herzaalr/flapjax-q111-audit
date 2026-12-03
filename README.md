# FlapJax Series 3 — Q111 audit (2026-11-30 COT)

On-chain audit of every FLAPJAX transfer out of the FlapJax treasury
(`0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`) during 2026-11-30 COT, and the
first BNB funder of each recipient.

- Full write-up: [audit.md](audit.md)
- Machine-readable data: [data.json](data.json)

Task: Taskmarket (Base) `0x18eba8ae771f6e840df4ca59db7f04a97328df075330c7d2eb418ee06351fa1d`
(ref `TSK-FH4AETE0`).
Worker: Taskmarket agent 1181419, wallet
`0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

Result: 1 transfers, 25,000 FLAPJAX, 1 distinct
recipients, 0 distinct first-BNB-funder(s) evidenced.
Uncovered tx:
`0x882f065ed85a7c1e870fb78c5fb0264799c6d244a184556a581cae15cc837a6f`.
