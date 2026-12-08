# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-08T01:53 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 602 | 2 | 26% | -0.18 | -0.33 | -196.4 | 215.8 |
| 1h | 498 | 2 | 28% | -0.12 | -0.27 | -135.6 | 160.1 |
| 4h | 104 | 0 | 18% | -0.51 | -0.58 | -60.8 | 62.0 |
| Evidence strong | 74 | 0 | 19% | -0.34 | -0.55 | -40.5 | 49.8 |
| Evidence mixed | 204 | 1 | 31% | -0.11 | -0.26 | -53.3 | 63.6 |
| Evidence weak | 324 | 1 | 23% | -0.19 | -0.32 | -102.6 | 103.6 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2026-12-06T19:14 | HBARUSDT | 1h | long | 0.05068 | 0.0413396 | 0.0618000 | 3 | mixed | open | — |
| 2026-12-06T19:14 | AAVEUSDT | 1h | short | 83.61 | 86.7836 | 78.4350 | B | mixed | stopped | -1.05 |
| 2026-12-06T19:14 | SUIUSDT | 1h | long | 0.5875 | 0.582836 | 0.595500 | B | mixed | target | +1.46 |
| 2026-12-06T19:14 | XLMUSDT | 1h | short | 0.118 | 0.122986 | 0.111739 | A | strong | stopped | -1.05 |
| 2026-12-06T19:14 | LINKUSDT | 1h | short | 7.518 | 7.75521 | 7.27800 | B | mixed | stopped | -1.06 |
| 2026-12-06T19:14 | ADAUSDT | 1h | long | 0.1283 | 0.127225 | 0.129850 | B | mixed | stopped | -1.24 |
| 2026-12-06T19:14 | DOGEUSDT | 1h | short | 0.04916 | 0.0503907 | 0.0467914 | A | mixed | stopped | -1.08 |
| 2026-12-06T19:14 | XRPUSDT | 1h | short | 0.7683 | 0.792282 | 0.732605 | 1 | weak | stopped | -1.07 |
| 2026-12-06T19:14 | SOLUSDT | 1h | short | 61.6 | 63.5107 | 56.2020 | 1 | weak | open | — |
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
| 2026-12-06T10:16 | ETHUSDT | 1h | short | 1412.7 | 1424.47 | 1328.44 | B | mixed | stopped | -1.24 |
| 2026-12-06T10:16 | BTCUSDT | 1h | short | 44837.37 | 45335.6 | 42915.3 | B | mixed | stopped | -1.18 |
| 2026-12-05T19:14 | NEARUSDT | 1h | short | 2.746 | 2.86625 | 2.61866 | 1 | mixed | stopped | -1.05 |
| 2026-12-05T19:14 | XLMUSDT | 1h | short | 0.1088 | 0.121464 | 0.0861000 | 3 | weak | stopped | -1.02 |
| 2026-12-05T19:14 | BCHUSDT | 1h | long | 153.9 | 146.721 | 175.811 | A | mixed | target | +3.01 |
| 2026-12-05T19:14 | LTCUSDT | 1h | long | 31.86 | 30.6321 | 36.6881 | A | mixed | expired | +2.30 |
| 2026-12-05T19:14 | TRXUSDT | 1h | long | 0.2564 | 0.252896 | 0.261500 | C | mixed | target | +1.31 |
| 2026-12-03T18:07 | HBARUSDT | 1h | long | 0.05012 | 0.0458368 | 0.0565700 | C | mixed | stopped | -1.02 |
| 2026-12-03T18:07 | AAVEUSDT | 1h | short | 90.58 | 99.7489 | 79.6800 | 3 | mixed | target | +1.17 |
| 2026-12-03T18:07 | UNIUSDT | 1h | long | 4.469 | 4.15996 | 4.94900 | C | weak | stopped | -1.03 |
| 2026-12-03T18:07 | XLMUSDT | 1h | short | 0.1165 | 0.128479 | 0.103400 | 3 | mixed | target | +1.08 |
| 2026-12-03T18:07 | BCHUSDT | 1h | short | 204.3 | 221.018 | 183.700 | C | mixed | target | +1.21 |
| 2026-12-03T18:07 | AVAXUSDT | 1h | short | 6.19 | 6.78950 | 5.45100 | 3 | weak | target | +1.21 |
| 2026-12-03T18:07 | LINKUSDT | 1h | long | 8.563 | 8.06232 | 9.24300 | C | mixed | stopped | -1.03 |
| 2026-12-03T18:07 | DOGEUSDT | 1h | short | 0.05551 | 0.0609536 | 0.0494600 | 3 | mixed | target | +1.09 |
| 2026-12-03T18:07 | SOLUSDT | 1h | short | 67.77 | 75.0818 | 57.2000 | 3 | weak | target | +1.43 |
| 2026-12-03T18:07 | BNBUSDT | 1h | long | 512.82 | 494.613 | 543.560 | C | weak | stopped | -1.06 |
| 2026-12-03T18:07 | ETHUSDT | 1h | short | 1596.74 | 1744.11 | 1379.28 | 3 | weak | target | +1.46 |
| 2026-12-03T18:07 | BTCUSDT | 1h | long | 52640.85 | 50087.9 | 57004.8 | C | weak | stopped | -1.04 |
| 2026-12-02T16:04 | HBARUSDT | 4h | long | 0.05015 | 0.0493911 | 0.0536909 | 1 | weak | stopped | -1.13 |
| 2026-12-02T16:04 | HBARUSDT | 1h | long | 0.05015 | 0.0497868 | 0.0522263 | 1 | weak | stopped | -1.28 |
| 2026-12-02T16:04 | SUIUSDT | 4h | long | 0.6696 | 0.580761 | 0.759600 | C | mixed | stopped | -1.01 |
| 2026-12-02T16:04 | UNIUSDT | 1h | long | 4.852 | 4.48575 | 5.26400 | 3 | weak | stopped | -1.03 |
| 2026-12-02T16:04 | NEARUSDT | 1h | long | 3.11 | 3.03575 | 3.20750 | B | weak | target | +1.23 |
| 2026-12-02T16:04 | XLMUSDT | 1h | long | 0.1225 | 0.119371 | 0.129400 | 3 | weak | stopped | -1.08 |
| 2026-12-02T16:04 | DOTUSDT | 4h | long | 0.666 | 0.606464 | 0.842818 | A | mixed | stopped | -1.02 |
| 2026-12-02T16:04 | AVAXUSDT | 4h | long | 6.482 | 6.18586 | 6.85502 | 1 | mixed | stopped | -1.04 |
| 2026-12-02T16:04 | AVAXUSDT | 1h | long | 6.482 | 6.22457 | 6.89300 | 3 | weak | stopped | -1.05 |
| 2026-12-02T16:04 | LINKUSDT | 4h | long | 8.948 | 8.37314 | 10.1120 | 3 | weak | stopped | -1.03 |

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
