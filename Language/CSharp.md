# Unity C# 常用语法

---

## 1. 委托与事件（Delegate & Event）

**定义**：委托是方法的引用类型，事件是委托的封装，用于发布-订阅模式。

**用途**：解耦模块，比如 UI、角色、战斗之间的通信。

**示例**：
```csharp
public delegate void OnHPChange(int newHP);
public event OnHPChange onHPChange;

void TakeDamage(int dmg) {
    hp -= dmg;
    onHPChange?.Invoke(hp);
}
```

---

## 2. 协程（Coroutine）

**定义**：基于 `IEnumerator` 的延时/分帧执行机制，由 Unity 调度器支持。

**用途**：实现动画过渡、延时操作、按步骤加载。

**示例**：
```csharp
IEnumerator FadeOut() {
    float t = 1;
    while (t > 0) {
        t -= Time.deltaTime;
        SetAlpha(t);
        yield return null;
    }
}
```

---

## 3. 属性（Property）

**定义**：封装字段，控制访问逻辑，避免直接修改私有变量。

**用途**：保护状态，如限制值范围、绑定 UI 更新。

**示例**：
```csharp
private int score;
public int Score {
    get => score;
    set => score = Mathf.Max(0, value); // 分数不能为负
}
```

---

## 4. 泛型（Generics）

**定义**：支持类型参数，提高复用性，增强类型安全。

**用途**：泛型池、组件容器、工具函数、配置表系统。

**示例**：
```csharp
public class ObjectPool<T> where T : MonoBehaviour {
    private List<T> pool = new();
}
```

---

## 5. 扩展方法（Extension Method）

**定义**：为已有类型增加新方法，无需修改原类或继承。

**用途**：优化 API 使用，增强 Unity 内置类如 `Transform` 的功能。

**示例**：
```csharp
public static class TransformExt {
    public static void ResetTransform(this Transform t) {
        t.position = Vector3.zero;
        t.rotation = Quaternion.identity;
        t.localScale = Vector3.one;
    }
}
```

---

## 6. LINQ（Language Integrated Query）

**定义**：集合处理语法糖，支持链式过滤、排序、映射。

**用途**：处理大量数据，如敌人、物品列表、事件日志。

**示例**：
```csharp
var aliveEnemies = enemies.Where(e => e.hp > 0).ToList();
```

---

## 7. 异步方法（Async / Await）

**定义**：基于 Task 的异步机制，实现非阻塞逻辑。

**用途**：加载资源、网络请求、数据库操作，不阻塞主线程。

**示例**：
```csharp
async void LoadSceneAsync() {
    await SceneManager.LoadSceneAsync("Level1");
}
```

---

## 8. 单例模式（Singleton）

**定义**：确保一个类只有一个实例，并提供全局访问。

**用途**：游戏控制器、音效管理、网络管理、配置中心。

**示例**：
```csharp
public class GameManager : MonoBehaviour {
    public static GameManager Instance { get; private set; }
    void Awake() => Instance = this;
}
```

---

## 9. 特性（Attribute）

**定义**：为类、字段、方法添加元信息，控制行为或反射解析。

**用途**：自定义 Inspector、右键菜单、自动注册。

**示例**：
```csharp
[ContextMenu("Reset Player Data")]
void ResetData() {
    // 编辑器右键执行
}
```

---

## 10. 反射（Reflection）

**定义**：运行时读取类型信息，支持动态调用方法、获取属性。

**用途**：插件系统、调试工具、热更系统、脚本注册。

**示例**：
```csharp
var methods = typeof(Player).GetMethods();
foreach (var m in methods) Debug.Log(m.Name);
```

---

