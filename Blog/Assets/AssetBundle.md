# Unity AssetBundle 指南

---

## 一、分包优势

- 按需加载，避免一次性加载所有资源，节省内存。
- 加快启动速度，首包体积小，提升用户体验。
- 支持热更新，局部功能改动无需整体更新。
- 减少资源冗余，相同资源只打包一次。

---

## 二、常见分包策略

### 2.1 按模块分包（功能维度）

适合中大型项目，按 UI、角色、场景、音效、特效分包：

```
ui_login.ab
ui_shop.ab
scene_1.ab
character_warrior.ab
sfx_common.ab
```

- 优点：结构清晰，热更新粒度细。
- 缺点：易出现依赖交叉，需要管理公共资源。

---

### 2.2 按使用时机分包（生命周期）

首包（startup）：  
- Logo、主界面UI、设置页等

二级包（进入主界面加载）：  
- 战斗UI、角色资源、特效资源

三级包（按需或延迟加载）：  
- 特殊皮肤、商店界面、其他关卡

示例结构：

```
startup/
├── login_ui.ab
├── logo.ab

battle/
├── fx.ab
├── monster_group_1.ab
```

- 适用于优化首包体验、加快进入主界面速度。

---

### 2.3 按公共资源独立打包（依赖抽离）

将多个模块中会共用的资源（如字体、图集、通用材质）抽离为单独包：

```
common_font.ab
common_ui_sprites.ab
shared_materials.ab
```

- 优点：减少重复打包体积。
- 缺点：共享错误会引发依赖问题。

---

### 2.4 按变动频率分包（热更效率）

将不常改资源（场景贴图、音乐）与常改资源（UI、逻辑特效）分开：

```
static_scene.ab    ← 稳定不动
ui_dynamic.ab      ← 经常更新
```

- 优点：热更新传输快，客户端缓存管理简单。

---

## 三、性能优化

### 3.1 减少 AssetBundle 数量

- 包数量过多导致加载调用频繁，I/O开销大，首次加载慢。
- 推荐一个模块内统一成1~2个包。
- 避免一个Prefab一个包的极致拆包。

---

### 3.2 控制依赖链长度

- 深层嵌套依赖导致加载时多次查找和解压。
- 使用工具查看依赖图，优化为浅层依赖。
- 避免循环依赖或强引用链。

---

### 3.3 资源粒度控制（Prefab 粒度）

- 单个资源过小管理困难，过大内存压力大。
- 建议UI一个完整界面一个Prefab+Bundle。
- 角色一个Prefab+动作、材质、贴图合成一个Bundle。
- 小型特效可合并同类资源打包。

---

### 3.4 异步加载 + 预加载机制

```csharp
var handle = AssetBundle.LoadFromFileAsync(path);
yield return handle;
```

- 大资源建议异步加载，避免卡顿。
- 关键资源在界面进入前预加载，如战斗技能特效。

---

### 3.5 使用 LRU 缓存与引用计数卸载策略

- AssetBundle.Load 是强引用。
- 使用引用计数和LRU淘汰策略，手动调用 `Unload(false)`。
- 使用 `AssetBundleManifest` 管理依赖卸载顺序。

---

## 四、分包策略 Checklist

| 检查项                     | 建议状态         |
|----------------------------|------------------|
| 公共资源是否被重复打包     | 应抽出独立包     |
| 模块是否足够解耦           | UI、角色分包     |
| 首包体积是否控制在限制内   | 控制 <50MB      |
| 加载是否有预加载与异步处理 | 必须异步         |
| 包粒度是否合理             | 功能级资源为主   |
| 是否有合理卸载与缓存策略   | 引用计数 + LRU  |

---
## 五、MMO结构示例
 /GameClient/
├── Core/                   # 主工程底层，不热更，AOT/IL2CPP
│   ├── App.cs              # 启动入口、框架初始化
│   ├── ABManager/          # 资源/AB管理
│   ├── SDK/                # 平台SDK、支付、登录、分享等
│   ├── Network/            # 底层网络/协议封装
│   ├── HotUpdateLoader.cs  # 热更DLL加载/桥接
│   ├── Utility/            # 基础工具类库
│   ├── Security/           # 加密/反作弊等
│   └── ...                 
├── HybridCLR/              # 热更运行时HybridCLR集成
├── HotUpdate/              # 热更业务代码（DLL项目，分模块/分层，独立编译）
│   ├── Entry/              
│   │   └── HotUpdateMain.cs     # 热更主入口，管理整个热更生命周期
│   ├── UI/                     
│   │   ├── Main/                # 主界面UI
│   │   ├── Bag/                 # 背包UI
│   │   ├── Shop/                # 商店UI
│   │   └── ...                  
│   ├── Battle/                  
│   │   ├── Logic/               # 战斗主逻辑
│   │   ├── AI/                  # AI模块
│   │   ├── Skill/               # 技能系统
│   │   └── ...                  
│   ├── Activity/                
│   │   ├── Spring/              # 春节活动
│   │   ├── Anniversary/         # 周年庆
│   │   └── ...                  
│   ├── Config/                  # 配置表/策划表读取逻辑
│   ├── NetLogic/                # 协议消息解析、业务逻辑处理
│   ├── GMTool/                  # GM/测试工具
│   ├── Common/                  # 通用组件、基础库
│   └── ...                      
├── HotUpdateDll/            # 热更DLL编译输出，按功能/模块分包
│   ├── HotUpdateMain.dll
│   ├── UI_Main.dll
│   ├── UI_Bag.dll
│   ├── UI_Shop.dll
│   ├── Battle.dll
│   ├── Battle_Arena.dll
│   ├── Activity_Spring.dll
│   ├── Config.dll
│   ├── GMTool.dll
│   └── ...                      
├── Res/                     # 资源（对应AB包结构）
│   ├── Common/
│   ├── UI/
│   ├── Battle/
│   ├── Activity/
│   ├── Scene/
│   └── ...
├── StreamingAssets/         # 首包资源、热更DLL、Manifest等
│   ├── HotUpdateMain.dll
│   ├── UI_Main.dll
│   ├── ...
│   └── manifest.json
└── ...

