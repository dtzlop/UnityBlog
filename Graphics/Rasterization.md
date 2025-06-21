## 🎯 什么是光栅化（Rasterization）

**光栅化**是图形渲染管线中的关键步骤，它将几何图元（通常是三角形）转换为屏幕上的像素（片元），使3D场景最终可视化为2D图像。

---

### ✅ 核心定义

> **光栅化（Rasterization）** 是 GPU 将三角形等图形图元转化为二维像素网格的过程，并生成供片元着色器处理的像素数据。

---

### 🧩 光栅化过程简述

1. **图元装配（Primitive Assembly）**  
   将顶点组合成三角形。

2. **视口变换（Viewport Transform）**  
   将裁剪空间坐标映射到屏幕空间。

3. **扫描转换（Scan Conversion）**  
   确定哪些屏幕像素被三角形覆盖。

4. **属性插值（Attribute Interpolation）**  
   对每个像素插值出颜色、UV、法线等属性。

---

### 🔍 光栅化与 Shader 的关系

在 Unity Shader 中，`顶点着色器` 生成的 `SV_POSITION` 位置决定光栅化的投影，而其他变量如 `uv`、`normal` 则会在光栅化阶段自动插值传递给 `片元着色器`。

```csharp
struct v2f {
    float4 pos : SV_POSITION;
    float2 uv : TEXCOORD0;
};

v2f vert(appdata v) {
    v2f o;
    o.pos = UnityObjectToClipPos(v.vertex); // 控制光栅化位置
    o.uv = v.uv;                             // 插值传给片元着色器
    return o;
}
```

---

### ⚙️ Unity 中影响光栅化的因素

| 项目             | 说明                                              |
|------------------|---------------------------------------------------|
| **剔除设置**      | `Cull Off/Back/Front` 决定是否剔除正面或背面三角形 |
| **MSAA抗锯齿**    | 多重采样会对每个像素多点采样，提高边缘质量       |
| **Overdraw控制**  | 减少透明物体重叠可优化光栅化性能                   |
| **插值属性数量**  | 顶点输出越多，光栅化阶段计算压力越大               |

---
![Rasterization](https://github.com/user-attachments/assets/009ffbf0-f400-447e-964d-e0a804adcb06)

