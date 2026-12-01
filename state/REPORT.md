# Paper trading report

Updated 2026-12-01 09:56 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,652 | +13.33% | 0 | - | 237 |
| unified | 226,538 | +13.27% | 0 | - | 236 |
| intramonth | 213,786 | +6.89% | 0 | - | 235 |
| oracle | 212,745 | +6.37% | 0 | - | 233 |
| random_hold | 211,439 | +5.72% | 15 | 73% | 1,219 |
| intraweek | 208,570 | +4.29% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,738 | +3.37% | 3 | 67% | 385 |
| snake_abs_exit | 206,462 | +3.23% | 2 | 50% | 345 |
| nifty_calls | 205,965 | +2.98% | 3 | 33% | 231 |
| benchmark_smallcap | 204,842 | +2.42% | 0 | - | 237 |
| snake_abs | 200,502 | +0.25% | 1 | 100% | 255 |
| snake_abs_conv | 200,315 | +0.16% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,114 | -0.44% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,431 | -2.78% | 16 | 44% | 2,768 |
| snake_anaconda | 192,867 | -3.57% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,734 | -16.63% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,033 (-4.98%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,484 | +1.78% |
| snake_viper_tick | +3,439 | +1.80% |
| snake_abs_exit | +2,463 | +1.21% |
| benchmark_smallcap | +1,704 | +0.84% |
| snake_abs | +1,654 | +0.83% |
| snake_abs_conv | +1,653 | +0.83% |
| snake_abs_exit_conv | +1,556 | +0.76% |
| snake_anaconda | +1,456 | +0.76% |
| random_hold | +900 | +0.43% |
| intraweek | +826 | +0.40% |
| intramonth | +386 | +0.18% |
| unified | +372 | +0.16% |
| oracle | +149 | +0.07% |
| benchmark | +122 | +0.05% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -1,551 | -0.75% |
| gold | -1,660 | -0.99% |

Average per day so far: benchmark Rs +606, unified Rs +603, intramonth Rs +313, oracle Rs +290, random_hold Rs +260, intraweek Rs +195, snake_abs_exit_conv Rs +164, snake_abs_exit Rs +158, nifty_calls Rs +136, benchmark_smallcap Rs +121, snake_abs Rs +12, snake_abs_conv Rs +8, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -25, snake_viper_tick Rs -169, snake_anaconda Rs -183, snake_nonews Rs -264, snake Rs -282, gold Rs -756

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.