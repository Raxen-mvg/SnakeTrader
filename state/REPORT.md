# Paper trading report

Updated 2026-11-30 09:41 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,095 | +13.05% | 0 | - | 236 |
| benchmark | 225,543 | +12.77% | 0 | - | 237 |
| intramonth | 213,471 | +6.74% | 0 | - | 235 |
| oracle | 213,389 | +6.69% | 0 | - | 233 |
| random_hold | 211,517 | +5.76% | 14 | 71% | 1,093 |
| intraweek | 208,000 | +4.00% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,751 | +3.38% | 2 | 50% | 345 |
| snake_abs_exit | 206,084 | +3.04% | 2 | 50% | 345 |
| benchmark_smallcap | 203,710 | +1.85% | 0 | - | 237 |
| nifty_calls | 202,716 | +1.36% | 3 | 33% | 231 |
| snake_abs | 201,047 | +0.52% | 1 | 100% | 255 |
| snake_abs_conv | 200,866 | +0.43% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,346 | -1.83% | 17 | 47% | 2,973 |
| snake_anaconda | 194,140 | -2.93% | 3 | 33% | 374 |
| snake_viper_tick | 191,691 | -4.15% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,071 | -14.96% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,280 (-4.86%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,491 | +1.81% |
| unified | +2,629 | +1.18% |
| intramonth | +2,310 | +1.09% |
| benchmark_smallcap | +2,264 | +1.12% |
| snake_viper_tick | +2,113 | +1.11% |
| benchmark | +2,104 | +0.94% |
| snake_abs_exit | +1,790 | +0.88% |
| oracle | +1,789 | +0.84% |
| snake_abs_conv | +1,353 | +0.68% |
| snake_abs | +1,343 | +0.67% |
| snake_anaconda | +1,115 | +0.58% |
| nifty_calls | +880 | +0.44% |
| snake_abs_exit_conv | +216 | +0.10% |
| random_hold | +151 | +0.07% |
| intraweek | +105 | +0.05% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -559 | -0.33% |

Average per day so far: unified Rs +607, benchmark Rs +594, intramonth Rs +313, oracle Rs +311, random_hold Rs +268, intraweek Rs +186, snake_abs_exit_conv Rs +169, snake_abs_exit Rs +152, benchmark_smallcap Rs +95, nifty_calls Rs +63, snake_abs Rs +26, snake_abs_conv Rs +22, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -104, snake_anaconda Rs -154, snake_viper_tick Rs -260, snake_nonews Rs -270, snake Rs -289, gold Rs -696

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.