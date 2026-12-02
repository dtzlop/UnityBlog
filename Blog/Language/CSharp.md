# Unity C# 游戏开发常用语法总结

---

## 目录

1. [事件与委托高级用法](#1-事件与委托)  
2. [泛型与泛型约束](#2-泛型与泛型约束)  
3. [协程高级技巧](#3-协程高级技巧)  
4. [反射与动态调用](#4-反射与动态调用)  
5. [内存池与对象复用](#5-内存池与对象复用)  
6. [异步任务与主线程同步](#6-异步任务与主线程同步)  
7. [异步资源加载（Addressables）](#7-异步资源加载addressables)  
8. [自定义序列化](#8-自定义序列化)  
9. [委托链与事件广播优化](#9-委托链与事件广播优化)  
10. [Lambda 表达式与 LINQ 性能优化](#10-lambda-表达式与-linq-性能优化)  
11. [结构体使用与装箱避免](#11-结构体使用与装箱避免)  
12. [自定义属性(Attribute)和反射](#12-自定义属性attribute和反射)  
13. [自定义编辑器扩展](#13-自定义编辑器扩展)  
14. [脚本执行顺序控制](#14-脚本执行顺序控制)  
15. [接口与设计模式应用](#15-接口与设计模式应用)  
16. [事件系统与消息总线设计](#16-事件系统与消息总线设计)  
17. [非托管代码调用(P/Invoke)](#17-非托管代码调用pinvoke)  
18. [属性绑定与数据驱动](#18-属性绑定与数据驱动)  
19. [表达式树基础应用](#19-表达式树基础应用)  
20. [自定义序列化接口实现](#20-自定义序列化接口实现)  

---

## 1. 事件与委托

```csharp
public delegate void HealthChangedHandler(int currentHealth);
public event HealthChangedHandler OnHealthChanged;

public void ChangeHealth(int newHealth)
{
    OnHealthChanged?.Invoke(newHealth);
}
```

---

## 2. 泛型与泛型约束

```csharp
public class Pool<T> where T : new()
{
    private Stack<T> items = new Stack<T>();
    public T Get() => items.Count > 0 ? items.Pop() : new T();
    public void Release(T item) => items.Push(item);
}
```

---

## 3. 协程高级技巧

```csharp
IEnumerator Timeout(IEnumerator routine, float timeout)
{
    float timer = 0f;
    while (timer < timeout && routine.MoveNext())
    {
        timer += Time.deltaTime;
        yield return routine.Current;
    }
    if (timer >= timeout) Debug.LogWarning("Coroutine timeout");
}
```

---

## 4. 反射与动态调用

```csharp
var method = typeof(Player).GetMethod("Jump");
method?.Invoke(playerInstance, null);
// 建议缓存 MethodInfo 提升性能
```

---

## 5. 内存池与对象复用

```csharp
public class GameObjectPool
{
    private Stack<GameObject> pool = new Stack<GameObject>();

    public GameObject Get()
    {
        return pool.Count > 0 ? pool.Pop() : InstantiateNew();
    }

    public void Release(GameObject obj)
    {
        pool.Push(obj);
        obj.SetActive(false);
    }
}
```

---

## 6. 异步任务与主线程同步

```csharp
using System.Threading.Tasks;

async Task LoadDataAsync()
{
    var data = await Task.Run(() => HeavyLoad());
    UnityMainThreadDispatcher.Enqueue(() => UpdateUI(data));
}
```

---

## 7 异步资源加载（AssetBundle）

```csharp
IEnumerator LoadAssetBundleAsync(string bundleUrl, string assetName)
{
    var bundleRequest = UnityEngine.Networking.UnityWebRequestAssetBundle.GetAssetBundle(bundleUrl);
    yield return bundleRequest.SendWebRequest();

    if (bundleRequest.result != UnityEngine.Networking.UnityWebRequest.Result.Success)
    {
        Debug.LogError($"Failed to load AssetBundle: {bundleRequest.error}");
        yield break;
    }

    AssetBundle bundle = DownloadHandlerAssetBundle.GetContent(bundleRequest);
    var assetLoadRequest = bundle.LoadAssetAsync<GameObject>(assetName);
    yield return assetLoadRequest;

    GameObject prefab = assetLoadRequest.asset as GameObject;
    if (prefab != null)
    {
        Instantiate(prefab);
    }
    else
    {
        Debug.LogError($"Asset {assetName} not found in bundle.");
    }

    bundle.Unload(false);
}
```

---

## 8. 自定义序列化

```csharp
[Serializable]
public class SaveData
{
    public int score;
    public string playerName;
}

string json = JsonUtility.ToJson(saveData);
var loadedData = JsonUtility.FromJson<SaveData>(json);
```

---

## 9. 委托链与事件广播优化

```csharp
var handler = OnDamage;
if (handler != null) handler.Invoke();
```

---

## 10. Lambda 表达式与 LINQ 性能优化

```csharp
// 简洁但注意频繁调用产生GC
var alive = enemies.Where(e => e.IsAlive).ToList();
```

---

## 11. 结构体使用与装箱避免

```csharp
public struct Vector3
{
    public float x, y, z;
}

// 使用 in 修饰按只读引用传参，避免大结构体拷贝（装箱发生在转为 object/接口时，与 in 无关）
void Process(in Vector3 vec) { }
```

---

## 12. 自定义属性(Attribute)和反射

```csharp
[AttributeUsage(AttributeTargets.Class)]
public class MyAttribute : Attribute
{
    public string Info { get; }
    public MyAttribute(string info) { Info = info; }
}

[MyAttribute("Test Class")]
public class Test {}
```

---

## 13. 自定义编辑器扩展

```csharp
#if UNITY_EDITOR
[CustomEditor(typeof(MyComponent))]
public class MyComponentEditor : Editor
{
    public override void OnInspectorGUI()
    {
        DrawDefaultInspector();
        if (GUILayout.Button("Reset"))
            ((MyComponent)target).Reset();
    }
}
#endif
```

---

## 14. 脚本执行顺序控制

```csharp
[DefaultExecutionOrder(-100)]
public class EarlyInit : MonoBehaviour
{
    void Awake() { Debug.Log("早期执行"); }
}
```

---

## 15. 接口与设计模式应用

```csharp
public interface IDamageable
{
    void TakeDamage(int amount);
}

public class Enemy : IDamageable
{
    public void TakeDamage(int amount) { /* 受伤逻辑 */ }
}
```

---

## 16. 事件系统与消息总线设计

```csharp
public class MessageBus
{
    private Dictionary<Type, Action<object>> listeners = new();

    public void Subscribe<T>(Action<T> callback)
    {
        var type = typeof(T);
        if (!listeners.ContainsKey(type)) listeners[type] = obj => { };
        listeners[type] += obj => callback((T)obj);
    }

    public void Publish<T>(T message)
    {
        var type = typeof(T);
        listeners.TryGetValue(type, out var action);
        action?.Invoke(message);
    }
}
```

---

## 17. 非托管代码调用(P/Invoke)

```csharp
[DllImport("kernel32.dll")]
static extern void Beep(uint freq, uint duration);

void PlayBeep()
{
    Beep(750, 300);
}
```

---

## 18. 属性绑定与数据驱动

```csharp
public class PlayerData : INotifyPropertyChanged
{
    private int health;
    public int Health
    {
        get => health;
        set
        {
            if (health != value)
            {
                health = value;
                PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Health)));
            }
        }
    }
    public event PropertyChangedEventHandler PropertyChanged;
}
```

---

## 19. 表达式树基础应用

```csharp
Expression<Func<int, bool>> expr = x => x > 10;
var func = expr.Compile();
bool result = func(15);
```

---

## 20. 自定义序列化接口实现

```csharp
public interface ISerializable
{
    string Serialize();
    void Deserialize(string data);
}

public class PlayerData : ISerializable
{
    public int Score;
    public string Name;

    public string Serialize() => JsonUtility.ToJson(this);
    public void Deserialize(string data)
    {
        JsonUtility.FromJsonOverwrite(data, this);
    }
}
```
