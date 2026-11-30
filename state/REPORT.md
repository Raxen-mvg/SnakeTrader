# Paper trading report

Updated 2026-11-30 11:23 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,278 | +13.14% | 0 | - | 236 |
| benchmark | 225,489 | +12.74% | 0 | - | 237 |
| intramonth | 213,595 | +6.80% | 0 | - | 235 |
| oracle | 213,379 | +6.69% | 0 | - | 233 |
| random_hold | 210,669 | +5.33% | 14 | 71% | 1,093 |
| intraweek | 207,145 | +3.57% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,157 | +3.08% | 2 | 50% | 345 |
| snake_abs_exit | 205,605 | +2.80% | 2 | 50% | 345 |
| benchmark_smallcap | 203,194 | +1.60% | 0 | - | 237 |
| nifty_calls | 202,519 | +1.26% | 3 | 33% | 231 |
| snake_abs | 200,140 | +0.07% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,962 | -0.02% | 1 | 100% | 255 |
| snake_viper_wild | 197,813 | -1.09% | 17 | 47% | 2,973 |
| snake_anaconda | 193,227 | -3.39% | 3 | 33% | 374 |
| snake_viper_tick | 193,113 | -3.44% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,315 | -15.34% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,001 (-5.00%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,958 | +2.57% |
| snake_viper_tick | +3,535 | +1.86% |
| unified | +2,812 | +1.26% |
| intramonth | +2,434 | +1.15% |
| benchmark | +2,050 | +0.92% |
| oracle | +1,779 | +0.84% |
| benchmark_smallcap | +1,749 | +0.87% |
| snake_abs_exit | +1,311 | +0.64% |
| nifty_calls | +683 | +0.34% |
| snake_abs_conv | +449 | +0.23% |
| snake_abs | +436 | +0.22% |
| snake_anaconda | +202 | +0.10% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_exit_conv | -378 | -0.18% |
| random_hold | -697 | -0.33% |
| intraweek | -750 | -0.36% |
| gold | -1,315 | -0.77% |

Average per day so far: unified Rs +611, benchmark Rs +593, intramonth Rs +316, oracle Rs +311, random_hold Rs +248, intraweek Rs +166, snake_abs_exit_conv Rs +154, snake_abs_exit Rs +140, benchmark_smallcap Rs +82, nifty_calls Rs +59, snake_abs Rs +3, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -1, snake_viper_wild Rs -62, snake_anaconda Rs -178, snake_viper_tick Rs -215, snake_nonews Rs -270, snake Rs -289, gold Rs -714

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.