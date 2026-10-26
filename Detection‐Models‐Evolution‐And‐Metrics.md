# ASL Detection Models: Evolution and Metrics

This page tracks the evolution of the project’s YOLO11n ASL gesture detectors. It documents how dataset composition, bounding-box generation, and training strategy changed across model versions, and how those changes affected validation precision, recall, and mAP.

The reported validation metrics come from each model’s validation split. The digit-only and letter-only models were evaluated on their respective validation sets. They have also been evaluated on two published shared held-out webcam benchmark datasets; however, those benchmark results should be interpreted separately from validation metrics because the benchmark sets contain only one original image per gesture class and derive augmented variants from those same source images.

## Model evolution overview

| Version | Model | Classes | Data and box generation | Validation set | Precision | Recall | mAP@0.50 | mAP@0.50:0.95 |
|---|---|---:|---|---:|---:|---:|---:|---:|
| 1 | [ASL Gesture YOLO11n MP](https://huggingface.co/ajdanoff/asl-gesture-yolo11n-mp) | 25 letters, A–Y excluding J and Z | Kaggle ASL Alphabet Dataset converted to YOLO format with MediaPipe-based boxes | 496 images | 0.989 | 0.986 | 0.990 | 0.936 |
| 2 | [ASL Unified YOLO11n MP](https://huggingface.co/ajdanoff/asl-unified-yolo11n-mp) | 36 classes: A–Z and 0–9 | Two Kaggle ASL datasets unified into YOLO format with MediaPipe-based boxes | 1,006 images | 0.942 | 0.940 | 0.961 | 0.911 |
| 3 | [ASL Unified Webcam YOLO11n MP](https://huggingface.co/ajdanoff/asl-unified-webcam-yolo11n-mp) | 36 classes: A–Z and 0–9 | Unified Kaggle data plus custom webcam gesture data and unlabeled background frames | 2,620 instances | 0.951 | 0.958 | 0.982 | 0.932 |
| 4 | [ASL Unified Digits YOLO11n MP](https://huggingface.co/ajdanoff/asl-unified-digits-yolo11n-mp) | 10 digits, 0–9 | Digit-only conversion of the unified dataset; MediaPipe primary, class-matched YOLO fallback, class/image-size-aware centered fallback | 1,003 images, 778 digit instances | **0.989** | **0.982** | **0.990** | **0.933** |
| 5 | [ASL Unified Letters YOLO11n MP](https://huggingface.co/ajdanoff/asl-unified-letters-yolo11n-mp) | 26 letters, A–Z | Letter-only conversion of the unified dataset; MediaPipe primary, class-matched YOLO fallback, class/image-size-aware centered fallback | 2,047 images, 1,811 letter instances | **0.976** | **0.964** | **0.986** | 0.903 |

## Model links

- [ASL Gesture Detector (YOLO11n, MediaPipe boxes)](https://huggingface.co/ajdanoff/asl-gesture-yolo11n-mp)
- [ASL Unified Gesture Detector (YOLO11n, MediaPipe boxes)](https://huggingface.co/ajdanoff/asl-unified-yolo11n-mp)
- [ASL Unified Webcam Gesture Detector (YOLO11n, MediaPipe boxes)](https://huggingface.co/ajdanoff/asl-unified-webcam-yolo11n-mp)
- [ASL Unified Digits Gesture Detector (YOLO11n, MediaPipe boxes)](https://huggingface.co/ajdanoff/asl-unified-digits-yolo11n-mp)
- [ASL Unified Letters Gesture Detector (YOLO11n, MediaPipe boxes)](https://huggingface.co/ajdanoff/asl-unified-letters-yolo11n-mp)

## Digit-only model

[ASL Unified Digits Gesture Detector (YOLO11n, MediaPipe boxes)](https://huggingface.co/ajdanoff/asl-unified-digits-yolo11n-mp)

The digit-only detector was trained to address the project’s original motivation for splitting letter and digit recognition: reducing confusion between important motion letters and visually similar digits.

### Dataset and conversion

The digit dataset was derived from the unified dataset by retaining only digit annotations and images containing at least one digit. The original class IDs for digits were already `0–9`, so no class-ID remapping was required.

The conversion pipeline used:

- MediaPipe HandLandmarker as the primary bounding-box source.
- A class-matched YOLO fallback when MediaPipe failed.
- A two-pass conversion procedure.
- Per-class and per-image-size-bin normalized box statistics.
- A centered fallback box using the mean normalized width and height for the matching class and image-size group.
- A fallback expansion margin to avoid overly narrow boxes.
- Background images without label files to represent no-gesture frames.

### Training configuration

- Architecture: YOLO11n.
- Base weights: `yolo11n.pt`.
- Input size: 512 × 512.
- Batch size: 32.
- Epochs: 100.
- Optimizer: AdamW.
- Initial learning rate: 0.001.
- Final learning-rate fraction: 0.01.
- Cosine learning-rate schedule: enabled.
- Mosaic disabled for the final 10 epochs.
- Early-stopping patience: 30.
- Seed: 42.
- Hardware: NVIDIA Tesla T4, 14,913 MiB.
- Training time: 1.099 hours.

### Validation results

Validation used 1,003 images containing 778 digit instances.

| Class | Instances | Precision | Recall | mAP@0.50 | mAP@0.50:0.95 |
|---|---:|---:|---:|---:|---:|
| 0 | 64 | 0.996 | 0.953 | 0.993 | 0.929 |
| 1 | 87 | 0.999 | 1.000 | 0.995 | 0.925 |
| 2 | 80 | 0.997 | 1.000 | 0.995 | 0.907 |
| 3 | 70 | 0.999 | 1.000 | 0.995 | 0.881 |
| 4 | 74 | 0.992 | 0.946 | 0.986 | 0.960 |
| 5 | 79 | 0.975 | 0.987 | 0.980 | 0.938 |
| 6 | 81 | 0.985 | 0.988 | 0.979 | 0.908 |
| 7 | 83 | 0.971 | 0.976 | 0.983 | 0.945 |
| 8 | 65 | 0.985 | 0.988 | 0.994 | 0.959 |
| 9 | 95 | 0.989 | 0.981 | 0.995 | 0.982 |
| **All** | **778** | **0.989** | **0.982** | **0.990** | **0.933** |

### Comparison with unified model on digits

| Metric | Unified model | Digit-only model | Change |
|---|---:|---:|---:|
| Precision | 0.942 | 0.989 | +0.047 |
| Recall | 0.940 | 0.982 | +0.042 |
| mAP@0.50 | 0.961 | 0.990 | +0.029 |
| mAP@0.50:0.95 | 0.911 | 0.933 | +0.022 |

The digit-only model improves every reported aggregate metric on the same digit validation subset. This supports the decision to separate digit recognition into a specialist detector.

### Observations

- All digits have recall of at least 0.946.
- The lowest recall values are `4` at 0.946 and `0` at 0.953.
- The lowest mAP@0.50:0.95 is `3` at 0.881, indicating less precise localization rather than a major missed-detection problem.
- The model has 2,599,238 parameters and 6.4 GFLOPs.
- Reported validation inference speed was 2.6–3.6 ms per image on a Tesla T4, depending on the validation run.

## Letter-only model

[ASL Unified Letters Gesture Detector (YOLO11n, MediaPipe boxes)](https://huggingface.co/ajdanoff/asl-unified-letters-yolo11n-mp)

The letter-only detector was trained to evaluate whether separating letters from digits improves letter recognition. It covers the complete A–Z alphabet, including `J` and `Z`, which were absent from the first letters-only model.

### Dataset and conversion

The letter dataset was derived from the unified dataset by retaining only letter annotations and images containing at least one letter. It combines images from three resolution groups:

- 400 × 400 source images.
- 224 × 224 source images.
- 640 × 480 webcam images.

The conversion pipeline used:

- MediaPipe HandLandmarker as the primary bounding-box source.
- A class-matched YOLO fallback using the first letters-only model.
- A two-pass conversion procedure.
- Per-class and per-image-size-group normalized box statistics.
- A centered fallback box using the mean normalized width and height for the matching class and image-size group.
- A fallback expansion margin to reduce overly narrow fallback boxes.
- Background images without label files to represent no-gesture frames.

The first YOLO model supports A–Y but not `J` or `Z`. Therefore, it was used as a class-matched fallback only for letters it can recognize. For `J` and `Z`, MediaPipe or a centered fallback was used instead.

### Training configuration

- Architecture: YOLO11n.
- Base weights: `yolo11n.pt`.
- Input size: 512 × 512.
- Batch size: 32.
- Epochs: 100.
- Optimizer: AdamW.
- Initial learning rate: 0.001.
- Final learning-rate fraction: 0.01.
- Cosine learning-rate schedule: enabled.
- Mosaic disabled for the final 10 epochs.
- Early-stopping patience: 30.
- Seed: 42.
- Hardware: NVIDIA Tesla T4, 14,913 MiB.
- Training time: 2.230 hours.

### Validation results

Validation used 2,047 images containing 1,811 letter instances.

| Letter | Instances | Precision | Recall | mAP@0.50 | mAP@0.50:0.95 |
|---|---:|---:|---:|---:|---:|
| A | 122 | 0.989 | 0.992 | 0.995 | 0.960 |
| B | 85 | 0.998 | 1.000 | 0.995 | 0.973 |
| C | 125 | 0.968 | 0.896 | 0.985 | 0.896 |
| D | 128 | 0.988 | 0.984 | 0.994 | 0.938 |
| E | 107 | 0.979 | 0.981 | 0.994 | 0.960 |
| F | 100 | 0.997 | 1.000 | 0.995 | 0.977 |
| G | 32 | 0.992 | 1.000 | 0.995 | 0.949 |
| H | 36 | 0.967 | 1.000 | 0.994 | 0.930 |
| I | 35 | 0.996 | 1.000 | 0.995 | 0.862 |
| J | 9 | 0.971 | 1.000 | 0.995 | 0.968 |
| K | 35 | 0.992 | 1.000 | 0.995 | 0.889 |
| L | 96 | 0.990 | 0.990 | 0.995 | 0.959 |
| M | 32 | 0.967 | 0.812 | 0.941 | 0.768 |
| N | 28 | 0.955 | 1.000 | 0.975 | 0.882 |
| O | 26 | 0.877 | 0.885 | 0.910 | 0.807 |
| P | 103 | 0.961 | 0.854 | 0.974 | 0.887 |
| Q | 41 | 0.974 | 0.976 | 0.979 | 0.876 |
| R | 121 | 0.990 | 0.992 | 0.995 | 0.933 |
| S | 133 | 0.980 | 0.940 | 0.992 | 0.917 |
| T | 128 | 0.984 | 0.964 | 0.983 | 0.923 |
| U | 121 | 0.978 | 0.843 | 0.980 | 0.916 |
| V | 35 | 0.973 | 0.943 | 0.992 | 0.922 |
| W | 33 | 0.993 | 1.000 | 0.995 | 0.876 |
| X | 39 | 0.993 | 1.000 | 0.995 | 0.874 |
| Y | 41 | 0.950 | 1.000 | 0.995 | 0.772 |
| Z | 20 | 0.986 | 1.000 | 0.995 | 0.878 |
| **All** | **1,811** | **0.976** | **0.964** | **0.986** | **0.903** |

### Comparison with unified model on letters

| Metric | Unified model | Letter-only model | Change |
|---|---:|---:|---:|
| Precision | 0.951 | 0.976 | +0.025 |
| Recall | 0.958 | 0.964 | +0.006 |
| mAP@0.50 | 0.982 | 0.986 | +0.004 |
| mAP@0.50:0.95 | 0.932 | 0.903 | -0.029 |

The letter-only model improves precision, recall, and mAP@0.50 relative to the unified model’s reported letter metrics. However, its mAP@0.50:0.95 is lower, indicating more variable localization quality across letters. Because the letter-only model used a different dataset conversion and training procedure, this is not a controlled comparison and should not be interpreted as proof that letter separation alone caused the mAP@0.50:0.95 change.

### Observations

- The key motion-command letters perform strongly:
  - `A`: recall 0.992, mAP@0.50 0.995.
  - `B`: recall 1.000, mAP@0.50 0.995.
  - `F`: recall 1.000, mAP@0.50 0.995.
  - `L`: recall 0.990, mAP@0.50 0.995.
  - `R`: recall 0.992, mAP@0.50 0.995.
  - `D`: recall 0.984, mAP@0.50 0.994.
- `U` is the main command-letter concern: recall is 0.843, meaning approximately 16% of validation `U` instances were missed.
- `M`, `P`, `O`, and `C` are the weakest general alphabet classes by recall: 0.812, 0.854, 0.885, and 0.896 respectively.
- `M` has the lowest mAP@0.50:0.95 at 0.768.
- `J` and `Z` have only 9 and 20 validation instances, so their high reported metrics should not be treated as strong evidence of generalization.
- The model has 2,603,126 parameters and 6.5 GFLOPs.
- Reported validation inference speed was 1.6–2.7 ms per image on a Tesla T4, depending on the validation run.

## Shared webcam benchmark results

Two held-out webcam benchmark datasets have been published to evaluate the models outside their respective training and validation distributions.

| Benchmark | Images | Images per class | Purpose |
|---|---:|---:|---|
| [ASL Webcam Benchmark — Original](https://huggingface.co/datasets/ajdanoff/asl-webcam-benchmark-original) | 36 | 1 | Quick single-frame smoke test |
| [ASL Webcam Benchmark — Augmented](https://huggingface.co/datasets/ajdanoff/asl-webcam-benchmark-augmented) | 216 | 6 | Robustness to controlled image transformations |

Both benchmarks use a shared 36-class YOLO label space:

| Class IDs | Symbols |
|---:|---|
| 0–9 | `0`–`9` |
| 10–35 | `A`–`Z` |

### Evaluation protocol

Models are evaluated using symbol-based matching:

1. Convert the ground-truth class ID to its symbol using the shared 36-class mapping.
2. Run the selected model.
3. Convert the model’s predicted class ID to a symbol using that model’s own `names` mapping.
4. Count a true positive only when the predicted symbol matches the ground-truth symbol and the predicted box has IoU of at least 0.45.

This protocol correctly supports the unified model, digit-only model, and letter-only model despite their different internal class-index ranges:

| Model | Internal class IDs | Evaluated symbols |
|---|---:|---|
| Unified model | 0–35 | `0–9`, `A–Z` |
| Digit-only model | 0–9 | `0–9` |
| Letter-only model | 0–25 | `A–Z` |

### Original benchmark results

| Model | Ground-truth objects | True positives | Recall |
|---|---:|---:|---:|
| Unified model | 36 | 16 | 44.44% |
| Digit-only model | 10 | 6 | 60.00% |
| Letter-only model | 26 | 10 | 38.46% |

The original benchmark contains only one image per gesture class. Therefore, each class contributes either a successful detection or a missed detection, and the results should be interpreted as a compact smoke test rather than a stable estimate of real-world performance.

### Augmented benchmark results

| Model | Ground-truth objects | True positives | Recall |
|---|---:|---:|---:|
| Unified model | 216 | 52 | 24.07% |
| Digit-only model | 60 | 28 | 46.67% |
| Letter-only model | 156 | 47 | 30.13% |

The augmented benchmark contains the original image plus five deterministic augmented variants for every class. The transformations may include crop, resize, rotation, translation, scaling, horizontal flip, brightness and contrast changes, gamma correction, HSV changes, blur, Gaussian noise, and JPEG compression.

### Interpretation

The lower augmented recall indicates that the current augmentation pipeline is substantially harder than the models’ training and validation distributions.

The results do not indicate that the letter-only model is inherently weak: its own 26-class validation recall is 0.964 and mAP@0.50 is 0.986. Instead, the shared webcam benchmark reveals a domain gap between the specialist models’ training data and the selected webcam test images.

The class-level results identify specific failure patterns. On the augmented benchmark, the letter-only model detects no variants of `C`, `G`, `J`, `K`, `M`, `N`, `Q`, `Y`, or `Z`. Before retraining, inspect the original image and all augmented variants for these classes to determine whether horizontal flipping, strong photometric transformations, crop-induced box misalignment, or a genuine model-generalization gap causes the failures.

### Benchmark limitations

- The original benchmark has only one image per class.
- All augmented variants derive from the same 36 source webcam images.
- The benchmark is therefore not yet a large multi-session held-out test set.
- Results should not be used alone to select a final production model.
- A larger held-out set with multiple original frames per class is needed for stable per-class metrics and confidence intervals.

### Benchmark downloads

- [ASL Webcam Benchmark — Original](https://huggingface.co/datasets/ajdanoff/asl-webcam-benchmark-original)
- [ASL Webcam Benchmark — Augmented](https://huggingface.co/datasets/ajdanoff/asl-webcam-benchmark-augmented)
- [GitHub release v1.0.0](https://github.com/ajdanoff/gesture-recognition-for-mobile-robot-swarm-control/releases/tag/v1.0.0)

## What the results show

### Digit separation was successful

The digit-only model provides a clear improvement over the unified model on the digit validation subset:

- Precision increased from 0.942 to 0.989.
- Recall increased from 0.940 to 0.982.
- mAP@0.50 increased from 0.961 to 0.990.
- mAP@0.50:0.95 increased from 0.911 to 0.933.

This is the strongest evidence so far that separating digits into a specialist detector improves recognition quality.

### Letter separation shows promise

The letter-only model improves precision, recall, and mAP@0.50 relative to the unified model’s reported letter metrics. However, its mAP@0.50:0.95 is lower, and its conversion and training procedure differ from the unified model’s.

Therefore, the letter-only model is promising but not yet conclusively better than the unified model for all letter classes. The shared webcam benchmark further shows that both models require additional evaluation on a larger, multi-session held-out webcam dataset.

### Shared benchmark reveals domain gap

The shared webcam benchmark results are substantially lower than the models’ validation results. This is expected because the benchmark uses a very small number of original webcam images per class and, in the augmented case, applies transformations that may be more aggressive than the models’ training augmentation.

The benchmark is useful for identifying weak gesture classes and evaluating robustness to transformations, but it should not yet be treated as a definitive comparison between the unified and specialist models.

## Citations

```bibtex
@misc{jdanoff2026aslgestureyolo11nmp,
  author       = {Alexander Jdanoff},
  title        = {{ASL Gesture Detector (YOLO11n, MediaPipe boxes)}},
  year         = {2026},
  howpublished = {\url{[https://huggingface.co/ajdanoff/asl-gesture-yolo11n-mp](https://huggingface.co/ajdanoff/asl-gesture-yolo11n-mp)}},
  note         = {YOLO11n model for ASL alphabet gestures A-Y excluding J and Z, trained with MediaPipe-based bounding boxes.}
}
```

```bibtex
@misc{jdanoff2026aslunifiedyolo11nmp,
  author       = {Alexander Jdanoff},
  title        = {{ASL Unified Gesture Detector (YOLO11n, MediaPipe boxes)}},
  year         = {2026},
  howpublished = {\url{[https://huggingface.co/ajdanoff/asl-unified-yolo11n-mp](https://huggingface.co/ajdanoff/asl-unified-yolo11n-mp)}},
  note         = {YOLO11n model for 36 ASL digit and letter gestures, trained with MediaPipe-based bounding boxes.}
}
```

```bibtex
@misc{jdanoff2026aslunifiedwebcamyolo11nmp,
  author       = {Alexander Jdanoff},
  title        = {{ASL Unified Webcam Gesture Detector (YOLO11n, MediaPipe boxes)}},
  year         = {2026},
  howpublished = {\url{[https://huggingface.co/ajdanoff/asl-unified-webcam-yolo11n-mp](https://huggingface.co/ajdanoff/asl-unified-webcam-yolo11n-mp)}},
  note         = {YOLO11n model for 36 ASL digit and letter gestures, trained with unified Kaggle and webcam data.}
}
```

```bibtex
@misc{jdanoff2026aslunifieddigitsyolo11nmp,
  author       = {Alexander Jdanoff},
  title        = {{ASL Unified Digits Gesture Detector (YOLO11n, MediaPipe boxes)}},
  year         = {2026},
  howpublished = {\url{[https://huggingface.co/ajdanoff/asl-unified-digits-yolo11n-mp](https://huggingface.co/ajdanoff/asl-unified-digits-yolo11n-mp)}},
  note         = {YOLO11n model for ASL digit gestures 0-9, trained with MediaPipe-based bounding boxes.}
}
```

```bibtex
@misc{jdanoff2026aslunifiedlettersyolo11nmp,
  author       = {Alexander Jdanoff},
  title        = {{ASL Unified Letters Gesture Detector (YOLO11n, MediaPipe boxes)}},
  year         = {2026},
  howpublished = {\url{[https://huggingface.co/ajdanoff/asl-unified-letters-yolo11n-mp](https://huggingface.co/ajdanoff/asl-unified-letters-yolo11n-mp)}},
  note         = {YOLO11n model for ASL alphabet gestures A-Z, trained with MediaPipe-based bounding boxes.}
}
```

```bibtex
@misc{jdanoff2026aslwebcambenchmarks,
  author       = {Alexander Jdanoff},
  title        = {{ASL Webcam Gesture Detection Benchmark Suite}},
  year         = {2026},
  howpublished = {\url{[https://github.com/ajdanoff/gesture-recognition-for-mobile-robot-swarm-control/releases/tag/v1.0.0](https://github.com/ajdanoff/gesture-recognition-for-mobile-robot-swarm-control/releases/tag/v1.0.0)}},
  note         = {Original and augmented held-out webcam benchmark datasets for YOLO-based ASL gesture detection.}
}
```