# Paper trading report

Updated 2026-12-01 11:04 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,474 | +13.24% | 0 | - | 236 |
| benchmark | 225,979 | +12.99% | 0 | - | 237 |
| intramonth | 213,675 | +6.84% | 0 | - | 235 |
| oracle | 212,673 | +6.34% | 0 | - | 233 |
| random_hold | 211,006 | +5.50% | 15 | 73% | 1,219 |
| intraweek | 207,993 | +4.00% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,350 | +3.67% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,221 | +3.61% | 3 | 67% | 385 |
| benchmark_smallcap | 204,685 | +2.34% | 0 | - | 237 |
| nifty_calls | 201,694 | +0.85% | 3 | 33% | 231 |
| snake_abs | 200,932 | +0.47% | 1 | 100% | 255 |
| snake_abs_conv | 200,747 | +0.37% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,725 | -0.64% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,053 | -2.97% | 16 | 44% | 2,768 |
| snake_anaconda | 192,701 | -3.65% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,408 | -16.30% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,553 (-5.22%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,351 | +1.64% |
| snake_viper_wild | +3,095 | +1.58% |
| snake_viper_tick | +3,061 | +1.60% |
| snake_abs_conv | +2,085 | +1.05% |
| snake_abs | +2,085 | +1.05% |
| snake_abs_exit_conv | +2,038 | +0.99% |
| benchmark_smallcap | +1,547 | +0.76% |
| snake_anaconda | +1,291 | +0.67% |
| random_hold | +467 | +0.22% |
| unified | +308 | +0.14% |
| intramonth | +275 | +0.13% |
| intraweek | +249 | +0.12% |
| oracle | +77 | +0.04% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -551 | -0.24% |
| gold | -986 | -0.59% |
| nifty_calls | -5,822 | -2.81% |

Average per day so far: unified Rs +602, benchmark Rs +590, intramonth Rs +311, oracle Rs +288, random_hold Rs +250, intraweek Rs +182, snake_abs_exit Rs +179, snake_abs_exit_conv Rs +176, benchmark_smallcap Rs +117, nifty_calls Rs +39, snake_abs Rs +22, snake_abs_conv Rs +18, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -35, snake_viper_tick Rs -180, snake_anaconda Rs -187, snake_nonews Rs -264, snake Rs -282, gold Rs -741

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.