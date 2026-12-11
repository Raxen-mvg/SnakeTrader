# Paper trading report

Updated 2026-12-11 14:13 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,629 | +13.31% | 0 | - | 237 |
| unified | 222,206 | +11.10% | 0 | - | 236 |
| oracle | 216,121 | +8.06% | 1 | 0% | 279 |
| random_hold | 212,929 | +6.46% | 16 | 69% | 1,247 |
| intramonth | 212,841 | +6.42% | 0 | - | 235 |
| snake_abs_exit | 211,126 | +5.56% | 2 | 50% | 345 |
| intraweek | 207,946 | +3.97% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,256 | +3.63% | 3 | 67% | 414 |
| benchmark_smallcap | 204,237 | +2.12% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,572 | -0.21% | 1 | 100% | 255 |
| snake_abs_conv | 199,394 | -0.30% | 1 | 100% | 255 |
| snake_anaconda | 193,019 | -3.49% | 3 | 33% | 374 |
| snake_viper_wild | 189,764 | -5.12% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,370 | -7.32% | 18 | 39% | 3,056 |
| gold | 170,679 | -14.66% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,774 (-5.61%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,622 | +0.72% |
| intraweek | +1,213 | +0.59% |
| snake_viper_wild | +722 | +0.38% |
| snake_viper_tick | +672 | +0.36% |
| random_hold | +377 | +0.18% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -191 | -0.09% |
| benchmark_smallcap | -392 | -0.19% |
| snake_anaconda | -716 | -0.37% |
| snake_abs | -868 | -0.43% |
| snake_abs_exit_conv | -868 | -0.42% |
| oracle | -876 | -0.40% |
| snake_abs_conv | -887 | -0.44% |
| gold | -2,696 | -1.55% |
| intramonth | -3,673 | -1.70% |
| unified | -3,741 | -1.66% |

Average per day so far: benchmark Rs +512, unified Rs +427, oracle Rs +310, random_hold Rs +249, intramonth Rs +247, snake_abs_exit Rs +227, intraweek Rs +153, snake_abs_exit_conv Rs +148, benchmark_smallcap Rs +88, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -9, snake_abs_conv Rs -12, snake_anaconda Rs -149, nifty_calls Rs -203, snake_nonews Rs -222, snake_viper_wild Rs -233, snake Rs -238, snake_viper_tick Rs -357, gold Rs -564

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.