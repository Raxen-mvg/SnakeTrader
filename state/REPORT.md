# Paper trading report

Updated 2026-12-07 12:58 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,156 | +14.08% | 0 | - | 236 |
| benchmark | 224,969 | +12.48% | 0 | - | 237 |
| oracle | 216,803 | +8.40% | 0 | - | 233 |
| intramonth | 216,661 | +8.33% | 0 | - | 235 |
| random_hold | 212,443 | +6.22% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,836 | +4.92% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,035 | +4.02% | 3 | 67% | 414 |
| intraweek | 207,073 | +3.54% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,338 | +2.17% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,534 | -0.23% | 1 | 100% | 255 |
| snake_abs_conv | 199,342 | -0.33% | 1 | 100% | 255 |
| snake_viper_wild | 195,740 | -2.13% | 19 | 42% | 3,269 |
| snake_anaconda | 192,076 | -3.96% | 3 | 33% | 374 |
| snake_viper_tick | 191,256 | -4.37% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,540 | -13.23% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,900 (-4.55%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,916 | +2.92% |
| oracle | +3,548 | +1.66% |
| random_hold | +1,475 | +0.70% |
| unified | +989 | +0.43% |
| intramonth | +573 | +0.27% |
| benchmark_smallcap | +549 | +0.27% |
| benchmark | +46 | +0.02% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -609 | -0.29% |
| snake_anaconda | -1,561 | -0.81% |
| snake_abs | -2,059 | -1.02% |
| snake_abs_conv | -2,063 | -1.02% |
| snake_viper_tick | -2,394 | -1.24% |
| snake_viper_wild | -2,498 | -1.26% |
| snake_abs_exit_conv | -2,586 | -1.23% |
| snake_abs_exit | -2,977 | -1.40% |

Average per day so far: unified Rs +587, benchmark Rs +520, oracle Rs +350, intramonth Rs +347, random_hold Rs +259, snake_abs_exit Rs +219, snake_abs_exit_conv Rs +179, intraweek Rs +147, benchmark_smallcap Rs +99, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -10, snake_abs_conv Rs -15, snake_viper_wild Rs -107, snake_anaconda Rs -184, nifty_calls Rs -220, snake_viper_tick Rs -236, snake_nonews Rs -241, snake Rs -258, gold Rs -551

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.