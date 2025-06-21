# 🔁 Unity FSM（有限状态机）深入讲解

> FSM（Finite State Machine，有限状态机）是一种常用的状态控制结构，广泛应用于游戏开发中的角色行为、AI、技能系统、战斗流程等场景。

---

## 🎯 一、什么是 FSM？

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

## 🔀 三、FSM 架构形式对比

| 架构方式         | 说明                                | 优点                     | 缺点                       |
|------------------|-------------------------------------|--------------------------|----------------------------|
| 简单 if-else     | 每帧判断状态逻辑                    | 快速、易上手             | 难扩展，耦合严重           |
| 接口+状态类      | 每个状态一个类，实现接口            | 解耦清晰，便于维护       | 状态类增多，复杂度提升     |
| 状态图配置       | ScriptableObject 或可视化编辑工具   | 灵活配置，数据驱动       | 需要自定义工具支持         |

---

## 🧰 四、状态管理技巧

### ✅ 状态切换检查

避免重复切入当前状态：

```csharp
if (newState == currentState) return;
```

### ✅ 状态重入（ReEnter）

某些 FSM 允许在相同状态中“重入”逻辑，如播放动画或重置状态机：

```csharp
if (newState == currentState) {
    currentState?.OnReEnter();
    return;
}
```

---

## ⚔️ 五、实战示例：敌人 FSM 状态系统

### 1. 定义接口和状态基类：

```csharp
public abstract class EnemyState : IState {
    protected EnemyController enemy;
    public EnemyState(EnemyController e) => enemy = e;
    public virtual void OnEnter() { }
    public virtual void OnUpdate() { }
    public virtual void OnExit() { }
}
```

### 2. 编写各个状态：

```csharp
public class IdleState : EnemyState {
    public IdleState(EnemyController e) : base(e) { }
    public override void OnEnter() {
        enemy.PlayAnim("Idle");
    }
    public override void OnUpdate() {
        if (enemy.SeeTarget())
            enemy.ChangeState(new ChaseState(enemy));
    }
}
```

```csharp
public class ChaseState : EnemyState {
    public ChaseState(EnemyController e) : base(e) { }
    public override void OnUpdate() {
        enemy.MoveTo(enemy.target.position);
        if (enemy.IsInAttackRange())
            enemy.ChangeState(new AttackState(enemy));
    }
}
```
