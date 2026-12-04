# Paper trading report

Updated 2026-12-04 15:19 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,221 | +13.61% | 0 | - | 236 |
| benchmark | 224,992 | +12.50% | 0 | - | 237 |
| intramonth | 216,150 | +8.07% | 0 | - | 235 |
| oracle | 213,256 | +6.63% | 0 | - | 233 |
| snake_abs_exit | 213,035 | +6.52% | 2 | 50% | 345 |
| random_hold | 210,969 | +5.48% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,514 | +5.26% | 3 | 67% | 414 |
| intraweek | 207,659 | +3.83% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,934 | +1.97% | 0 | - | 237 |
| snake_abs | 201,849 | +0.93% | 1 | 100% | 255 |
| snake_abs_conv | 201,664 | +0.83% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,258 | -1.37% | 19 | 42% | 3,269 |
| snake_anaconda | 193,866 | -3.07% | 3 | 33% | 374 |
| snake_viper_tick | 192,685 | -3.66% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,904 | -15.55% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,658 (-5.17%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,719 | +2.27% |
| snake_abs_exit_conv | +3,078 | +1.48% |
| snake_anaconda | +1,978 | +1.03% |
| snake_abs_conv | +1,693 | +0.85% |
| snake_abs | +1,674 | +0.84% |
| oracle | +1,266 | +0.60% |
| benchmark | +1,033 | +0.46% |
| unified | +380 | +0.17% |
| intramonth | +123 | +0.06% |
| random_hold | +17 | +0.01% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -144 | -0.07% |
| benchmark_smallcap | -370 | -0.18% |
| gold | -1,480 | -0.87% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,845 | -2.45% |
| snake_viper_wild | -5,010 | -2.48% |

Average per day so far: unified Rs +579, benchmark Rs +532, intramonth Rs +344, snake_abs_exit Rs +296, oracle Rs +282, snake_abs_exit_conv Rs +239, random_hold Rs +233, intraweek Rs +163, benchmark_smallcap Rs +91, snake_abs Rs +41, snake_abs_conv Rs +38, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -70, snake_anaconda Rs -146, snake_viper_tick Rs -203, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -662

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.