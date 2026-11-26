Welcome to the TACZ-Legacy-Community-Port wiki!
# TACZ-Legacy: Community Port · 贡献者 Wiki

> **非官方社区移植**：本项目是《永恒枪械工坊：零 (TaCZ)》在 **Minecraft 1.12.2 Forge** 上的社区非官方移植工程，与原作者及官方 TaCZ 项目无关。代码起点源自上游公开源码，后续移植修复、兼容层与原创扩展在本仓库独立演进，继承 **GPL-3.0** 协议。

本 Wiki 面向**想读代码、提修复、补兼容层、加原创玩法**的外部贡献者。这里放长篇上手导览、代码地图和模块设计稿；和代码强绑定的契约、迁移记录、资产清单仍在主仓 [`docs/`](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/tree/master/docs) 里，Wiki 只链接、不复制第二份。

---

## 给第一次来的人

1. 先读仓库根目录的 [CONTRIBUTING.md](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/CONTRIBUTING.md)：哪些改动欢迎、PR 前要过哪些自检。
2. 跟着 [[Getting-Started]] 把本地工程跑起来、编译通过。
3. 用 [[Code-Map]] 找到你要改的模块所在的包。
4. 涉及第一人称渲染再看 [[First-Person-Render-Pipeline]]。

拿不准某个改动算不算范围内，**先开 Issue 或在 Discussions 问一声**，再动手。

## 页面导航

### 上手

- [[Getting-Started]] — 开发环境准备、构建命令、本地实测与提交前自检。

### 代码与设计

- [[Code-Map]] — 源码包结构、分层职责、一条典型数据流怎么走。
- [[First-Person-Render-Pipeline]] — 第一人称枪械渲染链路：从事件入口到模型遍历、功能节点、配件挂载与镜片模板层。

### 参考（主仓 docs）

- [项目总览](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/docs/PROJECT_OVERVIEW.md) — 目标分层与渲染框架方向蓝图。
- [架构边界与渲染管线契约](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/docs/ARCHITECTURE_BOUNDARY_AND_RENDER_PIPELINE.md) — 当前代码真实落地的模块边界、静态网格管线结构与扩展点。
- [瞄准镜 stencil 渲染专项](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/docs/SCOPE_RENDER_MIGRATION_PLAN.md) — 镜片模板渲染迁移记录。
- [本地化约定](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/docs/LOCALIZATION.md) — 语言文件与键名规范。
- [资产与第三方组件清单](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/docs/ASSETS.md) — 原创资产归属、第三方依赖版本与协议。

## 快速链接

- 仓库：[`wssessapple-ux/TACZ-Legacy-Community-Port`](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port)
- CurseForge 下载：[mc-mods/tacz-legacy](https://www.curseforge.com/minecraft/mc-mods/tacz-legacy)
- MC 百科词条：[TaCZ-Legacy (1.12.2 Community Port)](https://www.mcmod.cn/class/32682.html)
- 问题反馈：[Issues](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/issues) · 安装/使用求助：[Discussions](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/discussions)
- 内测构建：[Releases](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/releases)
- 行为准则：[CODE_OF_CONDUCT.md](https://github.com/wssessapple-ux/TACZ-Legacy-Community-Port/blob/master/CODE_OF_CONDUCT.md)

## 维护状态

项目处于**低频维护**阶段：学业期间更新较慢，寒暑假集中更新。所有代码与方案（包括 AI 辅助产出的片段）需由维护者在游戏内实测验证通过后才合并进正式版本，核心移植架构与最终发布由人工把控。
