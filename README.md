# RoboLang: Universal Embodied World-Action Model

RoboLang is a modular **Vision-Language-Action (VLA) + World-Action Model (WAM)** stack that turns natural-language commands into robotic manipulation. Its PyBullet pipeline combines language understanding, visual perception, action generation and evaluation, and multi-robot adapters translate actions for different robots through YAML robot configs. The training pipeline first trains `EmbodiedWAMVLA` by imitation learning on Hugging Face LeRobot datasets and synthetic data, then fine-tunes it with offline reinforcement learning (advantage-weighted behaviour cloning, AWBC). The repository also documents separate SO-101 Action Chunking with Transformers (ACT) imitation-learning experiments in simulated pick-and-place. The stack is designed for full local deployment on different robots with real-time multimodal sensing (camera, lidar, tactile, thermal, proprio).

**Models and data on Hugging Face**

- **SO-101 ACT v4 (simulation):** [model](https://huggingface.co/punyajain/so101-act-v4-sim-pick-place) · [dataset](https://huggingface.co/datasets/punyajain/so101_sim_pick_place_v4) (180 sim episodes, 109,071 frames, LeRobot v3.0)
- **Separate generalist model:** [RoboLang Embodied WAM v2](https://huggingface.co/punyajain/robolang-embodied-wam-general), which is not the SO-101 ACT policy

[Project status](PROJECT_STATUS.md) · [SO-101 ACT results](docs/SO101_ACT_STATUS.md) · [Author website](https://punya-personal-site.vercel.app/)

---

## Measured results

SO-101 ACT policies in simulated pick-and-place (from [SO-101 ACT status](docs/SO101_ACT_STATUS.md)):

All results are from simulated pick-and-place on the same 64 layouts: 20 narrow, 22 wide and 22 extra-wide, with 780 steps (26 s) per rollout. Success requires the cube to be within 3 cm of the target, lifted more than 3 cm, and on the table at the end. Strict success requires within 1 cm and a lift of more than 5 cm.

| Policy | Chunk size | Executed steps | Narrow | Wide | Extra-wide | Total | Strict | Lifts |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| v3 | 40 | 20 | 5/20 | 1/22 | 0/22 | 6/64 | 4 | 11 |
| **v4 (working)** | **30** | **20** | **3/20** | **3/22** | **0/22** | **6/64** | **3** | **10** |
| v5 | 30 | 20 | 0/20 | 0/22 | 0/22 | 0/64 | 0 | 2 |
| v5 | 30 | 30 | 0/20 | 0/22 | 1/22 | 1/64 | 0 | 2 |
| v5 control | 40 | 20 | 0/20 | 0/22 | 1/22 | 1/64 | 0 | 6 |

Grasp misses dominate: v4 at 20 steps had 54/64 (84%), and no policy reliably handles extra-wide layouts.

**SO-101 training is on hold** as of 1 January 2027. No training, retraining or new evaluations are to run while this hold is in place.

---

## Installation

```bash
# Clone the repo
git clone https://github.com/Punyajain-cmd/robolang-vla-manipulation.git
cd robolang-vla-manipulation

# Create virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Download NLTK data
python -c "import nltk; nltk.download('punkt'); nltk.download('averaged_perceptron_tagger')"
```

---

## Quick Start

### Run Demo (5+ Commands)
```bash
python demo.py
```

### Run Full Pipeline on a Single Command
```bash
python pipeline.py --command "Move the blue block to the right of the green cube" --render
```

### Train the VLA Model
```bash
python train.py --config train_config.yaml --dataset open_x_embodiment
```

### Evaluate on Benchmarks
```bash
python evaluation/evaluate.py --split test --num_episodes 100
```

---

## Method

### Overview

RoboLang integrates:
- **Language Understanding** (BERT-based command parser + intent/slot extraction)  
- **Visual Perception** (object detection with color/shape/position attributes)  
- **Action Generation** (symbolic + learned motion planning)  
- **Simulation** (PyBullet physics environment with UR5 robot arm)  
- **Evaluation** (Task Success Rate, Goal Condition Accuracy, Command Interpretation Accuracy)

### Architecture

```
Sensors (parallel threads)          NL Command
  camera ─┐                              │
  lidar  ─┼─► SensorHub ─► MultimodalFusion ─┐
  tactile─┤                                 ▼
  thermal─┤                    ┌──────────────────────┐
  proprio─┘                    │  EmbodiedWAMVLA       │
                               │  • ThinkingHead       │
                               │  • WorldActionHead    │
                               │  • FlowActionHead     │
                               │  • MotionTransfer     │
                               └──────────┬───────────┘
                                          │ action chunk
                                          ▼
                               ┌──────────────────────┐
                               │  RobotAdapter         │
                               │  → MotorCommand       │
                               └──────────┬───────────┘
                                          ▼
                                    Robot actuators
```

#### Champion training (best model recipe)

Trains `EmbodiedWAMVLA` on a **mega-mix** of Hugging Face LeRobot datasets + synthetic data, then **offline RL** (AWBC).

```bash
pip install torch datasets huggingface_hub timm opencv-python pyyaml

# Optional: faster HF downloads
# set HF_TOKEN=hf_...

# Quick validation (~2 min)
python train_champion.py --smoke-test

# Full run (use GPU: --amp)
python train_champion.py --amp --pretrained --epochs 40 --rl-epochs 8 \
    --batch 16 --n-episodes 50000 --max-per-hf 5000

# Deploy the champion checkpoint produced by train_champion.py.
# This checkpoint is not included in the repository; run the full training command first.
python inference.py --edge --robot ur5 \
    --model-path checkpoints/champion/embodied_champion_best.pt \
    --command "Pick up the red cube."
```

**HF datasets used:** `lerobot/pusht`, `lerobot/droid_100`, `lerobot/bridge_orig`, ALOHA sim, UR5, and more (see `data/hf_mega_dataset.py`).

**Note:** Beating every robotics benchmark requires weeks of GPU training on 100M+ frames plus standardized eval (LIBERO, CALVIN, DROID). This repo gives you the **full pipeline**; scale `--n-episodes` and `--epochs` with your hardware.

#### Connect any robot (simplest path)

See **[CONNECT_YOUR_ROBOT.md](CONNECT_YOUR_ROBOT.md)** — 3 steps for any arm.  
Full engineering log: **[TECHNICAL_SESSIONS_REPORT.md](TECHNICAL_SESSIONS_REPORT.md)**.

```bash
python robot_connect.py run --robot ur5 --demo --command "Pick up the red cube."
python robot_connect.py run --robot my_robot --ros2 --command "Grasp the part."
```

#### On-robot deployment

```bash
# Edit deploy/robot_manifest.yaml for your sensors, then:
python inference.py --edge --robot ur5 --command "Pick up the red cube."
```

### What's New: Embodied WAM VLA

The upgraded `EmbodiedWAMVLA` integrates best practices from leading open-source and research systems:

| Source | Capability integrated |
|--------|----------------------|
| **Gemini Robotics** (DeepMind) | Multi-embodiment conditioning, motion transfer, thinking-before-act |
| **π₀ / openpi** (Physical Intelligence) | Flow-matching actions, action chunking at 50 Hz |
| **World-Action Models** (WAM survey) | Joint `p(o', a \| o, l)` world + action prediction |
| **OA-WAM** | Object-addressable slots for robust manipulation |
| **OpenVLA / RT-2-X** | Cross-attention VLA fusion, discrete action fallback |

#### Design goals

- **Generalisation to new environments (design goal)** — Adaptive LayerNorm + sim2real adaptation + WAM world prediction
- **Deployment across different robots (design goal)** — `RobotMorphologyEmbedding` + `MotionTransferModule` + YAML robot configs
- **100% on-robot inference** — `deploy/edge_runtime.py`, no cloud dependency
- **Low latency (design goal)** — parallel `SensorHub`, action chunking, speculative execution, INT8/FP16 quantisation

#### Example Commands
```
"Move the blue block to the right of the green cube."
"Pick up the red sphere and place it on the yellow platform."
"Push the cyan cylinder to the left side of the table."
"Stack the orange cube on top of the purple block."
"Grasp the small blue object near the edge."
```

---

## Current SO-101 status (1 January 2027)

**SO-101 ACT v4 is the working policy**, executed at 20 steps per chunk. v3 and v4 tie overall: v3 did better on narrow layouts and v4 on wide layouts.

The v5 retrain, which finished on 29 December 2026, was not adopted. At 20 executed steps it succeeded in 0/64 trials (chunk size 30), and its chunk-40 control in 1/64. The most likely cause is that v5 trained from scratch instead of starting from the previous policy; oversampling recovery and near-grasp frames was a likely secondary cause. No implementation bug was found.

Training is on hold. Any future run will start from v4 and change one thing at a time. See [SO-101 ACT status](docs/SO101_ACT_STATUS.md) for all results. This repository currently includes the SO-101 documentation only; the SO-101 ACT code and checkpoints are not included. These ACT policies are separate from the published [Embodied WAM v2 model](https://huggingface.co/punyajain/robolang-embodied-wam-general).

---

## Package status & quick verify

Living status: **[PROJECT_STATUS.md](PROJECT_STATUS.md)** (update this as the stack evolves).  
Layout notes: [docs/PACKAGE.md](docs/PACKAGE.md)

```powershell
# Activate the Python 3.10 venv, then:
$env:PYTHONUTF8 = "1"
python scripts/verify_package.py
python bringup.py multi-smoke
python bringup.py run --robot ur5 --command "Pick up the red cube." --ticks 20
```

Modular on-robot boot: discover → analyze → calibrate → control. Same checkpoint, any `--robot` / YAML. See [deploy/modularity/README.md](deploy/modularity/README.md) and [CONNECT_YOUR_ROBOT.md](CONNECT_YOUR_ROBOT.md).

ROS 2 (after *you* install WSL Ubuntu): `scripts/setup_ros2_wsl.ps1` or run `scripts/setup_ros2_wsl.sh` inside WSL.

---

## Project Structure

```
robolang-vla-manipulation/
├── config.py                  # Global configuration & hyperparameters
├── pipeline.py                # End-to-end pipeline orchestrator
├── demo.py                    # 5+ command demonstration script
├── train.py                   # VLA model training loop
│
├── language/
│   ├── command_parser.py      # BERT NER + intent/slot extraction
│   └── intent_classifier.py  # Action/relation classification head
│
├── vision/
│   ├── object_detector.py     # Color-based + DNN object detection
│   └── scene_graph.py         # 3D scene graph construction
│
├── action/
│   ├── action_generator.py    # Grounding → trajectory generation
│   └── motion_planner.py      # IK solver + collision avoidance
│
├── simulation/
│   ├── pybullet_env.py        # PyBullet simulation environment
│   └── simulation.py          # PyBullet object-manipulation environment
│
├── models/
│   ├── embodied_wam_vla.py    # Unified WAM+VLA foundation model
│   ├── world_action.py        # WAM, flow matching, thinking, motion transfer
│   ├── multimodal_encoder.py  # Camera + lidar + tactile + thermal fusion
│   ├── universal_vla.py       # Legacy universal VLA (checkpoint compat)
│   └── latency_optimizer.py   # INT8/FP16, caching, streaming inference
├── sensors/
│   └── sensor_hub.py          # Parallel multimodal sensor acquisition
├── deploy/
│   ├── edge_runtime.py        # On-robot real-time control loop
│   └── robot_manifest.yaml    # Per-robot deployment config
│
├── evaluation/
│   ├── metrics.py             # TSR, GCA, CIA, TCR metrics
│   └── evaluate.py            # Evaluation harness
│
├── data/
│   ├── dataset_loader.py      # Open X-Embodiment / ALFRED loader
│   └── augmentation.py        # Data augmentation strategies
│
└── tests/
    ├── test_parser.py
    ├── test_detector.py
    └── test_pipeline.py
```

---

## Future targets (not measured results)

| Metric | Target | SOTA Baseline |
|--------|--------|---------------|
| Task Success Rate (TSR) | 80–85% | 70–75% (RT-1-X) |
| Goal Condition Accuracy (GCA) | 90% | 80–85% (VLA benchmarks) |
| Command Interpretation Accuracy (CIA) | 85% | 75–80% (CLIPort) |
| Task Completion Rate (TCR) | 80% | 65–70% (imitation learning) |
| Error Analysis Coverage | 100% | N/A |

---

## Citation

If you use this work, please cite:
```bibtex
@software{robolang2025,
  title={RoboLang: Natural Language Guided Robotic Manipulation},
  year={2025},
  url={https://github.com/Punyajain-cmd/robolang-vla-manipulation}
}
```

## License

MIT License, see [`LICENSE`](LICENSE). © 2026 Punya Malaiya Jain.
