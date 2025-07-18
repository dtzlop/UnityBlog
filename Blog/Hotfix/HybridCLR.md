\# HybridCLR热更框架设计

\## 目录  
\- 一、MMO项目热更代码结构设计  
\- 二、热更启动流程  
\- 三、各层职责详解  
\- 四、构建流程  
\- 五、MMO项目注意事项  
\- 六、总结

\---

\## 一、MMO项目热更代码结构设计

\```plaintext
Assets/  
├── Scripts/  
│ \ \ ├── Main/               // 主包启动逻辑  
│ \ \ ├── Framework/          // 主包资源、网络、UI框架  
│ \ \ ├── Bridge/             // 主包桥接类MonoBridge  
├── Hotfix/  
│ \ \ ├── Entry/              // 热更入口HotfixEntry  
│ \ \ ├── Procedure/          // 状态流程模块  
│ \ \ ├── UI/                 // UI逻辑（非Mono）  
│ \ \ ├── Gameplay/           // 战斗、技能、AI  
│ \ \ ├── Net/                // 网络协议、事件分发  
│ \ \ ├── Data/               // 配置、数据  
│ \ \ ├── Module/             // 功能模块（任务、背包等）  
│ \ \ └── Generated/          // 自动生成内容  
\```

\---

\## 二、热更启动流程

\```plaintext
主工程启动GameMain.cs  
\ ↓  
加载HybridCLR热更DLL  
\ ↓  
HotfixEntry.Start()：初始化系统、注册模块  
\ ↓  
进入状态机ProcedureLogin  
\ ↓  
状态驱动UI和网络逻辑  
\ ↓  
进入游戏主流程（角色、场景、战斗）  
\```

\---

\## 三、各层职责简述

\### 1. HotfixEntry（热更入口）  
初始化核心系统，注册模块，启动主流程。

\```csharp
public static class HotfixEntry  
{  
\ \ public static void Start()  
\ \ {  
\ \ \ \ EventSystem.Init();  
\ \ \ \ ConfigManager.LoadAll();  
\ \ \ \ NetworkManager.Connect();  
\ \ \ \ ModuleManager.Register(new TaskModule());  
\ \ \ \ ModuleManager.Register(new BagModule());  
\ \ \ \ ProcedureManager.ChangeTo<ProcedureLogin>();  
\ \ }  
}  
\```

\### 2. ModuleManager（模块管理）  
管理模块注册、更新，便于功能拆分和增量热更。

\```csharp
public static class ModuleManager  
{  
\ \ static Dictionary<Type, IModule> _modules = new();  

\ \ public static void Register(IModule module)  
\ \ {  
\ \ \ \ _modules[module.GetType()] = module;  
\ \ \ \ module.OnInit();  
\ \ }  

\ \ public static T Get<T>() where T : class, IModule  
\ \ \ \ => _modules.TryGetValue(typeof(T), out var m) ? m as T : null;  

\ \ public static void Update()  
\ \ {  
\ \ \ \ foreach (var m in _modules.Values) m.OnUpdate();  
\ \ }  
}  
\```

\### 3. Procedure状态机  
通过状态切换驱动游戏流程。

\```csharp
public static class ProcedureManager  
{  
\ \ static IProcedure _cur;  

\ \ public static void ChangeTo<T>() where T : IProcedure, new()  
\ \ {  
\ \ \ \ _cur?.OnExit();  
\ \ \ \ _cur = new T();  
\ \ \ \ _cur.OnEnter();  
\ \ }  

\ \ public static void Update() => _cur?.OnUpdate();  
}  
\```

\### 4. UI系统  
界面逻辑全热更实现，避免主包挂载。

\```csharp
public class UI_Login : IUIWindow  
{  
\ \ public void OnOpen()  
\ \ { UIHelper.BindClick("btn_login", OnLoginClicked); }  

\ \ void OnLoginClicked()  
\ \ { NetworkManager.Send(new ReqLogin(...)); }  
}  
\```

\### 5. 网络模块  
自动序列化消息，统一收发分发。

\```csharp
public static class NetworkManager  
{  
\ \ public static void Connect() { ... }  

\ \ public static void Send(object msg)  
\ \ {  
\ \ \ \ var bytes = ProtoHelper.Serialize(msg);  
\ \ \ \ Socket.Send(bytes);  
\ \ }  

\ \ public static void OnReceive(byte[] data)  
\ \ {  
\ \ \ \ var msg = ProtoHelper.Deserialize(data);  
\ \ \ \ MessageDispatcher.Dispatch(msg);  
\ \ }  
}  
\```

\### 6. 桥接层MonoBridge  
连接热更脚本与主包MonoBehaviour。

\```csharp
public class MonoBridge : MonoBehaviour  
{  
\ \ IHotBehaviour _hotScript;  

\ \ public void Init(string typeName)  
\ \ {  
\ \ \ \ var type = HotfixLoader.GetType(typeName);  
\ \ \ \ _hotScript = Activator.CreateInstance(type) as IHotBehaviour;  
\ \ \ \ _hotScript?.OnStart();  
\ \ }  

\ \ void Update() => _hotScript?.OnUpdate();  
}  
\```

\---

\## 四、构建流程

\```plaintext
1. 编译热更DLL（Hotfix.dll）  
2. 拷贝至StreamingAssets  
3. Strip AOT，配置link.xml保留泛型  
4. Addressables构建资源包  
5. 上传CDN  
\```

\---

\## 五、MMO项目注意事项

\| 项目       \| 建议                                  \|  
\|------------\|---------------------------------------\|  
\| 泛型保留   \| 热更用泛型均需AOTGenericReference.cs显式引用 \|  
\| 模块拆分   \| 功能独立，便于维护和增量热更          \|  
\| UI解耦     \| UI逻辑全热更，主包无UI脚本              \|  
\| 代码调试   \| DLL和PDB一同打包，方便调试              \|  

\---

\## 六、总结

\| 模块       \| 是否热更 \| 主要职责                   \|  
\|------------\|-----------\|----------------------------\|  
\| 主流程     \| ✅        \| 登录、选角、战斗状态管理     \|  
\| UI逻辑     \| ✅        \| 界面生命周期与事件响应       \|  
\| 网络协议   \| ✅        \| 协议自动生成及消息收发       \|  
\| 功能模块   \| ✅        \| 任务、邮件、背包、活动等    \|  
\| 战斗系统   \| ✅        \| AI、技能、表现控制          \|  
\| 配置表     \| ✅        \| JSON/Lua配置热加载          \|  
\| 桥接层     \| ❌        \| Mono脚本桥接，主包实现      \|  
