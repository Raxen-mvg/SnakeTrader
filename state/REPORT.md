# Paper trading report

Updated 2026-12-01 11:40 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 225,964 | +12.98% | 0 | - | 237 |
| unified | 225,847 | +12.92% | 0 | - | 236 |
| intramonth | 212,785 | +6.39% | 0 | - | 235 |
| oracle | 212,626 | +6.31% | 0 | - | 233 |
| random_hold | 211,401 | +5.70% | 15 | 73% | 1,219 |
| intraweek | 208,543 | +4.27% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,316 | +3.66% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,801 | +3.40% | 3 | 67% | 385 |
| benchmark_smallcap | 204,416 | +2.21% | 0 | - | 237 |
| nifty_calls | 201,596 | +0.80% | 3 | 33% | 231 |
| snake_abs | 200,208 | +0.10% | 1 | 100% | 255 |
| snake_abs_conv | 200,012 | +0.01% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,601 | -0.20% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,899 | -2.55% | 16 | 44% | 2,768 |
| snake_anaconda | 192,162 | -3.92% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,062 | -16.47% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,341 (-5.33%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,971 | +2.03% |
| snake_viper_tick | +3,906 | +2.04% |
| snake_abs_exit | +3,317 | +1.63% |
| snake_abs_exit_conv | +1,618 | +0.79% |
| snake_abs | +1,360 | +0.68% |
| snake_abs_conv | +1,349 | +0.68% |
| benchmark_smallcap | +1,278 | +0.63% |
| random_hold | +862 | +0.41% |
| intraweek | +799 | +0.39% |
| snake_anaconda | +751 | +0.39% |
| oracle | +29 | +0.01% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -319 | -0.14% |
| benchmark | -566 | -0.25% |
| intramonth | -615 | -0.29% |
| gold | -1,332 | -0.79% |
| nifty_calls | -5,920 | -2.85% |

Average per day so far: benchmark Rs +590, unified Rs +587, intramonth Rs +291, oracle Rs +287, random_hold Rs +259, intraweek Rs +194, snake_abs_exit Rs +178, snake_abs_exit_conv Rs +166, benchmark_smallcap Rs +110, nifty_calls Rs +36, snake_abs Rs +5, snake_abs_conv Rs +0, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -11, snake_viper_tick Rs -155, snake_anaconda Rs -201, snake_nonews Rs -264, snake Rs -282, gold Rs -749

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.