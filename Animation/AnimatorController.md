# 🎮 Unity Animator 模块化深入讲解


---


### 常用属性：

| 属性/方法             | 说明                                       |
|------------------------|--------------------------------------------|
| `runtimeAnimatorController` | 绑定的控制器资源                       |
| `applyRootMotion`      | 是否启用 Root Motion                       |
| `avatar`               | 骨骼信息（仅对 Humanoid 模型有效）        |
| `speed`                | 全局播放速度                               |
| `Get/SetXXX()`         | 设置参数（触发状态切换）                  |

---




## 🔄 1. 动画状态（State）

每个状态对应一个 `AnimationClip` 动画片段。

### ✅ 状态属性：

- **Motion**：对应的动画片段
- **Speed**：该动画播放倍率
- **Loop Time**：是否循环播放
- **Transitions**：可从该状态跳转的其他状态

---

## 🔁 2. 状态过渡（Transition）

用于从一个状态过渡到另一个，带有插值过程。

### 🔧 设置项：

| 属性             | 说明                                         |
|------------------|----------------------------------------------|
| `Has Exit Time`  | 是否等待当前动画播放完再过渡                  |
| `Exit Time`      | 动画播放到多少时间点触发过渡（0~1）          |
| `Transition Duration` | 跨状态过渡时间（越短越干脆）           |
| `Conditions`     | 条件驱动（参数判断）                         |

---

## 🎚️ 3. 参数 Parameters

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

## 🌀 4. Blend Tree（混合树）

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

## 🧱 5. 层（Layers）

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

