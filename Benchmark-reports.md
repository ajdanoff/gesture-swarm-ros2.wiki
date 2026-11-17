# Benchmark reports

## Original benchmark

# ASL Webcam Benchmark Report — Original

Generated: `2026-11-17T14:36:08.812896+00:00`

This report evaluates YOLO11n ASL gesture detectors on a held-out
`original` webcam benchmark using symbol-based matching.

A prediction is counted as a true positive only when its decoded symbol
matches the ground-truth symbol and its IoU with the matching
ground-truth box is at least `0.45`.

## Evaluation configuration

| Setting | Value |
|---|---|
| Benchmark | `original` |
| Evaluator commit | [`37b08f2`](ajdanoff/asl-gesture-recognition/commit/37b08f283f9e73564d8cfa5010cbc3464426a2a5) |
| Confidence threshold | `0.25` |
| IoU threshold | `0.45` |
| Matching rule | Symbol matching |
| Generated at | `2026-11-17T14:36:08.812896+00:00` |

## Aggregate results

| Model | Evaluation domain | In-domain ground truth | True positives | Recall | Background images | Background false positives |
|---|---|---:|---:|---:|---:|---:|
| Unified | `0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, Z` | 36 | 16 | 44.44% | 1 | 0 |
| Digits | `0, 1, 2, 3, 4, 5, 6, 7, 8, 9` | 10 | 6 | 60.00% | 1 | 0 |
| Letters | `A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, Z` | 26 | 10 | 38.46% | 1 | 0 |

## Per-class results

### Unified model

Model: [`ajdanoff/asl-unified-webcam-yolo11n-mp`](ajdanoff/asl-unified-webcam-yolo11n-mp)

| Class | Ground truth | True positives | Recall |
|---|---:|---:|---:|
| `0` | 1 | 0 | 0.00% |
| `1` | 1 | 0 | 0.00% |
| `2` | 1 | 1 | 100.00% |
| `3` | 1 | 1 | 100.00% |
| `4` | 1 | 1 | 100.00% |
| `5` | 1 | 1 | 100.00% |
| `6` | 1 | 1 | 100.00% |
| `7` | 1 | 0 | 0.00% |
| `8` | 1 | 1 | 100.00% |
| `9` | 1 | 1 | 100.00% |
| `A` | 1 | 0 | 0.00% |
| `B` | 1 | 0 | 0.00% |
| `C` | 1 | 0 | 0.00% |
| `D` | 1 | 0 | 0.00% |
| `E` | 1 | 1 | 100.00% |
| `F` | 1 | 0 | 0.00% |
| `G` | 1 | 0 | 0.00% |
| `H` | 1 | 1 | 100.00% |
| `I` | 1 | 1 | 100.00% |
| `J` | 1 | 0 | 0.00% |
| `K` | 1 | 0 | 0.00% |
| `L` | 1 | 1 | 100.00% |
| `M` | 1 | 0 | 0.00% |
| `N` | 1 | 0 | 0.00% |
| `O` | 1 | 0 | 0.00% |
| `P` | 1 | 1 | 100.00% |
| `Q` | 1 | 0 | 0.00% |
| `R` | 1 | 0 | 0.00% |
| `S` | 1 | 1 | 100.00% |
| `T` | 1 | 1 | 100.00% |
| `U` | 1 | 0 | 0.00% |
| `V` | 1 | 0 | 0.00% |
| `W` | 1 | 0 | 0.00% |
| `X` | 1 | 1 | 100.00% |
| `Y` | 1 | 1 | 100.00% |
| `Z` | 1 | 0 | 0.00% |

**Missed classes:** `0, 1, 7, A, B, C, D, F, G, J, K, M, N, O, Q, R, U, V, W, Z`

**False positives:** `9`

**Out-of-domain ground truth:** `0`

### Digits model

Model: [`ajdanoff/asl-unified-digits-yolo11n-mp`](ajdanoff/asl-unified-digits-yolo11n-mp)

| Class | Ground truth | True positives | Recall |
|---|---:|---:|---:|
| `0` | 1 | 1 | 100.00% |
| `1` | 1 | 0 | 0.00% |
| `2` | 1 | 0 | 0.00% |
| `3` | 1 | 0 | 0.00% |
| `4` | 1 | 0 | 0.00% |
| `5` | 1 | 1 | 100.00% |
| `6` | 1 | 1 | 100.00% |
| `7` | 1 | 1 | 100.00% |
| `8` | 1 | 1 | 100.00% |
| `9` | 1 | 1 | 100.00% |

**Missed classes:** `1, 2, 3, 4`

**False positives:** `6`

**Out-of-domain ground truth:** `26`

### Letters model

Model: [`ajdanoff/asl-unified-letters-yolo11n-mp`](ajdanoff/asl-unified-letters-yolo11n-mp)

| Class | Ground truth | True positives | Recall |
|---|---:|---:|---:|
| `A` | 1 | 0 | 0.00% |
| `B` | 1 | 1 | 100.00% |
| `C` | 1 | 0 | 0.00% |
| `D` | 1 | 0 | 0.00% |
| `E` | 1 | 1 | 100.00% |
| `F` | 1 | 0 | 0.00% |
| `G` | 1 | 0 | 0.00% |
| `H` | 1 | 1 | 100.00% |
| `I` | 1 | 0 | 0.00% |
| `J` | 1 | 0 | 0.00% |
| `K` | 1 | 0 | 0.00% |
| `L` | 1 | 1 | 100.00% |
| `M` | 1 | 0 | 0.00% |
| `N` | 1 | 0 | 0.00% |
| `O` | 1 | 0 | 0.00% |
| `P` | 1 | 1 | 100.00% |
| `Q` | 1 | 0 | 0.00% |
| `R` | 1 | 1 | 100.00% |
| `S` | 1 | 1 | 100.00% |
| `T` | 1 | 1 | 100.00% |
| `U` | 1 | 1 | 100.00% |
| `V` | 1 | 0 | 0.00% |
| `W` | 1 | 1 | 100.00% |
| `X` | 1 | 0 | 0.00% |
| `Y` | 1 | 0 | 0.00% |
| `Z` | 1 | 0 | 0.00% |

**Missed classes:** `A, C, D, F, G, I, J, K, M, N, O, Q, V, X, Y, Z`

**False positives:** `16`

**Out-of-domain ground truth:** `10`

## False-positive diagnostics

### Unified model

