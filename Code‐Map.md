# 代码地图：源码包结构与分层

阅读本文前先看 [[Getting-Started]] 把工程跑起来。本文按**当前代码真实落地**的目录组织；理想目标分层与未来渲染方向见主仓 [项目总览](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/docs/PROJECT_OVERVIEW.md)，模块边界与静态网格管线契约见 [架构边界与渲染管线](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/docs/ARCHITECTURE_BOUNDARY_AND_RENDER_PIPELINE.md)。

## 1. 两棵源码树

包根 `com.tacz.legacy`，源码分 Java / Kotlin 两棵树：

- `src/main/java/com/tacz/legacy`
- `src/main/kotlin/com/tacz/legacy`

同一个模块的 Java 与 Kotlin 可以互相调用；按历史来源落在哪棵树都有，改动时跟随同目录既有风格即可。

## 2. 分层总览

| 层 | 包路径 | 职责 |
| --- | --- | --- |
| `api` | `api/`（java + kotlin） | 对外可依赖的稳定数据模型、动画常量、modifier 接口、Lua 库常量；供上层与兼容层引用 |
| `common` | `kotlin/common/` | 服务端与客户端共用：注册、物品/方块/实体、网络、配置、GUI、物品栏、枪包运行时资源 |
| `client` | `client/`（java + kotlin） | 渲染、模型、资源加载、GUI、输入、粒子、FPV、音频、客户端事件 |
| `compat` | `client/compat/`、`kotlin/compat/` | 可选第三方模组兼容（PlayerAnimator、JEI 等），不向领域层渗透 |
| `mixin` | `java/mixin/` | 最小侵入式底层钩子补丁，按目标域分包 |
| `command` | `kotlin/command/` | 客户端 / 服务端命令 |
| 支撑 | `runtime/`、`util/`、`sound/` | 运行时工具、数学工具与音频支撑 |

**边界现状（迁移期）**：理想方向是领域规则放纯 Kotlin、不直接引用 `net.minecraft.*`，MC 适配集中在基础设施层；这一目标尚未完全强制落地，改造在逐模块进行。新增逻辑尽量往该方向靠。

## 3. `common/` 关键子目录

| 子目录 | 内容 |
| --- | --- |
| `common/item/` | 枪械、弹药、配件等物品定义 |
| `common/block/`、`common/block/entity/` | 枪匠台、弹药箱、靶子等方块与方块实体 |
| `common/entity/`、`common/entity/shooter/` | 自定义实体（无人机等）与射击者逻辑 |
| `common/network/`、`common/network/message/` | 网络包定义与收发；`message/client/`、`message/event/` 按方向分组 |
| `common/application/` | 用例编排：`gunsmith/`（枪匠台配方）、`refit/`（改装） |
| `common/gui/`、`common/inventory/` | 容器、槽位与物品栏交互 |
| `common/registry/`、`common/resource/`、`common/config/` | 注册入口、服务端资源与配置 |
| `common/event/` | 跨端事件挂载 |

## 4. `client/` 关键子目录

### 4.1 模型层 `client/model/`

| 子目录 | 内容 |
| --- | --- |
| `model/bedrock/` | Bedrock JSON 模型几何落地：`BedrockModel`、`BedrockPart`、`BedrockCubeBox`、`BedrockCubePerFace`、`BedrockPolygon`、`BedrockVertex`，以及参数化 `CylinderCube` / `SphereCube` / `PolyhedronCube` |
| `model/functional/` | 功能渲染器：`AttachmentRender`（配件挂载）、`LeftHandRender` / `RightHandRender`（左右手）、`MuzzleFlashRender`（枪口火）、`ShellRender`（弹壳抛壳）、`BeamRenderer`（弹道束）、`TextShowRender`（枪身文字）；接口 `IFunctionalRenderer` |
| `model/listener/` | 模型监听与约束：`camera/`（相机动画）、`constraint/`（位移/旋转约束）、`model/`（模型旋转/缩放/平移/弹匣附加） |
| `model/mesh/` | 自研静态网格管线：`Mesh`、`MeshVbo`、`MeshTransform`、`MaterialResolver` |
| `model/papi/` | 枪身占位符文本（弹药数、玩家名等） |

