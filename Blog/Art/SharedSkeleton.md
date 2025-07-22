# Unity换装系统技术重点总结

---

## 一、整体结构设计

- 换装系统的核心目标是：在不切换角色Prefab的前提下，动态替换模型的部分区域（如头发、衣服、武器）。

- 通常角色模型采用骨骼绑定结构（SkinnedMeshRenderer），所有部件共用一套骨骼动画。

- 每个可替换部件（如“衣服”、“发型”）使用独立的SkinnedMeshRenderer，并绑定到统一的骨骼上。

---

## 二、核心技术点

### 1. 骨骼共用（骨骼映射）

- 关键在于：所有换装部件使用与主模型相同的骨骼命名与层级。

- 在加载部件模型时，通过 `SkinnedMeshRenderer.bones = 主模型骨骼数组` 实现绑定。

- 可使用 `Transform.Find()` 或缓存骨骼字典提升查找效率。

### 2. 动态加载与替换流程

- 所有装扮模型按类别分为：头部、身体、武器、时装等。

- 使用 Addressables / Resources 动态加载部件预制体。

- 加载后提取 SkinnedMeshRenderer，并挂接到角色节点下。

- 若原部件存在，需先卸载再添加，避免渲染重叠。

### 3. 贴图与材质合并（可选）

- 若换装频繁导致DrawCall过高，可考虑使用材质合并（Texture Atlas）。

- 或采用 GPU Instancing + MaterialPropertyBlock 实现低开销换色换装。

### 4. 换装与动画兼容处理

- 所有部件共用角色主Animator，不影响播放动画。

- 确保换装部件的 bindpose 与主骨骼一致，否则会出现拉伸错位。

---

## 三、数据结构设计建议

- 可为每类装扮设定唯一ID，通过配置表控制对应资源路径。

- 建议使用 ScriptableObject 或 JSON 配置换装数据，避免硬编码。

- 玩家当前装扮组合可序列化为字符串或ID数组，方便存档与同步。

---

## 四、扩展功能支持

### ✔ 性别 / 体型适配：

- 男女模型应拆分资源，不建议共用骨架。

### ✔ 武器换装（与骨骼挂点结合）：

- 使用空节点挂点（如 Hand_R）绑定武器Prefab。

### ✔ 时装染色 / 动态改色：

- 支持换装后修改部件颜色，可使用材质颜色或Shader参数控制。

---

## 五、常见问题与优化点

- 多部件频繁加载导致GC：使用对象池处理换装模型实例。

- 骨骼查找慢：预构建 `boneName -> Transform` 映射表。

- 切换装扮动画错位：确认所有部件bindpose与主模型一致，避免骨骼旋转差异。

---

## 六、参考用法（代码片段）

```csharp
// 设置SkinnedMeshRenderer骨骼
SkinnedMeshRenderer smr = partObj.GetComponent<SkinnedMeshRenderer>();
smr.bones = mainCharacter.bones;
smr.rootBone = mainCharacter.rootBone;
smr.material = partMaterial;
```

---

## 七、总结

- Unity换装系统的核心是骨骼共用与部件模块化设计。

- 技术上重点是 SkinnedMeshRenderer 的动态加载、骨骼绑定、以及动画兼容性处理。

- 优秀的换装系统需兼顾性能、扩展性与美术资源的标准化。

# Unity换装系统核心流程图

```plaintext
[初始化角色模型]
        ↓
[加载换装资源（模型+材质）]
        ↓
[提取SkinnedMeshRenderer组件]
        ↓
[设置bones骨骼引用] ←—— [构建骨骼映射表（骨骼名 → Transform）]
        ↓
[设置rootBone]
        ↓
[设置材质 / 贴图 / Shader参数]
        ↓
[挂载到角色节点下]
        ↓
[隐藏或卸载原有部件]
        ↓
[完成换装显示]
        ↓
[支持换装状态保存（用于存档/同步）]
```
