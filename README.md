# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-25T19:46 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 728 | 6 | 26% | -0.13 | -0.27 | -195.0 | 219.9 |
| 1h | 607 | 0 | 28% | -0.06 | -0.20 | -123.8 | 160.1 |
| 4h | 121 | 6 | 16% | -0.52 | -0.59 | -71.2 | 71.2 |
| Evidence strong | 85 | 0 | 19% | -0.24 | -0.44 | -37.5 | 49.8 |
| Evidence mixed | 258 | 0 | 30% | -0.09 | -0.23 | -60.4 | 66.7 |
| Evidence weak | 385 | 6 | 24% | -0.13 | -0.25 | -97.1 | 114.5 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2026-12-24T03:12 | UNIUSDT | 1h | short | 4.392 | 4.58550 | 4.06100 | 3 | weak | stopped | -1.05 |
| 2026-12-23T17:12 | NEARUSDT | 1h | long | 2.158 | 2.01664 | 2.39400 | C | weak | expired | +0.45 |
| 2026-12-23T17:12 | LTCUSDT | 1h | short | 42.14 | 43.8911 | 39.7500 | 3 | weak | expired | +0.01 |
| 2026-12-23T17:12 | BNBUSDT | 1h | long | 449.9 | 434.621 | 481.100 | C | weak | expired | +1.00 |
| 2026-12-23T02:14 | HBARUSDT | 1h | long | 0.04567 | 0.0434739 | 0.0494000 | C | mixed | expired | +1.01 |
| 2026-12-23T02:14 | AAVEUSDT | 1h | long | 90.36 | 87.8864 | 97.9700 | C | weak | expired | +1.55 |
| 2026-12-23T02:14 | SUIUSDT | 1h | long | 0.5601 | 0.539864 | 0.612400 | C | mixed | expired | +1.11 |
| 2026-12-23T02:14 | UNIUSDT | 1h | long | 4.253 | 4.21418 | 4.47904 | 1 | mixed | stopped | -1.22 |
| 2026-12-23T02:14 | XLMUSDT | 1h | long | 0.1137 | 0.109293 | 0.121600 | C | mixed | target | +1.74 |
| 2026-12-23T02:14 | BCHUSDT | 1h | long | 180.3 | 173.736 | 195.800 | 3 | weak | expired | +0.55 |
| 2026-12-23T02:14 | DOTUSDT | 1h | long | 0.543 | 0.514036 | 0.604000 | C | mixed | expired | +0.58 |
| 2026-12-23T02:14 | AVAXUSDT | 1h | long | 5.708 | 5.49339 | 6.38900 | C | mixed | expired | +1.13 |
| 2026-12-23T02:14 | LINKUSDT | 1h | long | 7.667 | 7.42346 | 8.32200 | 3 | weak | expired | +0.93 |
| 2026-12-23T02:14 | TRXUSDT | 1h | short | 0.2837 | 0.284618 | 0.282755 | 4 | mixed | stopped | -1.62 |
| 2026-12-23T02:14 | ADAUSDT | 1h | long | 0.1262 | 0.119904 | 0.159300 | C | mixed | expired | +0.77 |
| 2026-12-23T02:14 | DOGEUSDT | 1h | long | 0.04964 | 0.0462664 | 0.0555500 | C | strong | expired | +0.11 |
| 2026-12-23T02:14 | XRPUSDT | 1h | long | 0.7641 | 0.730293 | 0.831200 | 3 | weak | expired | +1.33 |
| 2026-12-23T02:14 | SOLUSDT | 1h | long | 58.5 | 56.0046 | 64.7000 | 3 | weak | expired | +1.15 |
| 2026-12-23T02:14 | BNBUSDT | 1h | long | 451.1 | 445.139 | 460.449 | 5 | mixed | stopped | -1.15 |
| 2026-12-23T02:14 | ETHUSDT | 1h | long | 1513.26 | 1435.74 | 1655.30 | C | strong | expired | +0.63 |
| 2026-12-23T02:14 | BTCUSDT | 1h | long | 46955.08 | 44291.1 | 52041.2 | 3 | weak | expired | +0.87 |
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

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
