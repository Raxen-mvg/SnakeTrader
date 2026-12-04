# Paper trading report

Updated 2026-12-04 13:22 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,261 | +13.63% | 0 | - | 236 |
| benchmark | 224,679 | +12.34% | 0 | - | 237 |
| intramonth | 215,998 | +8.00% | 0 | - | 235 |
| snake_abs_exit | 213,993 | +7.00% | 2 | 50% | 345 |
| oracle | 212,956 | +6.48% | 0 | - | 233 |
| random_hold | 211,786 | +5.89% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 211,207 | +5.60% | 3 | 67% | 414 |
| intraweek | 208,029 | +4.01% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,026 | +1.51% | 0 | - | 237 |
| snake_abs | 202,205 | +1.10% | 1 | 100% | 255 |
| snake_abs_conv | 202,026 | +1.01% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,612 | -1.19% | 19 | 42% | 3,269 |
| snake_anaconda | 194,772 | -2.61% | 3 | 33% | 374 |
| snake_viper_tick | 193,007 | -3.50% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,509 | -15.74% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,624 (-5.19%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +5,677 | +2.73% |
| snake_abs_exit_conv | +3,771 | +1.82% |
| snake_anaconda | +2,884 | +1.50% |
| snake_abs_conv | +2,055 | +1.03% |
| snake_abs | +2,030 | +1.01% |
| oracle | +966 | +0.46% |
| random_hold | +835 | +0.40% |
| benchmark | +719 | +0.32% |
| unified | +420 | +0.18% |
| intraweek | +226 | +0.11% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -28 | -0.01% |
| benchmark_smallcap | -1,278 | -0.63% |
| gold | -1,874 | -1.10% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,523 | -2.29% |
| snake_viper_wild | -4,656 | -2.30% |

Average per day so far: unified Rs +580, benchmark Rs +525, intramonth Rs +340, snake_abs_exit Rs +318, oracle Rs +276, snake_abs_exit_conv Rs +255, random_hold Rs +251, intraweek Rs +171, benchmark_smallcap Rs +70, snake_abs Rs +49, snake_abs_conv Rs +46, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -61, snake_anaconda Rs -124, snake_viper_tick Rs -194, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -670

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.