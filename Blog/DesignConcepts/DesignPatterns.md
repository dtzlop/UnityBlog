| 设计模式            | 关键特征                              | Unity常用场景                           |
|:-------------------|:-------------------------------------|:----------------------------------------|
| 单例模式           | 全局唯一、统一访问                    | 游戏管理器、音频、配置                  |
| 工厂模式           | 解耦对象创建                          | 敌人/道具生成、动态UI                   |
| 观察者模式         | 事件驱动，解耦一对多响应              | UI自动更新、游戏事件广播                |
| 状态模式           | 行为状态分离，便于扩展                | AI/角色状态切换（行走、攻击等）         |
| 策略模式           | 行为算法可切换                        | 玩家技能、敌人AI多种策略                |
| 命令模式           | 请求封装，支持撤销重做                | 玩家输入处理、可撤销操作                |
| 对象池模式         | 对象复用，优化性能                    | 子弹、特效、敌人批量生成                |
| 装饰器模式         | 动态叠加功能                          | 装备系统、Buff、技能增强                |
| 中介者模式         | 统一管理多对象交互                    | UI组件协同、多人物体交互                |
| 组合模式           | 树结构、统一操作                      | UI层级、菜单、嵌套物体                  |

 ### 1. 单例模式（Singleton）

**说明**: 保证全局只有一个实例，适用于需要全局访问的系统。常用于 `GameManager`、音频管理、配置管理、网络管理等。

**代码示例**:

```csharp
public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    private void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
            DontDestroyOnLoad(gameObject); // 保持对象不销毁
        }
        else
        {
            Destroy(gameObject); // 保证只有一个实例
        }
    }
}
```

---

### 2. 工厂模式（Factory）

**说明**: 将对象的创建与使用解耦，动态实例化对象。

**代码示例**:

```csharp
public abstract class Enemy
{
    public abstract void Attack();
}

public class Goblin : Enemy
{
    public override void Attack()
    {
        Debug.Log("Goblin attacks!");
    }
}

public class Orc : Enemy
{
    public override void Attack()
    {
        Debug.Log("Orc attacks!");
    }
}

public class EnemyFactory
{
    public static Enemy CreateEnemy(string type)
    {
        switch (type)
        {
            case "Goblin":
                return new Goblin();
            case "Orc":
                return new Orc();
            default:
                return null;
        }
    }
}
```

---

### 3. 观察者模式（Observer）

**说明**: 当对象状态变化时，自动通知所有依赖的对象。通常用于UI更新、事件通知等。

**代码示例**:

```csharp
public class PlayerHealth : MonoBehaviour
{
    public delegate void HealthChanged(int newHealth);
    public static event HealthChanged OnHealthChanged;

    private int health = 100;

    public void TakeDamage(int amount)
    {
        health -= amount;
        OnHealthChanged?.Invoke(health); // 通知所有监听者
    }
}

public class UIHealthBar : MonoBehaviour
{
    private void OnEnable()
    {
        PlayerHealth.OnHealthChanged += UpdateHealthBar;
    }

    private void OnDisable()
    {
        PlayerHealth.OnHealthChanged -= UpdateHealthBar;
    }

    private void UpdateHealthBar(int newHealth)
    {
        Debug.Log("Health updated: " + newHealth);
    }
}
```

---

### 4. 状态模式（State）

**说明**: 允许一个对象在其内部状态改变时改变其行为，通常用于有限状态机（FSM）。

**代码示例**:

```csharp
public interface IState
{
    void Enter();
    void Execute();
    void Exit();
}

public class IdleState : IState
{
    public void Enter() { Debug.Log("Entering Idle State"); }
    public void Execute() { Debug.Log("Idle..."); }
    public void Exit() { Debug.Log("Exiting Idle State"); }
}

public class WalkState : IState
{
    public void Enter() { Debug.Log("Entering Walk State"); }
    public void Execute() { Debug.Log("Walking..."); }
    public void Exit() { Debug.Log("Exiting Walk State"); }
}

public class PlayerStateMachine
{
    private IState currentState;

    public void ChangeState(IState newState)
    {
        currentState?.Exit();
        currentState = newState;
        currentState.Enter();
    }

    public void Update()
    {
        currentState?.Execute();
    }
}
```

---

### 5. 策略模式（Strategy）

**说明**: 定义一系列算法，并将它们封装起来，使它们可以相互替换。

**代码示例**:

