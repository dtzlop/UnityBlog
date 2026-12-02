# C# 通用容器与 Unity 结构（问题与解决方案）

---

## 使用总览（怎么选）
 - 少量固定数据：用 Array —— 长度固定，不要增删，查最快，省内存。
 - 动态增删为主：用 List<T> —— 像会自己变大的数组，随便加，查也快。
 - 按 Key 秒查：用 Dictionary<K,V> —— 键值对，按键查值，不用遍历。
 - 要去重：用 HashSet<T> —— 自动帮你去掉重复，只存一份。
 - 先进先出：用 Queue<T> —— 像排队，先来的先走。
 - 后进先出：用 Stack<T> —— 像叠盘子，后放的先拿。
 - 按优先级取最小/最大（.NET 6+，Unity 当前 .NET Standard 2.1 下不可用，需自写二叉堆）：用 PriorityQueue<TElement,TPriority> —— 自动帮你挑最小或最大，适合调度。
 - 多线程：用 ConcurrentDictionary/ConcurrentQueue 等 —— 内置锁/无锁，多个线程同时用不容易出错，性能比自己写 lock 好。

---

## 一、C# 通用容器（重点问题与对策）

🎯 1) Array（数组）
 **典型痛点**
 - 大小写死，扩容要整块复制
 - 自己搬家容易越界或错拷
 **解决方案**
 - 数据量固定就用它，动态就别硬上
 - 大块复制用 `Array.Copy` 或 `Buffer.BlockCopy`
 - 频繁租还大数组：`ArrayPool<T>.Shared.Rent/Return`

🎯 2) List<T>
 **典型痛点**
 - `Add` 太多导致多次扩容与复制
 - `RemoveAt(i)` O(n)；批量删更慢
 - `foreach` 时改集合直接抛异常
 **解决方案**
 - 预估容量：构造时传 `capacity`，或大批量前设置 `Capacity` 属性（`List.EnsureCapacity` 是 .NET 6+ API，Unity 不可用）
 - 大量删除：用“交换到末尾再删”（顺序不重要时）
 - 一边遍历一边改：用 `for` 倒序删或先 `ToList()` 再改
 - 清空：`Clear()` 比 `new List<T>()` 少 GC；释放多余容量用 `TrimExcess()`（在稳定期再调）
 - 批量加：`AddRange`；条件删：`RemoveAll`
 **示例：交换到末尾再删**
 ```csharp
 public static void RemoveAtSwapBack<T>(List<T> list, int i) {
     int last = list.Count - 1;
     list[i] = list[last];
     list.RemoveAt(last);
 }
 ```

🎯 3) Dictionary<K,V>
 **典型痛点**
 - Key 是可变对象/结构，改了后查不回来了
 - 字符串比较器用错，查找慢或命中错
 - 遍历时改表，抛异常；遍历顺序不固定
 **解决方案**
 - Key 必须不可变；`struct` 做 Key 要实现稳定的 `Equals/GetHashCode`
 - 字符串 Key：常用 `StringComparer.Ordinal` 或 `OrdinalIgnoreCase`
 - 大量插入：先给足容量（Dictionary 元素数达到桶数才扩容，扩容为约 2 倍的质数并全部重哈希），减少扩容
 - 需要顺序就先 `ToList().Sort(...)` 再用；或选 `SortedDictionary`（基于树，插入查找 O(log n)）
 **容量经验**
 - 预估元素数 `n`，初始容量直接设 `n`（内部会取 ≥n 的质数）即可避免扩容；0.72 装载因子是旧版非泛型 `Hashtable` 的规则

🎯 4) HashSet<T>
 **典型痛点**
 - 自定义类型没写等价与哈希，导致“重复元素进不去”或“去重失败”
 - 要顺序却用集合，结果顺序乱
 **解决方案**
 - 自定义 `IEqualityComparer<T>`（优先于在类型上重写）来明确相等和哈希
 - 去重同时要顺序：`List<T> + HashSet<T>` 组合（Set 判重，List 保序）

🎯 5) Queue<T> / Stack<T>
 **典型痛点**
 - 超容量会整块扩容复制
 - 想随机访问，效率差
 **解决方案**
 - 只做队列/栈语义；预估峰值传容量
 - 滑动窗口或环形缓冲更合适时，自建环形数组，避免扩容

🎯 6) PriorityQueue<TElement,TPriority>（.NET 6+；Unity 不可用，需自写堆或用第三方实现）
 **典型痛点**
 - 不了解复杂度，误用做“查找任意元素”
 **解决方案**
 - 只在“每次取最小/最大”场景用；插入与弹出 O(log n)

🎯 7) 并发容器（ConcurrentDictionary 等）
 **典型痛点**
 - 以为“并发”就万无一失，结果在值工厂里做了重活阻塞全局
 **解决方案**
 - 在值工厂里只做轻量工作；重活放外面
 - 批量构建可先用普通容器，最后一次性替换引用

🎯 8) 迭代与装箱隐藏成本
 **典型痛点**
 - `foreach` + 修改集合抛异常
 - `struct` 被装箱，GC 增加
 - 热点路径里滥用 LINQ，产生迭代器与闭包分配
 **解决方案**
 - 修改时用 `for` 或先 `ToList()`
 - 热路径用循环代替 LINQ；避免捕获外部变量
 - 需要切片用 `Span<T>/ReadOnlySpan<T>` 减拷贝（注意栈生存期）

---

## 二、Unity 常用结构（问题与对策）

