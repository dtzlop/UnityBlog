# HybridCLR热更最佳实践（MMO项目）

## 目录
- [一、MMO项目热更代码结构设计（推荐方案）](#一mmo项目热更代码结构设计推荐方案)
- [二、热更启动流程（完整流程图）](#二热更启动流程完整流程图)
- [三、各层职责详解（热更代码）](#三各层职责详解热更代码)
  - [1. HotfixEntry（热更入口）](#1-hotfixentry热更入口)
  - [2. ModuleManager（模块管理器）](#2-modulemanager模块管理器)
  - [3. Procedure状态机（流程控制）](#3-procedure状态机流程控制)
  - [4. UI系统（UI热更结构）](#4-ui系统ui热更结构)
  - [5. 网络协议模块（Net）](#5-网络协议模块net)
  - [6. 桥接逻辑（MonoBridge）](#6-桥接逻辑monobridge)
- [四、构建流程（HybridCLR热更打包）](#四构建流程hybridclr热更打包)
- [五、MMO项目中的注意事项](#五mmo项目中的注意事项)
- [六、总结：MMO + HybridCLR最佳实践](#六总结mmo--hybridclr最佳实践)

---

## 一、MMO项目热更代码结构设计（推荐方案）
MMO热更新逻辑复杂，建议使用**模块 + 状态机**架构，并以**分层解耦**为核心设计原则。以下是推荐的代码结构：

```
Assets/
├── Scripts/
│   ├── Main/                    // 主包：启动逻辑
│   ├── Framework/              // 主包：资源、网络、UI框架等
│   ├── Bridge/                 // 主包：MonoBridge桥接类
├── Hotfix/
│   ├── Entry/                  // 热更入口HotfixEntry
│   ├── Procedure/              // 状态流程模块（登录、选角、战斗等）
│   ├── UI/                     // 界面逻辑（非Mono）
│   ├── Gameplay/               // 战斗、技能、怪物AI
│   ├── Net/                    // 网络协议、事件分发
│   ├── Data/                   // 配置、模型数据
│   ├── Module/                 // 功能模块（任务、背包、角色等）
│   └── Generated/              // 自动生成（配置、协议）
```

---

## 二、热更启动流程（完整流程图）
热更启动流程清晰地展示了从主工程启动到热更逻辑运行的全过程：

```
[主工程Mono启动GameMain.cs]
        ↓
[加载HybridCLR热更DLL]
        ↓
[HotfixEntry.Start()] → 初始化环境（事件系统 / 配置表 / 网络管理）
        ↓
[注册模块ModuleManager.Register(...)]
        ↓
[进入状态机ProcedureManager.ChangeTo<ProcedureLogin>()]
        ↓
[状态流程驱动UI + 网络]
        ↓
[进入角色 → 场景加载 → 战斗流程]
```

---

## 三、各层职责详解（热更代码）

### 1. HotfixEntry（热更入口）
热更入口负责初始化环境并启动主流程：

```csharp
public static class HotfixEntry
{
    public static void Start()
    {
        Log("HybridCLR热更启动");

        // 初始化公共系统
        EventSystem.Init();
        ConfigManager.LoadAll();
        NetworkManager.Connect();

        // 注册业务模块
        ModuleManager.Register(new TaskModule());
        ModuleManager.Register(new BagModule());
        ModuleManager.Register(new ChatModule());

        // 进入主流程
        ProcedureManager.ChangeTo<ProcedureLogin>();
    }
}
```

### 2. ModuleManager（模块管理器）
模块管理器用于集中注册和管理MMO中的功能模块，支持分离更新：

```csharp
public interface IModule
{
    void OnInit();
    void OnUpdate();
    void OnDestroy();
}

public static class ModuleManager
{
    private static readonly Dictionary<Type, IModule> _modules = new();

    public static void Register(IModule module)
    {
        _modules[module.GetType()] = module;
        module.OnInit();
    }

    public static T Get<T>() where T : class, IModule
        => _modules[typeof(T)] as T;

    public static void Update()
    {
        foreach (var m in _modules.Values)
            m.OnUpdate();
    }
}
```

### 3. Procedure状态机（流程控制）
状态机采用FSM方式组织流程，常见状态包括：

- ProcedureLaunch
- ProcedureLogin
- ProcedureSelectCharacter
- ProcedureEnterWorld
- ProcedureBattle

```csharp
public interface IProcedure
{
    void OnEnter();
    void OnUpdate();
    void OnExit();
}

public static class ProcedureManager
{
    private static IProcedure _cur;

    public static void ChangeTo<T>() where T : IProcedure, new()
    {
        _cur?.OnExit();
        _cur = new T();
        _cur.OnEnter();
    }

    public static void Update() => _cur?.OnUpdate();
}
```

### 4. UI系统（UI热更结构）
UI逻辑通过配置和绑定实现，避免直接挂载Mono脚本：

```csharp
public class UI_Login : IUIWindow
{
    public void OnOpen()
    {
        UIHelper.BindClick("btn_login", OnLoginClicked);
    }

    private void OnLoginClicked()
    {
        NetworkManager.Send(new ReqLogin(...));
    }
}
```

### 5. 网络协议模块（Net）
网络模块使用自动生成工具（如ProtoBuf、MessagePack）统一管理协议：

```csharp
public static class NetworkManager
{
    public static void Connect() { ... }

    public static void Send(object message)
    {
        var bytes = ProtoHelper.Serialize(message);
        Socket.Send(bytes);
    }

    public static void OnReceive(byte[] data)
    {
        var msg = ProtoHelper.Deserialize(data);
        MessageDispatcher.Dispatch(msg);
    }
}
```

### 6. 桥接逻辑（MonoBridge）
桥接层将热更脚本与主包MonoBehaviour连接：

```csharp
public class MonoBridge : MonoBehaviour
{
    private IHotBehaviour _hotScript;

    public void Init(string typeName)
    {
        var type = HotfixLoader.GetType(typeName);
        _hotScript = Activator.CreateInstance(type) as IHotBehaviour;
        _hotScript?.OnStart();
    }

    void Update() => _hotScript?.OnUpdate();
}
```

---

## 四、构建流程（HybridCLR热更打包）
自动化打包步骤如下：

```
1. HybridCLR.BuildTool → CompileDll → 生成Hotfix.dll
2. CopyHotUpdateDlls → 拷贝到StreamingAssets
3. Strip AOT + link.xml → 保留泛型引用
4. Addressables.Build → 构建资源包
5. 推送到远程CDN
```

---

## 五、MMO项目中的注意事项
以下是MMO项目中需特别关注的要点：

| 项目       | 建议                                 |
|------------|--------------------------------------|
| 泛型保留   | 所有热更中用到的泛型都要记录到AOTGenericReference.cs |
| 模块拆分   | 每个功能（任务、角色、背包）独立一个类，便于维护与增量热更 |
| UI解耦     | UI逻辑全部热更中实现，主包不留UI脚本 |
| 配置表热更 | 全部json放入Addressables，支持远程拉取替换 |
| 代码热更   | 建议DLL + PDB同时打包，保留调试能力 |

---

## 六、总结：MMO + HybridCLR最佳实践
以下是各模块在热更中的职责分配：

| 模块         | 热更 | 热更职责             |
|--------------|------|----------------------|
| 主流程       | ✅   | Login → 选角 → 战斗状态流转 |
| UI逻辑       | ✅   | 界面生命周期、按钮响应 |
| 网络协议     | ✅   | 自动生成、消息收发分发 |
| 功能模块     | ✅   | 任务、邮件、背包、活动等 |
| 战斗系统     | ✅   | AI、技能系统、表现驱动 |
| 配置表       | ✅   | json/lua数据热加载 |
| 桥接层       | ❌   | Mono脚本适配（主包） |

---

🎉 **HybridCLR热更架构设计完成！** 这一最佳实践旨在帮助您在MMO项目中高效管理热更新代码。
