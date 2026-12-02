# Unity GPU 动画原理与完整实现步骤（万人同屏）

---

## 🎯 一、原理分析

GPU 动画通过将动画运算从 CPU 转移到 GPU，大幅度减少每帧的骨骼计算与内存传输压力，从而实现在 MMO 等多人场景中万人同屏不卡顿的渲染表现。

### ✅ 核心机制：

- **动画数据纹理化（Animation Texture）**：将每帧骨骼矩阵或顶点偏移数据预烘焙到纹理中，每个像素存储矩阵的一行（RGBA 对应 4 个分量）。
- **Shader 动态采样动画**：在 Shader 顶点阶段，根据当前动画时间帧采样贴图数据，计算顶点变换。
- **GPU Instancing**：每个实例独立动画参数，使用统一网格和材质，避免大量 Draw Call。
- **跳过 Animator 系统**：完全绕过 Unity Animator 和 SkinnedMeshRenderer，大幅减轻 CPU 负担。

---

## 🔧 二、完整实现步骤

### 🧱 1. 准备动画数据

#### 🥣 1.1 烘焙动画纹理

- 将 FBX 或 Humanoid 动画导出为每帧的骨骼变换矩阵。
- 写入 `Texture2D`，每 4 个像素为一个 `Matrix4x4`：横向是骨骼（每根骨骼占 4 列），纵向是帧。
- 示例纹理大小：`256 x 256`，可容纳 `64` 骨骼（64 × 4 = 256 列）、`256` 帧。

```csharp
for (int frame = 0; frame < frameCount; frame++) {
    for (int bone = 0; bone < boneCount; bone++) {
        Matrix4x4 m = GetBoneMatrix(bone, frame);
        for (int i = 0; i < 4; i++) {
            animTex.SetPixel(bone * 4 + i, frame, m.GetRow(i));
        }
    }
}
```

#### 💡 建议优化：

- 将多个动作合并入一张贴图，按索引偏移选择动画。
- 贴图建议使用 `RGBAHalf` 精度或 `RGBAFloat`。
- 控制动画帧数，避免大贴图（如固定 60 帧 / 动作）。

---

### 🎨 2. 创建 GPU 动画 Shader

#### 2.1 基础结构：

- 顶点阶段采样矩阵并变换顶点位置。
- 顶点着色器没有屏幕空间导数，无法自动选择 mip，必须用 `tex2Dlod` 显式指定 mip 0（URP 下用 `SAMPLE_TEXTURE2D_LOD`）；`tex2D` 在顶点阶段多数平台会编译失败。
- 采样坐标要和烘焙时对齐：x 对应 `bone * 4 + i`，y 对应帧，并加 0.5 取像素中心。

```hlsl
// _AnimTexSize = (宽, 高)，贴图需关闭 mipmap、Filter 设为 Point
float4x4 SampleBoneMatrix(float animFrame, float boneIndex) {
    float v = (floor(animFrame) + 0.5) / _AnimTexSize.y;
    float baseX = boneIndex * 4.0;

    float4 r0 = tex2Dlod(_AnimTex, float4((baseX + 0.5) / _AnimTexSize.x, v, 0, 0));
    float4 r1 = tex2Dlod(_AnimTex, float4((baseX + 1.5) / _AnimTexSize.x, v, 0, 0));
    float4 r2 = tex2Dlod(_AnimTex, float4((baseX + 2.5) / _AnimTexSize.x, v, 0, 0));
    float4 r3 = tex2Dlod(_AnimTex, float4((baseX + 3.5) / _AnimTexSize.x, v, 0, 0));

    return float4x4(r0, r1, r2, r3);
}
```

#### 2.2 支持 Instancing：

```hlsl
UNITY_INSTANCING_BUFFER_START(Props)
    UNITY_DEFINE_INSTANCED_PROP(float, _AnimFrame)
    UNITY_DEFINE_INSTANCED_PROP(float, _AnimID)
UNITY_INSTANCING_BUFFER_END(Props)
```

---

### 🖥 3. 设置渲染管线

#### 3.1 配置材质：

- 选用 GPU 动画 Shader。
- 模型应包含骨骼索引和权重（绑定骨骼 → 烘焙 → 上传模型）。

#### 3.2 实现动画播放控制：

- 每个实例使用 `MaterialPropertyBlock` 设置动画帧和动画 ID。

```csharp
public class GPUAnimationController : MonoBehaviour {
    private MaterialPropertyBlock mpb;
    private Renderer rend;
    private float animTime;
    public float animSpeed = 1f;
    public float frameRate = 30f;
    public int frameCount = 60;

    void Start() {
        mpb = new MaterialPropertyBlock();
        rend = GetComponent<Renderer>();
    }

    void Update() {
        animTime += Time.deltaTime * animSpeed;
        float frame = (animTime * frameRate) % frameCount;
        mpb.SetFloat("_AnimFrame", frame);
        rend.SetPropertyBlock(mpb);
    }
}
```
 


---
 

