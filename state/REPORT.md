# Paper trading report

Updated 2026-12-10 15:30 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,947 | +12.97% | 0 | - | 236 |
| benchmark | 225,008 | +12.50% | 0 | - | 237 |
| oracle | 216,997 | +8.50% | 1 | 0% | 279 |
| intramonth | 216,514 | +8.26% | 0 | - | 235 |
| random_hold | 212,551 | +6.28% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,317 | +5.66% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,124 | +4.06% | 3 | 67% | 414 |
| intraweek | 206,733 | +3.37% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,629 | +2.31% | 0 | - | 237 |
| snake_abs | 200,440 | +0.22% | 1 | 100% | 255 |
| snake_abs_conv | 200,281 | +0.14% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_anaconda | 193,736 | -3.13% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_viper_wild | 189,042 | -5.48% | 19 | 42% | 3,269 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 184,698 | -7.65% | 18 | 39% | 3,056 |
| gold | 173,375 | -13.31% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,427 (-4.79%).

Profit on 2026-12-10:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_conv | +1,020 | +0.51% |
| snake_abs | +1,005 | +0.50% |
| snake_anaconda | +928 | +0.48% |
| snake_abs_exit_conv | +332 | +0.16% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -48 | -0.02% |
| gold | -197 | -0.11% |
| random_hold | -397 | -0.19% |
| oracle | -534 | -0.24% |
| intramonth | -770 | -0.35% |
| benchmark_smallcap | -1,300 | -0.63% |
| benchmark | -1,515 | -0.67% |
| intraweek | -1,893 | -0.91% |
| unified | -2,433 | -1.06% |
| snake_viper_tick | -5,390 | -2.83% |
| snake_viper_wild | -5,578 | -2.87% |

Average per day so far: unified Rs +509, benchmark Rs +490, oracle Rs +333, intramonth Rs +324, random_hold Rs +246, snake_abs_exit Rs +236, snake_abs_exit_conv Rs +169, intraweek Rs +132, benchmark_smallcap Rs +98, snake_abs Rs +9, snake_abs_conv Rs +6, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_anaconda Rs -136, nifty_calls Rs -207, snake_nonews Rs -226, snake Rs -243, snake_viper_wild Rs -255, snake_viper_tick Rs -383, gold Rs -522

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.