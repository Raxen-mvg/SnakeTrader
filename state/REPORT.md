# Paper trading report

Updated 2026-12-01 14:01 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,353 | +13.18% | 0 | - | 236 |
| benchmark | 226,155 | +13.08% | 0 | - | 237 |
| intramonth | 213,331 | +6.67% | 0 | - | 235 |
| oracle | 212,240 | +6.12% | 0 | - | 233 |
| random_hold | 211,283 | +5.64% | 15 | 73% | 1,219 |
| intraweek | 208,531 | +4.27% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,665 | +3.83% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,075 | +3.54% | 3 | 67% | 385 |
| benchmark_smallcap | 204,495 | +2.25% | 0 | - | 237 |
| nifty_calls | 201,975 | +0.99% | 3 | 33% | 231 |
| snake_abs | 200,423 | +0.21% | 1 | 100% | 255 |
| snake_abs_conv | 200,229 | +0.11% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,881 | -0.06% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,169 | -2.42% | 16 | 44% | 2,768 |
| snake_anaconda | 192,504 | -3.75% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,197 | -15.90% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,483 (-5.26%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,251 | +2.17% |
| snake_viper_tick | +4,176 | +2.19% |
| snake_abs_exit | +3,666 | +1.80% |
| snake_abs_exit_conv | +1,892 | +0.92% |
| snake_abs | +1,576 | +0.79% |
| snake_abs_conv | +1,567 | +0.79% |
| benchmark_smallcap | +1,356 | +0.67% |
| snake_anaconda | +1,094 | +0.57% |
| intraweek | +788 | +0.38% |
| random_hold | +744 | +0.35% |
| unified | +187 | +0.08% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -69 | -0.03% |
| gold | -197 | -0.12% |
| oracle | -357 | -0.17% |
| benchmark | -375 | -0.17% |
| nifty_calls | -5,541 | -2.67% |

Average per day so far: unified Rs +599, benchmark Rs +594, intramonth Rs +303, oracle Rs +278, random_hold Rs +256, intraweek Rs +194, snake_abs_exit Rs +187, snake_abs_exit_conv Rs +173, benchmark_smallcap Rs +112, nifty_calls Rs +45, snake_abs Rs +10, snake_abs_conv Rs +6, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -3, snake_viper_tick Rs -146, snake_anaconda Rs -192, snake_nonews Rs -264, snake Rs -282, gold Rs -723

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.