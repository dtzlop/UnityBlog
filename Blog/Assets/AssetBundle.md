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
├── Core/                        # 主工程底层（AOT不可热更，启动、框架、资源、网络等）
│   ├── ABManager/               # AB包管理相关
│   │   ├── ABManager.cs
│   │   ├── ABManifest.cs
│   │   ├── ABHelper.cs
│   ├── Network/                 # 网络协议与消息处理
│   │   ├── NetManager.cs
│   │   ├── Protocol.cs
│   │   ├── PacketHandler.cs
│   ├── Utility/                 # 工具类（时间、加密、日志等）
│   │   ├── TimeUtil.cs
│   │   ├── EncryptUtil.cs
│   │   ├── Logger.cs
│   └── App.cs                   # 主入口
├── HotUpdate/                   # 热更工程源码（独立DLL，按系统/模块细分）
│   ├── Entry/                   # 热更入口及桥接
│   │   ├── HotUpdateMain.cs
│   │   ├── HotUpdateStart.cs
│   │   ├── AppBridge.cs
│   ├── UI/                      # 热更UI系统
│   │   ├── MainPanel.cs
│   │   ├── MainModel.cs
│   │   ├── MainView.cs
│   ├── Battle/                  # 战斗系统
│   │   ├── BattleManager.cs
│   │   ├── BattleLogic.cs
│   │   ├── SkillSystem.cs
│   └── ...                      # 其它系统/模块
├── HotUpdateDll/                # 热更DLL编译输出（支持分包热更）
│   ├── HotUpdateMain.dll
│   ├── UI_Main.dll
│   ├── Battle.dll
│   └── ...
├── Res/                         # 商业级资源分包体系
│   ├── Common/                  # 公共资源（字体、icon等）
│   │   └── Fonts/
│   │       ├── font_main.ttf
│   │       ├── font_title.ttf
│   │       ├── font_ui.spriteatlas
│   ├── UI/                      # UI资源（按界面分包）
│   │   └── Main/
│   │       ├── main_panel.prefab
│   │       ├── main_bg.png
│   │       ├── main_atlas.spriteatlas
│   ├── Scene/                   # 地图、场景资源
│   │   └── Town01/
│   │       ├── town01.unity
│   │       ├── town01_lightmap.exr
│   │       ├── town01_navmesh.asset
│   ├── Hero/                    # 角色、怪物、NPC资源
│   │   └── Knight/
│   │       ├── knight.prefab
│   │       ├── knight_icon.png
│   │       ├── knight_anim_idle.anim
│   ├── Avatar/                  # 皮肤、时装、坐骑、外观
│   │   └── Mount_Wolf/
│   │       ├── wolf.prefab
│   │       ├── wolf_run.anim
│   │       ├── wolf_icon.png
│   ├── Activity/                # 节日、限时活动相关资源
│   │   └── SpringFestival/
│   │       ├── spring_ui.prefab
│   │       ├── spring_cfg.json
│   │       ├── spring_bgm.mp3
│   ├── Audio/                   # 音频资源（BGM、音效、语音）
│   │   └── BGM/
│   │       ├── bgm_main.mp3
│   │       ├── bgm_town01.mp3
│   │       ├── bgm_battle.mp3
│   ├── Effect/                  # 特效（技能、UI、场景等）
│   │   └── Skill/
│   │       ├── fx_fire.prefab
│   │       ├── fx_ice.prefab
│   │       ├── fx_sound.mp3
│   ├── Config/                  # 策划表、配置、数据、语言包
│   │   └── Main/
│   │       ├── game_balance.csv
│   │       ├── item_define.csv
│   │       ├── mainlang.json
│   ├── CG/                      # CG动画、剧情、视频
│   │   └── Story001/
│   │       ├── cg_story001.mp4
│   │       ├── cg_story001_audio.mp3
│   │       ├── cg_story001_subtitle.json
│   ├── NPC/                     # 关键NPC、剧情怪物资源
│   │   └── Merchant/
│   │       ├── merchant.prefab
│   │       ├── merchant_icon.png
│   │       ├── merchant_dialog.txt
│   ├── Patch/                   # 补丁/热修复包
│   │   └── Patch_202507/
│   │       ├── patch_prefab.prefab
│   │       ├── patch_icon.png
│   │       ├── patch_readme.txt
│   ├── Test/                    # 测试、联调、GM工具资源
│   │   └── DevTools/
│   │       ├── gm_panel.prefab
│   │       ├── debug_icon.png
│   │       ├── test_login.prefab
│   └── ...
├── StreamingAssets/             # 首包资源、DLL、manifest等
│   ├── HotUpdateMain.dll
│   ├── UI_Main.dll
│   ├── manifest.json
│   └── ...
├── Tools/                       # 团队工具链、自动化脚本
│   ├── ABBuilder.cs
│   ├── ManifestBuilder.cs
│   ├── ResChecker.cs
│   └── ...
├── Docs/                        # 团队文档、接口、流程、规范
│   ├── 资源分包规范.md
│   ├── 热更流程说明.md
│   ├── 网络协议说明.md
│   └── ...

