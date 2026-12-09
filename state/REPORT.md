# Paper trading report

Updated 2026-12-09 14:16 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,463 | +14.23% | 0 | - | 236 |
| benchmark | 225,964 | +12.98% | 0 | - | 237 |
| intramonth | 217,377 | +8.69% | 0 | - | 235 |
| oracle | 216,292 | +8.15% | 1 | 0% | 279 |
| random_hold | 212,961 | +6.48% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,862 | +5.43% | 2 | 50% | 345 |
| intraweek | 208,242 | +4.12% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,731 | +3.87% | 3 | 67% | 414 |
| benchmark_smallcap | 205,829 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,498 | -0.75% | 1 | 100% | 255 |
| snake_abs_conv | 198,334 | -0.83% | 1 | 100% | 255 |
| snake_viper_wild | 196,049 | -1.98% | 19 | 42% | 3,269 |
| snake_anaconda | 191,665 | -4.17% | 3 | 33% | 374 |
| snake_viper_tick | 191,493 | -4.25% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,211 | -13.39% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,270 (-4.36%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,105 | +0.53% |
| benchmark_smallcap | +942 | +0.46% |
| random_hold | +399 | +0.19% |
| snake_abs_exit_conv | +79 | +0.04% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -34 | -0.02% |
| snake_abs | -62 | -0.03% |
| intramonth | -159 | -0.07% |
| snake_abs_exit | -168 | -0.08% |
| snake_viper_tick | -185 | -0.10% |
| snake_viper_wild | -211 | -0.11% |
| unified | -337 | -0.15% |
| gold | -477 | -0.27% |
| snake_anaconda | -618 | -0.32% |
| benchmark | -757 | -0.33% |
| oracle | -1,201 | -0.55% |

Average per day so far: unified Rs +569, benchmark Rs +519, intramonth Rs +348, oracle Rs +326, random_hold Rs +259, snake_abs_exit Rs +231, intraweek Rs +165, snake_abs_exit_conv Rs +164, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -31, snake_abs_conv Rs -35, snake_viper_wild Rs -94, snake_anaconda Rs -185, nifty_calls Rs -211, snake_viper_tick Rs -218, snake_nonews Rs -231, snake Rs -248, gold Rs -536

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.