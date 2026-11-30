# Paper trading report

Updated 2026-11-30 09:17 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,454 | +12.73% | 0 | - | 236 |
| benchmark | 225,130 | +12.56% | 0 | - | 237 |
| oracle | 213,187 | +6.59% | 0 | - | 233 |
| intramonth | 212,759 | +6.38% | 0 | - | 235 |
| random_hold | 212,480 | +6.24% | 13 | 69% | 1,037 |
| intraweek | 208,929 | +4.46% | 40 | 55% | 4,400 |
| snake_abs_exit_conv | 206,513 | +3.26% | 2 | 50% | 345 |
| snake_abs_exit | 205,826 | +2.91% | 2 | 50% | 345 |
| benchmark_smallcap | 202,724 | +1.36% | 0 | - | 237 |
| nifty_calls | 201,836 | +0.92% | 3 | 33% | 202 |
| snake_abs | 200,047 | +0.02% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,855 | -0.07% | 1 | 100% | 255 |
| snake_viper_wild | 195,627 | -2.19% | 16 | 50% | 2,827 |
| snake_anaconda | 193,292 | -3.35% | 3 | 33% | 374 |
| snake_viper_tick | 192,301 | -3.85% | 15 | 47% | 2,625 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,120 | -14.94% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,097 (-4.95%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,772 | +1.44% |
| snake_viper_tick | +2,723 | +1.44% |
| unified | +1,989 | +0.89% |
| benchmark | +1,691 | +0.76% |
| intramonth | +1,597 | +0.76% |
| oracle | +1,587 | +0.75% |
| snake_abs_exit | +1,532 | +0.75% |
| benchmark_smallcap | +1,278 | +0.63% |
| random_hold | +1,114 | +0.53% |
| intraweek | +1,034 | +0.50% |
| snake_abs | +343 | +0.17% |
| snake_abs_conv | +342 | +0.17% |
| snake_anaconda | +267 | +0.14% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit_conv | -22 | -0.01% |
| gold | -510 | -0.30% |

Average per day so far: unified Rs +592, benchmark Rs +584, oracle Rs +307, intramonth Rs +297, random_hold Rs +290, intraweek Rs +208, snake_abs_exit_conv Rs +163, snake_abs_exit Rs +146, benchmark_smallcap Rs +70, nifty_calls Rs +43, snake_abs Rs +1, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -4, snake_viper_wild Rs -125, snake_anaconda Rs -177, snake_viper_tick Rs -241, snake_nonews Rs -270, snake Rs -289, gold Rs -695

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.