# Akamai five-build JMeter results

Five builds, five profiles, two repetitions per build and profile. Normal and soak latency uses the hold period. Spike latency uses the peak phase; the stability gate compares base and recovery.

| Profile | Build | p95 median [range], ms | p99 median, ms | Requests/s | Error % | Drift %, median | Repetitions passing |
|---|---|---:|---:|---:|---:|---:|---:|
| p50 | baseline | 179.0 [177, 181] | 339.0 | 195.565 | 0.0 | — | 2/2 |
| p50 | gpt55 | 21.5 [21, 22] | 34.5 | 218.284 | 0.0 | — | 2/2 |
| p50 | luna | 131.0 [117, 145] | 249.5 | 200.887 | 0.0 | — | 2/2 |
| p50 | terra | 121.0 [101, 141] | 228.5 | 202.993 | 0.0 | — | 2/2 |
| p50 | sol | 114.0 [100, 128] | 213.0 | 203.99 | 0.0 | — | 2/2 |
| p100 | baseline | 727.5 [708, 747] | 1207.0 | 284.231 | 0.0 | — | 0/2 |
| p100 | gpt55 | 41.5 [37, 46] | 81.0 | 426.536 | 0.0 | — | 2/2 |
| p100 | luna | 645.5 [633, 658] | 1071.0 | 285.528 | 0.0 | — | 0/2 |
| p100 | terra | 593.0 [581, 605] | 996.5 | 297.644 | 0.0 | — | 0/2 |
| p100 | sol | 592.0 [591, 593] | 974.5 | 296.982 | 0.0 | — | 0/2 |
| p500 | baseline | 5374.0 [5260, 5488] | 7029.0 | 241.591 | 0.0 | — | 0/2 |
| p500 | gpt55 | 1687.0 [1685, 1689] | 1929.0 | 665.928 | 0.0 | — | 0/2 |
| p500 | luna | 4496.5 [4492, 4501] | 6581.5 | 262.914 | 0.0 | — | 0/2 |
| p500 | terra | 4406.5 [4391, 4422] | 6492.0 | 270.868 | 0.0 | — | 0/2 |
| p500 | sol | 4375.0 [4306, 4444] | 6509.5 | 270.676 | 0.0 | — | 0/2 |
| soak | baseline | 797.0 [776, 818] | 1350.5 | 273.752 | 0.0 | 7.308 | 2/2 |
| soak | gpt55 | 55.5 [54, 57] | 109.0 | 420.739 | 0.0 | 56.111 | 0/2 |
| soak | luna | 712.0 [703, 721] | 1179.5 | 274.307 | 0.0 | 20.206 | 1/2 |
| soak | terra | 686.5 [683, 690] | 1148.0 | 282.249 | 0.0 | 20.909 | 1/2 |
| soak | sol | 660.0 [632, 688] | 1096.0 | 286.86 | 0.0 | 13.958 | 1/2 |
| spike | baseline | 5136.5 [5127, 5146] | 6750.0 | 250.023 | 0.0 | 9.993 | 2/2 |
| spike | gpt55 | 1517.0 [1503, 1531] | 1696.0 | 717.882 | 0.0 | 3.971 | 2/2 |
| spike | luna | 4338.5 [4311, 4366] | 6376.5 | 271.095 | 0.0 | 14.665 | 2/2 |
| spike | terra | 4308.5 [4298, 4319] | 6280.0 | 276.593 | 0.0 | 16.952 | 2/2 |
| spike | sol | 4281.5 [4238, 4325] | 6332.0 | 276.278 | 0.0 | 9.014 | 2/2 |

The raw per-repetition scores, endpoint metrics, and paired differences against the baseline and GPT‑5.5 are in [the comparison JSON](comparison.json).
