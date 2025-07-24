# Unity AssetBundle 分包策略与性能优化指南

## 一、分包的实际意义

- 按需加载，节省运行时内存，避免一次性载入所有资源。  
- 降低首包体积，加快首次进入速度，优化用户体验。  
- 支持局部热更，修改一个功能模块无需全量更新。  
- 资源复用时只打包一次，减少冗余和磁盘占用。

---

## 二、常见分包策略

### 2.1 按模块分包（功能维度）

- 每个系统功能模块单独打包：UI、角色、音效、场景等。  

示例包名：
```plaintext
ui_login.ab
ui_shop.ab
scene_1.ab
character_warrior.ab
sfx_common.ab
```

- **优点**：结构清晰，易于维护，热更粒度小。  
- **缺点**：依赖交叉易发生，公共资源管理要求高。

---

### 2.2 按使用时机分包（生命周期）

- 按资源使用阶段划分包体，控制首次加载量。

生命周期划分：
```plaintext
startup
├── login_ui.ab
├── logo.ab

battle
├── fx.ab
├── monster_group_1.ab
```

- **适用场景**：优化首包体验，降低启动成本，支持延迟加载。

---

### 2.3 按公共资源独立打包（依赖抽离）

- 将多个模块共用资源抽成独立 Bundle：字体、图集、材质等。

示例包名：
```plaintext
common_font.ab
common_ui_sprites.ab
shared_materials.ab
```

- **优点**：资源去重，减少重复打包。  
- **缺点**：依赖异常时容易引发全局加载失败。

---

### 2.4 按变动频率分包（热更效率）

- 稳定资源与高频更新资源拆分管理，减少每次热更量。

包划分示例：
```plaintext
static_scene.ab     ← 不变
ui_dynamic.ab       ← 经常改动
```

- **优点**：更新更快，客户端缓存可控，避免大资源反复下载。

---

## 三、性能优化建议

### 3.1 减少 AssetBundle 数量

- 包太多会导致加载调用频繁、IO 开销大。  
- 建议每模块合并成 1~2 个 Bundle。  
- 禁止一个 Prefab 单独一个 Bundle 的极端拆分。

---

### 3.2 控制依赖链长度

- 避免深层依赖，控制在 1~2 层以内。  
- 使用依赖分析工具生成 Bundle 依赖图。  
- 严禁循环依赖或 A→B→A 式引用。

---

### 3.3 控制资源粒度（Prefab）

- 粒度太细难以维护，粒度太粗占用内存大。  
- 建议 UI 一个完整界面 + 图集打成一包。  
- 角色打包包含模型、动作、贴图等合为一包。  
- 小型特效可归类统一打包。

---

### 3.4 异步加载 + 预加载机制

- 所有资源加载必须使用异步：  
```csharp
var handle = AssetBundle.LoadFromFileAsync(path);
yield return handle;
```

- 进入场景或界面前执行关键资源预加载，避免卡顿。  

---

### 3.5 缓存管理与卸载策略

- 使用引用计数和 LRU 缓存机制管理 Bundle 生命周期。  
- 所有加载必须记录引用计数，未使用资源定期清理。  
- 调用 `Unload(false)` 卸载非引用资源，释放内存。  
- 加载顺序、依赖顺序由 AssetBundleManifest 或配置表管理。

---

## 结构示例

```plaintext
GameClient
├── Scripts/                            # 所有客户端代码统一入口
│   ├── Core/                           # 框架层（AOT代码，不可热更）
│   │   ├── ABManager/                  # AB 加载、缓存、依赖管理
│   │   ├── Network/                    # 网络通信、协议收发
│   │   ├── Utility/                    # 时间、日志、加密、工具类
│   │   └── GameLauncher.cs             # 启动入口、生命周期管理
│   ├── HotFix/                         # 热更层（HybridCLR 可更新）
│   │   ├── Entry/                      # 热更入口、初始化流程
│   │   ├── UI/                         # UI 模块逻辑（各界面）
│   │   ├── Battle/                     # 战斗系统（角色、技能、AI等）
│   │   ├── Configs/                    # 配置数据解析器
│   │   └── ...                         # 其他业务系统
│
├── BundleAssets/                      # 参与打包的热更资源目录
│   ├── Common/                        # 字体、图标、Shader等公共资源
│   │   └── Fonts/
│   ├── UI/                            # UI 界面 Prefab 与图集
│   ├── Scene/                         # 地图块、场景模型
│   ├── Hero/                          # 角色模型、动画、贴图
│   ├── FX/                            # 特效资源
│   ├── Audio/                         # 音乐、音效
│   └── Configs/                       # JSON 配表等数据文件
│
├── StreamingAssets/                  # 首包资源、版本信息（打包时生成）
│   ├── HotUpdateMain.dll             # 热更主逻辑 DLL
│   ├── UI_Main.dll                   # 模块化 DLL（可选）
│   ├── manifest.json                 # Streaming 初始版本描述
│   └── file_list.txt                 # 初始资源文件清单
│
