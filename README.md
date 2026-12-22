# Abdorreza Goodarzinick

**Computational physicist building measurement systems for on-chain markets.**
I rebuild what a strategy actually did — fee income, divergence loss, gas and
transaction costs, separately — and report the result even when it is negative.

[Google Scholar](https://scholar.google.com/citations?user=xwE1Ue0AAAAJ&hl=en) ·
[Telegram](https://t.me/GoodyNick) · [Email](mailto:a.goodarzinick@gmail.com)

---

## Flagship — does concentrated liquidity beat holding?

**[dex-lp-research](https://github.com/GoodyNick/dex-lp-research)** ·
[one-page PDF](https://github.com/GoodyNick/dex-lp-research/blob/main/docs/E00_onepager.pdf)

A 12-month study of a Uniswap v3 position on Base WETH/USDC 0.05%, with the
pass/fail gate committed **before** the run. Result: **+4.21 pp over holding —
below the gate, verdict NO.**

| line | $5,000 |
|---|---|
| gross fee income | +$1,053.16 |
| impermanent loss | −$840.39 |
| gas | −$0.04 |
| rebalance swap cost | −$2.19 |
| **excess over HODL** | **+$210.55 (+4.21 pp)** |

The interesting part is not the sign. The five best days carry **165%** of the
total excess, so the rest of the year is negative; the 90% bootstrap CI
(−9.6 to +16.2 pp) contains zero. A positive number that depends on five
volatile days is not an edge.

The claim is only worth something because the arithmetic is checkable:

- fee accrual reproduces **12 of 12** real positions' on-chain `Collect` amounts
  within 0.5%, after finding and fixing a tick-boundary bug that understated one
  side;
- entry tick state is read from archive `eth_call`, and the prefix sum of
  `liquidityNet` equals `slot0.liquidity` **exactly**;
- 10.58M swaps and 1.82M state events, 280 contiguous parts, no gaps;
- gas measured from real receipts, not assumed.

The pipeline is parameterised — `report` takes any v3 pool and window to a
decomposition, a gate and a PDF — so the same method audits somebody else's
claim, not just my own.

Prior panel work reached the same aggregate conclusion, and I say so in the
README: [Bitquery, Oct 2026](https://www.bitquery.io/investigations/uniswap-v3-lp-returns)
on 8 Ethereum pools, and the [fee-APR ranking paper](https://www.researchsquare.com/article/rs-11118453/v1)
on 62 pools. What is added here is a per-pool counterfactual with a pre-committed
gate and chain-validated fee accrual.

---

## Other work

**[cross-asset-market-network](https://github.com/GoodyNick/cross-asset-market-network)** ·
[**live dashboard**](https://cross-asset-market-network-nyrhetrjhk4zfvap5pabg2.streamlit.app/)
Random-matrix denoising (Marčenko–Pastur) and rolling minimum spanning trees over
macro assets and crypto. RMT demotes crude oil from a spurious degree-3 hub and
leaves the S&P 500 as the structural anchor; the tree-length stress index $L(t)$
drops below 5.4 (vs 5.98 mean) in the 2022 tightening cycle and flags the SVB and
August-2024 carry-unwind shocks. Streamlit app, Parquet pipeline, network science
from my physics background.

**[defi-protocol-analysis](https://github.com/GoodyNick/defi-protocol-analysis)**
Fee-to-TVL capital velocity across five DeFi business models. Uniswap turns over
1.42× its TVL in annualized fees; Lido and Aave sit near 0.025 — vaults, not
trading venues. The token-price disconnect is the point: Uniswap's 30-day fees
grew 379% while its price moved 67%.

**[freqai-custom-models](https://github.com/GoodyNick/freqai-custom-models)**
Self-contained FreqAI models — an LSTM and a quantile TCN — that drop into
`user_data/freqaimodels/` without patching Freqtrade, so they survive upgrades and
stay inside the GPL boundary. The TCN's quantiles are ordered by construction, and
each model ships with a deliberately dumb baseline: the baseline exists to show
whether the filters earn their complexity.

---

## How I work

- **Pre-register the test.** Criteria written before the data is touched, and
  reported even when the result lands one percentage point from the boundary.
- **Point-in-time or nothing.** A past position is never evaluated with the
  pool's current composition.
- **Full subtraction.** Fees, divergence, gas and costs as separate lines, then
  net, then the benchmark. A yield without the subtraction is not a result.
- **Say when it fails.** Publication bias toward positive results is why most LP
  analysis is unusable.

---

## Background

PhD in computational physics. Peer-reviewed work in *Physical Review E* and *BMC
Neuroscience* on functional network robustness at criticality — scale-free and
small-world networks surviving degradation up to the percolation limit. Awarded
best group project by ICTP for advanced scientific programming. Comfortable in
Python, PyTorch, C++, and memory-bound numerical work; equally comfortable
reading a smart contract's event logs and a correlation matrix.

---

## Available for

- **LP net-return audits** — a pool, a program, or a vault, decomposed and
  compared against holding, with the gate agreed before I start.
- **Strategy validation** — reproduce a claimed backtest, find the lookahead,
  quantify the cost drag, issue pass/fail.
- **On-chain data pipelines** — event ingestion, point-in-time state
  reconstruction, reproducible research infrastructure.

Paid in USDC on-chain or escrowed. Reach me on
[Telegram](https://t.me/GoodyNick) or by
[email](mailto:a.goodarzinick@gmail.com).
