# 第一人称枪械渲染管线设计稿

> 面向要改第一人称渲染的贡献者。本文按**当前代码真实落地**的链路写，标注「演进中」的部分后续可能调整。镜片 stencil 专项记录见主仓 [SCOPE_RENDER_MIGRATION_PLAN.md](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/docs/SCOPE_RENDER_MIGRATION_PLAN.md)；静态网格管线契约见 [ARCHITECTURE_BOUNDARY_AND_RENDER_PIPELINE.md](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/docs/ARCHITECTURE_BOUNDARY_AND_RENDER_PIPELINE.md)。

## 0. 先分清两条模型路径

客户端有两条互不相干的模型渲染路径，改动前先确认自己在改哪一套：

1. **Bedrock JSON 模型**：枪械、配件、部分实体走 `BedrockModel` POJO + 实体/物品渲染器，动画来自 bedrock 关键帧或 PlayerAnimator 接入。本文第一人称链路主要讲这一套。
2. **自研静态网格管线**：glTF / OBJ 文本 → `StaticMeshData` 中间表示 → `Mesh` 包装 → `MeshVbo` 缓存或 immediate 兜底。两条路径共享变换工具与 GL 状态约束，但模型数据、缓存、渲染器彼此独立，**不要把 bedrock 节点逻辑塞进静态网格管线**。

## 1. 链路总览

```
RenderSpecificHandEvent（原版手部渲染事件）
        │
        ▼
FirstPersonRenderGunEvent.onRenderHand(event)
        │  ① 准备上下文：gunId / display / 模型 / 贴图 / 状态机 / aimingProgress
        │  ② 定位与姿态：后坐、跳跃摇摆、动画约束、开镜矩阵
        ▼
renderPreparedFirstPersonModel(...)
        │  ③ BedrockGunModel → BedrockPart 递归遍历（visible 判定 / cube 提交 / 子节点）
        │  ④ FunctionalBedrockPart 分流到功能渲染器（functional/）
        │  ⑤ 配件节点 AttachmentRender → BedrockAttachmentModel
        │        └── 镜片模板层：renderBoth / renderSight / renderScope（含无模板降级）
        ▼
绘制完成，恢复根节点状态与矩阵
```

关键文件：

- 事件入口与上下文：`src/main/kotlin/com/tacz/legacy/client/event/FirstPersonRenderGunEvent.kt`
- 定位矩阵：`src/main/kotlin/com/tacz/legacy/client/event/FirstPersonRenderMatrices.kt`
- 模型基类与几何：`src/main/java/com/tacz/legacy/client/model/`（`BedrockAnimatedModel`、`BedrockGunModel`、`BedrockAttachmentModel`、`bedrock/`）
- 功能渲染器：`src/main/java/com/tacz/legacy/client/model/functional/`

## 2. 事件入口与上下文准备

### 2.1 入口

`FirstPersonRenderGunEvent` 是一个 `internal object`，挂在原版 `RenderSpecificHandEvent` 上：

- `onRenderHand(event: RenderSpecificHandEvent)`：每帧第一人称手部渲染时被调用。
- `onRenderTick(event: TickEvent.RenderTickEvent)`：渲染 tick 阶段刷新帧上下文。
- `onCameraSetup(event: EntityViewRenderEvent.CameraSetup)`：相机阶段接入后坐/相机动画。

GUI 打开时由 `isGuiOpen()` 判断跳过枪械渲染。

### 2.2 上下文数据

`prepareFirstPersonRenderContext(partialTicks)` 产出 `PreparedFirstPersonRenderContext`，这一帧要用的东西一次性准备好：

- 当前枪械 `gunId`、display 数据、模型实例、贴图、动画状态机；
- `aimingProgress`（开镜进度，0..1）。

开镜进度取值顺序：先取本帧已准备好的 `getPreparedAimingProgress()`；没有则回退 `IGunOperator.fromLivingEntity(player).getSynAimingProgress()`，最后 clamp 到 `[0, 1]`。相关私有结构还有 `RootNodeRenderState`（根节点可见性/状态快照，用于绘制后恢复）和 `ResolvedAimingView`（开镜视图解析）。

### 2.3 姿态与摇摆

上下文准备好后，在模型绘制前施加本帧姿态：

