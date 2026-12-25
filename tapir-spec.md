# Tapir 引擎规范（0.1 Calf）

> 配套教程：`tapir-tutorial.md`（面向零基础读者；两份文档冲突时以本规范为准）。
> 状态：设计契约。当前仓库尚无引擎代码，本规范中的命令、验收与阈值均为**计划值，未验证**；代码落地后由验收结果回填。

---

## 1. 目标与非目标

### 1.1 目标

- 用 Rust 实现 Tapir 3D 引擎 `0.1`（代号 Calf）：几何优先、渐进细节。
- 任何可见物体以**白面**（L0 `Flat` + Lambert 光照）为基线；材质档位与 LOD 按硬件能力、材质声明、场景预算自动降级。
- 场景对象模型按教程口径提供：`GameObject`、`Scene`、`Transform`、`Mesh`、`MeshRenderer`、`Material`、`Camera`、`Light`、`RigidBody`、`Collider`。
- 原生多后端：基于 `wgpu`，探测顺序 `Vulkan → Metal → DX12 → GL`；Web 端仅 `WebGPU`（不支持 WebGL2）为规划路径。

### 1.2 非目标（0.1 明确不做）

- 不实现物理模拟：`RigidBody` / `Collider` 只作为组件数据。
- 不实现 L1~L3 的真实渲染管线：只交付数据模型与降级决策。
- 不实现阴影、光照探针、全局光照、动画系统、脚本系统、音频。
- 不实现输入交互：只处理窗口关闭事件。
- 不拆分 workspace / 独立 crate。
- 不发布到 crates.io：`tapir` 包名已被无关 crate 占用，发布名待定（见第 2 节）。
- 不验收 Web 构建。

---

## 2. 技术栈与构建约定（锁定）

| 项 | 约定 |
|---|---|
| 语言 | Rust（工具链实测 `rustc 1.101.0` / `cargo 1.101.0`，`stable-x86_64-pc-windows-gnu`） |
| 图形 | `wgpu`（多后端）；浏览器端仅 WebGPU（不支持 WebGL2）；着色器语言 WGSL，naga 负责翻译到 GLSL/MSL/HLSL |
| 窗口 | `winit` |
| 数学 | `glam` 0.25（`Vec3` / `Quat` / `Mat4`） |
| 顶点与 uniform 转换 | `bytemuck` |
| 初始化异步等待 | `pollster` |
| 链接器（Windows GNU） | 项目根 `.cargo/config.toml` 设 `linker = "rust-lld"`（工具链自带；本机无 `gcc` / `link.exe`） |
| 用户工程依赖 | 只需 `tapir` 与 `glam`（教程 3.3）；`wgpu` / `winit` / `bytemuck` / `pollster` 为引擎内部依赖 |
| 依赖变更 | 增删依赖、改版本、改构建配置属于需审批变更 |

> ⚠️ **包名冲突（事实，2026-12-25 查 crates.io API）**：`tapir` 已被无关 crate 占用（描述 "Adding tapping functionality to rust"，最高版本 1.0.1，2020-05-14 更新）。引擎 `0.1` 落地前需决定发布名（例如 `tapir-engine`）或改用本地路径依赖；教程 3.3 的 `tapir = "0.1"` 是目标写法，届时以实际发布方式为准。

---

## 3. 模块地图与依赖方向

`0.1` 是**单 crate** `tapir`，内部模块划分与教程附录 B.1 一致：

```text
tapir（单 crate，0.1 Calf）
├── prelude      常用类型与 trait 的统一导出
├── app          App、WindowConfig、主循环
├── scene        Scene、GameObject、Transform、查询
├── mesh         Mesh、MeshLod、Vertex、Bounds
├── material     Material、SurfaceDetail、档位与降级决策
├── render       wgpu 设备与管线、白面 Lambert 管线、LOD 选择
├── lighting     Light 组件、光照参数打包（0.1 内联在渲染里）
├── physics      RigidBody、Collider 数据组件（0.1 不模拟）
└── assets       Assets 资源管理器、Texture 句柄
```

依赖方向：`app → scene → mesh / material → render`；`lighting`、`physics`、`assets` 只依赖 `scene` 与基础类型；子系统之间不互相依赖。

`0.4`（Adult）目标为 workspace：`tapir`（门面）→ `tapir-scene` / `tapir-render` / `tapir-lighting` / `tapir-physics`（见教程附录 B.2）。

