# Paper trading report

Updated 2026-12-02 09:16 IST. Model picks as of 2026-11-30. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,383 | +13.69% | 0 | - | 236 |
| benchmark | 224,793 | +12.40% | 0 | - | 237 |
| intramonth | 214,483 | +7.24% | 0 | - | 235 |
| oracle | 214,048 | +7.02% | 0 | - | 233 |
| random_hold | 213,082 | +6.54% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,303 | +5.15% | 2 | 50% | 345 |
| snake_abs_exit_conv | 209,338 | +4.67% | 3 | 67% | 385 |
| intraweek | 209,174 | +4.59% | 45 | 51% | 4,937 |
| benchmark_smallcap | 204,629 | +2.31% | 0 | - | 237 |
| snake_abs | 203,012 | +1.51% | 1 | 100% | 255 |
| snake_abs_conv | 202,838 | +1.42% | 1 | 100% | 255 |
| snake_viper_wild | 201,302 | +0.65% | 17 | 47% | 2,973 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 196,547 | -1.73% | 16 | 44% | 2,768 |
| snake_anaconda | 194,675 | -2.66% | 3 | 33% | 374 |
| nifty_calls | 192,936 | -3.53% | 3 | 33% | 231 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,191 | -16.90% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,299 (-4.85%).

Profit on 2026-12-02:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +2,238 | +1.08% |
| snake_abs_exit_conv | +2,039 | +0.98% |
| snake_anaconda | +2,024 | +1.05% |
| snake_abs_conv | +1,909 | +0.95% |
| snake_abs | +1,880 | +0.94% |
| snake_viper_wild | +1,208 | +0.60% |
| oracle | +1,189 | +0.56% |
| snake_viper_tick | +1,175 | +0.60% |
| random_hold | +703 | +0.33% |
| unified | +603 | +0.27% |
| intramonth | +560 | +0.26% |
| intraweek | +412 | +0.20% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark_smallcap | -370 | -0.18% |
| benchmark | -2,096 | -0.92% |
| gold | -2,515 | -1.49% |
| nifty_calls | -13,148 | -6.38% |

Average per day so far: unified Rs +609, benchmark Rs +551, intramonth Rs +322, oracle Rs +312, random_hold Rs +291, snake_abs_exit Rs +245, snake_abs_exit_conv Rs +222, intraweek Rs +204, benchmark_smallcap Rs +113, snake_abs Rs +70, snake_abs_conv Rs +68, snake_viper_wild Rs +35, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_tick Rs -102, snake_anaconda Rs -133, nifty_calls Rs -157, snake_nonews Rs -258, snake Rs -276, gold Rs -751

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.