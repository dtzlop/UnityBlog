# Unity Built-in 渲染管线流程图说明


## 1. 调用 `Render()`

渲染流程从调用 `Camera.Render()` 开始，进入渲染主流程：

---

### 步骤 1：剔除阶段

- 视锥体剔除（Frustum Culling）
- 遮挡剔除（Occlusion Culling）
- 层级过滤规则（Layer Mask 等）

---

### 步骤 2：排序阶段

- 按距离远近进行排序
- 根据渲染队列（RenderQueue）排序
- 确定渲染顺序（Render Order）

---

## 2. CPU 端指令准备阶段

---

### 步骤 3：打包数据

- 提取大量的 mesh、材质、纹理、参数等资源
- 打包为 GPU 能理解的结构

---

### 步骤 4：调用 Shader

- `SetPassCall`：设置材质通道
- `DrawCall`：提交绘制指令

---

## 3. GPU 渲染管线阶段（阶段 5）

- 所有绘制指令进入 GPU 渲染管线处理
- 包括顶点着色、光栅化、像素着色等步骤

---

## 4. 帧缓冲冲洗阶段

- 渲染输出写入帧缓冲（Frame Buffer）

---

## 5. 后处理阶段（Post Processing）

- 执行后处理逻辑（如 Bloom、色调映射、抗锯齿等）
- 仍由 GPU 渲染管线执行

---

## 6. 渲染目标输出

- 最终结果写入渲染目标（例如屏幕、RenderTexture）
- 显示在设备屏幕上

---

> 循环绘制所有物体，每帧重复上述流程。
![wechat_2025-06-19_091244_986](https://github.com/user-attachments/assets/13f88034-5a14-473d-aca6-8cf07d70407c)

