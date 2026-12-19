# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-19T18:20 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 674 | 22 | 25% | -0.19 | -0.32 | -217.6 | 218.7 |
| 1h | 555 | 14 | 27% | -0.11 | -0.27 | -148.5 | 160.1 |
| 4h | 119 | 8 | 16% | -0.52 | -0.58 | -69.1 | 69.1 |
| Evidence strong | 79 | 1 | 19% | -0.33 | -0.52 | -41.2 | 49.8 |
| Evidence mixed | 238 | 5 | 30% | -0.12 | -0.26 | -63.0 | 64.3 |
| Evidence weak | 357 | 16 | 23% | -0.20 | -0.32 | -113.4 | 114.3 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2026-12-19T13:09 | UNIUSDT | 1h | short | 4.467 | 4.53650 | 4.37673 | 4 | mixed | open | — |
| 2026-12-19T13:09 | XLMUSDT | 1h | long | 0.1202 | 0.113571 | 0.127500 | C | mixed | open | — |
| 2026-12-19T13:09 | BCHUSDT | 1h | short | 185.0 | 189.711 | 178.170 | 1 | weak | open | — |
| 2026-12-19T13:09 | LTCUSDT | 1h | short | 43.18 | 44.1168 | 41.2806 | 1 | weak | open | — |
| 2026-12-19T13:09 | DOTUSDT | 1h | long | 0.594 | 0.579000 | 0.610000 | 3 | mixed | open | — |
| 2026-12-19T13:09 | TRXUSDT | 1h | short | 0.2833 | 0.283882 | 0.275807 | A | strong | open | — |
| 2026-12-19T06:08 | AAVEUSDT | 1h | long | 96.26 | 95.3529 | 98.0200 | B | strong | stopped | -1.21 |
| 2026-12-19T06:08 | BCHUSDT | 1h | short | 186.5 | 188.786 | 177.750 | 1 | weak | stopped | -1.16 |
| 2026-12-19T06:08 | LINKUSDT | 1h | short | 8.003 | 8.14311 | 7.83168 | A | mixed | target | +1.11 |
| 2026-12-19T06:08 | ADAUSDT | 1h | short | 0.1357 | 0.136711 | 0.134508 | 4 | weak | target | +0.91 |
| 2026-12-19T06:08 | SOLUSDT | 1h | short | 60.19 | 60.8414 | 59.0454 | 4 | weak | open | — |
| 2026-12-18T21:06 | AAVEUSDT | 1h | long | 94.37 | 93.6007 | 96.4485 | 5 | mixed | target | +2.45 |
| 2026-12-18T21:06 | UNIUSDT | 1h | short | 4.27 | 4.31368 | 4.15832 | A | weak | stopped | -1.20 |
| 2026-12-18T21:06 | TRXUSDT | 1h | short | 0.2818 | 0.282543 | 0.279481 | 1 | weak | stopped | -1.76 |
| 2026-12-18T16:12 | HBARUSDT | 4h | short | 0.04676 | 0.0487946 | 0.0438784 | 5 | mixed | stopped | -1.05 |
| 2026-12-18T16:12 | HBARUSDT | 1h | long | 0.04676 | 0.0436189 | 0.0504400 | 3 | weak | open | — |
| 2026-12-18T16:12 | AAVEUSDT | 1h | short | 93.78 | 95.4561 | 90.2100 | C | weak | stopped | -1.11 |
| 2026-12-18T16:12 | UNIUSDT | 4h | short | 4.117 | 4.41964 | 3.58975 | 5 | strong | stopped | -1.03 |
| 2026-12-18T16:12 | XLMUSDT | 4h | long | 0.1162 | 0.0938964 | 0.144500 | 3 | weak | open | — |
| 2026-12-18T16:12 | BCHUSDT | 4h | long | 176.2 | 147.154 | 215.900 | 3 | weak | open | — |
| 2026-12-18T16:12 | BCHUSDT | 1h | short | 176.2 | 181.764 | 168.100 | 3 | weak | stopped | -1.06 |
| 2026-12-18T16:12 | DOTUSDT | 4h | short | 0.577 | 0.601393 | 0.526500 | B | mixed | open | — |
| 2026-12-18T16:12 | DOTUSDT | 1h | short | 0.577 | 0.589679 | 0.556000 | C | mixed | stopped | -1.09 |
| 2026-12-18T16:12 | AVAXUSDT | 4h | short | 5.972 | 6.14096 | 5.53900 | B | mixed | stopped | -1.07 |
| 2026-12-18T16:12 | LINKUSDT | 4h | short | 7.712 | 9.81596 | 4.77400 | C | weak | open | — |
| 2026-12-18T16:12 | LINKUSDT | 1h | short | 7.712 | 7.82732 | 7.58795 | 1 | weak | stopped | -1.13 |
| 2026-12-18T16:12 | ADAUSDT | 4h | short | 0.129 | 0.133071 | 0.118460 | 1 | weak | stopped | -1.06 |
| 2026-12-18T16:12 | ADAUSDT | 1h | short | 0.129 | 0.131471 | 0.123900 | C | weak | stopped | -1.11 |
| 2026-12-18T16:12 | DOGEUSDT | 4h | short | 0.04671 | 0.0614136 | 0.0318100 | 3 | weak | open | — |
| 2026-12-18T16:12 | XRPUSDT | 4h | short | 0.7641 | 0.843036 | 0.673100 | C | weak | open | — |
| 2026-12-18T16:12 | XRPUSDT | 1h | long | 0.7641 | 0.711268 | 0.825400 | 3 | weak | open | — |
| 2026-12-18T16:12 | SOLUSDT | 1h | short | 56.12 | 58.9418 | 52.4800 | 3 | weak | stopped | -1.04 |
| 2026-12-18T16:12 | BNBUSDT | 4h | short | 439.2 | 471.305 | 396.910 | 3 | weak | open | — |
| 2026-12-18T16:12 | ETHUSDT | 4h | short | 1488.26 | 1867.24 | 939.870 | 3 | weak | open | — |
| 2026-12-18T16:12 | ETHUSDT | 1h | short | 1488.26 | 1518.30 | 1404.00 | C | weak | stopped | -1.10 |
| 2026-12-18T02:12 | SUIUSDT | 1h | long | 0.5668 | 0.508529 | 0.626400 | C | mixed | open | — |
| 2026-12-18T02:12 | NEARUSDT | 1h | long | 2.25 | 2.10000 | 2.47700 | 3 | weak | open | — |
| 2026-12-18T02:12 | BCHUSDT | 1h | long | 180.4 | 171.939 | 192.900 | C | weak | stopped | -1.04 |
| 2026-12-18T02:12 | LTCUSDT | 1h | short | 41.09 | 43.2754 | 38.8100 | C | mixed | stopped | -1.04 |
| 2026-12-18T02:12 | AVAXUSDT | 1h | short | 5.957 | 6.10929 | 5.79600 | 3 | weak | stopped | -1.08 |
| 2026-12-18T02:12 | LINKUSDT | 1h | short | 7.563 | 7.72461 | 7.35600 | C | mixed | stopped | -1.09 |
| 2026-12-18T02:12 | ADAUSDT | 1h | short | 0.1294 | 0.132379 | 0.125500 | C | weak | target | +1.22 |
| 2026-12-18T02:12 | DOGEUSDT | 1h | long | 0.04608 | 0.0422693 | 0.0507900 | 3 | weak | open | — |
| 2026-12-18T02:12 | BNBUSDT | 1h | long | 436.8 | 413.829 | 465.190 | 3 | weak | open | — |
| 2026-12-18T02:12 | BTCUSDT | 1h | long | 45015.02 | 42210.5 | 48513.2 | 3 | weak | open | — |
| 2026-12-12T03:17 | XLMUSDT | 1h | short | 0.1218 | 0.127518 | 0.114800 | C | weak | stopped | -1.04 |
| 2026-12-12T03:17 | DOTUSDT | 1h | short | 0.543 | 0.562036 | 0.509000 | B | mixed | stopped | -1.06 |
| 2026-12-12T03:17 | SOLUSDT | 1h | long | 57.46 | 55.6354 | 59.6150 | B | mixed | expired | +0.19 |
| 2026-12-12T03:17 | BNBUSDT | 1h | short | 446.94 | 468.876 | 415.870 | 3 | weak | expired | +0.03 |
| 2026-12-12T03:17 | BTCUSDT | 1h | short | 47428.42 | 47887.1 | 46648.0 | B | mixed | stopped | -1.21 |

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
