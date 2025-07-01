# 🔁 Unity FSM（有限状态机）概述

## 🎯 一、特点

**FSM = 状态（State） + 过渡（Transition）**

> 对象在任意时刻**只处于一个状态**，根据条件切换到其他状态。

---

### ✅ 示例：敌人 AI 行为 FSM

| 状态         | 说明                          |
|--------------|-------------------------------|
| Idle         | 待机状态                      |
| Patrol       | 巡逻状态                      |
| Chase        | 追击目标                      |
| Attack       | 攻击状态                      |
| Dead         | 死亡状态                      |

过渡条件：

```text
Idle ➝ 发现目标 ➝ Chase
Chase ➝ 距离过近 ➝ Attack
Attack ➝ 血量为 0 ➝ Dead
```

---

## 🧠 二、FSM 基本结构

```csharp
public interface IState {
    void OnEnter();
    void OnUpdate();
    void OnExit();
}
```

```csharp
public class StateMachine {
    private IState currentState;

    public void ChangeState(IState newState) {
        currentState?.OnExit();
        currentState = newState;
        currentState?.OnEnter();
    }

    public void Update() {
        currentState?.OnUpdate();
    }
}
```

### ✅ 使用示例：

```csharp
stateMachine.ChangeState(new IdleState());
stateMachine.Update();
```

---
 








# 🌲 Unity 行为树（Behavior Tree）概述

---

## 🎯 一、特点？

行为树是由**节点（Node）组成的决策结构**，通过**组合逻辑**实现复杂的判断和行为链。

### ✅ 特性：

- 树结构（层级清晰）
- 数据驱动


---

## 🧩 二、行为树基本节点类型

### 1. **行为节点（Action / Leaf）**
实际执行某个动作（如移动、攻击、播放动画）。

```text
[MoveToTarget]
```

---

### 2. **组合节点（Composite）**

控制子节点执行顺序或选择逻辑。

| 类型       | 功能描述                                   |
|------------|--------------------------------------------|
| Sequence   | 按顺序执行，任意失败则终止返回失败         |
| Selector   | 按顺序尝试，任一成功则返回成功             |
| Parallel   | 同时运行多个子节点                         |

---

### 3. **装饰节点（Decorator）**

修改子节点的行为，比如：

| 类型          | 功能                                      |
|---------------|-------------------------------------------|
| Inverter      | 取反子节点结果（成功变失败，反之亦然）    |
| Repeater      | 重复运行子节点                            |
| UntilSuccess  | 一直重复直到成功                          |

---

### 4. **条件节点（Condition）**

判断是否进入某个逻辑分支（类似 if）

```text
[IsTargetVisible?]
```

---

## 📊 三、执行流程示意图

```text
[Selector]
 ├── [Condition: InAttackRange?]
 ├── [Action: Attack]
 └── [Action: MoveToTarget]
```

执行顺序：

- 如果在攻击范围内，就攻击；
- 否则尝试靠近目标。

---

## 💡 四、行为树实战示例

```text
[Sequence]
 ├── [Condition: HasTarget]
 ├── [Selector]
 │    ├── [Condition: InAttackRange]
 │    ├── [Action: Attack]
 │    └── [Action: MoveToTarget]
 └── [Action: Idle]
```

逻辑说明：

- 有目标 → 选择“攻击或移动靠近”
- 如果都失败 → 进入待机状态

---

## ✅ FSM 与 行为树对比

| 项目        | FSM                              | 行为树（BT）                            |
|-------------|-----------------------------------|-----------------------------------------|
| 控制方式    | 状态驱动，单状态活动              | 节点组合，支持并行/装饰/中断            |
| 优点        | 简洁、高效、执行逻辑简单           | 灵活扩展、适合复杂 AI 行为建模          |
| 缺点        | 状态爆炸、难以拆分行为逻辑         | Tick 递归执行，性能需关注                |
| 推荐用途    | 技能流程、UI状态、简单角色切换     | 高智能敌人、Boss、NPC交互、AI系统       |




 
--- 
