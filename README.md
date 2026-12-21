# HarmonyOS Skills

![API 24/26](https://img.shields.io/badge/API-24%2F26-blue)
![HarmonyOS 26](https://img.shields.io/badge/HarmonyOS-26%20Release-green)
![Docs](https://img.shields.io/badge/参考文档-138篇-orange)
![MIT License](https://img.shields.io/badge/License-MIT-yellow)

一站式 HarmonyOS 应用开发知识库，覆盖从开发到上架全流程。以 HarmonyOS 26.0.0 (API 26 Release，2026-08-29，底座 OpenHarmony 7.0，商用版 HarmonyOS 7.0.0.105) 为基准，兼容存量主力 API 24 (6.1.1 Release)。增量版本 26.0.1（API 26.0.1，2026-11-30 Release）新增能力已收录。

## Skills 目录

| 目录 | 主题 | 参考文档数 | 覆盖内容 |
|------|------|-----------|----------|
| `dev/` | 开发规范 | 35 | Stage 模型 / ArkUI / ArkTS / ArkData / ArkWeb / 卡片 / 权限 / 发布 / NDK / IPC / 输入法 / 国际化 / 无障碍 / 性能分析 / 华为账号 / 文件服务（含压缩解压）/ 桌面扩展 / 实况窗 / PDF / UI 组件库（含颜色选择器）/ 应用测试（含 DevEco Testing）/ 最佳实践 / 应用 FAQ / 行业实践 / 应用质量 |
| `system/` | 系统能力 | 52 | 蓝牙 / Wi-Fi / NFC / 星闪 / 定位 / 传感器 / 网络 / 网络加速 / 远场通信 / 后台任务 / 文件管理 / 密钥 / 加密框架 / 分布式 / 协同服务 / 测试 / 车机 / 穿戴 / 驱动 / 企业管理(MDM) / 企业威胁防护 / 企业数据保护 / 企业数字空间 / 企业办公服务 / 数据防泄漏 / 设备证书 / 在线认证 / 算法加速 / 运动健康 / 天气 / 多模输入 / 多模态感知 / 地图 / 扫码 / 分享 / 电话蜂窝 / 配件接入 / 熄屏导航 / 机密空间 / 灵犀加速 / 服务与支持 / 机械设备管理 |
| `media/` | 媒体服务 | 11 | 相机 / AVPlayer / AVSession / AudioKit / AVCodecKit / DRM / 铃声 / ImageKit / 2D 绘制 / 3D 图形 / AR Engine |
| `ai-meta/` | AI 与元服务 | 6 | 意图框架 / 语音 / 视觉 / Core AI / CANN / MindSpore / 推理运行时 / 元服务 / 智能体框架 |
| `design/` | 设计规范 | 14 | 设计原则 / 色彩 / 字体 / 图标 / 布局 / 动效 / 人机交互 / UX 最佳实践 / 控件 / 多设备设计 / 元服务设计 / 设计变更说明 |
| `samples/` | 示例代码 | 8 | 官方示例 / Gitee 仓 / 按 Kit 分类 / 工具与测试 |
| `templates/` | 模板组件 | 4 | DevEco 模板 / 生态市场 / 主题图标 / ArkUI 组件规范 |
| `agc/` | AGC 服务 | 8 | 分发 / 云开发 / 认证 / 增长 / 质量 / 变现 / 游戏服务 / 应用分析 |

## 快速开始

### 在支持 Skills 的 IDE 中使用

1. 将本项目克隆到本地任意目录
2. 在 IDE 中打开项目工作区
3. IDE 会自动识别 `skills/` 目录下的 Skill 定义文件
4. 在对话中直接描述你的开发需求，AI 会自动匹配并加载对应 Skill

示例对话：

```
"我想开发一个蓝牙BLE设备扫描功能"     → 自动加载 system/ 蓝牙 Skill
"帮我设计一个符合HarmonyOS规范的登录页" → 自动加载 design/ 设计规范 Skill
"如何把应用发布到AppGallery"          → 自动加载 agc/ 分发 Skill
```

## 版本信息

| 项目 | 版本 | 说明 | 日期 |
|------|------|------|------|
| HarmonyOS | 26.0.0 (Release) | API 26（DevEco Studio 26.0.0.865 Patch，2026-10-31；鸿蒙电脑版 Beta3 26.0.0.221，2026-11-23；SDK 26.0.0.105 / OpenHarmony 7.0），官方推荐版本 | 2026-12-21 |
| HarmonyOS | 26.0.1 (Release) | API 26.0.1（DevEco Studio 26.0.1 Release，26.0.1.450；SDK 26.0.1 Release，基于 OpenHarmony SDK 26.0.1.130），增量版本，官方标注「按需使用/按需升级」 | 2026-11-30 |
| HarmonyOS | 6.1.1 (Release) | API 24（DevEco Studio 6.1.1.290），存量设备主力（占比 84.93%），官方标注「按需使用/按需升级」 | 2026-06-30 |
| HarmonyOS | 6.1.0 (稳定) | API 23（DevEco Studio 6.1.0.830），历史稳定版本 | 2026-04-20 |

## 版本变更追踪

- **版本核对（2026-12-21）**：官方版本列表（更新时间 2026-11-30 18:30）最新仍为 **26.0.1**（Release，2026-11-30），未发布 26.0.2 / 26.1.0 / 27.0.0；26.0.0 仍为官方推荐版本（「推荐使用 / 推荐升级」），26.0.1 与 6.1.1(24) 均为「按需使用 / 按需升级」。26.0.0 版本概览页（更新时间 2026-11-23 21:09）与 DevEco Studio 26.0.1 特性页（2026-11-13 18:44）无变化：Windows/macOS 最新 26.0.0.865 Patch、鸿蒙电脑版 Beta3 26.0.0.221、SDK 26.0.0.105 / OpenHarmony 7.0；26.0.1 线为 26.0.1 Release 26.0.1.450 / Beta1 26.0.1.290。OS 新增和增强特性页 26.0.0 章节（页更新时间 2026-12-08 16:44）仍为已收录的 9 项能力，26.0.1 章节（2026-11-30 18:30）仍为 ArkUI 无障碍树绑定/解绑 C API 与 Contact Kit `SignificantDate` 两项，逐条比对无新增；首页 Kit 列表（应用框架 15、系统 35、媒体 10、图形 6、应用服务 28、AI 10，共 104 个）无新增 Kit、无描述变更。版本声明一致性检查中修正 `agc/references/analytics.md` 头部未标注当前基线的偏差。
- **版本核对（2026-12-14）**：官方版本说明导航「最新版本」仍为 **26.0.1**（Release，2026-11-30），未发布 26.0.2 / 26.1.0 / 27.0.0；DevEco Studio（Windows/macOS）最新仍为 26.0.0.865 Patch（26.0.0 页更新于 2026-11-11）、26.0.1 线为 26.0.1 Release 26.0.1.450 / Beta1 26.0.1.290（页更新于 2026-11-13），HarmonyOS SDK 无变化；OS 新增和增强特性页（26.0.1 更新于 2026-11-30 18:30）内容与上次核对一致，仍为 ArkUI 无障碍树绑定/解绑 C API 与 Contact Kit `SignificantDate` 两项；首页 Kit 列表（应用框架 15、系统 35、媒体 10、图形 6、应用服务 28、AI 10）逐项核对无新增 Kit。本次补充 **26.0.1 Release API 变更清单**（apidiff-26012，4 个 Kit）：Contacts Kit 新增 `Contact.significantDates` / `SignificantDate` / `SignificantDateType`，且 `contact.Event` 自 26.0.1 起废弃；Input Kit `pointer.setPointerStyle` 系列新增错误码 202；Network Kit `VpnConnection.create` 移除错误码 201 与 `ohos.permission.INTERNET` 要求；Ability Kit `saveEditedContentWithImage` 入参命名更正为 `pixelMap`。版本历史表中 6.1.1 的「生产推荐」表述已按官方口径改为「存量兼容，按需升级」。
- **版本核对（2026-12-07）**：官方版本列表确认 **26.0.1 已于 2026-11-30 正式 Release**（API 26.0.1，DevEco Studio 26.0.1 Release 26.0.1.450，HarmonyOS SDK 26.0.1 Release 基于 OpenHarmony SDK 26.0.1.130），未发布 26.0.2 / 26.1.0 / 27.0.0；官方使用建议为 26.0.1「按需使用 / 按需升级」，26.0.0 仍为「推荐使用 / 推荐升级」。26.0.1 Release 阶段新增 2 项 Kit 能力：ArkUI 无障碍树绑定/解绑 C API（`OH_ArkUI_AccessibilityBindExportTree` / `OH_ArkUI_AccessibilityUnbindExportTree`）、Contact Kit 联系人重要日期类 `SignificantDate`；DevEco Studio 26.0.1 Release 新增 [Lite] Native C++ 模板（Lite Wearable）、App Killed 日志过滤、MateBook Fold S 模拟器、`abiFilters` armv8m/riscv32、`filter.include` 打包 Native 产物等，工具链升级至 Hvigor 6.26.22 / Emulator 26.0.1.200；DevEco Testing 26.0.1 Release（26.0.1.105）支持 ArkUI 组件/ArkTS 对象泄漏引用链分析定位日志。首页 Kit 列表（应用框架 15、系统 35、媒体 10、图形 6、应用服务 28、AI 10）逐项核对无新增 Kit。
- **版本核对（2026-11-30）**：官方版本列表（更新时间 2026-11-17）最新仍为 26.0.1 Beta1（2026-11-10），26.0.0 Release 保持推荐版本，未发布 26.0.2 / 26.1.0 / 27.0.0；OS 新增和增强特性页（26.0.0 更新于 2026-11-11、26.0.1 更新于 2026-11-13）与首页 Kit 列表（应用框架 15、系统 35、媒体 10、图形 6、应用服务 28、AI 10）逐项核对无新增 Kit、无特性变化。新增收录 **DevEco Studio（鸿蒙电脑版）26.0.0 Beta3（26.0.0.221，2026-11-23）**：新增特性为鸿蒙电脑版 DevEco Code Plugin 首次发布，配套 Hvigor 7.26.11、ohpm 6.0.1、Command Line 26.0.0.221、codelinter 6.0.140，API 与 SDK 版本无变化。
- **版本核对（2026-11-23）**：官方最新版本仍为 26.0.1 Beta1（2026-11-10），26.0.0 Release 保持推荐版本，未发布 26.0.2 / 26.1.0 / 27.0.0；OS 新增和增强特性页与首页 Kit 列表逐项核对无新增 Kit。补齐 Map Kit、Game Service Kit、Graphics Accelerate Kit、User Authentication Kit 四处的 26.0.1 新增能力记录，并同步 system / agc / media 子技能的 26.0.1 变更追踪表。
- **API 26.0.1（26.0.1 Release，2026-11-30；Beta1 2026-11-10）**：26.0.0 的增量版本，官方标注「按需使用 / 按需升级」。35 个 Kit 新增或增强：Ability Kit 子进程信息查询、ArkTS `JSON.parseSendable` 与容器 Map 新接口、ArkUI 预加载 NavDestination / 动画 C API / TabContent `tabBarVisibility`、Basic Services Kit USB 管理与板级硬件信息、Core File Kit 卷管理、MDM Kit 打印机白名单与精确定时器、PDF Kit 自由绘制与多色高亮、Spatial Recon Kit 分档渲染与碰撞检测、Intents Kit 热词（可视可说）、Core Speech Kit 播报暂停/继续、IAP Kit 支付优惠查询等。**新增 Kit：Enterprise Foundation Kit（企业办公服务）**，提供企业场景下的数据备份与还原（仅 PC/2in1）。配套 DevEco Studio 26.0.1（Release 26.0.1.450，Hvigor 6.26.22、ohpm 26.0.1.220、modelVersion 26.0.1；Beta1 为 26.0.1.290 / Hvigor 6.26.20），已收录至根 SKILL.md「HarmonyOS 26.0.1 新增特性」与各领域「API 26.0.1 变更追踪」章节。
- **API 24 (6.1.1 Release)**：已发布。各 Skill 的 SKILL.md 中均含"API 24 Beta1 变更追踪"章节，记录 Ability Kit / ArkUI / ArkTS / ArkWeb / FAST Kit / Content Embed Kit / Enterprise Threat Protection Kit 等变更。
- **API 26 (26.0.0 Release)**：已于 2026-08-29 正式发布（配套 DevEco Studio 26.0.0.821、HarmonyOS SDK 26.0.0.105、OpenHarmony 7.0；自 API 26 起版本号采用语义化 X.Y.Z 格式）。特性清单与行为变更已纳入根 SKILL.md 与 dev/SKILL.md 的"API 26 变更追踪"章节；targetSdkVersion ≥ 26.0.0 需重点关注默认浏览器权限管控（ohos.permission.DEFAULT_WEB_BROWSER）、Agent Framework Kit 接口变更、JSVM 内核升级（132→144）等针对所有应用的变更。Release 阶段（Beta2 后）新增的 8 个 Kit 能力（Ability Kit 应用内存优化、ArkUI 窗口管理 C API、ArkWeb cookies 与错误页增强、ArkTS 容器跨线程传递、ArkGraphics 2D 3D 元数据、Audio Kit 录音降噪、Device Security Kit 图片内容证真、Performance Analysis Kit JS Crash 增强）已于 2026-09-07 收录；官方 OS 特性页 2026-09-09 更新增补的打包工具能力（扫描重复 so 文件、减小包大小，见 dev/references/publish.md）已于 2026-09-14 收录；DevEco Studio 26.0.0.851 Patch（2026-09-23）无新增特性，仅修复工具链（Hvigor 6.26.8 / Emulator 26.0.0.402），已于 2026-10-08 收录；DevEco Studio（鸿蒙电脑版）26.0.0 Beta1（26.0.0.201）于 2026-10-08 公测首发（集成 DevEco Code 工具，配套 Hvigor 7.26.8 / ohpm 6.0.1，经鸿蒙电脑应用市场获取），已于 2026-10-19 收录；开发套件测试服务工具 DevEco Testing 26.0.0（Release 26.0.0.500：上架预检兼容性、稳定性、UX 测试支持平板设备等，见 dev/references/testing.md）已于 2026-10-26 收录；DevEco Studio 26.0.0.865 Patch（2026-10-31）无新增特性，仅 Hvigor 6.26.8→6.26.9，已于 2026-11-02 收录；DevEco Studio（鸿蒙电脑版）26.0.0 Beta2（26.0.0.220，2026-11-06：工程模板新增 Car / Wearable / TV 设备类型、本地真机支持无线连接调试，配套 Hvigor 7.26.11）已于 2026-11-09 收录。
- **版本基线校正（2026-10-26）**：官方最新版本仍为 26.0.0 Release（页面更新时间 2026-10-08，无 26.0.1 / 27.0.0）。本次全量核对发现各子技能「适用版本」头部仍停留在旧版本（6.1 / API 23、6.1.1 / API 24、API 26 Beta2），已统一校正为「26.0.0 Release 为最新基线、6.1.1 / API 24 为存量兼容」，并将「生产环境推荐 API 24」更正为官方口径「26.0.0：新应用推荐使用 / 存量应用推荐升级」。

## 参与贡献

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/your-skill`)
3. 提交改动 (`git commit -m 'Add some skill'`)
4. 推送分支 (`git push origin feature/your-skill`)
5. 发起 Pull Request

## 许可证

[MIT License](LICENSE)
