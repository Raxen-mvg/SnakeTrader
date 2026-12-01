# Paper trading report

Updated 2026-12-01 14:40 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,759 | +13.38% | 0 | - | 237 |
| unified | 226,418 | +13.21% | 0 | - | 236 |
| intramonth | 213,480 | +6.74% | 0 | - | 235 |
| oracle | 212,126 | +6.06% | 0 | - | 233 |
| random_hold | 211,487 | +5.74% | 15 | 73% | 1,219 |
| intraweek | 208,301 | +4.15% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,697 | +3.85% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,046 | +3.52% | 3 | 67% | 385 |
| benchmark_smallcap | 204,753 | +2.38% | 0 | - | 237 |
| nifty_calls | 204,435 | +2.22% | 3 | 33% | 231 |
| snake_abs | 200,614 | +0.31% | 1 | 100% | 255 |
| snake_abs_conv | 200,414 | +0.21% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,143 | -0.43% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,454 | -2.77% | 16 | 44% | 2,768 |
| snake_anaconda | 192,311 | -3.84% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,690 | -15.65% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,739 (-5.13%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,698 | +1.81% |
| snake_viper_wild | +3,512 | +1.79% |
| snake_viper_tick | +3,461 | +1.81% |
| snake_abs_exit_conv | +1,863 | +0.91% |
| snake_abs | +1,766 | +0.89% |
| snake_abs_conv | +1,752 | +0.88% |
| benchmark_smallcap | +1,614 | +0.80% |
| random_hold | +947 | +0.45% |
| snake_anaconda | +901 | +0.47% |
| intraweek | +557 | +0.27% |
| gold | +296 | +0.18% |
| unified | +252 | +0.11% |
| benchmark | +229 | +0.10% |
| intramonth | +80 | +0.04% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| oracle | -470 | -0.22% |
| nifty_calls | -3,082 | -1.49% |

Average per day so far: benchmark Rs +608, unified Rs +600, intramonth Rs +306, oracle Rs +276, random_hold Rs +261, intraweek Rs +189, snake_abs_exit Rs +188, snake_abs_exit_conv Rs +172, benchmark_smallcap Rs +119, nifty_calls Rs +101, snake_abs Rs +15, snake_abs_conv Rs +10, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -24, snake_viper_tick Rs -168, snake_anaconda Rs -197, snake_nonews Rs -264, snake Rs -282, gold Rs -712

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.