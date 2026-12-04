# Paper trading report

Updated 2026-12-04 12:58 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,211 | +13.61% | 0 | - | 236 |
| benchmark | 224,510 | +12.26% | 0 | - | 237 |
| intramonth | 215,946 | +7.97% | 0 | - | 235 |
| snake_abs_exit | 212,960 | +6.48% | 2 | 50% | 345 |
| oracle | 212,604 | +6.30% | 0 | - | 233 |
| random_hold | 211,964 | +5.98% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,143 | +5.07% | 3 | 67% | 414 |
| intraweek | 208,220 | +4.11% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,757 | +1.38% | 0 | - | 237 |
| snake_abs | 201,316 | +0.66% | 1 | 100% | 255 |
| snake_abs_conv | 201,132 | +0.57% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,990 | -1.50% | 19 | 42% | 3,269 |
| snake_anaconda | 193,578 | -3.21% | 3 | 33% | 374 |
| snake_viper_tick | 192,405 | -3.80% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,756 | -15.62% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,489 (-5.26%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,644 | +2.23% |
| snake_abs_exit_conv | +2,707 | +1.30% |
| snake_anaconda | +1,691 | +0.88% |
| snake_abs_conv | +1,161 | +0.58% |
| snake_abs | +1,141 | +0.57% |
| random_hold | +1,012 | +0.48% |
| oracle | +614 | +0.29% |
| benchmark | +551 | +0.25% |
| intraweek | +418 | +0.20% |
| unified | +370 | +0.16% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -81 | -0.04% |
| benchmark_smallcap | -1,547 | -0.76% |
| gold | -1,628 | -0.95% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,125 | -2.59% |
| snake_viper_wild | -5,277 | -2.61% |

Average per day so far: unified Rs +579, benchmark Rs +521, intramonth Rs +339, snake_abs_exit Rs +295, oracle Rs +268, random_hold Rs +255, snake_abs_exit_conv Rs +231, intraweek Rs +175, benchmark_smallcap Rs +64, snake_abs Rs +29, snake_abs_conv Rs +26, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -77, snake_anaconda Rs -153, snake_viper_tick Rs -211, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -665

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.