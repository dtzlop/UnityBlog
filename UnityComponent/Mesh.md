## Mesh Filter 和 Mesh Renderer 组件详细解释

### 1. Mesh Filter（网格过滤器）
- **Mesh（网格）**: Mesh Filter 用于定义一个 3D 模型的几何形状。在 Mesh 属性中，您可以选择或引用一个 3D 网格（例如 Cube、Sphere 等）来决定游戏对象的形状。

### 2. Mesh Renderer（网格渲染器）
- **Materials（材质）**: 这里可以指定一个或多个材质（Material）来为模型赋予表面纹理和颜色。每个网格的面可以拥有不同的材质。

#### Lighting（光照）
- **Cast Shadows（投射阴影）**: 控制此网格是否投射阴影。
  - **On**: 启用阴影投射。
  - **Off**: 禁用阴影投射。
  - **Two Sided**: 投射双面阴影，适用于双面可见的物体。
  
- **Static Shadow Caster（静态阴影投射）**: 如果勾选，表示此物体将作为静态物体用于烘焙阴影。

- **Contribute Global Illumination（贡献全局光照）**: 控制该物体是否对全局光照做出贡献。主要用于光照烘焙阶段。

- **Receive Global Illumination（接收全局光照）**: 控制该物体是否接收场景中的全局光照。

#### Probes（探针）
- **Light Probes（光照探针）**: 决定物体如何使用场景中的光照探针。
  - **Off**: 不使用光照探针。
  - **Blend Probes（混合探针）**: 使用光照探针并混合相邻探针的光照信息。
  - **Use Proxy Volume（使用代理体积）**: 使用代理体积来代替直接使用光照探针。

- **Anchor Override（锚点覆盖）**: 可以为网格指定一个特定的锚点，用于光照探针的计算。

#### Additional Settings（附加设置）
- **Motion Vectors（运动矢量）**: 用于运动模糊和其他基于运动的特效。
  - **Per Object Motion（每个对象运动）**: 为此对象生成运动矢量。
  - **Camera Motion（相机运动）**: 使用相机运动来计算运动矢量。

- **Dynamic Occlusion（动态遮挡）**: 控制该物体是否受动态遮挡剔除的影响，以提高渲染性能。

- **Rendering Layer Mask（渲染图层掩码）**: 用于指定物体在哪些渲染层上显示，可以用于自定义渲染规则。

### 应用场景
- **Mesh Filter 和 Mesh Renderer 配合使用**: 这两个组件通常是配套使用的，**Mesh Filter** 提供网格几何形状，**Mesh Renderer** 负责将网格渲染到屏幕上。
- **材质设置**: 通过 **Materials** 属性可以为模型提供不同的材质效果，比如金属、玻璃等不同质感，增加场景的真实感。
- **光照和阴影**: **Cast Shadows** 和 **Receive Global Illumination** 用于控制物体的光照效果和阴影显示，这对于场景的光影效果优化非常重要。
- **运动特效**: **Motion Vectors** 可以用于生成运动模糊效果，特别适合于高速运动的物体，增强视觉效果。

