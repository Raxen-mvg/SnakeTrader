# Paper trading report

Updated 2026-12-01 12:04 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,040 | +13.02% | 0 | - | 236 |
| benchmark | 225,933 | +12.97% | 0 | - | 237 |
| intramonth | 212,944 | +6.47% | 0 | - | 235 |
| oracle | 212,819 | +6.41% | 0 | - | 233 |
| random_hold | 211,314 | +5.66% | 15 | 73% | 1,219 |
| intraweek | 208,505 | +4.25% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,375 | +3.69% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,866 | +3.43% | 3 | 67% | 385 |
| benchmark_smallcap | 204,416 | +2.21% | 0 | - | 237 |
| nifty_calls | 201,451 | +0.72% | 3 | 33% | 231 |
| snake_abs | 200,249 | +0.12% | 1 | 100% | 255 |
| snake_abs_conv | 200,054 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,640 | -0.18% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,937 | -2.53% | 16 | 44% | 2,768 |
| snake_anaconda | 192,237 | -3.88% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,408 | -16.30% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,407 (-5.30%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,010 | +2.05% |
| snake_viper_tick | +3,944 | +2.06% |
| snake_abs_exit | +3,377 | +1.66% |
| snake_abs_exit_conv | +1,683 | +0.82% |
| snake_abs | +1,402 | +0.70% |
| snake_abs_conv | +1,392 | +0.70% |
| benchmark_smallcap | +1,278 | +0.63% |
| snake_anaconda | +826 | +0.43% |
| random_hold | +775 | +0.37% |
| intraweek | +762 | +0.37% |
| oracle | +223 | +0.10% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -126 | -0.06% |
| intramonth | -456 | -0.21% |
| benchmark | -597 | -0.26% |
| gold | -986 | -0.59% |
| nifty_calls | -6,065 | -2.92% |

Average per day so far: unified Rs +592, benchmark Rs +589, intramonth Rs +294, oracle Rs +291, random_hold Rs +257, intraweek Rs +193, snake_abs_exit Rs +180, snake_abs_exit_conv Rs +167, benchmark_smallcap Rs +110, nifty_calls Rs +33, snake_abs Rs +6, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -10, snake_viper_tick Rs -153, snake_anaconda Rs -199, snake_nonews Rs -264, snake Rs -282, gold Rs -741

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.