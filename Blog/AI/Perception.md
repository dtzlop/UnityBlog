# Unity中的九宫格、四叉树、蜂巢结构与Collider空间检测原理

---

## 一、九宫格（Nine-Grid）

- 特点：将空间划分为固定大小的均匀网格，查询时只检查自身所在格及周围8格（共3x3），结构极其简单，查询速度极快，适合规则、对象均匀的场景。  
- 适合场景的游戏：MMO AOI同步、2D RPG、棋盘类、移动端轻量多人对战。  

```csharp
public class NineGrid : MonoBehaviour {
    private Dictionary<Vector2Int, List<GameObject>> grid = new();
    public float cellSize = 10f;

    public void UpdateObject(GameObject obj) {
        Vector2Int cell = new(
            Mathf.FloorToInt(obj.transform.position.x / cellSize),
            Mathf.FloorToInt(obj.transform.position.z / cellSize)
        );
        foreach (var pair in grid) pair.Value.Remove(obj);
        if (!grid.ContainsKey(cell)) grid[cell] = new List<GameObject>();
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

## 二、四叉树（Quadtree）

- 特点：递归将空间动态细分为更小四区，密集处细分、稀疏处粗分，查询速度快，空间利用率高。  
- 适合场景的游戏：开放世界、MOBA、沙盒、吃鸡大地图、复杂2D物理碰撞。  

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
            if (!isDivided) Subdivide();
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

## 三、蜂巢结构（六边形网格 Hex Grid）

- 特点：六边形单元均匀铺满，移动和距离更自然，贴近真实地形，但实现复杂。  
- 适合场景的游戏：策略类、战棋、文明、六边形地形构建、模拟经营。  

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
}
```

---

## 四、Unity Collider（BVH空间检测）

- 特点：所有碰撞体被自动组织进BVH（包围体层级树），无需人工管理，能自动适配任何物体分布、大小和动态变化，查询和碰撞检测效率极高。  
- 适合场景的游戏：3D动作、开放世界、物理仿真、沙盒、FPS、RTS等需要精确空间检测的项目。  

---

 # 空间划分与检测结构对比表

| 结构类型         | 划分方式              | 查询速度   | 实现难度 | 动态适应性  | 优点                                         | 缺点                                            | 确定场景                               | 典型游戏场景示例                       |
|-----------------|-----------------------|------------|----------|-------------|-----------------------------------------------|--------------------------------------------------|----------------------------------------|-----------------------------------------|
| 九宫格           | 固定网格静态划分      | ⭐⭐⭐⭐⭐      | ⭐        | 无          | 结构极简，查询极快，实现维护难度最低          | 只适合规则、对象分布均匀场景，密集区或频繁移动时易拥堵 | 规则小地图、均匀分布玩家和物体         | MMO AOI同步、棋盘、轻量2D RPG           |
| 四叉树           | 递归动态细分          | ⭐⭐⭐⭐       | ⭐⭐⭐      | 支持        | 空间利用率高，自适应密集与稀疏，适合大地图     | 结构复杂，动态对象多时重建代价高，调试难度大          | 大型动态地图、分布极不均匀             | 吃鸡、沙盒开放世界、MOBA                |
| 蜂巢结构         | 六边形网格静态划分    | ⭐⭐⭐⭐       | ⭐⭐⭐      | 无          | 距离均匀，移动自然，适合模拟真实地形           | 实现与寻路复杂，适配服务器端难度高                  | 策略地图、自然地形                     | 战棋、文明、六边形策略                  |
| Collider(BVH)    | 包围体层级自适应树    | ⭐⭐⭐⭐☆      | ⭐⭐⭐⭐⭐    | 极强        | 自动适配任意场景，支持复杂动态，完全无需手动管理 | 引擎内部封装，开发无法自控，极端超大场景下内存偏高    | 复杂3D物理、实时动态空间                | 物理仿真、3D动作、开放世界、射击、RTS等 |

 
