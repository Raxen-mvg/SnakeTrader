# Paper trading report

Updated 2026-12-04 12:04 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,405 | +13.20% | 0 | - | 236 |
| benchmark | 224,510 | +12.26% | 0 | - | 237 |
| intramonth | 215,562 | +7.78% | 0 | - | 235 |
| oracle | 212,533 | +6.27% | 0 | - | 233 |
| snake_abs_exit | 212,313 | +6.16% | 2 | 50% | 345 |
| random_hold | 211,794 | +5.90% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,799 | +4.90% | 3 | 67% | 414 |
| intraweek | 207,985 | +3.99% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,735 | +1.37% | 0 | - | 237 |
| snake_abs | 200,402 | +0.20% | 1 | 100% | 255 |
| snake_abs_conv | 200,209 | +0.10% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,356 | -0.32% | 19 | 42% | 3,269 |
| snake_viper_tick | 194,710 | -2.65% | 18 | 39% | 3,056 |
| snake_anaconda | 192,662 | -3.67% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,904 | -15.55% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,202 (-5.40%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,997 | +1.92% |
| snake_abs_exit_conv | +2,363 | +1.14% |
| random_hold | +842 | +0.40% |
| snake_anaconda | +775 | +0.40% |
| benchmark | +551 | +0.25% |
| oracle | +543 | +0.26% |
| snake_abs_conv | +238 | +0.12% |
| snake_abs | +227 | +0.11% |
| intraweek | +182 | +0.09% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -437 | -0.19% |
| intramonth | -464 | -0.21% |
| gold | -1,480 | -0.87% |
| benchmark_smallcap | -1,569 | -0.77% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -2,819 | -1.43% |
| snake_viper_wild | -2,912 | -1.44% |

Average per day so far: unified Rs +562, benchmark Rs +521, intramonth Rs +331, snake_abs_exit Rs +280, oracle Rs +267, random_hold Rs +251, snake_abs_exit_conv Rs +223, intraweek Rs +170, benchmark_smallcap Rs +64, snake_abs Rs +9, snake_abs_conv Rs +5, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -17, snake_viper_tick Rs -147, snake_anaconda Rs -175, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -662

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.