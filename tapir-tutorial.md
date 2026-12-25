# Tapir 3D 引擎入门教程

> **Tapir（貘）** —— 一只黑白渐变的 3D 引擎。
> 几何优先，渐进细节：任何物体先以白面示人，再依硬件能力逐级加载细节。
>
> 本教程面向**零基础**读者。每一节独立可读，建议按顺序学习。
>
> - 引擎名：**Tapir**（中文：貘）
> - 渲染基础：**wgpu 多后端**（原生 Vulkan/DX12/Metal + 浏览器 WebGPU；不支持 WebGL2）
> - 着色器语言：**WGSL**
> - 版本：教程对应 Tapir `0.1`（代号 Calf）
> - 配套规范：`tapir-spec.md`（与教程冲突时以规范为准）

---

## 目录

| 章节 | 内容 |
|---|---|
| [1. 认识 Tapir](#1-认识-tapir) | 引擎是什么、为什么叫貘 |
| [2. wgpu 与 WebGPU 的区别](#2-wgpu-与-webgpu-的区别) | 理解引擎的渲染底座 |
| [3. 环境搭建](#3-环境搭建) | 安装 Rust、创建工程 |
| [4. Hello Tapir：打开一个窗口](#4-hello-tapir打开一个窗口) | 最小可运行程序 |
| [5. GameObject：万物皆对象](#5-gameobject万物皆对象) | 引擎最基础的操作单元 |
| [6. Transform：位置、旋转、缩放](#6-transform位置旋转缩放) | 对象怎么摆 |
| [7. Scene：管理你的世界](#7-scene管理你的世界) | 场景是什么 |
| [8. Mesh：几何面是地基](#8-mesh几何面是地基) | 从白面开始 |
| [9. Material：从纯白到 PBR](#9-material从纯白到-pbr) | 材质分级详解 |
| [10. Camera：怎么看见](#10-camera怎么看见) | 相机设置 |
| [11. Light：光照子系统](#11-light光照子系统) | 独立的光照 |
| [12. Physics：物理子系统](#12-physics物理子系统) | 独立的物理 |
| [13. 主循环：一帧发生了什么](#13-主循环一帧发生了什么) | 引擎的心脏 |
| [14. 完整示例：旋转的立方体](#14-完整示例旋转的立方体) | 把所有知识串起来 |
| [15. 常见问题 FAQ](#15-常见问题-faq) | 新手最容易踩的坑 |
| [附录 A：术语速查](#附录-a术语速查) | 一句话解释 |
| [附录 B：Crate 地图](#附录-bcrate-地图) | 引擎内部结构 |
| [附录 C：Web 构建指南](#附录-cweb-构建指南) | 编译到浏览器 |

---

## 1. 认识 Tapir

### 1.1 为什么叫 Tapir（貘）

貘是一种黑白两色的动物：**幼崽是黑白条纹，长大变成纯色**。

这和 Tapir 引擎的核心设计一模一样：

```text
白面基线 ──► 精细纹理
（幼崽条纹） （成年纯色）
```

**任何 3D 物体，先保证"能看见轮廓"，再谈好不好看。** 这就是 Tapir 的哲学。

### 1.2 Tapir 的特点

| 特点 | 说明 |
|---|---|
| **几何优先** | 看得见的东西，本质都是 Mesh（几何面） |
| **渐进细节** | 画质从白面 → 贴图 → PBR，随硬件自动升降 |
| **模块独立** | 渲染、光照、物理各自独立，互不干扰 |
| **多后端** | 基于 `wgpu`，原生 Vulkan/DX12/Metal + 浏览器 WebGPU（不支持 WebGL2） |
| **跨平台** | 一套代码，多处运行 |

### 1.3 你将要学的核心对象

```text
GameObject（游戏对象） ← 引擎里的一切
├── Transform 位置 / 旋转 / 缩放
├── MeshRenderer 显示什么几何
├── Camera 相机参数
├── Light 光源参数
├── RigidBody 物理刚体
└── Collider 碰撞体
```

> 💡 **提示**：不要被这么多组件吓到。它们每一个都很简单，学完这 15 节你就全掌握了。

---

## 2. wgpu 与 WebGPU 的区别

**这一节很重要**。很多新手会把 `wgpu` 和 `WebGPU` 搞混。理解它们的区别，就能理解 Tapir 为什么选 `wgpu` 做渲染底座。

### 2.1 一句话区分

> **WebGPU 是一份"设计规范"，`wgpu` 是这份规范在 Rust 里的"一个实现"——而且它还额外支持原生平台。**

### 2.2 WebGPU：W3C 的标准规范

- **是什么**：W3C 制定的图形 API 标准
- **做什么**：定义"现代图形 API 应该长什么样"
- **在哪**：浏览器里通过 JavaScript 的 `navigator.gpu` 使用
- **实现者**：Chrome 用 Dawn（C++）、Firefox 用 `wgpu-core`（Rust）

**WebGPU 本身不是一个可以 `cargo add` 的库**，它只是"图纸"。

### 2.3 wgpu：Rust 中的实现 + 多后端

`wgpu` 是完全对标 WebGPU 规范的 Rust 实现，但它的能力**超出** WebGPU：

| 编译目标 | wgpu 底层做什么 |
|---|---|
| **原生（Windows/macOS/Linux）** | 通过 `wgpu-hal` 翻译到 Vulkan / DX12 / Metal |
| **浏览器（wasm32）** | 绕过 `wgpu-core/hal`，直接驱动 `navigator.gpu` |

> ⚠️ **注意**：浏览器端**仅支持 WebGPU，不支持 WebGL2**，没有降级路径；不支持 WebGPU 的浏览器不在支持范围内。

**关键结论**：你写的 WebGPU 风格代码，在原生环境底层跑的是 Vulkan/DX12/Metal，在浏览器里跑的是浏览器实现的 WebGPU。

### 2.4 为什么 Tapir 选 wgpu 多后端

```text
tapir-render（写一份渲染代码）
      │ 只依赖 wgpu API
      ▼
wgpu（统一抽象层）
      ├── Vulkan（原生）
      ├── Metal（原生）
      ├── DX12（原生）
      └── WebGPU（浏览器）
```

- ✅ **一套渲染代码**，原生和浏览器都能跑
- ✅ **原生端不浪费硬件**（能用 Vulkan 的能力全用上）
- ✅ **浏览器端以 WebGPU limits 为能力基线**（不支持 WebGL2，见 2.3）
- ✅ **着色器统一写 WGSL**（`wgpu` 内部用 naga 翻译到 GLSL/MSL/HLSL）

> 💡 **记忆点**：`wgpu` 就像"图形 API 的快递员"——你在包裹上写一次地址（WGSL + 渲染逻辑），它负责送到 Vulkan/DX12/Metal/WebGPU 的任何一个收件人。

---

## 3. 环境搭建

### 3.1 安装 Rust

```bash
# Linux / macOS
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 验证
rustc --version
cargo --version
```

Windows 用户去 rustup.rs 下载安装包。

### 3.2 创建工程

```bash
cargo new tapir_demo
cd tapir_demo
```

### 3.3 添加依赖

编辑 `Cargo.toml`：

```toml
[dependencies]
tapir = "0.1"      # Tapir 引擎门面 crate
glam = "0.25"      # 数学库（向量/矩阵）
```

> ⚠️ **注意**：Tapir `0.1` 目前只有规范与教程，引擎代码尚未实现、也未发布；crates.io 上名为 `tapir` 的包是无关 crate（1.0.1，2020 年更新），不要直接 `cargo add tapir`。上面的 `tapir = "0.1"` 是目标写法，发布名与引入方式以实际发布为准（见 `tapir-spec.md` 第 2 节）。

### 3.4 可选：安装 Web 构建工具（想跑浏览器时用）

```bash
cargo install wasm-pack       # 打包 wasm 到浏览器
cargo install trunk           # 更方便的 wasm 应用构建工具
```

如果只学原生开发，可以跳过这一步。

### 3.5 本教程的代码风格

本教程代码是教程风格——重点展示结构，省略部分样板。真实项目里，错误处理、资源清理等细节需要你自己补。

---

## 4. Hello Tapir：打开一个窗口

### 4.1 目标

运行程序后，屏幕上出现一个 800×600 的窗口，背景是深灰色。

### 4.2 代码

```rust
use tapir::prelude::*;

fn main() {
    // 1. 配置窗口
    let config = WindowConfig {
        title: "我的第一个 Tapir 程序".to_string(),
        width: 800,
        height: 600,
    };

    // 2. 启动引擎
    App::new(config).run();
}
```

### 4.3 运行结果

```text
┌──────────────────────────────
│ 我的第一个 Tapir 程序
│
│       （深灰色背景）
│
└──────────────────────────────
```

### 4.4 要点

| 要点 | 说明 |
|---|---|
| `WindowConfig` | 只控制窗口本身，不含 3D 内容 |
| `App::new(...).run()` | 进入主循环，程序不会自己退出 |
| 关闭窗口 | 程序结束 |

### 4.5 引擎启动了哪些后端？

Tapir 启动时会自动探测可用后端，你不需要指定。大致顺序：

```text
原生：Vulkan → Metal → DX12 → GL
浏览器：仅 WebGPU（不支持 WebGL2）
```

日志里会打印实际选中的后端，比如 `[tapir] backend: Vulkan`。

> 🎯 **本节总结**：`App` 是引擎入口，封装了窗口 + 主循环 + 后端选择。`use tapir::prelude::*;` 是最常用的导入方式。

---

## 5. GameObject：万物皆对象

### 5.1 概念

`GameObject`（游戏对象） 是 Tapir 提供给你的最基础操作单元。

它本身几乎什么都不做，价值在于挂载组件。一个 `GameObject` 可以是：

- 📷 一个相机
- 💡 一个光源
- 📦 一个 3D 模型
- 🧱 一个物理刚体
- 👻 一个空对象（只有位置，什么都不显示）

它们的区别，只在于挂了哪些组件。

### 5.2 创建 GameObject

```rust
let mut scene = Scene::new();

// 创建一个空对象，给定一个名字
let obj = scene.create_game_object("hero");
```

> 💡 **提示**：`GameObject` 是一个轻量句柄（可复制），不借用 `Scene`，所以可以自由地存进变量、当作参数传递。

### 5.3 挂载组件

```rust
scene.create_game_object("hero")
    .add(Transform::from_position(0.0, 0.0, 0.0))
    .add(MeshRenderer::new(Mesh::cube(1.0), Material::default()));
```

> 💡 **提示**：`add` 消耗句柄并返回同一个句柄，所以可以链式调用多个 `add`；想保留句柄时，直接 `let obj = ...` 接住即可。

### 5.4 组件一览

| 组件 | 作用 | 挂上后效果 |
|---|---|---|
| `Transform` | 位置、旋转、缩放 | 对象可被摆放到空间里 |
| `MeshRenderer` | 引用 Mesh + Material | 对象看得见 |
| `Camera` | 相机参数 | 对象变成"观察者" |
| `Light` | 光源参数 | 对象发光 |
| `RigidBody` | 物理刚体 | 对象参与物理模拟 |
| `Collider` | 碰撞体 | 对象能发生碰撞 |

> 💡 **提示**：`GameObject` 可以有任意组合的组件。比如一个 `GameObject` 可以同时有 `Camera` 和 `Light`（一个"会发光的相机"）。

### 5.5 获取组件

```rust
// 只读
let t = scene.get::<Transform>(obj).unwrap();
println!("位置是 {:?}", t.translation);

// 需要修改时用 get_mut
let mut t = scene.get_mut::<Transform>(obj).unwrap();
t.translation = Vec3::new(1.0, 0.0, 0.0);
```

`get` 按组件类型取只读引用，`get_mut` 取可变引用；对象身上没有该组件时都返回 `None`。

### 5.6 本节总结

| 要点 | 记住它 |
|---|---|
| GameObject 是容器 | 本身没行为，靠组件 |
| 组件组合出不同角色 | 相机、光源、模型都是组件堆出来的 |
| 可查询 | `scene.get::<T>(obj)` 读组件、`scene.get_mut::<T>(obj)` 改组件，都返回 `Option` |

---

## 6. Transform：位置、旋转、缩放

### 6.1 概念

Transform 描述物体在 3D 空间中的位姿，由三个量组成：

| 字段 | 类型 | 说明 |
|---|---|---|
| `translation` | `Vec3` | 位置（x, y, z） |
| `rotation` | `Quat` | 旋转（四元数） |
| `scale` | `Vec3` | 缩放（x, y, z 方向） |

### 6.2 创建

```rust
// 最常用：只在某个位置放一个物体
let t = Transform::from_position(1.0, 2.0, 3.0);

// 只设旋转：位置在原点，缩放为 1
let t = Transform::from_rotation(Quat::from_rotation_y(std::f32::consts::FRAC_PI_2));

// 带旋转（完整写法）
let t = Transform {
    translation: Vec3::new(1.0, 0.0, 0.0),
    rotation: Quat::from_rotation_y(std::f32::consts::FRAC_PI_2), // 绕 Y 轴转 90°
    scale: Vec3::ONE,
};
```

`Transform::from_position(x, y, z)` 等价于 `translation = (x, y, z)`、`rotation = Quat::IDENTITY`、`scale = Vec3::ONE`；`Transform::from_rotation(q)` 等价于 `translation = Vec3::ZERO`、`rotation = q`、`scale = Vec3::ONE`。

### 6.3 父子关系

一个物体可以挂在另一个物体下面，跟随它一起动：

```rust
// 父物体：英雄
let hero = scene.create_game_object("hero")
    .add(Transform::from_position(0.0, 0.0, 0.0));

// 子物体：英雄手里的剑
let sword = scene.create_game_object("sword")
    .add(Transform::from_position(0.5, 1.0, 0.0));

// 把剑挂在英雄下面
scene.set_parent(sword, hero);
```

现在，移动英雄时，剑会自动跟着移动。旋转英雄，剑也会跟着转。

### 6.4 世界矩阵

Transform 最终会被转换为一个 `Mat4` 矩阵，渲染时用它对顶点做变换：

```text
世界矩阵 = 父世界矩阵 × 本地矩阵
本地矩阵 = 缩放 × 旋转 × 平移
```

> ⚠️ **注意**：你不需要手动算矩阵，引擎会自动处理，只需要设置 `translation` / `rotation` / `scale`。

### 6.5 本节总结

```rust
// 常用操作速查
transform.translation = Vec3::new(1.0, 0.0, 0.0);   // 移动
transform.rotation = Quat::IDENTITY;                 // 重置旋转
transform.scale = Vec3::ONE;                         // 重置缩放
```

---

## 7. Scene：管理你的世界

### 7.1 概念

`Scene`（场景） 是一个容器，管理所有 `GameObject`。一个游戏可以有多个场景（"主世界"、"UI 世界"、"加载界面"）。

### 7.2 常用操作

```rust
let mut scene = Scene::new();

// ── 创建 ──
let obj = scene.create_game_object("cube");

// ── 查找 ──
let obj = scene.find_by_name("cube").unwrap();       // 按名字（找不到返回 None）
let t = scene.get::<Transform>(obj).unwrap();        // 按组件类型读（没有该组件返回 None）
let t = scene.get_mut::<Transform>(obj).unwrap();    // 要修改组件时用 get_mut

// ── 删除 ──
scene.destroy(obj);                                  // 会连同子对象一起删

// ── 查询（同时匹配多个组件）──
for (obj, transform, renderer) in scene.query::<(Transform, MeshRenderer)>() {
    // 元组第一项是对象句柄，后两项是组件引用
}
```

> 💡 **提示**：`query` 给出的是组件引用，遍历时只读；需要在遍历中修改组件时用 `scene.query_mut::<(Transform, MeshRenderer)>()`。

### 7.3 场景的职责

| 职责 | 说明 |
|---|---|
| 持有对象 | 管理 GameObject 的生命周期 |
| 驱动更新 | 每帧执行系统：Transform 传播 → 脚本 → 动画 |
| 提供查询 | 让系统能批量找到感兴趣的对象 |

### 7.4 多场景示例

```rust
// 主场景：游戏世界
let mut main_scene = Scene::new();

// UI 场景：单独渲染，独立相机
let mut ui_scene = Scene::new();
ui_scene.create_game_object("hud")
    .add(Camera::orthographic(-1.0, 1.0, -1.0, 1.0));

// 两个场景各自独立更新、独立渲染
```

> 💡 **提示**：不同场景之间完全隔离，一个场景里的操作不会影响另一个。这是做 UI 层的标准做法。

---

## 8. Mesh：几何面是地基

### 8.1 概念

`Mesh`（网格） 描述一个 3D 物体的几何形状——只包含顶点和面，不包含颜色。

这是整个 Tapir 引擎最重要的概念：

> 任何看得见的东西，本质都是 `Mesh`。
> `Mesh` 只描述"长什么样"，不描述"表面有多细"。

### 8.2 Mesh 里有什么

```text
Mesh
└── lods: Vec<MeshLod>      ← 细节层级（从高精度到低精度，至少一项）

MeshLod
├── level                   ← 0 = 最高精度
├── screen_ratio            ← 屏幕占比阈值，低于则切到下一级
├── vertices                ← 顶点数组（位置 + 法线）
├── indices                 ← 三角形索引（面）
└── bounds                  ← 包围盒（裁剪用）
```

`Mesh::new(vertices, indices)` 会构造一个只含 LOD 0 的 `Mesh`（`level: 0`、`screen_ratio: 1.0`、包围盒自动算出）；`Mesh::cube(1.0)` 同理，内置几何体都只有一档。

### 8.3 最简单的顶点

```rust
#[repr(C)]
struct Vertex {
    position: [f32; 3],   // 位置（必须）
    normal:   [f32; 3],   // 法线（可选，但推荐）
}
```

> ⚠️ **注意**：只需要 `position` 就能渲染出白面。`normal` 是让表面看起来有立体感的关键——没有它，光照无法算。

### 8.4 手工构造一个三角形

```rust
let vertices = vec![
    Vertex { position: [ 0.0,  0.5, 0.0], normal: [0.0, 0.0, 1.0] },
    Vertex { position: [-0.5, -0.5, 0.0], normal: [0.0, 0.0, 1.0] },
    Vertex { position: [ 0.5, -0.5, 0.0], normal: [0.0, 0.0, 1.0] },
];

let indices = vec![0, 1, 2];   // 一个三角形

let mesh = Mesh::new(vertices, indices);
```

### 8.5 一个立方体有多少个三角形

12 个三角形 = 6 个面 × 每面 2 个三角形

- 如果用独立顶点：36 个顶点
- 如果共享顶点 + 每面独立法线：24 个顶点 + 36 个索引

手写很麻烦，引擎内置了 `Mesh::cube()`：

```rust
let cube = Mesh::cube(1.0);   // 边长 1.0 的立方体
```

### 8.6 Mesh LOD（细节层级）

一个 Mesh 可以有多个精度版本：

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
```

工作原理：

```text
物体离相机近  → 屏幕占比大 → 用 LOD 0（高精度）
物体离相机远  → 屏幕占比小 → 用 LOD 1/2/3（低精度）
```

### 8.7 顶点属性的上限（重要约束）

wgpu 多后端有一个基线约束：每个顶点最多 16 个属性（这是 WebGPU 规范的下限，原生端也有类似限制）。

这意味着 L3 材质使用的顶点属性总数不得超过 16。常见属性占用：

| 属性 | 占用槽位 |
|---|---|
| `position` | 1 |
| `normal` | 1 |
| `uv` | 1 |
| `tangent` | 1 |
| `color` | 1 |
| 骨骼权重 + 索引 | 2 |

够用，但如果你要加很多自定义属性，要小心预算。

> 🎯 **本节总结**：`Mesh` = 顶点 + 索引。它永远是纯几何，白色只是默认材质的第 0 档。

---

## 9. Material：从纯白到 PBR

### 9.1 概念

`Material`（材质） 决定 Mesh 的表面看起来是什么样子。它和 Mesh 完全独立——同一个 Mesh 可以挂不同 Material。

### 9.2 材质分级：四级细节

这是 Tapir 的核心设计之一。细节不是开关，而是档位。

| 档位 | 名称 | 效果 | 成本 |
|---|---|---|---|
| L0 | `Flat` | 纯色面（默认白色） | 最低 |
| L1 | `VertexColored` | 顶点色插值 | 低 |
| L2 | `Textured` | 一张贴图 | 中 |
| L3 | `StandardPbr` | 完整 PBR（多张贴图） | 高 |

### 9.3 默认材质（L0）

```rust
// 这就是引擎默认的材质
let mat = Material::default();
// 等价于：
let mat = Material {
    detail: SurfaceDetail::Flat(Color::WHITE),
    ..Default::default()
};
```

你什么都不用做，任何 Mesh 挂上默认材质就是白色的——这就是引擎的最低可用渲染。

### 9.4 改成红色（还是 L0）

```rust
let mat = Material {
    detail: SurfaceDetail::Flat(Color::rgb(1.0, 0.0, 0.0)),
    ..Default::default()
};
```

### 9.5 升级到贴图（L2）

```rust
// assets 是资源管理器（Assets）：负责把磁盘上的图片加载成贴图句柄
let albedo = assets.load_texture("rock_albedo.ktx2");

let mat = Material {
    detail: SurfaceDetail::Textured { albedo },
    ..Default::default()
};
```

> 💡 **提示**：教程里统一用变量名 `assets` 指代资源管理器，`load_texture(path)` 返回 `Texture` 贴图句柄；资源管理器本身的完整用法不在本教程范围内。

### 9.6 完整 PBR（L3）

```rust
let mat = Material {
    detail: SurfaceDetail::StandardPbr {
        albedo: assets.load_texture("rock_albedo.ktx2"),
        normal: Some(assets.load_texture("rock_normal.ktx2")),
        metallic_roughness: Some(assets.load_texture("rock_mr.ktx2")),
        ao: None,
        emissive: None,
        metallic: 0.0,
        roughness: 0.8,
    },
    ..Default::default()
};
```

### 9.7 实际生效档位：自动降级

引擎每帧会给每个物体算一个实际档位：

```text
实际档位 = min(
    硬件最高支持档位,       // 低端机可能只支持 L2
    材质本身声明的档位,     // 你写的是 L3
    场景预算给出的档位,     // 距离太远就降级
)
```

举例：

| 硬件 / 后端 | 距离 | 实际档位 |
|---|---|---|
| 高端 Vulkan | 近 | L3（完整 PBR） |
| 浏览器 WebGPU | 近 | L2（只有贴图） |
| 高端 Vulkan | 远 | L1（顶点色就够） |
| 低端 Vulkan | 近 | L2 |

> 💡 **提示**：浏览器 WebGPU 的硬件能力与原生端同级（见 2.3），它落在 L2 是因为 Tapir 默认把浏览器端的**场景预算上限**设为 L2（显存与带宽预算更保守）；需要 L3 时可在场景设置里提高预算上限。

你写高配，不用操心低配。

### 9.8 本节总结

| 要点 | 记住它 |
|---|---|
| 材质和 Mesh 独立 | 同一个 Mesh 可以换材质 |
| 默认就是白色 | 不用配任何东西就能看见 |
| 档位自动降级 | 写高配，跑低配，不用改代码 |

---

## 10. Camera：怎么看见

### 10.1 概念

`Camera`（相机） 决定从哪个角度看、看到什么范围。它本质就是挂在 `GameObject` 上的一个组件。

### 10.2 透视相机

```rust
let camera = scene.create_game_object("main_camera")
    .add(Transform::from_position(0.0, 3.0, 8.0))
    .add(Camera::perspective(60.0, 0.1, 1000.0));
    //                        │     │      └── 远平面
    //                        │     └───────── 近平面
    //                        └─────────────── 视场角（度）
```

### 10.3 正交相机

用于 2D 或 UI：

```rust
let camera = scene.create_game_object("ui_camera")
    .add(Camera::orthographic(-1.0, 1.0, -1.0, 1.0));
    //                          左    右   下    上
```

### 10.4 完整配置

```rust
let cam = Camera {
    projection: Projection::Perspective { fov: 60.0, near: 0.1, far: 1000.0 },
    clear_color: Color::rgb(0.1, 0.1, 0.15),   // 背景色
    layer_mask: LayerMask::ALL,                 // 渲染哪些图层
    hdr: false,                                  // 是否 HDR
    priority: 0,                                 // 多相机顺序
};
```

### 10.5 多相机

一个场景可以有多个相机，渲染时按 `priority` 排序，后画的覆盖前画的：

```rust
// 主相机（priority 0）
// 小地图相机（priority 10，画在右上角）
// UI 相机（priority 20，画在最上层）
```

### 10.6 本节总结

```rust
// 最常用的相机配置
Camera::perspective(60.0, 0.1, 1000.0)
```

挂上 `Transform`，它就能看见世界了。

---

## 11. Light：光照子系统

### 11.1 概念区分

光相关的有两样东西，别混淆：

| 概念 | 是什么 | 在哪 |
|---|---|---|
| `Light` 组件 | 纯数据：类型、颜色、强度 | 挂在 `GameObject` 上 |
| 光照子系统 | 行为：算阴影、算探针、产出光照数据 | 目标形态是独立的 `tapir-lighting` crate（`0.1` 内联在渲染管线，`0.4` 独立，见 11.6） |

> 💡 **类比**：`RigidBody` 是数据，物理引擎是行为。完全一样的结构。

### 11.2 四种光源

| 类型 | 特点 | 场景举例 |
|---|---|---|
| `Directional` | 平行光（像太阳） | 室外场景的主光源 |
| `Point` | 点光源（向四周发光） | 灯泡、火把 |
| `Spot` | 聚光（锥形） | 手电筒、舞台灯 |
| `Ambient` | 环境光（无处不在） | 阴天散射光 |

### 11.3 创建光源

```rust
// 太阳光（方向光）：颜色、强度
scene.create_game_object("sun")
    .add(Transform::from_rotation(
        Quat::from_rotation_x(-std::f32::consts::FRAC_PI_4)  // 斜照
    ))
    .add(Light::directional(Color::WHITE, 3.0));
    //                          │          └── 强度
    //                          └───────────── 颜色

// 一个灯泡（点光源）：颜色、强度、范围
scene.create_game_object("lamp")
    .add(Transform::from_position(0.0, 2.0, 0.0))
    .add(Light::point(Color::rgb(1.0, 0.9, 0.7), 50.0, 10.0));

// 手电筒（聚光）：颜色、强度、范围、内锥角、外锥角（度）
scene.create_game_object("flashlight")
    .add(Transform::from_position(0.0, 1.5, 0.0))
    .add(Light::spot(Color::WHITE, 80.0, 20.0, 15.0, 30.0));

// 环境光：颜色、强度
scene.create_game_object("ambient")
    .add(Light::ambient(Color::rgb(0.4, 0.45, 0.5), 0.3));
```

> 💡 **提示**：`Directional` 和 `Spot` 都有方向——方向取光源物体本地坐标的 -Z 轴（与相机视线的约定一致），所以用 `Transform` 的旋转来摆方向。

### 11.4 光照子系统做什么

```text
Scene（Light 组件）
      │ 光照子系统提取光源
      ▼
tapir-lighting
├── 阴影图生成
├── 光照探针
├── 全局光照（可选）
└── 组装光照数据
      │ LightingScene
      ▼
tapir-render（只负责画，不管算）
```

> 💡 **提示**：上图是光照子系统的目标形态；`0.1` 里这一步内联在渲染管线中（见 11.6），`0.4` 起才独立为 `tapir-lighting`。

关键点：渲染层完全不知道这些光是怎么算出来的——是实时阴影、烘焙光照还是探针采样，渲染层只看到最终数据。

### 11.5 为什么光照要独立

| 好处 | 说明 |
|---|---|
| 可离线烘焙 | 不需要渲染窗口就能算 lightmap |
| 方案可替换 | Forward / Deferred / 光追随意换，渲染层不变 |
| 降级更细 | 关阴影、关 GI 不影响渲染管线的其他部分 |
| 独立测试 | 用假场景就能测光照数学 |

### 11.6 白面也需要光

回看第 8 节的"白面"——它不是纯 unlit，而是靠简单光照公式（Lambert）照亮的白面。

> ⚠️ **注意**：Tapir `0.1`（Calf 幼崽版）里，这层最基础的光照**内联在渲染管线里**，`tapir-lighting` 要到 `0.4`（Adult 成年版）才成为真正独立的 crate；但 `Light` 组件从 `0.1` 起就放在 Scene 里，接口按独立子系统的目标形态设计，后续抽取不影响你写的代码。

---

## 12. Physics：物理子系统

### 12.1 概念

物理子系统负责模拟刚体运动、碰撞、重力。和光照一样，它是独立 crate：

```text
Scene（RigidBody + Collider 组件）
      ▼
tapir-physics
      ▼
写回 Transform
```

> ⚠️ **注意**：Tapir `0.1`（Calf）**不实现物理模拟**：`RigidBody` / `Collider` 只作为组件数据定义并挂到 `GameObject` 上，`tapir-physics` 的模拟从 `0.2` 起交付。本节 12.3 的掉落示例在 `0.2` 之后才能看到效果。

### 12.2 两个组件

`RigidBody`（刚体）：描述"这个物体怎么运动"

```rust
RigidBody {
    kind: BodyKind::Dynamic,   // Dynamic 受力会动 / Kinematic 手动动 / Static 永远不动
    mass: 1.0,
    linear_damping: 0.1,
    angular_damping: 0.1,
}
```

`Collider`（碰撞体）：描述"这个物体是什么形状"

```rust
Collider {
    shape: ColliderShape::Cuboid { x: 0.5, y: 0.5, z: 0.5 },
    friction: 0.5,
    restitution: 0.3,          // 弹性（0 = 不弹，1 = 完全弹）
}
```

> 💡 **提示**：两个组件都直接 `.add(...)` 挂到 `GameObject` 上，一个物体可以同时挂 `RigidBody` 和 `Collider`。

### 12.3 创建一个会掉落的盒子

下面创建地面和盒子（`0.2` 起可运行；`0.1` 只保存组件数据，不会发生下落）。`0.2` 运行后，盒子会在重力作用下落到地面上并停住（静态刚体不受重力影响）。

```rust
// 地面（静态，不会动）
scene.create_game_object("ground")
    .add(Transform::from_position(0.0, -0.5, 0.0))
    .add(RigidBody {
        kind: BodyKind::Static,
        mass: 1.0,
        linear_damping: 0.1,
        angular_damping: 0.1,
    })
    .add(Collider {
        shape: ColliderShape::Cuboid { x: 5.0, y: 0.5, z: 5.0 },
        friction: 0.5,
        restitution: 0.3,
    });

// 掉落的盒子（动态，受重力影响）
scene.create_game_object("box")
    .add(Transform::from_position(0.0, 4.0, 0.0))
    .add(RigidBody {
        kind: BodyKind::Dynamic,
        mass: 1.0,
        linear_damping: 0.1,
        angular_damping: 0.1,
    })
    .add(Collider {
        shape: ColliderShape::Cuboid { x: 0.5, y: 0.5, z: 0.5 },
        friction: 0.5,
        restitution: 0.3,
    });
```

### 12.4 本节总结

| 要点 | 记住它 |
|---|---|
| 刚体是数据 | `RigidBody` 描述怎么运动，`Collider` 描述什么形状 |
| 物理是子系统 | 模拟在 `tapir-physics` 里做，结果写回 `Transform` |
| 0.1 先不做 | `0.1` 只定义组件数据，不做模拟；掉落效果 `0.2` 起可见 |

---

## 13. 主循环：一帧发生了什么

### 13.1 一帧的阶段

引擎启动后进入主循环，每一帧按固定顺序执行：

```text
输入 → 场景更新 → 物理步进 → 光照准备 → 提取渲染数据 → 渲染 → 呈现
```

`0.1`（Calf）里，**物理步进整段跳过**，其余阶段按上述顺序执行。

### 13.2 各阶段职责

| 阶段 | 做什么 | 由谁负责 |
|---|---|---|
| 输入 | 收集窗口事件；`0.1` 只处理窗口关闭 | `tapir::app` |
| 场景更新 | Transform 父子传播算出世界矩阵；调用 `on_update` 回调（脚本 / 动画入口） | `tapir::scene` |
| 物理步进 | `0.1` 跳过；`0.2` 起由 `tapir::physics` 模拟并写回 `Transform` | `tapir::physics` |
| 光照准备 | `0.1` 把 `Light` 组件数据打包成 Lambert 光照参数；`0.4` 起由 `tapir-lighting` 产出 `LightingScene` | `tapir::lighting` |
| 提取渲染数据 | 按相机 `layer_mask` 过滤，算每个物体的实际材质档位与 LOD | `tapir::render` |
| 渲染 | 提交 wgpu 绘制（`0.1` 只有白面 Lambert 管线） | `tapir::render` |
| 呈现 | 交换缓冲，进入下一帧 | `tapir::app` |

### 13.3 帧时间与 dt

`on_update` 回调的第二个参数 `dt` 是上一帧到这一帧的秒数。所有"随时间变化"的逻辑都用 `dt` 乘，不要按帧数累加：

```rust
// 每秒转 1 弧度，与帧率无关
t.rotation = Quat::from_rotation_y(dt) * t.rotation;
```

### 13.4 后端探测与日志

启动时按顺序探测可用后端并打印一行日志：

```text
[tapir] backend: Vulkan
```

顺序：原生 `Vulkan → Metal → DX12 → GL`；浏览器端仅支持 WebGPU，不支持 WebGL2（与 4.5 一致）。你不需要手动指定。

### 13.5 本节总结

> 🎯 **本节总结**：一帧固定经过 输入 → 场景 → 物理 → 光照 → 提取 → 渲染 → 呈现；`Scene` 存数据，各阶段从 Scene 取；`0.1` 跳过物理步进；随时间变化的逻辑一律乘 `dt`。

---

## 14. 完整示例：旋转的立方体

### 14.1 目标

窗口里一个白色立方体，绕 Y 轴匀速旋转，方向光从斜上方照亮它。用到第 4、5、6、8、9、10、11、13 节的内容。

### 14.2 完整代码

```rust
use tapir::prelude::*;

fn main() {
    // 1. 窗口
    let config = WindowConfig {
        title: "旋转的立方体".to_string(),
        width: 800,
        height: 600,
    };

    let mut scene = Scene::new();

    // 2. 相机：放在 (0, 1.5, 5)，沿本地 -Z 看向原点
    scene.create_game_object("main_camera")
        .add(Transform::from_position(0.0, 1.5, 5.0))
        .add(Camera::perspective(60.0, 0.1, 1000.0));

    // 3. 方向光：绕 X 轴斜转 45°，光沿本地 -Z 斜照下来
    scene.create_game_object("sun")
        .add(Transform::from_rotation(
            Quat::from_rotation_x(-std::f32::consts::FRAC_PI_4),
        ))
        .add(Light::directional(Color::WHITE, 3.0));

    // 4. 白色立方体：默认材质就是 L0 白面
    let cube = scene.create_game_object("cube")
        .add(Transform::from_position(0.0, 0.0, 0.0))
        .add(MeshRenderer::new(Mesh::cube(1.0), Material::default()));

    // 5. 启动引擎，每帧让立方体绕 Y 轴转 dt 弧度
    App::new(config)
        .with_scene(scene)
        .on_update(move |scene: &mut Scene, dt: f32| {
            if let Some(t) = scene.get_mut::<Transform>(cube) {
                t.rotation = Quat::from_rotation_y(dt) * t.rotation;
            }
        })
        .run();
}
```

### 14.3 逐段解释

| 段落 | 对应章节 | 说明 |
|---|---|---|
| 1. 窗口 | 第 4 节 | `WindowConfig` 只控制窗口本身 |
| 2. 相机 | 第 10 节 | 透视相机，沿本地 -Z 看 |
| 3. 方向光 | 第 11 节 | 方向取光源本地 -Z；强度 3.0 |
| 4. 立方体 | 第 5、8、9 节 | `Mesh::cube(1.0)` + 默认材质（L0 白面） |
| 5. 主循环 | 第 13 节 | `with_scene` 挂场景，`on_update` 每帧回调 |

### 14.4 运行结果

```text
┌──────────────────────────────
│ 旋转的立方体
│
│        ◼ 白色立方体
│        （绕 Y 轴匀速旋转）
│
└──────────────────────────────
```

立方体是白色受光的：面向光源的面亮，背向的面暗。如果看不到立方体或全黑，对照第 15 节 FAQ 排查。

### 14.5 本节总结

- 一个可运行的最小 3D 场景 = 相机 + 光源 + 带 `MeshRenderer` 的物体。
- 场景用 `App::with_scene(scene)` 交给引擎，动画逻辑写进 `on_update`。
- `0.1` 里没有物理步进，也不需要写任何 wgpu 代码。

---

## 15. 常见问题 FAQ

### 15.1 窗口与画面

**Q：窗口打开了，但里面什么都没有？**

按顺序查：场景里有没有挂 `Camera` 的物体；物体有没有挂 `MeshRenderer`；相机位置和朝向（相机沿本地 -Z 看，默认在原点会看不到位于身后的物体）；物体是否在近 / 远平面之间（`perspective(60.0, 0.1, 1000.0)`）；启动日志里有没有 `[tapir] backend: ...`。

**Q：立方体是黑的？**

查方向光：`Directional` 沿光源本地 -Z 照射，`Transform` 的旋转决定光从哪来；强度是否为 0；顶点有没有 `normal`（没有法线 Lambert 算不出来，见 8.3）。

**Q：怎么知道用的是哪个图形后端？**

看启动日志 `[tapir] backend: Vulkan` 这一行。探测顺序是原生 `Vulkan → Metal → DX12 → GL`；浏览器端仅支持 WebGPU，不支持 WebGL2。不需要手动指定。

### 15.2 材质与档位

**Q：我把材质写成了 L3，为什么还是白面？**

实际档位 = min(硬件最高支持档位, 材质声明档位, 场景预算档位)（9.7）。`0.1` 只有白面管线，硬件最高档位实际为 L0，所以任何材质都落到 L0；L1~L3 在 `0.1` 只有数据模型，真实管线 `0.2` 起交付。

**Q：同一个 Mesh 能换不同材质吗？**

能。Mesh 和 Material 完全独立，白面只是默认材质（L0 `Flat`）的效果（9.1、9.3）。

**Q：浏览器里为什么最高只有 L2？**

浏览器 WebGPU 的硬件能力与原生同级（2.3），落在 L2 是 Tapir 默认把浏览器端的场景预算上限定为 L2；可在场景设置里提高（9.7）。

**Q：一个立方体是 12 个三角形还是 36 个顶点？**

6 个面 × 每面 2 个三角形 = 12 个三角形。独立顶点是 36 个；共享顶点 + 每面独立法线是 24 个顶点 + 36 个索引。手写麻烦就用 `Mesh::cube(1.0)`（8.5）。

### 15.3 API 用法

**Q：`scene.get::<Transform>(obj)` 为什么返回 `Option`？怎么改组件？**

对象身上可能没挂该组件，所以返回 `Option`：读用 `scene.get::<T>(obj)`，改用 `scene.get_mut::<T>(obj)`，不存在时用 `unwrap()` 或 `if let` 处理（5.5、7.2）。

**Q：`add` 之后原来的变量还能用，为什么？**

`GameObject` 是可复制句柄，不借用 `Scene`；`add` 消耗句柄并返回同一个句柄，所以能链式调用（5.2、5.3）。

**Q：移动父物体，子物体没跟着动？**

确认 `scene.set_parent(sword, hero)` 调用过，且子物体挂了 `Transform`；世界矩阵 = 父世界矩阵 × 本地矩阵，每帧由场景更新阶段传播（6.3、6.4）。

**Q：`query` 遍历时能改组件吗？**

`scene.query::<(Transform, MeshRenderer)>()` 给的是只读引用；要改就用 `scene.query_mut::<(Transform, MeshRenderer)>()`（7.2）。

### 15.4 物理与构建

**Q：为什么 `0.1` 里盒子不会掉？**

`0.1` 不实现物理模拟，`RigidBody` / `Collider` 只是组件数据；掉落效果 `0.2` 起可见（第 12 节）。

**Q：`cargo build` 报链接器错误，提示找不到 `gcc` 或 `link.exe`？**

Windows 上只装了 GNU 工具链、没有外部链接器时，在项目根目录建 `.cargo/config.toml`，把链接器设为工具链自带的 `rust-lld`：

```toml
[target.x86_64-pc-windows-gnu]
linker = "rust-lld"
```

**Q：教程和规范文档说法不一致怎么办？**

以 `tapir-spec.md` 为准，并按规范修正教程（规范是接口契约，教程是教学材料）。

---

## 附录 A：术语速查

| 术语 | 一句话解释 |
|---|---|
| GameObject | 引擎最基础的操作单元，本身没行为，靠挂组件 |
| 组件 | 挂在 GameObject 上的数据：`Transform`、`MeshRenderer`、`Camera`、`Light`、`RigidBody`、`Collider` |
| Scene | 管理所有 GameObject 的容器，驱动更新、提供查询 |
| Transform | 位置 `translation`、旋转 `rotation`（四元数）、缩放 `scale` |
| 世界矩阵 | 父世界矩阵 × 本地矩阵；本地矩阵 = 缩放 × 旋转 × 平移 |
| Mesh | 纯几何：顶点 + 索引，不含颜色 |
| MeshLod | 某一精度档的几何：`level`、`screen_ratio`、`vertices`、`indices`、`bounds` |
| LOD | 细节层级，物体越远用越低精度的档位 |
| bounds | 包围盒，用于裁剪 |
| MeshRenderer | 把 Mesh 和 Material 绑到 GameObject 上，让物体看得见 |
| Material | 表面细节描述，与 Mesh 独立 |
| SurfaceDetail | 材质细节枚举：`Flat` / `VertexColored` / `Textured` / `StandardPbr` |
| 档位 L0~L3 | 材质细节级别：纯色面 / 顶点色 / 一张贴图 / 完整 PBR |
| 白面基线 | 默认材质的 L0 效果：任何 Mesh 不配材质也是白色受光面 |
| 实际档位 | min(硬件最高支持档位, 材质声明档位, 场景预算档位) |
| 场景预算 | 引擎按距离与平台给每个物体分配的档位上限 |
| Camera | 挂在 GameObject 上的相机组件，决定从哪看、看什么范围 |
| Projection | 投影方式：`Perspective`（透视）或 `Orthographic`（正交） |
| priority | 多相机排序键，后画的覆盖前画的 |
| LayerMask | 相机渲染哪些图层的掩码 |
| Light | 光源组件数据：类型、颜色、强度；四种类型 `Directional` / `Point` / `Spot` / `Ambient` |
| 光照子系统 | 计算阴影、探针、组装光照数据的部分；`0.1` 内联在渲染管线，`0.4` 独立为 `tapir-lighting` |
| RigidBody | 刚体组件数据：`BodyKind`、质量、阻尼 |
| Collider | 碰撞体组件数据：形状、摩擦、弹性 |
| 物理子系统 | `tapir-physics`，`0.2` 起交付；`0.1` 不模拟 |
| wgpu | 对标 WebGPU 规范的 Rust 图形实现，原生翻译到 Vulkan/DX12/Metal |
| WebGPU | W3C 的图形 API 标准，浏览器里通过 `navigator.gpu` 使用 |
| WGSL | wgpu 的着色器语言，naga 负责翻译到其他着色器语言 |
| 后端（backend） | 实际使用的图形 API，启动日志 `[tapir] backend: ...` 会打印 |
| Calf / Adult | Tapir 的版本代号：`0.1` 幼崽版（白面闭环），`0.4` 成年版（完整能力） |

---

## 附录 B：Crate 地图

### B.1 0.1 的模块地图

`0.1`（Calf）是**单 crate** `tapir`，内部按模块划分，边界就是将来拆 crate 的边界：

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

### B.2 0.4 的目标 crate 地图

`0.4`（Adult）按依赖方向拆成 workspace：

```text
tapir（门面，re-export prelude）
├── tapir-scene      场景、对象、组件、查询
├── tapir-render     渲染设备与管线
├── tapir-lighting   光照子系统：阴影、探针、光照数据
└── tapir-physics    物理子系统：刚体模拟、碰撞
```

依赖方向固定为 `tapir → {scene, render, lighting, physics}`，子系统之间不互相依赖；`tapir-lighting` 与 `tapir-physics` 只通过场景数据交互。

| 模块 / crate | 职责 | 0.1 状态 |
|---|---|---|
| `tapir`（app + prelude） | 窗口、主循环、统一导出 | 交付 |
| `scene` / `tapir-scene` | 对象、组件、查询、父子关系 | 交付 |
| `mesh` / `material` | 几何、LOD、材质档位与降级 | 交付（L0 渲染，L1~L3 数据模型） |
| `render` / `tapir-render` | wgpu 管线、白面 Lambert、LOD 选择 | 交付 |
| `lighting` / `tapir-lighting` | Light 数据打包；后续阴影与探针 | 交付数据打包，独立 crate 在 0.4 |
| `physics` / `tapir-physics` | 刚体与碰撞数据；后续模拟 | 仅组件数据，模拟 0.2 起 |
| `assets` | 贴图等资源加载 | 接口定义，真实贴图管线 0.2 起 |

---

## 附录 C：Web 构建指南

### C.1 前提

- `0.1` 的自动验收只覆盖原生端；Web 构建是规划路径，下面的命令**尚未在 `0.1` 验收**。
- 需要支持 WebGPU 的浏览器；浏览器端仅支持 WebGPU，不支持 WebGL2（见 2.3）。

### C.2 构建命令

```bash
# 1. 加 wasm 目标
rustup target add wasm32-unknown-unknown

# 2. 安装打包工具（3.4 已装可跳过）
cargo install wasm-pack
cargo install trunk

# 3. 在项目根目录起本地服务
trunk serve
```

项目根目录需要 `index.html` 作为入口，由 `trunk` 负责把 wasm 产物挂进页面。

### C.3 浏览器差异

- 后端：仅 `WebGPU`，不支持 WebGL2；没有 WebGPU 的浏览器不在支持范围内。
- 场景预算：浏览器端默认上限为 L2（9.7），原生端上限为 L3。
- 能力基线：`wgpu` 以 WebGPU limits 作为浏览器端下限（2.4）。

> 🎯 **本节总结**：Web 端与原生端共用同一份渲染代码和 WGSL；`0.1` 只验收原生，Web 构建命令属于规划路径，接入时以 `tapir-spec.md` 的路线图为准。
