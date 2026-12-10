# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-10T17:59 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 620 | 13 | 26% | -0.18 | -0.32 | -198.1 | 215.8 |
| 1h | 514 | 4 | 28% | -0.11 | -0.26 | -135.2 | 160.1 |
| 4h | 106 | 9 | 17% | -0.52 | -0.59 | -62.9 | 62.9 |
| Evidence strong | 76 | 1 | 19% | -0.32 | -0.52 | -39.2 | 49.8 |
| Evidence mixed | 214 | 4 | 31% | -0.11 | -0.26 | -55.0 | 63.6 |
| Evidence weak | 330 | 8 | 23% | -0.19 | -0.31 | -103.9 | 103.9 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2026-12-09T11:16 | HBARUSDT | 1h | long | 0.04749 | 0.0467629 | 0.0496100 | B | mixed | open | — |
| 2026-12-09T11:16 | SUIUSDT | 1h | short | 0.5887 | 0.606696 | 0.567300 | 1 | weak | stopped | -1.07 |
| 2026-12-09T11:16 | DOTUSDT | 1h | long | 0.517 | 0.510286 | 0.530000 | B | weak | target | +1.78 |
| 2026-12-09T11:16 | SOLUSDT | 1h | short | 60.55 | 63.3225 | 56.2020 | 1 | weak | open | — |
| 2026-12-09T11:16 | BNBUSDT | 1h | short | 449.1 | 470.781 | 423.080 | C | weak | open | — |
| 2026-12-09T00:06 | HBARUSDT | 4h | long | 0.04766 | 0.0389164 | 0.0632600 | 3 | weak | open | — |
| 2026-12-09T00:06 | HBARUSDT | 1h | long | 0.04766 | 0.0472200 | 0.0523522 | 1 | weak | stopped | -1.22 |
| 2026-12-09T00:06 | SUIUSDT | 4h | short | 0.5917 | 0.612768 | 0.551550 | B | mixed | stopped | -1.06 |
| 2026-12-09T00:06 | NEARUSDT | 4h | short | 2.938 | 3.61364 | 1.98500 | 3 | weak | open | — |
| 2026-12-09T00:06 | XLMUSDT | 4h | short | 0.1218 | 0.128018 | 0.114458 | A | mixed | open | — |
| 2026-12-09T00:06 | BCHUSDT | 4h | short | 187.6 | 196.393 | 171.450 | B | mixed | open | — |
| 2026-12-09T00:06 | AVAXUSDT | 4h | long | 5.683 | 4.93404 | 6.58912 | A | strong | open | — |
| 2026-12-09T00:06 | AVAXUSDT | 1h | long | 5.683 | 5.19332 | 6.17600 | 3 | weak | open | — |
| 2026-12-09T00:06 | LINKUSDT | 4h | long | 7.272 | 6.76946 | 8.16600 | C | weak | open | — |
| 2026-12-09T00:06 | ADAUSDT | 4h | short | 0.1276 | 0.155232 | 0.0890000 | 3 | mixed | open | — |
| 2026-12-09T00:06 | XRPUSDT | 4h | long | 0.7899 | 0.754482 | 0.844824 | 5 | weak | open | — |
| 2026-12-09T00:06 | BNBUSDT | 4h | long | 446.8 | 399.269 | 501.590 | 3 | weak | open | — |
| 2026-12-09T00:06 | BTCUSDT | 4h | short | 47398.21 | 49397.4 | 44799.9 | B | mixed | stopped | -1.05 |
| 2026-12-08T13:07 | AAVEUSDT | 1h | short | 94.08 | 94.6393 | 82.4150 | B | weak | stopped | -1.34 |
| 2026-12-08T13:07 | XLMUSDT | 1h | short | 0.1237 | 0.127143 | 0.114458 | A | strong | expired | +1.29 |
| 2026-12-08T13:07 | BCHUSDT | 1h | short | 186.9 | 194.871 | 171.450 | B | mixed | expired | +0.42 |
| 2026-12-08T13:07 | LTCUSDT | 1h | short | 35.72 | 36.3786 | 34.4701 | A | mixed | target | +1.79 |
| 2026-12-08T13:07 | DOTUSDT | 1h | short | 0.537 | 0.550214 | 0.513766 | A | mixed | target | +1.68 |
| 2026-12-08T13:07 | LINKUSDT | 1h | long | 7.505 | 6.87546 | 8.19000 | 3 | weak | expired | -0.30 |
| 2026-12-08T13:07 | DOGEUSDT | 1h | short | 0.04903 | 0.0510393 | 0.0461850 | B | mixed | stopped | -1.05 |
| 2026-12-08T13:07 | XRPUSDT | 1h | long | 0.8003 | 0.760493 | 0.844824 | 5 | strong | expired | +0.00 |
| 2026-12-08T13:07 | BNBUSDT | 1h | long | 446.44 | 442.295 | 456.490 | B | mixed | stopped | -1.21 |
| 2026-12-08T13:07 | ETHUSDT | 1h | long | 1446.95 | 1235.75 | 1698.95 | C | mixed | expired | +0.06 |
| 2026-12-08T13:07 | BTCUSDT | 1h | short | 47471.13 | 49022.7 | 44799.9 | B | mixed | stopped | -1.06 |
| 2026-12-06T19:14 | HBARUSDT | 1h | long | 0.05068 | 0.0413396 | 0.0618000 | 3 | mixed | expired | -0.24 |
| 2026-12-06T19:14 | AAVEUSDT | 1h | short | 83.61 | 86.7836 | 78.4350 | B | mixed | stopped | -1.05 |
| 2026-12-06T19:14 | SUIUSDT | 1h | long | 0.5875 | 0.582836 | 0.595500 | B | mixed | target | +1.46 |
| 2026-12-06T19:14 | XLMUSDT | 1h | short | 0.118 | 0.122986 | 0.111739 | A | strong | stopped | -1.05 |
| 2026-12-06T19:14 | LINKUSDT | 1h | short | 7.518 | 7.75521 | 7.27800 | B | mixed | stopped | -1.06 |
| 2026-12-06T19:14 | ADAUSDT | 1h | long | 0.1283 | 0.127225 | 0.129850 | B | mixed | stopped | -1.24 |
| 2026-12-06T19:14 | DOGEUSDT | 1h | short | 0.04916 | 0.0503907 | 0.0467914 | A | mixed | stopped | -1.08 |
| 2026-12-06T19:14 | XRPUSDT | 1h | short | 0.7683 | 0.792282 | 0.732605 | 1 | weak | stopped | -1.07 |
| 2026-12-06T19:14 | SOLUSDT | 1h | short | 61.6 | 63.5107 | 56.2020 | 1 | weak | expired | +0.81 |
| 2026-12-06T19:14 | ETHUSDT | 1h | short | 1444.44 | 1476.22 | 1353.97 | B | mixed | stopped | -1.09 |
| 2026-12-06T19:14 | BTCUSDT | 1h | short | 46099.0 | 47730.0 | 44073.6 | B | mixed | stopped | -1.06 |
| 2026-12-06T10:16 | AAVEUSDT | 1h | short | 79.75 | 80.2704 | 75.2650 | B | weak | stopped | -1.31 |
| 2026-12-06T10:16 | NEARUSDT | 1h | short | 2.868 | 2.92536 | 2.65113 | 1 | weak | stopped | -1.10 |
| 2026-12-06T10:16 | DOTUSDT | 1h | short | 0.516 | 0.520929 | 0.488500 | B | weak | stopped | -1.21 |
| 2026-12-06T10:16 | AVAXUSDT | 1h | short | 5.503 | 5.56075 | 5.26750 | B | mixed | stopped | -1.19 |
| 2026-12-06T10:16 | LINKUSDT | 1h | short | 7.425 | 7.54496 | 7.17850 | B | mixed | stopped | -1.12 |
| 2026-12-06T10:16 | ADAUSDT | 1h | short | 0.1235 | 0.125346 | 0.115786 | 1 | weak | stopped | -1.13 |
| 2026-12-06T10:16 | DOGEUSDT | 1h | short | 0.04653 | 0.0470125 | 0.0441100 | B | weak | stopped | -1.19 |
| 2026-12-06T10:16 | XRPUSDT | 1h | short | 0.7472 | 0.769129 | 0.688100 | C | weak | stopped | -1.07 |
| 2026-12-06T10:16 | SOLUSDT | 1h | short | 59.66 | 60.2804 | 55.6100 | 1 | weak | stopped | -1.19 |
| 2026-12-06T10:16 | BNBUSDT | 1h | short | 443.87 | 446.922 | 438.085 | 4 | weak | stopped | -1.29 |

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
