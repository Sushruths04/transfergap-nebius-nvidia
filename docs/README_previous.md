<p align="center"><img src="../docs/banner.svg" alt="TransferGap" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/MuJoCo-111111?style=for-the-badge" alt="MuJoCo"> <img src="https://img.shields.io/badge/NVIDIA%20Nemotron-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="NVIDIA Nemotron"> <img src="https://img.shields.io/badge/NVIDIA%20Cosmos-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="NVIDIA Cosmos"> <img src="https://img.shields.io/badge/Nebius-052B42?style=for-the-badge" alt="Nebius"></p>

<p align="center">
<img src="../docs/media/transfergap-nebius-nvidia.webp" width="90%" alt="The same task on four robot bodies" title="The same task on four robot bodies">
<img src="../transfergap/results/matched_three_embodiments/matched_three_embodiments.png" width="90%" alt="Measured results" title="Measured results">
<br><sub>The same task on four robot bodies · Measured results</sub></p>

## At a glance

```mermaid
flowchart LR
n0["Human demonstration"] --> n1["Retarget"] --> n2["UR5e, UR10e,<br/>mobile arm, G1"] --> n3["Score on held-out seeds"]
n3 -->|failure trace| n4["Nemotron picks a correction"] --> n2
classDef s fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#111827
class n0,n1,n2,n3,n4 s
```

**Copy one human demonstration to several robots, find where it fails, and test whether a targeted fix helps. Simulation only.**

## Demo

[Narrated video, 3 min](https://youtu.be/vDE5je_AphA)

## Results

| What was tested | Result |
|---|---|
| "Look again" correction, 500 seeds | +26.8 points on UR5e, +25.8 on UR10e (two of four pre-registered hypotheses were not supported) |
| Cosmos-Reason2 critic, fine-tuned | 96.3% on 240 simulated clips, rejects 40 of 49 failures |
| GR00T N1.5, fine-tuned | 25 to 27 of 30, below a small behaviour-cloning policy (60 of 60) |

## How it works

- **Simulator:** MuJoCo UR5e, UR10e, a mobile manipulator and a Unitree G1.
- **Diagnosis agent:** NVIDIA Nemotron 3 Super on Nebius reads a failure trace and picks a correction from a fixed menu.
- **Scoring:** every correction is judged on held-out simulator seeds, next to a rule-based baseline.

## Run it (CPU, no API key)

```bash
cd transfergap
bash transfergap/sim/setup_sim.sh
python3 -m transfergap doctor
python3 -m transfergap evaluate examples/fixture_episodes.jsonl --allow-fixtures
```

## Limits

Simulation only. Arm experiments use a scripted controller and assumed error models.

## More detail

[File index](../DOC_INDEX.md) · [Commands](../COMMANDS.md) · [Pipeline](../PIPELINE.md). Built for the Nebius × NVIDIA Global AI Hackathon, Physical AI track.

---

The earlier, longer notes are kept in [docs/README_original.md](../docs/README_original.md).
