# Paper trading report

Updated 2026-12-11 14:55 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,499 | +13.25% | 0 | - | 237 |
| unified | 222,420 | +11.21% | 0 | - | 236 |
| oracle | 216,066 | +8.03% | 1 | 0% | 279 |
| random_hold | 212,898 | +6.45% | 16 | 69% | 1,247 |
| intramonth | 212,772 | +6.39% | 0 | - | 235 |
| snake_abs_exit | 210,782 | +5.39% | 2 | 50% | 345 |
| intraweek | 207,902 | +3.95% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,393 | +3.70% | 3 | 67% | 414 |
| benchmark_smallcap | 204,170 | +2.08% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,896 | -0.55% | 1 | 100% | 255 |
| snake_abs_conv | 198,730 | -0.64% | 1 | 100% | 255 |
| snake_anaconda | 192,870 | -3.56% | 3 | 33% | 374 |
| snake_viper_wild | 191,033 | -4.48% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,621 | -6.69% | 18 | 39% | 3,056 |
| gold | 171,616 | -14.19% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,777 (-5.61%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +1,992 | +1.05% |
| snake_viper_tick | +1,924 | +1.04% |
| benchmark | +1,492 | +0.66% |
| intraweek | +1,169 | +0.56% |
| random_hold | +346 | +0.16% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -460 | -0.23% |
| snake_abs_exit | -535 | -0.25% |
| snake_abs_exit_conv | -731 | -0.35% |
| snake_anaconda | -865 | -0.45% |
| oracle | -932 | -0.43% |
| snake_abs | -1,544 | -0.77% |
| snake_abs_conv | -1,552 | -0.78% |
| gold | -1,759 | -1.01% |
| unified | -3,528 | -1.56% |
| intramonth | -3,742 | -1.73% |

Average per day so far: benchmark Rs +510, unified Rs +431, oracle Rs +309, random_hold Rs +248, intramonth Rs +246, snake_abs_exit Rs +220, intraweek Rs +152, snake_abs_exit_conv Rs +151, benchmark_smallcap Rs +87, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -22, snake_abs_conv Rs -26, snake_anaconda Rs -152, nifty_calls Rs -203, snake_viper_wild Rs -204, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -326, gold Rs -546

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.