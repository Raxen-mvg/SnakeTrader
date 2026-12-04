# Paper trading report

Updated 2026-12-04 14:46 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,992 | +13.50% | 0 | - | 236 |
| benchmark | 224,747 | +12.37% | 0 | - | 237 |
| intramonth | 215,708 | +7.85% | 0 | - | 235 |
| oracle | 212,917 | +6.46% | 0 | - | 233 |
| snake_abs_exit | 212,891 | +6.45% | 2 | 50% | 345 |
| random_hold | 211,103 | +5.55% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,162 | +5.08% | 3 | 67% | 414 |
| intraweek | 207,263 | +3.63% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,508 | +1.75% | 0 | - | 237 |
| snake_abs | 201,562 | +0.78% | 1 | 100% | 255 |
| snake_abs_conv | 201,372 | +0.69% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,425 | -1.29% | 19 | 42% | 3,269 |
| snake_anaconda | 193,533 | -3.23% | 3 | 33% | 374 |
| snake_viper_tick | 192,837 | -3.58% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,657 | -15.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,420 (-5.29%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,576 | +2.20% |
| snake_abs_exit_conv | +2,726 | +1.31% |
| snake_anaconda | +1,646 | +0.86% |
| snake_abs_conv | +1,401 | +0.70% |
| snake_abs | +1,387 | +0.69% |
| oracle | +927 | +0.44% |
| benchmark | +788 | +0.35% |
| random_hold | +151 | +0.07% |
| unified | +151 | +0.07% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -319 | -0.15% |
| intraweek | -540 | -0.26% |
| benchmark_smallcap | -796 | -0.39% |
| gold | -1,726 | -1.01% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,693 | -2.38% |
| snake_viper_wild | -4,842 | -2.39% |

Average per day so far: unified Rs +574, benchmark Rs +527, intramonth Rs +334, snake_abs_exit Rs +293, oracle Rs +275, random_hold Rs +236, snake_abs_exit_conv Rs +231, intraweek Rs +155, benchmark_smallcap Rs +82, snake_abs Rs +35, snake_abs_conv Rs +31, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -66, snake_anaconda Rs -154, snake_viper_tick Rs -199, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.