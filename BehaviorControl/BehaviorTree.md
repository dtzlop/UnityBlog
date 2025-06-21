# 🌲 Unity 行为树（Behavior Tree）深入讲解

> 行为树是一种用于**建模复杂 AI 决策逻辑**的树状结构，比 FSM 更灵活，常用于敌人、NPC、Boss 等角色的智能行为控制。

---

## 🎯 一、什么是行为树？

行为树是由**节点（Node）组成的决策结构**，通过**组合逻辑**实现复杂的判断和行为链。

### ✅ 特性：

- 树结构（层级清晰）
- 数据驱动
- 可视化工具支持强（Unity 中常配合插件使用）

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
