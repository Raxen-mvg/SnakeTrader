# Paper trading report

Updated 2026-12-04 14:28 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,944 | +13.47% | 0 | - | 236 |
| benchmark | 224,503 | +12.25% | 0 | - | 237 |
| intramonth | 215,609 | +7.80% | 0 | - | 235 |
| oracle | 212,674 | +6.34% | 0 | - | 233 |
| snake_abs_exit | 212,659 | +6.33% | 2 | 50% | 345 |
| random_hold | 210,988 | +5.49% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,020 | +5.01% | 3 | 67% | 414 |
| intraweek | 207,225 | +3.61% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,194 | +1.60% | 0 | - | 237 |
| snake_abs | 201,385 | +0.69% | 1 | 100% | 255 |
| snake_abs_conv | 201,195 | +0.60% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,101 | -1.45% | 19 | 42% | 3,269 |
| snake_anaconda | 193,290 | -3.35% | 3 | 33% | 374 |
| snake_viper_tick | 192,525 | -3.74% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,887 | -15.56% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,282 (-5.36%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,343 | +2.08% |
| snake_abs_exit_conv | +2,584 | +1.25% |
| snake_anaconda | +1,402 | +0.73% |
| snake_abs_conv | +1,224 | +0.61% |
| snake_abs | +1,210 | +0.60% |
| oracle | +684 | +0.32% |
| benchmark | +543 | +0.24% |
| unified | +103 | +0.04% |
| random_hold | +37 | +0.02% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -418 | -0.19% |
| intraweek | -578 | -0.28% |
| benchmark_smallcap | -1,110 | -0.54% |
| gold | -1,496 | -0.88% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,005 | -2.53% |
| snake_viper_wild | -5,167 | -2.56% |

Average per day so far: unified Rs +573, benchmark Rs +521, intramonth Rs +332, snake_abs_exit Rs +288, oracle Rs +270, random_hold Rs +234, snake_abs_exit_conv Rs +228, intraweek Rs +154, benchmark_smallcap Rs +74, snake_abs Rs +31, snake_abs_conv Rs +27, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -74, snake_anaconda Rs -160, snake_viper_tick Rs -208, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -662

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.