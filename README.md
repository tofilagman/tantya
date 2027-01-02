# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2027-01-02T13:31 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 798 | 13 | 28% | -0.09 | -0.23 | -182.5 | 219.9 |
| 1h | 663 | 2 | 30% | -0.02 | -0.17 | -114.2 | 160.1 |
| 4h | 135 | 11 | 18% | -0.44 | -0.51 | -68.3 | 72.0 |
| Evidence strong | 91 | 2 | 22% | -0.13 | -0.34 | -31.1 | 49.8 |
| Evidence mixed | 280 | 1 | 31% | -0.09 | -0.23 | -63.9 | 66.7 |
| Evidence weak | 427 | 10 | 26% | -0.08 | -0.20 | -87.4 | 114.5 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2027-01-01T17:18 | NEARUSDT | 1h | short | 2.722 | 2.75739 | 2.47988 | A | strong | target | +6.69 |
| 2027-01-01T17:18 | XLMUSDT | 1h | short | 0.1084 | 0.112443 | 0.101600 | 3 | weak | open | — |
| 2027-01-01T17:18 | BCHUSDT | 1h | short | 185.5 | 193.893 | 174.100 | C | mixed | open | — |
| 2027-01-01T17:18 | AVAXUSDT | 1h | short | 5.7 | 5.86550 | 5.31100 | 3 | weak | target | +2.28 |
| 2027-01-01T17:18 | TRXUSDT | 1h | long | 0.287 | 0.281957 | 0.292600 | C | mixed | stopped | -1.11 |
| 2027-01-01T17:18 | XRPUSDT | 1h | short | 0.7541 | 0.754714 | 0.739900 | C | weak | stopped | -3.46 |
| 2027-01-01T17:18 | SOLUSDT | 1h | short | 61.14 | 61.4143 | 59.9300 | C | weak | target | +3.97 |
| 2027-01-01T17:18 | BTCUSDT | 1h | short | 49321.4 | 49391.0 | 48937.0 | B | strong | stopped | -2.42 |
| 2027-01-01T08:08 | SUIUSDT | 4h | long | 0.5552 | 0.523825 | 0.589183 | 1 | mixed | stopped | -1.03 |
| 2027-01-01T08:08 | SUIUSDT | 1h | short | 0.5552 | 0.578500 | 0.519800 | 3 | weak | target | +1.47 |
| 2027-01-01T08:08 | UNIUSDT | 4h | long | 4.818 | 4.41961 | 5.32000 | 3 | weak | open | — |
| 2027-01-01T08:08 | LTCUSDT | 1h | long | 39.66 | 38.9196 | 42.2200 | C | weak | stopped | -1.11 |
| 2027-01-01T08:08 | DOTUSDT | 1h | short | 0.533 | 0.558286 | 0.496000 | C | weak | target | +1.42 |
| 2027-01-01T08:08 | LINKUSDT | 4h | long | 7.441 | 6.62075 | 8.70700 | 3 | weak | open | — |
| 2027-01-01T08:08 | ADAUSDT | 1h | long | 0.126 | 0.120439 | 0.133800 | C | mixed | stopped | -1.04 |
| 2027-01-01T08:08 | DOGEUSDT | 1h | long | 0.04649 | 0.0452225 | 0.0487900 | C | mixed | stopped | -1.07 |
| 2027-01-01T08:08 | XRPUSDT | 1h | short | 0.7437 | 0.746129 | 0.740950 | B | strong | stopped | -1.61 |
| 2027-01-01T08:08 | SOLUSDT | 4h | short | 60.2 | 63.7146 | 56.2287 | 1 | weak | open | — |
| 2027-01-01T08:08 | SOLUSDT | 1h | short | 60.2 | 60.4639 | 59.5122 | 1 | mixed | stopped | -1.46 |
| 2027-01-01T08:08 | BNBUSDT | 1h | long | 463.3 | 457.814 | 468.800 | C | weak | stopped | -1.17 |
| 2027-01-01T08:08 | ETHUSDT | 4h | long | 1601.18 | 1506.15 | 1715.52 | 3 | weak | open | — |
| 2027-01-01T08:08 | ETHUSDT | 1h | short | 1601.18 | 1664.79 | 1528.67 | C | mixed | target | +1.09 |
| 2027-01-01T08:08 | BTCUSDT | 1h | long | 49398.12 | 48960.3 | 50078.0 | A | mixed | stopped | -1.22 |
| 2026-12-30T22:00 | AAVEUSDT | 1h | long | 93.66 | 88.7643 | 98.8000 | C | mixed | target | +1.01 |
| 2026-12-30T22:00 | SUIUSDT | 1h | long | 0.5401 | 0.528082 | 0.553154 | 1 | weak | target | +1.00 |
| 2026-12-30T22:00 | NEARUSDT | 1h | short | 2.529 | 2.57993 | 2.36802 | A | mixed | stopped | -1.10 |
| 2026-12-30T22:00 | XLMUSDT | 1h | long | 0.1071 | 0.105439 | 0.109200 | 2 | weak | target | +1.13 |
| 2026-12-30T22:00 | BCHUSDT | 1h | short | 182.3 | 187.968 | 175.700 | C | mixed | stopped | -1.07 |
| 2026-12-30T22:00 | DOTUSDT | 1h | short | 0.525 | 0.551464 | 0.497000 | C | mixed | stopped | -1.04 |
| 2026-12-30T22:00 | TRXUSDT | 1h | short | 0.287 | 0.287989 | 0.281900 | C | weak | stopped | -1.58 |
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

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
