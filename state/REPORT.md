# Paper trading report

Updated 2026-12-02 09:22 IST. Model picks as of 2026-11-30. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,820 | +13.91% | 0 | - | 236 |
| benchmark | 224,342 | +12.17% | 0 | - | 237 |
| intramonth | 214,835 | +7.42% | 0 | - | 235 |
| oracle | 213,666 | +6.83% | 0 | - | 233 |
| random_hold | 212,745 | +6.37% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,000 | +5.50% | 2 | 50% | 345 |
| snake_abs_exit_conv | 209,937 | +4.97% | 3 | 67% | 385 |
| intraweek | 208,920 | +4.46% | 45 | 51% | 4,937 |
| benchmark_smallcap | 204,618 | +2.31% | 0 | - | 237 |
| snake_viper_wild | 204,556 | +2.28% | 17 | 47% | 2,973 |
| snake_abs | 203,220 | +1.61% | 1 | 100% | 255 |
| snake_abs_conv | 203,073 | +1.54% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 199,746 | -0.13% | 16 | 44% | 2,768 |
| snake_anaconda | 195,203 | -2.40% | 3 | 33% | 374 |
| nifty_calls | 191,995 | -4.00% | 3 | 33% | 231 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,487 | -16.76% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,333 (-4.83%).

Profit on 2026-12-02:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,462 | +2.23% |
| snake_viper_tick | +4,374 | +2.24% |
| snake_abs_exit | +2,935 | +1.41% |
| snake_abs_exit_conv | +2,638 | +1.27% |
| snake_anaconda | +2,552 | +1.32% |
| snake_abs_conv | +2,144 | +1.07% |
| snake_abs | +2,088 | +1.04% |
| unified | +1,039 | +0.46% |
| intramonth | +912 | +0.43% |
| oracle | +807 | +0.38% |
| random_hold | +366 | +0.17% |
| intraweek | +158 | +0.08% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark_smallcap | -381 | -0.19% |
| gold | -2,219 | -1.32% |
| benchmark | -2,547 | -1.12% |
| nifty_calls | -14,089 | -6.84% |

Average per day so far: unified Rs +618, benchmark Rs +541, intramonth Rs +330, oracle Rs +304, random_hold Rs +283, snake_abs_exit Rs +262, snake_abs_exit_conv Rs +237, intraweek Rs +198, snake_viper_wild Rs +123, benchmark_smallcap Rs +113, snake_abs Rs +75, snake_abs_conv Rs +73, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_tick Rs -7, snake_anaconda Rs -120, nifty_calls Rs -178, snake_nonews Rs -258, snake Rs -276, gold Rs -745

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.