| Image | Predicted symbol | Confidence | Box (x1, y1, x2, y2) |
|---|---|---:|---|
| `webcam_1_test-1-0045.jpg` | `1` | 0.591 | `(27.6, 0.0, 639.7, 480.0)` |
| `webcam_7_test-7-0019.jpg` | `6` | 0.874 | `(154.0, 157.3, 324.8, 480.0)` |
| `webcam_F_test-F-0001.jpg` | `9` | 0.886 | `(249.3, 41.0, 470.0, 400.9)` |
| `webcam_G_test-G-0001.jpg` | `P` | 0.567 | `(311.9, 311.1, 587.7, 441.9)` |
| `webcam_N_test-N-0001.jpg` | `3` | 0.304 | `(0.0, 0.0, 640.0, 479.5)` |
| `webcam_Q_test-Q-0001.jpg` | `E` | 0.683 | `(373.5, 350.1, 536.7, 480.0)` |
| `webcam_R_test-R-0001.jpg` | `D` | 0.808 | `(412.9, 81.0, 519.7, 455.6)` |
| `webcam_W_test-W-0001.jpg` | `6` | 0.842 | `(287.0, 74.7, 432.3, 472.0)` |
| `webcam_Z_test-Z-0001.jpg` | `8` | 0.437 | `(277.1, 47.3, 422.2, 440.2)` |

### Digits model

| Image | Predicted symbol | Confidence | Box (x1, y1, x2, y2) |
|---|---|---:|---|
| `webcam_4_test-4-0010.jpg` | `9` | 0.876 | `(199.1, 3.9, 423.5, 429.6)` |
| `webcam_B_test-B-0040.jpg` | `8` | 0.512 | `(152.6, 3.3, 328.0, 442.1)` |
| `webcam_F_test-F-0001.jpg` | `9` | 0.782 | `(246.9, 29.8, 459.0, 408.3)` |
| `webcam_U_test-U-0001.jpg` | `7` | 0.379 | `(302.9, 103.5, 440.7, 451.2)` |
| `webcam_W_test-W-0001.jpg` | `6` | 0.428 | `(281.1, 69.5, 435.4, 474.8)` |
| `webcam_Y_test-Y-0001.jpg` | `8` | 0.604 | `(164.0, 1.3, 413.8, 473.3)` |

### Letters model

| Image | Predicted symbol | Confidence | Box (x1, y1, x2, y2) |
|---|---|---:|---|
| `webcam_0_test-0-0001.jpg` | `R` | 0.308 | `(195.1, 0.0, 466.0, 465.6)` |
| `webcam_3_test-3-0015.jpg` | `F` | 0.720 | `(209.1, 72.4, 426.4, 479.8)` |
| `webcam_4_test-4-0010.jpg` | `F` | 0.841 | `(208.9, 8.0, 417.6, 474.8)` |
| `webcam_5_test-5-0001.jpg` | `F` | 0.489 | `(137.9, 34.0, 385.0, 419.5)` |
| `webcam_6_test-6-0015.jpg` | `F` | 0.575 | `(157.6, 85.3, 320.4, 477.0)` |
| `webcam_7_test-7-0019.jpg` | `F` | 0.735 | `(156.5, 163.8, 318.9, 479.9)` |
| `webcam_8_test-8-0020.jpg` | `F` | 0.476 | `(159.4, 177.4, 320.0, 479.8)` |
| `webcam_9_test-9-0020.jpg` | `F` | 0.869 | `(146.4, 130.2, 409.8, 479.4)` |
| `webcam_G_test-G-0001.jpg` | `P` | 0.775 | `(314.6, 311.3, 584.7, 475.6)` |
| `webcam_I_test-I-0020.jpg` | `D` | 0.441 | `(318.0, 103.3, 500.0, 480.0)` |
| `webcam_K_test-K-0001.jpg` | `T` | 0.673 | `(391.5, 78.0, 543.1, 445.1)` |
| `webcam_M_test-M-0001.jpg` | `T` | 0.526 | `(284.3, 38.8, 470.7, 334.5)` |
| `webcam_O_test-O-0001.jpg` | `O` | 0.466 | `(275.9, 1.0, 427.6, 358.0)` |
| `webcam_V_test-V-0001.jpg` | `K` | 0.406 | `(260.7, 33.7, 444.5, 474.1)` |
| `webcam_Y_test-Y-0001.jpg` | `L` | 0.444 | `(174.2, 104.6, 483.5, 393.7)` |
| `webcam_Z_test-Z-0001.jpg` | `D` | 0.510 | `(281.7, 50.7, 425.1, 395.5)` |

## Interpretation

The lower augmented-benchmark recall indicates that the current
augmentation pipeline is more challenging than the models’ training
and validation distributions.

Specialist models are evaluated only within their own class domain.
Therefore, digit-only recall uses only digit ground truth, while
letter-only recall uses only letter ground truth.

The benchmark contains a small number of original source images, so
results should be interpreted as failure-mode diagnostics rather than
a definitive production-model comparison.

## Limitations

- The original benchmark contains only one image per gesture class.
- All augmented variants derive from the same 36 source webcam images.
- The benchmark is not yet a large multi-session held-out test set.
- Results should not be used alone to select a final production model.
- Background-image counts are too small for strong background-suppression
  conclusions.

## Augmented benchmark

# ASL Webcam Benchmark Report — Augmented

Generated: `2026-11-17T14:41:58.645445+00:00`

This report evaluates YOLO11n ASL gesture detectors on a held-out
`augmented` webcam benchmark using symbol-based matching.

A prediction is counted as a true positive only when its decoded symbol
matches the ground-truth symbol and its IoU with the matching
ground-truth box is at least `0.45`.

## Evaluation configuration

| Setting | Value |
|---|---|
| Benchmark | `augmented` |
| Evaluator commit | [`37b08f2`](ajdanoff/asl-gesture-recognition/commit/37b08f283f9e73564d8cfa5010cbc3464426a2a5) |
| Confidence threshold | `0.25` |
| IoU threshold | `0.45` |
| Matching rule | Symbol matching |
| Generated at | `2026-11-17T14:41:58.645445+00:00` |

## Aggregate results

| Model | Evaluation domain | In-domain ground truth | True positives | Recall | Background images | Background false positives |
|---|---|---:|---:|---:|---:|---:|
| Unified | `0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, Z` | 216 | 50 | 23.15% | 6 | 1 |
| Digits | `0, 1, 2, 3, 4, 5, 6, 7, 8, 9` | 60 | 25 | 41.67% | 6 | 0 |
| Letters | `A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, Z` | 156 | 43 | 27.56% | 6 | 1 |

## Per-class results

### Unified model

Model: [`ajdanoff/asl-unified-webcam-yolo11n-mp`](ajdanoff/asl-unified-webcam-yolo11n-mp)

