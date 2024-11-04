## Unity 中的 MVC 模式

### 1. MVC 模式概述

**MVC**（Model-View-Controller）是一种将应用程序分为三个主要组件的设计模式，旨在分离关注点，提高代码的可维护性和可扩展性。

- **模型（Model）**：管理游戏的数据和业务逻辑。
- **视图（View）**：负责显示用户界面，更新 UI。
- **控制器（Controller）**：处理用户输入，更新模型并通知视图。

### 2. 在 Unity 中的实现步骤

#### 1. 创建模型（Model）

模型类负责管理游戏状态，例如玩家的生命值和得分。

```csharp
public class PlayerModel
{
    // 玩家生命值，默认为100
    public int Health { get; set; } = 100;

    // 玩家得分，默认为0
    public int Score { get; set; } = 0;

    // 扣除生命值的方法
    public void TakeDamage(int damage)
    {
        Health -= damage;
        // 确保生命值不低于0
        if (Health < 0) Health = 0;
    }

    // 增加得分的方法
    public void AddScore(int points)
    {
        Score += points;
    }
}
2. 创建视图（View）
视图类负责更新 UI。可以通过 Unity 的 UI 组件实现。

csharp

public class HealthView : MonoBehaviour
{
    public Text healthText; // UI 文本组件，用于显示生命值

    // 更新生命值显示的方法
    public void UpdateHealthDisplay(int health)
    {
        healthText.text = "Health: " + health; // 更新文本内容
    }
}

public class ScoreView : MonoBehaviour
{
    public Text scoreText; // UI 文本组件，用于显示得分

    // 更新得分显示的方法
    public void UpdateScoreDisplay(int score)
    {
        scoreText.text = "Score: " + score; // 更新文本内容
    }
}
3. 创建控制器（Controller）
控制器类负责处理用户输入并管理模型与视图的交互。

csharp

public class GameController : MonoBehaviour
{
    private PlayerModel playerModel; // 玩家模型
    private HealthView healthView; // 生命值视图
    private ScoreView scoreView; // 得分视图

    // 游戏开始时初始化模型和视图
    private void Start()
    {
        playerModel = new PlayerModel(); // 创建玩家模型
        healthView = FindObjectOfType<HealthView>(); // 获取生命值视图
        scoreView = FindObjectOfType<ScoreView>(); // 获取得分视图

        UpdateUI(); // 初始化 UI 显示
    }

    // 更新 UI 显示的方法
    private void UpdateUI()
    {
        healthView.UpdateHealthDisplay(playerModel.Health); // 更新生命值
        scoreView.UpdateScoreDisplay(playerModel.Score); // 更新得分
    }

    // 玩家受到伤害
    public void TakeDamage(int damage)
    {
        playerModel.TakeDamage(damage); // 更新模型生命值
        UpdateUI(); // 更新 UI 显示
    }

    // 玩家得分
    public void AddScore(int points)
    {
        playerModel.AddScore(points); // 更新模型得分
        UpdateUI(); // 更新 UI 显示
    }
}```
