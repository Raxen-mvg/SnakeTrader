# Paper trading report

Updated 2026-12-09 13:22 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,763 | +14.38% | 0 | - | 236 |
| benchmark | 226,224 | +13.11% | 0 | - | 237 |
| intramonth | 217,472 | +8.74% | 0 | - | 235 |
| oracle | 216,271 | +8.13% | 1 | 0% | 279 |
| random_hold | 213,010 | +6.50% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,866 | +5.43% | 2 | 50% | 345 |
| intraweek | 208,292 | +4.15% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,519 | +3.76% | 3 | 67% | 414 |
| benchmark_smallcap | 205,829 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,353 | -0.82% | 1 | 100% | 255 |
| snake_abs_conv | 198,167 | -0.92% | 1 | 100% | 255 |
| snake_viper_wild | 195,507 | -2.25% | 19 | 42% | 3,269 |
| snake_anaconda | 191,390 | -4.30% | 3 | 33% | 374 |
| snake_viper_tick | 190,956 | -4.52% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,227 | -13.39% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,350 (-4.33%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,156 | +0.56% |
| benchmark_smallcap | +942 | +0.46% |
| random_hold | +448 | +0.21% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| unified | -37 | -0.02% |
| intramonth | -64 | -0.03% |
| snake_abs_exit_conv | -133 | -0.06% |
| snake_abs_exit | -163 | -0.08% |
| snake_abs_conv | -201 | -0.10% |
| snake_abs | -207 | -0.10% |
| gold | -460 | -0.27% |
| benchmark | -497 | -0.22% |
| snake_viper_tick | -722 | -0.38% |
| snake_viper_wild | -752 | -0.38% |
| snake_anaconda | -893 | -0.46% |
| oracle | -1,223 | -0.56% |

Average per day so far: unified Rs +575, benchmark Rs +524, intramonth Rs +349, oracle Rs +325, random_hold Rs +260, snake_abs_exit Rs +231, intraweek Rs +166, snake_abs_exit_conv Rs +160, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -34, snake_abs_conv Rs -39, snake_viper_wild Rs -107, snake_anaconda Rs -191, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -232, snake Rs -248, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.