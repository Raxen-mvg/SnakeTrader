# Paper trading report

Updated 2026-12-09 11:46 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,543 | +14.27% | 0 | - | 236 |
| benchmark | 226,668 | +13.33% | 0 | - | 237 |
| intramonth | 217,462 | +8.73% | 0 | - | 235 |
| oracle | 216,291 | +8.15% | 1 | 0% | 279 |
| random_hold | 212,711 | +6.36% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,713 | +5.86% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,535 | +4.27% | 3 | 67% | 414 |
| intraweek | 207,669 | +3.83% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,739 | +2.87% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,887 | -0.56% | 1 | 100% | 255 |
| snake_abs_conv | 198,696 | -0.65% | 1 | 100% | 255 |
| snake_viper_wild | 197,085 | -1.46% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,483 | -3.76% | 18 | 39% | 3,056 |
| snake_anaconda | 191,967 | -4.02% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,488 | -13.76% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,283 (-4.36%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit_conv | +883 | +0.42% |
| benchmark_smallcap | +852 | +0.42% |
| snake_viper_wild | +825 | +0.42% |
| snake_viper_tick | +805 | +0.42% |
| snake_abs_exit | +683 | +0.32% |
| intraweek | +533 | +0.26% |
| snake_abs_conv | +327 | +0.17% |
| snake_abs | +327 | +0.17% |
| random_hold | +149 | +0.07% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark | -54 | -0.02% |
| intramonth | -75 | -0.03% |
| unified | -257 | -0.11% |
| snake_anaconda | -316 | -0.16% |
| gold | -1,200 | -0.69% |
| oracle | -1,202 | -0.55% |

Average per day so far: unified Rs +571, benchmark Rs +533, intramonth Rs +349, oracle Rs +326, random_hold Rs +254, snake_abs_exit Rs +249, snake_abs_exit_conv Rs +182, intraweek Rs +153, benchmark_smallcap Rs +125, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -23, snake_abs_conv Rs -28, snake_viper_wild Rs -69, snake_anaconda Rs -179, snake_viper_tick Rs -193, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, gold Rs -550

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.