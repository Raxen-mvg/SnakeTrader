# Paper trading report

Updated 2026-12-08 14:04 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,799 | +14.40% | 0 | - | 236 |
| benchmark | 227,134 | +13.57% | 0 | - | 237 |
| oracle | 217,502 | +8.75% | 0 | - | 233 |
| intramonth | 217,435 | +8.72% | 0 | - | 235 |
| random_hold | 212,486 | +6.24% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,335 | +5.67% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,915 | +3.96% | 3 | 67% | 414 |
| intraweek | 206,952 | +3.48% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,347 | +2.67% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,940 | -0.53% | 1 | 100% | 255 |
| snake_abs_conv | 198,745 | -0.63% | 1 | 100% | 255 |
| snake_viper_wild | 196,946 | -1.53% | 19 | 42% | 3,269 |
| snake_anaconda | 192,401 | -3.80% | 3 | 33% | 374 |
| snake_viper_tick | 192,343 | -3.83% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,819 | -13.09% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,433 (-4.28%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,323 | +0.59% |
| benchmark_smallcap | +830 | +0.41% |
| snake_abs_exit | +570 | +0.27% |
| snake_viper_wild | +340 | +0.17% |
| intramonth | +305 | +0.14% |
| snake_viper_tick | +281 | +0.15% |
| oracle | +248 | +0.11% |
| unified | +192 | +0.08% |
| snake_anaconda | +153 | +0.08% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs | -65 | -0.03% |
| snake_abs_conv | -68 | -0.03% |
| random_hold | -427 | -0.20% |
| snake_abs_exit_conv | -480 | -0.23% |
| intraweek | -598 | -0.29% |
| gold | -625 | -0.36% |

Average per day so far: unified Rs +588, benchmark Rs +554, oracle Rs +357, intramonth Rs +356, random_hold Rs +255, snake_abs_exit Rs +246, snake_abs_exit_conv Rs +172, intraweek Rs +142, benchmark_smallcap Rs +119, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -23, snake_abs_conv Rs -27, snake_viper_wild Rs -74, snake_anaconda Rs -173, snake_viper_tick Rs -201, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -534

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.