# Unity Mesh Filter、Mesh Renderer 与 Skinned Mesh Renderer 组件详解（优化版）

---

## 1. Mesh Filter（网格过滤器）

- **作用**：定义游戏对象的几何形状。
- **Mesh 属性**：选择或引用一个三维网格（如 Cube、Sphere 等），决定对象的模型形态。
- **备注**：Mesh Filter 只负责数据，不参与渲染。

---

## 2. Mesh Renderer（网格渲染器）

- **作用**：负责将 Mesh Filter 提供的网格渲染到屏幕上。

### 主要属性与功能：

- **Materials（材质）**  
  指定一个或多个材质，赋予模型表面颜色、纹理及着色效果。

- **Lighting（光照）**  
  - *Cast Shadows（投射阴影）*  
    控制是否投射阴影，有：On（开启）、Off（关闭）、Two Sided（双面投射）。  
  - *Static Shadow Caster（静态阴影投射）*  
    勾选后告知渲染管线该物体在阴影渲染上视为静态（用于支持缓存阴影贴图的 SRP，如 HDRP），与光照烘焙无关。  
  - *Contribute / Receive Global Illumination*  
    控制是否贡献及接收全局光照，影响光照烘焙。  

- **Probes（光照探针）**  
  - 关闭、混合探针、使用代理体积三种模式，用于动态物体在运行时采样**烘焙间接光**（不是实时灯光本身）。  
  - *Anchor Override*：自定义光照探针采样位置。  

- **Additional Settings（附加设置）**  
  - *Motion Vectors（运动矢量）*：用于运动模糊。  
  - *Dynamic Occlusion（动态遮挡）*：控制动态遮挡剔除，提高性能。  
  - *Rendering Layer Mask（渲染层掩码）*：自定义渲染层控制渲染规则。  

### 应用场景

- 静态或动态不变形模型的渲染，如建筑、道具等。
- 配合材质实现多样视觉效果。
- 光照和阴影调节提升场景真实感。
- 运动模糊等后处理特效支持。

---

## 3. Skinned Mesh Renderer（蒙皮网格渲染器）

- **作用**：渲染带骨骼动画且能动态变形的网格，常用于角色动画。

### 主要属性与功能：

- **Bounds（包围盒）**  
  - *Center*：包围盒中心坐标。  
  - *Extent*：包围盒尺寸范围，决定渲染剔除。  

- **Quality（质量）**  
  - 每个顶点受影响的最大骨骼数（Auto / 1 / 2 / 4 Bones），越少越省。  
  - *Update When Offscreen*：是否每帧重新计算包围盒（即使不可见），避免包围盒不准导致被错误剔除，但会消耗性能（动画是否更新由 Animator 的 Culling Mode 决定）。  

- **Mesh & Root Bone**  
  - 绑定的网格和根骨骼，决定网格如何随骨骼变形。  

- **Materials（材质）**  
  - 同 Mesh Renderer，支持多个材质。  

- **Lighting（光照）**  
  - 阴影投射与静态阴影烘焙支持。  
  - 光照探针与 Anchor Override 同 Mesh Renderer。  

- **Additional Settings（附加设置）**  
  - *Skinned Motion Vectors*：蒙皮运动矢量，用于运动模糊。  
  - *Dynamic Occlusion* 和 *Rendering Layer Mask* 同 Mesh Renderer。  

### 应用场景

- 复杂骨骼动画的角色、怪物、动物等动态对象。
- 需要动态变形表现的模型。
- 结合光照和阴影，实现逼真动态视觉效果。
- 支持运动模糊增强角色运动感。

---

## 4. Mesh Renderer 与 Skinned Mesh Renderer 主要区别

| 方面               | Mesh Renderer                    | Skinned Mesh Renderer                   |
|--------------------|---------------------------------|----------------------------------------|
| **适用对象**       | 静态或无骨骼动画的模型          | 带骨骼动画的动态变形模型（角色等）     |
| **网格顶点**       | 静止不变                        | 根据骨骼动态变形                       |
| **动画支持**       | 无骨骼动画                     | 支持骨骼动画和网格蒙皮                 |
| **渲染方式**       | 直接渲染网格                    | 动态变形后渲染                        |
| **光照阴影**       | 静止时可走 Lightmap            | 角色会变形/移动，通常用光照探针而非 Lightmap |
| **性能开销**       | 低                              | 高，因骨骼计算和动态变形                |

---

## 5. 总结

- **Mesh Filter + Mesh Renderer** 是渲染静态网格的经典组合，适合场景中的建筑、道具、简单几何体等。
- **Skinned Mesh Renderer** 是实现角色骨骼动画和动态网格变形的核心组件，支持复杂的动画表现和动态光照。
- 选择使用哪种组件，关键看模型是否需要骨骼驱动动态变形。
- 合理设置阴影、光照探针和运动矢量，可以在保证效果的同时优化性能。

---
