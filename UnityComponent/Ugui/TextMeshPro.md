# TextMeshPro 详细讲解

TextMeshPro（简称 TMP）是 Unity 官方推荐的高级文本渲染系统，取代了传统的 UGUI `Text` 组件，提供了更高质量的文本显示、更丰富的排版功能和更高的性能表现。

---

## 1. 什么是 TextMeshPro？

- 基于 Signed Distance Field（SDF）技术，实现高清晰度的文本渲染。
- 支持复杂的文本样式、渐变、描边、阴影等特效。
- 提供丰富的文本排版选项，如自动换行、字符间距、行间距。
- 支持动态字体和静态字体资产。
- 兼容 UGUI 和 3D 场景文本。

---

## 2. 核心组件

- **TextMeshProUGUI**  
  用于 UI 系统中的文本渲染，挂载在 Canvas 下的 GameObject 上。

- **TextMeshPro**  
  用于 3D 世界空间中的文本渲染，挂载在普通 GameObject 上。

- **TMP Font Asset**  
  字体资产，包含字体纹理和字符信息，支持动态和静态两种类型。

---

## 3. 主要特性

### 3.1 高清晰度文本渲染

- 使用 SDF 技术，文本在任意缩放和分辨率下保持清晰。
- 支持多种材质和字体效果。

### 3.2 丰富的文本格式控制

- 支持富文本标签，如颜色、粗细、斜体、下划线等。
- 支持渐变色、描边、阴影。
- 支持字符间距、单词间距、行间距、对齐方式调整。

### 3.3 性能优化

- 动态字体支持只加载和渲染需要的字符，减少内存占用。
- 支持字体合批，减少 Draw Call。
- 支持文本预生成，提高运行时性能。

### 3.4 多语言支持

- 支持 Unicode 字符集，适合多语言开发。
- 支持竖排文本和复杂脚本（如阿拉伯文、印地语）。

---

## 4. 使用示例

```csharp
using TMPro;
using UnityEngine;

public class TMPExample : MonoBehaviour
{
    public TextMeshProUGUI tmpText;

    void Start()
    {
        // 设置文本内容
        tmpText.text = "Hello <color=#FF0000>TextMeshPro</color>!";

        // 设置字体大小
        tmpText.fontSize = 36;

        // 启用描边
        tmpText.fontSharedMaterial.EnableKeyword("OUTLINE_ON");
        tmpText.outlineColor = Color.black;
        tmpText.outlineWidth = 0.2f;

        // 设置对齐方式
        tmpText.alignment = TextAlignmentOptions.Center;
    }
}

---

## 5. 重要属性与方法

| 属性/方法               | 说明                             |
|------------------------|----------------------------------|
| `text`                 | 设置或获取文本字符串             |
| `fontSize`             | 字体大小                         |
| `color`                | 字体颜色                         |
| `enableWordWrapping`   | 是否自动换行                     |
| `alignment`            | 文本对齐方式（左、中、右等）    |
| `fontStyle`            | 字体样式（粗体、斜体等）         |
| `outlineColor`         | 描边颜色                         |
| `outlineWidth`         | 描边宽度                         |
| `enableVertexGradient` | 是否启用顶点渐变                 |
| `overflowMode`         | 文本溢出处理方式                 |
| `SetText(string, params)` | 格式化文本设置               |

---

## 6. 优化建议

- 使用静态字体资产预生成常用字符，减少运行时开销。
- 减少文本频繁修改，避免重复生成顶点缓冲。
- 合理使用富文本，复杂样式过多会增加性能负担。
- 对于动态长文本，分段加载或分页显示。

---

## 7. 参考资源

- 官方文档: https://docs.unity3d.com/Packages/com.unity.textmeshpro@latest
- TextMeshPro 官方教程视频
- Unity 论坛和社区样例项目

---

🎯 *TextMeshPro 是 Unity UI 文本渲染的行业标准，掌握它能极大提升 UI 质量和性能。*
