# 数据结构相关算法总结（Unity实战）

---

## 一、基础结构（C#常用）

### 1. 栈（Stack） / 队列（Queue）
- 状态回退、行为记录、技能冷却调度等

### 2. 字典（Dictionary）
- ID映射、状态查找（如：单位ID对应对象）

### 3. 哈希集（HashSet）
- 去重逻辑（如 AOE 不重复命中）

---

## 二、实战应用举例

| 数据结构      | 典型用途                               |
|---------------|----------------------------------------|
| List<T>       | 角色/子弹列表、技能池                  |
| Dictionary     | ID映射、配置查找、技能表                |
| Queue          | 技能释放顺序、任务队列、AI行动顺序      |
| Stack          | 状态撤销、UI控制                       |
| HashSet        | 碰撞判重、唯一逻辑验证                  |

---

## 三、进阶结构：优先队列（最小堆）

### 用途：调度排序、冷却优先、仇恨系统等

### 示例代码（简化版）：
```csharp
class Node : IComparable<Node>
{
    public float priority;
    public string name;

    public int CompareTo(Node other)
    {
        return priority.CompareTo(other.priority);
    }
}

SortedSet<Node> queue = new SortedSet<Node>();
queue.Add(new Node { priority = 1, name = "A" });
```

---

## 四、AI相关结构

- **黑板（Blackboard）**：AI共享状态，常结合 Dictionary 实现  
- **行为队列 / 栈**：技能指令管理  
- **冷却系统**：使用字典 + 时间戳 或 优先队列管理  

---

## 五、实战经验建议

- **List 不要边遍历边移除**，推荐：  
  `for (int i = list.Count - 1; i >= 0; i--)`  
- **HashSet.Contains() 比 List.Contains() 快得多**
- **Dictionary.ContainsKey() 查询前必做判断，避免抛异常**