---

## 4. 核心对象模型

### 4.1 GameObject 与组件

- `GameObject` 是可复制的轻量句柄，不借用 `Scene`，可存入变量、作为参数传递。
- 组件：`Transform`、`MeshRenderer`、`Camera`、`Light`、`RigidBody`、`Collider`。同一 `GameObject` 可挂任意组合的不同类型组件。
- `add(component)` 消耗句柄并返回同一个句柄，支持链式调用。

### 4.2 Scene API

| 方法 | 语义 |
|---|---|
| `Scene::new() -> Scene` | 创建空场景 |
| `scene.create_game_object(name: &str) -> GameObject` | 创建空对象 |
| `scene.destroy(obj: GameObject)` | 删除对象，连同其子对象 |
| `scene.find_by_name(name: &str) -> Option<GameObject>` | 按名字查找，找不到返回 `None` |
| `scene.set_parent(child: GameObject, parent: GameObject)` | 建立父子关系 |
| `scene.get::<T>(obj: GameObject) -> Option<&T>` | 取只读组件引用，没有该组件返回 `None` |
| `scene.get_mut::<T>(obj: GameObject) -> Option<&mut T>` | 取可变组件引用，没有该组件返回 `None` |
| `scene.query::<(A, B)>()` | 只读遍历，产出 `(GameObject, &A, &B)`；更多组件同理展开 |
| `scene.query_mut::<(A, B)>()` | 可写遍历，产出 `(GameObject, &mut A, &mut B)` |

### 4.3 Transform 与父子关系

- `Transform { translation: Vec3, rotation: Quat, scale: Vec3 }`。
- `Transform::from_position(x, y, z)` 等价于 `translation = (x, y, z)`、`rotation = Quat::IDENTITY`、`scale = Vec3::ONE`。
- `Transform::from_rotation(q)` 等价于 `translation = Vec3::ZERO`、`rotation = q`、`scale = Vec3::ONE`。
- 世界矩阵 = 父世界矩阵 × 本地矩阵；本地矩阵 = 缩放 × 旋转 × 平移；每帧在场景更新阶段传播。

---

## 5. 坐标系与数学约定

- 右手坐标系，+Y 向上。
- 相机沿本地 -Z 观察。
- `Directional` 与 `Spot` 光源沿光源本地 -Z 照射。
- 裁剪空间深度范围 0..1（wgpu 约定）。
- 角度单位：`Camera::perspective` 的 `fov` 与 `Light::spot` 的锥角用**度**；`Transform` 旋转与 `dt` 用**弧度**。
- 颜色分量：`Color::rgb(r, g, b)` 与 `clear_color` 取 0..1 浮点；`Color::WHITE` 为 `(1.0, 1.0, 1.0)`。

---

## 6. Mesh 与 LOD

### 6.1 数据结构

```rust
pub struct Mesh {
    pub lods: Vec<MeshLod>,   // 从高精度到低精度，至少一项
}

pub struct MeshLod {
    pub level: u8,             // 0 = 最高精度
    pub screen_ratio: f32,     // 屏幕占比阈值，低于则切到下一级
    pub vertices: Vec<Vertex>, // 本档位的顶点
    pub indices: Vec<u32>,     // 本档位的三角形索引
    pub bounds: Bounds,        // 本档位的包围盒（裁剪用）
}

#[repr(C)]
pub struct Vertex {
    pub position: [f32; 3],   // 位置（必须）
    pub normal: [f32; 3],     // 法线（推荐；缺失时 Lambert 无法计算）
}
```

### 6.2 构造

- `Mesh::new(vertices: Vec<Vertex>, indices: Vec<u32>) -> Mesh`：构造只含 LOD 0 的 `Mesh`（`level: 0`、`screen_ratio: 1.0`、`bounds` 自动算出）。
- `Mesh::cube(size: f32) -> Mesh`：边长 `size` 的立方体，单档 LOD 0（12 个三角形；共享顶点 + 每面独立法线 = 24 顶点 + 36 索引）。

### 6.3 LOD 选择

- 按物体屏幕占比与各档 `screen_ratio` 阈值切档：物体越近占比越大用高档，越远占比越小用低档。
- `0.1` 交付：`Mesh` / `MeshLod` 数据模型与 LOD 选择函数；内置几何体只有 LOD 0。

