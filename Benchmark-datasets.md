# Benchmark datasets

This project uses two held-out webcam benchmark datasets to evaluate gesture
detectors independently from training and validation data.

## Datasets

### Original benchmark

The original benchmark contains 36 webcam images, one for each ASL digit or
letter gesture class. It is a compact single-frame smoke test.

Because it contains only one image per class, it should not be used alone for
model selection or statistical comparison.

**Hugging Face:**  
https://huggingface.co/datasets/ajdanoff/asl-webcam-benchmark-original

### Augmented benchmark

The augmented benchmark contains 216 images: 36 original images and five
deterministic augmented variants per original image.

It measures robustness to controlled transformations including crop, resize,
rotation, translation, scaling, horizontal flip, brightness and contrast
changes, gamma correction, HSV changes, blur, Gaussian noise, and JPEG
compression.

**Hugging Face:**  
https://huggingface.co/datasets/ajdanoff/asl-webcam-benchmark-augmented

## Label format

Both datasets use YOLO detection labels:

```text
class_id x_center y_center width height
```

All coordinates are normalized to image width and height.

## Shared class mapping

| Class IDs | Symbols |
|---:|---|
| 0–9 | `0`–`9` |
| 10–35 | `A`–`Z` |

## Evaluation protocol

Models are evaluated using symbol-based matching:

1. Read the ground-truth class ID from the shared 36-class YOLO label.
2. Convert it to its symbol, for example `7` or `F`.
3. Run the selected model.
4. Convert the model’s predicted class ID to a symbol using that model’s own
   `names` mapping.
5. Count a true positive only when the predicted symbol matches the ground-truth
   symbol and the predicted box has IoU of at least 0.45.

This protocol correctly supports models with different internal class-index
ranges.

## Model evaluation domains

| Model | Internal class IDs | Evaluated symbols |
|---|---:|---|
| Unified model | 0–35 | `0–9`, `A–Z` |
| Digit-only model | 0–9 | `0–9` |
| Letter-only model | 0–25 | `A–Z` |

## Current results

| Model | Original recall | Augmented recall |
|---|---:|---:|
| Unified | 44.44% | 24.07% |
| Digit-only | 60.00% | 46.67% |
| Letter-only | 38.46% | 30.13% |

## Interpretation

The lower augmented recall shows that the current augmentation pipeline is
substantially harder than the models’ training and validation distributions.

The original benchmark has only one image per class, so each class contributes
either a success or a failure. The augmented benchmark has six images per class,
but all variants derive from those same 36 source images.

Before retraining, inspect the original image and all augmented variants for
classes with zero recall. In particular, determine whether horizontal flipping,
strong photometric transformations, crop-induced box misalignment, or a genuine
model-generalization gap causes the failure.

## Release

The archived datasets are available in GitHub release
[v1.0.0](https://github.com/ajdanoff/gesture-recognition-for-mobile-robot-swarm-control/releases/tag/v1.0.0):

- `asl-webcam-benchmark-original-v1.0.0.zip`
- `asl-webcam-benchmark-augmented-v1.0.0.zip`