```csharp
public interface IDamageStrategy
{
    void CalculateDamage();
}

public class FireDamage : IDamageStrategy
{
    public void CalculateDamage()
    {
        Debug.Log("Calculating Fire Damage");
    }
}

public class IceDamage : IDamageStrategy
{
    public void CalculateDamage()
    {
        Debug.Log("Calculating Ice Damage");
    }
}

public class Character
{
    private IDamageStrategy damageStrategy;

    public void SetDamageStrategy(IDamageStrategy strategy)
    {
        damageStrategy = strategy;
    }

    public void ApplyDamage()
    {
        damageStrategy.CalculateDamage();
    }
}
```

---

### 6. 命令模式（Command）

**说明**: 将请求封装为对象，可以支持撤销、重做。

**代码示例**:

```csharp
public interface ICommand
{
    void Execute();
    void Undo();
}

public class MoveCommand : ICommand
{
    private Vector3 position;
    private Vector3 previousPosition;
    private Transform player;

    public MoveCommand(Transform player, Vector3 position)
    {
        this.player = player;
        this.position = position;
    }

    public void Execute()
    {
        previousPosition = player.position;
        player.position = position;
    }

    public void Undo() => player.position = previousPosition; // 撤销
}

public class InputHandler : MonoBehaviour
{
    private ICommand lastCommand;

    public void ExecuteCommand(ICommand command)
    {
        command.Execute();
        lastCommand = command;
    }

    public void UndoCommand()
    {
        lastCommand?.Undo();
    }
}
```

---

### 7. 对象池模式（Object Pooling）

**说明**: 复用频繁创建和销毁的对象，减少内存分配和垃圾回收。

**代码示例**:

```csharp
public class ObjectPool<T> where T : new()
{
    private List<T> pool = new List<T>();

    public T GetObject()
    {
        if (pool.Count > 0)
        {
            T obj = pool[pool.Count - 1];
            pool.RemoveAt(pool.Count - 1);
            return obj;
        }
        return new T(); // 创建新对象
    }

    public void ReturnObject(T obj)
    {
        pool.Add(obj); // 将对象返回池中
    }
}

public class Bullet
{
    public void Fire() { Debug.Log("Bullet fired!"); }
}

public class GameManager : MonoBehaviour
{
    private ObjectPool<Bullet> bulletPool = new ObjectPool<Bullet>();

    public void FireBullet()
    {
        Bullet bullet = bulletPool.GetObject();
        bullet.Fire();
        bulletPool.ReturnObject(bullet);
    }
}
```

---

### 8. 装饰器模式（Decorator）

**说明**: 动态为对象添加新功能，而无需修改原对象。

**代码示例**:

```csharp
public interface ICharacter
{
    void Attack();
}

public class BasicCharacter : ICharacter
{
    public void Attack() { Debug.Log("Basic Attack!"); }
}

public class CharacterWithFireBuff : ICharacter
{
    private ICharacter character;

    public CharacterWithFireBuff(ICharacter character)
    {
        this.character = character;
    }

    public void Attack()
    {
        character.Attack();
        Debug.Log("Fire Buff applied!");
    }
}
```

---

### 9. 中介者模式（Mediator）

**说明**: 通过一个中介者对象来协调各个对象之间的交互。

**代码示例**:

```csharp
public interface IChatRoom
{
    void SendMessage(string message, User user);
    void AddUser(User user);
}

public class ChatRoom : IChatRoom
{
    private List<User> users = new List<User>();

    public void AddUser(User user)
    {
        users.Add(user);
    }

    public void SendMessage(string message, User user)
    {
        foreach (var u in users)
        {
            if (u != user)
            {
                u.ReceiveMessage(message);
            }
        }
    }
}

public class User
{
    private IChatRoom chatRoom;
    public string Name { get; }

    public User(string name, IChatRoom chatRoom)
    {
        Name = name;
        this.chatRoom = chatRoom;
        chatRoom.AddUser(this);
    }

    public void SendMessage(string message)
    {
        chatRoom.SendMessage(message, this);
    }

    public void ReceiveMessage(string message)
    {
        Debug.Log($"{Name} received: {message}");
    }
}
```

---

### 10. 组合模式（Composite）

**说明**: 允许将对象组合成树形结构来表示部分-整体层次结构。

**代码示例**:

```csharp
public interface IComponent
{
    void Display();
}

public class Leaf : IComponent
{
    public void Display() { Debug.Log("Leaf Displayed!"); }
}

public class Composite : IComponent
{
    private List<IComponent> children = new List<IComponent>();

    public void Add(IComponent component)
    {
        children.Add(component);
    }

    public void Display()
    {
        foreach (var child in children)
        {
            child.Display();
        }
    }
}
```

---
 
