# Paper trading report

Updated 2026-12-01 13:07 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,247 | +13.12% | 0 | - | 237 |
| unified | 225,963 | +12.98% | 0 | - | 236 |
| intramonth | 213,043 | +6.52% | 0 | - | 235 |
| oracle | 212,022 | +6.01% | 0 | - | 233 |
| random_hold | 211,755 | +5.88% | 15 | 73% | 1,219 |
| intraweek | 208,774 | +4.39% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,517 | +3.76% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,135 | +3.57% | 3 | 67% | 385 |
| benchmark_smallcap | 204,618 | +2.31% | 0 | - | 237 |
| nifty_calls | 202,609 | +1.30% | 3 | 33% | 231 |
| snake_abs | 200,651 | +0.33% | 1 | 100% | 255 |
| snake_abs_conv | 200,459 | +0.23% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,932 | -0.53% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,258 | -2.87% | 16 | 44% | 2,768 |
| snake_anaconda | 192,500 | -3.75% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,164 | -15.92% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,477 (-5.26%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,518 | +1.73% |
| snake_viper_wild | +3,302 | +1.69% |
| snake_viper_tick | +3,266 | +1.71% |
| snake_abs_exit_conv | +1,952 | +0.95% |
| snake_abs | +1,804 | +0.91% |
| snake_abs_conv | +1,797 | +0.91% |
| benchmark_smallcap | +1,480 | +0.73% |
| random_hold | +1,216 | +0.58% |
| snake_anaconda | +1,090 | +0.57% |
| intraweek | +1,030 | +0.50% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| unified | -203 | -0.09% |
| gold | -230 | -0.14% |
| benchmark | -283 | -0.12% |
| intramonth | -357 | -0.17% |
| oracle | -575 | -0.27% |
| nifty_calls | -4,907 | -2.37% |

Average per day so far: benchmark Rs +597, unified Rs +590, intramonth Rs +296, oracle Rs +273, random_hold Rs +267, intraweek Rs +199, snake_abs_exit Rs +183, snake_abs_exit_conv Rs +174, benchmark_smallcap Rs +115, nifty_calls Rs +59, snake_abs Rs +16, snake_abs_conv Rs +11, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -30, snake_viper_tick Rs -174, snake_anaconda Rs -192, snake_nonews Rs -264, snake Rs -282, gold Rs -724

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.