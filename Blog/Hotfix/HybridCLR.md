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
 LinkXml
    生成 link.xml 文件。用于告诉 Unity（IL2CPP）哪些类、方法不能被裁剪。
    热更新和反射相关功能会用到，防止关键代码被删掉。

 MethodBridgeAndReversePInvokeWrapper
    生成 AOT 平台需要的调用桥（MethodBridge）和反向 P/Invoke 封装代码。
    主要用于跨托管（C#）和本地（C++/IL2CPP）互相调用。

 AOTGenericReference
    生成 AOT 泛型引用配置文件。AOT 平台下泛型代码无法完全生成，为了让热更新代码能用泛型类，需要提前生成引用配置。

 Il2CppDef
    生成 Il2CppDef 文件，记录所有 AOT 补充用到的类型和方法的元数据。
    便于 HybridCLR 在运行时查找和加载相关类型。

 AOTDlls
    收集和生成所有平台（AOT 环境下）需要的补充 DLL。
    这些 DLL 会被打包进安装包里，确保热更新时可以被加载。

 All
    一键生成上面所有内容，省事快捷，适合新项目或完全重新生成配置时使用。



