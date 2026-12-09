# Paper trading report

Updated 2026-12-09 12:04 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,545 | +14.27% | 0 | - | 236 |
| benchmark | 226,583 | +13.29% | 0 | - | 237 |
| intramonth | 217,401 | +8.70% | 0 | - | 235 |
| oracle | 216,419 | +8.21% | 1 | 0% | 279 |
| random_hold | 212,613 | +6.31% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,148 | +5.57% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,727 | +3.86% | 3 | 67% | 414 |
| intraweek | 207,401 | +3.70% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,817 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,686 | -0.66% | 1 | 100% | 255 |
| snake_abs_conv | 198,494 | -0.75% | 1 | 100% | 255 |
| snake_viper_wild | 195,238 | -2.38% | 19 | 42% | 3,269 |
| snake_anaconda | 191,706 | -4.15% | 3 | 33% | 374 |
| snake_viper_tick | 190,687 | -4.66% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,570 | -13.71% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,264 (-4.37%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +930 | +0.45% |
| intraweek | +264 | +0.13% |
| snake_abs | +126 | +0.06% |
| snake_abs_conv | +125 | +0.06% |
| snake_abs_exit | +118 | +0.06% |
| snake_abs_exit_conv | +76 | +0.04% |
| random_hold | +51 | +0.02% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -135 | -0.06% |
| benchmark | -138 | -0.06% |
| unified | -255 | -0.11% |
| snake_anaconda | -577 | -0.30% |
| snake_viper_tick | -991 | -0.52% |
| snake_viper_wild | -1,022 | -0.52% |
| oracle | -1,074 | -0.49% |
| gold | -1,118 | -0.64% |

Average per day so far: unified Rs +571, benchmark Rs +532, intramonth Rs +348, oracle Rs +328, random_hold Rs +252, snake_abs_exit Rs +237, snake_abs_exit_conv Rs +164, intraweek Rs +148, benchmark_smallcap Rs +126, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -27, snake_abs_conv Rs -32, snake_viper_wild Rs -113, snake_anaconda Rs -184, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -239, snake Rs -248, gold Rs -549

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.