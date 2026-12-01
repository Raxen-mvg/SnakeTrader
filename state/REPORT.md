# Paper trading report

Updated 2026-12-01 13:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,397 | +13.20% | 0 | - | 236 |
| benchmark | 226,071 | +13.04% | 0 | - | 237 |
| intramonth | 213,386 | +6.69% | 0 | - | 235 |
| oracle | 212,017 | +6.01% | 0 | - | 233 |
| random_hold | 211,375 | +5.69% | 15 | 73% | 1,219 |
| intraweek | 208,846 | +4.42% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,240 | +3.62% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,871 | +3.44% | 3 | 67% | 385 |
| benchmark_smallcap | 204,573 | +2.29% | 0 | - | 237 |
| nifty_calls | 201,998 | +1.00% | 3 | 33% | 231 |
| snake_abs | 200,394 | +0.20% | 1 | 100% | 255 |
| snake_abs_conv | 200,202 | +0.10% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,442 | -0.78% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,779 | -3.11% | 16 | 44% | 2,768 |
| snake_anaconda | 192,229 | -3.89% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,246 | -15.88% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,492 (-5.25%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,241 | +1.59% |
| snake_viper_wild | +2,812 | +1.44% |
| snake_viper_tick | +2,786 | +1.46% |
| snake_abs_exit_conv | +1,689 | +0.82% |
| snake_abs | +1,547 | +0.78% |
| snake_abs_conv | +1,540 | +0.78% |
| benchmark_smallcap | +1,435 | +0.71% |
| intraweek | +1,103 | +0.53% |
| random_hold | +836 | +0.40% |
| snake_anaconda | +819 | +0.43% |
| unified | +231 | +0.10% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -14 | -0.01% |
| gold | -148 | -0.09% |
| benchmark | -459 | -0.20% |
| oracle | -579 | -0.27% |
| nifty_calls | -5,518 | -2.66% |

Average per day so far: unified Rs +600, benchmark Rs +593, intramonth Rs +304, oracle Rs +273, random_hold Rs +259, intraweek Rs +201, snake_abs_exit Rs +177, snake_abs_exit_conv Rs +168, benchmark_smallcap Rs +114, nifty_calls Rs +45, snake_abs Rs +9, snake_abs_conv Rs +5, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -43, snake_viper_tick Rs -189, snake_anaconda Rs -199, snake_nonews Rs -264, snake Rs -282, gold Rs -722

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.