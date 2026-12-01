# Paper trading report

Updated 2026-12-01 12:52 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,079 | +13.04% | 0 | - | 237 |
| unified | 226,052 | +13.03% | 0 | - | 236 |
| intramonth | 213,073 | +6.54% | 0 | - | 235 |
| oracle | 212,512 | +6.26% | 0 | - | 233 |
| random_hold | 211,565 | +5.78% | 15 | 73% | 1,219 |
| intraweek | 208,846 | +4.42% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,230 | +3.62% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,696 | +3.35% | 3 | 67% | 385 |
| benchmark_smallcap | 204,596 | +2.30% | 0 | - | 237 |
| nifty_calls | 201,698 | +0.85% | 3 | 33% | 231 |
| snake_abs | 200,086 | +0.04% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,920 | -0.04% | 17 | 47% | 2,973 |
| snake_abs_conv | 199,890 | -0.06% | 1 | 100% | 255 |
| snake_viper_tick | 195,209 | -2.40% | 16 | 44% | 2,768 |
| snake_anaconda | 192,158 | -3.92% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,441 | -16.28% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,463 (-5.27%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,290 | +2.19% |
| snake_viper_tick | +4,217 | +2.21% |
| snake_abs_exit | +3,231 | +1.58% |
| snake_abs_exit_conv | +1,514 | +0.74% |
| benchmark_smallcap | +1,457 | +0.72% |
| snake_abs | +1,238 | +0.62% |
| snake_abs_conv | +1,228 | +0.62% |
| intraweek | +1,102 | +0.53% |
| random_hold | +1,026 | +0.49% |
| snake_anaconda | +748 | +0.39% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| oracle | -84 | -0.04% |
| unified | -114 | -0.05% |
| intramonth | -327 | -0.15% |
| benchmark | -451 | -0.20% |
| gold | -954 | -0.57% |
| nifty_calls | -5,818 | -2.80% |

Average per day so far: benchmark Rs +593, unified Rs +592, intramonth Rs +297, oracle Rs +284, random_hold Rs +263, intraweek Rs +201, snake_abs_exit Rs +176, snake_abs_exit_conv Rs +163, benchmark_smallcap Rs +115, nifty_calls Rs +39, snake_abs Rs +2, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -2, snake_abs_conv Rs -3, snake_viper_tick Rs -145, snake_anaconda Rs -201, snake_nonews Rs -264, snake Rs -282, gold Rs -740

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.