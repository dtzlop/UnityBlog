# HybridCLR热更框架设计

## 目录  
- 一、热更代码结构设计  
- 二、热更启动流程  
- 三、构建流程  
- 四、总结

---

## 一、热更代码结构设计

Assets/  
├── Scripts/  
│   ├── Main/               主包启动逻辑与桥接类（MonoBridge）  
├── Hotfix/  
│   ├── Entry/              热更入口HotfixEntry  
│   ├── Procedure/          状态流程模块  
│   ├── Gameplay/           战斗、技能、AI等核心逻辑  
│   ├── Module/             功能模块（任务、背包等）  
│   └── Generated/          自动生成内容（协议、配置代码）  

---

## 二、热更启动流程

主工程启动GameMain.cs  
 ↓  
加载HybridCLR热更DLL  
 ↓  
HotfixEntry.Start()：初始化系统、注册模块  
 ↓  
进入状态机（如ProcedureLogin）  
 ↓  
状态驱动热更业务逻辑执行

---

## 三、构建流程

1. 编译热更DLL（Hotfix.dll），开启HybridCLR支持  
2. 拷贝热更DLL及PDB到 StreamingAssets  
3. 执行AOT裁剪（Strip AOT），link.xml保留泛型与反射所需类型  
4. 生成 MetadataForAOT.bytes，补充元数据  
5. 构建资源包（包含热更DLL及MetadataForAOT.bytes）  
6. 上传资源包至CDN（可选，根据项目需求）  
7. 客户端启动时加载热更DLL，实现动态更新

---

## 四、总结

| 模块       | 是否热更 | 主要职责                   |  
|------------|-----------|----------------------------|  
| 主流程     | ✅        | 登录、选角、战斗状态管理     |  
| 核心逻辑   | ✅        | 战斗、技能、AI等游戏核心逻辑 |  
| 功能模块   | ✅        | 任务、背包、邮件等           |  
| 桥接层     | ❌        | MonoBehaviour桥接，主包实现  |

---
## 五、生成

<img width="296" height="142" alt="QQ20250727-073405" src="https://github.com/user-attachments/assets/4058ca81-3d6c-4909-aa2f-57f4ec2e4480" />

---
### 日常开发/测试热更逻辑：  
- 只需要 CompileDll，让 DLL 是最新的。  
### 大版本升级、改了平台、泛型、接口、AOT DLL等底层结构变化：  
- Generate，确保 HybridCLR 运行环境完整。  

 | 名称                             | 作用                                                                                                                                                              |
 |----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
 | LinkXml                          | 生成 link.xml 文件，指定需要保留的类型和方法，防止 IL2CPP 裁剪掉热更新和反射需要的代码。如果缺少，运行时可能找不到关键类型或方法，导致热更新失败。                |
 | MethodBridgeAndReversePInvokeWrapper | 生成方法桥（MethodBridge）和反向 P/Invoke 封装代码，用于 AOT（IL2CPP）平台上 C# 与原生 C++ 代码互相调用。确保热更新代码能与主工程底层顺利通信。               |
 | AOTGenericReference              | 生成 AOT 泛型引用配置。由于 IL2CPP 平台下泛型代码不会全部生成，必须提前声明。保证热更新 DLL 里新用到的泛型类型能够被正确加载和实例化，避免运行时崩溃。        |
 | Il2CppDef                        | 生成 Il2CppDef 文件，记录所有 AOT 补充 DLL 涉及的类型和方法元数据信息。让 HybridCLR 在运行时能识别并查找这些类型和方法，保障热更逻辑顺利运行。                |
 | AOTDlls                          | 收集并生成所有 AOT 环境下需要的补充 DLL 文件。这些 DLL 会被打包进安装包或热更包，保证在安卓、iOS、WebGL 等平台热更逻辑可以被正确加载和执行。                  |
 | All                              | 一键生成所有上述内容，适合新项目首次集成或需要整体重新生成依赖文件时使用。省时省力，确保所有必须配置和文件都已就绪。                                           |


