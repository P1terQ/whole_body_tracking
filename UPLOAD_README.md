# whole_body_tracking 上传说明

这是 G1 whole-body tracking 的 GitHub 上传版。已移除训练日志、实验输出、WandB 状态和重复 checkpoint，只保留源码、配置、动作数据和一个代表性 ONNX policy。

## 保留权重

```text
checkpoints/g1_walk_policy.onnx
```

来源是原始训练目录 `logs/rsl_rl/g1_flat/2026-06-12_17-10-30_walk/exported/policy.onnx`。

## 训练和回放

```bash
python scripts/replay_npz_local.py \
  --motion_file ./motions/walk1_subject2.npz \
  --device cuda:0

python scripts/rsl_rl/train_local.py \
  --motion_file ./motions/walk1_subject2.npz \
  --num_envs 4096 \
  --device cuda:0 \
  --headless \
  --run_name walk1_subject2
```

ONNX policy 是 tracking policy，部署时仍需保持对应的 motion phase/time-step 输入约定。权重建议使用 Git LFS。

## IsaacLab G1 motion mimic 权重

当前保留两段 G1 reference motion 的导出 policy：

```text
checkpoints/g1/walk_policy.onnx
checkpoints/g1/jump_policy.onnx
```

它们对应 `walk1_subject2.npz` 和 `jumps1_subject1.npz`。本仓库不包含 H2 权重，H2 mjlab motion mimic 导出位于 `AMP_mjlab/checkpoints/motion_mimic/h2/`。