### 6.4 顶点属性上限

每个顶点最多 16 个属性（WebGPU 规范基线，原生端同类限制）；L3 材质使用的顶点属性总数不得超过 16。

| 属性 | 占用槽位 |
|---|---|
| `position` | 1 |
| `normal` | 1 |
| `uv` | 1 |
| `tangent` | 1 |
| `color` | 1 |
| 骨骼权重 + 索引 | 2 |

---

## 7. Material 与档位降级

### 7.1 档位定义

| 档位 | 名称 | 效果 | 成本 |
|---|---|---|---|
| L0 | `Flat` | 纯色面（默认白色） | 最低 |
| L1 | `VertexColored` | 顶点色插值 | 低 |
| L2 | `Textured` | 一张贴图 | 中 |
| L3 | `StandardPbr` | 完整 PBR（多张贴图） | 高 |

### 7.2 SurfaceDetail 枚举

```rust
pub enum SurfaceDetail {
    Flat(Color),                              // L0
    VertexColored,                            // L1
    Textured { albedo: Texture },             // L2
    StandardPbr {                             // L3
        albedo: Texture,
        normal: Option<Texture>,
        metallic_roughness: Option<Texture>,
        ao: Option<Texture>,
        emissive: Option<Texture>,
        metallic: f32,
        roughness: f32,
    },
}
```

- `Material::default()` 等价于 `Material { detail: SurfaceDetail::Flat(Color::WHITE), ..Default::default() }`。
- `MeshRenderer::new(mesh: Mesh, material: Material)`：把几何与材质绑到 `GameObject` 上。

### 7.3 实际档位

```text
实际档位 = min(硬件最高支持档位, 材质声明档位, 场景预算档位)
```

- `0.1` 的硬件最高支持档位 = L0（只有白面管线），因此任何材质在 `0.1` 都落到 L0。
- 场景预算：原生端上限 L3，浏览器端默认上限 L2（见决策 D4），距离越远预算越低。
- `0.1` 交付降级决策函数与 L1~L3 数据模型；L1~L3 真实管线 `0.2` 起交付。

---

## 8. 相机

```rust
pub struct Camera {
    pub projection: Projection,
    pub clear_color: Color,      // 背景色
    pub layer_mask: LayerMask,   // 渲染哪些图层；LayerMask::ALL 为全部
    pub hdr: bool,               // 是否 HDR
    pub priority: u32,           // 多相机顺序
}

pub enum Projection {
    Perspective { fov: f32, near: f32, far: f32 },        // fov 单位：度
    Orthographic { left: f32, right: f32, bottom: f32, top: f32 },
}
```

- 构造：`Camera::perspective(fov, near, far)`、`Camera::orthographic(left, right, bottom, top)`。
- 多相机按 `priority` 升序绘制，后画的覆盖前画的；`hdr` 在 `0.1` 只保留字段，不启用 HDR 管线。
- `0.1` 交付：单相机与多相机排序、`clear_color`、`layer_mask` 过滤。

---

## 9. 光照

### 9.1 Light 构造

| 构造 | 参数 | 说明 |
|---|---|---|
| `Light::directional(color, intensity)` | 颜色、强度 | 平行光，沿本地 -Z 照射 |
| `Light::point(color, intensity, range)` | 颜色、强度、范围 | 点光源，从位置向四周，`range` 为最大影响距离 |
| `Light::spot(color, intensity, range, inner_angle, outer_angle)` | 颜色、强度、范围、内锥角、外锥角（度） | 聚光，沿本地 -Z |
| `Light::ambient(color, intensity)` | 颜色、强度 | 环境光，与位置无关 |

### 9.2 0.1 的光照实现

- 光照**内联在渲染管线**里：Lambert 公式 `max(dot(N, L), 0) × 颜色 × 强度`，无阴影。
- 白面基线 = L0 `Flat` + Lambert，不是 unlit。
- `Light` 组件数据与接口按独立子系统目标形态设计；`0.4` 起由 `tapir-lighting` 产出 `LightingScene` 交给 `tapir-render`。

---

## 10. 物理（0.1 仅数据）

