# 🎥 Cinemachine 相机类型作用

---
![Cinemachine](https://github.com/user-attachments/assets/47d64b30-b5f0-4d8a-9e28-68d6f0e23ae4)
## 🎯 Targeted Cameras（目标跟随类）

用于摄像机自动追踪或对准目标，适用于大多数游戏类型。

| 类型 | 说明 | 应用场景 |
|------|------|----------|
| ✅ 2D Camera | 为 2D 游戏设计的相机，支持横版/竖版视角跟随 | 横版闯关、塔防 |
| ✅ Follow Camera | 简单的第三人称跟随相机 | 动作游戏、MMO |
| ✅ FreeLook Camera | 带轨道的自由旋转相机（鼠标/摇杆控制） | 类似《原神》《崩坏》 |
| ✅ Target Group Camera | 跟随多个目标的中心点，可动态居中 | 多角色或 Boss 战斗场景 |
| ✅ Third Person Aim Camera | 第三人称瞄准视角，支持锁定目标 | 射击游戏、TPS（如《堡垒之夜》） |

---

## 🎬 Cinemachine Camera

> 创建一个最基础的虚拟相机，可手动配置 Lens、Follow、LookAt 等参数。
- **最灵活、最通用**；
- 适合完全自定义控制逻辑的场景。

---

## 🧠 ClearShot Camera

> 自动在多个虚拟相机中切换，选择视野最清晰（无遮挡）的一台。
- 可设置多个候选相机；
- Unity 会自动根据障碍物遮挡情况切换视角；
- 类似《战神4》那种智能转镜。

---

## 🎢 Dolly Camera with Spline

> 沿着一条曲线轨道（Dolly Track）移动的相机，可精确控制位置和速度。
- 拍摄式、演出式镜头；
- 用于轨道动画、Boss入场。

---

## 🚋 Dolly Cart with Spline

> 基于轨道的可移动“载具”，可挂载物体或摄像机。
- 常用于 **沿路径移动载体**；
- 轨道动画、车站轨道等。

---

## 🎚️ Mixing Camera

> 多个虚拟相机权重混合输出的最终相机。
- 可插值两个相机之间的状态；
- 用于从 A 切到 B 相机的平滑过渡；
- 如 RTS/战斗模式切换视角。

---

## 🎞️ Sequencer Camera

> 为 Timeline 专用的相机，方便动画演出控制。
- 配合 Unity Timeline 使用；
- 支持 Cutscene、镜头帧控制。

---

## 🎭 State-Driven Camera

> 根据 Animator 的状态机自动切换相机视角。
- 如：角色跑步状态 = 跑步相机；
- 脚本零干预，配合角色动画状态切镜。

---



