# Paper trading report

Updated 2026-12-01 13:52 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,362 | +13.18% | 0 | - | 236 |
| benchmark | 225,926 | +12.96% | 0 | - | 237 |
| intramonth | 213,300 | +6.65% | 0 | - | 235 |
| oracle | 211,792 | +5.90% | 0 | - | 233 |
| random_hold | 211,506 | +5.75% | 15 | 73% | 1,219 |
| intraweek | 208,627 | +4.31% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,604 | +3.80% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,158 | +3.58% | 3 | 67% | 385 |
| benchmark_smallcap | 204,506 | +2.25% | 0 | - | 237 |
| nifty_calls | 200,686 | +0.34% | 3 | 33% | 231 |
| snake_abs | 200,616 | +0.31% | 1 | 100% | 255 |
| snake_abs_conv | 200,425 | +0.21% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,457 | -0.77% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,793 | -3.10% | 16 | 44% | 2,768 |
| snake_anaconda | 192,435 | -3.78% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,164 | -15.92% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,337 (-5.33%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,605 | +1.77% |
| snake_viper_wild | +2,826 | +1.45% |
| snake_viper_tick | +2,800 | +1.47% |
| snake_abs_exit_conv | +1,976 | +0.96% |
| snake_abs | +1,768 | +0.89% |
| snake_abs_conv | +1,762 | +0.89% |
| benchmark_smallcap | +1,368 | +0.67% |
| snake_anaconda | +1,025 | +0.54% |
| random_hold | +967 | +0.46% |
| intraweek | +883 | +0.42% |
| unified | +196 | +0.09% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -100 | -0.05% |
| gold | -230 | -0.14% |
| benchmark | -604 | -0.27% |
| oracle | -805 | -0.38% |
| nifty_calls | -6,830 | -3.29% |

Average per day so far: unified Rs +599, benchmark Rs +589, intramonth Rs +302, oracle Rs +268, random_hold Rs +262, intraweek Rs +196, snake_abs_exit Rs +185, snake_abs_exit_conv Rs +175, benchmark_smallcap Rs +113, nifty_calls Rs +16, snake_abs Rs +15, snake_abs_conv Rs +10, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -43, snake_viper_tick Rs -188, snake_anaconda Rs -194, snake_nonews Rs -264, snake Rs -282, gold Rs -724

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.