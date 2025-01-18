# Unity Canvas, Canvas Scaler 和 Graphic Raycaster 组件

## Canvas 组件

- **Render Mode**：决定Canvas在场景中的渲染方式。`Screen Space - Overlay` 模式意味着Canvas将直接渲染在屏幕上，覆盖在游戏视图之上，不受摄像机影响。

- **Pixel Perfect**：如果启用，UI元素将按照像素精确渲染，确保在不同分辨率下UI的清晰度。

- **Sort Order**：用于确定多个Canvas在渲染时的排序顺序。数值越高，Canvas越靠前渲染。

- **Target Display**：指定Canvas渲染到哪个显示设备上。`Display 1` 通常是主显示器。

- **Additional Shader Channels**：允许你为Canvas启用额外的着色器通道。这里设置为`Nothing`表示不启用任何额外通道。

- **Vertex Color Always I**：这个设置建议保持顶点颜色在伽玛空间中，以允许在线性着色器中使用伽玛到线性空间的转换。这可以增强在线性颜色空间中的UI颜色精度。

## Canvas Scaler 组件

- **UI Scale Mode**：决定UI如何根据屏幕分辨率进行缩放。`Constant Pixel Size` 模式意味着UI元素的大小在不同分辨率下保持恒定像素大小。

- **Scale Factor**：缩放因子，用于调整UI元素的大小。值为1时，UI元素按原始大小显示；值大于1时，UI元素会放大；小于1时，UI元素会缩小。

- **Reference Pixels Per Unit**：定义UI元素在Unity中的单位大小与像素的关系。默认值100表示1单位等于100像素。

## Graphic Raycaster 组件

- **Script**：显示的是GraphicRaycaster脚本的引用，这是Unity内置的用于处理UI射线投射的脚本。

- **Ignore Reversed Graphics**：如果启用，射线投射将忽略那些背对相机的UI元素。

- **Blocking Objects**：定义哪些3D对象可以阻挡UI的射线投射。`None` 表示没有任何3D对象会阻挡射线投射。

- **Blocking Mask**：用于指定哪些层级的对象可以阻挡射线投射。这里设置为`Everything` 表示所有层级的对象都有可能阻挡射线投射。
