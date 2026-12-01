# Paper trading report

Updated 2026-12-01 09:53 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,774 | +13.39% | 0 | - | 236 |
| benchmark | 226,583 | +13.29% | 0 | - | 237 |
| intramonth | 214,037 | +7.02% | 0 | - | 235 |
| oracle | 212,856 | +6.43% | 0 | - | 233 |
| random_hold | 211,388 | +5.69% | 15 | 73% | 1,219 |
| intraweek | 208,468 | +4.23% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,718 | +3.36% | 3 | 67% | 385 |
| snake_abs_exit | 206,388 | +3.19% | 2 | 50% | 345 |
| nifty_calls | 205,180 | +2.59% | 3 | 33% | 231 |
| benchmark_smallcap | 204,753 | +2.38% | 0 | - | 237 |
| snake_abs | 200,495 | +0.25% | 1 | 100% | 255 |
| snake_abs_conv | 200,309 | +0.15% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,119 | -0.44% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,436 | -2.78% | 16 | 44% | 2,768 |
| snake_anaconda | 192,882 | -3.56% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,619 | -16.69% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,043 (-4.98%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,489 | +1.78% |
| snake_viper_tick | +3,443 | +1.80% |
| snake_abs_exit | +2,389 | +1.17% |
| snake_abs | +1,647 | +0.83% |
| snake_abs_conv | +1,647 | +0.83% |
| benchmark_smallcap | +1,614 | +0.80% |
| snake_abs_exit_conv | +1,535 | +0.75% |
| snake_anaconda | +1,472 | +0.77% |
| random_hold | +848 | +0.40% |
| intraweek | +725 | +0.35% |
| intramonth | +638 | +0.30% |
| unified | +608 | +0.27% |
| oracle | +260 | +0.12% |
| benchmark | +54 | +0.02% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -1,776 | -1.05% |
| nifty_calls | -2,336 | -1.13% |

Average per day so far: unified Rs +609, benchmark Rs +604, intramonth Rs +319, oracle Rs +292, random_hold Rs +259, intraweek Rs +192, snake_abs_exit_conv Rs +164, snake_abs_exit Rs +156, benchmark_smallcap Rs +119, nifty_calls Rs +118, snake_abs Rs +12, snake_abs_conv Rs +8, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -24, snake_viper_tick Rs -169, snake_anaconda Rs -183, snake_nonews Rs -264, snake Rs -282, gold Rs -759

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.