# Paper trading report

Updated 2026-11-30 11:16 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,406 | +13.20% | 0 | - | 236 |
| benchmark | 225,459 | +12.73% | 0 | - | 237 |
| intramonth | 213,679 | +6.84% | 0 | - | 235 |
| oracle | 213,372 | +6.69% | 0 | - | 233 |
| random_hold | 210,842 | +5.42% | 14 | 71% | 1,093 |
| intraweek | 207,217 | +3.61% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,980 | +3.49% | 2 | 50% | 345 |
| snake_abs_exit | 206,317 | +3.16% | 2 | 50% | 345 |
| benchmark_smallcap | 203,194 | +1.60% | 0 | - | 237 |
| nifty_calls | 202,188 | +1.09% | 3 | 33% | 231 |
| snake_abs | 200,830 | +0.41% | 1 | 100% | 255 |
| snake_abs_conv | 200,666 | +0.33% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,861 | -1.07% | 17 | 47% | 2,973 |
| snake_anaconda | 193,965 | -3.02% | 3 | 33% | 374 |
| snake_viper_tick | 193,160 | -3.42% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,052 | -15.47% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,154 (-4.92%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +5,006 | +2.60% |
| snake_viper_tick | +3,582 | +1.89% |
| unified | +2,941 | +1.32% |
| intramonth | +2,517 | +1.19% |
| snake_abs_exit | +2,023 | +0.99% |
| benchmark | +2,020 | +0.90% |
| oracle | +1,772 | +0.84% |
| benchmark_smallcap | +1,749 | +0.87% |
| snake_abs_conv | +1,152 | +0.58% |
| snake_abs | +1,127 | +0.56% |
| snake_anaconda | +941 | +0.49% |
| snake_abs_exit_conv | +444 | +0.21% |
| nifty_calls | +352 | +0.17% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| random_hold | -524 | -0.25% |
| intraweek | -678 | -0.33% |
| gold | -1,578 | -0.93% |

Average per day so far: unified Rs +614, benchmark Rs +592, intramonth Rs +318, oracle Rs +311, random_hold Rs +252, snake_abs_exit_conv Rs +174, intraweek Rs +168, snake_abs_exit Rs +158, benchmark_smallcap Rs +82, nifty_calls Rs +51, snake_abs Rs +20, snake_abs_conv Rs +17, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -61, snake_anaconda Rs -159, snake_viper_tick Rs -214, snake_nonews Rs -270, snake Rs -289, gold Rs -720

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.