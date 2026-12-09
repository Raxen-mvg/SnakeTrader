# Paper trading report

Updated 2026-12-09 13:28 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,753 | +14.38% | 0 | - | 236 |
| benchmark | 226,270 | +13.13% | 0 | - | 237 |
| intramonth | 217,450 | +8.72% | 0 | - | 235 |
| oracle | 216,203 | +8.10% | 1 | 0% | 279 |
| random_hold | 213,039 | +6.52% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,211 | +5.11% | 2 | 50% | 345 |
| intraweek | 208,338 | +4.17% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,970 | +3.48% | 3 | 67% | 414 |
| benchmark_smallcap | 205,717 | +2.86% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,817 | -1.09% | 1 | 100% | 255 |
| snake_abs_conv | 197,626 | -1.19% | 1 | 100% | 255 |
| snake_viper_wild | 195,488 | -2.26% | 19 | 42% | 3,269 |
| snake_viper_tick | 190,944 | -4.53% | 18 | 39% | 3,056 |
| snake_anaconda | 190,842 | -4.58% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,129 | -13.44% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,302 (-4.35%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,202 | +0.58% |
| benchmark_smallcap | +830 | +0.41% |
| random_hold | +477 | +0.23% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| unified | -47 | -0.02% |
| intramonth | -86 | -0.04% |
| benchmark | -451 | -0.20% |
| gold | -559 | -0.32% |
| snake_abs_exit_conv | -681 | -0.33% |
| snake_viper_tick | -734 | -0.38% |
| snake_abs_conv | -743 | -0.38% |
| snake_abs | -743 | -0.37% |
| snake_viper_wild | -772 | -0.39% |
| snake_abs_exit | -819 | -0.39% |
| oracle | -1,291 | -0.59% |
| snake_anaconda | -1,441 | -0.75% |

Average per day so far: unified Rs +575, benchmark Rs +525, intramonth Rs +349, oracle Rs +324, random_hold Rs +261, snake_abs_exit Rs +217, intraweek Rs +167, snake_abs_exit_conv Rs +148, benchmark_smallcap Rs +124, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -45, snake_abs_conv Rs -51, snake_viper_wild Rs -107, snake_anaconda Rs -204, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -232, snake Rs -248, gold Rs -537

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.