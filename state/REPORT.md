# Paper trading report

Updated 2026-12-09 13:19 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,606 | +14.30% | 0 | - | 236 |
| benchmark | 226,201 | +13.10% | 0 | - | 237 |
| intramonth | 217,416 | +8.71% | 0 | - | 235 |
| oracle | 215,899 | +7.95% | 1 | 0% | 279 |
| random_hold | 212,939 | +6.47% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,787 | +5.39% | 2 | 50% | 345 |
| intraweek | 208,131 | +4.07% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,417 | +3.71% | 3 | 67% | 414 |
| benchmark_smallcap | 205,750 | +2.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,244 | -0.88% | 1 | 100% | 255 |
| snake_abs_conv | 198,059 | -0.97% | 1 | 100% | 255 |
| snake_viper_wild | 195,513 | -2.24% | 19 | 42% | 3,269 |
| snake_anaconda | 191,233 | -4.38% | 3 | 33% | 374 |
| snake_viper_tick | 190,961 | -4.52% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,047 | -13.48% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,220 (-4.39%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +994 | +0.48% |
| benchmark_smallcap | +863 | +0.42% |
| random_hold | +377 | +0.18% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -120 | -0.06% |
| unified | -194 | -0.09% |
| snake_abs_exit_conv | -235 | -0.11% |
| snake_abs_exit | -243 | -0.12% |
| snake_abs_conv | -310 | -0.16% |
| snake_abs | -316 | -0.16% |
| benchmark | -520 | -0.23% |
| gold | -641 | -0.37% |
| snake_viper_tick | -717 | -0.37% |
| snake_viper_wild | -747 | -0.38% |
| snake_anaconda | -1,050 | -0.55% |
| oracle | -1,594 | -0.73% |

Average per day so far: unified Rs +572, benchmark Rs +524, intramonth Rs +348, oracle Rs +318, random_hold Rs +259, snake_abs_exit Rs +230, intraweek Rs +163, snake_abs_exit_conv Rs +158, benchmark_smallcap Rs +125, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -37, snake_abs_conv Rs -41, snake_viper_wild Rs -107, snake_anaconda Rs -195, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -232, snake Rs -248, gold Rs -539

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.