# Data Collection Guide

This guide describes a repeatable way to collect video for training and evaluating gesture-recognition models.

## Define the labels first

Create a versioned label list before recording. For each label, document:

- The gesture or symbol it represents.
- Whether it is static or requires motion over time.
- The expected command and any safety implications.
- Similar-looking labels that are known to cause confusion.

Keep command labels distinct from detector labels. For example, a visual symbol such as `F` may map to the command `forward`.

## Recording protocol

For each gesture:

- Record multiple short clips, including a neutral period before and after the gesture.
- Vary distance, hand position, speed, orientation, background, and lighting.
- Include examples from different sessions; where feasible, include multiple performers.
- Record negative examples: no hand, transitions between signs, partial occlusion, and visually similar non-target gestures.
- Keep the camera setup and recording settings documented.

Do not let near-identical frames from the same recording leak across training and test splits. Split by recording session or performer when possible, so evaluation measures generalization rather than memorization.

## Suggested dataset layout

```text
dataset/
  README.md
  labels.csv
  videos/
    forward/
    stop/
    left/
    right/
  splits/
    train.csv
    validation.csv
    test.csv
```

Each metadata row should include at least:

```text
clip_path,label,performer_id,session_id,lighting,viewpoint,notes
```

Avoid putting personal or sensitive information in filenames or metadata.

## Quality checks

Before training:

- Confirm every clip has a valid label and can be decoded.
- Check class balance and identify missing or underrepresented conditions.
- Remove corrupted clips and document exclusions.
- Review samples from every class and split.
- Verify that related frames or clips from one recording session do not cross data splits.

## Evaluation

Report metrics at both frame and command level where applicable:

- Per-class precision, recall, and F1.
- Confusion matrix, especially for critical confusions such as letters versus digits.
- Command-level success rate over full gesture sequences.
- False command rate during idle or transition periods.
- Inference latency and achieved frame rate.

Keep a fixed test set for comparisons between model versions. Record the dataset version, model checkpoint, preprocessing, and evaluation settings for every result.

## Licensing and reuse

Before using an external dataset or pretrained model:

- Check its license and stated permitted uses.
- Record the source, version, license, and any required attribution.
- Do not assume that a dataset or model is suitable for this project merely because it is hosted publicly.