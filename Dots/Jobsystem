# 🧵 Unity Job System 全面指南（Markdown源码）

Unity Job System 是 Unity DOTS（Data-Oriented Tech Stack）中的基础模块，它将计算从主线程迁移至多个 Worker Thread，实现高性能并行计算。

---

## ✅ 核心优势总结

- **多核并行计算能力**  
  将原本在主线程执行的计算任务并行拆分，利用所有 CPU 核心资源。

- **主线程压力减轻**  
  将 NPC AI、路径计算、物理等逻辑异步化，保障 UI / 渲染等主线程内容顺畅。

- **线程安全且易用**  
  借助 `NativeArray`、`IJob` 接口设计，开发者无需自行处理线程同步与锁。

- **内存访问优化**  
  Job 数据通常以连续结构存储（如 NativeArray），缓存命中率高，迭代更快。

- **可组合调度系统**  
  支持依赖图、调度链、Job 分批等方式组合多个 Job 的执行。

---

## 🧱 Job System 核心结构图

```
[MonoBehaviour控制]
        ↓
[NativeArray 准备]
        ↓
[Job 定义 IJob/IJobParallelFor]
        ↓
[Schedule 调度并行执行]
        ↓
[Complete 等待执行完成]
```

---

## 🔨 常用 Job 接口一览

### `IJob`

适用于串行执行、轻量计算任务。

```csharp
public struct MyJob : IJob
{
    public NativeArray<float> result;

    public void Execute()
    {
        result[0] = math.sqrt(144f); // 结果为 12
    }
}
```

### `IJobParallelFor`

适用于数组级别的并行计算任务。

```csharp
public struct MyParallelJob : IJobParallelFor
{
    [ReadOnly] public NativeArray<float> input;
    public NativeArray<float> output;

    public void Execute(int index)
    {
        output[index] = math.sin(input[index]);
    }
}
```

---

## ⚙️ Job 调度与执行

```csharp
void Start()
{
    NativeArray<float> input = new NativeArray<float>(1000, Allocator.TempJob);
    NativeArray<float> output = new NativeArray<float>(1000, Allocator.TempJob);

    var job = new MyParallelJob
    {
        input = input,
        output = output
    };

    JobHandle handle = job.Schedule(input.Length, 64); // 64 表示 batchSize
    handle.Complete(); // 等待 Job 完成

    Debug.Log(output[0]);

    input.Dispose();
    output.Dispose();
}
```

---

## ⛓️ Job 调度依赖链

多个 Job 可以通过 `Schedule(JobHandle dependency)` 指定执行顺序：

```csharp
JobHandle handle1 = job1.Schedule();
JobHandle handle2 = job2.Schedule(handle1); // job2 在 job1 完成后执行
handle2.Complete();
```

---

## 🧠 示例：Job 控制实体移动

```csharp
[BurstCompile]
public struct MoveJob : IJobParallelFor
{
    public NativeArray<float3> positions;
    [ReadOnly] public NativeArray<float3> velocities;
    public float deltaTime;

    public void Execute(int index)
    {
        positions[index] += velocities[index] * deltaTime;
    }
}
```

```csharp
void Update()
{
    var moveJob = new MoveJob
    {
        positions = positions,
        velocities = velocities,
        deltaTime = Time.deltaTime
    };

    var handle = moveJob.Schedule(positions.Length, 64);
    handle.Complete();
}
```

---

## 📎 NativeArray 常用结构

| 容器类型         | 特点                         |
|------------------|------------------------------|
| `NativeArray<T>` | 可读写，线程安全，固定大小   |
| `NativeSlice<T>` | 原始数组的子集视图           |
| `NativeList<T>`  | 动态扩展数组（需额外包支持） |

---

## 🛠 Job 调度 API 总览

| 接口/方法                          | 说明                         |
|------------------------------------|------------------------------|
| `Schedule()`                       | 单线程任务调度               |
| `ScheduleParallelFor(len, batch)` | 并行调度                     |
| `Schedule(dependsOn)`             | 设置依赖 Job                 |
| `Complete()`                       | 阻塞等待 Job 完成            |
| `Dispose()`                        | NativeArray 释放内存         |

---
