# Gesture Recognition for Mobile Robot Swarm Control

Welcome to the wiki for the **gesture-swarm-ros2** project. This project implements a ROS 2-based system for controlling a mobile robot swarm using hand gestures captured by a standard webcam.

## Overview

The system allows a human operator to issue high-level commands to a swarm of robots by performing gestures in front of a camera. Commands include:

- **Motion commands**: `stop`, `forward`, `back`, `left`, `right`, `up`, `down`.
- **Task commands**: e.g. formation changes, ID assignment, and other swarm-level behaviors.

The current implementation uses:

- A **YOLO-based gesture detector** that classifies hand gestures into symbols (letters, digits, and special markers).
- A **temporal RANSAC parser** that infers robust commands from noisy symbol streams.
- A **swarm controller** that executes commands on simulated turtles (with an eye toward deployment on real robots).

## Key components

- **[Roadmap](Roadmap)** – Current status, limitations, and planned development (v1 improvements and v2 multimodal vision–language direction).
- Detector node (YOLO-based symbol recognition).
- Command parser node (RANSAC-based temporal consensus).
- Swarm controller node (command execution on simulated/real robots).

## Getting started

For setup and usage instructions, see the main repository:

- **Code & README**: https://github.com/ajdanoff/gesture-swarm-ros2

Typical workflow:

1. Launch the gesture detector node (YOLO model + webcam).
2. Launch the command parser node (RANSAC consensus).
3. Launch the swarm controller node (turtlesim or real-robot backend).
4. Perform gestures in front of the camera to control the swarm.

Detailed commands, dependencies, and configuration options are documented in the repository README.

## Architecture (high level)

1. **Camera → Gesture detector**  
   - Input: video frames from a webcam.  
   - Output: symbol stream (`A`, `B`, `F`, `L`, `R`, digits, etc.) on `/gesture/symbol`.

2. **Symbol stream → Command parser**  
   - Maintains a rolling buffer of recent symbols.  
   - Applies temporal RANSAC consensus to infer commands.  
   - Publishes commands as JSON on `/swarm/command`.

3. **Commands → Swarm controller**  
   - Subscribes to `/swarm/command`.  
   - Maps commands to motion and task behaviors for the swarm.

## Benchmark datasets

Two held-out webcam benchmark datasets are available for evaluating YOLO-based
ASL digit and letter gesture detectors.

| Dataset | Images | Images per class | Purpose |
|---|---:|---:|---|
| [ASL Webcam Benchmark — Original](https://huggingface.co/datasets/ajdanoff/asl-webcam-benchmark-original) | 36 | 1 | Quick single-frame smoke test |
| [ASL Webcam Benchmark — Augmented](https://huggingface.co/datasets/ajdanoff/asl-webcam-benchmark-augmented) | 216 | 6 | Robustness to controlled transformations |

Both datasets use the shared 36-class YOLO label space:

| Class IDs | Symbols |
|---:|---|
| 0–9 | `0`–`9` |
| 10–35 | `A`–`Z` |

The exact class order is:

```text
0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
A, B, C, D, E, F, G, H, I, J,
K, L, M, N, O, P, Q, R, S, T,
U, V, W, X, Y, Z
```

## Download

- [Original benchmark — Hugging Face](https://huggingface.co/datasets/ajdanoff/asl-webcam-benchmark-original)
- [Augmented benchmark — Hugging Face dataset](https://huggingface.co/datasets/ajdanoff/asl-webcam-benchmark-augmented)
- [GitHub release v1.0.0](https://github.com/ajdanoff/asl-gesture-recognition/releases/tag/v1.0.0)
- `asl-webcam-benchmark-original-v1.0.0.zip`
- `asl-webcam-benchmark-augmented-v1.0.0.zip`

## Future direction

The long-term goal is to replace or complement the symbol-based pipeline with a **multimodal vision–language model** that:

- Takes short video clips of gestures as input.
- Directly outputs textual command descriptions.
- Optionally leverages geometric deep learning (pose graphs, equivariant models) for improved robustness.

See the [Roadmap](Roadmap) page for details on planned milestones.

## Contributing

Contributions are welcome in areas such as:

- Improving gesture detection (data, models, fusion strategies).
- Enhancing temporal filtering (Kalman, smoothers, advanced RANSAC).
- Building datasets and training multimodal models.
- Integrating with real robot platforms.

For contribution guidelines, see the main repository and the [Roadmap](Roadmap) page.

---

This wiki will grow as the project evolves. Start with the [Roadmap](Roadmap) to understand where the project is heading, and the main repo README to get the system running.