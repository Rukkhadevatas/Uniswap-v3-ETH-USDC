# Uniswap v3 ETH/USDC: Liquidity Provisioning, Range Management and Options Protection

A Python research project studying how to improve the **net return and Treasury-adjusted Sharpe ratio** of a concentrated-liquidity position. The research compares fixed-range LP, perpetual Delta hedging, cost-aware range management, Ridge regression, unhedged variants, and a final monthly protective-put strategy.

**Main finding:** the final put strategy improved historical return and reduced observed drawdown relative to a matched unhedged LP in both annual windows. However, the second window returned only **3.80%**, with excess Sharpe approximately **0.01** and negative excess Sharpe under cost stress. These are exploratory historical results, not evidence of a stable high-Sharpe trading strategy.

## Research progression

| Experiment | Question | Finding |
| --- | --- | --- |
| Fixed-range LP | Can fees compensate for inventory risk and execution costs? | Returns can be dominated by ETH exposure; fee income alone is an incomplete performance measure. |
| LP + perpetual Delta hedge | Does removing first-order ETH exposure improve performance? | Volatility falls, but curvature losses and hedge costs remain; lower volatility does not ensure a positive Treasury excess return. |
| Cost-aware range management | When is moving liquidity worth its cost? | Compare keeping, moving or exiting after charging swaps, gas and hedge adjustment. A range below spot can avoid an immediate ETH purchase, but earns no fees while price remains above its upper boundary. |
| Ridge action scoring | Can a simple model improve the range decision? | Learn fee, curvature and execution-related components from completed historical windows. Gains must be compared with the same candidate set using historical-average scoring. More candidates or more complex models did not consistently help. |
| Unhedged range management | Is saving hedge costs worth retaining ETH exposure? | Some historical returns improve, but residual directional risk makes low observed volatility an unreliable robustness claim. |
| Monthly LP + one put strike | Can a simple terminal payoff rule reduce downside without frequent rehedging? | Improves the matched historical comparison, with weak excess profitability in the second year. This is the final experiment reported below. |

Dynamic pool selection and broader liquidity-allocation hypotheses were explored but did not establish a consistent improvement. The final options strategy uses **no ML forecast, perpetual position, funding income or yield-bearing cash token**.

## Daily range-management results

The [English range-management notebook](uniswap_v3_range_management.ipynb) replays two November 6 to November 6 windows from its embedded snapshot. Each starts with $100,000. The fixed unhedged LP holds its initial range for the year. Dynamic policies review ranges weekly. All rows use daily Treasury excess returns, annualized with the square root of 365, and daily boundary marks for drawdown.

| Strategy | 2024–25 net return | 2025–26 net return | 2025–26 drawdown | 2025–26 excess Sharpe |
| --- | ---: | ---: | ---: | ---: |
| Fixed unhedged LP | +20.30% | −11.98% | 27.90% | −0.485 |
| Fixed LP + daily Delta hedge | −1.51% | +0.38% | 0.98% | −3.313 |
| Mechanical below-spot range + hedge | +10.49% | +1.24% | 2.66% | −1.199 |
| Ridge ranges + hedge | +11.22% | +3.48% | 4.41% | −0.065 |
| Ridge ranges, unhedged and rescored | +14.67% | +12.38% | 3.16% | +1.264 |

Of the later year's 12.38% unhedged return, 3.41 percentage points came from fees net of curvature and execution, 8.78 from ETH direction and 0.18 from the pool/reference mark adjustment (rounded). The options study below uses a different holding schedule and its own matched control.

## Final strategy: a put quantity derived from LP concavity

Fix ETH/USDC liquidity in the price range $[a,b]$. With liquidity $L$, its asset value excluding fees is

$$
V(S)=\begin{cases}
LS(1/\sqrt a-1/\sqrt b),&0\le S\le a,\\
L(2\sqrt S-\sqrt a-S/\sqrt b),&a<S<b,\\
L(\sqrt b-\sqrt a),&S\ge b.
\end{cases}
$$

$V$ is increasing and concave, with $V(0)=0$. Each month:

1. Allocate an LP budget $B$ equal to 57% of current total equity, using the inherited log half-width of 0.30 and valid historical tick boundaries.
2. Among already listed puts for the chosen expiry, select the smallest executable strike $K$ satisfying $V(K)\ge B$. Require a positive ask and sufficient displayed size.
3. Buy $n=\lceil B/K\rceil$ ETH-notional put contracts at that single strike. Fund the ETH premium through the spot market.
4. Hold LP and puts until expiry, exit the LP, settle the options and hold cash until the next month. The expiry is the latest already listed expiry before the next month begins.

