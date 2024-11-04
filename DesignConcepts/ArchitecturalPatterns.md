# MVC（Model-View-Controller）设计模式

## 概述

MVC 是一种游戏UI架构模式，用于分离应用程序的关心点。它将应用程序分为三个核心组件：模型、视图和控制器。每个组件都有明确的职责，从而提高代码的可维护性和可扩展性。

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



# MVP（Model-View-Presenter）设计模式

## 概述

MVP 是一种游戏UI架构模式，旨在分离用户界面逻辑与业务逻辑。MVP 模式通常用于 GUI 应用程序，特别是在需要保持界面响应性和可测试性的情况下。与 MVC 类似，MVP 也将应用程序分为三个主要组件：模型、视图和呈现者。

## 组件详解

### 1. 模型（Model）

模型与 MVC 中的模型类似，负责管理应用程序的数据和业务逻辑。

- **数据管理**：负责数据的 CRUD 操作。
- **业务逻辑**：实现应用程序的核心业务规则。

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

视图负责展示模型数据，但在 MVP 中，视图通常更为被动。它通过接口与呈现者进行通信，不直接处理业务逻辑。

数据展示：将数据以用户友好的方式呈现。
用户输入：将用户的输入传递给呈现者。
示例：

```csharp
复制代码
public interface IPlayerView {
    void UpdateView(int health, int score);
    void SetPresenter(PlayerPresenter presenter);
}

public class PlayerView : MonoBehaviour, IPlayerView {
    public Text healthText;
    public Text scoreText;
    private PlayerPresenter presenter;

    public void UpdateView(int health, int score) {
        healthText.text = $"Health: {health}";
        scoreText.text = $"Score: {score}";
    }

    public void SetPresenter(PlayerPresenter presenter) {
        this.presenter = presenter;
    }

    // 可以添加用户输入处理
}
```
### 3. 呈现者（Presenter）

呈现者是 MVP 模式中的核心组件，负责处理所有业务逻辑。它接收来自视图的用户输入，更新模型，并更新视图。

用户输入处理：从视图获取输入，更新模型。
更新视图：在模型状态变化后，通知视图更新。
示例：

```csharp
复制代码
public class PlayerPresenter {
    private IPlayerView view;
    private PlayerModel model;

    public PlayerPresenter(IPlayerView view) {
        this.view = view;
        this.model = new PlayerModel();
        this.view.SetPresenter(this);
        UpdateView();
    }

    public void TakeDamage(int amount) {
        model.TakeDamage(amount);
        UpdateView();
    }

    public void AddScore(int points) {
        model.AddScore(points);
        UpdateView();
    }

    private void UpdateView() {
        view.UpdateView(model.Health, model.Score);
    }
}
```
### 优势
- **清晰的分离：MVP 明确分离视图和业务逻辑，增强代码可测试性。**
- **可测试性：可以轻松地对呈现者进行单元测试，因为它不依赖于具体的视图实现。**
- **灵活性：视图可以独立于业务逻辑进行变化，便于用户界面的设计和改进。**

  
## 2. 主要区别

| 特性               | MVC                                      | MVP                                      |
|--------------------|------------------------------------------|------------------------------------------|
| 视图与控制器的关系 | 视图直接与控制器交互                     | 视图通过呈现者与模型交互                |
| 用户输入处理      | 控制器处理用户输入                       | 呈现者处理用户输入                       |
| 视图更新方式      | 控制器直接更新视图                       | 呈现者负责更新视图                       |
| 测试              | 测试控制器较为复杂                       | 提升了可测试性，容易测试呈现者         |
| 适用场景          | 适合于 Web 应用和简单的桌面应用         | 适合于复杂的用户交互和更强的解耦需求    |

