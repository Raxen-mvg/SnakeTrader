# Paper trading report

Updated 2026-11-30 14:52 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,377 | +13.19% | 0 | - | 236 |
| benchmark | 226,277 | +13.14% | 0 | - | 237 |
| intramonth | 213,546 | +6.77% | 0 | - | 235 |
| oracle | 213,071 | +6.54% | 0 | - | 233 |
| random_hold | 210,736 | +5.37% | 14 | 71% | 1,093 |
| intraweek | 207,197 | +3.60% | 45 | 51% | 4,937 |
| nifty_calls | 206,096 | +3.05% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,182 | +2.59% | 2 | 50% | 345 |
| snake_abs_exit | 203,998 | +2.00% | 2 | 50% | 345 |
| benchmark_smallcap | 203,575 | +1.79% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,626 | -0.69% | 1 | 100% | 255 |
| snake_abs_conv | 198,444 | -0.78% | 1 | 100% | 255 |
| snake_viper_wild | 196,664 | -1.67% | 17 | 47% | 2,973 |
| snake_viper_tick | 191,991 | -4.00% | 16 | 44% | 2,768 |
| snake_anaconda | 191,527 | -4.24% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,690 | -15.65% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,829 (-5.09%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,260 | +2.11% |
| snake_viper_wild | +3,809 | +1.98% |
| unified | +2,911 | +1.30% |
| benchmark | +2,838 | +1.27% |
| snake_viper_tick | +2,413 | +1.27% |
| intramonth | +2,385 | +1.13% |
| benchmark_smallcap | +2,130 | +1.06% |
| oracle | +1,471 | +0.69% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -295 | -0.14% |
| random_hold | -630 | -0.30% |
| intraweek | -698 | -0.34% |
| snake_abs_conv | -1,069 | -0.54% |
| snake_abs | -1,078 | -0.54% |
| snake_abs_exit_conv | -1,353 | -0.66% |
| snake_anaconda | -1,497 | -0.78% |
| gold | -1,940 | -1.14% |

Average per day so far: unified Rs +613, benchmark Rs +611, intramonth Rs +315, oracle Rs +304, random_hold Rs +250, intraweek Rs +167, nifty_calls Rs +142, snake_abs_exit_conv Rs +130, snake_abs_exit Rs +100, benchmark_smallcap Rs +92, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -34, snake_abs_conv Rs -39, snake_viper_wild Rs -95, snake_anaconda Rs -223, snake_viper_tick Rs -250, snake_nonews Rs -270, snake Rs -289, gold Rs -728

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.