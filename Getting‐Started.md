# 贡献者上手：把本地工程跑起来

这篇帮你从克隆仓库到编译通过、完成本地实测。提交规范、欢迎/不承接的贡献范围见根目录 [CONTRIBUTING.md](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/CONTRIBUTING.md)，本文只讲环境与命令。

---

## 1. 环境要求

| 组件 | 版本 / 说明 |
| --- | --- |
| JDK 8 | 编译模组代码（toolchain 目标） |
| JDK 21 | 运行 Gradle 进程（RetroFuturaGradle 1.4.9 强制要求） |
| IDE | 推荐 IntelliJ IDEA |
| 构建系统 | Kotlin + RetroFuturaGradle，Sponge Mixin 经 MixinBooter 接入 |

> 注意是**两个 JDK**：Gradle 进程用 21，模组源码编译用 8。两个都要装，路径在配置里分别指定。

## 2. 克隆与配置

### 2.1 拉代码

```bash
git clone https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port.git
cd TACZ-Legacy-Community-Port
```

### 2.2 指定 Java 路径

打开根目录 `gradle.properties`，在末尾指定 Gradle 用的 JDK 21 和工具链可发现的 JDK 8（路径改成你自己机器上的实际安装路径）：

```properties
org.gradle.java.home=<你的 JDK 21 安装路径>
org.gradle.java.installations.paths=<你的 JDK 8 安装路径>
```

### 2.3 Gradle 国内镜像

国内网络下先把 `gradle/wrapper/gradle-wrapper.properties` 的 `distributionUrl` 换成国内镜像，否则可能报 SSL 证书错误：

```properties
distributionUrl=https://mirrors.cloud.tencent.com/gradle/gradle-8.1.1-bin.zip
```

### 2.4 构建插件与工具链 vendor

打开 `build.gradle.kts`，确认两处与本地 JDK 发行版匹配：

- RetroFuturaGradle 插件版本为 `1.4.9`（旧版 `1.3.34` 已被仓库移除）。
- `java { toolchain { ... } }` 里的 vendor 与你安装的 JDK 8 发行版一致（本机用 Adoptium 时是 `JvmVendorSpec.ADOPTIUM`，用 Azul Zulu 则对应 `AZUL`）。

> 这些配置以仓库根目录 README「开发者编译指南」一节为准；若 README 与本文不一致，以 README 为准。

## 3. 构建命令

Windows 用 `gradlew.bat`，macOS / Linux 用 `./gradlew`。

```bash
# 初始化反编译工作区（改了构建开关 use_mixins / use_coremod 等之后需要重跑）
gradlew.bat setupDecompWorkspace

# 纯编译检查，不打包，最快的自检
gradlew.bat classes

# 跑单元测试
gradlew.bat test

# 完整构建，产物在 build/libs/
gradlew.bat build
```

## 4. 本地实测（不能只靠编译通过）

1. **编译通过**：`gradlew.bat classes` 无报错。
2. **单元测试**：相关模块 `gradlew.bat test` 通过；改了解析、数据、结算逻辑的，优先补对应测试。当前基线为 64 个测试类、280 个用例，跑通应是 0 失败 0 错误。
3. **客户端进游戏实测**：涉及玩法、渲染、物品、实体、GUI 的改动，必须在真实客户端里跑过。1.12.2 大量问题只在运行期暴露，**编译过 ≠ 功能可用**。
4. **回归确认**：留意相邻主链路没被带坏——换弹、射击、配件、枪包加载等。

运行期前置/可选依赖（放进游戏 `mods/` 目录）：

- **强制**：MixinBooter（引导加载 Mixin）、Forgelin-Continuous（Kotlin 运行库）；缺了会崩，发布版已随包提供。
- **推荐**：JEI 4.16.x（查看枪匠台/工作台配方）。
- **可选增强**：PlayerAnimator 1.12.2 移植版（第三人称动作，不装也能玩、不会崩）；Lumenized / GregTech（第一人称 bloom 桥接，装了对应附属才生效）。

## 5. 提交流程速览

1. Fork 仓库，从 `master` 切出特性分支。
2. 本地按第 4 节验证通过后再提交。
3. Commit 信息参考现有风格：类型前缀 + 简述，例如 `fix(render): ...`、`feat(0.8.0): ...`、`docs: ...`、`i18n: ...`。
4. 发起 PR 时按 [PR 模板](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/.github/PULL_REQUEST_TEMPLATE.md) 填写：改动类型、关联 Issue、自测结果、兼容性影响、资产与 AI 辅助声明。

### 几条容易踩的工程约定

- **Mixin 源码统一放** `src/main/java/com/tacz/legacy/mixin/**`，不要放进 Kotlin 源集；**禁止把高层业务逻辑直接塞进 Mixin**。
- 新增类名**不要**用 `Legacy` 做前缀；需要声明模组归属时优先用 `TACZ` 前缀。
- 枪包/数据包的字段名、键名、资源路径不要随意改名；不得不改格式时，提供「兼容读取 + 新格式写入」的过渡策略。
- 新增渲染特性必须**可开关、可回退、可诊断**（debug HUD 或日志）。
- 小步提交：每次改动可编译、可验证；避免夹带无关重构，先修问题，再做优化。

## 6. 常见问题

- **改了 `use_mixins` / `use_coremod` 等构建开关后行为没变**：重跑 `setupDecompWorkspace` 再编译。
- **Gradle 下载依赖报 SSL 证书错误**：先按 2.3 配镜像。
- **工具链找不到 JDK 8**：检查 `gradle.properties` 的 `org.gradle.java.installations.paths`，并核对 `build.gradle.kts` 里 vendor 与 JDK 8 发行版一致。
- **编译过但进游戏渲染/交互不对**：属于运行期问题，按第 4.3 节在客户端实测，并在 Issue 里附上 `logs/latest.log`、版本与复现步骤。

## 下一步

- 想看代码怎么组织：[[Code-Map]]
- 要改第一人称渲染：[[First-Person-Render-Pipeline]]
