<img src="docs/media/header.webp" width="100%" alt="TransferGap. One human demonstration, copied to several robot arms in simulation.">

# One demonstration, several robots

A robot that copies a human movement exactly often misses. TransferGap records one person moving a block, copies the motion to different robots in simulation, measures which step breaks, and applies the fix for that step.

[Watch the video (3 min)](https://youtu.be/vDE5je_AphA) · [Results](#results) · [Run it](#run-it) · [Paper draft](paper/main_submission.pdf)

<img src="docs/media/raw-vs-fixed.webp" width="100%" alt="Three robots copying the same human demonstration. Top row: the direct copy closes beside the block and misses. Bottom row: with fixes, each robot places the block in the tray.">

<sub>Same demonstration, same starting position. Top: the motion copied directly. Bottom: with the fixes switched on. MuJoCo simulation.</sub>

## Results

Blocks placed in the tray, out of 60 tries per robot:

| Robot | Copied directly | With fixes |
|---|---:|---:|
| UR5e | 31 | **60** |
| UR10e | 34 | **60** |
| KAIROS arm | 48 | **60** |

One demonstration by one person, all five fixes on. On the UR arms, [two fixes were enough](transfergap/results/demo_agent_loop_demo7c1fa3bd.md) for the same score. The 60 starting positions had been used in earlier runs, so this is a before-and-after comparison, not a fresh test. [Source](transfergap/results/showcase_r6_shoulder044/README.md)

**What else was tested**

| Question | Answer |
|---|---|
| Which single fix helps most? | Looking at the block again from close up: +26.8 points on the UR5e and +25.8 on the UR10e, over 500 tries each. Two of my four predictions made before the run turned out wrong. [Details](transfergap/results/gap_budget_v3/OUTCOME.md) |
| Can one learned policy drive all the arms? | Yes, in simulation. One camera-based policy scored 60 of 60 on four arm setups, also with mixed block sizes and clutter, and 59 or 60 on a second set of starting positions. [Details](transfergap/results/bc_policy_v1/README.md) |
| Can a fine-tuned GR00T N1.5 do it? | Partly. Trained on the UR10e alone: 25 of 30. One model for three arms: 27 of 30 on KAIROS, but only 5 to 7 of 30 on the UR arms. [Details](transfergap/results/groot_n15_v1/README.md) |
| Can a vision model judge success? | After fine-tuning, Cosmos-Reason2 was right on 96% of 240 clips. Before, it called every clip a success (80%). [Details](transfergap/results/critic_dataset_v1/README.md) |

### On a humanoid

<img src="docs/media/g1-place.webp" width="100%" alt="Simulated Unitree G1 humanoid picking up a red block and placing it in a green tray, seen from the front and close up">

<sub>Unitree G1, one successful run at 3× speed. It placed the block in 52 of 72 runs. The G1 follows planned hand positions here, not the human recording. <a href="transfergap/results/g1_image_oct29_v1/README.md">Details</a></sub>

## How it works

```mermaid
flowchart LR
    A[Human video] --> B[Copy motion<br/>to each robot]
    B --> C[Test in<br/>simulation]
    C --> D{Which step<br/>fails?}
    D --> E[Apply one fix]
    E --> C
```

1. **Copy.** Hand positions from the video become a path for each robot's gripper.
2. **Measure.** Each source of error (seeing, calibration, timing, motion copying) is removed in turn to see how much success it costs.
3. **Fix.** NVIDIA Nemotron 3 Super, hosted on Nebius, reads those numbers and picks a fix from a fixed list. A simple rule does the same job as a check. On this demonstration both made the same choices.
4. **Check.** The fix is scored on starting positions that were not used to choose it.

## Run it

Works on a laptop CPU. No GPU or API key needed.

```bash
git clone https://github.com/Sushruths04/transfergap-nebius-nvidia.git
cd transfergap-nebius-nvidia/transfergap
bash transfergap/sim/setup_sim.sh
.venv/bin/python -m transfergap.sim.sweep --n 2 --only baseline --out runs/sim/sweep.jsonl
```

To browse the results and videos, start the local viewer and open http://127.0.0.1:8765:

```bash
python3 ui_demo/serve.py 8765
```

The Nemotron step needs a Nebius API key. GR00T, Cosmos and the humanoid need an NVIDIA GPU. See [COMMANDS.md](COMMANDS.md).

## Where things are

| Path | What is there |
|---|---|
| [`transfergap/transfergap/sim/`](transfergap/transfergap/sim) | Robot simulation, error models and fixes |
| [`transfergap/transfergap/diagnose.py`](transfergap/transfergap/diagnose.py) | Nemotron diagnosis step |
| [`transfergap/g1/`](transfergap/g1) | Unitree G1 humanoid |
| [`transfergap/results/`](transfergap/results) | Every experiment, with its settings and raw scores |
| [`DOC_INDEX.md`](DOC_INDEX.md) | Index of all documents |

## Limits

- Simulation only. Nothing here has run on a real robot.
- The camera and calibration errors are assumed values, not measured ones.
- The main result uses one person, one demonstration and one block-to-tray task.

---

Built by Sushruth Shivaraju for the Nebius × NVIDIA Global AI Hackathon 2026, Physical AI track. [MIT License](LICENSE). Third-party models keep [their own terms](NOTICE). Longer notes: [earlier README](docs/README_original.md).
