# Paper trading report

Updated 2026-12-01 13:34 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,346 | +13.17% | 0 | - | 236 |
| benchmark | 226,346 | +13.17% | 0 | - | 237 |
| intramonth | 213,354 | +6.68% | 0 | - | 235 |
| oracle | 211,865 | +5.93% | 0 | - | 233 |
| random_hold | 211,415 | +5.71% | 15 | 73% | 1,219 |
| intraweek | 208,708 | +4.35% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,282 | +3.64% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,879 | +3.44% | 3 | 67% | 385 |
| benchmark_smallcap | 204,696 | +2.35% | 0 | - | 237 |
| nifty_calls | 202,951 | +1.48% | 3 | 33% | 231 |
| snake_abs | 200,395 | +0.20% | 1 | 100% | 255 |
| snake_abs_conv | 200,202 | +0.10% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,442 | -0.78% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,779 | -3.11% | 16 | 44% | 2,768 |
| snake_anaconda | 192,218 | -3.89% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,164 | -15.92% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,541 (-5.23%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,283 | +1.61% |
| snake_viper_wild | +2,812 | +1.44% |
| snake_viper_tick | +2,786 | +1.46% |
| snake_abs_exit_conv | +1,696 | +0.83% |
| benchmark_smallcap | +1,558 | +0.77% |
| snake_abs | +1,547 | +0.78% |
| snake_abs_conv | +1,539 | +0.78% |
| intraweek | +964 | +0.46% |
| random_hold | +876 | +0.42% |
| snake_anaconda | +808 | +0.42% |
| unified | +180 | +0.08% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -46 | -0.02% |
| benchmark | -184 | -0.08% |
| gold | -230 | -0.14% |
| oracle | -732 | -0.34% |
| nifty_calls | -4,565 | -2.20% |

Average per day so far: benchmark Rs +599, unified Rs +599, intramonth Rs +303, oracle Rs +270, random_hold Rs +259, intraweek Rs +198, snake_abs_exit Rs +178, snake_abs_exit_conv Rs +168, benchmark_smallcap Rs +117, nifty_calls Rs +67, snake_abs Rs +9, snake_abs_conv Rs +5, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -43, snake_viper_tick Rs -189, snake_anaconda Rs -200, snake_nonews Rs -264, snake Rs -282, gold Rs -724

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.