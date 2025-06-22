# Unity GPU 动画原理与完整实现步骤（万人同屏）

---

## 🎯 一、原理分析

GPU 动画通过将动画运算从 CPU 转移到 GPU，大幅度减少每帧的骨骼计算与内存传输压力，从而实现在 MMO 等多人场景中万人同屏不卡顿的渲染表现。

### ✅ 核心机制：

- **动画数据纹理化（Animation Texture）**：将每帧骨骼矩阵或顶点偏移数据预烘焙到纹理中，每一像素代表一个矩阵的分量。
- **Shader 动态采样动画**：在 Shader 顶点阶段，根据当前动画时间帧采样贴图数据，计算顶点变换。
- **GPU Instancing**：每个实例独立动画参数，使用统一网格和材质，避免大量 Draw Call。
- **跳过 Animator 系统**：完全绕过 Unity Animator 和 SkinnedMeshRenderer，大幅减轻 CPU 负担。

---

## 🔧 二、完整实现步骤

### 🧱 1. 准备动画数据

#### 🥣 1.1 烘焙动画纹理

- 将 FBX 或 Humanoid 动画导出为每帧的骨骼变换矩阵。
- 写入 `Texture2D`，每 4 个像素为一个 `Matrix4x4`。
- 示例纹理大小：`1024 x 256`，可容纳 `256` 帧、`64` 骨骼。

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

```hlsl
float4x4 SampleBoneMatrix(float animFrame, float boneIndex) {
    float row = boneIndex * 4.0 / _AnimTexSize.y;
    float2 uv0 = float2(animFrame / _AnimTexSize.x, row + 0.0 / _AnimTexSize.y);
    float2 uv1 = float2(animFrame / _AnimTexSize.x, row + 1.0 / _AnimTexSize.y);
    float2 uv2 = float2(animFrame / _AnimTexSize.x, row + 2.0 / _AnimTexSize.y);
    float2 uv3 = float2(animFrame / _AnimTexSize.x, row + 3.0 / _AnimTexSize.y);

    float4 r0 = tex2D(_AnimTex, uv0);
    float4 r1 = tex2D(_AnimTex, uv1);
    float4 r2 = tex2D(_AnimTex, uv2);
    float4 r3 = tex2D(_AnimTex, uv3);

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

    void Start() {
        mpb = new MaterialPropertyBlock();
        rend = GetComponent<Renderer>();
    }

    void Update() {
        animTime += Time.deltaTime * animSpeed;
        mpb.SetFloat("_AnimFrame", animTime);
        rend.SetPropertyBlock(mpb);
    }
}
```
 
---

 
 

## 🧪 使用场景

- 大型 MMO 场景（城镇 / 战场）
- 自动战斗 / AI 怪物大军
- 策略类成群兵种渲染
- 地图中非交互装饰角色（村民、观众）

---
 

