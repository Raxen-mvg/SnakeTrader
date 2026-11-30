# Paper trading report

Updated 2026-11-30 13:55 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,339 | +13.17% | 0 | - | 237 |
| unified | 225,982 | +12.99% | 0 | - | 236 |
| intramonth | 213,219 | +6.61% | 0 | - | 235 |
| oracle | 212,790 | +6.39% | 0 | - | 233 |
| random_hold | 210,677 | +5.34% | 14 | 71% | 1,093 |
| intraweek | 207,415 | +3.71% | 45 | 51% | 4,937 |
| nifty_calls | 206,669 | +3.33% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,748 | +2.87% | 2 | 50% | 345 |
| snake_abs_exit | 204,659 | +2.33% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,475 | -0.26% | 1 | 100% | 255 |
| snake_abs_conv | 199,287 | -0.36% | 1 | 100% | 255 |
| snake_viper_wild | 195,697 | -2.15% | 17 | 47% | 2,973 |
| snake_anaconda | 191,947 | -4.03% | 3 | 33% | 374 |
| snake_viper_tick | 191,057 | -4.47% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,822 | -15.59% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,733 (-5.13%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,833 | +2.40% |
| benchmark | +2,899 | +1.30% |
| snake_viper_wild | +2,842 | +1.47% |
| unified | +2,516 | +1.13% |
| intramonth | +2,058 | +0.97% |
| benchmark_smallcap | +1,850 | +0.92% |
| snake_viper_tick | +1,480 | +0.78% |
| oracle | +1,190 | +0.56% |
| snake_abs_exit | +365 | +0.18% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -227 | -0.11% |
| snake_abs | -229 | -0.12% |
| intraweek | -480 | -0.23% |
| random_hold | -689 | -0.33% |
| snake_abs_exit_conv | -787 | -0.38% |
| snake_anaconda | -1,077 | -0.56% |
| gold | -1,808 | -1.06% |

Average per day so far: benchmark Rs +613, unified Rs +604, intramonth Rs +307, oracle Rs +297, random_hold Rs +248, intraweek Rs +172, nifty_calls Rs +155, snake_abs_exit_conv Rs +144, snake_abs_exit Rs +116, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -13, snake_abs_conv Rs -18, snake_viper_wild Rs -123, snake_anaconda Rs -212, snake_nonews Rs -270, snake_viper_tick Rs -279, snake Rs -289, gold Rs -725

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.