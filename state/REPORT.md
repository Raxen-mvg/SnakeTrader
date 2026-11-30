# Paper trading report

Updated 2026-11-30 10:52 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,768 | +13.38% | 0 | - | 236 |
| benchmark | 225,237 | +12.62% | 0 | - | 237 |
| intramonth | 214,305 | +7.15% | 0 | - | 235 |
| oracle | 212,928 | +6.46% | 0 | - | 233 |
| random_hold | 210,797 | +5.40% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 208,927 | +4.46% | 2 | 50% | 345 |
| snake_abs_exit | 207,727 | +3.86% | 2 | 50% | 345 |
| intraweek | 207,284 | +3.64% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,250 | +1.62% | 0 | - | 237 |
| snake_abs | 202,191 | +1.09% | 1 | 100% | 255 |
| snake_abs_conv | 202,035 | +1.02% | 1 | 100% | 255 |
| nifty_calls | 201,693 | +0.85% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,022 | -1.49% | 17 | 47% | 2,973 |
| snake_anaconda | 195,039 | -2.48% | 3 | 33% | 374 |
| snake_viper_tick | 192,365 | -3.82% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,611 | -15.20% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,407 (-4.80%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,167 | +2.16% |
| snake_abs_exit | +3,433 | +1.68% |
| unified | +3,303 | +1.48% |
| intramonth | +3,144 | +1.49% |
| snake_viper_tick | +2,787 | +1.47% |
| snake_abs_conv | +2,522 | +1.26% |
| snake_abs | +2,487 | +1.25% |
| snake_abs_exit_conv | +2,392 | +1.16% |
| snake_anaconda | +2,014 | +1.04% |
| benchmark_smallcap | +1,805 | +0.90% |
| benchmark | +1,798 | +0.81% |
| oracle | +1,328 | +0.63% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | -143 | -0.07% |
| random_hold | -568 | -0.27% |
| intraweek | -611 | -0.29% |
| gold | -1,019 | -0.60% |

Average per day so far: unified Rs +623, benchmark Rs +587, intramonth Rs +333, oracle Rs +301, random_hold Rs +251, snake_abs_exit_conv Rs +223, snake_abs_exit Rs +193, intraweek Rs +169, benchmark_smallcap Rs +83, snake_abs Rs +53, snake_abs_conv Rs +51, nifty_calls Rs +39, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -85, snake_anaconda Rs -131, snake_viper_tick Rs -239, snake_nonews Rs -270, snake Rs -289, gold Rs -707

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.