# Paper trading report

Updated 2026-12-04 12:25 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,898 | +13.45% | 0 | - | 236 |
| benchmark | 224,625 | +12.31% | 0 | - | 237 |
| intramonth | 215,995 | +8.00% | 0 | - | 235 |
| oracle | 212,688 | +6.34% | 0 | - | 233 |
| snake_abs_exit | 212,234 | +6.12% | 2 | 50% | 345 |
| random_hold | 211,873 | +5.94% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,695 | +4.85% | 3 | 67% | 414 |
| intraweek | 208,129 | +4.06% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,780 | +1.39% | 0 | - | 237 |
| snake_abs | 200,445 | +0.22% | 1 | 100% | 255 |
| snake_abs_conv | 200,256 | +0.13% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,857 | -0.57% | 19 | 42% | 3,269 |
| snake_viper_tick | 194,225 | -2.89% | 18 | 39% | 3,056 |
| snake_anaconda | 192,715 | -3.64% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,216 | -15.39% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,412 (-5.29%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,918 | +1.88% |
| snake_abs_exit_conv | +2,259 | +1.09% |
| random_hold | +922 | +0.44% |
| snake_anaconda | +827 | +0.43% |
| oracle | +698 | +0.33% |
| benchmark | +666 | +0.30% |
| intraweek | +326 | +0.16% |
| snake_abs_conv | +284 | +0.14% |
| snake_abs | +270 | +0.14% |
| unified | +57 | +0.03% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -32 | -0.01% |
| gold | -1,167 | -0.69% |
| benchmark_smallcap | -1,525 | -0.75% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,305 | -1.67% |
| snake_viper_wild | -3,410 | -1.69% |

Average per day so far: unified Rs +572, benchmark Rs +524, intramonth Rs +340, snake_abs_exit Rs +278, oracle Rs +270, random_hold Rs +253, snake_abs_exit_conv Rs +220, intraweek Rs +173, benchmark_smallcap Rs +65, snake_abs Rs +10, snake_abs_conv Rs +6, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -29, snake_viper_tick Rs -160, snake_anaconda Rs -173, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -655

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.