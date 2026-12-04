# Paper trading report

Updated 2026-12-04 12:37 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,036 | +13.52% | 0 | - | 236 |
| benchmark | 224,625 | +12.31% | 0 | - | 237 |
| intramonth | 215,849 | +7.92% | 0 | - | 235 |
| oracle | 212,668 | +6.33% | 0 | - | 233 |
| snake_abs_exit | 212,560 | +6.28% | 2 | 50% | 345 |
| random_hold | 211,723 | +5.86% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,054 | +5.03% | 3 | 67% | 414 |
| intraweek | 208,138 | +4.07% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,780 | +1.39% | 0 | - | 237 |
| snake_abs | 200,787 | +0.39% | 1 | 100% | 255 |
| snake_abs_conv | 200,603 | +0.30% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,687 | -0.66% | 19 | 42% | 3,269 |
| snake_viper_tick | 194,063 | -2.97% | 18 | 39% | 3,056 |
| snake_anaconda | 193,096 | -3.45% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,805 | -15.60% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,404 (-5.30%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,244 | +2.04% |
| snake_abs_exit_conv | +2,618 | +1.26% |
| snake_anaconda | +1,209 | +0.63% |
| random_hold | +771 | +0.37% |
| oracle | +678 | +0.32% |
| benchmark | +666 | +0.30% |
| snake_abs_conv | +632 | +0.32% |
| snake_abs | +612 | +0.31% |
| intraweek | +335 | +0.16% |
| unified | +194 | +0.09% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -177 | -0.08% |
| benchmark_smallcap | -1,525 | -0.75% |
| gold | -1,578 | -0.93% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,467 | -1.75% |
| snake_viper_wild | -3,580 | -1.77% |

Average per day so far: unified Rs +575, benchmark Rs +524, intramonth Rs +337, snake_abs_exit Rs +285, oracle Rs +270, random_hold Rs +249, snake_abs_exit_conv Rs +228, intraweek Rs +173, benchmark_smallcap Rs +65, snake_abs Rs +17, snake_abs_conv Rs +14, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -34, snake_anaconda Rs -164, snake_viper_tick Rs -165, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -664

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.