Under a common price and valuation currency, concavity gives

$$
V(S)+n(K-S)_+\ge B,\qquad S\ge0.
$$

For $S\le K$, use $V(S)\ge(S/K)V(K)$; for $S\ge K$, use monotonicity. This is an **ideal terminal floor for the LP component before premiums and execution costs**. It is not a guarantee of total capital, and it does not continuously neutralize Delta or Gamma. Actual inverse-option settlement, pool prices, settlement TWAP and ETH/USDC conversion introduce basis risk. “One strike” can mean several contracts.

## Matched historical comparison

Both strategies start each annual window with **$100,000 total capital**, use the same LP budget and rebuild/exit the LP on the same monthly schedule. Initial cash is split 60% on-chain and 40% at the exchange; idle cash earns zero. The pool is Ethereum Uniswap v3 ETH/USDC **0.30%**:

`0x8ad599c3a0ff1de082011efddc58f1908eb6e6d8`

| Window | Strategy | Net return | Annualized monthly excess Sharpe | Monthly observed max. drawdown |
| --- | --- | ---: | ---: | ---: |
| 2024-11-01 → 2025-11-01 | Matched unhedged LP | 2.59% | 0.01 | 17.87% |
| 2024-11-01 → 2025-11-01 | LP + single-strike put | **13.55%** | **1.64** | **2.26%** |
| 2025-11-01 → 2026-11-01 | Matched unhedged LP | −10.31% | −0.87 | 16.14% |
| 2025-11-01 → 2026-11-01 | LP + single-strike put | **3.80%** | **0.01** | **4.64%** |

Monthly returns use total portfolio equity, including cash and all charged costs. With $e_m=r_m-r_{f,m}$, the reported Sharpe is

$$
\operatorname{Sharpe}=\sqrt{12}\,\frac{\operatorname{mean}(e_m)}{\operatorname{sd}(e_m)}.
$$

The risk-free return compounds the FRED three-month Treasury benchmark over the same holding interval. Only **12 monthly returns per year** are available: the drawdown is measured at monthly observations, not daily or intraday. The second-year 3.80% cumulative return is slightly below the approximately 3.90% Treasury return; a tiny positive arithmetic-excess Sharpe does not contradict this geometric-return comparison.

The original notebook uses different annual endpoints and daily accounting. Its buy-and-hold fixed-range baseline is **not interchangeable** with this monthly matched baseline.

## Where the profit comes from

Dollar P&L, each window starting at $100,000:

| Component | 2024–2025 | 2025–2026 |
| --- | ---: | ---: |
| LP fees | +23,848 | +14,156 |
| LP inventory price P&L | −17,534 | −22,446 |
| Net option and associated FX P&L | +8,297 | +13,133 |
| Gas, on-chain swaps and transfers | −1,065 | −1,043 |
| **Net P&L** | **+13,546** | **+3,800** |

The option row already includes premiums, option fees, settlement and associated spot conversion. LP inventory P&L already reflects the LP's price exposure: impermanent loss is not charged again as a separate withdrawal fee. Option time decay is likewise not deducted again from realized premium/settlement cash flows.

| Stress scenario for the put strategy | 2024–2025 return / Sharpe | 2025–2026 return / Sharpe |
| --- | ---: | ---: |
| Credit only 80% of reconstructed LP fees | 8.36% / 0.74 | 1.26% / −0.37 |
| Adverse execution and doubled modeled costs | 8.11% / 0.52 | 1.91% / −0.27 |
| Zero LP fees; rerun the cash ledger | −9.44% / −2.56 | −9.36% / −2.32 |

The 80% scenario is a haircut to **earned fee income**, not a discount on trading costs. Stress replays retain the original trading occasions while resizing from the stressed equity path; they are not simple deductions from the final return. Fees are necessary for the recorded profits, and the second-year edge is fragile.

## Data, execution and validation

| Input | Source / treatment |
| --- | --- |
| LP inventory and fee growth | Historical Ethereum contract state and archived RPC checkpoints; conservative fee attribution and integer accounting |
| Option entry | Deribit native quotes archived by **Tardis**, a third-party historical-data provider; actual ask and displayed size |
| Entry premium funding | Historical multi-level spot order book; prefunding and cash constraints enforced |
| Expiry payoff | Deribit official delivery prices and inverse-option settlement formula |
| Expiry ETH conversion | **Modeled execution:** official one-minute open less 10 bp slippage and 5 bp commission; no historical expiry order book |
| Benchmark | FRED DGS3MO, with the original conservative availability convention |

