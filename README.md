# VLA_Action_ReSET

**PAI-SG Phase 11 `ReSET` - S-verification FAILED - challengers welcome**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| ReSET | `control.action_policy` | supervised (imitation) | from_scratch action expert on a frozen public VLM, S budget | fail(below_min) | 0.145 | 3 / 5 |

## Method

Test scenes start outside the training distribution of the task policy: another block lies on the target plate. A score network decides when a reduction policy first moves that block to an anchor corner. Trained from scripted demonstrations; the human videos and point flow of the paper are not used. Reference: the task policy alone on the same scenes; minimum = reference + 0.20. Base shared by the VLA repositories of this phase: frozen public SmolVLM-256M-Instruct (first 12 language layers, Apache-2.0) and a flow-matching action expert (4 layers, 384 wide), the layout of SmolVLA at a smaller size. In all of them two pointer queries made from the instruction attend to the image tokens, trained with an auxiliary loss on the demonstrated block and plate positions (not part of the papers). **These are not the SmolVLA weights and not the authors' base model.**

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Prepare before you act: Learning from humans to rearrange initial states, arXiv 2509.18043, 2025

## Results

Data: synthetic 2D table world written for this check (3 blocks and 2 plates of 5 different colours, instruction "put the <colour> block on the <colour> plate"); 6,000 frames from a noisy scripted expert; 200 fixed test scenes in closed loop.

Value: closed-loop success rate (right block released on the right plate within 80 steps).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `va_reset_v2` | 0.145 | 0.000 | 0.200 | 1.574 -> 0.108 | fail(below_min) |
| 778 | `va_reset_v2_s778` | 0.365 | 0.000 | 0.200 | 1.500 -> 0.043 | pass |
| 779 | `va_reset_v2_s779` | 0.075 | 0.000 | 0.200 | 1.719 -> 0.109 | fail(below_min) |
| 780 | `va_reset_v2_s780` | 0.405 | 0.000 | 0.200 | 1.361 -> 0.041 | pass |
| 781 | `va_reset_v2_s781` | 0.335 | 0.000 | 0.200 | 1.468 -> 0.046 | pass |

All 5 finished seeds: mean 0.265, range 0.075 - 0.405 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| trained_params | 33972875 |
| base | SmolVLM-256M-Instruct (first 12 language layers, frozen) + flow-matching expert |
| bs | 32 |
| demos | 6000 |
| simple_reference | 0.0 |
| train_min | 15.0 |
| reduction_policy_share | 0.287 |
| peak_vram_gb | 2.69 |

</details>

One synthetic task with simple graphics and idealised gripping. This says nothing about LIBERO, SimplerEnv or real robots, and speed-ups claimed in the paper were not measured.

## Earlier version (kept)

First version: an error of ours. The score network was trained to hand over to the task policy as soon as the other block was LIFTED, so the block was dropped again; even perfect policies fail in at least half of the scenes with this rule. Version 2 hands over after the block has been put down, and the score network also sees the gripper state.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `va_reset` | 0.015 | 0.000 | 0.200 | 1.580 -> 0.115 | fail(below_min) |

## Known failures - challengers welcome

**This method did not pass the S rule here (seed 777).** The failed runs are published as they are:

- seed 777 (`va_reset_v2`): fail(below_min) - 0.14499999582767487 < 0.2
- seed 779 (`va_reset_v2_s779`): fail(below_min) - 0.07499999552965164 < 0.2

If you can make it pass on the same data and budget, please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `va_reset_v2_model.pth` (136.0 MB), SHA-256 `34216a48038eb9c1c8ab8c9546ac4978df29a378e3a0c5ac87191b57f8828b7f`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_vla.py --model reset --name va_reset_v2
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
