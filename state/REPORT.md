# Paper trading report

Updated 2026-12-09 11:43 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,648 | +14.32% | 0 | - | 236 |
| benchmark | 226,606 | +13.30% | 0 | - | 237 |
| intramonth | 217,630 | +8.81% | 0 | - | 235 |
| oracle | 216,377 | +8.19% | 1 | 0% | 279 |
| random_hold | 212,745 | +6.37% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,703 | +5.85% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,291 | +4.14% | 3 | 67% | 414 |
| intraweek | 207,693 | +3.85% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,930 | +2.96% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,763 | -0.62% | 1 | 100% | 255 |
| snake_abs_conv | 198,573 | -0.71% | 1 | 100% | 255 |
| snake_viper_wild | 196,440 | -1.78% | 19 | 42% | 3,269 |
| snake_anaconda | 191,949 | -4.03% | 3 | 33% | 374 |
| snake_viper_tick | 191,849 | -4.08% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,471 | -13.76% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,379 (-4.31%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +1,043 | +0.51% |
| snake_abs_exit | +673 | +0.32% |
| snake_abs_exit_conv | +639 | +0.31% |
| intraweek | +556 | +0.27% |
| snake_abs_conv | +204 | +0.10% |
| snake_abs | +203 | +0.10% |
| random_hold | +183 | +0.09% |
| snake_viper_wild | +181 | +0.09% |
| snake_viper_tick | +171 | +0.09% |
| intramonth | +94 | +0.04% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark | -115 | -0.05% |
| unified | -152 | -0.07% |
| snake_anaconda | -334 | -0.17% |
| oracle | -1,117 | -0.51% |
| gold | -1,217 | -0.70% |

Average per day so far: unified Rs +573, benchmark Rs +532, intramonth Rs +353, oracle Rs +328, random_hold Rs +255, snake_abs_exit Rs +249, snake_abs_exit_conv Rs +176, intraweek Rs +154, benchmark_smallcap Rs +129, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -26, snake_abs_conv Rs -30, snake_viper_wild Rs -85, snake_anaconda Rs -179, snake_viper_tick Rs -209, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, gold Rs -551

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.