Other assumptions include 350,000 gas for minting, 280,000 for exit, historical base fee plus 1 gwei, 10 bp on-chain swap cost and $25 per transfer direction. Option trading/delivery fee formulas and caps are charged explicitly; their historical fee schedule is an assumption, not a fully reconstructed daily fee history. Cash interest is zero and its opportunity cost enters through the Treasury benchmark.

The audit includes raw-file hashes, cash-flow reconciliation, quote timestamps and size checks, 48 archived entry/expiry checkpoints, and analytical/numerical payoff-floor checks. The main rule has **24 monthly entry decisions**; larger audit counts in the archive also cover exploratory strategies. The supplied notebook reruns the main comparison and stress cases and checks them against stored ledgers.

This remains a small-provider historical simulation. It does not reconstruct market impact or complete intraday executable portfolio marks. Missing depth or insufficient funds are treated as execution failures, rather than filled with theoretical option prices.

## Files and reproduction

| File | Role |
| --- | --- |
| [uniswap_v3_range_management.ipynb](uniswap_v3_range_management.ipynb) | English daily study translated from the revised Chinese notebook. Includes the embedded data, derivations, executable hedged and unhedged policies, English tables and plots, and a guide to the monthly extension. |
| `Uniswap_v3_单一期权保护_改进回测.ipynb` | Final Chinese notebook; entry point for the reported options comparison |
| `Uniswap_v3_单一期权保护_数据与代码.zip` | Historical data, source code, manifests, ledgers and cached exploratory results |

For the daily study, open the English notebook and run all cells in order. The compressed snapshot contains the daily pool states and events, perpetual candles and Treasury observations.

For the monthly options study, place the final notebook and the ZIP **beside each other**, preserving the archive name. The notebook verifies the archive and extracts it into `uniswap_single_put_research/`. The archive contains `monthly_options_work/` for the inherited data/core and `static_hedge_work/` for the final engine, raw data, validation and results.

Use Python 3.10+ and a virtual environment:

```bash
python -m pip install numpy pandas scipy matplotlib ipython nbformat jupyterlab
jupyter lab
```

Open the final notebook and run its cells in order. With the provided archive, the main replay is **offline, CPU-only and requires no API key**. Refreshing historical data is a separate task and may require provider access. Earlier exploratory results retained in the archive are not all recomputed by the default notebook path.

## Interpretation and limitations

The final rule is short, but was selected after multiple experiments on the same history. Rolling use of past observations prevents one form of look-ahead; it does **not** make a repeatedly inspected evaluation period an untouched out-of-sample test. The project does not establish an increase in future expected return.

Low volume, expensive implied volatility, repeated premium payments, strong ETH rallies, settlement/conversion basis, limited book depth and venue or contract failures can all weaken the strategy. A terminal floor also does not protect month-to-month unrealized gains. The next meaningful test is a frozen-rule forward evaluation, rather than another search for attractive historical thresholds. No live or forward paper-trading performance is claimed here.

## Research provenance and references

The user proposed the core Delta-hedging and ML range-selection directions and requested simpler, cost-complete improvements. AI assistance contributed derivations, implementation, data handling and experiments; the final concavity-based put rule was AI-proposed. The notebooks distinguish proposal origins and record unsuccessful alternatives. This repository should be presented as **AI-assisted research**, with its methods and results open to inspection.

- [Uniswap v3 whitepaper](https://app.uniswap.org/whitepaper-v3.pdf)
- [Uniswap pool-state interface](https://docs.uniswap.org/contracts/v3/reference/core/interfaces/pool/IUniswapV3PoolState)
- [Tardis historical HTTP API](https://docs.tardis.dev/api/http-api-reference)
- [Deribit inverse options](https://support.deribit.com/hc/en-us/articles/31424939096093-Inverse-Options)
- [Deribit historical delivery prices](https://docs.deribit.com/api-reference/market-data/public-get_delivery_prices)
- [Deribit historical candles](https://docs.deribit.com/api-reference/market-data/public-get_tradingview_chart_data)
- [FRED DGS3MO](https://fred.stlouisfed.org/series/DGS3MO)
