# Paper trading report

Updated 2026-12-09 13:46 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,411 | +14.21% | 0 | - | 236 |
| benchmark | 225,887 | +12.94% | 0 | - | 237 |
| intramonth | 217,141 | +8.57% | 0 | - | 235 |
| oracle | 215,837 | +7.92% | 1 | 0% | 279 |
| random_hold | 212,863 | +6.43% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,379 | +4.69% | 2 | 50% | 345 |
| intraweek | 208,171 | +4.08% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,295 | +3.15% | 3 | 67% | 414 |
| benchmark_smallcap | 205,672 | +2.84% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 196,926 | -1.54% | 1 | 100% | 255 |
| snake_abs_conv | 196,732 | -1.63% | 1 | 100% | 255 |
| snake_viper_wild | 196,242 | -1.88% | 19 | 42% | 3,269 |
| snake_viper_tick | 191,681 | -4.16% | 18 | 39% | 3,056 |
| snake_anaconda | 189,923 | -5.04% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,866 | -13.57% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,063 (-4.47%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,034 | +0.50% |
| benchmark_smallcap | +785 | +0.38% |
| random_hold | +301 | +0.14% |
| snake_viper_tick | +3 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_viper_wild | -18 | -0.01% |
| unified | -389 | -0.17% |
| intramonth | -396 | -0.18% |
| gold | -822 | -0.47% |
| benchmark | -834 | -0.37% |
| snake_abs_exit_conv | -1,356 | -0.65% |
| snake_abs | -1,634 | -0.82% |
| snake_abs_conv | -1,636 | -0.82% |
| snake_abs_exit | -1,651 | -0.78% |
| oracle | -1,657 | -0.76% |
| snake_anaconda | -2,360 | -1.23% |

Average per day so far: unified Rs +568, benchmark Rs +518, intramonth Rs +343, oracle Rs +317, random_hold Rs +257, snake_abs_exit Rs +200, intraweek Rs +163, snake_abs_exit_conv Rs +134, benchmark_smallcap Rs +123, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -64, snake_abs_conv Rs -70, snake_viper_wild Rs -89, nifty_calls Rs -211, snake_viper_tick Rs -213, snake_anaconda Rs -224, snake_nonews Rs -231, snake Rs -248, gold Rs -543

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.