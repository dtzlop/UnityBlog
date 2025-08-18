# Unity 商业项目性能优化

## 1) UGUI / DC
**原理**  
- Canvas 是重建单位：子节点一改，就会重建该 Canvas 的批次/几何。  
- 合批要同材质：同贴图+同 Shader 参数；不同材质/Mask/3D插入会打断合批。  

**脏标记要点**  
- 三种脏：Layout 脏（尺寸/锚点/布局）、Vertices 脏（几何/文字）、Material 脏（材质/贴图）。  
- 精确打标：能 SetVerticesDirty() 就别 SetMaterialDirty()；绝不 SetAllDirty()。  
- 脏的传播：LayoutGroup/ContentSizeFitter 会把布局脏往父级冒泡，一变动就整块重排。  

**优化策略**  
- 拆 Canvas（动静分离）：高频变动放子 Canvas；静态背景单独 Canvas → 脏在小范围。  
- 图集化：SpriteAtlas；TMP 用统一材质 preset（描边/阴影一致），保证可合批。  
- 少布局组件：滚动区不用 ContentSizeFitter，列表对象池+固定尺寸；必要时只 MarkLayoutForRebuild(最小子树)。  
- 少 Mask：优先 RectMask2D；多层遮罩用 Shader 裁剪。  
- 控 Overdraw：减少半透明叠层。  
- 控脏频率：批量改完再赋值；透明度改 CanvasGroup；文本多次变动用 TMP.SetText() 一次性更新。  

**验证指标**  
- 菜单页 DC ≤ 20–60；主界面 DC ≤ 50–120。  
- 改一个数字只重建其子 Canvas；Frame Debugger 里整页 DC 不应大跳。  

**面试金句**  
“UGUI 优化=图集 + 拆 Canvas + 少 Mask + 控 Overdraw；脏标记要小范围、低级别、低频率。”  

---

## 2) 内存优化
- 贴图：关 Read/Write；ASTC/ETC2 压缩；UI 图集。  
- Mesh：关 Read/Write；尽量 16bit Index；剔除无用通道。  
- 音频：长音频 Streaming；BGM/语音 Compressed In Memory；大体积关 Preload，按需加载/卸载。  
- RenderTexture/特效：池化管理，场景或战斗结束清池。  
- 切场景：解引用 → UnloadUnusedAssets()（必要时再 GC.Collect()）。  

**面试金句**  
“内存守门=关读写、压缩贴图、流式音频、池化大对象、切场景解引用。”  

---

## 3) GC 优化
- 少分配：Update 禁 new、string 拼接、Linq、foreach 装箱、闭包。  
- 协程：缓存 WaitForSeconds。  
- 对象池：列表/对象复用，回收前 Reset 状态。  
- 增量 GC：开启，分摊停顿。  
- 手动回收：仅在黑屏/加载页。  
- 配合 UI 脏标记：少打脏、少刷新，避免多次分配+重建。  

**验证**  
- 10 分钟内 GC 次数可控；停顿 P95 ≤ 5–8ms。  

**面试金句**  
“GC=少分配、对象池、增量 GC、回收在加载点；配合 UI 少打脏。”  

---

## 4) AB 包 / Addressables
- 引用计数：所有 handle 必须 Release/ReleaseInstance。  
- 循环依赖：会导致卸载无效；用工具在 CI 检查环。  
- 场景拆包：场景包与共享包分离；常驻包最小化。  
- 对象池持有资源=强引用，会阻止卸载；要么清池，要么轻量占位。  

**释放流程**  
```
var h = Addressables.LoadAssetAsync<T>(key);
await h.Task;
Addressables.Release(h);
Resources.UnloadUnusedAssets();
```  

**验证**  
- Memory Profiler 快照 Diff：Texture2D/Mesh/AudioClip 数量下降。  
- dumpsys meminfo：PSS 峰值回落。  

**面试金句**  
“AB=解引用彻底、依赖无环、常驻最小；释放后配 UnloadUnusedAssets()。”  

---

## 万能实战案例
**问题**：安卓中端机 15 分钟掉帧、OOM。  
**发现**：Profiler 见 GC 频繁；Memory Profiler 里贴图和 RT 上涨；Frame Debugger：大 Canvas 每次数字跳动全重建。  
**定位**：UI 图集 Read/Write 开；技能 RT new 未复用；列表用 ContentSizeFitter 导致脏扩散；AB 界面关闭未 ReleaseInstance。  
**改造**：关 Read/Write 改 ASTC；建 RT 池；拆子 Canvas+去掉 ContentSizeFitter；AB 统一封装 Release；增量 GC；TMP.SetText()。  
**结果**：PSS 峰值 -28%；贴图内存 -35%；GC 间隔从 7s→40s，停顿 12ms→4ms；DC 波动减半。  

---

## 四句总纲
1. UGUI/DC：图集 + 拆 Canvas + 少 Mask + 控 Overdraw；脏标记=小范围、低级别、低频率。  
2. 内存：关读写、压缩贴图、音频流式、RT/特效池化；切场景解引用。  
3. GC：少分配、对象池、增量 GC；回收在加载点，配合少打脏。  
4. AB：解引用彻底、依赖无环、常驻最小；释放后用 UnloadUnusedAssets() 验证。  
