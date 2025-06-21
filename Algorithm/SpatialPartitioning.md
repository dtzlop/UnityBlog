# 🧭 Unity 中的九宫格、四叉树与蜂巢结构详解（含 MMO 应用）

> 空间划分结构是游戏中性能优化、视野同步和碰撞检测的基础，尤其在 MMO、RTS、开放世界游戏中至关重要。

---

## 📦 一、九宫格（Nine-Grid）

### 📌 特点

- **结构**：将地图划分为 3x3 的网格，每个格子存放对象。
- **静态划分**：格子大小固定，规则地图适用。
- **高效查询**：坐标映射直接，`O(1)` 查询效率。
- **低开销**：实现与维护简单，内存占用低。
- **AOI应用广泛**：在 MMO 中用于视野广播优化。

---

### 🛠 Unity 客户端实现

```csharp
public class NineGrid : MonoBehaviour {
    private Dictionary<Vector2Int, List<GameObject>> grid = new();
    public float cellSize = 10f;

    public void UpdateObject(GameObject obj) {
        Vector2Int cell = new(
            Mathf.FloorToInt(obj.transform.position.x / cellSize),
            Mathf.FloorToInt(obj.transform.position.z / cellSize)
        );

        foreach (var pair in grid)
            pair.Value.Remove(obj);

        if (!grid.ContainsKey(cell))
            grid[cell] = new List<GameObject>();

        grid[cell].Add(obj);
    }

    public List<GameObject> GetNearbyObjects(Vector2Int cell) {
        List<GameObject> nearby = new();
        for (int x = -1; x <= 1; x++)
            for (int y = -1; y <= 1; y++) {
                Vector2Int neighbor = new(cell.x + x, cell.y + y);
                if (grid.ContainsKey(neighbor))
                    nearby.AddRange(grid[neighbor]);
            }
        return nearby;
    }
}
```

---

### 🌐 MMO 服务器端应用

```csharp
public class AOIManager {
    private Dictionary<Vector2Int, List<Player>> grid = new();
    public float cellSize = 50f;

    public void UpdatePlayer(Player player) {
        Vector2Int cell = new(
            (int)(player.Position.X / cellSize),
            (int)(player.Position.Y / cellSize)
        );

        if (player.CurrentCell != cell) {
            if (grid.ContainsKey(player.CurrentCell))
                grid[player.CurrentCell].Remove(player);

            if (!grid.ContainsKey(cell))
                grid[cell] = new List<Player>();

            grid[cell].Add(player);
            player.CurrentCell = cell;
            UpdateAOI(player);
        }
    }

    private void UpdateAOI(Player player) {
        var nearby = GetNearbyPlayers(player.CurrentCell);
        player.SendAOIUpdate(nearby);
    }
}
```

---

### ✅ 使用场景

- MMO 的 AOI 同步（如《魔兽世界》）
- 2D RPG 的邻近检测
- 简单碰撞过滤器
- 棋盘类游戏

---

### ⚠️ 局限性

- 对象密集时格子会拥挤
- 不支持地图密度自适应
- 频繁跨格子会带来性能抖动

---

## 🌳 二、四叉树（Quadtree）

### 📌 特点

- **结构**：每个节点最多分成四个子区域，递归划分。
- **自适应性强**：密集区域更精细。
- **适合动态空间**：如开放世界、城市与荒野混合场景。
- **查询复杂度**：`O(log n)`
- **更精细控制 AOI 区域**

---

### 🛠 Unity 中实现简例

```csharp
public class Quadtree {
    private Rect boundary;
    private int capacity = 4;
    private List<GameObject> objects = new();
    private Quadtree[] children;
    private bool isDivided;

    public Quadtree(Rect boundary) => this.boundary = boundary;

    public void Insert(GameObject obj) {
        if (!boundary.Contains(new Vector2(obj.transform.position.x, obj.transform.position.z)))
            return;

        if (objects.Count < capacity && !isDivided)
            objects.Add(obj);
        else {
            if (!isDivided)
                Subdivide();
            foreach (var child in children)
                child.Insert(obj);
        }
    }

    private void Subdivide() {
        float x = boundary.x, y = boundary.y, w = boundary.width / 2, h = boundary.height / 2;
        children = new Quadtree[] {
            new(new Rect(x, y, w, h)),
            new(new Rect(x + w, y, w, h)),
            new(new Rect(x, y + h, w, h)),
            new(new Rect(x + w, y + h, w, h))
        };
        foreach (var obj in objects)
            foreach (var child in children)
                child.Insert(obj);
        objects.Clear();
        isDivided = true;
    }

    public List<GameObject> QueryRange(Rect range) {
        List<GameObject> found = new();
        if (!boundary.Overlaps(range)) return found;
        if (!isDivided) found.AddRange(objects);
        else foreach (var child in children) found.AddRange(child.QueryRange(range));
        return found;
    }
}
```