模型基类在 `model/` 根：`BedrockAnimatedModel`、`BedrockGunModel`、`BedrockAmmoModel`、`BedrockAttachmentModel`、`SlotModel`。

### 4.2 资源层 `client/resource/`

| 子目录 | 内容 |
| --- | --- |
| `resource/index/` | 客户端配件/枪实例索引 |
| `resource/pojo/` | display JSON 解析出的数据模型：`display/gun`、`display/attachment`、`display/ammo`、`display/block`、`animation/bedrock`、`model` |
| `resource/mesh/`、`resource/gltf/`、`resource/obj/` | 静态网格中间表示 `StaticMeshData` 与 glTF / OBJ 解析 |
| `resource/serialize/` | 资源序列化辅助 |

资源装配入口是 `TACZClientAssetManager`（按 id 缓存模型/贴图/动画，定位 classpath → 已打开枪包目录/zip，懒加载）。

### 4.3 渲染与事件

| 子目录 | 内容 |
| --- | --- |
| `client/renderer/` | `block/`、`entity/`、`item/`、`gltf/`、`bloom/`、`crosshair/` 各类渲染器与桥接 |
| `client/event/` | 第一人称渲染事件、相机动画/后坐、命中反馈、击杀播报、输入与 HUD 覆盖层 |
| `client/animation/` | 状态机 `statemachine/`、第三人称 `third/`、屏幕动画 `screen/` |
| `client/gui/`、`client/input/`、`client/particle/`、`client/audio/`、`client/sound/`、`client/fpv/`、`client/gameplay/` | 界面、输入、粒子、音频、FPV 视角与客户端玩法逻辑 |

### 4.4 兼容层 `client/compat/`、`kotlin/compat/`

- `compat/playeranimator/`：PlayerAnimator 1.12.2 移植版的数据接入（读取枪包 `*.player_animation.json`，按状态挑 clip 喂给它），编译期 `compileOnly` 引用，不把他的类文件打进产物。
- `compat/jei/`：JEI 配方查看软依赖。

## 5. 一条典型数据流（枪包 → 屏幕）

```
枪包目录 / zip（assets/tacz/custom/...）
        │  display JSON（枪 / 配件 / 弹药 / 方块）
        ▼
TACZClientAssetManager 解析 POJO（懒加载 geo / texture / anim / script）
        │
        ├── Bedrock JSON 模型 → BedrockGunModel / BedrockAttachmentModel
        │        └── BedrockPart 遍历 → 功能节点分流到 functional/ 渲染器
        └── 静态网格 → StaticMeshData → Mesh → MeshVbo（GPU 缓存）或 immediate 兜底
        ▼
第一人称/第三人称渲染器绘制（矩阵、贴图、光照、混合状态由调用方推好）
```

两条模型路径（Bedrock JSON 模型、自研静态网格管线）彼此独立，**不要把 bedrock 节点逻辑塞进静态网格管线**。管线细节见 [架构边界与渲染管线](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/docs/ARCHITECTURE_BOUNDARY_AND_RENDER_PIPELINE.md) §2–§3。

## 6. Mixin 纪律

- Mixin 源码统一放 `java/com/tacz/legacy/mixin/**`，按 `minecraft/client` 等目标域分包。
- **不要**把高层业务逻辑写进 Mixin；Mixin 只做最小侵入钩子，业务放到 `client/` 或 `common/` 对应模块。
- 改 Mixin 配置（`mixins.tacz.json`）或构建开关后，记得重跑 `setupDecompWorkspace`。

## 7. 建议的阅读顺序

1. `TACZLegacy.kt`（Mod 主入口）→ `common/CommonProxy.kt`、`client/ClientProxy.kt`（生命周期与端侧分流）。
2. `common/registry/` 看物品/方块/实体怎么注册。
3. `client/resource/` 看枪包数据怎么解析成模型。
4. 顺着你要改的功能，进 `client/model/` 或对应 `client/renderer/`。
5. 第一人称绘制链路专篇：[[First-Person-Render-Pipeline]]。
