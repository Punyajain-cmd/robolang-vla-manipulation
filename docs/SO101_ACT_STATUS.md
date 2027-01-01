# RoboLang / SO-101 status — 1 January 2027

On 1 January 2027, Punya put training on hold and confirmed **SO-101 ACT v4** as the working policy. No training, retraining or new evaluations are to run while this hold is in place.

- **Working policy:** v4, chunk size 30, **20 executed steps per chunk**, no temporal ensembling.
- **v5:** not adopted. Both v5 models scored well below v4.
- **Availability:** This repository documents the SO-101 results only. The SO-101 training and evaluation code, checkpoints and datasets are not included here.
- **Links:** [RoboLang on GitHub](https://github.com/Punyajain-cmd/robolang-vla-manipulation) · [RoboLang Embodied WAM v2 on Hugging Face](https://huggingface.co/punyajain/robolang-embodied-wam-general) (a separate generalist model, not the SO-101 ACT policy) · [Website](https://punya-personal-site.vercel.app/)
- **v4 model:** [SO-101 ACT v4 policy on Hugging Face](https://huggingface.co/punyajain/so101-act-v4-sim-pick-place)
- **v4 dataset:** [SO-101 sim pick-and-place v4 dataset on Hugging Face](https://huggingface.co/datasets/punyajain/so101_sim_pick_place_v4) (180 sim episodes, 109,071 frames, LeRobot v3.0)

## Simulation results

All results are from simulated pick-and-place on the same 64 layouts: 20 narrow, 22 wide and 22 extra-wide, with 780 steps (26 s) per rollout. Success requires the cube to be within 3 cm of the target, lifted more than 3 cm, and on the table at the end. Strict success requires within 1 cm and a lift of more than 5 cm.

| Policy | Chunk size | Executed steps | Narrow | Wide | Extra-wide | Total | Strict | Lifts |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| v3 | 40 | 20 | 5/20 | 1/22 | 0/22 | 6/64 | 4 | 11 |
| **v4 (working)** | **30** | **20** | **3/20** | **3/22** | **0/22** | **6/64** | **3** | **10** |
| v5 | 30 | 20 | 0/20 | 0/22 | 0/22 | 0/64 | 0 | 2 |
| v5 | 30 | 30 | 0/20 | 0/22 | 1/22 | 1/64 | 0 | 2 |
| v5 control | 40 | 20 | 0/20 | 0/22 | 1/22 | 1/64 | 0 | 6 |

Other v4 execution settings, from the 27 December 2026 sweep:

| v4 setting | Narrow | Wide | Extra-wide | Total | Strict | Lifts |
|---|---:|---:|---:|---:|---:|---:|
| 10 executed steps | 0/20 | 0/22 | 1/22 | 1/64 | 0 | 2 |
| 30 executed steps | 2/20 | 3/22 | 0/22 | 5/64 | 3 | 10 |
| Temporal ensembling (m=0.01) | 1/20 | 3/22 | 0/22 | 4/64 | 2 | 7 |

v3 and v4 tie overall: v3 did better on narrow layouts and v4 on wide layouts. No execution setting beat v4 at 20 steps. Grasp misses dominate: v4 at 20 steps had 54/64 (84%), and no policy reliably handles extra-wide layouts. v4 was initialised from v3, and v3 from v2. Both v5 models started with a fresh ACT transformer. The v5 runs finished on 29 December 2026.

## Why v5 regressed (diagnosis, 29 December 2026)

No implementation bug was found in v5 training, preprocessing or evaluation. No single cause is proven, because v5 changed several things at once, and offline validation error did not reflect the closed-loop drop.

- **Likely main cause:** v5 trained from scratch instead of warm-starting from the existing policy.
- **Likely secondary cause:** weighted sampling raised recovery frames from 13.2% to 24.5% of training samples. Recovery demonstrations include closing the gripper in the air and retreating. v5 often stopped short of the cube and then backed off or hovered.
- The effect of the tighter crop and of the 70 new episodes was not tested separately. Chunk size does not explain the regression, since both v5 chunk sizes regressed.

Diagnostic runs trained for 40 minutes each on CPU, using v4's inputs, its original 180 episodes and its learning-rate settings:

| Run | Initialisation | Sampling | Successes (best / final checkpoint) | Lifts (best / final) |
|---|---|---|---:|---:|
| v4 reference | — | uniform | 6/10 | 8/10 |
| v5 reference | — | v5 weighted | 0/10 | 0/10 |
| A: v4 recipe from scratch | scratch | uniform | 1/10 (best = final) | 1/10 (best = final) |
| B | v4 | v5 weighted | 3/10 / 1/10 | 4/10 / 1/10 |
| C | v4 | uniform | 4/10 / 5/10 | 4/10 / 5/10 |

These diagnostic results are limited: one training seed per run and only 10 layouts, six of which were chosen because v4 succeeds on them. The from-scratch run A also trained for much less time than v4's lineage or v5. Even continuing to train v4 unchanged (C) lost some of v4's successes.

## Next steps — on hold

This supersedes the earlier recommendations in the v4 and v5 reports.

1. Keep v4 at 20 executed steps unless a new policy beats it in closed-loop tests.
2. When training resumes, warm-start from v4 and re-base normalisation as in v4. Use a lower learning rate than v4's 2e-4 (for example 5e-5 to 1e-4) with a short warmup.
3. Start with a continuation run using uniform sampling and v4's original data, crop and image resolution, to confirm that v4's closed-loop behaviour is retained.
4. Then change one thing at a time, testing the 70 new episodes and the new crop separately. If near-grasp frames are up-weighted, use only a small weight and do not up-weight recovery frames. Consider removing or down-weighting the phase where demonstrations close the gripper in the air and retreat.
5. Evaluate the starting checkpoint and later checkpoints in closed loop. Select checkpoints by successes and lifts on a separate validation set of layouts, then report on the standard 64 trials. Also track sensitivity to swapped camera images.
