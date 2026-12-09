# Paper trading report

Updated 2026-12-09 14:43 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,406 | +14.20% | 0 | - | 236 |
| benchmark | 226,591 | +13.30% | 0 | - | 237 |
| intramonth | 217,381 | +8.69% | 0 | - | 235 |
| oracle | 216,143 | +8.07% | 1 | 0% | 279 |
| random_hold | 212,920 | +6.46% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,229 | +5.61% | 2 | 50% | 345 |
| intraweek | 208,369 | +4.18% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,710 | +3.85% | 3 | 67% | 414 |
| benchmark_smallcap | 206,019 | +3.01% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,354 | -0.32% | 1 | 100% | 255 |
| snake_abs_conv | 199,185 | -0.41% | 1 | 100% | 255 |
| snake_viper_wild | 194,971 | -2.52% | 19 | 42% | 3,269 |
| snake_anaconda | 191,783 | -4.11% | 3 | 33% | 374 |
| snake_viper_tick | 190,430 | -4.79% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,540 | -13.23% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,260 (-4.37%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,233 | +0.59% |
| benchmark_smallcap | +1,132 | +0.55% |
| snake_abs_conv | +817 | +0.41% |
| snake_abs | +794 | +0.40% |
| random_hold | +358 | +0.17% |
| snake_abs_exit | +199 | +0.09% |
| snake_abs_exit_conv | +58 | +0.03% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| benchmark | -130 | -0.06% |
| gold | -148 | -0.09% |
| intramonth | -155 | -0.07% |
| unified | -394 | -0.17% |
| snake_anaconda | -500 | -0.26% |
| snake_viper_tick | -1,248 | -0.65% |
| snake_viper_wild | -1,289 | -0.66% |
| oracle | -1,351 | -0.62% |

Average per day so far: unified Rs +568, benchmark Rs +532, intramonth Rs +348, oracle Rs +323, random_hold Rs +258, snake_abs_exit Rs +239, intraweek Rs +167, snake_abs_exit_conv Rs +164, benchmark_smallcap Rs +131, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -13, snake_abs_conv Rs -17, snake_viper_wild Rs -120, snake_anaconda Rs -183, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -245, snake Rs -248, gold Rs -529

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.