# Tantya public track record

Every setup the Tantya Elliott Wave engine produces on 20 Binance pairs (1h, 4h), logged automatically by a scheduled GitHub Action when it appears and settled later. Nothing is chosen by hand and nothing is deleted: the [commit history](https://github.com/tofilagman/tantya/commits/track-record) shows each signal was published before its outcome.

Rules: enter at the price when the signal is published; stop beyond the invalidation level (+½ ATR); take profit at TP1; a candle touching both counts as the stop; closed at market after 50 candles. Net R deducts 0.1% taker fees on entry and exit. Not financial advice — an out-of-sample test before launch found **no edge** after fees.

Updated 2026-12-01T19:07 UTC · since 2026-10-12

| | Closed | Open | Hit rate | Avg R | Avg net R | Total net R | Max DD (R) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **All** | 527 | 20 | 24% | -0.22 | -0.37 | -193.5 | 215.8 |
| 1h | 436 | 16 | 26% | -0.15 | -0.32 | -137.8 | 160.1 |
| 4h | 91 | 4 | 17% | -0.54 | -0.61 | -55.7 | 55.7 |
| Evidence strong | 67 | 6 | 15% | -0.49 | -0.71 | -47.5 | 49.8 |
| Evidence mixed | 171 | 6 | 29% | -0.15 | -0.31 | -53.5 | 63.6 |
| Evidence weak | 289 | 8 | 23% | -0.19 | -0.32 | -92.5 | 103.6 |

## Latest signals

| Published (UTC) | Pair | TF | Side | Entry | Stop | TP1 | Wave | Evidence | Status | Net R |
|---|---|---|---|---:|---:|---:|---|---|---|---:|
| 2026-12-01T19:07 | AAVEUSDT | 1h | short | 98.83 | 99.7514 | 95.4258 | A | strong | open | — |
| 2026-12-01T19:07 | SUIUSDT | 1h | short | 0.6869 | 0.693721 | 0.656619 | 1 | weak | open | — |
| 2026-12-01T19:07 | UNIUSDT | 1h | short | 4.968 | 5.05554 | 4.82800 | C | mixed | open | — |
| 2026-12-01T19:07 | NEARUSDT | 1h | short | 3.321 | 3.38211 | 3.17173 | A | strong | open | — |
| 2026-12-01T19:07 | BCHUSDT | 1h | short | 215.0 | 219.814 | 209.121 | 1 | strong | open | — |
| 2026-12-01T19:07 | LTCUSDT | 1h | short | 43.6 | 44.5686 | 42.0400 | 3 | weak | open | — |
| 2026-12-01T19:07 | DOTUSDT | 1h | short | 0.682 | 0.687357 | 0.664136 | A | strong | open | — |
| 2026-12-01T19:07 | TRXUSDT | 1h | short | 0.2891 | 0.300896 | 0.277100 | 3 | mixed | open | — |
| 2026-12-01T19:07 | ADAUSDT | 1h | short | 0.1516 | 0.152868 | 0.148127 | A | mixed | open | — |
| 2026-12-01T19:07 | DOGEUSDT | 1h | short | 0.05935 | 0.0610771 | 0.0571400 | C | mixed | open | — |
| 2026-12-01T19:07 | SOLUSDT | 1h | short | 73.87 | 74.5686 | 72.3500 | C | weak | open | — |
| 2026-12-01T19:07 | BTCUSDT | 1h | short | 60790.01 | 61751.3 | 59808.2 | C | mixed | open | — |
| 2026-11-29T19:11 | AAVEUSDT | 1h | short | 93.52 | 98.4382 | 85.6300 | 3 | weak | stopped | -1.04 |
| 2026-11-29T19:11 | SUIUSDT | 1h | short | 0.6661 | 0.675557 | 0.653850 | B | weak | target | +1.16 |
| 2026-11-29T19:11 | UNIUSDT | 1h | short | 4.764 | 4.93418 | 4.39700 | 3 | weak | stopped | -1.06 |
| 2026-11-29T19:11 | XLMUSDT | 1h | short | 0.1242 | 0.128257 | 0.116900 | 3 | weak | open | — |
| 2026-11-29T19:11 | LTCUSDT | 1h | short | 44.33 | 44.8139 | 43.6850 | B | weak | target | +1.15 |
| 2026-11-29T19:11 | DOTUSDT | 1h | short | 0.645 | 0.654321 | 0.621808 | 5 | strong | target | +2.35 |
| 2026-11-29T19:11 | AVAXUSDT | 1h | short | 6.528 | 6.85586 | 5.99300 | 3 | weak | open | — |
| 2026-11-29T19:11 | TRXUSDT | 1h | short | 0.2992 | 0.302232 | 0.293526 | 5 | mixed | target | +1.68 |
| 2026-11-29T19:11 | DOGEUSDT | 1h | short | 0.05832 | 0.0590239 | 0.0570150 | B | weak | target | +1.69 |
| 2026-11-29T19:11 | XRPUSDT | 1h | short | 0.9503 | 0.991704 | 0.883200 | 3 | weak | open | — |
| 2026-11-29T19:11 | SOLUSDT | 1h | short | 72.66 | 73.2857 | 71.0050 | B | weak | target | +2.42 |
| 2026-11-29T19:11 | BNBUSDT | 1h | short | 559.89 | 570.405 | 534.810 | C | weak | open | — |
| 2026-11-29T10:15 | SUIUSDT | 1h | long | 0.6406 | 0.635025 | 0.646964 | 4 | mixed | target | +0.91 |
| 2026-11-29T10:15 | XLMUSDT | 1h | long | 0.1206 | 0.120200 | 0.122276 | 4 | weak | stopped | -1.60 |
| 2026-11-29T10:15 | AVAXUSDT | 1h | long | 6.296 | 6.27932 | 6.39021 | 4 | weak | stopped | -1.75 |
| 2026-11-29T10:15 | SOLUSDT | 1h | long | 69.55 | 69.0468 | 70.5797 | A | mixed | target | +1.77 |
| 2026-11-27T21:13 | HBARUSDT | 1h | long | 0.05402 | 0.0482693 | 0.0604400 | C | weak | expired | -0.48 |
| 2026-11-27T21:13 | UNIUSDT | 1h | short | 4.834 | 4.96589 | 4.58000 | C | mixed | target | +1.85 |
| 2026-11-27T21:13 | NEARUSDT | 1h | short | 3.046 | 3.19132 | 2.83300 | 3 | weak | expired | +0.93 |
| 2026-11-27T21:13 | BCHUSDT | 1h | long | 206.9 | 189.471 | 231.200 | 3 | weak | expired | +0.11 |
| 2026-11-27T21:13 | LINKUSDT | 1h | long | 9.365 | 8.41139 | 10.3540 | 3 | weak | expired | -0.34 |
| 2026-11-27T21:13 | ADAUSDT | 1h | long | 0.1493 | 0.134725 | 0.164000 | 3 | weak | expired | -0.52 |
| 2026-11-27T21:13 | ETHUSDT | 1h | short | 1667.55 | 1764.35 | 1566.41 | 3 | mixed | expired | +0.26 |
| 2026-11-27T21:13 | BTCUSDT | 1h | short | 59859.84 | 62544.5 | 57103.1 | C | mixed | expired | +0.13 |
| 2026-11-27T12:05 | SUIUSDT | 1h | short | 0.688 | 0.696193 | 0.644278 | 1 | weak | target | +5.17 |
| 2026-11-27T12:05 | UNIUSDT | 4h | short | 4.894 | 5.38286 | 3.98500 | 3 | weak | open | — |
| 2026-11-27T12:05 | UNIUSDT | 1h | short | 4.894 | 4.96232 | 4.78264 | A | mixed | target | +1.49 |
| 2026-11-27T12:05 | BCHUSDT | 1h | long | 210.6 | 203.036 | 226.300 | 3 | weak | stopped | -1.05 |
| 2026-11-27T12:05 | LTCUSDT | 1h | short | 44.56 | 45.0632 | 41.1844 | 1 | mixed | stopped | -1.18 |
| 2026-11-27T12:05 | TRXUSDT | 1h | short | 0.3048 | 0.312868 | 0.295700 | 3 | weak | expired | +0.72 |
| 2026-11-27T12:05 | DOGEUSDT | 1h | short | 0.05877 | 0.0591814 | 0.0583146 | 4 | weak | target | +0.82 |
| 2026-11-27T12:05 | BNBUSDT | 1h | short | 563.57 | 570.019 | 542.604 | 1 | mixed | target | +3.08 |
| 2026-11-27T12:05 | ETHUSDT | 1h | long | 1722.93 | 1703.15 | 1743.77 | 5 | strong | stopped | -1.17 |
| 2026-11-26T00:16 | AAVEUSDT | 1h | short | 97.12 | 107.157 | 79.5400 | C | weak | expired | +0.13 |
| 2026-11-26T00:16 | XLMUSDT | 4h | long | 0.1303 | 0.118079 | 0.155188 | A | strong | open | — |
| 2026-11-26T00:16 | XLMUSDT | 1h | short | 0.1303 | 0.139311 | 0.110200 | 3 | weak | expired | +0.34 |
| 2026-11-26T00:16 | LTCUSDT | 1h | short | 43.34 | 43.9750 | 38.6400 | C | weak | stopped | -1.14 |
| 2026-11-26T00:16 | DOTUSDT | 1h | short | 0.669 | 0.727821 | 0.565000 | 3 | weak | expired | +0.01 |

All signals: [signals.json](signals.json) · totals: [summary.json](summary.json)
