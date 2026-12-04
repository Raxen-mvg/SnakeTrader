# Paper trading report

Updated 2026-12-04 13:16 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,354 | +13.68% | 0 | - | 236 |
| benchmark | 224,763 | +12.38% | 0 | - | 237 |
| intramonth | 216,154 | +8.08% | 0 | - | 235 |
| snake_abs_exit | 213,910 | +6.96% | 2 | 50% | 345 |
| oracle | 213,104 | +6.55% | 0 | - | 233 |
| random_hold | 211,868 | +5.93% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 211,531 | +5.77% | 3 | 67% | 414 |
| intraweek | 208,106 | +4.05% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,149 | +1.57% | 0 | - | 237 |
| snake_abs | 202,189 | +1.09% | 1 | 100% | 255 |
| snake_abs_conv | 202,008 | +1.00% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,760 | -0.62% | 19 | 42% | 3,269 |
| snake_anaconda | 194,752 | -2.62% | 3 | 33% | 374 |
| snake_viper_tick | 194,139 | -2.93% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,509 | -15.74% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,728 (-5.14%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +5,594 | +2.69% |
| snake_abs_exit_conv | +4,095 | +1.97% |
| snake_anaconda | +2,865 | +1.49% |
| snake_abs_conv | +2,037 | +1.02% |
| snake_abs | +2,013 | +1.01% |
| oracle | +1,114 | +0.53% |
| random_hold | +916 | +0.43% |
| benchmark | +803 | +0.36% |
| unified | +513 | +0.23% |
| intraweek | +304 | +0.15% |
| intramonth | +128 | +0.06% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -1,155 | -0.56% |
| gold | -1,874 | -1.10% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,391 | -1.72% |
| snake_viper_wild | -3,508 | -1.73% |

Average per day so far: unified Rs +582, benchmark Rs +527, intramonth Rs +344, snake_abs_exit Rs +316, oracle Rs +279, snake_abs_exit_conv Rs +262, random_hold Rs +253, intraweek Rs +172, benchmark_smallcap Rs +73, snake_abs Rs +49, snake_abs_conv Rs +46, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -32, snake_anaconda Rs -125, snake_viper_tick Rs -163, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -670

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.