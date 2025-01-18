# Unity Canvas, Canvas Scaler 和 Graphic Raycaster 组件基础属性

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

- **Scale Factor**：整数值，用于调整UI元素的大小。没有固定选项，用户可以输入任意正整数。

- **Reference Pixels Per Unit**：整数值，定义UI元素的单位大小与像素的关系。没有固定选项，用户可以输入任意正整数。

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
 
# 注意事项 -------------------------------
# Canvas的渲染机制

## Canvas Renderer
- 每个UI元素下都有一个Canvas Renderer组件，它负责将UI元素渲染到屏幕上。
- Canvas本身也有Canvas Renderer，用于管理其子元素的渲染。

## Sorting
- Canvas使用了Unity的排序系统（Sorting Layer和Order in Layer）来决定元素的渲染顺序。
- 需要注意的是，Canvas的Sorting Layer会影响其所有子元素的渲染顺序。

## Batching
- Unity会尝试将UI元素批处理以提高性能。
- UI元素的材质、纹理、渲染模式等需要一致才能被批处理。
- 过多的单独材质或复杂的着色器会减少批处理的效果。

# UI布局与适应性

## Rect Transform
- 每个UI元素都有一个Rect Transform组件，它定义了元素在Canvas中的位置、大小和旋转。
- 不同于普通Transform，Rect Transform是为2D UI设计的。

## Anchors
- 锚点系统是理解UI布局的关键，可以让元素相对于Canvas的边界或中心进行定位和缩放，实现响应式设计。

## Layout Groups
- 如Horizontal Layout Group、Vertical Layout Group和Grid Layout Group，这些组件可以自动调整子元素的位置和大小，简化UI设计。

# 性能优化

## 动态创建和销毁UI
- 如果UI频繁创建和销毁，考虑使用对象池来提高性能。

## Canvas Update Phase
- 可以设置Canvas在特定的渲染阶段更新，以优化性能，例如在PreCull阶段更新UI。

## Graphic Raycaster
- 这个组件用于检测UI上的点击事件。
- 复杂的UI界面可能需要优化这个组件的工作方式，减少不必要的射线检测。

# 高级用法

## Custom Layout
- 开发者可以编写自定义布局脚本，实现更复杂的UI布局逻辑。

## Masking
- 使用Mask组件可以使UI元素只在指定区域内显示，常用于列表滚动或弹出菜单。

## Custom Shaders
- UI可以使用自定义着色器来实现特殊效果，比如模糊背景、渐变等。

# Canvas与世界交互

## World Space Canvas
- 在这个模式下，Canvas成为3D世界中的一个实体，UI可以随着相机移动而变化大小和位置。
- 需要注意相机的Clipping Planes设置，以确保UI可见。

## Camera Space
- 虽然不是Canvas的直接模式，但可以通过脚本动态调整UI大小和位置，使其在屏幕上看起来像是在3D世界中移动。

# 多Canvas策略

## 分离复杂UI
- 对于复杂的UI系统，可以使用多个Canvas来分担渲染负载。每个Canvas可以设置不同的渲染模式或更新策略。

## 动态启用/禁用
- 对于不是一直需要显示的UI部分，可以动态启用或禁用其Canvas，节省渲染开销。
