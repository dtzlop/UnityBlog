# 数学与插值算法总结（Unity常用）

---

## 一、插值类

### 1. 线性插值（Lerp）
- 用法：`Vector3.Lerp(a, b, t)`
- t ∈ [0,1]，表示从 a 过渡到 b
- 常用于：位置、旋转、颜色、血条过渡

### 2. 平滑阻尼插值（SmoothDamp）
- 用法：`Vector3.SmoothDamp(current, target, ref velocity, smoothTime)`
- 更真实的缓动，带速度变化感

### 3. 球面插值（Slerp）
- 用法：`Quaternion.Slerp(q1, q2, t)`
- 适合角度/旋转之间平滑过渡

---

## 二、数学基础函数

### 1. 角度差计算（Angle / SignedAngle）
- `Vector3.Angle(from, to)`：返回夹角（0~180）
- `Vector3.SignedAngle(from, to, axis)`：带正负方向

### 2. 向量计算
- 点积（Dot）：判断方向/夹角（如是否面向目标）
- 叉积（Cross）：判断左右方向（常用于扇形攻击、角色朝向）

---

## 三、技能轨迹与曲线

### 1. 二次贝塞尔曲线
```csharp
Vector3 p0 = start;
Vector3 p1 = control;
Vector3 p2 = end;
Vector3 pos1 = Vector3.Lerp(p0, p1, t);
Vector3 pos2 = Vector3.Lerp(p1, p2, t);
Vector3 bezier = Vector3.Lerp(pos1, pos2, t);
```

### 2. 三次贝塞尔曲线（更复杂的轨迹，类似多段技能轨迹）

---

## 四、常见平滑函数

| 函数                  | 应用场景          |
|-----------------------|-------------------|
| Mathf.Lerp            | 数值平滑过渡      |
| Vector3.Lerp          | 位置平滑          |
| Quaternion.Slerp      | 旋转平滑          |
| Mathf.SmoothStep      | 缓进缓出插值      |
| Mathf.MoveTowards     | 匀速移动          |
| Mathf.DeltaAngle      | 角度差平滑过渡    |

---

## 五、实战举例

- 血条动画：`Lerp(fillAmount, target, Time.deltaTime * speed)`
- 角色转向敌人：`Quaternion.RotateTowards`
- 弹道轨迹飞行：贝塞尔或自定义抛物线
- 技能预警 UI 动效：`SmoothDamp` 控制缩放/透明度
