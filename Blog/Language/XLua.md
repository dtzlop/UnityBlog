# XLua 游戏开发总结

---

## 目录

1. [Lua 和 C# 交互基础](#1-lua-和-c-交互基础)  
2. [Lua 面向对象设计](#2-lua-面向对象设计)  
3. [C# 调用 Lua 函数](#3-c-调用-lua-函数)  
4. [Lua 调用 C# 方法](#4-lua-调用-c-方法)  
5. [Lua 协程在 XLua 中应用](#5-lua-协程在-xlua-中应用)  
6. [Lua 表（table）与 C# 字典转换](#6-lua-表table与-c-字典转换)  
7. [Lua 垃圾回收与内存管理](#7-lua-垃圾回收与内存管理)  
8. [XLua 热更新实现原理](#8-xlua-热更新实现原理)  
9. [Lua 中的元表与元方法](#9-lua-中的元表与元方法)  
10. [Lua 中的闭包与函数作用域](#10-lua-中的闭包与函数作用域)  
11. [XLua 多线程与协程结合](#11-xlua-多线程与协程结合)  
12. [Lua 与 Unity 事件系统结合](#12-lua-与-unity-事件系统结合)  
13. [Lua 调用 Unity API 性能优化](#13-lua-调用-unity-api-性能优化)  
14. [XLua Delegate 绑定技巧](#14-xlua-delegate-绑定技巧)  
15. [Lua 字符串处理技巧](#15-lua-字符串处理技巧)  
16. [Lua 模块化开发与require机制](#16-lua-模块化开发与require机制)  
17. [Lua 断言与错误处理](#17-lua-断言与错误处理)  
18. [Lua Table 序列化与反序列化](#18-lua-table-序列化与反序列化)  
19. [Lua 调试技巧与日志管理](#19-lua-调试技巧与日志管理)  
20. [XLua 性能调优实战](#20-xlua-性能调优实战)  

---

## 1. Lua 和 C# 交互基础

```csharp
// C#注册Lua环境并加载脚本
LuaEnv luaenv = new LuaEnv();
luaenv.DoString("print('Hello from Lua')");
```

---

## 2. Lua 面向对象设计

```lua
-- 简单的OOP实现
local Class = {}
Class.__index = Class

function Class:new(value)
    local obj = setmetatable({}, self)
    obj.value = value
    return obj
end

function Class:getValue()
    return self.value
end

local instance = Class:new(10)
print(instance:getValue())
```

---

## 3. C# 调用 Lua 函数

```csharp
LuaEnv luaenv = new LuaEnv();
luaenv.DoString("function Add(a, b) return a + b end");
var add = luaenv.Global.Get<LuaFunction>("Add");
object[] result = add.Call(1, 2);
Debug.Log(result[0]); // 输出3
```

---

## 4. Lua 调用 C# 方法

```lua
CS.UnityEngine.Debug.Log("调用C#方法打印日志")
```

---

## 5. Lua 协程在 XLua 中应用

```lua
function WaitAndPrint()
    coroutine.yield(1) -- 只是挂起并返回1，不会等待1秒；需外部（如C#协程计时后）再次resume
    print("再次resume后才打印")
end

local co = coroutine.create(WaitAndPrint)
coroutine.resume(co)
```

---

## 6. Lua 表(table)与 C# 字典转换

```csharp
// Lua table需通过Get/Cast显式映射为Dictionary<string, object>（值拷贝，之后互不影响）
LuaEnv luaenv = new LuaEnv();
luaenv.DoString(@"
    tbl = { key1 = 'value1', key2 = 10 }
");
var table = luaenv.Global.Get<LuaTable>("tbl");
var dict = table.Cast<Dictionary<string, object>>();
Debug.Log(dict["key1"]); // 输出value1
```

---

## 7. Lua 垃圾回收与内存管理

```csharp
luaenv.Tick(); // 定期调用，释放C#侧已不再持有的LuaTable/LuaFunction引用；它不执行Lua GC
luaenv.GcStep(100); // Lua GC用FullGc/GcStep（或collectgarbage）控制，分步回收减少停顿
```

---

## 8. XLua 热更新实现原理

```plaintext
Lua脚本文件动态加载替换，无需重启客户端，热更通过LuaEnv加载新的脚本覆盖旧逻辑。
```

---

## 9. Lua 中的元表与元方法

```lua
local mt = {
    __add = function(a, b) return a.value + b.value end
}

local a = setmetatable({value=10}, mt)
local b = setmetatable({value=20}, mt)
print(a + b) -- 输出30
```

---

## 10. Lua 中的闭包与函数作用域

```lua
function counter()
    local count = 0
    return function()
        count = count + 1
        return count
    end
end

local c = counter()
print(c()) -- 1
print(c()) -- 2
```

---

## 11. XLua 多线程与协程结合

```plaintext
利用C#多线程处理计算，结果回传Lua主线程协程，避免阻塞主线程。
```

---

## 12. Lua 与 Unity 事件系统结合

```csharp
luaenv.DoString(@"
    function OnClick()
        CS.UnityEngine.Debug.Log('按钮被点击')
    end
");

// UnityAction 需加入 [CSharpCallLua] 列表
button.onClick.AddListener(luaenv.Global.Get<UnityEngine.Events.UnityAction>("OnClick"));
```

---

## 13. Lua 调用 Unity API 性能优化

```plaintext
避免频繁跨语言调用，批量数据传递，缓存CS对象，减少GC分配。
```

---

## 14. XLua Delegate 绑定技巧

```csharp
[CSharpCallLua]
public delegate void MyDelegate(int val);

luaenv.DoString(@"
    function Callback(val)
        print('收到值:'..val)
    end
");

MyDelegate del = luaenv.Global.Get<MyDelegate>("Callback");
del(100);
```

---

## 15. Lua 字符串处理技巧

```lua
local s = "hello world"
print(s:sub(1,5)) -- hello
print(s:gsub("world","XLua")) -- hello XLua	1（gsub返回结果串和替换次数）
```

---

## 16. Lua 模块化开发与require机制

```lua
local M = {}

function M.say()
    print("模块方法")
end

return M

-- 在其他Lua脚本
local mod = require("模块名")
mod.say()
```

---

## 17. Lua 断言与错误处理

```lua
local function div(a,b)
    assert(b ~= 0, "除数不能为0")
    return a / b
end

print(div(10,0)) -- 报错提示
```

---

## 18. Lua Table 序列化与反序列化

```lua
function serialize(tbl)
    local result = "{"
    for k,v in pairs(tbl) do
        result = result..k.."="..v..","
    end
    return result.."}"
end
```

---

## 19. Lua 调试技巧与日志管理

```lua
local function log(msg)
    CS.UnityEngine.Debug.Log("[Lua]"..msg)
end

log("调试信息")
```

---

## 20. XLua 性能调优实战

```plaintext
- 减少Lua-C#交互调用次数  
- 复用Lua表和委托  
- 定期调用luaenv.Tick释放失效引用；用GcStep分步回收减少GC停顿  
- 缓存LuaFunction和CS对象引用  
- 合理使用struct与class互转
```