```rust
pub struct RigidBody {
    pub kind: BodyKind,           // Dynamic / Kinematic / Static
    pub mass: f32,
    pub linear_damping: f32,
    pub angular_damping: f32,
}

pub enum BodyKind {
    Dynamic,    // 受力会动
    Kinematic,  // 手动驱动
    Static,     // 永远不动
}

pub struct Collider {
    pub shape: ColliderShape,
    pub friction: f32,
    pub restitution: f32,         // 弹性：0 = 不弹，1 = 完全弹
}

pub enum ColliderShape {
    Cuboid { x: f32, y: f32, z: f32 },
}
```

- `0.1`：只定义组件并允许 `.add(...)` 挂载，**不执行模拟、不写回 `Transform`**；教程 12.3 的掉落示例 `0.2` 起生效。
- `0.2` 计划：自研物理（重力、AABB 碰撞、`Dynamic` / `Kinematic` / `Static` 积分、写回 `Transform`），不引入 `rapier3d`（见决策 D6）。

---

## 11. 应用与主循环

### 11.1 App API

```rust
pub struct WindowConfig {
    pub title: String,
    pub width: u32,
    pub height: u32,
}

impl App {
    pub fn new(config: WindowConfig) -> App;
    pub fn with_scene(self, scene: Scene) -> App;
    pub fn on_update<F: FnMut(&mut Scene, f32) + 'static>(self, f: F) -> App;
    pub fn run(self);
}
```

- `on_update` 回调的 `f32` 为 `dt`（秒），每帧在场景更新阶段调用一次。

### 11.2 帧阶段顺序

```text
输入 → 场景更新 → 物理步进 → 光照准备 → 提取渲染数据 → 渲染 → 呈现
```

- `0.1` 中**物理步进整段跳过**，其余阶段按上表顺序执行。
- 场景更新：Transform 父子传播算出世界矩阵，再调用 `on_update`。

### 11.3 后端探测与日志

- 原生顺序：`Vulkan → Metal → DX12 → GL`；浏览器端仅 `WebGPU`，不支持 WebGL2（无降级路径）。
- 启动日志格式：`[tapir] backend: <Backend>`（例如 `[tapir] backend: Vulkan`）。

### 11.4 输入范围

- `0.1` 只处理窗口关闭事件；键鼠、滚轮、指针锁定、文本输入等交互不在 `0.1` 范围。
- 引入任何输入后，必须按协作规则 §11.3 补齐自动化交互用例并写入第 14 节。

---

## 12. 渲染管线（0.1）

- 管线：白面 Lambert；顶点输入 `position` + `normal`；深度缓冲开启；背面剔除开启。
- 每帧提取：`scene.query::<(Transform, MeshRenderer)>()` → 按相机 `layer_mask` 过滤 → 算实际档位（`0.1` 落 L0）→ 选 LOD → 提交绘制。
- 资源：Mesh 上传为 GPU 缓冲；`0.1` 不需要贴图，`Assets::load_texture(path: &str) -> Texture` 只定义接口，真实加载 `0.2` 起。
- 可读代理指标（供自动验收）：`draw_calls`、`frame_ms`、可见对象数。

---

## 13. 错误处理与日志

- 初始化失败（无可用后端、窗口创建失败）：打印 `[tapir] error: ...` 并以非 0 退出。
- 组件或对象缺失：`get` / `get_mut` / `find_by_name` 返回 `None`，不 panic。
- 日志统一前缀 `[tapir]`。

---

## 14. 验收与测试规范

> 状态：以下命令与断言为**计划**，代码实现后生效，当前未验证。

### 14.1 单元测试

- 命令：`cargo test`，期望全部通过。
- 断言样例：`Transform::from_position(1.0, 2.0, 3.0).translation == Vec3::new(1.0, 2.0, 3.0)`；默认材质档位 = L0；降级函数等于三项最小值；`get_mut` 修改后 `get` 可见；`destroy` 连带删除子对象。

### 14.2 渲染验收（headless，无需人工）

- 命令：`cargo test --test white_cube`。
- 断言：离屏渲染 64×64 白色立方体（方向光斜照），中心区域存在非背景像素且最大亮度落在 `0.1 < luma < 1.0`；背景像素等于 `clear_color`；`draw_calls >= 1`。
- `frame_ms < 100` 为测试环境阈值（假设值，首版实测后回填）。

### 14.3 冒烟运行

- 命令：`cargo run --example rotating_cube -- --frames 3`，退出码 0，日志含 `[tapir] backend:` 一行。

### 14.4 交互自动化

