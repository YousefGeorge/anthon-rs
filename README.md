# Anthon-rs

**Control your computer with custom hand gestures, built in Rust on top of MediaPipe.**

Anthon-rs turns a regular webcam into an input device. You define your own hand signs, connect them in a visual state graph, and map them to actions such as moving the mouse, clicking, scrolling or running a program. MediaPipe detects the hand landmarks; Anthon-rs adds noise filtering, a probabilistic sign classifier and a state machine on top.

## Features

- **Custom signs:** define hand signs from finger features (extended fingers, fingers touching, hand rotation), no training data needed
- **Visual state-graph editor:** connect states with sign-triggered transitions
- **Three state types:** basic, pointing (the hand controls the cursor) and scrolling
- **Actions on state events:** mouse clicks, scrolling, or running any program or shell script
- **Noise filtering:** weighted moving averages smooth the landmark data for a stable cursor
- **Configurable:** signs, the state graph and sensitivity are stored in a YAML config
- **Optional GPU acceleration** for MediaPipe

## How it works

```
Webcam → MediaPipe hand landmarks → noise filter → finger features → sign classifier → state machine → actions
```

1. **Landmark detection:** a small C++ wrapper (`libmediapipe/`) exposes MediaPipe's hand-tracking graph to Rust.
2. **Filtering:** landmark positions pass through weighted moving averages to remove jitter.
3. **Feature extraction:** each frame is reduced to a set of binary finger features, stored as a bit string.
4. **Classification:** a sign matches when all its required features are present and its forbidden ones are absent. A probability vector accumulates evidence over several frames, and a sign is only accepted once it passes a confidence threshold (`sign_probability_threshold`). This prevents flickering between signs.
5. **State machine:** a recognized sign triggers a transition in the state graph. Entering or leaving a state can fire an action.

![Noise filtering on the x input](blobs/anthon_rs_filtering_x_input.png)

*Raw vs. filtered x-coordinate of the tracked hand.*

## Tech stack

Rust · C++ (MediaPipe wrapper) · MediaPipe · Slint (UI) · nokhwa (camera input) · serde/YAML (config) · plotters

## Getting started

### Requirements

- Linux
- Rust toolchain (version pinned in `rust-toolchain.toml`)
- The build dependencies of [MediaPipe v0.10.23](https://github.com/google-ai-edge/mediapipe/tree/v0.10.23) (later versions may work, but v0.10.23 is the tested one)
- A webcam

### Build and run

1. Build MediaPipe and the wrapper library. The script clones and builds MediaPipe automatically:
   ```sh
   ./build_libmediapipe.sh        # CPU
   ./build_libmediapipe.sh -g     # with GPU support
   ```
2. Run the app:
   ```sh
   LD_LIBRARY_PATH=. LIBRARY_PATH=. cargo run --bin anthon-rs
   ```

An example configuration is included in `config.yaml`.

## Usage

### 1. Define your signs

Each sign is a combination of features. Every feature can be:

- **Required** (ticked)
- **Forbidden** (crossed)
- **Ignored** (blank)

![Sign dictionary](blobs/anthon_rs_sign_dictionary.png)

### 2. Build the state graph

- Add states and connect them. A transition happens when its sign is recognized.
- Choose the state type: basic, pointing or scrolling.
- Attach actions to state events, e.g. a left click when a state is entered.

![State graph editor](blobs/anthon_rs_state_graph.png)

### 3. Start tracking

Turn on **Enable** on the home page.

## Known limitations

- Tested on Linux only
- The UI is built on an early version of Slint and still has rough edges

## Credits

The UI layout is based on an example from the [Slint](https://github.com/slint-ui/slint) project.

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
