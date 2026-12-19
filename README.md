# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-19T00:28 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 662 | 23 | 25% | -0.18 | -0.31 | -208.1 | 215.8 |
| 1h | 546 | 12 | 27% | -0.11 | -0.26 | -142.2 | 160.1 |
| 4h | 116 | 11 | 17% | -0.50 | -0.57 | -65.9 | 66.3 |
| Evidence strong | 78 | 0 | 19% | -0.32 | -0.51 | -40.0 | 49.8 |
| Evidence mixed | 234 | 5 | 30% | -0.12 | -0.26 | -61.0 | 64.3 |
| Evidence weak | 350 | 18 | 23% | -0.19 | -0.31 | -107.1 | 107.1 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2026-12-18T21:06 | AAVEUSDT | 1h | long | 94.37 | 93.6007 | 96.4485 | 5 | mixed | target | +2.45 |
| 2026-12-18T21:06 | UNIUSDT | 1h | short | 4.27 | 4.31368 | 4.15832 | A | weak | stopped | -1.20 |
| 2026-12-18T21:06 | TRXUSDT | 1h | short | 0.2818 | 0.282543 | 0.279481 | 1 | weak | open | — |
| 2026-12-18T16:12 | HBARUSDT | 4h | short | 0.04676 | 0.0487946 | 0.0438784 | 5 | mixed | open | — |
| 2026-12-18T16:12 | HBARUSDT | 1h | long | 0.04676 | 0.0436189 | 0.0504400 | 3 | weak | open | — |
| 2026-12-18T16:12 | AAVEUSDT | 1h | short | 93.78 | 95.4561 | 90.2100 | C | weak | stopped | -1.11 |
| 2026-12-18T16:12 | UNIUSDT | 4h | short | 4.117 | 4.41964 | 3.58975 | 5 | strong | stopped | -1.03 |
| 2026-12-18T16:12 | XLMUSDT | 4h | long | 0.1162 | 0.0938964 | 0.144500 | 3 | weak | open | — |
| 2026-12-18T16:12 | BCHUSDT | 4h | long | 176.2 | 147.154 | 215.900 | 3 | weak | open | — |
| 2026-12-18T16:12 | BCHUSDT | 1h | short | 176.2 | 181.764 | 168.100 | 3 | weak | open | — |
| 2026-12-18T16:12 | DOTUSDT | 4h | short | 0.577 | 0.601393 | 0.526500 | B | mixed | open | — |
| 2026-12-18T16:12 | DOTUSDT | 1h | short | 0.577 | 0.589679 | 0.556000 | C | mixed | stopped | -1.09 |
| 2026-12-18T16:12 | AVAXUSDT | 4h | short | 5.972 | 6.14096 | 5.53900 | B | mixed | open | — |
| 2026-12-18T16:12 | LINKUSDT | 4h | short | 7.712 | 9.81596 | 4.77400 | C | weak | open | — |
| 2026-12-18T16:12 | LINKUSDT | 1h | short | 7.712 | 7.82732 | 7.58795 | 1 | weak | stopped | -1.13 |
| 2026-12-18T16:12 | ADAUSDT | 4h | short | 0.129 | 0.133071 | 0.118460 | 1 | weak | open | — |
| 2026-12-18T16:12 | ADAUSDT | 1h | short | 0.129 | 0.131471 | 0.123900 | C | weak | stopped | -1.11 |
| 2026-12-18T16:12 | DOGEUSDT | 4h | short | 0.04671 | 0.0614136 | 0.0318100 | 3 | weak | open | — |
| 2026-12-18T16:12 | XRPUSDT | 4h | short | 0.7641 | 0.843036 | 0.673100 | C | weak | open | — |
| 2026-12-18T16:12 | XRPUSDT | 1h | long | 0.7641 | 0.711268 | 0.825400 | 3 | weak | open | — |
| 2026-12-18T16:12 | SOLUSDT | 1h | short | 56.12 | 58.9418 | 52.4800 | 3 | weak | open | — |
| 2026-12-18T16:12 | BNBUSDT | 4h | short | 439.2 | 471.305 | 396.910 | 3 | weak | open | — |
| 2026-12-18T16:12 | ETHUSDT | 4h | short | 1488.26 | 1867.24 | 939.870 | 3 | weak | open | — |
| 2026-12-18T16:12 | ETHUSDT | 1h | short | 1488.26 | 1518.30 | 1404.00 | C | weak | stopped | -1.10 |
| 2026-12-18T02:12 | SUIUSDT | 1h | long | 0.5668 | 0.508529 | 0.626400 | C | mixed | open | — |
| 2026-12-18T02:12 | NEARUSDT | 1h | long | 2.25 | 2.10000 | 2.47700 | 3 | weak | open | — |
| 2026-12-18T02:12 | BCHUSDT | 1h | long | 180.4 | 171.939 | 192.900 | C | weak | stopped | -1.04 |
| 2026-12-18T02:12 | LTCUSDT | 1h | short | 41.09 | 43.2754 | 38.8100 | C | mixed | open | — |
| 2026-12-18T02:12 | AVAXUSDT | 1h | short | 5.957 | 6.10929 | 5.79600 | 3 | weak | open | — |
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

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