- `applyGunMovements(model, aimingProgress, partialTicks)`：整体持枪移动。
- `applyShootSwayAndRotation(model, aimingProgress)`：开火后坐摇摆与旋转。
- `applyJumpingSway(model, partialTicks)`：跳跃/浮空摇摆。
- `applyAnimationConstraintTransform(model, aimingProgress)`：动画约束变换（位移/旋转/缩放约束，对应 `model/listener/constraint/`、`model/listener/model/`）。
- `applyCameraAnimation(model, yaw, pitch, roll)`：相机动画角输出，配合 `TACZCameraRecoilHandler` 做后坐与视角反馈。

## 3. 定位矩阵

第一人称枪身在屏幕上的位置由矩阵段决定：

- `applyFirstPersonPositioningTransform(...)`：基础第一人称定位变换。
- `buildScopeAwareAimingMatrix(...)`：按开镜视图（倍镜/瞄具）解析后的定位矩阵；`resolveAimingView(...)` 负责解析当前开镜视图。
- `applyRefitPositioning(matrix)`、`buildStagedFallbackMatrix()`：改装件定位与分阶段兜底矩阵。
- `FirstPersonRenderMatrices.kt`：矩阵工具与变换复用。

> 镜内可见性/腰射恢复相关的骨节点（如 `ads_hide` 下的节点）由模型自身的可见性规则控制，不靠矩阵隐藏。

## 4. 模型遍历与功能节点分流

### 4.1 BedrockPart 遍历

`renderPreparedFirstPersonModel(...)` 拿到 `BedrockGunModel` 后递归遍历 `BedrockPart`：

- 先判节点 `visible`；
- 普通 cube 按面收集顶点，批量提交 QUADS；
- 递归处理子节点；
- 绘制前对根节点状态做快照（`RootNodeRenderState`），绘制后 `restoreRootNodeRenderState(...)` 恢复，避免可见性/变换残留给下一帧。

几何落地类在 `model/bedrock/`：`BedrockModel`、`BedrockPart`、`BedrockCubeBox`、`BedrockCubePerFace`、`BedrockPolygon`、`BedrockVertex`；参数化图元 `CylinderCube` / `SphereCube` / `PolyhedronCube` 走专用 cube 类型。

### 4.2 功能渲染器分流

带功能标记的节点由 `FunctionalBedrockPart` 分流到 `model/functional/` 下的渲染器，统一实现 `IFunctionalRenderer`（`renderBloom` 默认 no-op）：

| 渲染器 | 职责 |
| --- | --- |
| `AttachmentRender` | 配件挂载：把配件模型挂到对应挂点骨节点 |
| `LeftHandRender` / `RightHandRender` | 左右手模型；玩家皮肤贴图在渲染器确实可用时才绑定，避免皮肤贴图残留给后续骨节点 |
| `MuzzleFlashRender` | 枪口火光；随机旋转角、日志戳、本机已响应戳按实例隔离，开火时刻用全局开火戳同步 |
| `ShellRender` | 弹壳抛壳；矩阵 buffer 跨帧复用，弹药数据/抛壳/外壳资产缺失时统一清空弹壳队列 |
| `BeamRenderer` | 弹道束/激光束 |
| `TextShowRender` | 枪身文字与占位符（`%ammo_count%` 等，占位符由 `model/papi/` 提供） |

### 4.3 配件挂载

`BedrockGunModel` 构造时，把每个 `<type>_position` 挂点骨节点替换为 `AttachmentRender`，挂点节点自身 `visible = false`。配件模型实例来自客户端索引（`client/resource/index/ClientAttachmentIndex`），display POJO 在 `client/resource/pojo/display/attachment/`。

## 5. 镜片模板层（瞄具 / 倍镜）

配件模型绘制进入 `BedrockAttachmentModel`（`model/BedrockAttachmentModel.java`）：

- `render(attachmentItem, currentGunItem)`：总入口。
- `renderAttachmentBody(...)`：配件本体。
- `renderBloom(...)`：bloom 泛光；`renderLaserBeams()`：激光束。
- 镜片分三种模式：
  - `renderBoth()`：同时画瞄具与倍镜镜片。
  - `renderSight()`：瞄具（红点/机械瞄类）路径。
  - `renderScope()`：倍镜路径；`renderScopeNoStencil()` 为模板不可用时的降级路径。

模板内部步骤：

- `renderOcularStencil(scopeOcular)`：写/反转 stencil，圈出目镜可见区域。
- `renderDivisionOnly()`：只画分划。
- `renderOcularAndDivision(selective)`：画目镜 + 分划。
- `renderTempPart(path)`：临时绘制指定路径上的节点。
- 探针/可视化：`renderStencilVisualization(...)`、`renderOcularNoStencil()`、`renderDivisionCornerMask()`。

