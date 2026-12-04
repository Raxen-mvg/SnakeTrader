# Paper trading report

Updated 2026-12-04 14:49 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,949 | +13.47% | 0 | - | 236 |
| benchmark | 224,847 | +12.42% | 0 | - | 237 |
| intramonth | 215,794 | +7.90% | 0 | - | 235 |
| oracle | 212,993 | +6.50% | 0 | - | 233 |
| snake_abs_exit | 212,989 | +6.49% | 2 | 50% | 345 |
| random_hold | 211,148 | +5.57% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,220 | +5.11% | 3 | 67% | 414 |
| intraweek | 207,334 | +3.67% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,587 | +1.79% | 0 | - | 237 |
| snake_abs | 201,561 | +0.78% | 1 | 100% | 255 |
| snake_abs_conv | 201,372 | +0.69% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,508 | -1.25% | 19 | 42% | 3,269 |
| snake_anaconda | 193,561 | -3.22% | 3 | 33% | 374 |
| snake_viper_tick | 192,915 | -3.54% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,657 | -15.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,462 (-5.27%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,673 | +2.24% |
| snake_abs_exit_conv | +2,784 | +1.34% |
| snake_anaconda | +1,673 | +0.87% |
| snake_abs_conv | +1,401 | +0.70% |
| snake_abs | +1,386 | +0.69% |
| oracle | +1,003 | +0.47% |
| benchmark | +887 | +0.40% |
| random_hold | +196 | +0.09% |
| unified | +108 | +0.05% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -233 | -0.11% |
| intraweek | -469 | -0.23% |
| benchmark_smallcap | -717 | -0.35% |
| gold | -1,726 | -1.01% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,615 | -2.34% |
| snake_viper_wild | -4,759 | -2.35% |

Average per day so far: unified Rs +573, benchmark Rs +529, intramonth Rs +336, snake_abs_exit Rs +295, oracle Rs +276, random_hold Rs +237, snake_abs_exit_conv Rs +232, intraweek Rs +156, benchmark_smallcap Rs +83, snake_abs Rs +35, snake_abs_conv Rs +31, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -64, snake_anaconda Rs -153, snake_viper_tick Rs -197, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.