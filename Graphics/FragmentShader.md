# 🎮 Unity 片元 Shader 的纹理技术深入讲解

> 本文深入介绍 Unity 中片元 Shader 阶段的纹理处理技术，包括纹理采样、过滤机制、Mipmap、多寻址模式与压缩格式。

---

## 🌈 一、纹理采样（Texture Sampling）

纹理采样是将**UV坐标（u, v）**映射到纹理图像中的**像素地址（s, t）**，并获取颜色的过程。

### ✅ 基本原理

- 纹理坐标：范围通常是 `[0, 1]`，例如 `(u, v) = (0.5, 0.5)`
- 纹理尺寸：如 `32x32` 像素
- 映射计算：
  ```
  s = u × textureWidth  = 0.5 × 32 = 16
  t = v × textureHeight = 0.5 × 32 = 16
  ```



![Fragment shader](https://github.com/user-attachments/assets/f49e7e92-e41c-4b54-9ac3-363412b2bb17)


---

## 🧹 二、纹理过滤机制（Filtering）

决定当采样点**不精确对齐像素**时，如何决定采样颜色值。

| 模式             | 描述                                              |
|------------------|---------------------------------------------------|
| **Point Filter** | 最近点采样，简单快速但可能出现锯齿                 |
| **Bilinear**     | 四点线性插值，适合缩放纹理                         |
| **Trilinear**    | 加入 Mipmap 层级间插值，平滑远距离纹理过渡         |
| **Anisotropic**  | 各向异性过滤，优化斜角纹理清晰度（如地面）         |

```csharp
sampler2D _MainTex;
fixed4 col = tex2D(_MainTex, i.uv); // 过滤模式由采样器决定
```
![Fragment shader2](https://github.com/user-attachments/assets/745fc30e-5f64-437e-9e61-fdd2c8aca77d)

---

## 🧱 三、Mipmap 技术

> 一种**多级纹理缩小版本缓存**技术，用于提高渲染性能并避免远处纹理闪烁。

- 每一层是前一层的一半大小
- GPU 自动选择最适合当前像素大小的 mip level
- 与 `trilinear` 一起使用可提高视觉质量

```glsl
fixed4 col = tex2D(_MainTex, uv); // GPU 自动选 Mipmap 层
```

✅ Unity 中默认会为贴图开启 Mipmap，可在 Import Settings 中关闭。
![Fragment shader3](https://github.com/user-attachments/assets/26db13d0-da97-4157-93a9-644a3893cf8b)

---

## 🧭 四、纹理寻址模式（Wrap Mode）

决定当纹理坐标越界（如 >1 或 <0）时如何处理。

| 模式           | 描述                         |
|----------------|------------------------------|
| **Clamp**      | 超出部分钳制到边缘颜色       |
| **Repeat**     | 重复整个纹理周期             |
| **Mirror**     | 镜像重复，适合无缝贴图       |

```csharp
sampler2D _Tex : register(s0);
```

可以在 Unity 的贴图 Import 设置中设置 Wrap Mode。
![Fragment shader4](https://github.com/user-attachments/assets/fdda5206-47ac-4441-9518-aa5fa19a40c0)

---

## 📦 五、纹理压缩格式（Texture Compression）

用于减少纹理在 GPU 中占用的内存带宽，提升加载速度。

| 格式       | 平台适配 | 特点                       |
|------------|-----------|----------------------------|
| **DXT**    | PC        | 经典，常用于桌面           |
| **ETC**    | Android   | 移动设备通用压缩           |
| **ASTC**   | 高端移动  | 质量好、支持多种分辨率块   |
| **PVRTC**  | iOS       | 苹果平台专用               |

✅ Unity 可在 Import Settings 中设置压缩格式，也支持按平台配置。

---
![Fragment shader5](https://github.com/user-attachments/assets/c7250572-ef95-462f-8309-4719a258379f)

 
---

## 🧠 小结：纹理技术要点汇总

| 技术点     | 说明                                             |
|------------|--------------------------------------------------|
| 采样       | UV ➝ 像素坐标 ➝ 获取颜色                         |
| 过滤       | 控制模糊、锐利效果                               |
| Mipmap     | 多级缩小图，优化远距离纹理显示                   |
| Wrap 模式  | 纹理越界时重复 or 镜像 or Clamp 边缘            |
| 压缩格式   | 影响加载速度与内存占用，需按平台选择             |

---
 



