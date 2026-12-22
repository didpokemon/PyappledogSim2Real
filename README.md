# PyAppleDog Sim2Real

## 1. 简介

本项目用于自己学习，其基于 B 站 UP 主 **「灯哥开源」** 的开源项目 **三代菠萝狗（PyAppleDog）** 与 **NVIDIA IsaacLab** 实现的 Sim-to-Real 强化学习运动控制项目。

在约 **450 g、8 自由度、无关节角/力矩回读的三线 MG90S 舵机 + ESP32-WROVER-B** 极低成本微四足平台上，本项目使用 IsaacLab（RSL-RL 非对称 PPO）完成仿真训练与诊断，并通过 **ESP32 原生 C 量化推理固件**实现脱离上位机的端侧 50 Hz 闭环控制。

### 硬件约束与核心指标速览

| 维度 | 平台规格 / 当前量化进展 | 口径说明 |
|---|---|---|
| **本体与算力** | `约为0.45 kg`、8 DOF、8 路三线 MG90S 舵机（PCA9685 驱动，**无位置编码器**）、ESP32-WROVER-B（240 MHz + PSRAM）+ 6 轴 IMU | 大腿惯量约 `4.01×10⁻⁵ kg·m²`、`电机补偿惯量=1e-3` |
| **策略网络** | 非对称 PPO：Actor **85 维**（`17 维 × 5 帧历史`：陀螺仪 + 投影重力 + 速度命令 + 上一目标偏移），MLP `85→128→128→128→8`（ELU，45,064 参数）；Critic **223 维**(额外增加高度扫描) | `1 kHz(1ms)` 物理步 / `50 Hz` 控制步 |

---

## 2. 目的

鉴于三代菠萝狗原开源项目（`PA-Dynamics`）仅提供基于逆运动学与固定相位的传统手写步态，**没有开源强化学习控制策略**，我尝试从零独立搭建并跑通这套完整的 Sim-to-Real 强化学习链路：

1. **填补三代菠萝狗 RL 操控与端侧部署空白**：构建可直接接入 IsaacLab 的训练/评测环境，并产出可直接在原车 ESP32 主控上离线实时运行的轻量级策略固件（同时兼容与原传统步态共存接管）。
2. **探索极限低成本开环微四足的 Sim-to-Real 边界**：在没有关节编码器、没有力矩反馈、仅有航模舵机与单片机算力的条件下，实现sim2real。

---

## 3. 实机演示

| 实机前向运动 | 实机后向运动 |
| :---: | :---: |
| ![实机前向运动](assets/demos/forward.gif) | ![实机后向运动](assets/demos/backward.gif) |

> TODO：更正常的步态、左右转向

---

## 4. 致谢

本项目的实现离不开以下优秀开源项目与社区的贡献，在此致以诚挚感谢：

- **[py-apple-quadruped-robot](https://github.com/ToanTech/py-apple-quadruped-robot)**（B 站 UP 主「灯哥开源」三代菠萝狗）：提供了开源四足机器人本体结构、硬件方案以及传统逆解步态控制基座（`PA-Dynamics`），本项目在此基础上完成强化学习迁移的Sim2Real。
- **[NVIDIA IsaacLab](https://github.com/isaac-sim/IsaacLab)**：提供了高并发 GPU 物理仿真引擎、管理器化任务配置框架与粗糙地形课程支持。
- **[RSL-RL](https://github.com/leggedrobotics/rsl_rl)**：提供了高效的非对称 PPO 强化学习训练算法实现。
- **[MicroPython](https://github.com/micropython/micropython)**：提供了 ESP32 端侧基础固件环境及原生 C 模块扩展支持。