| Class | Ground truth | True positives | Recall |
|---|---:|---:|---:|
| `0` | 6 | 0 | 0.00% |
| `1` | 6 | 1 | 16.67% |
| `2` | 6 | 2 | 33.33% |
| `3` | 6 | 5 | 83.33% |
| `4` | 6 | 2 | 33.33% |
| `5` | 6 | 4 | 66.67% |
| `6` | 6 | 3 | 50.00% |
| `7` | 6 | 1 | 16.67% |
| `8` | 6 | 5 | 83.33% |
| `9` | 6 | 4 | 66.67% |
| `A` | 6 | 0 | 0.00% |
| `B` | 6 | 2 | 33.33% |
| `C` | 6 | 0 | 0.00% |
| `D` | 6 | 0 | 0.00% |
| `E` | 6 | 3 | 50.00% |
| `F` | 6 | 0 | 0.00% |
| `G` | 6 | 1 | 16.67% |
| `H` | 6 | 1 | 16.67% |
| `I` | 6 | 2 | 33.33% |
| `J` | 6 | 0 | 0.00% |
| `K` | 6 | 0 | 0.00% |
| `L` | 6 | 4 | 66.67% |
| `M` | 6 | 0 | 0.00% |
| `N` | 6 | 0 | 0.00% |
| `O` | 6 | 1 | 16.67% |
| `P` | 6 | 3 | 50.00% |
| `Q` | 6 | 0 | 0.00% |
| `R` | 6 | 0 | 0.00% |
| `S` | 6 | 2 | 33.33% |
| `T` | 6 | 1 | 16.67% |
| `U` | 6 | 0 | 0.00% |
| `V` | 6 | 0 | 0.00% |
| `W` | 6 | 0 | 0.00% |
| `X` | 6 | 2 | 33.33% |
| `Y` | 6 | 1 | 16.67% |
| `Z` | 6 | 0 | 0.00% |

**Missed classes:** `0, A, C, D, F, J, K, M, N, Q, R, U, V, W, Z`

**False positives:** `86`

**Out-of-domain ground truth:** `0`

### Digits model

Model: [`ajdanoff/asl-unified-digits-yolo11n-mp`](ajdanoff/asl-unified-digits-yolo11n-mp)

| Class | Ground truth | True positives | Recall |
|---|---:|---:|---:|
| `0` | 6 | 2 | 33.33% |
| `1` | 6 | 0 | 0.00% |
| `2` | 6 | 0 | 0.00% |
| `3` | 6 | 1 | 16.67% |
| `4` | 6 | 1 | 16.67% |
| `5` | 6 | 5 | 83.33% |
| `6` | 6 | 4 | 66.67% |
| `7` | 6 | 4 | 66.67% |
| `8` | 6 | 5 | 83.33% |
| `9` | 6 | 3 | 50.00% |

**Missed classes:** `1, 2`

**False positives:** `56`

**Out-of-domain ground truth:** `156`

### Letters model

Model: [`ajdanoff/asl-unified-letters-yolo11n-mp`](ajdanoff/asl-unified-letters-yolo11n-mp)

| Class | Ground truth | True positives | Recall |
|---|---:|---:|---:|
| `A` | 6 | 0 | 0.00% |
| `B` | 6 | 4 | 66.67% |
| `C` | 6 | 0 | 0.00% |
| `D` | 6 | 1 | 16.67% |
| `E` | 6 | 4 | 66.67% |
| `F` | 6 | 3 | 50.00% |
| `G` | 6 | 0 | 0.00% |
| `H` | 6 | 4 | 66.67% |
| `I` | 6 | 3 | 50.00% |
| `J` | 6 | 0 | 0.00% |
| `K` | 6 | 1 | 16.67% |
| `L` | 6 | 5 | 83.33% |
| `M` | 6 | 0 | 0.00% |
| `N` | 6 | 0 | 0.00% |
| `O` | 6 | 2 | 33.33% |
| `P` | 6 | 3 | 50.00% |
| `Q` | 6 | 0 | 0.00% |
| `R` | 6 | 1 | 16.67% |
| `S` | 6 | 3 | 50.00% |
| `T` | 6 | 2 | 33.33% |
| `U` | 6 | 3 | 50.00% |
| `V` | 6 | 0 | 0.00% |
| `W` | 6 | 4 | 66.67% |
| `X` | 6 | 0 | 0.00% |
| `Y` | 6 | 0 | 0.00% |
| `Z` | 6 | 0 | 0.00% |

**Missed classes:** `A, C, G, J, M, N, Q, V, X, Y, Z`

**False positives:** `97`

**Out-of-domain ground truth:** `60`

## False-positive diagnostics

### Unified model

