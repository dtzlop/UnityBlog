## Unity 中的 MVC、MVP 和 MVVM 架构模式

在 Unity 游戏开发中，采用合适的架构模式能够提高代码的可维护性和扩展性。**MVC**、**MVP** 和 **MVVM** 是三种常见的架构模式，分别适用于不同的开发场景。以下将详细介绍它们的原理、应用场景及在 Unity 中的实现。

---

## 1. MVC 模式（Model-View-Controller）

### 原理

**MVC**（Model-View-Controller）模式将应用程序分为三部分：**模型（Model）**、**视图（View）** 和 **控制器（Controller）**。它的目的是将数据逻辑、业务逻辑和 UI 分离，提升代码的模块化。

- **模型（Model）**：负责管理数据和业务逻辑。例如，玩家的生命值、得分等都由模型管理。
- **视图（View）**：负责显示数据的用户界面。视图直接与 Unity 的 UI 系统结合，例如 `Canvas`、`Text` 和 `Button` 等 UI 组件。
- **控制器（Controller）**：作为视图和模型的中介，控制用户输入和业务逻辑。控制器接受用户的输入，更新模型数据，并通知视图刷新显示。

### 在 Unity 中的实现

在 Unity 中，实现 MVC 模式可以按照以下步骤进行：

1. **Model**：创建一个用于存储和管理游戏数据的类，如玩家生命值等。
2. **View**：使用 Unity 的 UI 组件来构建用户界面，并编写更新 UI 的方法。
3. **Controller**：处理输入逻辑，更新 `Model` 数据，并调用 `View` 来刷新显示。

### 示例代码

```csharp
// Model: Player Model
public class PlayerModel
{
    public int Health { get; set; } = 100;
}

// View: Health Display
public class HealthView : MonoBehaviour
{
    public Text healthText;

    public void UpdateHealthDisplay(int health)
    {
        healthText.text = "Health: " + health;
    }
}

// Controller: Game Controller
public class GameController : MonoBehaviour
{
    private PlayerModel playerModel;
    private HealthView healthView;

    private void Start()
    {
        playerModel = new PlayerModel();
        healthView = FindObjectOfType<HealthView>();

        healthView.UpdateHealthDisplay(playerModel.Health);
    }

    public void TakeDamage(int damage)
    {
        playerModel.Health -= damage;
        healthView.UpdateHealthDisplay(playerModel.Health);
    }
}









## 2. MVP 模式（Model-View-Presenter）

### 原理

**MVP**（Model-View-Presenter）模式将应用程序划分为 **Model**、**View** 和 **Presenter** 三部分。它的设计思想是通过 `Presenter` 进一步解耦 `View` 和 `Model`，从而提升测试性和维护性。

- **模型（Model）**：与 MVC 中的 Model 类似，负责管理数据和业务逻辑。
- **视图（View）**：显示用户界面，并且需要实现 View 接口，以便与 Presenter 解耦。
- **展示者（Presenter）**：接收用户输入并更新 Model 数据，处理完后通过接口更新 View。

### 在 Unity 中的实现

在 Unity 中，MVP 模式实现的关键在于：

1. **Model**：负责数据管理和逻辑。
2. **View**：实现 View 接口，用于更新 UI。
3. **Presenter**：控制业务逻辑，更新 Model 数据，并通过接口来更新 View。

### 示例代码

```csharp
// Model: Player Model
public class PlayerModel
{
    public int Health { get; set; } = 100;
}

// View Interface: Health View
public interface IHealthView
{
    void UpdateHealthDisplay(int health);
}

// View: Health Display
public class HealthView : MonoBehaviour, IHealthView
{
    public Text healthText;

    public void UpdateHealthDisplay(int health)
    {
        healthText.text = "Health: " + health;
    }
}

// Presenter: Game Presenter
public class GamePresenter
{
    private PlayerModel playerModel;
    private IHealthView healthView;

    public GamePresenter(IHealthView view)
    {
        healthView = view;
        playerModel = new PlayerModel();
        UpdateView();
    }

    public void TakeDamage(int damage)
    {
        playerModel.Health -= damage;
        UpdateView();
    }

    private void UpdateView()
    {
        healthView.UpdateHealthDisplay(playerModel.Health);
    }
}
