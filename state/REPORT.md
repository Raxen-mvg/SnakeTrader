# Paper trading report

Updated 2026-12-01 10:35 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,244 | +13.12% | 0 | - | 236 |
| benchmark | 226,201 | +13.10% | 0 | - | 237 |
| intramonth | 213,540 | +6.77% | 0 | - | 235 |
| oracle | 212,699 | +6.35% | 0 | - | 233 |
| random_hold | 211,168 | +5.58% | 15 | 73% | 1,219 |
| intraweek | 208,296 | +4.15% | 45 | 51% | 4,937 |
| snake_abs_exit | 206,354 | +3.18% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,275 | +3.14% | 3 | 67% | 385 |
| benchmark_smallcap | 204,753 | +2.38% | 0 | - | 237 |
| nifty_calls | 202,864 | +1.43% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,878 | -0.06% | 1 | 100% | 255 |
| snake_abs_conv | 199,689 | -0.16% | 1 | 100% | 255 |
| snake_viper_wild | 198,447 | -0.78% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,781 | -3.11% | 16 | 44% | 2,768 |
| snake_anaconda | 191,805 | -4.10% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,260 | -16.37% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,603 (-5.20%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,817 | +1.44% |
| snake_viper_tick | +2,788 | +1.46% |
| snake_abs_exit | +2,355 | +1.15% |
| benchmark_smallcap | +1,614 | +0.80% |
| snake_abs_exit_conv | +1,092 | +0.53% |
| snake_abs | +1,030 | +0.52% |
| snake_abs_conv | +1,026 | +0.52% |
| random_hold | +629 | +0.30% |
| intraweek | +552 | +0.27% |
| snake_anaconda | +395 | +0.21% |
| intramonth | +140 | +0.07% |
| oracle | +102 | +0.05% |
| unified | +78 | +0.04% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -329 | -0.14% |
| gold | -1,134 | -0.67% |
| nifty_calls | -4,652 | -2.24% |

Average per day so far: unified Rs +596, benchmark Rs +595, intramonth Rs +308, oracle Rs +289, random_hold Rs +254, intraweek Rs +189, snake_abs_exit Rs +155, snake_abs_exit_conv Rs +153, benchmark_smallcap Rs +119, nifty_calls Rs +65, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -3, snake_abs_conv Rs -8, snake_viper_wild Rs -43, snake_viper_tick Rs -188, snake_anaconda Rs -210, snake_nonews Rs -264, snake Rs -282, gold Rs -744

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.