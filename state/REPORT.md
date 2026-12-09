# Paper trading report

Updated 2026-12-09 11:40 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,409 | +14.21% | 0 | - | 236 |
| benchmark | 226,706 | +13.35% | 0 | - | 237 |
| intramonth | 217,312 | +8.66% | 0 | - | 235 |
| oracle | 216,236 | +8.12% | 1 | 0% | 279 |
| random_hold | 212,640 | +6.32% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,792 | +5.90% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,420 | +4.21% | 3 | 67% | 414 |
| intraweek | 207,841 | +3.92% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,761 | +2.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,932 | -0.53% | 1 | 100% | 255 |
| snake_abs_conv | 198,742 | -0.63% | 1 | 100% | 255 |
| snake_viper_wild | 196,313 | -1.84% | 19 | 42% | 3,269 |
| snake_anaconda | 192,124 | -3.94% | 3 | 33% | 374 |
| snake_viper_tick | 191,728 | -4.14% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,405 | -13.80% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,209 (-4.40%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +874 | +0.43% |
| snake_abs_exit_conv | +768 | +0.37% |
| snake_abs_exit | +762 | +0.36% |
| intraweek | +705 | +0.34% |
| snake_abs_conv | +373 | +0.19% |
| snake_abs | +372 | +0.19% |
| random_hold | +78 | +0.04% |
| snake_viper_wild | +53 | +0.03% |
| snake_viper_tick | +51 | +0.03% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark | -15 | -0.01% |
| snake_anaconda | -159 | -0.08% |
| intramonth | -224 | -0.10% |
| unified | -391 | -0.17% |
| oracle | -1,258 | -0.58% |
| gold | -1,282 | -0.74% |

Average per day so far: unified Rs +568, benchmark Rs +534, intramonth Rs +346, oracle Rs +325, random_hold Rs +253, snake_abs_exit Rs +251, snake_abs_exit_conv Rs +179, intraweek Rs +157, benchmark_smallcap Rs +125, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -22, snake_abs_conv Rs -27, snake_viper_wild Rs -88, snake_anaconda Rs -175, nifty_calls Rs -211, snake_viper_tick Rs -212, snake_nonews Rs -231, snake Rs -248, gold Rs -552

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.