# Unity UI 粒子特效方案：Mesh Bake 原理详解

## 📌 1. 背景

Unity 原生的 ParticleSystem 无法直接在 UI（Canvas）中显示，因为：
- 它依赖 Renderer，不走 UI 渲染流程；
- 无法被 CanvasGroup 控制；
- 不受 UI 排序影响。

为解决这个问题，**Mesh Bake** 技术诞生 —— 将粒子转换成可被 UI 渲染的 `Mesh` 数据。

---

## 🔧 2. 原理解析

**Mesh Bake 的核心流程**：

1. **采样粒子数据**
   - ParticleSystem 每帧模拟粒子（位置、颜色、大小、旋转等）。

2. **Bake 成 Mesh**
   - 调用 `ParticleSystemRenderer.BakeMesh()` 把当前粒子烘焙成网格（拖尾再用 `BakeTrailsMesh`）。

3. **提交给 Canvas**
   - 转换到 Canvas 空间后，用 `CanvasRenderer.SetMesh()` 交给 UI 渲染。这和自己往 `VertexHelper` 里逐个填 Quad 是两条不同路线，不要混成一步。

> ✅ 使粒子系统变成 Canvas 可渲染对象，支持 UI 排序、遮挡、图集打包等。

---

## 🚀 3. 特性优劣

| 特性         | 表现                                               |
|--------------|----------------------------------------------------|
| ✅ 排序支持   | 粒子跟随 UI 排序层级（如 SortingOrder）            |
| ✅ 遮挡支持   | 可被 UI 遮挡，如被 Mask 遮盖                       |
| ✅ 图集优化   | 材质可合入图集，降低 DrawCall                      |
| ❌ 兼容受限   | 模拟仍由 ParticleSystem 完成，Trail 需额外 BakeTrailsMesh；碰撞等依赖世界空间的模块在 UI 坐标下易异常 |
| ❌ GC 开销    | 每帧 Bake 粒子 → Mesh 可能引发 GC（需优化）        |

---

## 🧠 4. 对比其他方案

| 方案类型              | 优点                              | 缺点                                |
|-----------------------|-----------------------------------|-------------------------------------|
| ✅ Mesh Bake (UI方式) | 支持排序、遮挡，性能中等            | 有 GC、逻辑复杂                     |
| ❌ 原生粒子           | 特效丰富，性能好                   | 无法直接用于 UI                    |
| ⚠️ RenderTexture      | 效果完美、真实粒子                 | 模糊、成本高、占用相机              |
| ⚠️ Shader模拟动画      | 性能极优，超低开销                  | 灵活性差，只能模拟固定风格特效      |

---

https://github.com/mob-sakai/ParticleEffectForUGUI
---
![P](https://github.com/user-attachments/assets/eb7b6bb8-2471-4fc1-b490-6aec31661da6)
