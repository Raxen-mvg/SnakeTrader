# Paper trading report

Updated 2026-12-01 14:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,438 | +13.22% | 0 | - | 236 |
| benchmark | 226,400 | +13.20% | 0 | - | 237 |
| intramonth | 213,422 | +6.71% | 0 | - | 235 |
| oracle | 211,890 | +5.95% | 0 | - | 233 |
| random_hold | 211,198 | +5.60% | 15 | 73% | 1,219 |
| intraweek | 208,277 | +4.14% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,506 | +3.75% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,927 | +3.46% | 3 | 67% | 385 |
| benchmark_smallcap | 204,562 | +2.28% | 0 | - | 237 |
| nifty_calls | 202,534 | +1.27% | 3 | 33% | 231 |
| snake_abs | 200,657 | +0.33% | 1 | 100% | 255 |
| snake_abs_conv | 200,455 | +0.23% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,577 | -0.71% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,910 | -3.04% | 16 | 44% | 2,768 |
| snake_anaconda | 192,124 | -3.94% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,526 | -15.74% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,474 (-5.26%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,507 | +1.72% |
| snake_viper_wild | +2,947 | +1.51% |
| snake_viper_tick | +2,917 | +1.53% |
| snake_abs | +1,810 | +0.91% |
| snake_abs_conv | +1,793 | +0.90% |
| snake_abs_exit_conv | +1,745 | +0.85% |
| benchmark_smallcap | +1,424 | +0.70% |
| snake_anaconda | +714 | +0.37% |
| random_hold | +659 | +0.31% |
| intraweek | +534 | +0.26% |
| unified | +272 | +0.12% |
| gold | +132 | +0.08% |
| intramonth | +22 | +0.01% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -130 | -0.06% |
| oracle | -707 | -0.33% |
| nifty_calls | -4,982 | -2.40% |

Average per day so far: unified Rs +601, benchmark Rs +600, intramonth Rs +305, oracle Rs +270, random_hold Rs +254, intraweek Rs +188, snake_abs_exit Rs +183, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +114, nifty_calls Rs +58, snake_abs Rs +16, snake_abs_conv Rs +11, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -40, snake_viper_tick Rs -185, snake_anaconda Rs -202, snake_nonews Rs -264, snake Rs -282, gold Rs -715

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.