# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-22T21:54 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 706 | 7 | 26% | -0.15 | -0.29 | -203.9 | 219.9 |
| 1h | 586 | 0 | 28% | -0.08 | -0.23 | -133.7 | 160.1 |
| 4h | 120 | 7 | 16% | -0.52 | -0.58 | -70.2 | 70.2 |
| Evidence strong | 83 | 0 | 19% | -0.26 | -0.46 | -38.2 | 49.8 |
| Evidence mixed | 249 | 0 | 31% | -0.11 | -0.25 | -62.8 | 64.3 |
| Evidence weak | 374 | 7 | 24% | -0.15 | -0.28 | -102.9 | 114.5 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2026-12-20T22:19 | UNIUSDT | 1h | long | 4.414 | 4.36293 | 4.50400 | B | weak | stopped | -1.17 |
| 2026-12-20T22:19 | XRPUSDT | 1h | long | 0.7797 | 0.770486 | 0.791837 | 1 | weak | stopped | -1.17 |
| 2026-12-20T22:19 | BNBUSDT | 1h | short | 450.9 | 459.136 | 442.500 | C | strong | target | +0.91 |
| 2026-12-20T18:17 | HBARUSDT | 1h | long | 0.04752 | 0.0467407 | 0.0483320 | 1 | weak | stopped | -1.12 |
| 2026-12-20T18:17 | SOLUSDT | 1h | long | 60.05 | 58.3661 | 63.0602 | 5 | strong | stopped | -1.07 |
| 2026-12-20T18:17 | BTCUSDT | 1h | short | 46738.59 | 47661.3 | 44405.9 | 1 | weak | expired | +1.30 |
| 2026-12-20T13:13 | SUIUSDT | 1h | short | 0.6035 | 0.627043 | 0.579400 | C | mixed | target | +0.97 |
| 2026-12-20T13:13 | LINKUSDT | 1h | short | 8.026 | 8.10925 | 7.65600 | C | weak | target | +4.26 |
| 2026-12-20T13:13 | BTCUSDT | 1h | short | 47144.0 | 47602.1 | 46614.2 | 4 | mixed | target | +0.95 |
| 2026-12-20T06:12 | NEARUSDT | 1h | short | 2.398 | 2.47818 | 2.31700 | C | mixed | target | +0.95 |
| 2026-12-20T06:12 | AVAXUSDT | 1h | short | 6.015 | 6.06986 | 5.93156 | 5 | mixed | stopped | -1.22 |
| 2026-12-20T06:12 | DOGEUSDT | 1h | long | 0.04966 | 0.0478082 | 0.0522796 | 5 | strong | stopped | -1.05 |
| 2026-12-19T22:03 | AAVEUSDT | 1h | long | 95.99 | 90.5811 | 103.470 | 3 | weak | stopped | -1.03 |
| 2026-12-19T22:03 | LTCUSDT | 1h | short | 43.79 | 44.5186 | 41.4372 | 1 | weak | target | +3.11 |
| 2026-12-19T22:03 | AVAXUSDT | 1h | short | 6.133 | 6.23632 | 5.98400 | C | mixed | target | +1.32 |
| 2026-12-19T22:03 | ADAUSDT | 1h | short | 0.1337 | 0.137029 | 0.129600 | 3 | weak | target | +1.15 |
| 2026-12-19T22:03 | ETHUSDT | 1h | short | 1555.33 | 1596.81 | 1507.32 | C | mixed | target | +1.08 |
| 2026-12-19T13:09 | UNIUSDT | 1h | short | 4.467 | 4.53650 | 4.37673 | 4 | mixed | stopped | -1.13 |
| 2026-12-19T13:09 | XLMUSDT | 1h | long | 0.1202 | 0.113571 | 0.127500 | C | mixed | stopped | -1.04 |
| 2026-12-19T13:09 | BCHUSDT | 1h | short | 185.0 | 189.711 | 178.170 | 1 | weak | target | +1.37 |
| 2026-12-19T13:09 | LTCUSDT | 1h | short | 43.18 | 44.1168 | 41.2806 | 1 | weak | stopped | -1.09 |
| 2026-12-19T13:09 | DOTUSDT | 1h | long | 0.594 | 0.579000 | 0.610000 | 3 | mixed | stopped | -1.08 |
| 2026-12-19T13:09 | TRXUSDT | 1h | short | 0.2833 | 0.283882 | 0.275807 | A | strong | expired | +4.19 |
| 2026-12-19T06:08 | AAVEUSDT | 1h | long | 96.26 | 95.3529 | 98.0200 | B | strong | stopped | -1.21 |
| 2026-12-19T06:08 | BCHUSDT | 1h | short | 186.5 | 188.786 | 177.750 | 1 | weak | stopped | -1.16 |
| 2026-12-19T06:08 | LINKUSDT | 1h | short | 8.003 | 8.14311 | 7.83168 | A | mixed | target | +1.11 |
| 2026-12-19T06:08 | ADAUSDT | 1h | short | 0.1357 | 0.136711 | 0.134508 | 4 | weak | target | +0.91 |
| 2026-12-19T06:08 | SOLUSDT | 1h | short | 60.19 | 60.8414 | 59.0454 | 4 | weak | target | +1.57 |
| 2026-12-18T21:06 | AAVEUSDT | 1h | long | 94.37 | 93.6007 | 96.4485 | 5 | mixed | target | +2.45 |
| 2026-12-18T21:06 | UNIUSDT | 1h | short | 4.27 | 4.31368 | 4.15832 | A | weak | stopped | -1.20 |
| 2026-12-18T21:06 | TRXUSDT | 1h | short | 0.2818 | 0.282543 | 0.279481 | 1 | weak | stopped | -1.76 |
| 2026-12-18T16:12 | HBARUSDT | 4h | short | 0.04676 | 0.0487946 | 0.0438784 | 5 | mixed | stopped | -1.05 |
| 2026-12-18T16:12 | HBARUSDT | 1h | long | 0.04676 | 0.0436189 | 0.0504400 | 3 | weak | expired | +0.20 |
| 2026-12-18T16:12 | AAVEUSDT | 1h | short | 93.78 | 95.4561 | 90.2100 | C | weak | stopped | -1.11 |
| 2026-12-18T16:12 | UNIUSDT | 4h | short | 4.117 | 4.41964 | 3.58975 | 5 | strong | stopped | -1.03 |
| 2026-12-18T16:12 | XLMUSDT | 4h | long | 0.1162 | 0.0938964 | 0.144500 | 3 | weak | open | — |
| 2026-12-18T16:12 | BCHUSDT | 4h | long | 176.2 | 147.154 | 215.900 | 3 | weak | open | — |
| 2026-12-18T16:12 | BCHUSDT | 1h | short | 176.2 | 181.764 | 168.100 | 3 | weak | stopped | -1.06 |
| 2026-12-18T16:12 | DOTUSDT | 4h | short | 0.577 | 0.601393 | 0.526500 | B | mixed | stopped | -1.05 |
| 2026-12-18T16:12 | DOTUSDT | 1h | short | 0.577 | 0.589679 | 0.556000 | C | mixed | stopped | -1.09 |
| 2026-12-18T16:12 | AVAXUSDT | 4h | short | 5.972 | 6.14096 | 5.53900 | B | mixed | stopped | -1.07 |
| 2026-12-18T16:12 | LINKUSDT | 4h | short | 7.712 | 9.81596 | 4.77400 | C | weak | open | — |
| 2026-12-18T16:12 | LINKUSDT | 1h | short | 7.712 | 7.82732 | 7.58795 | 1 | weak | stopped | -1.13 |
| 2026-12-18T16:12 | ADAUSDT | 4h | short | 0.129 | 0.133071 | 0.118460 | 1 | weak | stopped | -1.06 |
| 2026-12-18T16:12 | ADAUSDT | 1h | short | 0.129 | 0.131471 | 0.123900 | C | weak | stopped | -1.11 |
| 2026-12-18T16:12 | DOGEUSDT | 4h | short | 0.04671 | 0.0614136 | 0.0318100 | 3 | weak | open | — |
| 2026-12-18T16:12 | XRPUSDT | 4h | short | 0.7641 | 0.843036 | 0.673100 | C | weak | open | — |
| 2026-12-18T16:12 | XRPUSDT | 1h | long | 0.7641 | 0.711268 | 0.825400 | 3 | weak | expired | +0.39 |
| 2026-12-18T16:12 | SOLUSDT | 1h | short | 56.12 | 58.9418 | 52.4800 | 3 | weak | stopped | -1.04 |
| 2026-12-18T16:12 | BNBUSDT | 4h | short | 439.2 | 471.305 | 396.910 | 3 | weak | open | — |

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
