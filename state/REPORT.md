# Paper trading report

Updated 2026-11-30 14:58 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,400 | +13.20% | 0 | - | 237 |
| unified | 226,248 | +13.12% | 0 | - | 236 |
| intramonth | 213,406 | +6.70% | 0 | - | 235 |
| oracle | 212,472 | +6.24% | 0 | - | 233 |
| random_hold | 210,437 | +5.22% | 14 | 71% | 1,093 |
| nifty_calls | 206,538 | +3.27% | 3 | 33% | 231 |
| intraweek | 206,267 | +3.13% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,272 | +2.64% | 2 | 50% | 345 |
| snake_abs_exit | 204,204 | +2.10% | 2 | 50% | 345 |
| benchmark_smallcap | 203,564 | +1.78% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,810 | -0.59% | 1 | 100% | 255 |
| snake_abs_conv | 198,630 | -0.69% | 1 | 100% | 255 |
| snake_viper_wild | 195,276 | -2.36% | 17 | 47% | 2,973 |
| snake_anaconda | 191,484 | -4.26% | 3 | 33% | 374 |
| snake_viper_tick | 190,649 | -4.68% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,608 | -15.70% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,592 (-5.20%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,702 | +2.33% |
| benchmark | +2,961 | +1.32% |
| unified | +2,782 | +1.25% |
| snake_viper_wild | +2,421 | +1.25% |
| intramonth | +2,244 | +1.06% |
| benchmark_smallcap | +2,119 | +1.05% |
| snake_viper_tick | +1,071 | +0.56% |
| oracle | +872 | +0.41% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -90 | -0.04% |
| snake_abs_conv | -883 | -0.44% |
| snake_abs | -894 | -0.45% |
| random_hold | -929 | -0.44% |
| snake_abs_exit_conv | -1,263 | -0.61% |
| snake_anaconda | -1,541 | -0.80% |
| intraweek | -1,628 | -0.78% |
| gold | -2,022 | -1.19% |

Average per day so far: benchmark Rs +614, unified Rs +610, intramonth Rs +312, oracle Rs +290, random_hold Rs +243, nifty_calls Rs +152, intraweek Rs +146, snake_abs_exit_conv Rs +132, snake_abs_exit Rs +105, benchmark_smallcap Rs +91, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -29, snake_abs_conv Rs -34, snake_viper_wild Rs -135, snake_anaconda Rs -224, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -292, gold Rs -730

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.