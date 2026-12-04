# Paper trading report

Updated 2026-12-04 11:58 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,285 | +13.14% | 0 | - | 236 |
| benchmark | 224,495 | +12.25% | 0 | - | 237 |
| intramonth | 215,381 | +7.69% | 0 | - | 235 |
| snake_abs_exit | 212,494 | +6.25% | 2 | 50% | 345 |
| oracle | 212,206 | +6.10% | 0 | - | 233 |
| random_hold | 211,699 | +5.85% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,741 | +4.87% | 3 | 67% | 414 |
| intraweek | 207,891 | +3.94% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,746 | +1.37% | 0 | - | 237 |
| snake_abs | 200,588 | +0.29% | 1 | 100% | 255 |
| snake_abs_conv | 200,397 | +0.20% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,589 | -0.71% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,956 | -3.02% | 18 | 39% | 3,056 |
| snake_anaconda | 192,763 | -3.62% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,920 | -15.54% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,084 (-5.46%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,178 | +2.00% |
| snake_abs_exit_conv | +2,305 | +1.11% |
| snake_anaconda | +875 | +0.46% |
| random_hold | +747 | +0.35% |
| benchmark | +536 | +0.24% |
| snake_abs_conv | +426 | +0.21% |
| snake_abs | +413 | +0.21% |
| oracle | +216 | +0.10% |
| intraweek | +88 | +0.04% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -556 | -0.24% |
| intramonth | -645 | -0.30% |
| gold | -1,463 | -0.86% |
| benchmark_smallcap | -1,558 | -0.76% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,574 | -1.81% |
| snake_viper_wild | -3,679 | -1.82% |

Average per day so far: unified Rs +559, benchmark Rs +521, intramonth Rs +327, snake_abs_exit Rs +284, oracle Rs +260, random_hold Rs +249, snake_abs_exit_conv Rs +221, intraweek Rs +168, benchmark_smallcap Rs +64, snake_abs Rs +13, snake_abs_conv Rs +9, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -36, snake_viper_tick Rs -168, snake_anaconda Rs -172, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -661

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.