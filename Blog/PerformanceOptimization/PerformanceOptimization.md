# 🚀 Unity 性能优化分模块深入讲解

> 本文从五大关键方向深入讲解 Unity 项目的性能优化策略，包括渲染、CPU、内存、GPU、加载与场景管理。适用于中大型项目或移动端性能瓶颈排查与优化。

---

## 🎨 一、渲染优化（Rendering Optimization）

### ✅ 1.1 Draw Call 减少（合批）

- 静态合批（Static Batching）：
  - 适用于不移动的物体，勾选 Static 标签 + 使用相同材质
- 动态合批（Dynamic Batching）：
  - 小物体（顶点数 < 900）+ 相同材质

### ✅ 1.2 GPU Instancing

- 适用于大量相同材质的动态对象（如草、单位、子弹）

### ✅ 1.3 UI 渲染优化

- 使用 `Canvas 动静分离`
- 禁用不活跃 UI 的 `GraphicRaycaster`
- 减少 Canvas 内部的重排（Layout Group）

### ✅ 1.4 渲染剔除与裁剪

- 视锥剔除：Unity 自动处理
- 遮挡剔除：使用 GPU Occlusion 或自定义遮挡策略
- 相机裁剪距离：调整 Near/Far Clipping Plane，提升深度精度

---

## 🔧 二、CPU 优化（逻辑执行）

 

### ✅ 2.1 脚本 GC 优化

- 避免频繁 `new` 或创建临时字符串
- 使用 `ObjectPool` 管理 GameObject/组件
- 避免在 `Update()` 中频繁使用 LINQ、`string.Format`

### ✅ 2.2 动画系统开销

- Animator Controller 状态复杂度影响性能
- 尽量使用 `Play()` 控制而不是复杂状态机跳转
- 对不可见对象关闭 Animator 或切换 `CullingMode`

### ✅ 2.3 物理系统优化

- 降低 `Fixed Timestep`（例如从 0.02 ➝ 0.04）
- 禁用不必要的碰撞体（Trigger）/ `Rigidbody.isKinematic`
- 分组层级禁用不必要的交互（Layer Collision Matrix）

---

## 💾 三、内存优化（Memory Management）

### ✅ 3.1 堆内存分配

- 使用对象池（ObjectPool）避免频繁生成/销毁对象
- 避免循环中产生临时对象（如 `new Vector3()`）
- 使用 Struct 替代 Class（如需频繁传值）

### ✅ 3.2 UI 内存管理

- ScrollView 使用无限循环列表
- 使用图集
- 使用 TMP FontAsset 代替原生字体（TTF），避免运行时生成字形缓存，减少内存占用。
---

## 💡 四、GPU 优化（图形管线）

### ✅ 4.1 Shader 性能优化

- 减少 Shader 中的 if/branch 分支
- 使用 `multi_compile` 或 `shader_feature` 管理变体
- 合理使用贴图压缩（移动端：ETC2、ASTC）

### ✅ 4.2 渲染顺序优化

- 避免 Overdraw（透明对象堆叠），合并为单个图层
- 先绘制近景，后绘制远景，提升深度缓存效率
- 使用 `ZTest`、`ZWrite` 控制顺序（半透明注意关闭）

### ✅ 4.3 特效粒子系统优化

- 粒子数量控制（如总数 < 300）
- 使用 Mesh 粒子 + GPU Instancing
- 启用 `Stop Action = Disable`，防止播放完依然 Update

---

## 📦 五、加载与场景管理优化

### ✅ 5.1 异步加载（Async）

- 异步加载 UI/资源/模型
- 加载界面预加载关键资源

### ✅ 5.2 多场景协作（Sub Scene）

- 使用 Additive Scene 分离 UI、逻辑、主场景
- 场景异步加载后使用 `SceneManager.SetActiveScene()`

### ✅ 5.3 AssetBundle 策略

- 按模块打包资源（UI / 地图 / 音效 / 特效）
- 使用 LRU 策略释放缓存（`Addressables.Release()`）
- 资源引用计数+动态卸载管理

### ✅ 5.4 预热（Warmup）策略

- Shader Warmup：加载主角/场景前预编译常用 Shader
- 粒子系统：设置 Prewarm 避免初始 Delay
- 动画：提前播放隐藏节点动画一次，避免首次卡顿

---

## ✅ 总结表

| 类别             | 关键优化点                                           |
|------------------|------------------------------------------------------|
| 渲染优化         | 合批、剔除、透明层控制、Shader 简化                  |
| CPU优化          | 降低 Update 开销、GC 控制、物理简化、事件驱动       |
| 内存优化         | 对象池、资源复用、图集压缩、避免重复加载             |
| GPU优化          | Shader 分支控制、粒子压缩、透明排序、Instancing      |
| 加载与场景管理   | 异步加载、Addressables 分层、预热处理、资源回收策略  |
---
## 🧪 常用性能分析工具

| 工具名称           | 说明                                     |
|--------------------|------------------------------------------|
| Unity Profiler     | 综合性能分析（CPU/GPU/Memory）           |
| Frame Debugger     | 渲染流程逐帧分析                          |
| Memory Profiler    | 查看 Mono/Native Heap 和资源内存占用      |
| RenderDoc          | GPU 指令与 Shader 分析（图形高级调试）    |
| Deep Profiling     | 精确函数级调用开销，调试逻辑热点          |




