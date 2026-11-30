# Paper trading report

Updated 2026-11-30 12:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,985 | +12.99% | 0 | - | 236 |
| benchmark | 225,811 | +12.90% | 0 | - | 237 |
| intramonth | 213,194 | +6.60% | 0 | - | 235 |
| oracle | 212,484 | +6.24% | 0 | - | 233 |
| random_hold | 210,897 | +5.45% | 14 | 71% | 1,093 |
| intraweek | 207,122 | +3.56% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,027 | +3.01% | 2 | 50% | 345 |
| snake_abs_exit | 205,544 | +2.77% | 2 | 50% | 345 |
| nifty_calls | 204,080 | +2.04% | 3 | 33% | 231 |
| benchmark_smallcap | 203,138 | +1.57% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,909 | -0.05% | 1 | 100% | 255 |
| snake_abs_conv | 199,735 | -0.13% | 1 | 100% | 255 |
| snake_viper_wild | 196,441 | -1.78% | 17 | 47% | 2,973 |
| snake_anaconda | 192,789 | -3.60% | 3 | 33% | 374 |
| snake_viper_tick | 191,786 | -4.11% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,150 | -15.43% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,751 (-5.12%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,586 | +1.86% |
| unified | +2,520 | +1.13% |
| benchmark | +2,372 | +1.06% |
| nifty_calls | +2,244 | +1.11% |
| snake_viper_tick | +2,208 | +1.17% |
| intramonth | +2,033 | +0.96% |
| benchmark_smallcap | +1,693 | +0.84% |
| snake_abs_exit | +1,250 | +0.61% |
| oracle | +884 | +0.42% |
| snake_abs_conv | +222 | +0.11% |
| snake_abs | +205 | +0.10% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -235 | -0.12% |
| random_hold | -468 | -0.22% |
| snake_abs_exit_conv | -508 | -0.25% |
| intraweek | -773 | -0.37% |
| gold | -1,480 | -0.87% |

Average per day so far: unified Rs +604, benchmark Rs +600, intramonth Rs +307, oracle Rs +290, random_hold Rs +253, intraweek Rs +166, snake_abs_exit_conv Rs +151, snake_abs_exit Rs +139, nifty_calls Rs +95, benchmark_smallcap Rs +80, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -2, snake_abs_conv Rs -7, snake_viper_wild Rs -102, snake_anaconda Rs -190, snake_viper_tick Rs -257, snake_nonews Rs -270, snake Rs -289, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.