# Roadmap – Gesture Recognition for Mobile Robot Swarm Control

This page outlines the current status and planned development path for the gesture-based control system for a mobile robot swarm. The system enables a human operator to issue high-level commands (motion and task) to the swarm using hand gestures in front of a webcam.

## Project goal

Enable intuitive, real-time control of a robot swarm via visual gestures, with:

- Robust symbol/command recognition under realistic conditions (lighting changes, motion blur, occlusions).
- Low-latency command inference suitable for interactive control.
- A clear path from a symbol-based pipeline to a learned multimodal (vision + language) gesture interpreter.

## Current architecture (v1)

The current implementation follows a modular ROS 2 pipeline:

1. **Gesture detector node**  
   - Uses a YOLO-based detector to classify hand gestures into symbols (e.g. `A`, `B`, `F`, `L`, `R`, `U`, `D`, `T`, digits, etc.).  
   - Publishes a stream of symbols on `/gesture/symbol`.

2. **Command parser node**  
   - Maintains a rolling buffer of recent symbols.  
   - Applies a **temporal RANSAC consensus** to infer robust motion commands (`stop`, `forward`, `back`, `left`, `right`, `up`, `down`).  
   - Supports basic structural parsing for task commands (e.g. `T ...` sequences).  
   - Publishes commands as JSON on `/swarm/command`.

3. **Swarm controller node**  
   - Subscribes to `/swarm/command`.  
   - Maps commands to behaviors for simulated turtles (or real robots).  
   - Handles motion commands and task-level behaviors (e.g. formation, subscribe/ID assignment).

Key features already implemented:

- Temporal RANSAC parser for robust motion command inference.
- Rolling window buffering and immediate command publishing upon consensus.
- JSON-encoded command messages compatible with downstream controllers.

Main limitations:

- Confusion between visually similar symbols (e.g. `F` vs digits like `3`, `9`) reduces recognition reliability.
- Symbol-level errors propagate to the command parser, sometimes preventing consensus.
- No explicit modeling of temporal dynamics beyond the RANSAC window.

## Near-term improvements (v1.x)

These tasks aim to harden the current symbol-based pipeline before moving to learned multimodal models.

### 1. Improve detection quality

**Goal:** Reduce symbol confusion, especially for critical motion signs (`F`, `B`, `L`, `R`, etc.).

**Planned actions:**

- Train **two separate YOLO models**:
  - **Letter model**: classes `A–Z`.
  - **Digit model**: classes `0–9`.
- Fuse predictions from both models per frame:
  - Combine top letter and top digit predictions with a confidence-based rule.
  - Optionally bias towards letters for kinematically important gestures.
- Integrate fusion into the detector node and publish:
  - `{ "symbol": "...", "confidence": ... }` on `/gesture/symbol`.

**Success criteria:**

- Marked reduction in misclassification between `F` and digits.
- Higher effective symbol accuracy in recorded test sequences.

### 2. Add temporal smoothing (Kalman / smoother)

**Goal:** Reduce jitter in the symbol stream and improve temporal consistency.

**Planned actions:**

- Implement a **symbol-level smoother** (e.g. discrete Kalman-like exponential smoother) in the detector node.
- Input: fused `(symbol, confidence)` per frame.
- Output: smoothed `(symbol, confidence)` stream to `/gesture/symbol`.

**Success criteria:**

- Fewer rapid symbol flips in steady gestures.
- Improved RANSAC consensus rate for short, noisy gesture sequences.

### 3. Confidence-aware RANSAC parser

**Goal:** Make the command parser use confidence information, not just symbol counts.

**Planned actions:**

- Extend `TemporalRansacParser` to accept weighted votes:
  - Replace simple counts with confidence-weighted sums.
  - Compute inlier ratios based on total confidence mass per symbol.
- Tune thresholds (`inlier_ratio_thresh`, `min_buffer_size`) with the new weighted scheme.

**Success criteria:**

- More reliable command inference in borderline cases.
- Ability to lower `min_buffer_size` or `inlier_ratio_thresh` without increasing false positives.

### 4. Testing, documentation, and demos

**Goal:** Make the system easy to evaluate, demonstrate, and extend.

**Planned actions:**

- Add simple test scripts:
  - Simulated symbol streams with injected noise.
  - Offline evaluation of detection + parsing on recorded videos.
- Document:
  - How to run the full pipeline (detector → parser → swarm controller).
  - How to retrain letter/digit models.
  - Parameter tuning guidelines (RANSAC, fusion bias, smoother alpha).
- Record short demo videos:
  - Issuing motion commands (`forward`, `left`, `stop`).
  - Issuing at least one task command (e.g. `T ...`).

**Success criteria:**

- A new contributor can launch the system and reproduce basic demos following the README.
- Clear instructions for collecting new gesture data and retraining models.

## Mid-term direction (v2): Multimodal vision–language gesture model

