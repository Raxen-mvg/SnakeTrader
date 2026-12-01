# Paper trading report

Updated 2026-12-01 12:46 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,193 | +13.10% | 0 | - | 237 |
| unified | 226,042 | +13.02% | 0 | - | 236 |
| intramonth | 213,051 | +6.53% | 0 | - | 235 |
| oracle | 212,512 | +6.26% | 0 | - | 233 |
| random_hold | 211,482 | +5.74% | 15 | 73% | 1,219 |
| intraweek | 208,745 | +4.37% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,309 | +3.65% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,752 | +3.38% | 3 | 67% | 385 |
| benchmark_smallcap | 204,640 | +2.32% | 0 | - | 237 |
| nifty_calls | 202,723 | +1.36% | 3 | 33% | 231 |
| snake_abs | 200,076 | +0.04% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,920 | -0.04% | 17 | 47% | 2,973 |
| snake_abs_conv | 199,880 | -0.06% | 1 | 100% | 255 |
| snake_viper_tick | 195,209 | -2.40% | 16 | 44% | 2,768 |
| snake_anaconda | 192,148 | -3.93% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,605 | -16.20% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,532 (-5.23%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,290 | +2.19% |
| snake_viper_tick | +4,217 | +2.21% |
| snake_abs_exit | +3,310 | +1.62% |
| snake_abs_exit_conv | +1,570 | +0.77% |
| benchmark_smallcap | +1,502 | +0.74% |
| snake_abs | +1,228 | +0.62% |
| snake_abs_conv | +1,218 | +0.61% |
| intraweek | +1,002 | +0.48% |
| random_hold | +943 | +0.45% |
| snake_anaconda | +738 | +0.39% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| oracle | -85 | -0.04% |
| unified | -124 | -0.06% |
| benchmark | -337 | -0.15% |
| intramonth | -349 | -0.16% |
| gold | -789 | -0.47% |
| nifty_calls | -4,793 | -2.31% |

Average per day so far: benchmark Rs +595, unified Rs +592, intramonth Rs +297, oracle Rs +284, random_hold Rs +261, intraweek Rs +199, snake_abs_exit Rs +178, snake_abs_exit_conv Rs +165, benchmark_smallcap Rs +116, nifty_calls Rs +62, snake_abs Rs +2, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -2, snake_abs_conv Rs -3, snake_viper_tick Rs -145, snake_anaconda Rs -201, snake_nonews Rs -264, snake Rs -282, gold Rs -736

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.