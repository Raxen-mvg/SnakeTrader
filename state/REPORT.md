# Paper trading report

Updated 2026-12-07 13:07 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,262 | +14.13% | 0 | - | 236 |
| benchmark | 224,885 | +12.44% | 0 | - | 237 |
| oracle | 216,962 | +8.48% | 0 | - | 233 |
| intramonth | 216,697 | +8.35% | 0 | - | 235 |
| random_hold | 212,385 | +6.19% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,118 | +5.06% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,075 | +4.04% | 3 | 67% | 414 |
| intraweek | 206,989 | +3.49% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,304 | +2.15% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,839 | -0.08% | 1 | 100% | 255 |
| snake_abs_conv | 199,648 | -0.18% | 1 | 100% | 255 |
| snake_viper_wild | 194,756 | -2.62% | 19 | 42% | 3,269 |
| snake_anaconda | 192,372 | -3.81% | 3 | 33% | 374 |
| snake_viper_tick | 190,292 | -4.85% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,688 | -13.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,949 (-4.53%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,064 | +3.00% |
| oracle | +3,707 | +1.74% |
| random_hold | +1,418 | +0.67% |
| unified | +1,095 | +0.48% |
| intramonth | +610 | +0.28% |
| benchmark_smallcap | +516 | +0.25% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -38 | -0.02% |
| intraweek | -693 | -0.33% |
| snake_anaconda | -1,264 | -0.65% |
| snake_abs | -1,753 | -0.87% |
| snake_abs_conv | -1,757 | -0.87% |
| snake_abs_exit_conv | -2,546 | -1.21% |
| snake_abs_exit | -2,695 | -1.27% |
| snake_viper_tick | -3,357 | -1.73% |
| snake_viper_wild | -3,481 | -1.76% |

Average per day so far: unified Rs +589, benchmark Rs +518, oracle Rs +353, intramonth Rs +348, random_hold Rs +258, snake_abs_exit Rs +225, snake_abs_exit_conv Rs +179, intraweek Rs +146, benchmark_smallcap Rs +98, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -4, snake_abs_conv Rs -8, snake_viper_wild Rs -131, snake_anaconda Rs -177, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, snake_viper_tick Rs -262, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.