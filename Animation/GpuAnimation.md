# Unity GPU 动画原理与完整实现步骤（万人同屏）

## 原理分析

GPU 动画通过将动画计算从 CPU 转移到 GPU，优化大规模角色渲染，适合 MMO 万人同屏场景。其核心原理如下：

- **动画数据存储**：将骨骼动画的变换矩阵或顶点位移预烘焙为动画纹理（Animation Texture）。每行存储一帧动画数据，每列对应一个骨骼或顶点的变换信息（如位置、旋转）。
- **Shader 计算**：在顶点着色器中，根据当前时间和动画索引采样动画纹理，获取变换数据并应用到模型顶点，完成动画效果。
- **GPU Instancing**：通过 GPU Instancing 批量渲染相同模型的多个实例，每个实例使用独立动画参数（如时间偏移、动画 ID），减少 Draw Call。
- **性能优势**：GPU 并行处理数千顶点变换，显著降低 CPU 负载，适合 MMO 中同时渲染大量角色（10,000+）的场景。

## 完整实现步骤

### 1. 准备动画数据

1. **烘焙动画纹理**：
   - 使用工具（如 GPU Animation Baker 插件或自定义脚本）将骨骼动画导出为动画纹理。
   - 格式：RGB（位置）或 RGBA（位置+旋转），大小根据动画长度和骨骼数量确定（示例：512x1024，512 帧 x 100 骨骼）。
   - 压缩：使用 ETC2 或 ASTC 格式，控制贴图大小（1-2MB）。
2. **优化动画数据**：
   - 限制帧数（如 30FPS，2 秒动画约 60 帧）。
   - 合并相似动画（如不同角色的 Idle 动画），共享贴图。
   - 按角色类型（如人类、怪物）分类存储动画纹理，方便管理。

### 2. 创建 GPU 动画 Shader

1. **编写 Shader**：
   - 使用 ShaderLab（URP/HDRP）或 HLSL 编写顶点着色器。
   - 逻辑：根据时间和骨骼索引采样动画纹理，提取变换矩阵，应用到顶点。
   - 示例（简化）：
     ```hlsl
     sampler2D _AnimTex;
     float _AnimTime;
     float _AnimLen;
     float _BoneIndex;

     void vert(inout appdata v, out float4 pos : POSITION) {
         float frame = _AnimTime * _AnimLen;
         float2 uv = float2(frame / _AnimLen, _BoneIndex / _BoneCount);
         float4x4 boneMatrix = SampleAnimTex(_AnimTex, uv);
         pos = mul(boneMatrix, float4(v.vertex, 1.0));
     }
     ```
2. **支持 GPU Instancing**：
   - 启用 `UNITY_INSTANCING_BUFFER`，为每个实例传递动画参数（如 `_AnimTime`、`_AnimID`）。
   - 示例：
     ```hlsl
     UNITY_INSTANCING_BUFFER_START(Props)
         UNITY_DEFINE_INSTANCED_PROP(float, _AnimTime)
         UNITY_DEFINE_INSTANCED_PROP(float, _AnimID)
     UNITY_INSTANCING_BUFFER_END(Props)
     ```

### 3. 设置渲染管线

1. **创建材质与模型**：
   - 为角色模型创建材质，应用 GPU 动画 Shader。
   - 确保模型支持顶点属性（如骨骼索引、权重）。
2. **启用 GPU Instancing**：
   - 在 Mesh Renderer 组件上勾选“Enable GPU Instancing”。
   - 使用 `MaterialPropertyBlock` 动态设置每个实例的动画参数。
3. **实现动画控制**：
   - 编写 C# 脚本管理动画播放，更新动画时间和 ID。
   - 示例：
     ```csharp
     public class GPUAnimationController : MonoBehaviour {
         private MaterialPropertyBlock mpb;
         private Renderer renderer;
         public float animTime;
         public int animID;

         void Start() {
             mpb = new MaterialPropertyBlock();
             renderer = GetComponent<Renderer>();
         }

         void Update() {
             animTime += Time.deltaTime;
             mpb.SetFloat("_AnimTime", animTime);
             mpb.SetInt("_AnimID", animID);
             renderer.SetPropertyBlock(mpb);
         }
     }
     ```
