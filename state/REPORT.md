# Paper trading report

Updated 2026-12-01 11:34 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,924 | +12.96% | 0 | - | 236 |
| benchmark | 225,918 | +12.96% | 0 | - | 237 |
| intramonth | 212,835 | +6.42% | 0 | - | 235 |
| oracle | 212,682 | +6.34% | 0 | - | 233 |
| random_hold | 211,337 | +5.67% | 15 | 73% | 1,219 |
| intraweek | 208,384 | +4.19% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,387 | +3.69% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,760 | +3.38% | 3 | 67% | 385 |
| benchmark_smallcap | 204,495 | +2.25% | 0 | - | 237 |
| nifty_calls | 201,478 | +0.74% | 3 | 33% | 231 |
| snake_abs | 200,125 | +0.06% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,928 | -0.04% | 1 | 100% | 255 |
| snake_viper_wild | 199,592 | -0.20% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,890 | -2.56% | 16 | 44% | 2,768 |
| snake_anaconda | 192,034 | -3.98% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,832 | -16.58% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,350 (-5.33%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,962 | +2.02% |
| snake_viper_tick | +3,897 | +2.04% |
| snake_abs_exit | +3,388 | +1.66% |
| snake_abs_exit_conv | +1,578 | +0.77% |
| benchmark_smallcap | +1,356 | +0.67% |
| snake_abs | +1,277 | +0.64% |
| snake_abs_conv | +1,266 | +0.64% |
| random_hold | +798 | +0.38% |
| intraweek | +641 | +0.31% |
| snake_anaconda | +624 | +0.33% |
| oracle | +85 | +0.04% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -242 | -0.11% |
| intramonth | -565 | -0.27% |
| benchmark | -612 | -0.27% |
| gold | -1,562 | -0.93% |
| nifty_calls | -6,038 | -2.91% |

Average per day so far: unified Rs +589, benchmark Rs +589, intramonth Rs +292, oracle Rs +288, random_hold Rs +258, intraweek Rs +191, snake_abs_exit Rs +180, snake_abs_exit_conv Rs +165, benchmark_smallcap Rs +112, nifty_calls Rs +34, snake_abs Rs +3, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -2, snake_viper_wild Rs -11, snake_viper_tick Rs -155, snake_anaconda Rs -204, snake_nonews Rs -264, snake Rs -282, gold Rs -754

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.