| Image | Predicted symbol | Confidence | Box (x1, y1, x2, y2) |
|---|---|---:|---|
| `webcam_0_test-0-0001_variant004.jpg` | `2` | 0.676 | `(0.5, 0.0, 640.0, 478.9)` |
| `webcam_1_test-1-0045_original.jpg` | `1` | 0.593 | `(27.6, 0.0, 639.7, 480.0)` |
| `webcam_1_test-1-0045_variant001.jpg` | `3` | 0.747 | `(1.2, 0.3, 640.0, 479.9)` |
| `webcam_1_test-1-0045_variant002.jpg` | `3` | 0.251 | `(0.0, 0.0, 590.6, 479.7)` |
| `webcam_1_test-1-0045_variant003.jpg` | `1` | 0.831 | `(0.1, 0.0, 640.0, 480.0)` |
| `webcam_1_test-1-0045_variant004.jpg` | `3` | 0.548 | `(0.6, 0.5, 640.0, 480.0)` |
| `webcam_2_test-2-0034_variant000.jpg` | `9` | 0.595 | `(229.9, 38.3, 450.1, 480.0)` |
| `webcam_2_test-2-0034_variant002.jpg` | `3` | 0.599 | `(159.6, 25.6, 439.7, 479.9)` |
| `webcam_3_test-3-0015_variant000.jpg` | `9` | 0.512 | `(199.7, 63.5, 415.4, 463.3)` |
| `webcam_4_test-4-0010_variant000.jpg` | `C` | 0.320 | `(200.3, 19.5, 436.4, 477.0)` |
| `webcam_5_test-5-0001_variant001.jpg` | `9` | 0.251 | `(81.7, 84.8, 335.0, 463.9)` |
| `webcam_5_test-5-0001_variant002.jpg` | `9` | 0.734 | `(91.5, 46.7, 438.7, 480.0)` |
| `webcam_5_test-5-0001_variant003.jpg` | `9` | 0.581 | `(95.9, 0.1, 436.2, 474.0)` |
| `webcam_6_test-6-0015_variant002.jpg` | `6` | 0.850 | `(153.2, 104.7, 329.5, 479.4)` |
| `webcam_6_test-6-0015_variant003.jpg` | `4` | 0.754 | `(0.2, 0.2, 640.0, 480.0)` |
| `webcam_6_test-6-0015_variant004.jpg` | `6` | 0.911 | `(179.1, 120.7, 353.9, 474.6)` |
| `webcam_7_test-7-0019_original.jpg` | `6` | 0.874 | `(154.0, 157.4, 324.9, 480.0)` |
| `webcam_7_test-7-0019_variant000.jpg` | `8` | 0.578 | `(311.1, 165.1, 487.7, 479.9)` |
| `webcam_7_test-7-0019_variant003.jpg` | `8` | 0.740 | `(181.4, 130.4, 368.7, 479.6)` |
| `webcam_8_test-8-0020_variant004.jpg` | `8` | 0.926 | `(350.5, 136.0, 522.4, 478.1)` |
| `webcam_9_test-9-0020_variant002.jpg` | `F` | 0.869 | `(154.3, 181.8, 372.3, 480.0)` |
| `webcam_9_test-9-0020_variant003.jpg` | `F` | 0.879 | `(307.3, 100.3, 526.2, 476.2)` |
| `webcam_A_test-A-0040_variant004.jpg` | `T` | 0.725 | `(230.8, 0.0, 511.5, 387.9)` |
| `webcam_B_test-B-0040_variant001.jpg` | `4` | 0.890 | `(1.7, 0.0, 640.0, 480.0)` |
| `webcam_C_test-C-0001_variant003.jpg` | `3` | 0.416 | `(130.2, 118.3, 323.0, 480.0)` |
| `webcam_D_test-D-0001_variant003.jpg` | `3` | 0.351 | `(0.0, 0.0, 637.3, 480.0)` |
| `webcam_E_test-E-0001_variant003.jpg` | `4` | 0.634 | `(0.6, 0.2, 553.3, 479.5)` |
| `webcam_F_test-F-0001_original.jpg` | `9` | 0.882 | `(249.2, 41.0, 470.0, 400.6)` |
| `webcam_F_test-F-0001_variant001.jpg` | `9` | 0.903 | `(260.6, 19.5, 474.2, 378.9)` |
| `webcam_G_test-G-0001_original.jpg` | `P` | 0.576 | `(312.0, 311.1, 587.8, 441.5)` |
| `webcam_G_test-G-0001_variant000.jpg` | `P` | 0.572 | `(85.5, 310.0, 367.5, 480.0)` |
| `webcam_G_test-G-0001_variant001.jpg` | `P` | 0.396 | `(0.0, 290.3, 278.6, 480.0)` |
| `webcam_G_test-G-0001_variant002.jpg` | `P` | 0.529 | `(260.1, 350.3, 559.6, 479.8)` |
| `webcam_G_test-G-0001_variant004.jpg` | `P` | 0.539 | `(300.3, 293.4, 580.9, 479.4)` |
| `webcam_H_test-H-0001_variant000.jpg` | `P` | 0.385 | `(0.1, 180.7, 272.2, 450.8)` |
| `webcam_H_test-H-0001_variant001.jpg` | `P` | 0.781 | `(0.0, 0.0, 640.0, 479.0)` |
| `webcam_H_test-H-0001_variant004.jpg` | `P` | 0.256 | `(0.9, 0.0, 640.0, 479.5)` |
| `webcam_I_test-I-0020_variant004.jpg` | `I` | 0.391 | `(316.0, 145.7, 470.0, 470.5)` |
| `webcam_K_test-K-0001_variant001.jpg` | `T` | 0.513 | `(386.2, 56.0, 536.5, 479.4)` |
| `webcam_K_test-K-0001_variant002.jpg` | `T` | 0.327 | `(28.0, 201.4, 191.6, 475.9)` |
| `webcam_K_test-K-0001_variant003.jpg` | `3` | 0.654 | `(0.0, 0.4, 640.0, 479.7)` |
| `webcam_L_test-L-0001_variant001.jpg` | `3` | 0.424 | `(300.4, 355.0, 532.4, 480.0)` |
| `webcam_M_test-M-0001_variant000.jpg` | `P` | 0.279 | `(0.1, 241.5, 45.5, 453.4)` |
| `webcam_M_test-M-0001_variant001.jpg` | `T` | 0.371 | `(185.9, 4.9, 398.4, 310.8)` |
| `webcam_M_test-M-0001_variant003.jpg` | `E` | 0.430 | `(284.1, 0.0, 502.5, 356.2)` |
| `webcam_M_test-M-0001_variant004.jpg` | `E` | 0.501 | `(256.1, 48.9, 470.2, 350.8)` |
| `webcam_N_test-N-0001_original.jpg` | `3` | 0.296 | `(0.0, 0.0, 640.0, 479.5)` |
| `webcam_P_test-P-0001_variant000.jpg` | `P` | 0.939 | `(73.9, 59.3, 269.1, 198.3)` |
| `webcam_P_test-P-0001_variant001.jpg` | `P` | 0.881 | `(304.5, 80.2, 499.4, 209.5)` |
| `webcam_P_test-P-0001_variant003.jpg` | `H` | 0.397 | `(0.0, 188.7, 113.6, 410.9)` |
| `webcam_P_test-P-0001_variant004.jpg` | `P` | 0.922 | `(311.1, 106.9, 560.0, 248.7)` |
| `webcam_Q_test-Q-0001_original.jpg` | `E` | 0.673 | `(371.8, 349.9, 536.7, 480.0)` |
| `webcam_Q_test-Q-0001_variant004.jpg` | `E` | 0.326 | `(445.7, 330.2, 625.1, 479.8)` |
| `webcam_R_test-R-0001_original.jpg` | `D` | 0.810 | `(412.9, 81.0, 519.9, 455.8)` |
| `webcam_R_test-R-0001_variant001.jpg` | `4` | 0.328 | `(0.3, 0.0, 640.0, 479.6)` |
| `webcam_R_test-R-0001_variant002.jpg` | `4` | 0.594 | `(0.0, 0.0, 640.0, 479.5)` |
| `webcam_R_test-R-0001_variant002.jpg` | `5` | 0.271 | `(0.0, 0.0, 640.0, 480.0)` |
| `webcam_R_test-R-0001_variant003.jpg` | `2` | 0.295 | `(0.0, 0.2, 640.0, 479.6)` |
| `webcam_S_test-S-0001_variant001.jpg` | `S` | 0.800 | `(307.5, 145.8, 459.6, 391.9)` |
| `webcam_S_test-S-0001_variant002.jpg` | `S` | 0.756 | `(308.8, 136.6, 455.2, 427.9)` |
| `webcam_S_test-S-0001_variant004.jpg` | `4` | 0.818 | `(0.0, 0.2, 640.0, 479.3)` |
| `webcam_T_test-T-0001_variant000.jpg` | `T` | 0.925 | `(263.0, 188.0, 458.5, 477.9)` |
| `webcam_T_test-T-0001_variant002.jpg` | `T` | 0.922 | `(209.7, 181.6, 404.6, 479.7)` |
| `webcam_T_test-T-0001_variant003.jpg` | `4` | 0.589 | `(0.5, 0.1, 535.9, 479.8)` |
| `webcam_T_test-T-0001_variant004.jpg` | `T` | 0.921 | `(174.4, 183.8, 377.7, 478.0)` |
| `webcam_U_test-U-0001_variant000.jpg` | `3` | 0.385 | `(0.0, 0.5, 639.8, 477.6)` |
| `webcam_U_test-U-0001_variant001.jpg` | `D` | 0.280 | `(115.7, 112.4, 287.6, 480.0)` |
| `webcam_U_test-U-0001_variant001.jpg` | `T` | 0.258 | `(114.6, 111.8, 283.8, 480.0)` |
| `webcam_U_test-U-0001_variant002.jpg` | `B` | 0.378 | `(273.6, 85.7, 390.7, 444.1)` |
| `webcam_U_test-U-0001_variant002.jpg` | `D` | 0.260 | `(274.4, 88.1, 390.1, 447.1)` |
| `webcam_V_test-V-0001_variant000.jpg` | `T` | 0.659 | `(207.9, 0.0, 446.2, 463.8)` |
| `webcam_V_test-V-0001_variant001.jpg` | `4` | 0.392 | `(0.0, 0.0, 624.2, 480.0)` |
| `webcam_V_test-V-0001_variant003.jpg` | `V` | 0.389 | `(275.3, 61.4, 439.0, 473.2)` |
| `webcam_W_test-W-0001_original.jpg` | `6` | 0.853 | `(286.9, 74.7, 432.2, 472.3)` |
| `webcam_W_test-W-0001_variant000.jpg` | `6` | 0.841 | `(143.8, 105.4, 308.1, 477.9)` |
| `webcam_W_test-W-0001_variant001.jpg` | `W` | 0.438 | `(0.7, 0.2, 640.0, 480.0)` |
| `webcam_W_test-W-0001_variant002.jpg` | `4` | 0.583 | `(0.0, 0.0, 640.0, 480.0)` |
| `webcam_W_test-W-0001_variant004.jpg` | `6` | 0.766 | `(298.8, 23.1, 438.5, 427.4)` |
| `webcam_X_test-X-0001_variant002.jpg` | `C` | 0.530 | `(296.7, 45.9, 446.5, 278.2)` |
| `webcam_X_test-X-0001_variant003.jpg` | `C` | 0.729 | `(302.0, 72.2, 480.5, 292.2)` |
| `webcam_Y_test-Y-0001_variant000.jpg` | `5` | 0.402 | `(0.0, 0.1, 640.0, 479.4)` |
| `webcam_Y_test-Y-0001_variant001.jpg` | `Y` | 0.333 | `(156.9, 90.2, 413.8, 442.1)` |
| `webcam_Z_test-Z-0001_original.jpg` | `8` | 0.451 | `(277.1, 47.3, 422.3, 440.2)` |
| `webcam_Z_test-Z-0001_variant001.jpg` | `4` | 0.902 | `(0.0, 0.0, 639.6, 480.0)` |
| `webcam_Z_test-Z-0001_variant004.jpg` | `D` | 0.593 | `(193.0, 87.0, 346.7, 479.4)` |
| `webcam_bg_bg_000004_variant004.jpg` | `P` | 0.314 | `(0.0, 0.0, 639.6, 479.6)` |

