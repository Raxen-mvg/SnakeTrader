# Paper trading report

Updated 2026-12-01 13:10 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,309 | +13.15% | 0 | - | 236 |
| benchmark | 226,254 | +13.13% | 0 | - | 237 |
| intramonth | 213,299 | +6.65% | 0 | - | 235 |
| oracle | 212,504 | +6.25% | 0 | - | 233 |
| random_hold | 211,334 | +5.67% | 15 | 73% | 1,219 |
| intraweek | 208,865 | +4.43% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,995 | +4.00% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,560 | +3.78% | 3 | 67% | 385 |
| benchmark_smallcap | 204,618 | +2.31% | 0 | - | 237 |
| nifty_calls | 202,485 | +1.24% | 3 | 33% | 231 |
| snake_abs | 201,034 | +0.52% | 1 | 100% | 255 |
| snake_abs_conv | 200,846 | +0.42% | 1 | 100% | 255 |
| snake_viper_wild | 200,091 | +0.04% | 17 | 47% | 2,973 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 195,377 | -2.31% | 16 | 44% | 2,768 |
| snake_anaconda | 193,086 | -3.46% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,164 | -15.92% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,611 (-5.19%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,461 | +2.28% |
| snake_viper_tick | +4,384 | +2.30% |
| snake_abs_exit | +3,996 | +1.96% |
| snake_abs_exit_conv | +2,378 | +1.16% |
| snake_abs | +2,187 | +1.10% |
| snake_abs_conv | +2,183 | +1.10% |
| snake_anaconda | +1,676 | +0.88% |
| benchmark_smallcap | +1,480 | +0.73% |
| intraweek | +1,122 | +0.54% |
| random_hold | +794 | +0.38% |
| unified | +143 | +0.06% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| oracle | -93 | -0.04% |
| intramonth | -100 | -0.05% |
| gold | -230 | -0.14% |
| benchmark | -275 | -0.12% |
| nifty_calls | -5,031 | -2.42% |

Average per day so far: unified Rs +598, benchmark Rs +597, intramonth Rs +302, oracle Rs +284, random_hold Rs +258, intraweek Rs +201, snake_abs_exit Rs +195, snake_abs_exit_conv Rs +184, benchmark_smallcap Rs +115, nifty_calls Rs +56, snake_abs Rs +25, snake_abs_conv Rs +21, snake_viper_wild Rs +3, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_tick Rs -140, snake_anaconda Rs -177, snake_nonews Rs -264, snake Rs -282, gold Rs -724

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.