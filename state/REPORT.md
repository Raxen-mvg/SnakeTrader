# Paper trading report

Updated 2026-12-01 11:11 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,171 | +13.09% | 0 | - | 236 |
| benchmark | 225,956 | +12.98% | 0 | - | 237 |
| intramonth | 213,074 | +6.54% | 0 | - | 235 |
| oracle | 212,850 | +6.42% | 0 | - | 233 |
| random_hold | 211,016 | +5.51% | 15 | 73% | 1,219 |
| intraweek | 208,044 | +4.02% | 45 | 51% | 4,937 |
| snake_abs_exit | 206,772 | +3.39% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,702 | +3.35% | 3 | 67% | 385 |
| benchmark_smallcap | 204,640 | +2.32% | 0 | - | 237 |
| nifty_calls | 202,024 | +1.01% | 3 | 33% | 231 |
| snake_abs | 200,440 | +0.22% | 1 | 100% | 255 |
| snake_abs_conv | 200,246 | +0.12% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,920 | -0.04% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,206 | -2.40% | 16 | 44% | 2,768 |
| snake_anaconda | 192,453 | -3.77% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,013 | -16.49% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,445 (-5.28%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,290 | +2.19% |
| snake_viper_tick | +4,214 | +2.21% |
| snake_abs_exit | +2,773 | +1.36% |
| snake_abs | +1,593 | +0.80% |
| snake_abs_conv | +1,583 | +0.80% |
| snake_abs_exit_conv | +1,520 | +0.74% |
| benchmark_smallcap | +1,502 | +0.74% |
| snake_anaconda | +1,043 | +0.55% |
| random_hold | +476 | +0.23% |
| intraweek | +301 | +0.14% |
| oracle | +254 | +0.12% |
| unified | +5 | +0.00% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -326 | -0.15% |
| benchmark | -574 | -0.25% |
| gold | -1,381 | -0.82% |
| nifty_calls | -5,492 | -2.65% |

Average per day so far: unified Rs +595, benchmark Rs +590, intramonth Rs +297, oracle Rs +292, random_hold Rs +250, intraweek Rs +183, snake_abs_exit Rs +165, snake_abs_exit_conv Rs +163, benchmark_smallcap Rs +116, nifty_calls Rs +46, snake_abs Rs +10, snake_abs_conv Rs +6, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -2, snake_viper_tick Rs -145, snake_anaconda Rs -194, snake_nonews Rs -264, snake Rs -282, gold Rs -750

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.