### Digits model

| Image | Predicted symbol | Confidence | Box (x1, y1, x2, y2) |
|---|---|---:|---|
| `webcam_0_test-0-0001_variant001.jpg` | `0` | 0.357 | `(369.5, 69.8, 449.8, 250.5)` |
| `webcam_0_test-0-0001_variant003.jpg` | `0` | 0.687 | `(352.5, 161.5, 437.7, 376.1)` |
| `webcam_2_test-2-0034_variant000.jpg` | `9` | 0.759 | `(231.2, 32.8, 443.0, 480.0)` |
| `webcam_2_test-2-0034_variant001.jpg` | `3` | 0.771 | `(202.3, 65.8, 424.5, 479.9)` |
| `webcam_2_test-2-0034_variant002.jpg` | `3` | 0.772 | `(184.6, 9.7, 437.4, 480.0)` |
| `webcam_2_test-2-0034_variant003.jpg` | `3` | 0.676 | `(233.4, 22.8, 440.3, 478.2)` |
| `webcam_2_test-2-0034_variant004.jpg` | `3` | 0.722 | `(171.9, 49.2, 377.3, 478.8)` |
| `webcam_4_test-4-0010_original.jpg` | `9` | 0.875 | `(199.2, 3.8, 423.6, 429.5)` |
| `webcam_4_test-4-0010_variant000.jpg` | `5` | 0.343 | `(197.8, 9.8, 439.2, 477.4)` |
| `webcam_4_test-4-0010_variant000.jpg` | `9` | 0.283 | `(196.3, 7.7, 436.3, 479.4)` |
| `webcam_4_test-4-0010_variant001.jpg` | `9` | 0.757 | `(208.0, 12.2, 423.3, 480.0)` |
| `webcam_4_test-4-0010_variant004.jpg` | `5` | 0.680 | `(265.5, 11.4, 496.1, 479.5)` |
| `webcam_5_test-5-0001_variant001.jpg` | `9` | 0.516 | `(83.8, 77.2, 341.4, 474.1)` |
| `webcam_5_test-5-0001_variant002.jpg` | `9` | 0.345 | `(94.5, 33.5, 440.5, 480.0)` |
| `webcam_6_test-6-0015_variant002.jpg` | `6` | 0.737 | `(150.3, 98.1, 336.8, 480.0)` |
| `webcam_7_test-7-0019_variant000.jpg` | `8` | 0.261 | `(299.3, 156.6, 487.6, 479.8)` |
| `webcam_7_test-7-0019_variant003.jpg` | `8` | 0.785 | `(181.6, 120.7, 367.5, 478.2)` |
| `webcam_8_test-8-0020_variant004.jpg` | `8` | 0.797 | `(341.3, 130.9, 528.8, 473.5)` |
| `webcam_9_test-9-0020_variant001.jpg` | `1` | 0.335 | `(311.7, 143.3, 507.8, 479.8)` |
| `webcam_9_test-9-0020_variant002.jpg` | `4` | 0.892 | `(151.2, 178.6, 352.9, 480.0)` |
| `webcam_A_test-A-0040_variant002.jpg` | `3` | 0.252 | `(216.8, 0.0, 558.6, 478.6)` |
| `webcam_A_test-A-0040_variant004.jpg` | `3` | 0.460 | `(213.5, 0.6, 572.7, 473.8)` |
| `webcam_B_test-B-0040_original.jpg` | `8` | 0.511 | `(152.6, 3.5, 327.9, 442.2)` |
| `webcam_C_test-C-0001_variant002.jpg` | `3` | 0.572 | `(234.6, 237.1, 375.0, 480.0)` |
| `webcam_C_test-C-0001_variant003.jpg` | `3` | 0.562 | `(130.0, 4.2, 325.2, 479.6)` |
| `webcam_F_test-F-0001_original.jpg` | `9` | 0.790 | `(247.1, 29.8, 459.5, 408.4)` |
| `webcam_F_test-F-0001_variant001.jpg` | `9` | 0.887 | `(258.1, 10.0, 469.5, 387.3)` |
| `webcam_I_test-I-0020_variant001.jpg` | `9` | 0.651 | `(0.0, 12.7, 286.3, 480.0)` |
| `webcam_I_test-I-0020_variant001.jpg` | `4` | 0.642 | `(158.3, 401.8, 285.7, 479.9)` |
| `webcam_I_test-I-0020_variant002.jpg` | `9` | 0.730 | `(45.4, 6.3, 310.4, 480.0)` |
| `webcam_K_test-K-0001_variant004.jpg` | `0` | 0.661 | `(0.0, 146.4, 140.1, 328.2)` |
| `webcam_K_test-K-0001_variant004.jpg` | `3` | 0.312 | `(0.0, 0.0, 90.2, 141.1)` |
| `webcam_L_test-L-0001_variant001.jpg` | `8` | 0.318 | `(297.7, 2.3, 584.7, 479.2)` |
| `webcam_M_test-M-0001_variant001.jpg` | `3` | 0.631 | `(173.8, 0.9, 400.1, 428.1)` |
| `webcam_M_test-M-0001_variant002.jpg` | `0` | 0.254 | `(108.0, 0.3, 344.2, 418.4)` |
| `webcam_N_test-N-0001_variant000.jpg` | `3` | 0.427 | `(0.0, 0.0, 514.9, 480.0)` |
| `webcam_N_test-N-0001_variant001.jpg` | `8` | 0.377 | `(0.0, 199.3, 133.0, 480.0)` |
| `webcam_N_test-N-0001_variant003.jpg` | `0` | 0.512 | `(0.1, 218.9, 132.0, 479.9)` |
| `webcam_N_test-N-0001_variant004.jpg` | `0` | 0.703 | `(0.1, 1.7, 151.4, 480.0)` |
| `webcam_O_test-O-0001_variant000.jpg` | `0` | 0.538 | `(0.9, 0.0, 359.0, 432.3)` |
| `webcam_S_test-S-0001_variant000.jpg` | `3` | 0.529 | `(154.7, 0.5, 474.8, 480.0)` |
| `webcam_T_test-T-0001_variant002.jpg` | `0` | 0.261 | `(0.1, 150.3, 52.3, 479.7)` |
| `webcam_U_test-U-0001_original.jpg` | `7` | 0.380 | `(302.7, 103.2, 440.7, 451.2)` |
| `webcam_U_test-U-0001_variant001.jpg` | `8` | 0.304 | `(0.0, 4.5, 303.6, 480.0)` |
| `webcam_V_test-V-0001_variant002.jpg` | `8` | 0.581 | `(167.1, 28.7, 387.9, 478.0)` |
| `webcam_V_test-V-0001_variant003.jpg` | `9` | 0.312 | `(267.3, 44.3, 470.4, 479.6)` |
| `webcam_V_test-V-0001_variant003.jpg` | `8` | 0.270 | `(268.0, 44.4, 446.2, 479.0)` |
| `webcam_W_test-W-0001_original.jpg` | `6` | 0.456 | `(280.4, 69.5, 435.4, 474.8)` |
| `webcam_W_test-W-0001_variant000.jpg` | `6` | 0.719 | `(142.0, 100.9, 315.2, 478.4)` |
| `webcam_W_test-W-0001_variant004.jpg` | `6` | 0.857 | `(290.2, 16.3, 450.1, 470.2)` |
| `webcam_Y_test-Y-0001_original.jpg` | `8` | 0.606 | `(163.9, 1.3, 413.8, 473.1)` |
| `webcam_Y_test-Y-0001_variant000.jpg` | `3` | 0.264 | `(225.4, 1.0, 482.3, 474.3)` |
| `webcam_Y_test-Y-0001_variant001.jpg` | `8` | 0.782 | `(151.2, 0.0, 421.1, 456.2)` |
| `webcam_Y_test-Y-0001_variant002.jpg` | `0` | 0.255 | `(511.8, 74.5, 640.0, 478.9)` |
| `webcam_Y_test-Y-0001_variant003.jpg` | `8` | 0.307 | `(174.1, 2.0, 414.1, 435.9)` |
| `webcam_Y_test-Y-0001_variant004.jpg` | `7` | 0.275 | `(99.9, 6.5, 349.8, 477.7)` |

