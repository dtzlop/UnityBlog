# Unity Playable API 实战应用  
  
Playable API 是 Unity 提供的一套底层可编程动画系统，允许你以代码方式动态构建动画图（PlayableGraph），比 Animator 更灵活、更轻量，特别适合大型 MMO 游戏这种对性能和控制精度要求极高的场景。  
  
---  
  
## 一、Playable对比Animator优势
  
### ▶ Animator（AnimatorController）常见问题：  
- ❌ **状态机臃肿**：AnimatorController 图随角色状态增多变得难以维护  
- ❌ **资源绑死**：Clip 绑定在控制器上，运行时替换需借助 AnimatorOverrideController，不够灵活  
- ❌ **性能开销大**：每个 Animator 都是一个运行时状态机，会增加 CPU / GC 压力  
- ❌ **事件系统局限**：播放完通知、进度控制等不够自由  
- ❌ **同步困难**：状态名 + 进度同步很麻烦，修改难以精确控制  
  
### ✅ Playable API 优势：  
- ✅ **完全代码控制**：运行时自由拼装 Clip、Layer、权重、遮罩  
- ✅ **轻量级结构**：没有多余状态逻辑，支持数百个对象同时播放动画  
- ✅ **动态注入 Clip**：怪物、NPC 动画不需预制控制器，节省资源  
- ✅ **方便与 FSM / 技能系统融合**：可以精确控制“攻击第几帧释放技能”  
- ✅ **完全支持 RootMotion / 动画事件 / 局部控制**  
- ✅ **配合 Timeline 可做演出动画系统**（技能、大招演出）  
  
---  
  
## 二、Playable API 核心结构（PlayableGraph）  
  
```plaintext  
PlayableGraph  
└── AnimationPlayableOutput（输出口）  
  └── AnimationClipPlayable（单个动画）  
  └── AnimationMixerPlayable（多个混合）  
  └── AnimationLayerMixerPlayable（图层混合 + 遮罩）  
```  
  
你只需要构建 Graph、添加节点、连接权重，然后输出到 Animator 上即可。  
  
---  
  
## 三、实战案例（MMO 常用场景）  
  
---  
  
### ✅ 案例1：播放单个动作（怪物 Idle）  
  
```csharp  
PlayableGraph graph = PlayableGraph.Create("IdleGraph");  
AnimationPlayableOutput output = AnimationPlayableOutput.Create(graph, "Output", animator);  
  
var clipPlayable = AnimationClipPlayable.Create(graph, idleClip);  
output.SetSourcePlayable(clipPlayable);  
  
graph.Play();  
```  
  
> 适用于：怪物、NPC、玩家静态状态  
  
---  
  
### ✅ 案例2：两个动画混合（跑步 + 攻击）  
  
```csharp  
PlayableGraph graph = PlayableGraph.Create("BlendGraph");  
  
var mixer = AnimationMixerPlayable.Create(graph, 2);  
var runPlayable = AnimationClipPlayable.Create(graph, runClip);  
var atkPlayable = AnimationClipPlayable.Create(graph, atkClip);  
  
graph.Connect(runPlayable, 0, mixer, 0);  
graph.Connect(atkPlayable, 0, mixer, 1);  
  
mixer.SetInputWeight(0, 0.7f); // 跑步占比  
mixer.SetInputWeight(1, 0.3f); // 攻击占比  
  
var output = AnimationPlayableOutput.Create(graph, "Output", animator);  
output.SetSourcePlayable(mixer);  
graph.Play();  
```  
  
> 适用于：叠加动作、受击、释放技能动作打断跑动等场景  
  
---  
  
### ✅ 案例3：上半身攻击，下半身跑步（Layer + Mask）  
  
```csharp  
PlayableGraph graph = PlayableGraph.Create("LayerGraph");  
  
var layerMixer = AnimationLayerMixerPlayable.Create(graph, 2);  
var runPlayable = AnimationClipPlayable.Create(graph, runClip);  
var atkPlayable = AnimationClipPlayable.Create(graph, atkClip);  
  
graph.Connect(runPlayable, 0, layerMixer, 0);  
graph.Connect(atkPlayable, 0, layerMixer, 1);  
  
layerMixer.SetInputWeight(0, 1f);  
layerMixer.SetInputWeight(1, 1f);  
  
var mask = upperBodyAvatarMask; // 上半身遮罩  
layerMixer.SetLayerMaskFromAvatarMask(1, mask);  
  
var output = AnimationPlayableOutput.Create(graph, "Output", animator);  
output.SetSourcePlayable(layerMixer);  
graph.Play();  
```  
  
> 适用于：上半身攻击、挥手、表情，下半身维持移动等局部动画组合  
  
---  
  
## 四、项目中的典型用法  
  
| 应用场景             | 使用方式                             |  
|----------------------|--------------------------------------|  
| 玩家基础动作         | FSM 状态控制切换不同 ClipPlayable    |  
| 技能系统动画         | 动态创建 Graph，按技能配置混合演出   |  
| 剧情系统动画         | Timeline + Playable 控制镜头与动作    |  
| 怪物动画             | 纯代码构建 Graph，避免 AnimatorController 状态机开销（仍需 Animator 组件作为输出） |  
| 表情 / 动作扩展      | 使用 LayerMixer + AvatarMask 控制局部 |  
  
---  
 
  
## 五、Animator vs Playable API 对比总结  
  
| 对比项           | Animator（状态机）              | Playable（代码驱动）             |  
|------------------|----------------------------------|----------------------------------|  
| 控制方式         | 可视化状态机                    | 全代码构建 PlayableGraph        |  
| 可扩展性         | 差，逻辑写死                    | 强，支持动态拼接 / 替换         |  
| 性能表现         | 高开销（每个 Animator 独立运行）| 轻量（共享结构，低 GC）         |  
| 动画混合         | BlendTree 受限                  | 支持任意 Clip 混合              |  
| RootMotion 控制  | 统一设置                        | 单独设置每个 Clip               |  
| 事件系统         | 动画事件有限                    | 可自定义帧控制逻辑              |  
| 运行时注入       | 需借助 AnimatorOverrideController 替换 Clip | 支持任意 Clip、动态权重切换     |  
| 同步支持         | 状态名称映射不清晰              | 精确同步播放位置和 Clip 信息    |  
| 推荐使用场景     | 小项目 / 主角动作不复杂         | MMO / 多角色 / 技能系统        |  
  
---  
