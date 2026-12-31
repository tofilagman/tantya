# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-31T10:40 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 779 | 9 | 27% | -0.10 | -0.24 | -183.7 | 219.9 |
| 1h | 646 | 1 | 30% | -0.03 | -0.18 | -113.9 | 160.1 |
| 4h | 133 | 8 | 18% | -0.46 | -0.53 | -69.9 | 71.9 |
| Evidence strong | 88 | 2 | 21% | -0.19 | -0.38 | -33.8 | 49.8 |
| Evidence mixed | 272 | 1 | 31% | -0.08 | -0.22 | -60.7 | 66.7 |
| Evidence weak | 419 | 6 | 26% | -0.09 | -0.21 | -89.3 | 114.5 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2026-12-30T22:00 | AAVEUSDT | 1h | long | 93.66 | 88.7643 | 98.8000 | C | mixed | target | +1.01 |
| 2026-12-30T22:00 | SUIUSDT | 1h | long | 0.5401 | 0.528082 | 0.553154 | 1 | weak | target | +1.00 |
| 2026-12-30T22:00 | NEARUSDT | 1h | short | 2.529 | 2.57993 | 2.36802 | A | mixed | stopped | -1.10 |
| 2026-12-30T22:00 | XLMUSDT | 1h | long | 0.1071 | 0.105439 | 0.109200 | 2 | weak | target | +1.13 |
| 2026-12-30T22:00 | BCHUSDT | 1h | short | 182.3 | 187.968 | 175.700 | C | mixed | stopped | -1.07 |
| 2026-12-30T22:00 | DOTUSDT | 1h | short | 0.525 | 0.551464 | 0.497000 | C | mixed | stopped | -1.04 |
| 2026-12-30T22:00 | TRXUSDT | 1h | short | 0.287 | 0.287989 | 0.281900 | C | weak | open | — |
| 2026-12-30T22:00 | ADAUSDT | 1h | long | 0.1235 | 0.120386 | 0.127400 | C | weak | target | +1.17 |
| 2026-12-30T22:00 | DOGEUSDT | 1h | long | 0.04593 | 0.0451618 | 0.0476720 | A | strong | target | +2.15 |
| 2026-12-30T22:00 | XRPUSDT | 1h | long | 0.7467 | 0.736807 | 0.775241 | A | strong | target | +2.73 |
| 2026-12-30T22:00 | ETHUSDT | 1h | short | 1567.37 | 1605.72 | 1528.18 | C | mixed | stopped | -1.08 |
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
| 2026-12-27T16:04 | ETHUSDT | 4h | short | 1600.98 | 1638.44 | 1389.33 | 1 | weak | stopped | -1.09 |
| 2026-12-27T16:04 | ETHUSDT | 1h | short | 1600.98 | 1608.78 | 1571.54 | 1 | weak | stopped | -1.41 |
| 2026-12-27T16:04 | BTCUSDT | 1h | short | 50005.25 | 50868.0 | 48211.4 | C | mixed | target | +1.97 |
| 2026-12-26T18:01 | HBARUSDT | 1h | long | 0.04649 | 0.0460118 | 0.0476917 | 1 | weak | stopped | -1.19 |
| 2026-12-26T18:01 | BCHUSDT | 1h | short | 185.5 | 189.350 | 181.300 | 3 | weak | stopped | -1.10 |
| 2026-12-26T18:01 | DOTUSDT | 1h | long | 0.54 | 0.529464 | 0.564136 | 1 | weak | stopped | -1.10 |
| 2026-12-26T18:01 | AVAXUSDT | 1h | long | 5.736 | 5.66529 | 5.95407 | 1 | mixed | stopped | -1.16 |

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
