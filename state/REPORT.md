# Paper trading report

Updated 2026-11-30 11:26 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,373 | +13.19% | 0 | - | 236 |
| benchmark | 225,459 | +12.73% | 0 | - | 237 |
| intramonth | 213,618 | +6.81% | 0 | - | 235 |
| oracle | 213,425 | +6.71% | 0 | - | 233 |
| random_hold | 210,540 | +5.27% | 14 | 71% | 1,093 |
| intraweek | 207,196 | +3.60% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,974 | +2.99% | 2 | 50% | 345 |
| snake_abs_exit | 205,314 | +2.66% | 2 | 50% | 345 |
| benchmark_smallcap | 203,194 | +1.60% | 0 | - | 237 |
| nifty_calls | 202,601 | +1.30% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,985 | -0.01% | 1 | 100% | 255 |
| snake_abs_conv | 199,800 | -0.10% | 1 | 100% | 255 |
| snake_viper_wild | 197,813 | -1.09% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,113 | -3.44% | 16 | 44% | 2,768 |
| snake_anaconda | 192,959 | -3.52% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,348 | -15.33% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,984 (-5.01%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,958 | +2.57% |
| snake_viper_tick | +3,535 | +1.86% |
| unified | +2,908 | +1.30% |
| intramonth | +2,456 | +1.16% |
| benchmark | +2,020 | +0.90% |
| oracle | +1,825 | +0.86% |
| benchmark_smallcap | +1,749 | +0.87% |
| snake_abs_exit | +1,020 | +0.50% |
| nifty_calls | +765 | +0.38% |
| snake_abs_conv | +287 | +0.14% |
| snake_abs | +281 | +0.14% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -65 | -0.03% |
| snake_abs_exit_conv | -561 | -0.27% |
| intraweek | -700 | -0.34% |
| random_hold | -826 | -0.39% |
| gold | -1,282 | -0.75% |

Average per day so far: unified Rs +613, benchmark Rs +592, intramonth Rs +317, oracle Rs +312, random_hold Rs +245, intraweek Rs +167, snake_abs_exit_conv Rs +149, snake_abs_exit Rs +133, benchmark_smallcap Rs +82, nifty_calls Rs +60, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -0, snake_abs_conv Rs -5, snake_viper_wild Rs -62, snake_anaconda Rs -185, snake_viper_tick Rs -215, snake_nonews Rs -270, snake Rs -289, gold Rs -713

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.