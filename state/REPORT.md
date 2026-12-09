# Paper trading report

Updated 2026-12-09 14:01 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,418 | +14.21% | 0 | - | 236 |
| benchmark | 225,933 | +12.97% | 0 | - | 237 |
| intramonth | 217,255 | +8.63% | 0 | - | 235 |
| oracle | 216,024 | +8.01% | 1 | 0% | 279 |
| random_hold | 212,964 | +6.48% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,584 | +4.79% | 2 | 50% | 345 |
| intraweek | 208,306 | +4.15% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,247 | +3.12% | 3 | 67% | 414 |
| benchmark_smallcap | 205,773 | +2.89% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,319 | -1.34% | 1 | 100% | 255 |
| snake_abs_conv | 197,129 | -1.44% | 1 | 100% | 255 |
| snake_viper_wild | 195,063 | -2.47% | 19 | 42% | 3,269 |
| snake_viper_tick | 190,527 | -4.74% | 18 | 39% | 3,056 |
| snake_anaconda | 190,270 | -4.87% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,833 | -13.58% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,145 (-4.43%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,170 | +0.56% |
| benchmark_smallcap | +886 | +0.43% |
| random_hold | +402 | +0.19% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -282 | -0.13% |
| unified | -382 | -0.17% |
| benchmark | -788 | -0.35% |
| gold | -855 | -0.49% |
| snake_viper_tick | -1,151 | -0.60% |
| snake_viper_wild | -1,197 | -0.61% |
| snake_abs_conv | -1,240 | -0.62% |
| snake_abs | -1,241 | -0.62% |
| snake_abs_exit_conv | -1,405 | -0.68% |
| snake_abs_exit | -1,446 | -0.69% |
| oracle | -1,469 | -0.68% |
| snake_anaconda | -2,013 | -1.05% |

Average per day so far: unified Rs +568, benchmark Rs +519, intramonth Rs +345, oracle Rs +320, random_hold Rs +259, snake_abs_exit Rs +204, intraweek Rs +166, snake_abs_exit_conv Rs +133, benchmark_smallcap Rs +125, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -56, snake_abs_conv Rs -61, snake_viper_wild Rs -118, nifty_calls Rs -211, snake_anaconda Rs -216, snake_nonews Rs -231, snake_viper_tick Rs -243, snake Rs -248, gold Rs -543

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.