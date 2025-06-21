# ✨ Unity 粒子系统（Particle System）深入讲解

> Unity 粒子系统是一套基于模块的视觉效果系统，常用于模拟火焰、烟雾、爆炸、雨雪、光环、尾迹等特效。

---

## 🧩 一、粒子系统的基本结构

Unity 粒子系统通过 `ParticleSystem` 组件工作，核心为 **一个发射器（Emitter）+ 多个模块（Modules）** 控制其生命周期、运动、外观。

```text
GameObject ➝ ParticleSystem（粒子发射器）
```

---

## ⚙️ 二、核心模块介绍

### 🔸 1. **Main（主模块）**

控制粒子整体行为的基础参数：

| 参数                | 说明                        |
|---------------------|-----------------------------|
| Duration            | 一次循环的时间               |
| Looping             | 是否循环                     |
| Start Lifetime      | 粒子生存时间                 |
| Start Speed         | 初速度                       |
| Start Size          | 初始尺寸                     |
| Start Color         | 初始颜色                     |
| Simulation Space    | 世界空间 / 本地空间          |
| Gravity Modifier    | 重力系数                     |

---

### 🔸 2. **Emission（发射模块）**

控制粒子的生成速率：

- Rate over Time：每秒发射粒子数
- Rate over Distance：移动时按距离发射
- Bursts：爆发性粒子（一次性大量发射）

```csharp
var emission = ps.emission;
emission.rateOverTime = 20;
```

---

### 🔸 3. **Shape（形状模块）**

决定粒子的发射形状：

| 类型        | 示例                        |
|-------------|-----------------------------|
| Cone        | 喷泉、火焰                   |
| Sphere      | 爆炸                        |
| Box         | 雾气、区域烟尘              |
| Mesh        | 任意模型表面发射            |

---

### 🔸 4. **Velocity over Lifetime（生命周期速度）**

在粒子生命周期内逐渐改变速度（加速度或风力模拟）：

```text
X轴渐变为正数 → 向右推
```

---

### 🔸 5. **Color over Lifetime（生命周期颜色）**

控制粒子在生命周期中颜色的渐变，如从白 ➝ 红 ➝ 黑。

- 支持渐变曲线（Gradient）
- 可模拟火焰、血雾变黑、渐隐等效果

---

### 🔸 6. **Size over Lifetime**

用于控制粒子随着时间变大或缩小，例如爆炸烟雾扩散：

```text
Size 曲线从 0.1 ➝ 1.2 ➝ 0
```

---

### 🔸 7. **Rotation over Lifetime / Force over Lifetime**

- 旋转可制作旋涡状特效
- 力模块可模拟风、吸引力

---

### 🔸 8. **Texture Sheet Animation（帧动画模块）**

用于实现**粒子的序列帧动画**：

| 参数           | 说明                   |
|----------------|------------------------|
| Tiles          | 每行每列几帧           |
| Animation Type | Whole Sheet / Single Row |
| Frame over Time| 控制动画播放方式       |

---

### 🔸 9. **Renderer（渲染模块）**

控制粒子外观的材质、排序：

- Material：粒子使用的材质
- Render Mode：
  - Billboard：始终面向摄像机
  - Mesh：三维模型粒子
  - Stretch Billboard：拉伸型尾迹

---

## 🧪 三、进阶功能

### 🔹 子粒子系统（Sub Emitters）

一个粒子死亡时，触发另一个粒子发射，如：

```text
导弹爆炸 ➝ 火花爆炸 ➝ 烟雾残留
```

可设置在以下事件触发：

- Birth（出生）
- Collision（碰撞）
- Death（死亡）

---

### 🔹 粒子碰撞（Collision Module）

粒子与场景碰撞并反弹或死亡：

| 参数         | 说明                |
|--------------|---------------------|
| Dampen       | 碰撞减速系数        |
| Bounce       | 弹力                |
| Lifetime Loss| 减少存活时间        |

---

### 🔹 粒子触发（Trigger Module）

粒子进入 Trigger 区域时调用回调：

```csharp
void OnParticleTrigger() {
    // 可以通过 ParticleSystem.GetTriggerParticles 获取触发粒子
}
```

---

## 🎮 四、常见粒子用途示例

| 特效类型     | 模块搭配建议                                           |
|--------------|--------------------------------------------------------|
| 火焰         | Cone + Color Over Lifetime（橙 ➝ 红 ➝ 黑）            |
| 爆炸         | Burst + Sub Emitters（火光 ➝ 烟雾）                   |
| 雨/雪        | Rate over Time + Collision + Force                    |
| 魔法轨迹     | Stretch Billboard + Trail                             |
| 蒸汽气流     | Size Over Lifetime + Gravity Modifier（向上）         |

---

## 🧰 五、性能优化建议

| 建议                              | 原因                        |
|-----------------------------------|-----------------------------|
| 使用 GPU Instancing 支持的材质    | 降低 drawcall               |
| 避免过多 SubEmitters 串联        | 会指数级增长粒子            |
| 减少过多颜色渐变/旋转动画        | CPU -> GPU 数据更新频繁      |
| 控制粒子最大数量 / Lifetime       | 避免内存爆炸与帧率下降       |

---

## ✅ 总结

| 模块/功能         | 作用                                    |
|--------------------|-----------------------------------------|
| Main               | 粒子基本属性                            |
| Emission           | 控制粒子产生速率与爆发                   |
| Shape              | 决定粒子发射区域                        |
| Color / Size Over Lifetime | 随时间变化特效                    |
| Sub Emitters       | 粒子链式爆炸                            |
| Renderer           | 决定粒子材质和表现形式                  |

---

> 🎯 Unity 粒子系统是实时视觉效果的重要工具，掌握模块组合与性能控制，是高质量特效设计的关键。
