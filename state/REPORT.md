# Paper trading report

Updated 2026-12-01 09:46 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,989 | +13.49% | 0 | - | 237 |
| unified | 226,694 | +13.35% | 0 | - | 236 |
| intramonth | 213,842 | +6.92% | 0 | - | 235 |
| oracle | 212,961 | +6.48% | 0 | - | 233 |
| random_hold | 211,379 | +5.69% | 15 | 73% | 1,219 |
| intraweek | 208,490 | +4.25% | 45 | 51% | 4,937 |
| nifty_calls | 208,359 | +4.18% | 3 | 33% | 231 |
| snake_abs_exit_conv | 206,248 | +3.12% | 3 | 67% | 385 |
| snake_abs_exit | 205,843 | +2.92% | 2 | 50% | 345 |
| benchmark_smallcap | 204,652 | +2.33% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,871 | -0.06% | 1 | 100% | 255 |
| snake_abs_conv | 199,682 | -0.16% | 1 | 100% | 255 |
| snake_viper_wild | 198,884 | -0.56% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,206 | -2.90% | 16 | 44% | 2,768 |
| snake_anaconda | 192,470 | -3.77% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,734 | -16.63% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,251 (-4.87%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,253 | +1.66% |
| snake_viper_tick | +3,213 | +1.68% |
| snake_abs_exit | +1,844 | +0.90% |
| benchmark_smallcap | +1,513 | +0.74% |
| snake_abs_exit_conv | +1,065 | +0.52% |
| snake_anaconda | +1,060 | +0.55% |
| snake_abs | +1,024 | +0.52% |
| snake_abs_conv | +1,019 | +0.51% |
| nifty_calls | +843 | +0.41% |
| random_hold | +840 | +0.40% |
| intraweek | +746 | +0.36% |
| unified | +528 | +0.23% |
| benchmark | +459 | +0.20% |
| intramonth | +442 | +0.21% |
| oracle | +364 | +0.17% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -1,660 | -0.99% |

Average per day so far: benchmark Rs +613, unified Rs +607, intramonth Rs +315, oracle Rs +295, random_hold Rs +259, intraweek Rs +193, nifty_calls Rs +190, snake_abs_exit_conv Rs +152, snake_abs_exit Rs +143, benchmark_smallcap Rs +116, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -3, snake_abs_conv Rs -8, snake_viper_wild Rs -31, snake_viper_tick Rs -176, snake_anaconda Rs -193, snake_nonews Rs -264, snake Rs -282, gold Rs -756

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.