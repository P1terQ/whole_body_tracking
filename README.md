# whole_body_tracking

这是 IsaacLab 环境下的 G1 全身 motion tracking / motion mimic 训练仓库。中文详细说明见 [README_SIMPLE_CN.md](README_SIMPLE_CN.md)。mjlab 版本的 G1/H2 tracking 位于 [AMP_mjlab](https://github.com/P1terQ/AMP_mjlab)。

## 当前任务

- `Tracking-Flat-G1-v0`
- `Tracking-Flat-G1-Wo-State-Estimation-v0`
- `Tracking-Flat-G1-Low-Freq-v0`

## 已整理权重

- `checkpoints/g1/walk_policy.onnx`
- `checkpoints/g1/jump_policy.onnx`

对应 motion 为 `walk1_subject2.npz` 和 `jumps1_subject1.npz`。权重使用 Git LFS 管理。
