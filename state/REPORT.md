# Paper trading report

Updated 2026-11-30 13:31 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,270 | +13.13% | 0 | - | 237 |
| unified | 225,808 | +12.90% | 0 | - | 236 |
| intramonth | 213,081 | +6.54% | 0 | - | 235 |
| oracle | 212,793 | +6.40% | 0 | - | 233 |
| random_hold | 210,663 | +5.33% | 14 | 71% | 1,093 |
| intraweek | 207,415 | +3.71% | 45 | 51% | 4,937 |
| nifty_calls | 206,305 | +3.15% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,533 | +2.77% | 2 | 50% | 345 |
| snake_abs_exit | 204,538 | +2.27% | 2 | 50% | 345 |
| benchmark_smallcap | 203,273 | +1.64% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,467 | -0.27% | 1 | 100% | 255 |
| snake_abs_conv | 199,279 | -0.36% | 1 | 100% | 255 |
| snake_viper_wild | 196,624 | -1.69% | 17 | 47% | 2,973 |
| snake_anaconda | 192,124 | -3.94% | 3 | 33% | 374 |
| snake_viper_tick | 191,952 | -4.02% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,085 | -15.46% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,678 (-5.16%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,469 | +2.21% |
| snake_viper_wild | +3,769 | +1.95% |
| benchmark | +2,830 | +1.27% |
| snake_viper_tick | +2,374 | +1.25% |
| unified | +2,343 | +1.05% |
| intramonth | +1,920 | +0.91% |
| benchmark_smallcap | +1,827 | +0.91% |
| oracle | +1,193 | +0.56% |
| snake_abs_exit | +244 | +0.12% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -234 | -0.12% |
| snake_abs | -237 | -0.12% |
| intraweek | -480 | -0.23% |
| random_hold | -703 | -0.33% |
| snake_anaconda | -900 | -0.47% |
| snake_abs_exit_conv | -1,002 | -0.48% |
| gold | -1,545 | -0.91% |

Average per day so far: benchmark Rs +611, unified Rs +600, intramonth Rs +304, oracle Rs +298, random_hold Rs +248, intraweek Rs +172, nifty_calls Rs +147, snake_abs_exit_conv Rs +138, snake_abs_exit Rs +113, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -13, snake_abs_conv Rs -18, snake_viper_wild Rs -96, snake_anaconda Rs -207, snake_viper_tick Rs -251, snake_nonews Rs -270, snake Rs -289, gold Rs -719

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.