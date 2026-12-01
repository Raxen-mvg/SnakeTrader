# Paper trading report

Updated 2026-12-01 13:40 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,352 | +13.18% | 0 | - | 236 |
| benchmark | 226,209 | +13.10% | 0 | - | 237 |
| intramonth | 213,351 | +6.68% | 0 | - | 235 |
| oracle | 212,200 | +6.10% | 0 | - | 233 |
| random_hold | 211,387 | +5.69% | 15 | 73% | 1,219 |
| intraweek | 208,583 | +4.29% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,187 | +3.59% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,836 | +3.42% | 3 | 67% | 385 |
| benchmark_smallcap | 204,696 | +2.35% | 0 | - | 237 |
| nifty_calls | 202,375 | +1.19% | 3 | 33% | 231 |
| snake_abs | 200,375 | +0.19% | 1 | 100% | 255 |
| snake_abs_conv | 200,181 | +0.09% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,651 | -0.17% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,946 | -2.53% | 16 | 44% | 2,768 |
| snake_anaconda | 192,418 | -3.79% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,000 | -16.00% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,536 (-5.23%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,021 | +2.06% |
| snake_viper_tick | +3,953 | +2.07% |
| snake_abs_exit | +3,188 | +1.56% |
| snake_abs_exit_conv | +1,654 | +0.81% |
| benchmark_smallcap | +1,558 | +0.77% |
| snake_abs | +1,527 | +0.77% |
| snake_abs_conv | +1,519 | +0.77% |
| snake_anaconda | +1,007 | +0.53% |
| random_hold | +848 | +0.40% |
| intraweek | +839 | +0.40% |
| unified | +186 | +0.08% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -48 | -0.02% |
| benchmark | -321 | -0.14% |
| gold | -395 | -0.23% |
| oracle | -396 | -0.19% |
| nifty_calls | -5,141 | -2.48% |

Average per day so far: unified Rs +599, benchmark Rs +596, intramonth Rs +303, oracle Rs +277, random_hold Rs +259, intraweek Rs +195, snake_abs_exit Rs +175, snake_abs_exit_conv Rs +167, benchmark_smallcap Rs +117, nifty_calls Rs +54, snake_abs Rs +9, snake_abs_conv Rs +4, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -10, snake_viper_tick Rs -153, snake_anaconda Rs -194, snake_nonews Rs -264, snake Rs -282, gold Rs -727

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.