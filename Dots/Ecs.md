# 🧬 Unity ECS（Entity Component System）指南

`ECS` 是 Unity DOTS 的核心模块，专为数据导向架构设计，用于高性能管理成千上万实体。

---

## ✅ 核心理念

- **Entity（实体）**：代表世界中的唯一对象（如玩家、NPC、粒子等）。
- **Component（组件）**：仅包含数据，无逻辑（如 Position、Health）。
- **System（系统）**：定义逻辑处理过程，对特定组件的实体进行操作。

---

## 🧠 与 GameObject 架构对比

| 项目            | GameObject / MonoBehaviour | ECS（DOTS）            |
|------------------|----------------------------|-------------------------|
| 内存布局         | 离散，GC 压力大             | 连续，缓存友好         |
| 组件逻辑         | 耦合强，类逻辑混杂           | 分离（数据 + 逻辑）    |
| 可扩展性         | 不易扩展，大量对象易卡顿     | 可线性扩展至 10 万级   |
| 性能表现         | 动态分配频繁，效率低         | SIMD + JobSystem + Burst |

---

## 🧩 基础组成

### 1️⃣ Entity（实体）

通过 `EntityManager` 创建或销毁，代表一个游戏单位。

```csharp
EntityManager entityManager = World.DefaultGameObjectInjectionWorld.EntityManager;

EntityArchetype archetype = entityManager.CreateArchetype(
    typeof(Translation),
    typeof(Velocity)
);

Entity e = entityManager.CreateEntity(archetype);
```

---

### 2️⃣ Component（组件）

只包含纯数据（结构体），必须是 `IComponentData`：

```csharp
public struct Velocity : IComponentData
{
    public float3 value;
}
```

---

### 3️⃣ System（系统）

系统执行逻辑，查询特定组件组合的实体并处理：

```csharp
public partial class MoveSystem : SystemBase
{
    protected override void OnUpdate()
    {
        float delta = SystemAPI.Time.DeltaTime;

        Entities
            .ForEach((ref Translation pos, in Velocity vel) =>
            {
                pos.Value += vel.value * delta;
            }).ScheduleParallel();
    }
}
```

---

## 🔁 组件类型概览

| 类型                  | 接口                  | 用法示例                       |
|-----------------------|-----------------------|--------------------------------|
| 普通数据组件          | `IComponentData`      | Position、Health               |
| 标记组件（Tag）       | `IComponentData`      | struct IsEnemy : IComponentData {} |
| 共享组件（少用）      | `ISharedComponentData`| 分组渲染、物理材质共享         |
| 缓冲区组件            | `IBufferElementData`  | 存储列表，如路径点、背包物品   |

---

## 🔍 实体查询（EntityQuery）

用于高效筛选实体集：

```csharp
EntityQuery query = GetEntityQuery(
    ComponentType.ReadOnly<Translation>(),
    ComponentType.ReadWrite<Velocity>()
);

var count = query.CalculateEntityCount();
```

---

## 🛠️ 创建实体方法

### 1️⃣ 使用 Archetype 创建批量实体

```csharp
EntityArchetype archetype = entityManager.CreateArchetype(
    typeof(Translation), typeof(Velocity)
);

NativeArray<Entity> entities = new NativeArray<Entity>(10000, Allocator.Temp);
entityManager.CreateEntity(archetype, entities);
```

### 2️⃣ 使用 EntityCommandBuffer（推荐用于并行 Job）

```csharp
var ecb = new EntityCommandBuffer(Allocator.Temp);

Entity e = ecb.CreateEntity();
ecb.AddComponent(e, new Translation { Value = float3.zero });
ecb.AddComponent(e, new Velocity { value = new float3(0,1,0) });

ecb.Playback(EntityManager);
ecb.Dispose();
```

---

## 🎮 渲染支持（Entities.Graphics）

通过 Hybrid Renderer V2 支持 GPU 实体渲染：

```csharp
[MaterialProperty("_Color")]
public struct ColorComponent : IComponentData
{
    public float4 Value;
}
```

确保使用 DOTS Compatible Shader（URP + Shader Graph）

---

## 📈 性能优势（真实场景）

| 操作                         | GameObject       | ECS 实现       |
|------------------------------|------------------|----------------|
| 创建 10000 NPC               | ~500ms           | ~5ms           |
| 获取 1 个组件                | GetComponent<>   | EntityQuery    |
| AI 更新（状态切换）         | 多个脚本判断      | 一条数据筛选    |
| 内存使用（10K float3）      | ~12MB            | ~120KB         |


---

## 📚 推荐学习资源

- [Entities 官方文档](https://docs.unity3d.com/Packages/com.unity.entities@latest/)
- [DOTS Samples on GitHub](https://github.com/Unity-Technologies/EntityComponentSystemSamples)
- [Unity Learn - DOTS](https://learn.unity.com/)

---

🎯 *ECS 是构建高性能、数据导向游戏逻辑的核心机制，配合 JobSystem 和 Burst，适合万人同屏、高频逻辑、模拟系统等。*
