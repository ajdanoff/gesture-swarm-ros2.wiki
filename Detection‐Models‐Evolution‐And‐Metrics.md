# ASL Detection Models: Evolution and Metrics

This page tracks the evolution of the project’s YOLO11n ASL gesture detectors. It describes how the training data and target deployment domain changed, and how validation precision, recall, and mAP changed across the published models.

The reported metrics come from each model card’s validation split. Because the splits and validation-set sizes differ, treat cross-model comparisons as descriptive rather than a controlled benchmark.

## Model comparison

| Model | Data and task | Validation set | Precision | Recall | mAP@0.50 | mAP@0.50:0.95 |
|---|---|---:|---:|---:|---:|---:|
| [ASL Gesture YOLO11n MP](https://huggingface.co/ajdanoff/asl-gesture-yolo11n-mp) | ASL letters A–Y, excluding J and Z; custom YOLO-format dataset derived from the Kaggle ASL Alphabet Dataset, with MediaPipe-based boxes | 496 images | 0.989 | 0.986 | 0.990 | 0.936 |
| [ASL Unified YOLO11n MP](https://huggingface.co/ajdanoff/asl-unified-yolo11n-mp) | 36 classes: A–Z and 0–9; unified data derived from two Kaggle ASL datasets, converted to YOLO format with MediaPipe-based boxes | 1,006 images | 0.942 | 0.940 | 0.961 | 0.911 |
| [ASL Unified Webcam YOLO11n MP](https://huggingface.co/ajdanoff/asl-unified-webcam-yolo11n-mp) | Same 36-class vocabulary, with custom webcam gesture data and unlabeled background frames added to improve webcam-domain behavior and reduce false positives | 2,620 instances | 0.951 | 0.958 | 0.982 | 0.932 |

All three use YOLO11n. The first model uses 416×416 input; the two unified models use 512×512 input. The webcam model’s validation size is stated as **2,620 instances**, whereas the first two cards state image counts. These are different units and should not be presented as directly comparable dataset sizes.

## Model 1: Gesture-focused

[ajdanoff/asl-gesture-yolo11n-mp](https://huggingface.co/ajdanoff/asl-gesture-yolo11n-mp)

The initial detector targets ASL alphabet gestures from **A through Y**, excluding J and Z because those classes are absent from its source dataset. It is trained on a custom YOLO-format conversion of the Kaggle ASL Alphabet Dataset, using MediaPipe-based bounding boxes.

- Classes: 25 letters, A–Y excluding J and Z.
- Input size: 416×416.
- Validation set: 496 images.
- Precision: 0.989.
- Recall: 0.986.
- mAP@0.50: 0.990.
- mAP@0.50:0.95: 0.936.

This provides a strong letters-only baseline on its validation split. Its class vocabulary does not include digits, so it cannot directly recognize numeric symbols in the command stream.

## Model 2: Unified letters and digits

[ajdanoff/asl-unified-yolo11n-mp](https://huggingface.co/ajdanoff/asl-unified-yolo11n-mp)

The next model expands the task to **36 classes** by combining the ASL Alphabet Dataset with a second Kaggle ASL dataset containing digits and the full alphabet, including J and Z. The datasets were converted to YOLO detection format, assigned a unified class mapping, and split 80/20 into training and validation data. Filenames were prefixed by source and class to avoid collisions.

- Classes: A–Z and 0–9.
- Input size: 512×512.
- Validation set: 1,006 images.
- Precision: 0.942.
- Recall: 0.940.
- mAP@0.50: 0.961.
- mAP@0.50:0.95: 0.911.

Compared with the letters-only model, the reported aggregate metrics are lower: precision by 0.047, recall by 0.046, mAP@0.50 by 0.029, and mAP@0.50:0.95 by 0.025. This coincides with a larger, more varied 36-class task and a different validation set. It does **not** establish that adding the digit classes caused the decrease: the model’s class set, input size, data sources, and validation split changed together.

Per-class results show variation within the unified model. For example, class `2` has precision 0.790 and recall 0.750, while several key motion classes score higher. The model card reports `R` at 0.868 precision and 0.885 recall, making it a class to monitor in the control pipeline.

## Model 3: Webcam-adapted unified model

[ajdanoff/asl-unified-webcam-yolo11n-mp](https://huggingface.co/ajdanoff/asl-unified-webcam-yolo11n-mp)

The third model retains the unified 36-class vocabulary and adds data intended to better match real webcam use:

- Public Kaggle ASL datasets used in the unified model.
- Custom webcam background frames with no hand present, included without gesture labels to teach the detector to return no detection in those scenes.
- Custom webcam gesture frames for digits 0–9 and selected letters: A, B, F, L, R, U, D, E, C, T, S, and P.
- MediaPipe-based bounding boxes and the unified 36-class mapping.

The reported validation metrics are:

- Precision: 0.951.
- Recall: 0.958.
- mAP@0.50: 0.982.
- mAP@0.50:0.95: 0.932.
- Validation set: 2,620 instances.

Relative to the unified model’s reported aggregate metrics, the webcam model is higher by 0.009 in precision, 0.018 in recall, 0.021 in mAP@0.50, and 0.021 in mAP@0.50:0.95. This improvement is consistent with the aim of webcam adaptation, but the validation sets are not documented as identical; therefore, the difference should not be attributed solely to the added webcam data without a shared test-set evaluation.

The command-class metrics are especially relevant to the robot-control use case:

| Class | Precision | Recall | mAP@0.50 | mAP@0.50:0.95 |
|---|---:|---:|---:|---:|
| A (stop) | 0.987 | 0.991 | 0.995 | 0.976 |
| B (back) | 0.995 | 1.000 | 0.995 | 0.983 |
| F (forward) | 0.987 | 0.991 | 0.988 | 0.982 |
| L (left) | 0.990 | 0.991 | 0.993 | 0.971 |
| R (right) | 0.954 | 0.949 | 0.978 | 0.948 |
| U (up) | 0.901 | 0.739 | 0.927 | 0.840 |
| D (down) | 0.980 | 0.983 | 0.994 | 0.956 |
| P (period) | 0.923 | 0.899 | 0.977 | 0.941 |

The card reports digit precision of at least 0.926, recall of at least 0.918, mAP@0.50 of at least 0.943, and mAP@0.50:0.95 of at least 0.884. The low recall for `U` is a specific remaining weakness to investigate if `up` is an important command.

## What changed and what the metrics suggest

1. **The task expanded.** The first model recognizes 25 letters; the second adds digits and the missing letters J and Z, producing 36 classes. Aggregate metrics decreased on the reported validation results, while the model became capable of representing a broader symbol vocabulary.
2. **The data sources were unified.** The second model combines two datasets, harmonizes their class mapping, and converts annotations to a common YOLO format using MediaPipe-based boxes.
3. **The training data became more deployment-specific.** The webcam model adds custom webcam gesture examples and unlabeled background frames. Its reported aggregate metrics rise relative to the unified model, and the card reports strong results for several key command classes.
4. **Some command risks remain.** The webcam model’s `U` recall is 0.739, while its other listed motion-command recalls are higher. The unified model also has weaker reported results for some classes, including `2` and `R`.

These are observations across the reported model cards, not a controlled causal study. In particular, the validation set differs between model cards, so the metric changes combine possible effects from data, task size, input resolution, training, and evaluation-set composition.

## Recommended next evaluation

To measure whether webcam data itself improves performance, evaluate all three model versions on the same fixed, held-out webcam test set.

- Include the same examples and labels for every model comparison.
- Report per-class precision, recall, mAP@0.50, and mAP@0.50:0.95.
- Include no-hand/background frames and report false detections during idle periods.
- Split by recording session or performer where possible, so near-duplicate footage does not appear in both training and test sets.
- Report command-level success and false-command rates after temporal filtering and parsing.
- Record inference latency and FPS on the same hardware and input settings.

## Efficiency and deployment notes

The model cards specify YOLO11n and the input resolution, but do not provide comparable model-file sizes, latency, FPS, or hardware measurements. Add those results only after benchmarking the three versions under the same conditions.

| Model | Input size | Weights size | Latency / FPS | Hardware | Command-level results |
|---|---:|---:|---:|---|---|
| Gesture YOLO11n MP | 416×416 | To measure | To measure | To record | To measure |
| Unified YOLO11n MP | 512×512 | To measure | To measure | To record | To measure |
| Unified Webcam YOLO11n MP | 512×512 | To measure | To measure | To record | To measure |

## Model links

- [ASL Gesture Detector (YOLO11n, MediaPipe boxes)](https://huggingface.co/ajdanoff/asl-gesture-yolo11n-mp)
- [ASL Unified Gesture Detector (YOLO11n, MediaPipe boxes)](https://huggingface.co/ajdanoff/asl-unified-yolo11n-mp)
- [ASL Unified Webcam Gesture Detector (YOLO11n, MediaPipe boxes)](https://huggingface.co/ajdanoff/asl-unified-webcam-yolo11n-mp)