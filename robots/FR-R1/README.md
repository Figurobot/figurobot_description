# FR-R1 机器人模型与训练参数说明 / FR-R1 Robot Model & Training Parameters

[中文](#中文) | [English](#english)

---

<a id="中文"></a>

## 中文

本目录提供 **FR-R1** 人形机器人（带背包版本，头部关节为可动 `revolute` 配置）的 URDF、MJCF XML、STL 模型文件及对应的关节限位与电机动力学参数。

### 1. 目录结构

```text
FR-R1/
├── README.md                                  # 本说明文档
├── urdf/
│   └── FR-R1.urdf     # 27 个可动关节（含头部 2 自由度），已更新速度上限
├── mjcf/
│   └── FR-R1.xml      # MuJoCo 模型（27 个铰链关节，纯力矩电机）
└── meshes/
    └── *.STL                                  # 30 个视觉与碰撞网格文件
```

> 说明：URDF 与 MJCF XML 均使用相对路径 `../meshes/` 引用网格文件，保持上述目录结构即可直接加载。

---

### 2. 关节顺序、限位与默认站立角度（全部 27 个关节）

- **索引说明**：下表 `Index`（`0`–`26`）与 [FR-R1.urdf](urdf/FR-R1.urdf) 的关节定义顺序、以及 [FR-R1.xml](mjcf/FR-R1.xml) 中 `<actuator>`（`ctrl[0:27]`）顺序完全一致。在 MuJoCo 中因存在浮动基座 `floating_base_joint`（占 `qpos[0:7]`、`qvel[0:6]`），对应关节位置为 `qpos[7 + Index]`、关节速度为 `qvel[6 + Index]`。
- **单位说明**：位置限位与默认站立角为弧度 `rad`（括号内为角度 `deg`），最大力矩 `effort` 为 `N·m`，最大速度 `velocity`（无负载转速）为 `rad/s`。
- **默认站立姿态（`default_root_pos` / `default_joint_pos`）**：默认根部高度 `default_root_pos = (0.0, 0.0, 0.34)`（m），下肢与上肢均采用微屈默认站立姿态（具体数值见下表及第 4 节 Python 配置）。

#### 下肢（左腿 / 右腿，Index 0–11）

| Index | 关节名称 | 类型 | 轴向 (`xyz`) | 下限 Lower (`rad` / `deg`) | 上限 Upper (`rad` / `deg`) | 默认站立角 (`rad`) | 最大力矩 `effort` (N·m) | 最大速度 `velocity` (rad/s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `l_hip_pitch_joint` | `revolute` | `0 -1 0` | -2.87 (-164.44°) | 2.90 (166.16°) | `0.18` | 1.60 | 6.283 |
| 1 | `l_hip_roll_joint` | `revolute` | `1 0 0` | -0.12 (-6.88°) | 2.30 (131.78°) | `0.0` | 1.60 | 6.283 |
| 2 | `l_hip_yaw_joint` | `revolute` | `0 0 -1` | -1.57 (-89.95°) | 1.57 (89.95°) | `0.0` | 0.53 | 6.032 |
| 3 | `l_knee_pitch_joint` | `revolute` | `0 1 0` | 0.00 (0.00°) | 1.95 (111.73°) | `0.40` | 1.60 | 6.283 |
| 4 | `l_ankle_pitch_joint` | `revolute` | `0 1 0` | -0.61 (-34.95°) | 0.58 (33.23°) | `-0.22` | 1.60 | 6.283 |
| 5 | `l_ankle_roll_joint` | `revolute` | `1 0 0` | -1.71 (-97.98°) | 1.68 (96.26°) | `0.0` | 1.20 | 6.283 |
| 6 | `r_hip_pitch_joint` | `revolute` | `0 1 0` | -2.90 (-166.16°) | 2.87 (164.44°) | `-0.18` | 1.60 | 6.283 |
| 7 | `r_hip_roll_joint` | `revolute` | `1 0 0` | -2.30 (-131.78°) | 0.12 (6.88°) | `0.0` | 1.60 | 6.283 |
| 8 | `r_hip_yaw_joint` | `revolute` | `0 0 -1` | -1.57 (-89.95°) | 1.57 (89.95°) | `0.0` | 0.53 | 6.032 |
| 9 | `r_knee_pitch_joint` | `revolute` | `0 1 0` | 0.00 (0.00°) | 1.95 (111.73°) | `0.40` | 1.60 | 6.283 |
| 10 | `r_ankle_pitch_joint` | `revolute` | `0 1 0` | -0.58 (-33.23°) | 0.61 (34.95°) | `-0.22` | 1.60 | 6.283 |
| 11 | `r_ankle_roll_joint` | `revolute` | `1 0 0` | -1.68 (-96.26°) | 1.71 (97.98°) | `0.0` | 1.20 | 6.283 |

#### 躯干（腰 / 胸，Index 12–14）

| Index | 关节名称 | 类型 | 轴向 (`xyz`) | 下限 Lower (`rad` / `deg`) | 上限 Upper (`rad` / `deg`) | 默认站立角 (`rad`) | 最大力矩 `effort` (N·m) | 最大速度 `velocity` (rad/s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 12 | `waist_yaw_joint` | `revolute` | `0 0 -1` | -1.57 (-89.95°) | 1.57 (89.95°) | `0.0` | 1.20 | 6.283 |
| 13 | `chest_roll_joint` | `revolute` | `1 0 0` | -0.27 (-15.47°) | 0.27 (15.47°) | `0.0` | 1.20 | 6.283 |
| 14 | `chest_pitch_joint` | `revolute` | `0 1 0` | -0.30 (-17.19°) | 0.82 (46.98°) | `0.0` | 1.20 | 6.283 |

#### 上肢（左臂 / 右臂，Index 15–24）

| Index | 关节名称 | 类型 | 轴向 (`xyz`) | 下限 Lower (`rad` / `deg`) | 上限 Upper (`rad` / `deg`) | 默认站立角 (`rad`) | 最大力矩 `effort` (N·m) | 最大速度 `velocity` (rad/s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 15 | `l_shoulder_pitch_joint` | `revolute` | `0 -1 0` | -0.80 (-45.84°) | 3.00 (171.89°) | `-0.18` | 0.40 | 5.236 |
| 16 | `l_shoulder_roll_joint` | `revolute` | `1 0 0` | -1.87 (-107.14°) | 0.80 (45.84°) | `-1.18` | 0.40 | 5.236 |
| 17 | `l_upper_arm_yaw_joint` | `revolute` | `0 -1 0` | -1.40 (-80.21°) | 1.40 (80.21°) | `-0.47` | 0.20 | 6.872 |
| 18 | `l_elbow_pitch_joint` | `revolute` | `0 0 -1` | 0.00 (0.00°) | 2.20 (126.05°) | `0.60` | 0.40 | 5.236 |
| 19 | `l_wrist_roll_joint` | `revolute` | `-1 0 0` | -2.50 (-143.24°) | 2.11 (120.89°) | `0.0` | 0.14 | 4.189 |
| 20 | `r_shoulder_pitch_joint` | `revolute` | `0 1 0` | -3.00 (-171.89°) | 0.80 (45.84°) | `0.18` | 0.40 | 5.236 |
| 21 | `r_shoulder_roll_joint` | `revolute` | `1 0 0` | -0.80 (-45.84°) | 1.87 (107.14°) | `1.18` | 0.40 | 5.236 |
| 22 | `r_upper_arm_yaw_joint` | `revolute` | `0 1 0` | -1.40 (-80.21°) | 1.40 (80.21°) | `0.47` | 0.20 | 6.872 |
| 23 | `r_elbow_pitch_joint` | `revolute` | `0 0 -1` | -2.20 (-126.05°) | 0.00 (0.00°) | `-0.60` | 0.40 | 5.236 |
| 24 | `r_wrist_roll_joint` | `revolute` | `1 0 0` | -2.50 (-143.24°) | 2.11 (120.89°) | `0.0` | 0.14 | 4.189 |

#### 头部（Index 25–26）

| Index | 关节名称 | 类型 | 轴向 (`xyz`) | 下限 Lower (`rad` / `deg`) | 上限 Upper (`rad` / `deg`) | 默认站立角 (`rad`) | 最大力矩 `effort` (N·m) | 最大速度 `velocity` (rad/s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 25 | `head_yaw_joint` | `revolute` | `0 0 -1` | -1.57 (-89.95°) | 1.57 (89.95°) | `0.0` | 0.20 | 8.378 |
| 26 | `head_pitch_joint` | `revolute` | `0 1 0` | -0.85 (-48.70°) | 0.52 (29.79°) | `0.0` | 0.40 | 6.283 |

---

### 3. 电机 PD 增益与动力学参数（25 个主控关节）

以下参数用于仿真训练（`kp` / `kd` / `armature` 及实测关节摩擦参数）：

| 关节（左右对称） | `kp` (N·m/rad) | `kd` (N·m·s/rad) | `armature` (kg·m²) | 静摩擦 `static` (N·m) | 动摩擦 `dynamic` (N·m) | 粘滞阻尼 `viscous` (N·m·s/rad) |
| --- | --- | --- | --- | --- | --- | --- |
| `*_hip_pitch_joint` | 7.999755844 | 0.610388818 | 0.0075 | 0.266 | 0.123 | 0.0094 |
| `*_hip_roll_joint` | 10.0 | 0.457791613 | 0.0075 | 0.266 | 0.123 | 0.0094 |
| `*_hip_yaw_joint` | 2.441555271 | 0.053409022 | 0.00165 | 0.13 | 0.0465 | 0.004 |
| `*_knee_pitch_joint` | 7.999755844 | 0.366233291 | 0.0075 | 0.266 | 0.123 | 0.0094 |
| `*_ankle_pitch_joint` | 9.155832265 | 0.412012452 | 0.0075 | 0.266 | 0.123 | 0.0094 |
| `*_ankle_roll_joint` | 8.679728987 | 0.244155527 | 0.00359 | 0.12 | 0.076 | 0.006 |
| `waist_yaw_joint` | 10.0 | 0.152597204 | 0.00359 | 0.12 | 0.076 | 0.006 |
| `chest_roll_joint` | 2.441555271 | 0.071720686 | 0.00359 | 0.12 | 0.076 | 0.006 |
| `chest_pitch_joint` | 3.662332906 | 0.059512910 | 0.00359 | 0.12 | 0.076 | 0.006 |
| `*_shoulder_pitch_joint` | 1.220777635 | 0.061038882 | 0.0027 | 0.069 | 0.029 | 0.0094 |
| `*_shoulder_roll_joint` | 1.220777635 | 0.061038882 | 0.0027 | 0.069 | 0.029 | 0.0094 |
| `*_upper_arm_yaw_joint` | 0.610388818 | 0.015259720 | 0.0025 | 0.09 | 0.0022 | 0.037 |
| `*_elbow_pitch_joint` | 1.220777635 | 0.061038882 | 0.0027 | 0.069 | 0.029 | 0.0094 |
| `*_wrist_roll_joint` | 0.438259171 | 0.009155832 | 0.0014 | 0.0522 | 0.0522 | 0.0018 |

> 注：头部 `head_yaw_joint` 与 `head_pitch_joint` 在 MJCF 中对应 `arm_motor` 动力学参数（`armature = 0.0027`，`damping = 0.0094`，`frictionloss = 0.069`）。

---

### 4. 默认站立配置（Python 参考）

```python
default_root_pos = (0.0, 0.0, 0.34)
default_joint_pos = {
    "l_hip_pitch_joint": 0.18,
    "l_hip_roll_joint": 0.0,
    "l_hip_yaw_joint": 0.0,
    "l_knee_pitch_joint": 0.40,
    "l_ankle_pitch_joint": -0.22,
    "l_ankle_roll_joint": 0.0,
    "r_hip_pitch_joint": -0.18,
    "r_hip_roll_joint": 0.0,
    "r_hip_yaw_joint": 0.0,
    "r_knee_pitch_joint": 0.40,
    "r_ankle_pitch_joint": -0.22,
    "r_ankle_roll_joint": 0.0,
    "waist_yaw_joint": 0.0,
    "chest_roll_joint": 0.0,
    "chest_pitch_joint": 0.0,
    "l_shoulder_pitch_joint": -0.18,
    "l_shoulder_roll_joint": -1.18,
    "l_upper_arm_yaw_joint": -0.47,
    "l_elbow_pitch_joint": 0.60,
    "l_wrist_roll_joint": 0.0,
    "r_shoulder_pitch_joint": 0.18,
    "r_shoulder_roll_joint": 1.18,
    "r_upper_arm_yaw_joint": 0.47,
    "r_elbow_pitch_joint": -0.60,
    "r_wrist_roll_joint": 0.0,
    "head_yaw_joint": 0.0,
    "head_pitch_joint": 0.0,
}
```

---

### 5. 训练控制延迟建议

- **电机指令延迟建议范围**：建议在训练时为关节指令随机加入 **4–10 个物理步（约 20–50 ms，按 200 Hz 物理步频计）** 的通信与执行延迟，以贴近真机控制链路响应。

---

<a id="english"></a>

## English

This directory provides the URDF, MJCF XML, and STL model files for the **FR-R1** humanoid robot (backpack version, with movable `revolute` head joints), along with the corresponding joint limits and motor dynamics parameters.

### 1. Directory Structure

```text
FR-R1/
├── README.md                                  # This documentation
├── urdf/
│   └── FR-R1.urdf     # 27 movable joints (including 2-DoF head), with updated velocity limits
├── mjcf/
│   └── FR-R1.xml      # MuJoCo model (27 hinge joints, pure torque motors)
└── meshes/
    └── *.STL                                  # 30 visual and collision mesh files
```

> Note: Both the URDF and MJCF XML reference mesh files via the relative path `../meshes/`. Keep the directory structure above to load them directly.

---

### 2. Joint Ordering, Limits, and Default Standing Angles (All 27 Joints)

- **Index Mapping**: The `Index` (`0`–`26`) in the tables below matches the joint definition order in [FR-R1.urdf](urdf/FR-R1.urdf) and the `<actuator>` (`ctrl[0:27]`) order in [FR-R1.xml](mjcf/FR-R1.xml). In MuJoCo, because of the `floating_base_joint` (`qpos[0:7]`, `qvel[0:6]`), the corresponding joint position is `qpos[7 + Index]` and joint velocity is `qvel[6 + Index]`.
- **Units**: Position limits and default standing angles are in radians `rad` (degrees `deg` in parentheses), maximum torque `effort` is in `N·m`, and maximum `velocity` (no-load speed) is in `rad/s`.
- **Default Standing Pose (`default_root_pos` / `default_joint_pos`)**: The default root position is `default_root_pos = (0.0, 0.0, 0.34)` (m), with slightly bent lower and upper limbs (see the tables below and Section 4 for the Python configuration).

#### Lower Limbs (Left / Right Leg, Index 0–11)

| Index | Joint Name | Type | Axis (`xyz`) | Lower Limit (`rad` / `deg`) | Upper Limit (`rad` / `deg`) | Default Angle (`rad`) | Max `effort` (N·m) | Max `velocity` (rad/s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `l_hip_pitch_joint` | `revolute` | `0 -1 0` | -2.87 (-164.44°) | 2.90 (166.16°) | `0.18` | 1.60 | 6.283 |
| 1 | `l_hip_roll_joint` | `revolute` | `1 0 0` | -0.12 (-6.88°) | 2.30 (131.78°) | `0.0` | 1.60 | 6.283 |
| 2 | `l_hip_yaw_joint` | `revolute` | `0 0 -1` | -1.57 (-89.95°) | 1.57 (89.95°) | `0.0` | 0.53 | 6.032 |
| 3 | `l_knee_pitch_joint` | `revolute` | `0 1 0` | 0.00 (0.00°) | 1.95 (111.73°) | `0.40` | 1.60 | 6.283 |
| 4 | `l_ankle_pitch_joint` | `revolute` | `0 1 0` | -0.61 (-34.95°) | 0.58 (33.23°) | `-0.22` | 1.60 | 6.283 |
| 5 | `l_ankle_roll_joint` | `revolute` | `1 0 0` | -1.71 (-97.98°) | 1.68 (96.26°) | `0.0` | 1.20 | 6.283 |
| 6 | `r_hip_pitch_joint` | `revolute` | `0 1 0` | -2.90 (-166.16°) | 2.87 (164.44°) | `-0.18` | 1.60 | 6.283 |
| 7 | `r_hip_roll_joint` | `revolute` | `1 0 0` | -2.30 (-131.78°) | 0.12 (6.88°) | `0.0` | 1.60 | 6.283 |
| 8 | `r_hip_yaw_joint` | `revolute` | `0 0 -1` | -1.57 (-89.95°) | 1.57 (89.95°) | `0.0` | 0.53 | 6.032 |
| 9 | `r_knee_pitch_joint` | `revolute` | `0 1 0` | 0.00 (0.00°) | 1.95 (111.73°) | `0.40` | 1.60 | 6.283 |
| 10 | `r_ankle_pitch_joint` | `revolute` | `0 1 0` | -0.58 (-33.23°) | 0.61 (34.95°) | `-0.22` | 1.60 | 6.283 |
| 11 | `r_ankle_roll_joint` | `revolute` | `1 0 0` | -1.68 (-96.26°) | 1.71 (97.98°) | `0.0` | 1.20 | 6.283 |

#### Torso (Waist / Chest, Index 12–14)

| Index | Joint Name | Type | Axis (`xyz`) | Lower Limit (`rad` / `deg`) | Upper Limit (`rad` / `deg`) | Default Angle (`rad`) | Max `effort` (N·m) | Max `velocity` (rad/s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 12 | `waist_yaw_joint` | `revolute` | `0 0 -1` | -1.57 (-89.95°) | 1.57 (89.95°) | `0.0` | 1.20 | 6.283 |
| 13 | `chest_roll_joint` | `revolute` | `1 0 0` | -0.27 (-15.47°) | 0.27 (15.47°) | `0.0` | 1.20 | 6.283 |
| 14 | `chest_pitch_joint` | `revolute` | `0 1 0` | -0.30 (-17.19°) | 0.82 (46.98°) | `0.0` | 1.20 | 6.283 |

#### Upper Limbs (Left / Right Arm, Index 15–24)

| Index | Joint Name | Type | Axis (`xyz`) | Lower Limit (`rad` / `deg`) | Upper Limit (`rad` / `deg`) | Default Angle (`rad`) | Max `effort` (N·m) | Max `velocity` (rad/s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 15 | `l_shoulder_pitch_joint` | `revolute` | `0 -1 0` | -0.80 (-45.84°) | 3.00 (171.89°) | `-0.18` | 0.40 | 5.236 |
| 16 | `l_shoulder_roll_joint` | `revolute` | `1 0 0` | -1.87 (-107.14°) | 0.80 (45.84°) | `-1.18` | 0.40 | 5.236 |
| 17 | `l_upper_arm_yaw_joint` | `revolute` | `0 -1 0` | -1.40 (-80.21°) | 1.40 (80.21°) | `-0.47` | 0.20 | 6.872 |
| 18 | `l_elbow_pitch_joint` | `revolute` | `0 0 -1` | 0.00 (0.00°) | 2.20 (126.05°) | `0.60` | 0.40 | 5.236 |
| 19 | `l_wrist_roll_joint` | `revolute` | `-1 0 0` | -2.50 (-143.24°) | 2.11 (120.89°) | `0.0` | 0.14 | 4.189 |
| 20 | `r_shoulder_pitch_joint` | `revolute` | `0 1 0` | -3.00 (-171.89°) | 0.80 (45.84°) | `0.18` | 0.40 | 5.236 |
| 21 | `r_shoulder_roll_joint` | `revolute` | `1 0 0` | -0.80 (-45.84°) | 1.87 (107.14°) | `1.18` | 0.40 | 5.236 |
| 22 | `r_upper_arm_yaw_joint` | `revolute` | `0 1 0` | -1.40 (-80.21°) | 1.40 (80.21°) | `0.47` | 0.20 | 6.872 |
| 23 | `r_elbow_pitch_joint` | `revolute` | `0 0 -1` | -2.20 (-126.05°) | 0.00 (0.00°) | `-0.60` | 0.40 | 5.236 |
| 24 | `r_wrist_roll_joint` | `revolute` | `1 0 0` | -2.50 (-143.24°) | 2.11 (120.89°) | `0.0` | 0.14 | 4.189 |

#### Head (Index 25–26)

| Index | Joint Name | Type | Axis (`xyz`) | Lower Limit (`rad` / `deg`) | Upper Limit (`rad` / `deg`) | Default Angle (`rad`) | Max `effort` (N·m) | Max `velocity` (rad/s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 25 | `head_yaw_joint` | `revolute` | `0 0 -1` | -1.57 (-89.95°) | 1.57 (89.95°) | `0.0` | 0.20 | 8.378 |
| 26 | `head_pitch_joint` | `revolute` | `0 1 0` | -0.85 (-48.70°) | 0.52 (29.79°) | `0.0` | 0.40 | 6.283 |

---

### 3. Motor PD Gains and Dynamics Parameters (25 Primary Actuated Joints)

The following parameters are used for simulation training (`kp` / `kd` / `armature` and measured joint friction parameters):

| Joint (Symmetric Left/Right) | `kp` (N·m/rad) | `kd` (N·m·s/rad) | `armature` (kg·m²) | Static Friction `static` (N·m) | Dynamic Friction `dynamic` (N·m) | Viscous Damping `viscous` (N·m·s/rad) |
| --- | --- | --- | --- | --- | --- | --- |
| `*_hip_pitch_joint` | 7.999755844 | 0.610388818 | 0.0075 | 0.266 | 0.123 | 0.0094 |
| `*_hip_roll_joint` | 10.0 | 0.457791613 | 0.0075 | 0.266 | 0.123 | 0.0094 |
| `*_hip_yaw_joint` | 2.441555271 | 0.053409022 | 0.00165 | 0.13 | 0.0465 | 0.004 |
| `*_knee_pitch_joint` | 7.999755844 | 0.366233291 | 0.0075 | 0.266 | 0.123 | 0.0094 |
| `*_ankle_pitch_joint` | 9.155832265 | 0.412012452 | 0.0075 | 0.266 | 0.123 | 0.0094 |
| `*_ankle_roll_joint` | 8.679728987 | 0.244155527 | 0.00359 | 0.12 | 0.076 | 0.006 |
| `waist_yaw_joint` | 10.0 | 0.152597204 | 0.00359 | 0.12 | 0.076 | 0.006 |
| `chest_roll_joint` | 2.441555271 | 0.071720686 | 0.00359 | 0.12 | 0.076 | 0.006 |
| `chest_pitch_joint` | 3.662332906 | 0.059512910 | 0.00359 | 0.12 | 0.076 | 0.006 |
| `*_shoulder_pitch_joint` | 1.220777635 | 0.061038882 | 0.0027 | 0.069 | 0.029 | 0.0094 |
| `*_shoulder_roll_joint` | 1.220777635 | 0.061038882 | 0.0027 | 0.069 | 0.029 | 0.0094 |
| `*_upper_arm_yaw_joint` | 0.610388818 | 0.015259720 | 0.0025 | 0.09 | 0.0022 | 0.037 |
| `*_elbow_pitch_joint` | 1.220777635 | 0.061038882 | 0.0027 | 0.069 | 0.029 | 0.0094 |
| `*_wrist_roll_joint` | 0.438259171 | 0.009155832 | 0.0014 | 0.0522 | 0.0522 | 0.0018 |

> Note: In the MJCF file, `head_yaw_joint` and `head_pitch_joint` use the `arm_motor` dynamics parameters (`armature = 0.0027`, `damping = 0.0094`, `frictionloss = 0.069`).

---

### 4. Default Standing Configuration (Python Reference)

```python
default_root_pos = (0.0, 0.0, 0.34)
default_joint_pos = {
    "l_hip_pitch_joint": 0.18,
    "l_hip_roll_joint": 0.0,
    "l_hip_yaw_joint": 0.0,
    "l_knee_pitch_joint": 0.40,
    "l_ankle_pitch_joint": -0.22,
    "l_ankle_roll_joint": 0.0,
    "r_hip_pitch_joint": -0.18,
    "r_hip_roll_joint": 0.0,
    "r_hip_yaw_joint": 0.0,
    "r_knee_pitch_joint": 0.40,
    "r_ankle_pitch_joint": -0.22,
    "r_ankle_roll_joint": 0.0,
    "waist_yaw_joint": 0.0,
    "chest_roll_joint": 0.0,
    "chest_pitch_joint": 0.0,
    "l_shoulder_pitch_joint": -0.18,
    "l_shoulder_roll_joint": -1.18,
    "l_upper_arm_yaw_joint": -0.47,
    "l_elbow_pitch_joint": 0.60,
    "l_wrist_roll_joint": 0.0,
    "r_shoulder_pitch_joint": 0.18,
    "r_shoulder_roll_joint": 1.18,
    "r_upper_arm_yaw_joint": 0.47,
    "r_elbow_pitch_joint": -0.60,
    "r_wrist_roll_joint": 0.0,
    "head_yaw_joint": 0.0,
    "head_pitch_joint": 0.0,
}
```

---

### 5. Recommended Control Delay for Training

- **Recommended Motor Command Delay Range**: During training, it is recommended to randomly inject **4–10 physics steps (approx. 20–50 ms at a 200 Hz physics frequency)** of communication and execution delay to match real-robot control loop latency.
