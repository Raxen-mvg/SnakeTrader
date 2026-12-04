# Paper trading report

Updated 2026-12-04 14:10 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,891 | +13.45% | 0 | - | 236 |
| benchmark | 224,992 | +12.50% | 0 | - | 237 |
| intramonth | 215,457 | +7.73% | 0 | - | 235 |
| snake_abs_exit | 213,032 | +6.52% | 2 | 50% | 345 |
| oracle | 212,641 | +6.32% | 0 | - | 233 |
| random_hold | 211,360 | +5.68% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,368 | +5.18% | 3 | 67% | 414 |
| intraweek | 207,366 | +3.68% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,385 | +1.69% | 0 | - | 237 |
| snake_abs | 201,788 | +0.89% | 1 | 100% | 255 |
| snake_abs_conv | 201,599 | +0.80% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,533 | -1.73% | 19 | 42% | 3,269 |
| snake_anaconda | 194,294 | -2.85% | 3 | 33% | 374 |
| snake_viper_tick | 191,973 | -4.01% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,002 | -15.50% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,342 (-5.33%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,716 | +2.26% |
| snake_abs_exit_conv | +2,932 | +1.41% |
| snake_anaconda | +2,407 | +1.25% |
| snake_abs_conv | +1,628 | +0.81% |
| snake_abs | +1,613 | +0.81% |
| benchmark | +1,033 | +0.46% |
| oracle | +651 | +0.31% |
| random_hold | +408 | +0.19% |
| unified | +49 | +0.02% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -437 | -0.21% |
| intramonth | -570 | -0.26% |
| benchmark_smallcap | -919 | -0.45% |
| gold | -1,381 | -0.81% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,557 | -2.81% |
| snake_viper_wild | -5,735 | -2.83% |

Average per day so far: unified Rs +572, benchmark Rs +532, intramonth Rs +329, snake_abs_exit Rs +296, oracle Rs +269, random_hold Rs +242, snake_abs_exit_conv Rs +236, intraweek Rs +157, benchmark_smallcap Rs +79, snake_abs Rs +40, snake_abs_conv Rs +36, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -89, snake_anaconda Rs -136, snake_viper_tick Rs -223, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -660

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.