# Paper trading report

Updated 2026-12-01 14:16 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,449 | +13.22% | 0 | - | 236 |
| benchmark | 226,285 | +13.14% | 0 | - | 237 |
| intramonth | 213,440 | +6.72% | 0 | - | 235 |
| oracle | 212,240 | +6.12% | 0 | - | 233 |
| random_hold | 211,337 | +5.67% | 15 | 73% | 1,219 |
| intraweek | 208,318 | +4.16% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,346 | +3.67% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,806 | +3.40% | 3 | 67% | 385 |
| benchmark_smallcap | 204,483 | +2.24% | 0 | - | 237 |
| nifty_calls | 202,558 | +1.28% | 3 | 33% | 231 |
| snake_abs | 200,635 | +0.32% | 1 | 100% | 255 |
| snake_abs_conv | 200,433 | +0.22% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,704 | -0.15% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,995 | -2.50% | 16 | 44% | 2,768 |
| snake_anaconda | 192,265 | -3.87% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,460 | -15.77% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,548 (-5.23%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,074 | +2.08% |
| snake_viper_tick | +4,002 | +2.10% |
| snake_abs_exit | +3,347 | +1.64% |
| snake_abs | +1,788 | +0.90% |
| snake_abs_conv | +1,770 | +0.89% |
| snake_abs_exit_conv | +1,623 | +0.79% |
| benchmark_smallcap | +1,345 | +0.66% |
| snake_anaconda | +855 | +0.45% |
| random_hold | +798 | +0.38% |
| intraweek | +574 | +0.28% |
| unified | +283 | +0.12% |
| gold | +66 | +0.04% |
| intramonth | +40 | +0.02% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -245 | -0.11% |
| oracle | -357 | -0.17% |
| nifty_calls | -4,958 | -2.39% |

Average per day so far: unified Rs +601, benchmark Rs +597, intramonth Rs +305, oracle Rs +278, random_hold Rs +258, intraweek Rs +189, snake_abs_exit Rs +179, snake_abs_exit_conv Rs +166, benchmark_smallcap Rs +112, nifty_calls Rs +58, snake_abs Rs +15, snake_abs_conv Rs +11, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -8, snake_viper_tick Rs -152, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.