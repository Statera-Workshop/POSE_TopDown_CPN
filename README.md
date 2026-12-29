# POSE_TopDown_CPN

**PAI-SG Phase 11 `Cascaded Pyramid Network` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| Cascaded Pyramid Network | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.999 | 5 / 5 |

## Method

GlobalNet + RefineNet with online hard keypoint mining. Reference: the mean pose; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Chen et al., Cascaded pyramid network for multi-person pose estimation, CVPR 2018

## Results

Data: SYNTHETIC articulated figures: 13 joints drawn as coloured limbs on a textured background with distractors, 128x96, one figure per image; 1,024 fixed test images. No human images.

Value: PCK@0.1 (joint within 10 % of the figure height).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `po_cpn` | 0.999 | 0.613 | 0.812 | 0.848 -> 0.254 | pass |
| 778 | `po_cpn_s778` | 0.999 | 0.612 | 0.812 | 0.879 -> 0.253 | pass |
| 779 | `po_cpn_s779` | 1.000 | 0.613 | 0.813 | 0.841 -> 0.253 | pass |
| 780 | `po_cpn_s780` | 0.999 | 0.612 | 0.812 | 0.896 -> 0.253 | pass |
| 781 | `po_cpn_s781` | 0.999 | 0.614 | 0.814 | 0.890 -> 0.253 | pass |

All 5 finished seeds: mean 0.999, range 0.999 - 1.000 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 1933761 |
| bs | 32 |
| train_min | 2.1 |
| pck_005 | 0.9989 |
| mean_pose_pck | 0.6125 |
| peak_vram_gb | 0.37 |

</details>

Synthetic figures only: this says nothing about accuracy on real people (COCO, MPII, Human3.6M).

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `po_cpn_model.pth` (7.8 MB), SHA-256 `903afbe5524a3b92b9a4902acc7b25fde6aadb5b8e9a92607d180baaaed25155`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose.py --model cpn --name po_cpn
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
