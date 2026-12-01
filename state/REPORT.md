# Paper trading report

Updated 2026-12-01 14:07 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,448 | +13.22% | 0 | - | 236 |
| benchmark | 226,178 | +13.09% | 0 | - | 237 |
| intramonth | 213,464 | +6.73% | 0 | - | 235 |
| oracle | 212,205 | +6.10% | 0 | - | 233 |
| random_hold | 211,432 | +5.72% | 15 | 73% | 1,219 |
| intraweek | 208,357 | +4.18% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,732 | +3.87% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,195 | +3.60% | 3 | 67% | 385 |
| benchmark_smallcap | 204,506 | +2.25% | 0 | - | 237 |
| nifty_calls | 201,677 | +0.84% | 3 | 33% | 231 |
| snake_abs | 200,776 | +0.39% | 1 | 100% | 255 |
| snake_abs_conv | 200,580 | +0.29% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,872 | -0.06% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,159 | -2.42% | 16 | 44% | 2,768 |
| snake_anaconda | 192,659 | -3.67% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,411 | -15.79% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,504 (-5.25%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,242 | +2.17% |
| snake_viper_tick | +4,167 | +2.18% |
| snake_abs_exit | +3,734 | +1.83% |
| snake_abs_exit_conv | +2,013 | +0.98% |
| snake_abs | +1,929 | +0.97% |
| snake_abs_conv | +1,918 | +0.96% |
| benchmark_smallcap | +1,368 | +0.67% |
| snake_anaconda | +1,249 | +0.65% |
| random_hold | +892 | +0.42% |
| intraweek | +613 | +0.29% |
| unified | +282 | +0.12% |
| intramonth | +64 | +0.03% |
| gold | +16 | +0.01% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -352 | -0.15% |
| oracle | -392 | -0.18% |
| nifty_calls | -5,839 | -2.81% |

Average per day so far: unified Rs +601, benchmark Rs +595, intramonth Rs +306, oracle Rs +277, random_hold Rs +260, intraweek Rs +190, snake_abs_exit Rs +189, snake_abs_exit_conv Rs +175, benchmark_smallcap Rs +113, nifty_calls Rs +38, snake_abs Rs +18, snake_abs_conv Rs +14, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -4, snake_viper_tick Rs -147, snake_anaconda Rs -188, snake_nonews Rs -264, snake Rs -282, gold Rs -718

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.