stencil 工具在 `client/util/RenderHelper.java`；专项探针在 `client/util/StencilProbe.java`。**镜片是靠目镜孔 stencil 裁出的平面分划/贴片**，本工程没有二次世界渲染（PIP），也没有实时镜面反射；开镜放大走全屏 FOV 调整，而不是画一张画中画。

## 6. 旁路：FOV、后坐、VBO、bloom

### 6.1 开镜 FOV

- `client/event/FirstPersonFovHooks.java` 与 mixin `mixin/minecraft/client/EntityRendererMixin.java`（`getFOVModifier` RETURN 注入）配合，按开镜视图调整视野。
- `resolveItemToWorldFovScale(...)` 在事件里计算物品-世界 FOV 比例，用于镜身定位与缩放。

### 6.2 后坐与相机

`TACZCameraRecoilHandler.kt` 与 `FirstPersonRenderGunEvent.applyCameraAnimation` 负责视角/枪身的后坐反馈；开火时刻走全局开火戳（`Event.shootTimeStamp`），渲染器在绘制前把该戳喂给当前实例。

### 6.3 静态网格 VBO 缓存

bedrock 之外的静态模型走 `model/mesh/`：`Mesh.draw()` 单一绘制入口——VBO 就绪走 GPU，否则 immediate 兜底；`MeshVbo` 状态机 `NEW / READY / DIRTY / FAILED` 处理上传与降级。命中率、重建、失败计数与显存占用由 `MeshVboStats` 输出到 F3 右侧三行。

### 6.4 Bloom

`client/renderer/bloom/` 是第一人称光效桥接，软依赖 Lumenized / GregTech；裸装不加载这套逻辑。`IFunctionalRenderer.renderBloom` 给功能节点留了泛光入口。

## 7. 调试与可观测性

- **F3 覆盖层**：静态网格 VBO 命中率 / 重建 / 失败计数 / 在线 VBO 数量与显存（`MeshVboStats.debugLines()`）。
- **诊断探针**：stencil / 镜身可见性等专项探针带固定日志前缀，定位渲染问题时按前缀过滤 `logs/latest.log`。
- **渲染纪律**：新增渲染特性必须可开关、可回退、可诊断；渲染层按数据产出与消费分离组织，不要散点式堆 TESR / 事件回调。

## 8. 已知限制与未移植项

- **高倍镜腰射黑腔/黑块**：攻坚中（见对应 Issue）。候选集中在可见性分流、薄片几何空腔、贴图采样、腰射态模板遮罩四层，需在渲染层重写时按节点/按面拆开验证。
- **屏幕空间镜片后处理**：上游的镜片畸变/色差/边缘/暗角/染色/热成像属 FBO 后处理 pass，1.12.2 固定管线无 `ShaderInstance`，不在移植范围；缺它不导致纯黑，只缺后处理效果。
- **无独立 RenderPass 调度器**：蓝图里的 RenderData / RenderPass / Dispatcher / Feature 插件化结构尚未落地，静态管线目前没有独立帧阶段调度。
- **静态管线表达不了的属性**：骨骼蒙皮、形变目标、节点层级动画、多材质组、切线/副切线在 `StaticMeshData` 层直接丢弃；OBJ 挂骨骼 mesh、Forge 原生 OBJ 外壳为在册待办。
- **VBO 离屏/重载批量释放未接全**，部分缓存尚未纳入资源重载清理。

## 9. 相关入口速查

| 想改什么 | 先看哪里 |
| --- | --- |
| 第一人称绘制时机/上下文 | `FirstPersonRenderGunEvent.kt` 的 `onRenderHand` / `prepareFirstPersonRenderContext` |
| 枪身定位/开镜矩阵 | `FirstPersonPositioningTransform` / `buildScopeAwareAimingMatrix` / `FirstPersonRenderMatrices.kt` |
| 普通模型几何 | `model/bedrock/BedrockPart.java`、`BedrockCubeBox.java` |
| 枪口火/弹壳/左右手/文字 | `model/functional/` 对应渲染器 |
| 配件挂载 | `model/functional/AttachmentRender.java` |
| 瞄具/倍镜镜片 | `model/BedrockAttachmentModel.java` |
| 开镜 FOV | `FirstPersonFovHooks.java`、`EntityRendererMixin.java` |
| 静态网格缓存 | `model/mesh/Mesh.java`、`MeshVbo.java` |
