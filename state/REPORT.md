# Paper trading report

Updated 2026-12-04 13:10 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,013 | +13.51% | 0 | - | 236 |
| benchmark | 224,587 | +12.29% | 0 | - | 237 |
| intramonth | 215,656 | +7.83% | 0 | - | 235 |
| snake_abs_exit | 213,999 | +7.00% | 2 | 50% | 345 |
| oracle | 212,811 | +6.41% | 0 | - | 233 |
| random_hold | 211,630 | +5.82% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 211,513 | +5.76% | 3 | 67% | 414 |
| intraweek | 207,849 | +3.92% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,959 | +1.48% | 0 | - | 237 |
| snake_abs | 202,363 | +1.18% | 1 | 100% | 255 |
| snake_abs_conv | 202,183 | +1.09% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,003 | -1.00% | 19 | 42% | 3,269 |
| snake_anaconda | 194,645 | -2.68% | 3 | 33% | 374 |
| snake_viper_tick | 193,401 | -3.30% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,756 | -15.62% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,465 (-5.27%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +5,683 | +2.73% |
| snake_abs_exit_conv | +4,077 | +1.97% |
| snake_anaconda | +2,758 | +1.44% |
| snake_abs_conv | +2,212 | +1.11% |
| snake_abs | +2,188 | +1.09% |
| oracle | +821 | +0.39% |
| random_hold | +679 | +0.32% |
| benchmark | +627 | +0.28% |
| unified | +172 | +0.08% |
| intraweek | +46 | +0.02% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -371 | -0.17% |
| benchmark_smallcap | -1,345 | -0.66% |
| gold | -1,628 | -0.95% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,129 | -2.09% |
| snake_viper_wild | -4,265 | -2.11% |

Average per day so far: unified Rs +575, benchmark Rs +523, intramonth Rs +333, snake_abs_exit Rs +318, oracle Rs +273, snake_abs_exit_conv Rs +262, random_hold Rs +247, intraweek Rs +167, benchmark_smallcap Rs +69, snake_abs Rs +53, snake_abs_conv Rs +50, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -51, snake_anaconda Rs -128, snake_viper_tick Rs -183, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -665

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.