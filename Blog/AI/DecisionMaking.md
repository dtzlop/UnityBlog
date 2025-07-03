# Unity  游戏战斗 AI 深入讲解 —— FSM 状态机、行为树、权重 AI

---

## 1. FSM（有限状态机）状态机 深入解析

### 原理与结构
- FSM 由一组**状态（State）**和**状态转换（Transition）**组成。
- 任何时刻角色只处于一个状态，状态之间通过事件或条件触发转换。
- 通常每个状态定义进入（Enter）、执行（Update）、退出（Exit）三部分逻辑。

### 具体设计要点
- **状态设计粒度**：状态不宜过细也不宜过粗，细到动画动作级别会导致状态爆炸，粗到包含多种行为会增加逻辑复杂度。
- **转换条件管理**：转换触发事件应清晰，避免多个状态间复杂交叉切换造成难以维护。
- **状态封装**：每个状态应封装自身行为，状态内部逻辑尽量独立。

### Unity 中实践
- 通常以`enum`或`class`表示状态。
- 可以使用 `switch-case` 或状态类继承接口 `IState` 进行状态切换。
- 结合 `Animator` 进行动画切换，状态机控制逻辑与动画同步。

### 典型示例
```csharp
public enum HeroState { Idle, Move, Attack, Skill, Dead }

public class HeroFSM {
    private HeroState currentState;

    public void Update() {
        switch (currentState) {
            case HeroState.Idle:
                CheckTransitionToMoveOrAttack();
                break;
            case HeroState.Move:
                MoveLogic();
                break;
            case HeroState.Attack:
                AttackLogic();
                break;
            // ```
        }
    }

    void ChangeState(HeroState newState) {
        ExitState(currentState);
        currentState = newState;
        EnterState(newState);
    }
}
```

---

## 2. 行为树（Behavior Tree） 深入解析

### 设计思想
- 行为树通过树形结构把复杂的 AI 行为拆分成多个节点。
- 节点类型主要有：
  - **Selector（选择器）**：尝试每个子节点，直到一个成功。
  - **Sequence（序列）**：顺序执行所有子节点，若有一个失败则整个失败。
  - **Decorator（装饰节点）**：对子节点行为进行包装，比如条件判断、循环执行等。
  - **Leaf Nodes（叶节点）**：执行具体动作或判断条件。

### 行为树的执行流程
- 从根节点开始遍历，节点根据类型执行子节点。
- 节点返回三种状态：成功（Success）、失败（Failure）、进行中（Running）。
- 通过这些返回状态控制流程，动态调整行为执行。

### Unity 实现建议
- 节点设计成类或结构体，统一接口，比如 `Tick()` 返回状态。
- 使用黑板（Blackboard）共享数据，如敌人位置、血量等。
- 支持节点复用，行为树编辑器辅助设计和调试（例如开源行为树插件 NodeCanvas、Behavior Designer）。

### 典型示例节点伪码
```csharp
public enum NodeState { Success, Failure, Running }

public abstract class BTNode {
    public abstract NodeState Tick();
}

public class Selector : BTNode {
    private List<BTNode> children;
    public override NodeState Tick() {
        foreach (var child in children) {
            var result = child.Tick();
            if (result == NodeState.Success) return NodeState.Success;
            if (result == NodeState.Running) return NodeState.Running;
        }
        return NodeState.Failure;
    }
}
```

### 行为树的应用
- **技能释放判断**：优先判断致命控制技、逃生技，再判断普通攻击。
- **目标选择**：优先攻击当前威胁最大敌人。
- **移动策略**：靠近弱点、躲避技能、跟随队友。
- 适合复杂多层的 AI 行为决策，扩展性强。

---

## 3. 权重 AI 深入解析

### 基本思路
- 给所有可能的动作或策略赋予权重（通常是浮点数）。
- 根据当前环境、状态动态计算每个动作的权重。
- 最终通过比较权重值选择执行的动作。

### 权重计算细节
- 权重函数可根据血量比例、距离、敌我数量、技能冷却、战场态势等多个因素综合计算。
- 可以用线性加权、逻辑函数、甚至机器学习方法调优权重。
- 需要设计约束规则避免低概率但权重较高的动作导致不合理决策。

### 优缺点详解
- 权重法能产生更灵活和多样化的行为，但对权重设计和调试要求极高。
- 常配合行为树或 FSM 作为决策层输入来源。
- 权重动态调整可以模拟不同 AI “个性”或“难度”。

### 典型权重计算示例
```csharp
float EvaluateAttackWeight() {
    float weight = 0f;
    weight += (1 - hero.HealthPercent) * 50;  // 低血量攻击意愿降低
    weight += DistanceToEnemy() < 5 ? 30 : 0;  // 近距离优先攻击
    weight -= SkillOnCooldown() ? 20 : 0;     // 技能冷却降低权重
    return Mathf.Clamp(weight, 0, 100);
}
```

---

## 4. 适用场景总结与融合应用

### FSM
- **适用场景**：明确、离散的动作和状态控制，如基础移动、攻击、受击、死亡。
- **优点**：简单高效，适合资源受限设备或简单角色。
- **缺点**：难以维护复杂行为，状态爆炸严重。

### 行为树
- **适用场景**：中到大型 AI 复杂行为和决策。
- **优点**：灵活、结构化，便于扩展和调试。
- **缺点**：学习曲线较陡，运行时稍重。

### 权重 AI
- **适用场景**：高自由度和多策略权衡，如 MOBA 中多技能、多目标选择。
- **优点**：决策多样，行为自然。
- **缺点**：权重设计复杂，需要大量调试。

### 融合建议
- 以 FSM 管理基础动作和动画切换。
- 行为树处理高层决策和技能释放逻辑。
- 权重系统辅助行为树的条件判断和优先级排序。
- 通过黑板共享状态，三者组合确保灵活、稳定、可维护的 AI 系统。

---

## 5. 总结

| 技术       | 优点                                     | 缺点                                     | 典型应用                             | 运行位置       | 适合游戏类型             |
|------------|----------------------------------------|----------------------------------------|--------------------------------------|----------------|--------------------------|
| FSM        | 实现简单、性能优                        | 复杂行为扩展差，状态爆炸                 | 基础状态和动作管理                    | 客户端为主     | MMO、MOBA、动作类        |
| 行为树     | 结构清晰、扩展性强，适合复杂行为         | 调试复杂，性能开销稍大                    | 技能释放决策、目标选择、行为组合      | 客户端 + 服务器 | MOBA、ARPG、射击、策略    |
| 权重 AI    | 决策灵活，行为多样，动态权重调整         | 权重设计难，可能导致不合理决策            | 多因素综合决策，AI性格和策略调整      | 服务器为主     | MMO、卡牌、策略、沙盒     |

