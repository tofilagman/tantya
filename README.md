# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-28T00:58 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 746 | 14 | 26% | -0.14 | -0.28 | -205.3 | 219.9 |
| 1h | 619 | 4 | 28% | -0.06 | -0.22 | -133.4 | 160.1 |
| 4h | 127 | 10 | 16% | -0.50 | -0.57 | -71.9 | 72.2 |
| Evidence strong | 85 | 2 | 19% | -0.24 | -0.44 | -37.5 | 49.8 |
| Evidence mixed | 264 | 3 | 31% | -0.09 | -0.24 | -62.5 | 66.7 |
| Evidence weak | 397 | 9 | 23% | -0.15 | -0.27 | -105.3 | 114.5 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2026-12-27T16:04 | HBARUSDT | 4h | short | 0.04763 | 0.0557654 | 0.0376800 | 3 | weak | open | — |
| 2026-12-27T16:04 | HBARUSDT | 1h | short | 0.04763 | 0.0488200 | 0.0449700 | 3 | weak | open | — |
| 2026-12-27T16:04 | AAVEUSDT | 1h | short | 95.75 | 96.1314 | 93.9858 | 1 | weak | stopped | -1.50 |
| 2026-12-27T16:04 | UNIUSDT | 4h | short | 4.65 | 4.79096 | 4.48200 | 4 | weak | open | — |
| 2026-12-27T16:04 | XLMUSDT | 4h | long | 0.1153 | 0.109132 | 0.126200 | 3 | weak | open | — |
| 2026-12-27T16:04 | LTCUSDT | 4h | short | 42.73 | 44.7239 | 40.2800 | C | weak | open | — |
| 2026-12-27T16:04 | LTCUSDT | 1h | short | 42.73 | 43.1329 | 42.0592 | 1 | mixed | target | +1.45 |
| 2026-12-27T16:04 | DOTUSDT | 4h | long | 0.54 | 0.454143 | 0.664000 | 3 | weak | open | — |
| 2026-12-27T16:04 | DOTUSDT | 1h | short | 0.54 | 0.550429 | 0.523000 | 3 | mixed | open | — |
| 2026-12-27T16:04 | AVAXUSDT | 4h | short | 5.797 | 7.27021 | 3.99300 | 3 | weak | open | — |
| 2026-12-27T16:04 | TRXUSDT | 4h | short | 0.2873 | 0.299071 | 0.273919 | 5 | strong | open | — |
| 2026-12-27T16:04 | DOGEUSDT | 1h | short | 0.04873 | 0.0490489 | 0.0483550 | B | mixed | stopped | -1.31 |
| 2026-12-27T16:04 | XRPUSDT | 4h | short | 0.8057 | 0.838671 | 0.717458 | 1 | mixed | open | — |
| 2026-12-27T16:04 | XRPUSDT | 1h | short | 0.8057 | 0.827018 | 0.776800 | 3 | weak | open | — |
| 2026-12-27T16:04 | BNBUSDT | 4h | short | 470.3 | 506.532 | 353.481 | 5 | strong | open | — |
| 2026-12-27T16:04 | ETHUSDT | 4h | short | 1600.98 | 1638.44 | 1389.33 | 1 | weak | open | — |
| 2026-12-27T16:04 | ETHUSDT | 1h | short | 1600.98 | 1608.78 | 1571.54 | 1 | weak | stopped | -1.41 |
| 2026-12-27T16:04 | BTCUSDT | 1h | short | 50005.25 | 50868.0 | 48211.4 | C | mixed | open | — |
| 2026-12-26T18:01 | HBARUSDT | 1h | long | 0.04649 | 0.0460118 | 0.0476917 | 1 | weak | stopped | -1.19 |
| 2026-12-26T18:01 | BCHUSDT | 1h | short | 185.5 | 189.350 | 181.300 | 3 | weak | stopped | -1.10 |
| 2026-12-26T18:01 | DOTUSDT | 1h | long | 0.54 | 0.529464 | 0.564136 | 1 | weak | stopped | -1.10 |
| 2026-12-26T18:01 | AVAXUSDT | 1h | long | 5.736 | 5.66529 | 5.95407 | 1 | mixed | stopped | -1.16 |
| 2026-12-26T18:01 | TRXUSDT | 1h | short | 0.2862 | 0.287489 | 0.280811 | 1 | mixed | stopped | -1.44 |
| 2026-12-26T18:01 | ADAUSDT | 1h | short | 0.1273 | 0.128875 | 0.124554 | 5 | mixed | target | +1.58 |
| 2026-12-26T18:01 | XRPUSDT | 1h | long | 0.8039 | 0.795971 | 0.813500 | C | weak | stopped | -1.20 |
| 2026-12-26T18:01 | SOLUSDT | 1h | short | 60.12 | 60.7639 | 59.0684 | 5 | mixed | stopped | -1.19 |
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

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
