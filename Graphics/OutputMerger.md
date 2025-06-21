# 🧪 Unity 输出合并阶段（Output Merger）详解

> 输出合并（Output-Merger）是 GPU 渲染管线的最后一环，负责**处理遮挡关系、透明混合，并最终写入帧缓冲区（FrameBuffer）**。

---

## 🎯 主要职责

- 处理像素的**遮挡与透明关系**
- 决定一个像素是否**真正写入帧缓冲**
- 应用混合模式，实现半透明叠加、淡入淡出等效果

---

## 📥 输入数据

来自片元着色器阶段的输出：

```text
→ 颜色值（Color）
→ 深度值（Depth）
→ 模板值（Stencil）
```

---

## 📊 执行流程图

```text
片元数据 (Color, Depth)
      ↓
Alpha测试（可选）
      ↓
模板测试 Stencil Test（可选）
      ↓
深度测试 Depth Test
      ↓
颜色混合 Blending
      ↓
写入帧缓冲区（FrameBuffer）

---

## 🧱 Alpha 测试（AlphaTest）

用于丢弃透明度低的片元，常用于**草、树叶、破洞等透明贴图**。

```glsl
clip(alpha - 0.5); // alpha 小于 0.5 的片元被丢弃
```

✅ 注意：Alpha 测试在 **透明对象** 中早于混合执行。

---

## 🧪 模板测试（Stencil Test）

- 使用一个 **Stencil Buffer** 存储每个像素的掩码值；
- 可用于遮罩、剪裁、对象轮廓描边等高级特效。

```csharp
Stencil {
  Ref 1
  Comp equal
  Pass replace
}
```

---

## ⛓️ 深度测试（Depth Test）

判断当前像素是否被挡住，避免多次绘制：

```glsl
ZTest Less // 当前片元深度 < 缓冲区才绘制
```

| 模式     | 说明                    |
|----------|-------------------------|
| Less     | 默认，越近越显示        |
| Greater  | 用于反转深度缓冲        |
| Always   | 全部通过                |

---

## 🧪 混合（Blending）

> 处理**半透明颜色叠加**，用于玻璃、水面、UI等。

```glsl
Blend SrcAlpha OneMinusSrcAlpha
```

### 公式：
```math
FinalColor = SrcColor * SrcFactor + DstColor * DstFactor
```

| 关键词               | 含义                    |
|----------------------|-------------------------|
| SrcAlpha             | 当前片元的透明度        |
| OneMinusSrcAlpha     | 背景的保留权重          |

---

## 🖼️ 帧缓冲区 FrameBuffer

最终将数据写入如下缓冲：

| 缓冲类型   | 描述                            |
|------------|---------------------------------|
| Color      | 最终显示的像素颜色              |
| Depth      | 记录每像素深度值（遮挡处理）    |
| Stencil    | 每像素模板值（遮罩处理）        |

---

## ✅ 小结

| 阶段       | 作用                             |
|------------|----------------------------------|
| Alpha 测试 | 丢弃透明片元，避免混合运算浪费   |
| Stencil 测试 | 控制像素绘制区域                  |
| Depth 测试 | 实现遮挡剔除，正确前后顺序        |
| 混合       | 控制像素颜色如何与背景叠加       |

---



![H](https://github.com/user-attachments/assets/0d38f3c9-4a50-4bb7-be89-b4b7dea2dee6)

