# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-05T01:45 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 576 | 0 | 26% | -0.17 | -0.31 | -179.4 | 215.8 |
| 1h | 472 | 0 | 29% | -0.09 | -0.25 | -118.6 | 160.1 |
| 4h | 104 | 0 | 18% | -0.51 | -0.58 | -60.8 | 62.0 |
| Evidence strong | 73 | 0 | 20% | -0.33 | -0.54 | -39.5 | 49.8 |
| Evidence mixed | 189 | 0 | 32% | -0.11 | -0.26 | -49.0 | 63.6 |
| Evidence weak | 314 | 0 | 24% | -0.17 | -0.29 | -91.0 | 103.6 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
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
| 2026-12-02T16:04 | DOGEUSDT | 4h | short | 0.05883 | 0.0614604 | 0.0546129 | 1 | mixed | target | +1.56 |
| 2026-12-02T16:04 | XRPUSDT | 1h | long | 0.9361 | 0.919014 | 0.974500 | C | weak | stopped | -1.11 |
| 2026-12-02T16:04 | SOLUSDT | 1h | long | 72.15 | 69.4493 | 76.1800 | 3 | weak | stopped | -1.05 |
| 2026-12-02T16:04 | BNBUSDT | 4h | short | 562.35 | 578.505 | 530.719 | 1 | weak | target | +1.89 |
| 2026-12-02T16:04 | ETHUSDT | 4h | long | 1666.16 | 1586.64 | 1752.69 | 1 | mixed | stopped | -1.04 |
| 2026-12-02T16:04 | BTCUSDT | 4h | long | 59626.38 | 57345.8 | 62032.2 | 1 | mixed | stopped | -1.05 |
| 2026-12-02T16:04 | BTCUSDT | 1h | long | 59621.44 | 57648.6 | 62851.3 | 3 | weak | stopped | -1.06 |
| 2026-12-01T19:07 | AAVEUSDT | 1h | short | 98.83 | 99.7514 | 95.4258 | A | strong | target | +3.48 |
| 2026-12-01T19:07 | SUIUSDT | 1h | short | 0.6869 | 0.693721 | 0.656619 | 1 | weak | target | +4.24 |
| 2026-12-01T19:07 | UNIUSDT | 1h | short | 4.968 | 5.05554 | 4.82800 | C | mixed | target | +1.49 |
| 2026-12-01T19:07 | NEARUSDT | 1h | short | 3.321 | 3.38211 | 3.17173 | A | strong | target | +2.34 |
| 2026-12-01T19:07 | BCHUSDT | 1h | short | 215.0 | 219.814 | 209.121 | 1 | strong | target | +1.13 |
| 2026-12-01T19:07 | LTCUSDT | 1h | short | 43.6 | 44.5686 | 42.0400 | 3 | weak | target | +1.52 |
| 2026-12-01T19:07 | DOTUSDT | 1h | short | 0.682 | 0.687357 | 0.664136 | A | strong | target | +3.08 |
| 2026-12-01T19:07 | TRXUSDT | 1h | short | 0.2891 | 0.300896 | 0.277100 | 3 | mixed | expired | +0.55 |
| 2026-12-01T19:07 | ADAUSDT | 1h | short | 0.1516 | 0.152868 | 0.148127 | A | mixed | target | +2.50 |
| 2026-12-01T19:07 | DOGEUSDT | 1h | short | 0.05935 | 0.0610771 | 0.0571400 | C | mixed | target | +1.21 |
| 2026-12-01T19:07 | SOLUSDT | 1h | short | 73.87 | 74.5686 | 72.3500 | C | weak | target | +1.97 |
| 2026-12-01T19:07 | BTCUSDT | 1h | short | 60790.01 | 61751.3 | 59808.2 | C | mixed | target | +0.90 |
| 2026-11-29T19:11 | AAVEUSDT | 1h | short | 93.52 | 98.4382 | 85.6300 | 3 | weak | stopped | -1.04 |
| 2026-11-29T19:11 | SUIUSDT | 1h | short | 0.6661 | 0.675557 | 0.653850 | B | weak | target | +1.16 |
| 2026-11-29T19:11 | UNIUSDT | 1h | short | 4.764 | 4.93418 | 4.39700 | 3 | weak | stopped | -1.06 |
| 2026-11-29T19:11 | XLMUSDT | 1h | short | 0.1242 | 0.128257 | 0.116900 | 3 | weak | expired | -0.58 |
| 2026-11-29T19:11 | LTCUSDT | 1h | short | 44.33 | 44.8139 | 43.6850 | B | weak | target | +1.15 |
| 2026-11-29T19:11 | DOTUSDT | 1h | short | 0.645 | 0.654321 | 0.621808 | 5 | strong | target | +2.35 |
| 2026-11-29T19:11 | AVAXUSDT | 1h | short | 6.528 | 6.85586 | 5.99300 | 3 | weak | expired | -0.34 |
| 2026-11-29T19:11 | TRXUSDT | 1h | short | 0.2992 | 0.302232 | 0.293526 | 5 | mixed | target | +1.68 |
| 2026-11-29T19:11 | DOGEUSDT | 1h | short | 0.05832 | 0.0590239 | 0.0570150 | B | weak | target | +1.69 |

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
