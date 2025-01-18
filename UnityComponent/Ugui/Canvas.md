# Unity Canvas, Canvas Scaler 和 Graphic Raycaster 组件设置讲解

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
  - **Display 1**：主显示器。
  - **Display 2**：次要显示器（如果有的话）。

- **Additional Shader Channels**：
  - **Nothing**：不启用任何额外通道。
  - **UV1**：启用UV1通道。
  - **UV2**：启用UV2通道。
  - **UV3**：启用UV3通道。
  - **UV4**：启用UV4通道。
  - **Tangent**：启用切线通道。
  - **Normal**：启用法线通道。
  - **Color**：启用颜色通道。

- **Vertex Color Always I**：
  - 这是一个提示信息，不是可选属性。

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
