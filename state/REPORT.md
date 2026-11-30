# Paper trading report

Updated 2026-11-30 13:25 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,308 | +13.15% | 0 | - | 237 |
| unified | 225,873 | +12.94% | 0 | - | 236 |
| intramonth | 213,148 | +6.57% | 0 | - | 235 |
| oracle | 212,265 | +6.13% | 0 | - | 233 |
| random_hold | 210,654 | +5.33% | 14 | 71% | 1,093 |
| intraweek | 207,396 | +3.70% | 45 | 51% | 4,937 |
| nifty_calls | 206,540 | +3.27% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,548 | +2.77% | 2 | 50% | 345 |
| snake_abs_exit | 204,697 | +2.35% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,528 | -0.24% | 1 | 100% | 255 |
| snake_abs_conv | 199,343 | -0.33% | 1 | 100% | 255 |
| snake_viper_wild | 195,144 | -2.43% | 17 | 47% | 2,973 |
| snake_anaconda | 192,015 | -3.99% | 3 | 33% | 374 |
| snake_viper_tick | 190,525 | -4.74% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,068 | -15.47% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,612 (-5.19%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,705 | +2.33% |
| benchmark | +2,869 | +1.28% |
| unified | +2,408 | +1.08% |
| snake_viper_wild | +2,289 | +1.19% |
| intramonth | +1,986 | +0.94% |
| benchmark_smallcap | +1,850 | +0.92% |
| snake_viper_tick | +947 | +0.50% |
| oracle | +665 | +0.31% |
| snake_abs_exit | +403 | +0.20% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -170 | -0.09% |
| snake_abs | -176 | -0.09% |
| intraweek | -500 | -0.24% |
| random_hold | -711 | -0.34% |
| snake_abs_exit_conv | -987 | -0.48% |
| snake_anaconda | -1,010 | -0.52% |
| gold | -1,562 | -0.92% |

Average per day so far: benchmark Rs +612, unified Rs +602, intramonth Rs +306, oracle Rs +285, random_hold Rs +248, intraweek Rs +172, nifty_calls Rs +152, snake_abs_exit_conv Rs +139, snake_abs_exit Rs +117, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -12, snake_abs_conv Rs -16, snake_viper_wild Rs -139, snake_anaconda Rs -210, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -296, gold Rs -719

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.