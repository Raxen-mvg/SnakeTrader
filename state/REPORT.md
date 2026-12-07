# Paper trading report

Updated 2026-12-07 12:43 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,161 | +14.08% | 0 | - | 236 |
| benchmark | 224,900 | +12.45% | 0 | - | 237 |
| oracle | 216,742 | +8.37% | 0 | - | 233 |
| intramonth | 216,706 | +8.35% | 0 | - | 235 |
| random_hold | 212,419 | +6.21% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,170 | +5.08% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,506 | +4.25% | 3 | 67% | 414 |
| intraweek | 207,202 | +3.60% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,360 | +2.18% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,667 | -0.17% | 1 | 100% | 255 |
| snake_abs_conv | 199,479 | -0.26% | 1 | 100% | 255 |
| snake_viper_wild | 196,962 | -1.52% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,446 | -3.78% | 18 | 39% | 3,056 |
| snake_anaconda | 192,306 | -3.85% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,622 | -13.19% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,896 (-4.55%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,998 | +2.96% |
| oracle | +3,487 | +1.64% |
| random_hold | +1,452 | +0.69% |
| unified | +994 | +0.44% |
| intramonth | +618 | +0.29% |
| benchmark_smallcap | +572 | +0.28% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -23 | -0.01% |
| intraweek | -480 | -0.23% |
| snake_viper_tick | -1,203 | -0.62% |
| snake_viper_wild | -1,276 | -0.64% |
| snake_anaconda | -1,330 | -0.69% |
| snake_abs | -1,925 | -0.95% |
| snake_abs_conv | -1,925 | -0.96% |
| snake_abs_exit_conv | -2,115 | -1.00% |
| snake_abs_exit | -2,643 | -1.24% |

Average per day so far: unified Rs +587, benchmark Rs +519, oracle Rs +349, intramonth Rs +348, random_hold Rs +259, snake_abs_exit Rs +226, snake_abs_exit_conv Rs +189, intraweek Rs +150, benchmark_smallcap Rs +99, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -7, snake_abs_conv Rs -12, snake_viper_wild Rs -76, snake_anaconda Rs -179, snake_viper_tick Rs -204, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -550

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.