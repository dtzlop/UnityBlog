# MVC（Model-View-Controller）设计模式

## 概述

MVC 是一种软件架构模式，用于分离应用程序的关心点。它将应用程序分为三个核心组件：模型、视图和控制器。每个组件都有明确的职责，从而提高代码的可维护性和可扩展性。

## 组件详解

### 1. 模型（Model）

模型是应用程序的核心，负责管理数据和业务逻辑。它通常包括以下功能：

- **数据管理**：负责数据的创建、读取、更新和删除（CRUD）操作。
- **业务规则**：包含应用程序的业务逻辑，确保数据的有效性和一致性。
- **状态管理**：保存应用程序的状态，以便视图能够正确显示。

**示例**：

```csharp
public class PlayerModel {
    public int Health { get; set; }
    public int Score { get; set; }

    public PlayerModel() {
        Health = 100;
        Score = 0;
    }

    public void TakeDamage(int amount) {
        Health -= amount;
    }

    public void AddScore(int points) {
        Score += points;
    }
}
```


### 2. 视图（View）
视图负责呈现模型数据给用户。它关注用户界面（UI）的展示，不处理业务逻辑。视图应尽量保持简洁，关注于显示内容和用户交互。

数据展示：将模型数据以用户友好的方式呈现。
事件处理：响应用户输入，将其传递给控制器。
示例：

```csharp
复制代码
public class PlayerView : MonoBehaviour {
    public Text healthText;
    public Text scoreText;

    public void UpdateView(int health, int score) {
        healthText.text = $"Health: {health}";
        scoreText.text = $"Score: {score}";
    }
}
```


### 3. 控制器（Controller）
控制器作为模型和视图之间的中介，负责处理用户输入并更新模型和视图。它接收用户事件，更新模型状态，然后通知视图进行更新。

用户输入：接收并处理来自视图的用户输入。
更新模型：基于输入改变模型的状态。
更新视图：通知视图更新以反映模型的新状态。
示例：

```csharp
复制代码
public class PlayerController : MonoBehaviour {
    private PlayerModel model;
    private PlayerView view;

    void Start() {
        model = new PlayerModel();
        view = GetComponent<PlayerView>();
        view.UpdateView(model.Health, model.Score);
    }

    public void TakeDamage(int amount) {
        model.TakeDamage(amount);
        view.UpdateView(model.Health, model.Score);
    }

    public void AddScore(int points) {
        model.AddScore(points);
        view.UpdateView(model.Health, model.Score);
    }
}
```
### 优势
- **分离关注：MVC 明确分离数据、用户界面和控制逻辑，促进代码的组织和可读性。**

- **可重用性：模型、视图和控制器可以独立开发和测试，增强代码的重用性。**

- **可维护性：变更某一部分（如用户界面）不会影响其他部分，便于维护和扩展。**