🎯 1) Vector2/3/4
 **典型痛点**
 - 直接用 `==` 比较：Unity 已内置 1e-5 的固定容差，大坐标或需要其他精度时并不可靠
 - 每帧反复 `normalized` 触发开方，白亏性能
 **解决方案**
 - 比较用 `sqrMagnitude <= eps` 或 `Mathf.Approximately`（标量）
 - 复用方向：算一次方向向量，缓存再用
 **示例**
 ```csharp
 bool Approximately(Vector3 a, Vector3 b, float eps=1e-6f)
     => (a - b).sqrMagnitude <= eps;
 ```

🎯 2) Quaternion（四元数）
 **典型痛点**
 - 直接改 `x/y/z/w` 分量，旋转立刻抽风
 - 欧拉角频繁互转，精度丢与万向锁
 **解决方案**
 - 用 `Quaternion.AngleAxis/LookRotation/Euler` 构造；不要手改分量
 - 小角度内插可用 `Lerp`；大角度或需要匀速角速度用 `Slerp`
 - 角度差用 `Mathf.DeltaAngle`，避免 0/360 折返坑

🎯 3) Matrix4x4（矩阵）
 **典型痛点**
 - 乘法顺序搞反，结果位置或朝向错
 - 忽略齐次坐标，手写投影错位
 **解决方案**
 - 用现成 API：`Matrix4x4.TRS`，`localToWorldMatrix`，`worldToLocalMatrix`
 - 渲染链遵守 `P * V * M` 顺序；点坐标右乘（Unity 列向量，`P * V * M * v`）

🎯 4) Color / Color32
 **典型痛点**
 - `Update` 里反复 `renderer.material.color = ...` 会实例化材质副本；`mesh.colors` 每次返回新数组产生 GC（`new Color` 是结构体，本身无 GC）
 - Gamma/Linear 色彩空间混用，颜色发灰或偏亮
 **解决方案**
 - 改颜色用 `MaterialPropertyBlock`/`sharedMaterial`；网格颜色用 `GetColors/SetColors` 复用 List
 - 项目统一色彩空间；贴图、灯光、后处理设置一致
 - 写像素或网格颜色多时优先 `Color32`（字节）

🎯 5) Rect / Bounds
 **典型痛点**
 - 边界点是否算“内”判断不一致，抖动
 - 海量 AABB 检测 O(n²) 卡死
 **解决方案**
 - 明确边界策略并加 `epsilon`（例如 `< max - eps`）
 - 批量空间查询用四叉树/八叉树/网格分桶做“先粗后细”

🎯 6) Ray / RaycastHit（物理）
 **典型痛点**
 - `Update` 里无脑多射线，且不设 LayerMask，性能直线掉
 - 物理放在 `Update` 而不是 `FixedUpdate`，抖动
 **解决方案**
 - 批量用 `Physics.RaycastNonAlloc`，并严格设置 `layerMask`
 - 物理放 `FixedUpdate`；对同类查询做合并/节流
 **示例**
 ```csharp
 int hits = Physics.RaycastNonAlloc(ray, _hits, maxDist, layerMask, QueryTriggerInteraction.Ignore);
 ```

🎯 7) LayerMask
 **典型痛点**
 - 位运算少括号，逻辑错
 - 直接取反 `~mask`，一不小心全层生效
 **解决方案**
 - 写法：`((1 << layer) & mask) != 0`
 - 用按位或 `|` 组合需要的层（用 `+` 遇到重复层会进位出错）；排除某层用 `~(1 << layer)`

🎯 8) AnimationCurve / Gradient
 **典型痛点**
 - 每帧多次 `Evaluate`，CPU 明显
 **解决方案**
 - 预采样成查表（LUT），运行时 O(1) 读
 - 曲线只在编辑或少量节点时动态算
 **示例：预采样**
 ```csharp
 for (int i=0;i<N;i++) lut[i] = curve.Evaluate(i/(N-1f));
 ```

🎯 9) ScriptableObject
 **典型痛点**
 - 拿它当存档，重启丢数据
 - 运行时 `new`，对象不受资源系统管理，泄漏
 **解决方案**
 - 只做配置；持久数据进存档系统（JSON/二进制等）
 - 运行时用 `CreateInstance<T>()`，自己管理引用与释放

🎯 10) NativeArray / NativeSlice / NativeList（Job/Burst）
 **典型痛点**
 - 忘记 `Dispose` 泄漏；太早 `Dispose` 崩溃
 - Job 未完成就访问数据，报安全检查错误
 **解决方案**
 - 分配时明确 `Allocator.TempJob/ Persistent`；生命周期配套
 - 在主线程访问前 `jobHandle.Complete()`；然后 `Dispose()`
 - 标注 `[ReadOnly]`、`[WriteOnly]`，减少安全与带宽开销

---

## 三、数值与插值（Unity 常用补强）
 **常见场景**
 - 线性插值：`Mathf.Lerp` / `Vector3.Lerp`，t∈[0,1]
 - 球插：`Quaternion.Slerp`，旋转更自然
 - 平滑阻尼：`SmoothDamp`，带速度缓冲，像弹簧
 - 匀速靠近：`Mathf.MoveTowards`，不超越
 - 角度处理：`Mathf.DeltaAngle` 消除 0/360 跳变
 - 需要“看起来更顺”就用 `SmoothDamp`；需要“角度匀速”用 `Slerp`
 - UI/颜色过渡可 `Lerp`；旋转尽量别来回转欧拉角

---

## 四、性能与内存清单（高杠杆点）
 - 预估容量，少扩容复制（List/Dictionary/Queue/Stack 都适用）
 - 热路径少用 LINQ 与闭包；避免每帧分配
 - 批处理替代多次调用：`AddRange`、`RaycastNonAlloc`、预采样 LUT
 - 字符串 Key 指定比较器：`Ordinal` 或 `OrdinalIgnoreCase`
 - 只读暴露：`IReadOnlyList<T>` 避免被外部改
 - 结构体相等与哈希要稳定；作为 Key 前先写好比较器

---

