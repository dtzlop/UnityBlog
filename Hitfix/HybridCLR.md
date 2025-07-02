# HybridCLR 在 MMO 项目中的完整热更流程讲解
plaintext
复制
编辑
## 🧩 一、MMO 项目热更代码结构设计

MMO 热更新逻辑复杂，建议使用 **模块 + 状态机** 架构，并以 **分层解耦** 为核心设计原则：
plaintext
复制
编辑
Assets/
├── Scripts/
│   ├── Main/                    // 主包：启动逻辑
│   ├── Framework/               // 主包：资源、网络、UI 框架等
│   ├── Bridge/                  // 主包：MonoBridge 桥接类
├── Hotfix/
│   ├── Entry/                   // 热更入口 HotfixEntry
│   ├── Procedure/               // 状态流程模块（登录、选角、战斗等）
│   ├── UI/                      // 界面逻辑（非 Mono）
│   ├── Gameplay/                // 战斗、技能、怪物AI
│   ├── Net/                     // 网络协议、事件分发
│   ├── Data/                    // 配置、模型数据
│   ├── Module/                  // 功能模块（任务、背包、角色等）
│   └── Generated/               // 自动生成（配置、协议）
plaintext
复制
编辑
---
plaintext
复制
编辑
## 🚀 二、热更启动流程（完整流程图）
plaintext
复制
编辑
[主工程 Mono 启动 GameMain.cs]
        ↓
[加载 HybridCLR 热更 DLL]
        ↓
[HotfixEntry.Start()] → 初始化环境（事件系统 / 配置表 / 网络管理）
        ↓
[注册模块 ModuleManager.Register(...)]
        ↓
[进入状态机 ProcedureManager.ChangeTo<ProcedureLogin>()]
        ↓
[状态流程驱动 UI + 网络]
        ↓
[进入角色 → 场景加载 → 战斗流程]
plaintext
复制
编辑
---
plaintext
复制
编辑
## 🧠 三、各层职责详解（热更代码）

### ✅ 1. HotfixEntry（热更入口）
plaintext
复制
编辑
public static class HotfixEntry
{
    public static void Start()
    {
        Log("HybridCLR 热更启动");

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
plaintext
复制
编辑
---
plaintext
复制
编辑
### ✅ 2. ModuleManager（模块管理器）

MMO 中一般会有几十个功能模块，采用集中注册 + 分离更新：
plaintext
复制
编辑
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
plaintext
复制
编辑
---
plaintext
复制
编辑
### ✅ 3. Procedure 状态机（流程控制）

状态流程建议使用类似 FSM 的方式组织：

- ProcedureLaunch  
- ProcedureLogin  
- ProcedureSelectCharacter  
- ProcedureEnterWorld  
- ProcedureBattle  
plaintext
复制
编辑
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
plaintext
复制
编辑
---
plaintext
复制
编辑
### ✅ 4. UI 系统（UI热更结构）

热更中不建议直接挂 Mono UI 脚本，而是采用配置 + 绑定：
plaintext
复制
编辑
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
plaintext
复制
编辑
---
plaintext
复制
编辑
### ✅ 5. 网络协议模块（Net）

使用自动生成工具（如 ProtoBuf、MessagePack）  
统一管理注册、分发、发送：
plaintext
复制
编辑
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
plaintext
复制
编辑
---
plaintext
复制
编辑
### ✅ 6. 桥接逻辑（MonoBridge）

热更脚本无法挂到场景，需要桥接：
plaintext
复制
编辑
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
plaintext
复制
编辑
---
plaintext
复制
编辑
## 🧪 四、构建流程（HybridCLR 热更打包）

自动化打包步骤：
plaintext
复制
编辑
1. HybridCLR.BuildTool → CompileDll → 生成 Hotfix.dll
2. CopyHotUpdateDlls → 拷贝到 StreamingAssets
3. Strip AOT + link.xml → 保留泛型引用
4. Addressables.Build → 构建资源包
5. 推送到远程 CDN
plaintext
复制
编辑
---
plaintext
复制
编辑
## ⚠️ 五、MMO 项目中的注意事项

| 项目       | 建议                                         |
|------------|----------------------------------------------|
| 泛型保留   | 所有热更中用到的泛型都要记录到 AOTGenericReference.cs |
| 模块拆分   | 每个功能（任务、角色、背包）独立一个类，便于维护与增量热更 |
| UI 解耦    | UI逻辑全部热更中实现，主包不留 UI 脚本       |
| 配置表热更 | 全部 json 放入 Addressables，支持远程拉取替换 |
| 代码热更   | 建议 DLL + PDB 同时打包，保留调试能力       |
plaintext
复制
编辑
---
plaintext
复制
编辑
## 🎯 六、总结：MMO + HybridCLR 最佳实践

| 模块       | 热更支持 | 热更职责说明                   |
|------------|----------|-------------------------------|
| 主流程     | ✅        | Login → 选角 → 战斗状态流转   |
| UI 逻辑    | ✅        | 界面生命周期、按钮响应         |
| 网络协议   | ✅        | 自动生成、消息收发分发         |
| 功能模块   | ✅        | 任务、邮件、背包、活动等       |
| 战斗系统   | ✅        | AI、技能系统、表现驱动         |
| 配置表     | ✅        | json/lua 数据热加载            |
| 桥接层     | ❌        | Mono 脚本适配（主包）          |
