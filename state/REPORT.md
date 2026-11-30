# Paper trading report

Updated 2026-11-30 14:22 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,262 | +13.13% | 0 | - | 237 |
| unified | 225,684 | +12.84% | 0 | - | 236 |
| intramonth | 212,716 | +6.36% | 0 | - | 235 |
| oracle | 212,464 | +6.23% | 0 | - | 233 |
| random_hold | 210,641 | +5.32% | 14 | 71% | 1,093 |
| intraweek | 207,289 | +3.64% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,586 | +2.79% | 2 | 50% | 345 |
| nifty_calls | 205,584 | +2.79% | 3 | 33% | 231 |
| snake_abs_exit | 204,534 | +2.27% | 2 | 50% | 345 |
| benchmark_smallcap | 203,284 | +1.64% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,394 | -0.30% | 1 | 100% | 255 |
| snake_abs_conv | 199,208 | -0.40% | 1 | 100% | 255 |
| snake_viper_wild | 195,692 | -2.15% | 17 | 47% | 2,973 |
| snake_anaconda | 191,896 | -4.05% | 3 | 33% | 374 |
| snake_viper_tick | 191,053 | -4.47% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,723 | -15.64% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,533 (-5.23%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +3,748 | +1.86% |
| snake_viper_wild | +2,837 | +1.47% |
| benchmark | +2,823 | +1.26% |
| unified | +2,219 | +0.99% |
| benchmark_smallcap | +1,838 | +0.91% |
| intramonth | +1,554 | +0.74% |
| snake_viper_tick | +1,475 | +0.78% |
| oracle | +863 | +0.41% |
| snake_abs_exit | +240 | +0.12% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -305 | -0.15% |
| snake_abs | -310 | -0.15% |
| intraweek | -606 | -0.29% |
| random_hold | -724 | -0.34% |
| snake_abs_exit_conv | -949 | -0.46% |
| snake_anaconda | -1,129 | -0.58% |
| gold | -1,907 | -1.12% |

Average per day so far: benchmark Rs +611, unified Rs +597, intramonth Rs +296, oracle Rs +290, random_hold Rs +247, intraweek Rs +170, snake_abs_exit_conv Rs +140, nifty_calls Rs +130, snake_abs_exit Rs +113, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -15, snake_abs_conv Rs -20, snake_viper_wild Rs -123, snake_anaconda Rs -213, snake_nonews Rs -270, snake_viper_tick Rs -280, snake Rs -289, gold Rs -727

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.