# Paper trading report

Updated 2026-12-04 11:52 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,159 | +13.08% | 0 | - | 236 |
| benchmark | 224,587 | +12.29% | 0 | - | 237 |
| intramonth | 215,177 | +7.59% | 0 | - | 235 |
| snake_abs_exit | 212,562 | +6.28% | 2 | 50% | 345 |
| oracle | 212,328 | +6.16% | 0 | - | 233 |
| random_hold | 211,634 | +5.82% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,741 | +4.87% | 3 | 67% | 414 |
| intraweek | 207,769 | +3.88% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,746 | +1.37% | 0 | - | 237 |
| snake_abs | 200,452 | +0.23% | 1 | 100% | 255 |
| snake_abs_conv | 200,265 | +0.13% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,719 | -0.64% | 19 | 42% | 3,269 |
| snake_viper_tick | 194,078 | -2.96% | 18 | 39% | 3,056 |
| snake_anaconda | 192,709 | -3.65% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,854 | -15.57% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,035 (-5.48%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,246 | +2.04% |
| snake_abs_exit_conv | +2,305 | +1.11% |
| snake_anaconda | +822 | +0.43% |
| random_hold | +683 | +0.32% |
| benchmark | +627 | +0.28% |
| oracle | +338 | +0.16% |
| snake_abs_conv | +294 | +0.15% |
| snake_abs | +277 | +0.14% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intraweek | -34 | -0.02% |
| unified | -683 | -0.30% |
| intramonth | -850 | -0.39% |
| gold | -1,529 | -0.90% |
| benchmark_smallcap | -1,558 | -0.76% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,452 | -1.75% |
| snake_viper_wild | -3,548 | -1.75% |

Average per day so far: unified Rs +557, benchmark Rs +523, intramonth Rs +323, snake_abs_exit Rs +285, oracle Rs +262, random_hold Rs +248, snake_abs_exit_conv Rs +221, intraweek Rs +165, benchmark_smallcap Rs +64, snake_abs Rs +10, snake_abs_conv Rs +6, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -33, snake_viper_tick Rs -165, snake_anaconda Rs -174, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -663

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.