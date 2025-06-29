# 🎮 MMO 手游常用 Shader 效果分析（标准结构：用处 + 原理 + 实现 + 核心算法）

---

## 1. ✅ 描边 Outline

### 🧩 用处
- 高亮角色、选中单位、交互提示等。

### 🔬 原理
- 利用第二次 Pass 将模型顶点沿法线方向扩张，产生轮廓线。

### 🛠️ 实现
- 多 Pass 渲染；
- 使用 Cull Front 只绘制外壳；
- 着色为纯色描边。

### 🧠 核心算法（法线扩张）
```hlsl
v.vertex.xyz += v.normal * _OutlineWidth;
```

---

## 2. 🔥 溶解 Dissolve

### 🧩 用处
- 死亡消散、传送过程、渐隐技能等。

### 🔬 原理
- 使用噪声图控制透明区域，动态剪裁像素形成溶解感。

### 🛠️ 实现
- 采样 Noise 贴图；
- 利用 `clip()` 判断当前像素是否被剔除；
- 可结合边缘高光。

### 🧠 核心算法
```hlsl
float noise = tex2D(_NoiseTex, uv).r;
clip(noise - _DissolveThreshold);
```

---

## 3. 💥 受击闪白 Flash Hit

### 🧩 用处
- 角色受击反馈、技能命中提示。

### 🔬 原理
- 短时间内用白色或其他颜色覆盖模型颜色。

### 🛠️ 实现
- `lerp(原色, 闪光色, 时间因子)`；
- 搭配脚本控制闪光持续时间。

### 🧠 核心算法
```hlsl
finalColor = lerp(originalColor, flashColor, flashPower);
```

---

## 4. 🌊 UV 扰动（能量流/火焰）

### 🧩 用处
- 魔法、火焰、能量体流动表现。

### 🔬 原理
- 修改 UV 坐标，让贴图视觉上“流动”。

### 🛠️ 实现
- `uv += sin(uv.yx + time)`；
- 使用噪声叠加控制混乱程度。

### 🧠 核心算法
```hlsl
uv += float2(_Time.y * speed, 0);
```

---

## 5. 🌀 圆形扫描波 Scan Wave

### 🧩 用处
- 技能命中地面扩散波、探测范围。

### 🔬 原理
- 以中心点为圆心，计算每个像素的距离并控制透明度或颜色。

### 🛠️ 实现
- `distance(worldPos, center)`；
- 使用 `smoothstep()` 生成波动边缘。

### 🧠 核心算法
```hlsl
float d = distance(worldPos, scanCenter);
float wave = smoothstep(scanRadius - width, scanRadius, d);
```

---

## 6. 🎯 技能预警圈 Ground Decal

### 🧩 用处
- 提示技能范围或AOE攻击落点。

### 🔬 原理
- 将贴图映射到地面，控制其透明与亮度扩散。

### 🛠️ 实现
- 使用 Projector 或 Shader；
- 控制外圈扩散、Alpha 淡入淡出。

### 🧠 核心算法
```hlsl
float alpha = smoothstep(startRadius, endRadius, distance(worldPos, center));
```

---

## 7. 💫 呼吸发光（Rim Pulse）

### 🧩 用处
- 表示激活状态、BUFF、交互对象等。

### 🔬 原理
- 使用边缘光（Rim Lighting）模拟轮廓；
- 同时加上 `sin` 控制节奏闪烁。

### 🛠️ 实现
- `1 - dot(N, V)` 计算边缘强度；
- `abs(sin(time))` 控制强度变化。

### 🧠 核心算法
```hlsl
float rim = pow(1.0 - saturate(dot(normal, viewDir)), 4.0);
color += rim * abs(sin(_Time.y * freq));
```

---

## 8. 🔄 渐隐透明/闪烁

### 🧩 用处
- 隐身单位、幽灵状态、临时虚影。

### 🔬 原理
- 修改 Alpha 值；
- 或使用 `clip()` 方式裁剪像素。

### 🛠️ 实现
- 控制透明度随时间波动；
- 或每帧随机透明实现“抖动”闪烁。

### 🧠 核心算法
```hlsl
color.a = sin(_Time.y * flickerSpeed) * 0.5 + 0.5;
```

---

## 9. ⚡ 飞弹拖尾（Trail）

### 🧩 用处
- 魔法弹道、箭矢轨迹、飞剑残影。

### 🔬 原理
- 使用 TrailRenderer 或 LineRenderer；
- 可配合 Shader 做渐变、扰动。

### 🛠️ 实现
- UV 滚动表示尾部残影；
- 可加溶解边缘、闪烁等特效。

### 🧠 核心算法
```hlsl
uv.x += _Time.y * speed;
color.a *= smoothstep(1.0, 0.0, uv.x);
```

---

## 10. 🌈 技能命中符文 / 地面法阵

### 🧩 用处
- Boss 技能结束后形成残留区域。

### 🔬 原理
- 一张带透明通道的符文贴图铺设于地面；
- 搭配 UV 动态旋转/收缩。

### 🛠️ 实现
- 使用 `RotateUV()` 方法；
- 搭配 Scan + Clip 控制范围。

### 🧠 核心算法
```hlsl
float2 uvRotated = RotateUV(uv, _Time.y * rotSpeed);
clip(tex2D(_RuneTex, uvRotated).a - threshold);
```

---
 

## 11. ⚔️ 武器附魔光效（Edge Glow）

### 🧩 用处
- 强化武器、附魔状态、BUFF 增益。

### 🔬 原理
- 利用模型边缘插值颜色；
- 也可使用 UV 滚动或扰动模拟能量流。

### 🛠️ 实现
- 计算 `dot(N, V)` 获取边缘区域；
- 将 Glow 贴图映射到模型上。

### 🧠 核心算法
```hlsl
float rim = pow(1.0 - saturate(dot(normal, viewDir)), 3.0);
color.rgb += glowTex * rim * glowIntensity;
```

---

## 13. 🧿 虚影拖尾（After Image）

### 🧩 用处
- 闪现、瞬移、Boss 急速冲刺。

### 🔬 原理
- 快速复制当前模型图像，降低 Alpha，延迟消失。

### 🛠️ 实现
- 利用 Object Pool 复制残影对象；
- Shader 中降低透明度、染色。

### 🧠 核心算法
```hlsl
color.rgb *= afterImageColor;
color.a *= afterImageAlpha * (1.0 - ageRatio);
```

---
## 14. ✨ 人物在场景后面高亮

### 🧩 用处
- 当人物被场景遮挡时，自动高亮边缘，提升角色可见性和玩家体验。

### 🔬 原理
- 利用深度缓冲判断人物是否被遮挡；
- 被遮挡时叠加描边或发光效果突出人物轮廓。

### 🛠️ 实现
- 采样摄像机深度纹理，比较人物像素深度与场景深度；
- 判断被遮挡后切换或叠加高亮Shader；
- 可通过双重渲染实现轮廓描边。

### 🧠 核心算法
```hlsl
float sceneDepth = SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, screenUV);
if (sceneDepth < fragmentDepth - depthBias)
{
    color.rgb = lerp(color.rgb, highlightColor.rgb, highlightIntensity);
}
