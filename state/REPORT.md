# Paper trading report

Updated 2026-12-11 13:58 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,117 | +13.06% | 0 | - | 237 |
| unified | 223,082 | +11.54% | 0 | - | 236 |
| oracle | 216,566 | +8.28% | 1 | 0% | 279 |
| intramonth | 213,408 | +6.70% | 0 | - | 235 |
| random_hold | 212,848 | +6.42% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,001 | +5.50% | 2 | 50% | 345 |
| intraweek | 207,906 | +3.95% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,546 | +3.77% | 3 | 67% | 414 |
| benchmark_smallcap | 203,878 | +1.94% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,461 | -0.27% | 1 | 100% | 255 |
| snake_abs_conv | 199,283 | -0.36% | 1 | 100% | 255 |
| snake_anaconda | 192,850 | -3.58% | 3 | 33% | 374 |
| snake_viper_wild | 191,398 | -4.30% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,970 | -6.51% | 18 | 39% | 3,056 |
| gold | 170,712 | -14.64% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,072 (-5.46%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,356 | +1.25% |
| snake_viper_tick | +2,272 | +1.23% |
| intraweek | +1,173 | +0.57% |
| benchmark | +1,109 | +0.49% |
| random_hold | +296 | +0.14% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -316 | -0.15% |
| oracle | -432 | -0.20% |
| snake_abs_exit_conv | -578 | -0.28% |
| benchmark_smallcap | -751 | -0.37% |
| snake_anaconda | -886 | -0.46% |
| snake_abs | -979 | -0.49% |
| snake_abs_conv | -998 | -0.50% |
| gold | -2,663 | -1.54% |
| unified | -2,866 | -1.27% |
| intramonth | -3,105 | -1.43% |

Average per day so far: benchmark Rs +502, unified Rs +444, oracle Rs +319, intramonth Rs +258, random_hold Rs +247, snake_abs_exit Rs +225, snake_abs_exit_conv Rs +154, intraweek Rs +152, benchmark_smallcap Rs +81, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -11, snake_abs_conv Rs -15, snake_anaconda Rs -152, snake_viper_wild Rs -196, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -318, gold Rs -563

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.