# Paper trading report

Updated 2026-12-01 13:49 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,363 | +13.18% | 0 | - | 236 |
| benchmark | 225,964 | +12.98% | 0 | - | 237 |
| intramonth | 213,343 | +6.67% | 0 | - | 235 |
| oracle | 211,809 | +5.90% | 0 | - | 233 |
| random_hold | 211,631 | +5.82% | 15 | 73% | 1,219 |
| intraweek | 208,687 | +4.34% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,556 | +3.78% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,126 | +3.56% | 3 | 67% | 385 |
| benchmark_smallcap | 204,551 | +2.27% | 0 | - | 237 |
| nifty_calls | 201,434 | +0.72% | 3 | 33% | 231 |
| snake_abs | 200,600 | +0.30% | 1 | 100% | 255 |
| snake_abs_conv | 200,409 | +0.20% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,457 | -0.77% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,793 | -3.10% | 16 | 44% | 2,768 |
| snake_anaconda | 192,421 | -3.79% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,016 | -15.99% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,431 (-5.28%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,557 | +1.74% |
| snake_viper_wild | +2,826 | +1.45% |
| snake_viper_tick | +2,800 | +1.47% |
| snake_abs_exit_conv | +1,944 | +0.95% |
| snake_abs | +1,753 | +0.88% |
| snake_abs_conv | +1,747 | +0.88% |
| benchmark_smallcap | +1,412 | +0.69% |
| random_hold | +1,091 | +0.52% |
| snake_anaconda | +1,011 | +0.53% |
| intraweek | +943 | +0.45% |
| unified | +197 | +0.09% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -57 | -0.03% |
| gold | -378 | -0.23% |
| benchmark | -566 | -0.25% |
| oracle | -788 | -0.37% |
| nifty_calls | -6,082 | -2.93% |

Average per day so far: unified Rs +599, benchmark Rs +590, intramonth Rs +303, oracle Rs +268, random_hold Rs +264, intraweek Rs +197, snake_abs_exit Rs +184, snake_abs_exit_conv Rs +174, benchmark_smallcap Rs +114, nifty_calls Rs +33, snake_abs Rs +14, snake_abs_conv Rs +10, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -43, snake_viper_tick Rs -188, snake_anaconda Rs -194, snake_nonews Rs -264, snake Rs -282, gold Rs -727

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.