Once the v1 pipeline is robust, we will explore a learned end-to-end gesture interpreter.

### Concept

Train a **multimodal model** that maps short video clips of gestures directly to textual command descriptions:

- **Visual modality**: video encoder (e.g. Vision Transformer over frames, possibly with temporal attention).
- **Language modality**: text encoder/decoder (transformer / small LLM) over command strings (`"forward"`, `"turn left"`, `"subscribe 192"`, etc.).
- **Training data**: pairs of
  - short video clips of gestures, and
  - corresponding textual command labels.

The model learns a joint representation where video and text of the same command are aligned, enabling:

- Direct video → command inference.
- Potential generalization to new gestures/commands with minimal engineering.

### Geometric deep learning integration

We plan to explore **geometric deep learning** techniques for the visual modality:

- Represent hand/body pose as a graph of keypoints.
- Use graph neural networks or equivariant transformers to encode pose sequences.
- Potentially enforce invariance/equivariance to viewpoint, scale, and rotation.

The language side can remain a standard transformer over tokens.

### Milestones

1. **Data collection**  
   - Define a compact command vocabulary (motion + task commands).  
   - Record multiple clips per command across different users, lighting, and viewpoints.  
   - Store video–text pairs in a structured dataset.

2. **Baseline model**  
   - Implement a simple video encoder (e.g. frame-wise ViT + temporal pooling) + small language head.  
   - Train to classify or generate command text.  
   - Evaluate against the current YOLO + RANSAC pipeline.

3. **Advanced architectures**  
   - Integrate pose-based geometric encoders.  
   - Experiment with cross-attention between video and text representations.  
   - Compare performance, latency, and robustness.

4. **Integration**  
   - Run the multimodal model as an alternative or complementary command source in ROS 2.  
   - Fuse its outputs with the symbol-based pipeline (e.g. voting, confidence weighting).

## How to contribute

- Issues and PRs related to:
  - Detection quality (data, models, fusion logic).
  - Temporal filtering (Kalman / smoother variants).
  - RANSAC/parser improvements.
  - Dataset creation and multimodal model experiments.
- When adding new gestures or commands, update:
  - The detector class lists.
  - The parser’s command definitions.
  - This roadmap and any relevant documentation.

---

## Extended roadmap

### v1.x — Stabilize gesture recognition and command parsing

- Reduce letter/digit confusion through improved training data and model evaluation.
- Evaluate separate letter and digit classifiers against a single-model baseline before committing to a two-model design.
- Add confidence-aware temporal filtering and test it against the current RANSAC parser.
- Build repeatable tests using recorded video and labeled symbol sequences.
- Define measurable targets for accuracy, false command rate, and end-to-end latency.

### v1.x — Gazebo simulation integration

After the perception and command interfaces are stable, integrate the ROS 2 pipeline with Gazebo Sim.

- Build a simple mobile robot model and a small swarm world.
- Preserve the existing `/gesture/symbol` and `/swarm/command` interfaces where practical.
- Add a Gazebo-specific controller or adapt the existing controller behind a simulator-independent command interface.
- Use `ros_gz` to bridge supported topics between ROS 2 and Gazebo.
- Test command execution, robot motion, sensor data, and launch orchestration in simulation.
- Compare behavior with the current lightweight simulator and document installation and launch steps.

**Success criteria:**

- The ROS 2 detector/parser can issue commands to simulated mobile robots.
- The simulator can be launched reproducibly with the project’s ROS 2 launch files.
- Tests verify that commands result in expected simulated behaviors.

### v2 — Multimodal gesture-to-command model

- Collect short, labeled video clips of the project’s command gestures.
- Establish a video-classification baseline before attempting free-form language generation.
- Compare a video encoder with the existing symbol-based pipeline.
- Explore language-conditioned or vision–language approaches only where they add value, such as flexible command descriptions.
- Optionally investigate geometric deep learning using hand-pose sequences or keypoint graphs.

### Research track — 3D perception and point clouds

Explore 3D reconstruction and point-cloud processing as an optional capability for environments where spatial mapping or object-aware behaviors are needed.

- Identify a concrete swarm use case before selecting sensors or reconstruction methods.
- Start with depth-camera or stereo-derived point clouds; evaluate reconstruction quality and compute cost.
- Investigate filtering, segmentation, registration, and map representation.
- Test whether 3D scene information improves a specific task, such as obstacle-aware navigation or shared environment mapping.
- Keep this track separate from core gesture-command recognition unless a demonstrated use case requires integration.

**Success criteria:**

- A documented 3D perception prototype produces a usable point cloud or map from the selected sensor/simulator setup.
- The prototype demonstrates a measurable benefit for a defined robot task.

This roadmap will evolve as the system matures. The immediate focus is on stabilizing and improving the symbol-based pipeline; the multimodal vision–language direction is the strategic long-term goal.