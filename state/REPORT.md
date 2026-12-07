# Paper trading report

Updated 2026-12-07 12:52 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,148 | +14.07% | 0 | - | 236 |
| benchmark | 224,969 | +12.48% | 0 | - | 237 |
| intramonth | 216,680 | +8.34% | 0 | - | 235 |
| oracle | 216,645 | +8.32% | 0 | - | 233 |
| random_hold | 212,163 | +6.08% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,007 | +5.00% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,191 | +4.09% | 3 | 67% | 414 |
| intraweek | 207,084 | +3.54% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,192 | +2.10% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,592 | -0.20% | 1 | 100% | 255 |
| snake_abs_conv | 199,403 | -0.30% | 1 | 100% | 255 |
| snake_viper_wild | 196,187 | -1.91% | 19 | 42% | 3,269 |
| snake_anaconda | 192,217 | -3.89% | 3 | 33% | 374 |
| snake_viper_tick | 191,690 | -4.16% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,507 | -13.25% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,810 (-4.59%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,883 | +2.90% |
| oracle | +3,390 | +1.59% |
| random_hold | +1,196 | +0.57% |
| unified | +980 | +0.43% |
| intramonth | +593 | +0.27% |
| benchmark_smallcap | +404 | +0.20% |
| benchmark | +46 | +0.02% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -598 | -0.29% |
| snake_anaconda | -1,419 | -0.73% |
| snake_viper_tick | -1,960 | -1.01% |
| snake_abs | -2,001 | -0.99% |
| snake_abs_conv | -2,001 | -0.99% |
| snake_viper_wild | -2,050 | -1.03% |
| snake_abs_exit_conv | -2,430 | -1.15% |
| snake_abs_exit | -2,806 | -1.32% |

Average per day so far: unified Rs +586, benchmark Rs +520, intramonth Rs +348, oracle Rs +347, random_hold Rs +253, snake_abs_exit Rs +222, snake_abs_exit_conv Rs +182, intraweek Rs +148, benchmark_smallcap Rs +95, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -9, snake_abs_conv Rs -13, snake_viper_wild Rs -95, snake_anaconda Rs -181, nifty_calls Rs -220, snake_viper_tick Rs -225, snake_nonews Rs -241, snake Rs -258, gold Rs -552

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.