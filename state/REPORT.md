# Paper trading report

Updated 2026-12-09 12:25 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,610 | +14.30% | 0 | - | 236 |
| benchmark | 226,545 | +13.27% | 0 | - | 237 |
| intramonth | 217,483 | +8.74% | 0 | - | 235 |
| oracle | 216,617 | +8.31% | 1 | 0% | 279 |
| random_hold | 213,245 | +6.62% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,547 | +5.77% | 2 | 50% | 345 |
| intraweek | 208,303 | +4.15% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,701 | +3.85% | 3 | 67% | 414 |
| benchmark_smallcap | 205,885 | +2.94% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,882 | -0.56% | 1 | 100% | 255 |
| snake_abs_conv | 198,692 | -0.65% | 1 | 100% | 255 |
| snake_viper_wild | 194,420 | -2.79% | 19 | 42% | 3,269 |
| snake_anaconda | 192,035 | -3.98% | 3 | 33% | 374 |
| snake_viper_tick | 189,879 | -5.06% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,570 | -13.71% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,432 (-4.28%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,167 | +0.56% |
| benchmark_smallcap | +998 | +0.49% |
| random_hold | +683 | +0.32% |
| snake_abs_exit | +518 | +0.24% |
| snake_abs_conv | +324 | +0.16% |
| snake_abs | +322 | +0.16% |
| snake_abs_exit_conv | +49 | +0.02% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -53 | -0.02% |
| benchmark | -176 | -0.08% |
| unified | -190 | -0.08% |
| snake_anaconda | -248 | -0.13% |
| oracle | -876 | -0.40% |
| gold | -1,118 | -0.64% |
| snake_viper_tick | -1,799 | -0.94% |
| snake_viper_wild | -1,840 | -0.94% |

Average per day so far: unified Rs +572, benchmark Rs +531, intramonth Rs +350, oracle Rs +332, random_hold Rs +265, snake_abs_exit Rs +246, intraweek Rs +166, snake_abs_exit_conv Rs +164, benchmark_smallcap Rs +128, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -23, snake_abs_conv Rs -28, snake_viper_wild Rs -133, snake_anaconda Rs -177, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -260, gold Rs -549

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.