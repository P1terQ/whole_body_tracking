# whole_body_tracking 简版操作 README

## 本次整理版说明

GitHub 仓库：[P1terQ/whole_body_tracking](https://github.com/P1terQ/whole_body_tracking)

本仓库用于 G1 全身 motion tracking。上传整理版保留源码、motion 数据和一个代表性 ONNX policy：

```text
checkpoints/g1_walk_policy.onnx
```

首次克隆后执行 `git lfs install` 和 `git lfs pull`。本文继续提供环境、motion 检查、训练和 ONNX 回放步骤。该仓库是 G1 tracking 训练入口，部署到 MuJoCo 或实机时使用 `RoboJuDo` 的对应 pipeline。

这个仓库是 BeyondMimic 的 G1 全身 motion tracking 训练代码。当前开源部分主要是 **tracking policy 训练/评估/导出**，不是 diffusion controller 的训练代码。

推荐先走本地流程：直接用 `motions/*.npz` 训练，不依赖 WandB。

## 1. 环境准备

进入仓库：

```bash
cd ~/robot/humanoid/whole_body_tracking
```

确认使用带 Isaac Sim / Isaac Lab 的 Python 环境。官方要求大致是：

- Isaac Sim 4.5.0
- Isaac Lab 2.1.0
- Python 3.10

安装本仓库扩展：

```bash
python -m pip install -e source/whole_body_tracking
```

确认 G1 机器人描述存在：

```bash
ls source/whole_body_tracking/whole_body_tracking/assets/unitree_description/urdf/g1/main.urdf
```

如果缺失，按原 README 下载 `unitree_description.tar.gz` 并解压到：

```text
source/whole_body_tracking/whole_body_tracking/assets/
```

## 2. 仓库里最重要的文件

```text
README.md                                               原始官方说明
scripts/rsl_rl/train_local.py                           本地 npz 训练入口，推荐先用
scripts/rsl_rl/train.py                                 WandB registry 训练入口
scripts/rsl_rl/play.py                                  checkpoint 回放，并导出 ONNX
scripts/replay_npz_local.py                             本地 npz 纯回放，检查动作数据
scripts/csv_to_npz_local.py                             CSV 转本地 npz
motions/                                                本地 motion 数据
source/.../tasks/tracking/tracking_env_cfg.py           tracking MDP/reward/obs 配置
source/.../tasks/tracking/config/g1/flat_env_cfg.py     G1 任务配置
source/.../robots/g1.py                                 G1 PD、关节力矩、action scale
```

当前本地已有 motion：

```bash
ls motions/*.npz
```

包括：

```text
motions/dance1_subject1.npz
motions/jumps1_subject1.npz
motions/walk1_subject2.npz
```

每个 npz 里应包含：

```text
fps
joint_pos
joint_vel
body_pos_w
body_quat_w
body_lin_vel_w
body_ang_vel_w
```

## 3. 先检查 motion 是否正常

训练前先回放 motion，确认 retarget 动作没有明显穿模、抖动、脚离谱等问题。

```bash
python scripts/replay_npz_local.py \
  --motion_file ./motions/walk1_subject2.npz \
  --device cuda:0
```

换动作只需要换 `--motion_file`：

```bash
python scripts/replay_npz_local.py \
  --motion_file ./motions/dance1_subject1.npz \
  --device cuda:0
```

这个脚本只是把参考 motion 播出来，不是 policy inference。

## 4. 本地训练 policy

推荐先训练 `walk1_subject2.npz`，比较稳。

```bash
python scripts/rsl_rl/train_local.py \
  --motion_file ./motions/walk1_subject2.npz \
  --num_envs 4096 \
  --device cuda:0 \
  --headless \
  --run_name walk1_subject2
```

常用参数：

```text
--motion_file       选择训练哪个 npz 动作
--num_envs          并行环境数，默认环境配置是 4096
--device            训练设备，例如 cuda:0 / cuda:1
--max_iterations    最大训练迭代数，默认 30000
--run_name          log 目录后缀
--logger            默认 tensorboard，本地训练推荐保持 tensorboard
--headless          不开 Isaac Sim GUI
```

快速 smoke test 可以先跑很少迭代：

```bash
python scripts/rsl_rl/train_local.py \
  --motion_file ./motions/walk1_subject2.npz \
  --num_envs 128 \
  --device cuda:0 \
  --headless \
  --max_iterations 10 \
  --run_name smoke
```

训练日志保存到：

```text
logs/rsl_rl/g1_flat/<时间>_<run_name>/
```

默认 PPO 配置：

```text
max_iterations = 30000
save_interval = 500
experiment_name = g1_flat
```

本地训练使用的默认 task 是：

```text
Tracking-Flat-G1-Wo-State-Estimation-v0
```

这个版本去掉了 policy 里的 `motion_anchor_pos_b` 和 `base_lin_vel`，更接近实机可观测输入。

## 5. checkpoint 和 ONNX 在哪里

每次保存 checkpoint 时，本地 runner 会自动导出 ONNX。

训练目录一般长这样：

```text
logs/rsl_rl/g1_flat/2026-xx-xx_xx-xx-xx_walk1_subject2/
  model_500.pt
  model_1000.pt
  ...
  2026-xx-xx_xx-xx-xx_walk1_subject2.onnx
  params/
```

找最新模型：

```bash
find logs/rsl_rl/g1_flat -name "model_*.pt" | sort | tail
find logs/rsl_rl/g1_flat -name "*.onnx" | sort | tail
```

注意：这个 ONNX 是 motion tracking policy。它不是速度命令 locomotion policy；部署时需要维护 `time_step` / motion phase。

ONNX 输入：

```text
obs
time_step
```

ONNX 输出：

```text
actions
joint_pos
joint_vel
body_pos_w
body_quat_w
body_lin_vel_w
body_ang_vel_w
```

## 6. 回放训练好的 policy

官方 `play.py` 支持两种方式：

### 6.1 使用 WandB run 回放

如果训练时使用 WandB：

```bash
python scripts/rsl_rl/play.py \
  --task Tracking-Flat-G1-v0 \
  --num_envs 2 \
  --device cuda:0 \
  --wandb_path <entity/project/run_id>
```

如果要指定某个模型文件：

```bash
python scripts/rsl_rl/play.py \
  --task Tracking-Flat-G1-v0 \
  --num_envs 2 \
  --device cuda:0 \
  --wandb_path <entity/project/run_id>/model_5000.pt
```

### 6.2 使用本地 checkpoint 回放

本地 checkpoint 的命令形式是：

```bash
python scripts/rsl_rl/play.py \
  --task Tracking-Flat-G1-Wo-State-Estimation-v0 \
  --num_envs 2 \
  --device cuda:0 \
  --load_run <时间>_<run_name> \
  --checkpoint model_5000.pt \
  --motion_file ./motions/walk1_subject2.npz
```

当前代码有一个小坑：`play.py` 在本地 checkpoint 分支没有把 `--motion_file` 写入 `env_cfg.commands.motion.motion_file`。如果本地 play 报 `motion_file` 缺失，需要在 `scripts/rsl_rl/play.py` 的非 WandB 分支创建环境前补一行：

```python
if args_cli.motion_file is not None:
    env_cfg.commands.motion.motion_file = args_cli.motion_file
```

训练过程中已经自动导出 ONNX，所以如果只是为了部署，通常可以直接使用训练目录里的 ONNX。

## 7. 把 CSV 转成本地 NPZ

输入 CSV 要是已经 retarget 到 G1 的 generalized coordinates。脚本假设 CSV 格式为：

```text
base_pos(3), base_quat_xyzw(4), joint_pos(29)
```

转换命令：

```bash
python scripts/csv_to_npz_local.py \
  --input_file /path/to/motion.csv \
  --input_fps 30 \
  --output_fps 50 \
  --output_name my_motion \
  --output_dir ./motions \
  --device cuda:0 \
  --headless
```

只截取一段 motion：

```bash
python scripts/csv_to_npz_local.py \
  --input_file /path/to/motion.csv \
  --input_fps 30 \
  --frame_range 122 722 \
  --output_fps 50 \
  --output_name my_motion_clip \
  --output_dir ./motions \
  --device cuda:0 \
  --headless
```

转换后先回放检查：

```bash
python scripts/replay_npz_local.py \
  --motion_file ./motions/my_motion.npz \
  --device cuda:0
```

## 8. WandB registry 流程

如果要按官方方式管理大批 motion，可以用 WandB registry。

CSV 转 NPZ 并上传：

```bash
python scripts/csv_to_npz.py \
  --input_file /path/to/motion.csv \
  --input_fps 30 \
  --output_name motion_name \
  --output_fps 50 \
  --headless
```

用 registry motion 训练：

```bash
python scripts/rsl_rl/train.py \
  --task Tracking-Flat-G1-v0 \
  --registry_name <entity>-org/wandb-registry-motions/<motion_name> \
  --num_envs 4096 \
  --device cuda:0 \
  --headless \
  --logger wandb \
  --log_project_name bymimic \
  --run_name motion_name
```

如果 `registry_name` 没带 `:latest`，代码会自动加上。

## 9. 三个 G1 task 怎么选

仓库注册了三个 G1 tracking task：

```text
Tracking-Flat-G1-v0
Tracking-Flat-G1-Wo-State-Estimation-v0
Tracking-Flat-G1-Low-Freq-v0
```

建议：

```text
仿真效果优先：Tracking-Flat-G1-v0
准备上实机：Tracking-Flat-G1-Wo-State-Estimation-v0
低频控制实验：Tracking-Flat-G1-Low-Freq-v0
```

## 10. 这套方法在训练什么

这不是普通速度命令 locomotion，而是逐帧跟踪一段全身参考 motion。

policy 观察里包含：

```text
参考 joint_pos / joint_vel
机器人当前关节状态
机器人角速度
last action
部分 anchor/body tracking 信息
```

reward 主要追：

```text
torso/anchor 全局位置和姿态
全身 body 相对位置和姿态
全身 body 线速度和角速度
action smoothness
关节限位
非期望接触
```

所以它生成的是“跟随某条参考动作”的控制器，不是通过手柄给 `vx, vy, wz` 的通用行走 policy。

## 11. 常见问题

### Q: 默认训练哪个动作？

`train_local.py` 默认：

```text
./motions/walk1_subject2.npz
```

但建议每次显式写 `--motion_file`，避免跑错。

### Q: 默认 num_envs 是多少？

环境配置默认是 4096。命令行 `--num_envs` 可以覆盖。

### Q: 怎么选 GPU？

用 Isaac Lab 的 AppLauncher 参数：

```bash
--device cuda:0
--device cuda:1
```

### Q: 如何改训练步数？

```bash
--max_iterations 10000
```

### Q: 如何恢复训练？

```bash
python scripts/rsl_rl/train_local.py \
  --motion_file ./motions/walk1_subject2.npz \
  --device cuda:0 \
  --headless \
  --resume True \
  --load_run <时间>_<run_name> \
  --checkpoint model_5000.pt
```

### Q: 为什么一个动作要训练一个 policy？

当前代码是 motion tracking：policy 绑定一段 reference motion。想换动作，通常要换 `motion_file` 重新训练，或者训练更复杂的多动作/条件化控制器。

### Q: 实机部署需要注意什么？

部署时要保持和训练一致：

```text
关节顺序
default_joint_pos
action_scale
PD stiffness/damping
observation 顺序
normalizer
motion time_step
控制频率
```

ONNX metadata 里会写入一部分关键信息，例如 joint names、action scale、default joint pos、observation names。

## 12. 推荐实验顺序

1. 回放 `walk1_subject2.npz`，确认 motion 正常。
2. 用 `walk1_subject2.npz` 跑 10 iter smoke test。
3. 用 4096 env 正式训练 walk。
4. 检查训练目录里的 ONNX 和 checkpoint。
5. 再试 `dance1_subject1.npz`。
6. 最后再碰 `jumps1_subject1.npz` 这种更高动态动作。

