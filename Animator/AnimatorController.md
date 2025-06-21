# 🎮 Unity Animator 模块化深入讲解

> 本文聚焦于 Unity 中 Animator 系统的各个模块组成，包含每个模块的职责、原理与使用建议，不涉及 Timeline 或 Playable 等外围系统。

---

## 🧩 1. Animator 组件本身

Animator 是角色动画的**驱动器**，绑定在 GameObject 上，连接到 AnimatorController。

```csharp
Animator animator = GetComponent<Animator>();
animator.SetTrigger("Jump");
```

### 常用属性：

| 属性/方法             | 说明                                       |
|------------------------|--------------------------------------------|
| `runtimeAnimatorController` | 绑定的控制器资源                       |
| `applyRootMotion`      | 是否启用 Root Motion                       |
| `avatar`               | 骨骼信息（仅对 Humanoid 模型有效）        |
| `speed`                | 全局播放速度                               |
| `Get/SetXXX()`         | 设置参数（触发状态切换）                  |

---

## 🧠 2. Animator Controller 控制器

控制器是 Animator 的**状态机资源文件（.controller）**，包含动画状态和过渡逻辑。

```text
Animator ➝ 绑定 Animator Controller ➝ 控制动画状态
```

---

## 🔄 3. 动画状态（State）

每个状态对应一个 `AnimationClip` 动画片段。

### ✅ 状态属性：

- **Motion**：对应的动画片段
- **Speed**：该动画播放倍率
- **Loop Time**：是否循环播放
- **Transitions**：可从该状态跳转的其他状态

---

## 🔁 4. 状态过渡（Transition）

用于从一个状态过渡到另一个，带有插值过程。

### 🔧 设置项：

| 属性             | 说明                                         |
|------------------|----------------------------------------------|
| `Has Exit Time`  | 是否等待当前动画播放完再过渡                  |
| `Exit Time`      | 动画播放到多少时间点触发过渡（0~1）          |
| `Transition Duration` | 跨状态过渡时间（越短越干脆）           |
| `Conditions`     | 条件驱动（参数判断）                         |

---

## 🎚️ 5. 参数 Parameters

驱动状态机的核心变量，可由脚本调用。

### 参数类型：

| 类型      | 用途                                |
|-----------|-------------------------------------|
| `Float`   | 通常用于速度、角度等连续值          |
| `Int`     | 多选项分支，如 Combo = 1、2、3      |
| `Bool`    | 状态布尔切换                        |
| `Trigger` | 单次触发（自动重置）                |

```csharp
animator.SetFloat("Speed", 2.5f);
animator.SetBool("IsJumping", true);
animator.SetTrigger("Die");
```

---

## 🌀 6. Blend Tree（混合树）

一个特殊的“状态”，用于在多个动画之间进行插值混合。

### 场景举例：

- `Speed` 控制 Idle ➝ Walk ➝ Run 的过渡
- `SpeedX` / `SpeedY` 控制 2D 方向移动

```text
Blend Tree（Speed）
 ├── Idle（Speed = 0）
 ├── Walk（Speed = 1）
 └── Run（Speed = 5）
```

优点：避免频繁切换状态，过渡更自然。

---

## 🧱 7. 层（Layers）

Animator 可有多个动画层叠加执行。

### 使用场景：

- 下半身播放奔跑（基础层）
- 上半身播放攻击或挥手（上层）

```csharp
animator.SetLayerWeight(1, 1.0f);
```

### 属性：

- `AvatarMask`：决定层影响哪些骨骼
- `Weight`：层影响力（0~1）

---

## 🔐 8. 子状态机（Sub State Machine）

逻辑上的分组，如移动状态机、战斗状态机等。

优点：简化复杂控制器，模块化组织。

```text
Base Layer
 ├── Movement（走跳跑）
 ├── Combat（攻击、防御）
 └── Dead（死亡）
```

---

## 📦 9. Any State（任意状态）

可以从任意状态跳转的通用入口，比如：

- 死亡动画（从任何状态直接跳转）
- 被击打状态

⚠️ 建议加条件判断，避免被误触发。

---

## 🧰 10. Entry / Exit

- **Entry**：状态机入口
- **Exit**：标记当前状态结束，返回上层状态机（仅在子状态机中使用）

---

## 🧠 小技巧和建议

| 技巧                         | 建议                                           |
|------------------------------|------------------------------------------------|
| 避免状态爆炸                 | 使用 Blend Tree 和参数组合                    |
| 动作不能中断                 | 使用 `Has Exit Time` = true，防止闪断         |
| 死亡、受击等硬切换          | 使用 `AnyState ➝ Die` + `Transition Duration = 0` |
| 保持结构清晰                 | 善用子状态机拆分复杂行为                     |
| 同时播多个动画（比如挥手+行走）| 使用层 + Avatar Mask 组合                     |

---

## ✅ 总结

| 模块             | 核心作用                     |
|------------------|------------------------------|
| Animator         | 控制动画播放与状态管理       |
| Controller       | 状态机配置资源               |
| State            | 每个动画片段对应的状态       |
| Transition       | 控制状态间的跳转             |
| Parameter        | 控制动画变化的变量入口       |
| Blend Tree       | 平滑混合多个动画             |
| Layers           | 实现上/下半身分离播放         |
| Sub State Machine| 状态逻辑结构化               |
 
