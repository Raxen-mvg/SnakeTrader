# Paper trading report

Updated 2026-11-30 12:04 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,142 | +13.07% | 0 | - | 236 |
| benchmark | 225,650 | +12.82% | 0 | - | 237 |
| intramonth | 213,497 | +6.75% | 0 | - | 235 |
| oracle | 212,197 | +6.10% | 0 | - | 233 |
| random_hold | 210,593 | +5.30% | 14 | 71% | 1,093 |
| intraweek | 206,847 | +3.42% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,686 | +2.84% | 2 | 50% | 345 |
| snake_abs_exit | 205,199 | +2.60% | 2 | 50% | 345 |
| nifty_calls | 203,273 | +1.64% | 3 | 33% | 231 |
| benchmark_smallcap | 203,228 | +1.61% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,674 | -0.16% | 1 | 100% | 255 |
| snake_abs_conv | 199,492 | -0.25% | 1 | 100% | 255 |
| snake_viper_wild | 196,171 | -1.92% | 17 | 47% | 2,973 |
| snake_anaconda | 192,448 | -3.78% | 3 | 33% | 374 |
| snake_viper_tick | 191,530 | -4.24% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,183 | -15.41% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,674 (-5.16%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,315 | +1.72% |
| unified | +2,676 | +1.20% |
| intramonth | +2,335 | +1.11% |
| benchmark | +2,211 | +0.99% |
| snake_viper_tick | +1,952 | +1.03% |
| benchmark_smallcap | +1,782 | +0.89% |
| nifty_calls | +1,437 | +0.71% |
| snake_abs_exit | +906 | +0.44% |
| oracle | +597 | +0.28% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -21 | -0.01% |
| snake_abs | -30 | -0.01% |
| snake_anaconda | -577 | -0.30% |
| random_hold | -773 | -0.37% |
| snake_abs_exit_conv | -849 | -0.41% |
| intraweek | -1,048 | -0.50% |
| gold | -1,447 | -0.85% |

Average per day so far: unified Rs +608, benchmark Rs +597, intramonth Rs +314, oracle Rs +284, random_hold Rs +246, intraweek Rs +159, snake_abs_exit_conv Rs +142, snake_abs_exit Rs +130, benchmark_smallcap Rs +83, nifty_calls Rs +76, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -8, snake_abs_conv Rs -13, snake_viper_wild Rs -109, snake_anaconda Rs -199, snake_viper_tick Rs -265, snake_nonews Rs -270, snake Rs -289, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.