---

### ✅ 使用场景

- 开放世界大地图对象管理
- 精准 AOI 控制（稀疏与密集混合）
- 碰撞优化
- 视锥裁剪

---

### ⚠️ 局限性

- 对象频繁移动时需要重建树
- 结构复杂，调试困难
- 不适用于 3D 空间（应使用八叉树）

---

## 🐝 三、蜂巢结构（Hexagonal Grid）

### 📌 特点

- 六边形网格结构，移动更自然（无斜向偏移）
- 均匀的距离特性适合策略游戏
- 实现复杂，需特殊坐标系支持
- 常用于地图构建、单位路径规划等场景

---

### 🛠 Unity 中实现（六边形坐标转换）

```csharp
public class HexGrid : MonoBehaviour {
    public float hexSize = 1f;
    private Dictionary<Vector2Int, GameObject> hexTiles = new();

    public Vector3 GetHexPosition(Vector2Int axialCoord) {
        float x = hexSize * (Mathf.Sqrt(3f) * axialCoord.x + Mathf.Sqrt(3f) / 2f * axialCoord.y);
        float z = hexSize * (3f / 2f * axialCoord.y);
        return new Vector3(x, 0, z);
    }

    public Vector2Int[] GetNeighbors(Vector2Int axialCoord) {
        return new Vector2Int[] {
            new(axialCoord.x + 1, axialCoord.y),
            new(axialCoord.x - 1, axialCoord.y),
            new(axialCoord.x, axialCoord.y + 1),
            new(axialCoord.x, axialCoord.y - 1),
            new(axialCoord.x + 1, axialCoord.y - 1),
            new(axialCoord.x - 1, axialCoord.y + 1)
        };
    }

    public void GenerateGrid(int width, int height) {
        for (int q = -width; q <= width; q++) {
            for (int r = -height; r <= height; r++) {
                Vector2Int coord = new(q, r);
                GameObject hex = Instantiate(hexPrefab, GetHexPosition(coord), Quaternion.identity);
                hexTiles[coord] = hex;
            }
        }
    }
}
```

---

### ✅ 使用场景

- 策略游戏地图（如《文明》系列）
- 六边形路径规划（A*、流场）
- 自然地形模拟（河流、山地）
- 大规模战斗单元部署

---

### ⚠️ 局限性

- 实现与调试复杂，特别是坐标映射和寻路
- 在服务器端使用不广泛（开销偏大）

---

## 📊 四、三者对比表

| 特性             | 🟩 九宫格         | 🟦 四叉树          | 🟨 蜂巢结构（六边形网格）         |
|------------------|------------------|---------------------|----------------------------|
| 划分结构         | 固定网格 3x3     | 动态递归区域划分     | 六边形蜂巢状结构           |
| 实现复杂度       | ⭐ 低             | ⭐⭐ 中高             | ⭐⭐ 中高                   |
| 查询效率         | ✅ O(1)           | ✅ O(log n)          | ✅ O(1)，坐标复杂         |
| 动态适应性       | ❌ 静态划分       | ✅ 动态分裂合并       | ❌ 静态结构               |
| 内存占用         | ⭐⭐ 低             | ⭐⭐⭐ 中高             | ⭐⭐ 中等                   |
| 典型使用场景     | MMO AOI、小地图  | 大地图优化、精细管理 | 策略游戏、自然地图       |
| Unity 实现难度   | 简单              | 较复杂               | 复杂（坐标与寻路）         |
| MMO 服务器适配性 | ✅ 高             | ✅ 中高              | ❌ 低                     |

---

## 📌 总结

- ✅ **九宫格**：适用于**中等规模**、**规则地图**、**高并发 AOI 同步**；
- ✅ **四叉树**：适合**大地图管理**、**密集+稀疏混合场景**；
- ✅ **蜂巢结构**：更自然，更适合**策略游戏或客户端路径系统**，但服务器端使用有限。

---
