# ASL Model Survey and Evaluation

This page tracks public ASL-related datasets and models that may inform the project. ASL recognition is not the same task as recognizing this project’s custom command gestures; listed models are candidates for research or transfer-learning evaluation, not presumed drop-in replacements.

## Candidate resources

### Real-Time Sign Language Translator

[Hugging Face model page](https://huggingface.co/huzaifanasirrr/realtime-sign-language-translator)

The model card describes a ResNet18 image classifier for static ASL alphabet letters, combined with MediaPipe hand detection. It reports 26 letter classes and gives benchmark results on its stated test setup. Those figures are claims from the model card and should not be treated as expected performance on our camera, data, or command gestures. The card also lists limitations including static gestures and sensitivity to differences from its training setup. [24]

**Potential relevance:** useful as a comparison point for static hand-shape classification and hand-region preprocessing.

**Caveat:** it is not a video-sequence model for our command grammar, and its reported accuracy may not transfer to our environment.

### American Sign Language video dataset

[Hugging Face dataset page](https://huggingface.co/datasets/akasheroor/American-Sign-Language-Dataset)

The dataset card describes video data associated with ASL words and a CSV mapping labels to video paths. Before using it, inspect the actual files, label quality, provenance, license, and train/test split. The card reports a large collection, but its visible dataset viewer exposes only a small sample; verify availability and integrity before planning experiments around the full stated size. [49]

**Potential relevance:** a possible resource for studying video-based gesture recognition, subject to data and licensing checks.

**Caveat:** ASL signs and our custom robot commands have different labels and semantics. This dataset should not be treated as labeled training data for our command vocabulary.

## Evaluation record

For every candidate, record:

| Field | What to document |
|---|---|
| Model or dataset | Exact Hugging Face repository and revision |
| Task | Static letters, fingerspelling, word signs, or video classification |
| Labels | Classes and label mapping |
| Modality | Image, video, pose, or other |
| License | License stated by the repository and any constraints |
| Hardware | Device used for inference |
| Evaluation | Our own held-out data results |
| Integration result | Reused, fine-tuned, benchmark-only, or rejected |

## Evaluation policy

- Pin repository revisions and save the model card and license details used in the evaluation.
- Evaluate on our own held-out recordings; do not compare published scores across incompatible datasets as if they were directly comparable.
- Check class definitions, preprocessing, and whether the model handles static or dynamic signs.
- Keep third-party model and dataset claims clearly attributed to their model cards.
- Promote a resource to the project pipeline only after testing accuracy, latency, robustness, licensing, and compatibility.