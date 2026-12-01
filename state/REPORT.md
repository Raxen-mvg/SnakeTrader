# Paper trading report

Updated 2026-12-01 14:37 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,805 | +13.40% | 0 | - | 237 |
| unified | 226,512 | +13.26% | 0 | - | 236 |
| intramonth | 213,558 | +6.78% | 0 | - | 235 |
| oracle | 212,201 | +6.10% | 0 | - | 233 |
| random_hold | 211,227 | +5.61% | 15 | 73% | 1,219 |
| intraweek | 208,040 | +4.02% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,618 | +3.81% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,003 | +3.50% | 3 | 67% | 385 |
| nifty_calls | 204,895 | +2.45% | 3 | 33% | 231 |
| benchmark_smallcap | 204,753 | +2.38% | 0 | - | 237 |
| snake_abs | 200,666 | +0.33% | 1 | 100% | 255 |
| snake_abs_conv | 200,465 | +0.23% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,123 | -0.44% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,435 | -2.78% | 16 | 44% | 2,768 |
| snake_anaconda | 192,293 | -3.85% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,624 | -15.69% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,765 (-5.12%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,619 | +1.77% |
| snake_viper_wild | +3,493 | +1.79% |
| snake_viper_tick | +3,442 | +1.80% |
| snake_abs_exit_conv | +1,820 | +0.89% |
| snake_abs | +1,818 | +0.91% |
| snake_abs_conv | +1,803 | +0.91% |
| benchmark_smallcap | +1,614 | +0.80% |
| snake_anaconda | +883 | +0.46% |
| random_hold | +687 | +0.33% |
| unified | +346 | +0.15% |
| intraweek | +297 | +0.14% |
| benchmark | +275 | +0.12% |
| gold | +230 | +0.14% |
| intramonth | +158 | +0.07% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| oracle | -395 | -0.19% |
| nifty_calls | -2,622 | -1.26% |

Average per day so far: benchmark Rs +609, unified Rs +603, intramonth Rs +308, oracle Rs +277, random_hold Rs +255, snake_abs_exit Rs +186, intraweek Rs +183, snake_abs_exit_conv Rs +171, benchmark_smallcap Rs +119, nifty_calls Rs +111, snake_abs Rs +16, snake_abs_conv Rs +11, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -24, snake_viper_tick Rs -169, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -713

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.