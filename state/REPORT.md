# Paper trading report

Updated 2026-12-09 13:58 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,339 | +14.17% | 0 | - | 236 |
| benchmark | 225,849 | +12.93% | 0 | - | 237 |
| intramonth | 217,138 | +8.57% | 0 | - | 235 |
| oracle | 215,883 | +7.94% | 1 | 0% | 279 |
| random_hold | 212,882 | +6.44% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,407 | +4.70% | 2 | 50% | 345 |
| intraweek | 208,201 | +4.10% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,001 | +3.00% | 3 | 67% | 414 |
| benchmark_smallcap | 205,604 | +2.80% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,030 | -1.49% | 1 | 100% | 255 |
| snake_abs_conv | 196,837 | -1.58% | 1 | 100% | 255 |
| snake_viper_wild | 195,305 | -2.35% | 19 | 42% | 3,269 |
| snake_viper_tick | 190,758 | -4.62% | 18 | 39% | 3,056 |
| snake_anaconda | 189,961 | -5.02% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,767 | -13.62% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,043 (-4.48%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,064 | +0.51% |
| benchmark_smallcap | +717 | +0.35% |
| random_hold | +320 | +0.15% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -398 | -0.18% |
| unified | -461 | -0.20% |
| benchmark | -872 | -0.39% |
| snake_viper_tick | -920 | -0.48% |
| gold | -921 | -0.53% |
| snake_viper_wild | -955 | -0.49% |
| snake_abs | -1,530 | -0.77% |
| snake_abs_conv | -1,532 | -0.77% |
| oracle | -1,611 | -0.74% |
| snake_abs_exit | -1,623 | -0.77% |
| snake_abs_exit_conv | -1,650 | -0.80% |
| snake_anaconda | -2,322 | -1.21% |

Average per day so far: unified Rs +567, benchmark Rs +517, intramonth Rs +343, oracle Rs +318, random_hold Rs +258, snake_abs_exit Rs +200, intraweek Rs +164, snake_abs_exit_conv Rs +128, benchmark_smallcap Rs +122, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -62, snake_abs_conv Rs -67, snake_viper_wild Rs -112, nifty_calls Rs -211, snake_anaconda Rs -223, snake_nonews Rs -231, snake_viper_tick Rs -237, snake Rs -248, gold Rs -545

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.