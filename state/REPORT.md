# Paper trading report

Updated 2026-12-09 12:52 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,488 | +14.24% | 0 | - | 236 |
| benchmark | 226,507 | +13.25% | 0 | - | 237 |
| intramonth | 217,324 | +8.66% | 0 | - | 235 |
| oracle | 216,048 | +8.02% | 1 | 0% | 279 |
| random_hold | 213,028 | +6.51% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,402 | +5.20% | 2 | 50% | 345 |
| intraweek | 208,287 | +4.14% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,015 | +3.51% | 3 | 67% | 414 |
| benchmark_smallcap | 205,918 | +2.96% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,050 | -0.97% | 1 | 100% | 255 |
| snake_abs_conv | 197,859 | -1.07% | 1 | 100% | 255 |
| snake_viper_wild | 194,703 | -2.65% | 19 | 42% | 3,269 |
| snake_anaconda | 191,054 | -4.47% | 3 | 33% | 374 |
| snake_viper_tick | 190,176 | -4.91% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,652 | -13.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,227 (-4.39%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,151 | +0.56% |
| benchmark_smallcap | +1,031 | +0.50% |
| random_hold | +466 | +0.22% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -212 | -0.10% |
| benchmark | -214 | -0.09% |
| unified | -312 | -0.14% |
| snake_abs_conv | -509 | -0.26% |
| snake_abs | -510 | -0.26% |
| snake_abs_exit | -628 | -0.30% |
| snake_abs_exit_conv | -636 | -0.31% |
| gold | -1,036 | -0.60% |
| snake_anaconda | -1,229 | -0.64% |
| oracle | -1,445 | -0.67% |
| snake_viper_tick | -1,502 | -0.78% |
| snake_viper_wild | -1,557 | -0.79% |

Average per day so far: unified Rs +570, benchmark Rs +530, intramonth Rs +346, oracle Rs +321, random_hold Rs +261, snake_abs_exit Rs +221, intraweek Rs +166, snake_abs_exit_conv Rs +149, benchmark_smallcap Rs +129, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -41, snake_abs_conv Rs -46, snake_viper_wild Rs -126, snake_anaconda Rs -199, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -252, gold Rs -547

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.