- `0.1` 无输入交互，唯一交互为窗口关闭；引入输入后必须补齐自动化交互用例（点击、按键、拖拽、滚轮、指针锁定等）并写入本节。

### 14.5 记录规则

- 断言未跑绿只能记"未验证"并写明缺哪一项；不得以"应该 / 大概 / 看起来"描述结果。

---

## 15. 路线图

| 版本 | 代号 | 内容 | 验收重点 |
|---|---|---|---|
| 0.1 | Calf | 窗口 + 场景 / 对象 / 组件 + 白面 L0 + LOD 与档位数据模型 + 主循环 + 原生后端 | 白面立方体离屏与窗口冒烟 |
| 0.2 | Calf+ | L1 / L2 管线、贴图加载、自研物理模拟、基础输入 | 贴图与掉落断言、输入自动化 |
| 0.3 | — | L3 PBR、阴影、多场景多相机完善 | PBR 材质与阴影断言 |
| 0.4 | Adult | `tapir-lighting` 独立 crate、探针 / GI、workspace 拆分、Web 构建 | Web 构建与光照子系统断言 |

---

## 16. 文档约定

- `tapir-spec.md`（本文件）：接口契约、边界、验收，AI 执行依据。
- `tapir-tutorial.md`：零基础教学；与规范冲突时以规范为准，并回头修正教程。
- 文档中的命令必须与实际构建命令一致；未验证的命令必须标注"计划 / 未验证"。

---

## 17. 决策记录

### D1 0.1 单 crate 模块化，不拆 workspace

- 放弃的能力：独立版本与独立发布的 crate。
- 什么场景会痛：需要单独替换渲染或物理后端时。
- 翻案阈值：出现第二个使用方，或单 crate 全量编译超过 60 秒（可观测）。
- 依据：假设（0.1 规模小，单 crate 足够）。

### D2 0.1 光照内联，不独立 lighting crate

- 放弃的能力：离线烘焙与可替换光照方案。
- 什么场景会痛：需要烘焙 lightmap 或切换 Deferred 时。
- 翻案阈值：`0.4` Adult 里程碑，或首个阴影需求。
- 依据：事实（教程 11.6 已约定 0.1 内联、0.4 抽取）。

### D3 0.1 不实现物理模拟

- 放弃的能力：0.1 的掉落与碰撞演示。
- 什么场景会痛：教程 12.3 示例在 0.1 无法运行。
- 翻案阈值：`0.2` 里程碑交付物理模拟。
- 依据：事实（2026-12-25 用户决定"物理先不做"）。

### D4 浏览器端场景预算上限默认 L2

- 放弃的能力：浏览器端默认完整 PBR。
- 什么场景会痛：Web 端需要 L3 效果时。
- 翻案阈值：场景预算配置项可调，或 Web 端 L3 需求出现。
- 依据：假设（浏览器显存与带宽预算更保守）。

### D5 方向光与聚光沿本地 -Z

- 放弃的能力：其他朝向约定（如沿 +Z 或指向目标点）。
- 什么场景会痛：对接 glTF 等外部灯光数据时。
- 翻案阈值：接入 glTF `KHR_lights_punctual` 扩展。
- 依据：假设（与相机视线 -Z 约定一致）。

### D6 物理自研，不引入 rapier3d

- 放弃的能力：成熟物理库的稳定性与功能。
- 什么场景会痛：需要凸包、关节、连续碰撞检测时。
- 翻案阈值：`0.2` 物理需求超出 AABB 刚体范围，或自研缺陷影响验收。
- 依据：假设（`0.2` 仅需重力 + AABB 碰撞）；如引入 `rapier3d` 按规则 §2 重新审批。

### D7 文档 API 先于代码锁定

- 放弃的能力：由实现反推 API 的灵活性。
- 什么场景会痛：实现时发现签名需要调整。
- 翻案阈值：实现与规范出现签名冲突时，改规范并同步教程。
- 依据：事实（用户要求先完善规范与教程）。

### D8 浏览器端仅支持 WebGPU，不支持 WebGL2

- 放弃的能力：在不支持 WebGPU 的浏览器上运行。
- 什么场景会痛：用户环境只有 WebGL2 时无法打开。
- 翻案阈值：出现必须覆盖 WebGL2 浏览器的需求。
- 依据：事实（2026-12-25 用户决定：浏览器仅支持 WebGPU，不支持 WebGL2）。
