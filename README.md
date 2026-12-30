# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-30T16:48 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 768 | 9 | 27% | -0.11 | -0.24 | -187.5 | 219.9 |
| 1h | 636 | 0 | 29% | -0.04 | -0.19 | -118.8 | 160.1 |
| 4h | 132 | 9 | 18% | -0.46 | -0.52 | -68.8 | 71.9 |
| Evidence strong | 86 | 2 | 19% | -0.25 | -0.45 | -38.7 | 49.8 |
| Evidence mixed | 267 | 1 | 31% | -0.07 | -0.21 | -57.4 | 66.7 |
| Evidence weak | 415 | 6 | 25% | -0.10 | -0.22 | -91.5 | 114.5 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2026-12-28T08:00 | HBARUSDT | 1h | long | 0.04476 | 0.0443361 | 0.0466085 | 1 | weak | target | +4.14 |
| 2026-12-28T08:00 | AAVEUSDT | 1h | long | 91.06 | 90.1357 | 92.1320 | 4 | weak | target | +0.96 |
| 2026-12-28T08:00 | NEARUSDT | 4h | long | 2.093 | 2.00457 | 2.36300 | C | weak | target | +3.00 |
| 2026-12-28T08:00 | XLMUSDT | 1h | long | 0.1108 | 0.109889 | 0.111910 | 4 | weak | stopped | -1.24 |
| 2026-12-28T08:00 | BCHUSDT | 4h | long | 179.8 | 147.850 | 215.900 | 3 | weak | open | — |
| 2026-12-28T08:00 | BCHUSDT | 1h | long | 179.8 | 177.879 | 183.231 | A | mixed | target | +1.60 |
| 2026-12-28T08:00 | LTCUSDT | 1h | long | 40.69 | 40.1761 | 41.6850 | 2 | weak | stopped | -1.16 |
| 2026-12-28T08:00 | DOTUSDT | 1h | long | 0.515 | 0.505643 | 0.527000 | C | weak | target | +1.17 |
| 2026-12-28T08:00 | AVAXUSDT | 1h | long | 5.541 | 5.47925 | 5.74155 | A | strong | stopped | -1.18 |
| 2026-12-28T08:00 | LINKUSDT | 4h | long | 7.463 | 7.36204 | 7.84686 | 1 | weak | stopped | -1.15 |
| 2026-12-28T08:00 | LINKUSDT | 1h | long | 7.463 | 7.38521 | 7.84686 | 1 | weak | stopped | -1.19 |
| 2026-12-28T08:00 | TRXUSDT | 1h | long | 0.285 | 0.281657 | 0.290700 | 3 | weak | expired | +0.13 |
| 2026-12-28T08:00 | DOGEUSDT | 4h | long | 0.04704 | 0.0421911 | 0.0566800 | 3 | weak | open | — |
| 2026-12-28T08:00 | DOGEUSDT | 1h | long | 0.04704 | 0.0464261 | 0.0481300 | C | weak | stopped | -1.15 |
| 2026-12-28T08:00 | BNBUSDT | 1h | long | 453.8 | 449.864 | 466.679 | 1 | weak | expired | +1.34 |
| 2026-12-28T08:00 | ETHUSDT | 1h | long | 1530.73 | 1514.35 | 1586.03 | 1 | weak | target | +3.19 |
| 2026-12-28T08:00 | BTCUSDT | 1h | long | 47996.56 | 47457.3 | 49547.9 | 1 | weak | expired | +1.04 |
| 2026-12-27T16:04 | HBARUSDT | 4h | short | 0.04763 | 0.0557654 | 0.0376800 | 3 | weak | open | — |
| 2026-12-27T16:04 | HBARUSDT | 1h | short | 0.04763 | 0.0488200 | 0.0449700 | 3 | weak | target | +2.16 |
| 2026-12-27T16:04 | AAVEUSDT | 1h | short | 95.75 | 96.1314 | 93.9858 | 1 | weak | stopped | -1.50 |
| 2026-12-27T16:04 | UNIUSDT | 4h | short | 4.65 | 4.79096 | 4.48200 | 4 | weak | target | +1.13 |
| 2026-12-27T16:04 | XLMUSDT | 4h | long | 0.1153 | 0.109132 | 0.126200 | 3 | weak | stopped | -1.04 |
| 2026-12-27T16:04 | LTCUSDT | 4h | short | 42.73 | 44.7239 | 40.2800 | C | weak | target | +1.19 |
| 2026-12-27T16:04 | LTCUSDT | 1h | short | 42.73 | 43.1329 | 42.0592 | 1 | mixed | target | +1.45 |
| 2026-12-27T16:04 | DOTUSDT | 4h | long | 0.54 | 0.454143 | 0.664000 | 3 | weak | open | — |
| 2026-12-27T16:04 | DOTUSDT | 1h | short | 0.54 | 0.550429 | 0.523000 | 3 | mixed | target | +1.53 |
| 2026-12-27T16:04 | AVAXUSDT | 4h | short | 5.797 | 7.27021 | 3.99300 | 3 | weak | open | — |
| 2026-12-27T16:04 | TRXUSDT | 4h | short | 0.2873 | 0.299071 | 0.273919 | 5 | strong | open | — |
| 2026-12-27T16:04 | DOGEUSDT | 1h | short | 0.04873 | 0.0490489 | 0.0483550 | B | mixed | stopped | -1.31 |
| 2026-12-27T16:04 | XRPUSDT | 4h | short | 0.8057 | 0.838671 | 0.717458 | 1 | mixed | open | — |
| 2026-12-27T16:04 | XRPUSDT | 1h | short | 0.8057 | 0.827018 | 0.776800 | 3 | weak | target | +1.28 |
| 2026-12-27T16:04 | BNBUSDT | 4h | short | 470.3 | 506.532 | 353.481 | 5 | strong | open | — |
| 2026-12-27T16:04 | ETHUSDT | 4h | short | 1600.98 | 1638.44 | 1389.33 | 1 | weak | open | — |
| 2026-12-27T16:04 | ETHUSDT | 1h | short | 1600.98 | 1608.78 | 1571.54 | 1 | weak | stopped | -1.41 |
| 2026-12-27T16:04 | BTCUSDT | 1h | short | 50005.25 | 50868.0 | 48211.4 | C | mixed | target | +1.97 |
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

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
