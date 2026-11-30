# Paper trading report

Updated 2026-11-30 09:51 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,154 | +13.08% | 0 | - | 236 |
| benchmark | 225,206 | +12.60% | 0 | - | 237 |
| intramonth | 213,595 | +6.80% | 0 | - | 235 |
| oracle | 213,311 | +6.66% | 0 | - | 233 |
| random_hold | 211,616 | +5.81% | 14 | 71% | 1,093 |
| intraweek | 208,369 | +4.18% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 208,300 | +4.15% | 2 | 50% | 345 |
| snake_abs_exit | 207,372 | +3.69% | 2 | 50% | 345 |
| benchmark_smallcap | 203,688 | +1.84% | 0 | - | 237 |
| snake_abs | 201,796 | +0.90% | 1 | 100% | 255 |
| snake_abs_conv | 201,640 | +0.82% | 1 | 100% | 255 |
| nifty_calls | 201,535 | +0.77% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 195,584 | -2.21% | 17 | 47% | 2,973 |
| snake_anaconda | 194,960 | -2.52% | 3 | 33% | 374 |
| snake_viper_tick | 190,956 | -4.52% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,857 | -15.07% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,466 (-4.77%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,078 | +1.51% |
| snake_viper_wild | +2,729 | +1.42% |
| unified | +2,689 | +1.20% |
| intramonth | +2,434 | +1.15% |
| benchmark_smallcap | +2,242 | +1.11% |
| snake_abs_conv | +2,127 | +1.07% |
| snake_abs | +2,093 | +1.05% |
| snake_anaconda | +1,936 | +1.00% |
| benchmark | +1,767 | +0.79% |
| snake_abs_exit_conv | +1,765 | +0.85% |
| oracle | +1,711 | +0.81% |
| snake_viper_tick | +1,378 | +0.73% |
| intraweek | +474 | +0.23% |
| random_hold | +250 | +0.12% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -301 | -0.15% |
| gold | -773 | -0.45% |

Average per day so far: unified Rs +608, benchmark Rs +586, intramonth Rs +316, oracle Rs +310, random_hold Rs +270, snake_abs_exit_conv Rs +207, intraweek Rs +195, snake_abs_exit Rs +184, benchmark_smallcap Rs +95, snake_abs Rs +44, snake_abs_conv Rs +41, nifty_calls Rs +36, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -126, snake_anaconda Rs -133, snake_nonews Rs -270, snake_viper_tick Rs -283, snake Rs -289, gold Rs -701

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.