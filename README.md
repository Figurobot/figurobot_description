# figurobot_description

[中文](#中文) | [English](#english)

---

<a id="中文"></a>

## 中文

Figurobot 人形机器人统一模型描述仓库，提供各型号机器人的 **URDF**、**MuJoCo MJCF (`.xml`)**、**STL 网格文件**，以及用于仿真与强化学习训练的关节顺序、限位、默认站立姿态和 PD 控制参数说明。

### 机器人型号一览

| 型号 | 自由度 (DoF) | 身高（零位） | 体重 | 模型目录与参数说明 |
| --- | --- | --- | --- | --- |
| **FR-R1** | 27（下肢 12 + 躯干 3 + 上肢 10 + 头部 2） | 0.62 m（`0.6196 m`） | 1.361 kg | [robots/FR-R1/](robots/FR-R1/)（[关节与训练参数说明](robots/FR-R1/README.md)） |

### 目录结构约定

每个机器人型号位于 `robots/<MODEL_NAME>/` 目录下，包含以下标准子目录：

```text
robots/<MODEL_NAME>/
├── README.md          # 关节顺序（Index）、限位、默认站立角与推荐 PD 参数
├── urdf/              # URDF 模型文件
├── mjcf/              # MuJoCo MJCF (.xml) 模型文件
└── meshes/            # 视觉与碰撞网格文件（*.STL）
```

---

<a id="english"></a>

## English

Unified model description repository for Figurobot humanoid robots, providing **URDF**, **MuJoCo MJCF (`.xml`)**, and **STL mesh files** for each robot model, along with joint ordering, joint limits, default standing pose, and PD control parameters for simulation and reinforcement learning training.

### Robot Models

| Model | DoF | Height (Zero Pose) | Weight | Model Directory & Parameters |
| --- | --- | --- | --- | --- |
| **FR-R1** | 27 (Lower Limbs 12 + Torso 3 + Upper Limbs 10 + Head 2) | 0.62 m (`0.6196 m`) | 1.361 kg | [robots/FR-R1/](robots/FR-R1/) ([Joint & Training Parameters](robots/FR-R1/README.md)) |

### Directory Structure Convention

Each robot model is located under `robots/<MODEL_NAME>/` and contains the following standard subdirectories:

```text
robots/<MODEL_NAME>/
├── README.md          # Joint ordering (Index), limits, default standing angles & recommended PD parameters
├── urdf/              # URDF model files
├── mjcf/              # MuJoCo MJCF (.xml) model files
└── meshes/            # Visual and collision mesh files (*.STL)
```
