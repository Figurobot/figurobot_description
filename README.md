# figurobot_description

Figurobot 人形机器人统一模型描述仓库，提供各型号机器人的 **URDF**、**MuJoCo MJCF (`.xml`)**、**STL 网格文件**，以及用于仿真与强化学习训练的关节顺序、限位、默认站立姿态和 PD 控制参数说明。

## 机器人型号一览

| 型号 | 自由度 (DoF) | 身高（零位） | 体重 | 模型目录与参数说明 |
| --- | --- | --- | --- | --- |
| **FR-R1** | 27（下肢 12 + 躯干 3 + 上肢 10 + 头部 2） | 0.62 m（`0.6196 m`） | 1.361 kg | [robots/FR-R1/](robots/FR-R1/)（[关节与训练参数说明](robots/FR-R1/README.md)） |

## 目录结构约定

每个机器人型号位于 `robots/<MODEL_NAME>/` 目录下，包含以下标准子目录：

```text
robots/<MODEL_NAME>/
├── README.md          # 关节顺序（Index）、限位、默认站立角与推荐 PD 参数
├── urdf/              # URDF 模型文件
├── mjcf/              # MuJoCo MJCF (.xml) 模型文件
└── meshes/            # 视觉与碰撞网格文件（*.STL）
```
