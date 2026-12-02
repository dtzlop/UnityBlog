# Unity Canvas

## Canvas 组件

- **Render Mode**：
  - **Screen Space - Overlay**：Canvas直接渲染在屏幕上，覆盖在游戏视图之上，不受摄像机影响。
  - **Screen Space - Camera**：Canvas在屏幕空间中渲染，但受摄像机影响，允许深度和透视效果。
  - **World Space**：Canvas作为3D对象在世界空间中渲染，可以与3D场景中的其他对象互动。

- **Pixel Perfect**：
  - **勾选**：启用像素精确渲染。
  - **未勾选**：不启用像素精确渲染。

- **Sort Order**：整数值，决定Canvas的渲染顺序。没有固定选项，用户可以输入任意整数。

- **Target Display**：显示设备的索引。常见选项包括：

## Canvas Scaler 组件

- **UI Scale Mode**：
  - **Constant Pixel Size**：保持UI元素的像素大小恒定。
  - **Scale With Screen Size**：根据屏幕大小缩放UI。
  - **Constant Physical Size**：根据物理尺寸（如DPI）保持UI元素的物理大小恒定。

- **Scale Factor**：浮点数，用于调整UI元素的大小。没有固定选项，用户可以输入任意正数。

- **Reference Pixels Per Unit**：浮点数，定义UI元素的单位大小与像素的关系。没有固定选项，用户可以输入任意正数。

## Graphic Raycaster 组件

- **Script**：这是对GraphicRaycaster脚本的引用，不是可选属性。

- **Ignore Reversed Graphics**：
  - **勾选**：忽略背对相机的UI元素。
  - **未勾选**：不忽略背对相机的UI元素。

- **Blocking Objects**：
  - **None**：没有任何3D对象会阻挡射线投射。
  - **TwoD**：只有2D对象会阻挡射线投射。
  - **ThreeD**：只有3D对象会阻挡射线投射。
  - **All**：所有类型的对象都会阻挡射线投射。

- **Blocking Mask**：层级掩码，用于指定哪些层级的对象可以阻挡射线投射。选项包括：
  - **Nothing**：没有任何层级会阻挡射线投射。
  - **Everything**：所有层级都有可能阻挡射线投射。
  - 用户还可以选择特定的层，如**Default**、**TransparentFX**、**Ignore Raycast**等。
 
# 如何优化UGUI的Draw Call

## 材质和纹理的合并

- **共享材质**: 确保多个UI元素使用相同的材质。不同材质会增加Draw Call。
- **纹理图集**: 使用Sprite Atlas（精灵图集）将多个小图合成一张大图，减少纹理切换次数。

## 减少不必要的元素

- **合批处理**: 让能合批的UI元素一起绘制，确保它们的材质、纹理等一致。
- **隐藏未使用的UI**: 在不需要显示时，将UI元素设为inactive，避免渲染。

## 优化文本渲染

- **TextMeshPro**: 提升文本清晰度与排版效率；同字体材质才能合批，描边/精灵等额外材质反而可能增加 Draw Call。
- **字体图集**: 使用字体图集减少字体渲染的Draw Call。

## Mask和Stencil使用

- **限制Mask使用**: Mask会增加Draw Call，减少或使用替代方案。
- **Stencil Buffer**: 正确配置Stencil Buffer，减少其复杂度。

## 动态和静态UI分离

- **静态UI**: 与频繁变化的UI放在不同Canvas，避免动态元素一变就触发整个Canvas重建（Rebuild）。
- **动态UI**: 只动态生成变动的部分，减少创建和销毁操作。

## 减少复杂的效果

- **简化Shader**: 使用简单或专门的轻量级着色器。
- **减少动画**: 考虑使用更少或更简单的动画方式。

## 使用对象池

- **UI对象池**: 对于频繁创建和销毁的UI，使用对象池避免重复操作。

## 考虑多Canvas策略

- **分离复杂UI**: 将复杂UI分成多个Canvas，细致管理渲染。
- 对于不是一直需要显示的UI部分，可以动态启用或禁用其Canvas，节省渲染开销。
