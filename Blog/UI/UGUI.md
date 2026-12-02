# UGUI 核心知识点与性能优化

---
## 目录

1. [UGUI 渲染机制](#1-ugui-渲染机制)  
2. [Canvas 使用与优化](#2-canvas-使用与优化)  
3. [CanvasGroup 控制](#3-canvasgroup-控制)  
4. [DrawCall 管理与合批](#4-drawcall-管理与合批)  
5. [动态内容优化（ScrollView）](#5-动态内容优化scrollview)  
6. [图集管理与 Sprite Packing](#6-图集管理与-sprite-packing)  
7. [避免频繁布局计算](#7-避免频繁布局计算)  
8. [Raycast Target 性能影响](#8-raycast-target-性能影响)  
9. [UI 动画优化（DOTween vs Animator）](#9-ui-动画优化dotween-vs-animator)  
10. [UGUI 内存优化](#10-ugui-内存优化)  
11. [资源卸载与引用清理](#11-资源卸载与引用清理)  
12. [事件系统与点击性能](#12-事件系统与点击性能)  
13. [避免 Update 中操作 UI](#13-避免-update-中操作-ui)  
14. [屏幕适配与 CanvasScaler 设置](#14-屏幕适配与-canvasscaler-设置)  
15. [UI 分模块加载](#15-ui-分模块加载)  
16. [UI 使用对象池](#16-ui-使用对象池)  
17. [静态 UI 独立 Canvas（动静分离）](#17-静态-ui-独立-canvas动静分离)  
18. [渲染层级与 SortingOrder 管理](#18-渲染层级与-sortingorder-管理)  
19. [UGUI 性能调试工具](#19-ugui-性能调试工具)  
20. [总结](#20-总结)  

---
## 1. UGUI 渲染机制

- Unity UI 元素最终通过 `CanvasRenderer` 绘制，走的是独立渲染流程（非 MeshRenderer）。
- 同一个 Canvas 下的 UI 元素才会尝试合批，不同 Canvas 会分开处理。
- 每次 UI 改动（比如文本更新、位置移动）会触发 Canvas 的 **Rebuild**，导致额外 CPU 开销。

---
## 2. Canvas 使用与优化

- Canvas 是性能瓶颈之一，应避免多个频繁刷新的 UI 放在同一个 Canvas。
- 推荐结构：**根Canvas + 多个子Canvas（动态区域）**，提升局部刷新效率。
- `Canvas.additionalShaderChannels` 非必要保持 Nothing，每多开一个通道（TexCoord1/Normal/Tangent 等）都会增大顶点数据量。

---
## 3. CanvasGroup 控制

- `CanvasGroup.alpha = 0` 隐藏 UI 不会触发 OnDisable/OnEnable 和重新激活时的重建，适合频繁显隐切换；但元素仍留在 Canvas 中参与合批/重建计算，并且仍会拦截射线（需同时关 `blocksRaycasts`），长期隐藏应禁用 Canvas 组件或 `SetActive(false)`。
- 可组合使用 `interactable`, `blocksRaycasts` 控制交互与点击。

---
## 4. DrawCall 管理与合批

- 相同材质、相同图集、相邻层级才能合批，动态图片、特效等会打断合批。
- 使用 Unity 的 SpriteAtlas 管理图集，保证 UI 控件共用图集。
- 避免动态修改 Image.color / material，会导致 Canvas 重建或材质实例化。

---
## 5. 动态内容优化（ScrollView）

- 使用 `LoopScrollRect` 替代原生 ScrollView，可实现复用 item。
- 自定义实现 ItemPool，避免每次打开 UI 都重新创建大量 UI 物体。
- 避免在 ScrollView 中嵌套 LayoutGroup + ContentSizeFitter。

---
## 6. 图集管理与 Sprite Packing

- 启用 SpriteAtlas v2，分包加载可按需分组图集。
- 图集过大易导致纹理上传卡顿，建议拆分为多个逻辑图集（按钮图集、背景图集等）。

---
## 7. 避免频繁布局计算

- LayoutGroup 和 ContentSizeFitter 会导致频繁 Layout rebuild。
- 动态修改时可以手动 `LayoutRebuilder.ForceRebuildLayoutImmediate()`，再禁用组件。
- 对于静态布局 UI，构建后立即禁用 LayoutGroup 可提升性能。

---
## 8. Raycast Target 性能影响

- 默认所有 UI 控件（Image、Text）都开启 RaycastTarget，影响点击检测性能。
- 非交互元素（背景图、装饰图）务必关闭 RaycastTarget，提高点击效率。

---
## 9. UI 动画优化（DOTween vs Animator）

- Animator 控制 UI 时会频繁触发 Canvas rebuild。
- 推荐使用 DOTween 控制 UI 动效，减少重建代价，且代码控制更灵活。
- 若使用 Animator，关闭 Animator CullingMode 为 Cull Completely。

---
## 10. UGUI 内存优化

- Text 组件默认会生成字体缓存纹理（Font Texture），过多字体切换容易内存膨胀。
- 使用 TextMeshPro 可减少字体纹理频繁变化，并提供更好的排版控制。

---
## 11. 资源卸载与引用清理

- 使用 Resources.UnloadUnusedAssets() 释放未使用 UI 图集。
- 场景切换或 UI 关闭后清理引用，防止 UI 残留造成内存泄漏。

---
## 12. 事件系统与点击性能

- EventSystem 每帧检查所有 RaycastTarget，按钮过多会有性能瓶颈。
- `GraphicRaycaster.blockingObjects` 无需求时保持 None（开启会额外做物理射线检测），不需要交互的 Canvas 直接移除 GraphicRaycaster。

---
## 13. 避免 Update 中操作 UI

- UI 操作尽量移到事件回调中，避免 `Update()` 中持续设置 text、sprite 等属性。
- 频繁的 UI 操作建议使用“脏标记”方式批量处理。

---
## 14. 屏幕适配与 CanvasScaler 设置

- 推荐设置：
  - UI Scale Mode：`Scale With Screen Size`
  - Reference Resolution：设计分辨率，如 1920x1080
  - Match：`0.5` 兼顾宽高适配
- 不建议动态修改 CanvasScaler，会导致 UI 抖动或分辨率重算。

---
## 15. UI 分模块加载

- 大型 UI 建议拆分为子面板、子 Canvas，按需加载显示。
- 每个模块 UI prefab 可按需异步加载，结合资源管理框架（如 Addressables、YooAssets）。

---
## 16. UI 使用对象池

- 避免频繁 `Instantiate` 和 `Destroy` UI prefab，使用 UI Pool 管理生命周期。
- 典型应用场景：弹窗、提示条、排行榜 item、聊天消息 item。

---
## 17. 静态 UI 独立 Canvas（动静分离）

- 对于无需交互、不会动态变动的 UI，可以合并到静态 Canvas，避免动态元素变化时触发整个 Canvas 重建（UGUI 不走 Static Batching）。

---
## 18. 渲染层级与 SortingOrder 管理

- Canvas 的 SortingLayer + OrderInLayer 控制 UI 渲染顺序。
- Sorting Order 数值差距大小本身不影响合批，但每个开启 Override Sorting 的子 Canvas 都单独合批，层级拆得过碎会增加 DrawCall。

---
## 19. UGUI 性能调试工具

- 使用 **UI Profiler Module** 查看 Canvas rebuild 频率、DrawCall、Batching 状态。
- 使用 `Canvas.willRenderCanvases += xxx`（静态事件）调试重建原因。
- Profile UI 性能卡顿时重点关注：
  - Layout Rebuild
  - Dirty Layout Rebuild
  - Overdraw（通过 Frame Debugger 查看）

---
## 20. 总结

| 优化目标         | 推荐做法                                   |
|------------------|--------------------------------------------|
| 减少重绘频率     | 拆分 Canvas、关闭 Animator、避免频繁改 UI |
| 合批优化         | 同图集、避免动态材质、控制层级顺序         |
| 资源管理         | 图集拆包、引用清理、使用对象池             |
| 性能检测         | Profiler + Frame Debugger + 自定义计时     |