### Letters model

| Image | Predicted symbol | Confidence | Box (x1, y1, x2, y2) |
|---|---|---:|---|
| `webcam_0_test-0-0001_original.jpg` | `R` | 0.322 | `(195.0, 0.0, 465.9, 466.2)` |
| `webcam_3_test-3-0015_original.jpg` | `F` | 0.716 | `(209.1, 72.5, 426.3, 479.8)` |
| `webcam_3_test-3-0015_variant000.jpg` | `L` | 0.437 | `(220.5, 64.8, 420.7, 458.8)` |
| `webcam_3_test-3-0015_variant001.jpg` | `F` | 0.624 | `(204.5, 30.1, 432.4, 479.6)` |
| `webcam_3_test-3-0015_variant002.jpg` | `F` | 0.927 | `(202.1, 51.2, 425.1, 479.5)` |
| `webcam_3_test-3-0015_variant003.jpg` | `F` | 0.519 | `(210.3, 51.2, 448.4, 480.0)` |
| `webcam_3_test-3-0015_variant004.jpg` | `L` | 0.581 | `(204.4, 116.5, 402.7, 478.2)` |
| `webcam_4_test-4-0010_original.jpg` | `F` | 0.841 | `(208.9, 7.9, 417.7, 474.2)` |
| `webcam_4_test-4-0010_variant000.jpg` | `F` | 0.819 | `(204.5, 24.9, 429.5, 473.8)` |
| `webcam_4_test-4-0010_variant001.jpg` | `F` | 0.863 | `(213.7, 19.8, 419.9, 480.0)` |
| `webcam_4_test-4-0010_variant002.jpg` | `W` | 0.610 | `(165.9, 34.3, 397.6, 478.9)` |
| `webcam_4_test-4-0010_variant003.jpg` | `F` | 0.638 | `(227.5, 12.0, 452.0, 467.1)` |
| `webcam_4_test-4-0010_variant004.jpg` | `F` | 0.755 | `(269.1, 21.4, 480.2, 460.6)` |
| `webcam_5_test-5-0001_original.jpg` | `F` | 0.479 | `(139.9, 34.0, 385.1, 419.5)` |
| `webcam_5_test-5-0001_variant001.jpg` | `F` | 0.544 | `(96.0, 85.6, 332.0, 393.9)` |
| `webcam_5_test-5-0001_variant002.jpg` | `F` | 0.725 | `(99.9, 45.3, 436.4, 479.9)` |
| `webcam_5_test-5-0001_variant003.jpg` | `F` | 0.760 | `(102.7, 0.0, 429.3, 421.2)` |
| `webcam_5_test-5-0001_variant004.jpg` | `F` | 0.768 | `(87.9, 7.6, 398.2, 456.7)` |
| `webcam_6_test-6-0015_original.jpg` | `F` | 0.575 | `(157.6, 85.3, 320.4, 476.9)` |
| `webcam_6_test-6-0015_variant000.jpg` | `F` | 0.925 | `(366.1, 76.3, 541.8, 479.9)` |
| `webcam_6_test-6-0015_variant002.jpg` | `W` | 0.779 | `(154.1, 103.7, 330.7, 480.0)` |
| `webcam_6_test-6-0015_variant003.jpg` | `W` | 0.592 | `(118.4, 24.0, 309.3, 478.9)` |
| `webcam_6_test-6-0015_variant004.jpg` | `L` | 0.306 | `(191.9, 128.8, 360.4, 480.0)` |
| `webcam_7_test-7-0019_original.jpg` | `F` | 0.726 | `(156.5, 163.8, 318.8, 479.9)` |
| `webcam_7_test-7-0019_variant000.jpg` | `C` | 0.724 | `(316.0, 165.0, 479.9, 479.3)` |
| `webcam_7_test-7-0019_variant001.jpg` | `F` | 0.714 | `(110.6, 155.8, 310.4, 480.0)` |
| `webcam_7_test-7-0019_variant002.jpg` | `F` | 0.757 | `(288.8, 72.0, 500.3, 479.8)` |
| `webcam_7_test-7-0019_variant003.jpg` | `L` | 0.336 | `(180.4, 134.4, 434.1, 480.0)` |
| `webcam_8_test-8-0020_original.jpg` | `F` | 0.509 | `(159.4, 177.4, 320.0, 479.8)` |
| `webcam_8_test-8-0020_variant000.jpg` | `F` | 0.574 | `(274.7, 172.9, 462.0, 479.8)` |
| `webcam_8_test-8-0020_variant001.jpg` | `F` | 0.928 | `(117.8, 136.2, 304.8, 478.3)` |
| `webcam_8_test-8-0020_variant002.jpg` | `D` | 0.649 | `(259.3, 231.5, 493.0, 480.0)` |
| `webcam_8_test-8-0020_variant002.jpg` | `F` | 0.545 | `(256.8, 234.8, 493.0, 480.0)` |
| `webcam_8_test-8-0020_variant003.jpg` | `F` | 0.363 | `(287.6, 191.2, 456.5, 479.1)` |
| `webcam_8_test-8-0020_variant003.jpg` | `D` | 0.325 | `(291.4, 187.6, 456.1, 479.8)` |
| `webcam_9_test-9-0020_original.jpg` | `F` | 0.871 | `(146.3, 130.3, 409.9, 479.4)` |
| `webcam_9_test-9-0020_variant000.jpg` | `F` | 0.835 | `(228.4, 158.7, 541.1, 480.0)` |
| `webcam_9_test-9-0020_variant002.jpg` | `F` | 0.899 | `(153.0, 188.3, 403.9, 480.0)` |
| `webcam_9_test-9-0020_variant003.jpg` | `C` | 0.553 | `(349.6, 114.4, 518.5, 477.2)` |
| `webcam_9_test-9-0020_variant004.jpg` | `F` | 0.896 | `(127.2, 144.7, 374.3, 480.0)` |
| `webcam_A_test-A-0040_variant001.jpg` | `P` | 0.279 | `(124.7, 0.0, 386.3, 380.0)` |
| `webcam_A_test-A-0040_variant003.jpg` | `T` | 0.289 | `(97.9, 118.2, 322.1, 391.1)` |
| `webcam_B_test-B-0040_variant000.jpg` | `B` | 0.800 | `(160.7, 4.0, 312.9, 441.8)` |
| `webcam_F_test-F-0001_variant000.jpg` | `C` | 0.688 | `(222.4, 23.2, 428.7, 405.3)` |
| `webcam_G_test-G-0001_original.jpg` | `P` | 0.774 | `(314.6, 311.2, 584.7, 475.7)` |
| `webcam_G_test-G-0001_variant000.jpg` | `P` | 0.718 | `(86.6, 308.6, 363.0, 479.4)` |
| `webcam_G_test-G-0001_variant001.jpg` | `P` | 0.655 | `(0.2, 293.8, 265.8, 478.5)` |
| `webcam_G_test-G-0001_variant002.jpg` | `P` | 0.601 | `(265.8, 346.4, 561.5, 480.0)` |
| `webcam_G_test-G-0001_variant002.jpg` | `P` | 0.339 | `(214.7, 46.9, 569.5, 380.9)` |
| `webcam_G_test-G-0001_variant003.jpg` | `P` | 0.817 | `(343.7, 356.4, 639.7, 480.0)` |
| `webcam_G_test-G-0001_variant004.jpg` | `P` | 0.513 | `(301.5, 291.2, 580.3, 480.0)` |
| `webcam_H_test-H-0001_variant004.jpg` | `H` | 0.456 | `(294.3, 200.4, 594.5, 376.9)` |
| `webcam_I_test-I-0020_original.jpg` | `D` | 0.434 | `(318.1, 103.1, 499.9, 480.0)` |
| `webcam_I_test-I-0020_variant000.jpg` | `S` | 0.266 | `(68.3, 54.1, 278.6, 479.7)` |
| `webcam_I_test-I-0020_variant002.jpg` | `D` | 0.332 | `(87.6, 93.2, 288.8, 476.2)` |
| `webcam_I_test-I-0020_variant004.jpg` | `I` | 0.375 | `(316.0, 149.1, 469.9, 430.3)` |
| `webcam_J_test-J-0115_variant000.jpg` | `P` | 0.396 | `(0.0, 0.2, 476.2, 153.7)` |
| `webcam_K_test-K-0001_original.jpg` | `T` | 0.693 | `(391.4, 78.0, 543.1, 443.0)` |
| `webcam_K_test-K-0001_variant001.jpg` | `F` | 0.554 | `(374.4, 56.8, 543.7, 440.3)` |
| `webcam_L_test-L-0001_variant001.jpg` | `L` | 0.830 | `(328.8, 23.1, 578.0, 363.8)` |
| `webcam_M_test-M-0001_original.jpg` | `T` | 0.537 | `(284.4, 38.8, 470.8, 334.5)` |
| `webcam_M_test-M-0001_variant000.jpg` | `T` | 0.483 | `(291.0, 33.7, 507.9, 369.8)` |
| `webcam_M_test-M-0001_variant001.jpg` | `A` | 0.336 | `(182.8, 1.2, 401.3, 316.2)` |
| `webcam_M_test-M-0001_variant002.jpg` | `T` | 0.346 | `(107.3, 0.0, 341.8, 314.6)` |
| `webcam_M_test-M-0001_variant003.jpg` | `A` | 0.753 | `(280.2, 0.0, 510.5, 353.3)` |
| `webcam_M_test-M-0001_variant004.jpg` | `A` | 0.665 | `(259.8, 46.0, 472.1, 356.1)` |
| `webcam_N_test-N-0001_variant002.jpg` | `L` | 0.855 | `(116.7, 0.0, 640.0, 479.9)` |
| `webcam_O_test-O-0001_original.jpg` | `O` | 0.483 | `(275.9, 0.9, 427.4, 358.8)` |
| `webcam_O_test-O-0001_variant002.jpg` | `O` | 0.270 | `(186.6, 7.5, 325.7, 357.3)` |
| `webcam_P_test-P-0001_variant000.jpg` | `P` | 0.920 | `(72.8, 58.4, 266.7, 197.0)` |
| `webcam_P_test-P-0001_variant000.jpg` | `L` | 0.412 | `(180.6, 21.5, 477.9, 480.0)` |
| `webcam_P_test-P-0001_variant001.jpg` | `P` | 0.920 | `(298.2, 80.0, 499.7, 208.2)` |
| `webcam_P_test-P-0001_variant004.jpg` | `P` | 0.934 | `(309.6, 107.1, 559.3, 250.3)` |
| `webcam_Q_test-Q-0001_variant002.jpg` | `L` | 0.280 | `(0.0, 3.0, 495.4, 480.0)` |
| `webcam_R_test-R-0001_variant000.jpg` | `R` | 0.451 | `(454.6, 129.6, 568.9, 480.0)` |
| `webcam_R_test-R-0001_variant004.jpg` | `T` | 0.718 | `(414.4, 25.2, 565.0, 320.5)` |
| `webcam_S_test-S-0001_variant001.jpg` | `S` | 0.826 | `(308.5, 145.0, 463.2, 361.5)` |
| `webcam_S_test-S-0001_variant002.jpg` | `S` | 0.702 | `(309.2, 135.7, 460.0, 369.0)` |
| `webcam_T_test-T-0001_variant000.jpg` | `T` | 0.547 | `(261.6, 190.4, 464.0, 478.2)` |
| `webcam_T_test-T-0001_variant002.jpg` | `T` | 0.793 | `(209.2, 178.3, 407.2, 479.8)` |
| `webcam_U_test-U-0001_variant001.jpg` | `R` | 0.272 | `(112.3, 114.8, 289.5, 480.0)` |
| `webcam_U_test-U-0001_variant002.jpg` | `U` | 0.510 | `(276.3, 92.4, 395.8, 456.7)` |
| `webcam_V_test-V-0001_original.jpg` | `K` | 0.398 | `(260.7, 33.8, 444.4, 474.0)` |
| `webcam_V_test-V-0001_variant001.jpg` | `F` | 0.689 | `(216.7, 0.0, 417.2, 480.0)` |
| `webcam_V_test-V-0001_variant002.jpg` | `F` | 0.595 | `(173.1, 42.9, 379.2, 477.5)` |
| `webcam_V_test-V-0001_variant003.jpg` | `W` | 0.682 | `(278.1, 66.1, 436.5, 478.1)` |
| `webcam_V_test-V-0001_variant004.jpg` | `F` | 0.547 | `(201.6, 60.2, 383.9, 480.0)` |
| `webcam_X_test-X-0001_variant003.jpg` | `C` | 0.663 | `(302.9, 72.6, 482.0, 298.9)` |
| `webcam_Y_test-Y-0001_original.jpg` | `L` | 0.440 | `(174.0, 104.6, 483.5, 393.6)` |
| `webcam_Y_test-Y-0001_variant001.jpg` | `Y` | 0.445 | `(161.4, 93.1, 417.2, 386.1)` |
| `webcam_Y_test-Y-0001_variant003.jpg` | `L` | 0.266 | `(185.1, 88.9, 489.1, 364.6)` |
| `webcam_Y_test-Y-0001_variant004.jpg` | `T` | 0.365 | `(104.0, 114.1, 337.1, 428.4)` |
| `webcam_Z_test-Z-0001_original.jpg` | `D` | 0.509 | `(281.7, 50.6, 425.2, 395.5)` |
| `webcam_Z_test-Z-0001_variant000.jpg` | `D` | 0.868 | `(199.9, 0.1, 385.1, 397.6)` |
| `webcam_Z_test-Z-0001_variant001.jpg` | `U` | 0.338 | `(185.8, 1.4, 369.4, 451.6)` |
| `webcam_Z_test-Z-0001_variant003.jpg` | `L` | 0.533 | `(294.6, 18.6, 475.1, 380.5)` |
| `webcam_bg_bg_000004_variant000.jpg` | `C` | 0.452 | `(482.4, 0.1, 640.0, 212.4)` |

## Interpretation

The lower augmented-benchmark recall indicates that the current
augmentation pipeline is more challenging than the models’ training
and validation distributions.

Specialist models are evaluated only within their own class domain.
Therefore, digit-only recall uses only digit ground truth, while
letter-only recall uses only letter ground truth.

The benchmark contains a small number of original source images, so
results should be interpreted as failure-mode diagnostics rather than
a definitive production-model comparison.

## Limitations

- The original benchmark contains only one image per gesture class.
- All augmented variants derive from the same 36 source webcam images.
- The benchmark is not yet a large multi-session held-out test set.
- Results should not be used alone to select a final production model.
- Background-image counts are too small for strong background-suppression
  conclusions.

## Reproducibility

Both reports were generated by the Dockerized benchmark pipeline using:

- Confidence threshold: 0.25
- IoU threshold: 0.45
- Symbol-based matching
- Pinned Hugging Face model revisions
- Benchmark revision v1.0.0