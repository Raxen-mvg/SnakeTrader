# Paper trading report

Updated 2026-12-01 13:01 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,025 | +13.01% | 0 | - | 237 |
| unified | 225,977 | +12.99% | 0 | - | 236 |
| intramonth | 213,035 | +6.52% | 0 | - | 235 |
| oracle | 212,013 | +6.01% | 0 | - | 233 |
| random_hold | 211,742 | +5.87% | 15 | 73% | 1,219 |
| intraweek | 208,851 | +4.42% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,496 | +3.75% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,935 | +3.47% | 3 | 67% | 385 |
| benchmark_smallcap | 204,663 | +2.33% | 0 | - | 237 |
| nifty_calls | 201,822 | +0.91% | 3 | 33% | 231 |
| snake_abs | 200,302 | +0.15% | 1 | 100% | 255 |
| snake_abs_conv | 200,107 | +0.05% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,855 | -0.57% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,183 | -2.91% | 16 | 44% | 2,768 |
| snake_anaconda | 192,152 | -3.92% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,786 | -16.11% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,412 (-5.29%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,498 | +1.71% |
| snake_viper_wild | +3,225 | +1.65% |
| snake_viper_tick | +3,191 | +1.67% |
| snake_abs_exit_conv | +1,753 | +0.85% |
| benchmark_smallcap | +1,525 | +0.75% |
| snake_abs | +1,454 | +0.73% |
| snake_abs_conv | +1,445 | +0.73% |
| random_hold | +1,203 | +0.57% |
| intraweek | +1,107 | +0.53% |
| snake_anaconda | +742 | +0.39% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| unified | -189 | -0.08% |
| intramonth | -365 | -0.17% |
| benchmark | -505 | -0.22% |
| oracle | -583 | -0.27% |
| gold | -608 | -0.36% |
| nifty_calls | -5,694 | -2.74% |

Average per day so far: benchmark Rs +591, unified Rs +590, intramonth Rs +296, oracle Rs +273, random_hold Rs +267, intraweek Rs +201, snake_abs_exit Rs +183, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +117, nifty_calls Rs +41, snake_abs Rs +7, snake_abs_conv Rs +3, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -32, snake_viper_tick Rs -176, snake_anaconda Rs -201, snake_nonews Rs -264, snake Rs -282, gold Rs -732

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.