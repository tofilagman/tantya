# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-17T12:53 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 651 | 0 | 25% | -0.17 | -0.31 | -201.9 | 215.8 |
| 1h | 536 | 0 | 28% | -0.10 | -0.26 | -137.0 | 160.1 |
| 4h | 115 | 0 | 17% | -0.50 | -0.56 | -64.9 | 66.3 |
| Evidence strong | 77 | 0 | 19% | -0.31 | -0.51 | -39.0 | 49.8 |
| Evidence mixed | 231 | 0 | 30% | -0.12 | -0.27 | -61.3 | 64.3 |
| Evidence weak | 343 | 0 | 23% | -0.18 | -0.30 | -101.7 | 104.0 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2026-12-12T03:17 | XLMUSDT | 1h | short | 0.1218 | 0.127518 | 0.114800 | C | weak | stopped | -1.04 |
| 2026-12-12T03:17 | DOTUSDT | 1h | short | 0.543 | 0.562036 | 0.509000 | B | mixed | stopped | -1.06 |
| 2026-12-12T03:17 | SOLUSDT | 1h | long | 57.46 | 55.6354 | 59.6150 | B | mixed | expired | +0.19 |
| 2026-12-12T03:17 | BNBUSDT | 1h | short | 446.94 | 468.876 | 415.870 | 3 | weak | expired | +0.03 |
| 2026-12-12T03:17 | BTCUSDT | 1h | short | 47428.42 | 47887.1 | 46648.0 | B | mixed | stopped | -1.21 |
| 2026-12-11T09:09 | HBARUSDT | 1h | long | 0.04629 | 0.0458896 | 0.0475643 | 4 | mixed | stopped | -1.23 |
| 2026-12-11T09:09 | AAVEUSDT | 1h | long | 88.26 | 86.2921 | 90.2634 | A | mixed | target | +0.93 |
| 2026-12-11T09:09 | SUIUSDT | 1h | long | 0.5681 | 0.560832 | 0.595247 | 1 | mixed | expired | +2.17 |
| 2026-12-11T09:09 | UNIUSDT | 1h | long | 3.699 | 3.62621 | 3.94046 | 1 | weak | target | +3.21 |
| 2026-12-11T09:09 | NEARUSDT | 1h | long | 2.579 | 2.53207 | 2.66002 | A | mixed | stopped | -1.11 |
| 2026-12-11T09:09 | BCHUSDT | 1h | long | 179.6 | 148.425 | 223.000 | C | weak | expired | +0.17 |
| 2026-12-11T09:09 | LTCUSDT | 1h | short | 36.3 | 37.4107 | 34.1250 | B | mixed | stopped | -1.07 |
| 2026-12-11T09:09 | AVAXUSDT | 1h | long | 5.56 | 5.49554 | 5.73650 | B | mixed | target | +2.56 |
| 2026-12-11T09:09 | LINKUSDT | 1h | long | 7.015 | 6.93168 | 7.41967 | 1 | mixed | stopped | -1.17 |
| 2026-12-11T09:09 | ADAUSDT | 1h | long | 0.1242 | 0.122639 | 0.128400 | B | mixed | stopped | -1.16 |
| 2026-12-11T09:09 | DOGEUSDT | 1h | long | 0.04695 | 0.0413082 | 0.0561500 | C | weak | expired | +0.22 |
| 2026-12-11T09:09 | XRPUSDT | 1h | long | 0.7762 | 0.769175 | 0.803700 | B | mixed | stopped | -1.22 |
| 2026-12-11T09:09 | BTCUSDT | 1h | long | 46445.41 | 45970.9 | 48079.0 | A | mixed | stopped | -1.19 |
| 2026-12-09T11:16 | HBARUSDT | 1h | long | 0.04749 | 0.0467629 | 0.0496100 | B | mixed | stopped | -1.13 |
| 2026-12-09T11:16 | SUIUSDT | 1h | short | 0.5887 | 0.606696 | 0.567300 | 1 | weak | stopped | -1.07 |
| 2026-12-09T11:16 | DOTUSDT | 1h | long | 0.517 | 0.510286 | 0.530000 | B | weak | target | +1.78 |
| 2026-12-09T11:16 | SOLUSDT | 1h | short | 60.55 | 63.3225 | 56.2020 | 1 | weak | expired | +1.11 |
| 2026-12-09T11:16 | BNBUSDT | 1h | short | 449.1 | 470.781 | 423.080 | C | weak | expired | +0.33 |
| 2026-12-09T00:06 | HBARUSDT | 4h | long | 0.04766 | 0.0389164 | 0.0632600 | 3 | weak | expired | -0.28 |
| 2026-12-09T00:06 | HBARUSDT | 1h | long | 0.04766 | 0.0472200 | 0.0523522 | 1 | weak | stopped | -1.22 |
| 2026-12-09T00:06 | SUIUSDT | 4h | short | 0.5917 | 0.612768 | 0.551550 | B | mixed | stopped | -1.06 |
| 2026-12-09T00:06 | NEARUSDT | 4h | short | 2.938 | 3.61364 | 1.98500 | 3 | weak | expired | +0.94 |
| 2026-12-09T00:06 | XLMUSDT | 4h | short | 0.1218 | 0.128018 | 0.114458 | A | mixed | stopped | -1.04 |
| 2026-12-09T00:06 | BCHUSDT | 4h | short | 187.6 | 196.393 | 171.450 | B | mixed | expired | +0.40 |
| 2026-12-09T00:06 | AVAXUSDT | 4h | long | 5.683 | 4.93404 | 6.58912 | A | strong | expired | +0.25 |
| 2026-12-09T00:06 | AVAXUSDT | 1h | long | 5.683 | 5.19332 | 6.17600 | 3 | weak | expired | -0.11 |
| 2026-12-09T00:06 | LINKUSDT | 4h | long | 7.272 | 6.76946 | 8.16600 | C | weak | stopped | -1.03 |
| 2026-12-09T00:06 | ADAUSDT | 4h | short | 0.1276 | 0.155232 | 0.0890000 | 3 | mixed | expired | +0.09 |
| 2026-12-09T00:06 | XRPUSDT | 4h | long | 0.7899 | 0.754482 | 0.844824 | 5 | weak | stopped | -1.04 |
| 2026-12-09T00:06 | BNBUSDT | 4h | long | 446.8 | 399.269 | 501.590 | 3 | weak | expired | -0.27 |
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

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
