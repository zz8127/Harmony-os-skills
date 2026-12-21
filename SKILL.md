---
name: harmonyos-master
description: |
  HarmonyOS 生态知识库总索引。整合华为 HarmonyOS 应用开发的完整技能体系。
  适用场景：开发 HarmonyOS 应用时，涉及 UI/框架、系统能力、媒体、AI、设计规范等任一领域。
---

# HarmonyOS 技能库

> **版本**：HarmonyOS 26.0.0 / API 26（Release，2026-08-29；底座 OpenHarmony 7.0，商用版 HarmonyOS 7.0.0.105；DevEco Studio Patch 26.0.0.865，2026-10-31（上一 Patch 26.0.0.851，2026-09-23）；鸿蒙电脑版 Beta3 26.0.0.221，2026-11-23；Beta2 26.0.0.220，2026-11-06；Beta1 26.0.0.201 公测首发，2026-10-08；Windows/macOS Beta2 26.0.0.621，2026-07-28）；HarmonyOS 26.0.1 / API 26.0.1（Release，2026-11-30；DevEco Studio 26.0.1 Release 26.0.1.450；SDK 26.0.1 Release 基于 OpenHarmony SDK 26.0.1.130；Beta1 26.0.1.290，2026-11-10；增量版本，官方标注按需使用/按需升级）；HarmonyOS 6.1.1 / API 24（Release，2026-05-26；Patch 6.1.1.290，2026-06-30）
> **更新时间**：2026-12-21
> **官方文档**：https://developer.huawei.com/consumer/cn/doc/

---

## 技能目录

| 技能 | 路径 | 覆盖内容 |
|------|------|---------|
| **开发规范** | `dev/SKILL.md` | Stage模型、ArkUI、ArkTS、权限、发布、NDK、行业实践、应用质量、最佳实践、FAQ |
| **系统能力** | `system/SKILL.md` | 蓝牙/Wi-Fi/NFC/定位/传感器/安全/车机/星闪/企业管理/穿戴/协同/测试/健康/天气 |
| **媒体服务** | `media/SKILL.md` | CameraKit/AVPlayer/AVSession/DRM/3D图形/铃声/编解码/2D绘制/ScanKit |
| **AI与元服务** | `ai-meta/SKILL.md` | IntentsKit/SpeechKit/VisionKit/基础AI/推理运行时/元服务/服务流转/智能体 |
| **设计规范** | `design/SKILL.md` | 设计原则/色彩/字体/图标/布局/动效/人机交互/UX最佳实践/控件/多设备 |
| **示例代码** | `samples/SKILL.md` | 官方示例代码/Gitee仓/按Kit分类索引 |
| **模板组件** | `templates/SKILL.md` | DevEco Studio模板/生态市场模板/主题图标资源 |
| **AGC 服务** | `agc/SKILL.md` | 应用分发/云开发/认证/增长/质量/变现/分析/游戏服务 |

---

## HarmonyOS SDK 六大领域

HarmonyOS SDK 开放 API 总数 **50000+**，覆盖六大领域：

| 领域 | 覆盖 Kit | 核心能力 |
|------|---------|---------|
| 应用框架 | AbilityKit、ArkUI、ArkData、ArkTS、ArkWeb、FormKit、AccessibilityKit、IMEKit、IPCKit、LocalizationKit、DataAugmentationKit、BackgroundTasksKit、CoreFileKit、PenKit、UIDesignKit、AccountKit、FileManagerServiceKit、DesktopExtensionKit | Stage模型、UIAbility、ArkTS声明式UI、数据管理、卡片、无障碍、输入法、IPC、国际化、数据增强、后台任务、文件管理、手写笔、华为账号、文件管理服务、桌面拓展 |
| 系统 | ConnectivityKit、LocationKit、SensorServiceKit、NetworkKit、**NetworkBoostKit**、AssetStoreKit、CarKit、FfrtKit、NearLinkKit、DriverDevelopmentKit、WearEngineKit、UniversalKeystoreKit、CryptoArchitectureKit、BasicServicesKit、DistributedKit、ServiceCollaborationKit、TestKit、EnterpriseThreatProtectionKit、FASTKit、HealthServiceKit、WeatherServiceKit、**InputKit**、**MultimodalAwarenessKit**、**MDMKit**、**DataLossPreventionKit**、**DeviceCertificateKit**、**OnlineAuthenticationKit**、**RemoteCommunicationKit**、**EnterpriseDataGuardKit**、**EnterpriseSpaceKit**、**UserAuthenticationKit**、**PerformanceAnalysisKit**、**TelephonyKit**、**AODNavigationKit**、**ConfidentialSpaceKit**、**LinxKit**、**ServiceSupportKit**、**MechanicKit**、**EnterpriseFoundationKit** | 蓝牙/Wi-Fi/NFC/星闪、定位、传感器、网络、**网络加速**、安全存储、车机、并发调度、驱动开发、穿戴、加解密、分布式、协同、测试、企业威胁防护、算法加速、运动健康、天气、**多模输入**、**多模态融合感知**、**企业设备管理**、**数据防泄漏**、**设备证书**、**在线认证**、**远场通信**、**企业数据保护**、**企业数字空间**、**用户认证**、**性能分析**、**电话蜂窝**、**熄屏导航**、**机密空间**、**灵犀加速**、**服务与支持**、**机械设备管理**、**企业办公服务** |
| 媒体 | CameraKit、MediaKit、AVSessionKit、AudioKit、AVCodecKit、DRMKit、RingtoneKit、ImageKit、MediaLibraryKit、**ScanKit** | 相机、音视频、播控、音频管理、编解码、版权保护、铃声、图片、相册、**统一扫码** |
| 图形 | ArkGraphics 2D、ArkGraphics 3D、SpatialReconKit、GraphicsAccelerateKit、XEngineKit、AREngine | 2D/3D绘制、空间建模、图形加速、GPU引擎、AR |
| 应用服务 | PushKit、AccountKit、AdsKit、IAPKit、PaymentKit、WalletKit、AppGalleryKit、**AppLinkingKit**、CalendarKit、ContactsKit、PreviewKit、ReaderKit、ScenarioFusionKit、CallServiceKit、LiveViewKit、LocationKit、MapKit、ShareKit、NotificationKit、**CloudFoundationKit**、**PDFKit**、HealthServiceKit、WeatherServiceKit、GameServiceKit、GameControllerKit、ScreenTimeGuardKit | 推送、账号、广告、支付、钱包、应用市场、**应用链接**、日历、联系人、预览、阅读、场景融合、通话、实况窗、地图、分享、通知、**云开发**、**PDF处理**、健康、天气、游戏 |
| AI | IntentsKit、SpeechKit、VisionKit、CoreSpeechKit、CoreVisionKit、NaturalLanguageKit、CANNKit、MindSporeLiteKit、NeuralNetworkRuntimeKit、AgentFrameworkKit、**ContentEmbedKit** | 意图分发、语音、视觉、基础语音/视觉/NLP、NPU加速、推理框架、智能体、**内容嵌入** |

---

## 版本历史

| HarmonyOS 版本 | API 版本 | DevEco Studio | 性质 | 发布日期 |
|---------------|---------|--------------|------|---------|
| **26.0.1** | **26.0.1** | **26.0.1 Release（26.0.1.450，2026.11.30；SDK 26.0.1 Release 基于 OpenHarmony SDK 26.0.1.130；Beta1 26.0.1.290，2026.11.10）** | **Release（增量版本，按需使用）** | **2026.11.30** |
| **26.0.0** | **26** | **26.0.0 Release（26.0.0.821，2026.08.29；Patch 26.0.0.851，2026.09.23；Patch 26.0.0.865，2026.10.31；鸿蒙电脑版 Beta3 26.0.0.221，2026.11.23；Beta2 26.0.0.220，2026.11.06；Beta1 26.0.0.201 公测首发，2026.10.08）；Windows/macOS Beta2（26.0.0.621，2026.07.28）；Beta1（26.0.0.461，2026.06.12）** | **Release（最新稳定，推荐）** | **2026.08.29** |
| **6.1.1** | **24** | **6.1.1 Release（6.1.1.280）；Patch（6.1.1.290，2026.06.30）** | **Release（存量兼容，按需升级）** | **2026.05.26** |
| **6.1.0** | **23** | **6.1.0 Release（6.1.0.830）** | **稳定** | **2026.04.20** |
| 6.0.2 | 22 | 6.0.2 Release | 稳定 | 2026.01.21 |
| 6.0.1 | 21 | 6.0.1 Release | 稳定 | 2025.11.20 |
| 6.0.0 | 20 | 6.0.0 Release | 稳定 | 2025.09.25 |
| 5.1.1 | 19 | 5.1.1 Release | 稳定 | 2025.06.30 |
| 5.0.5 | 17 | 5.0.5 Release | 稳定 | 2025.05.14 |
| 5.0.4 | 16 | 5.0.4 Release | 稳定 | 2025.03.29 |
| 5.0.2 | 14 | 5.0.2 Release | 稳定 | 2025.01.27 |

> ⚠️ **官方版本使用建议（2026-12-21）**：**API 26.0.0 为推荐版本**——新开发应用「推荐使用」，已开发应用「推荐升级」。**API 26.0.1（26.0.1 Release，2026-11-30）** 为增量版本，官方标注「按需使用 / 按需升级」，如需体验尝鲜特性可使用该版本创建工程。API 24（HarmonyOS 6.1.1 Release）为「按需使用/按需升级」，存量设备占比 84.93%，仍是当前在网主力。API 26 于 2026-08-29 正式 Release（配套 HarmonyOS SDK 26.0.0.105 / OpenHarmony 7.0）；targetSdkVersion ≥ 26.0.0 需关注「针对所有应用的变更」。

### 6.1.1 Patch 版本说明（2026-06-30）

DevEco Studio 6.1.1 Release 于 2026-06-30 发布 Patch 版本（6.1.1.290），API 版本号仍为 6.1.1(24)。Patch 版本主要修复 DevEco Studio 工具链问题，不涉及 API 能力新增。开发者可按需升级 DevEco Studio 至 Patch 版本以获得更稳定的开发体验。

### 更新记录（2026-07-27）

- **版本检查**：官方版本列表（更新时间 2026-06-27）确认最新版本仍为 26.0.0 Beta1（2026/06/12），未发布新版本或 Beta2
- **OS 新增特性页**（更新时间 2026-07-06）：与现有 SKILL.md 内容一致，无新增 Kit 特性
- **Kit 列表对比**：官方首页 Kit 与现有 references/ 文件完整对应
  - ⚠️ **Mechanic Kit**：仅出现在 API 26 Beta1 的 API 变更清单中，官方未发布公开指南页，暂不单独建文件，待官方文档公开后补充
  - ⚠️ **Data Protection Kit**：在多个版本的 API 变更清单中存在，与 DataLossPreventionKit 是否为同一 Kit 官方未明确说明，沿用现有 data-loss-prevention-kit.md 命名
- **设计变更补充**：补全 `design/references/design-changes.md` 中缺失的 7 次变更（2026-03-30 至 2026-06-12 HDC 版本发布），新增 14 篇设计文档及大量沉浸光感、智能座舱相关内容
- **design/SKILL.md**：更新适用版本至 API 26 Beta1 / API 24 Release，重写设计规范变更追踪章节

### 更新记录（2026-08-03）

- **版本检查**：官方版本列表（更新时间 2026-06-27）确认最新版本仍为 26.0.0 Beta1（2026/06/12），未发布新版本或 Beta2
- **Kit 列表对比**：官方首页 Kit 与现有 references/ 文件对比，发现 4 个新 Kit（官方文档更新时间 2026-07-28，在上次核对之后）
  - ✅ **AOD Navigation Kit**（熄屏导航服务）：系统/硬件，低功耗熄屏导航代理，仅支持 Phone
  - ✅ **Confidential Space Kit**（机密空间服务）：系统/安全，机密空间内运行数据应用处理隐私数据，支持 Phone/Tablet/PC/2in1
  - ✅ **Linx Kit**（灵犀加速库）：系统/基础功能，基于灵犀 CPU 核的软硬协同性能优化，支持 Phone/Tablet/PC/2in1/TV/Car
  - ✅ **Service Support Kit**（服务与支持）：系统/基础功能，设备硬件检测（屏幕/电池/主板），用于门店二手回收场景，仅支持 Phone/Tablet
- **新增参考文件**：`system/references/aod-navigation-kit.md`、`confidential-space-kit.md`、`linx-kit.md`、`service-support-kit.md`
- **Mechanic Kit**：仍未出现在官方首页 Kit 列表，仅在 API 26 Beta1 API 变更清单中存在，继续待官方文档公开后补充

### 更新记录（2026-08-11）

- **版本检查**：官方版本列表（更新时间 2026-07-28 19:14）确认新版本 **26.0.0 Beta2** 已于 2026/07/28 发布
  - DevEco Studio 26.0.0 Beta2（26.0.0.621）
  - SDK：HarmonyOS SDK 26.0.0 Beta2（基于 OpenHarmony SDK 26.0.0.32）
  - OS 新增特性页面更新时间 2026-08-06 16:31
- **Beta2 新增特性**：本次为重大版本更新，30+ Kit 新增或增强能力，详见下方「HarmonyOS 26.0.0 Beta2 新增特性」章节
  - 应用框架：Ability Kit（ModularObjectExtensionAbility 模块化对象、插件管理）、ArkUI（V2 状态管理组件、智慧手势、懒加载布局、环境变量组件）、ArkTS（多线程检测增强）
  - 系统：Device Security Kit（审计事件扩展）、FAST Kit（高性能排序、多项式求解、系统优化）、MDM Kit（账号管理）、Pen Kit（跟手性加速）、Remote Communication Kit（国密 TLCP、MPTCP）
  - 媒体：Audio Kit（设备增强管理）、AVSession Kit（播控布局自定义）、Media Kit（PCM 处理、广告插播、离线缓存、录屏暂停）
  - 应用服务：Map Kit（折线文字、3D 地球、信号路线）、PDF Kit（自定义渲染、二进制读取、坐标转换）
  - 4 个新 Kit（AOD Navigation/Confidential Space/Linx/Service Support Kit）在 Beta2 章节正式标记为"新增 Kit"，文件已在上次核对时创建，内容与官方说明一致，无需修改
- **Kit 列表对比**：官方首页 Kit 与现有 references/ 文件完整对应，无新增 Kit 需要建文件
- **Mechanic Kit**：仍未出现在官方首页 Kit 列表，继续待官方文档公开后补充

### 更新记录（2026-08-17）

- **版本检查**：官方版本列表（更新时间 2026-07-28 19:14）确认最新版本仍为 26.0.0 Beta2（2026/07/28），未发布新版本
- **Kit 列表对比**：从官方 SDK 页面（六大领域 Kit 全列表）与现有 references/ 文件逐一对比，各领域 Kit 均已覆盖
  - ✅ **Mechanic Kit**（机械设备管理服务）：已在官方 SDK 页面公开指南页（https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/mechanic-kit ，页面更新时间 2026-04-20），此前仅出现在 API 26 Beta1 变更清单中，本次正式收录
    - 起始版本 API 20，通过 mechanicManager 模块控制云台等机械体设备：设备连接管理、目标跟踪控制（人脸/物体跟踪、四种跟踪布局）、设备状态监控（三轴角度/旋转限制/运动参数）
    - 新增参考文件：`system/references/mechanic-kit.md`
- **README.md 统计修正**：各目录 references/ 实际文件数与 README 记载不符（README 记 121 篇），已按实际重新统计更新：dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4，共 **137 篇**

### 更新记录（2026-08-25）

- **版本检查**：官方版本列表（更新时间 2026-07-28 19:14）确认最新版本仍为 26.0.0 Beta2（2026/07/28），未发布新版本（无 Beta3 或 Release）
- **OS 新增特性页面**：更新时间 2026-08-06 16:31，与上次核对记录一致，无新增特性
- **Kit 列表对比**：从官方文档首页与 SDK 页面（六大领域 Kit 全列表）逐一对比，各领域 Kit 均已覆盖，无新增 Kit
  - ✅ **Data Protection Kit**：官方 SDK 页面系统分类列出"Data Protection Kit（数据保护服务）"，经核实其内容即数据防泄漏服务（DLP）文档，与 Data Loss Prevention Kit 为同一服务的不同分类名称；API 导入名仍为 `@kit.DataLossPreventionKit`，现有 `system/references/data-loss-prevention-kit.md` 已覆盖（文件标题即含"数据保护服务"），无需修改 —— 解决 2026-08-03 核对遗留疑问
  - ✅ **Mechanic Kit**：仍列于官方 SDK 页面（系统领域），已收录，无变化
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史一致；文档统计（dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4，共 137 篇）与实际文件数一致；API 26 仍为 Beta，版本变更追踪描述准确，无需修改

### 26.0.0 Release 版本说明（2026-08-29）

HarmonyOS 开发套件 26.0.0 于 2026-08-29 正式 Release 发布，包含 Beta1/Beta2 全部特性：

- **配套版本**：API 26.0.0、DevEco Studio 26.0.0.821（Release；Patch 26.0.0.851，2026-09-23）、HarmonyOS SDK 26.0.0.105（基于 OpenHarmony SDK Ohos_sdk_public 26.0.0.105）；SDK 内置于 DevEco Studio，安装时自动配套
- **底座升级**：OpenHarmony 升级至 7.0 Release，API 版本 26.0.0；商用版本 HarmonyOS 7.0.0.105 SP6 已面向 Mate 80、Pura 80 等机型推送
- **版本号格式**：自 API 26.0.0 起采用语义化版本（SemVer）X.Y.Z 格式，取代原 X.Y.Z (N) 格式（X 主版本/Y 次版本/Z 修订版本）
- **设备占比**：API 6.1.1 (24) 占 84.93%，API 26.0.0（7.0.0）占 4.65%，存量适配仍以 API 24 为主
- **Release 阶段新增特性**：Beta2 之后 Release 阶段新增 8 个 Kit 的能力（Ability Kit 应用内存优化、ArkUI 窗口管理 C API、ArkWeb cookies 与错误页增强、ArkTS 容器跨线程传递、ArkGraphics 2D 3D 元数据、Audio Kit 录音降噪、Device Security Kit 图片内容证真、Performance Analysis Kit JS Crash 增强），详见下方「Release 阶段新增特性」章节
- **DevEco Studio Patch（2026-09-23）**：DevEco Studio 26.0.0 Release 发布 Patch 版本（26.0.0.851），官方明确「无新增和增强特性」，仅修复工具链问题（Hvigor 6.26.4→6.26.8、HarmonyOS Emulator 26.0.0.400→26.0.0.402）；API 版本（26.0.0）与 HarmonyOS SDK（26.0.0.105）均无变化，开发者可按需升级以获得更稳定的开发体验
- **DevEco Studio 鸿蒙电脑版公测首发（2026-10-08）**：DevEco Studio（鸿蒙电脑版）26.0.0 Beta1（26.0.0.201）首次发布公测版，提供开发、构建、调试、调优等能力，集成 DevEco Code 工具；配套 HarmonyOS 26.0.0 Release SDK、Hvigor 7.26.8、ohpm 6.0.1，modelVersion 26.0.0，compatibleSdkVersion 最低 5.0.0(12)，compileSdkVersion 26.0.0，targetSdkVersion 5.0.0(12)~26.0.0；命令行工具 codelinter 6.0.140 / hvigorw 7.26.8；获取方式为鸿蒙电脑应用市场 > 我的 > 应用尝鲜；与 Windows/macOS 版相比部分能力存在差异（见官方「工具能力差异」说明）
- **DevEco Studio 鸿蒙电脑版 Beta3（2026-11-23）**：DevEco Studio（鸿蒙电脑版）26.0.0 Beta3（26.0.0.221）发布，新增特性为**鸿蒙电脑版 DevEco Code Plugin 首次发布**；配套 HarmonyOS 26.0.0 Release SDK、Hvigor 7.26.11、ohpm 6.0.1、modelVersion 26.0.0、Command Line 26.0.0.221、codelinter 6.0.140；compatibleSdkVersion 最低 5.0.0(12)，compileSdkVersion 26.0.0，targetSdkVersion 5.0.0(12)~26.0.0；API 版本（26.0.0）与 HarmonyOS SDK（26.0.0.105）均无变化

### 更新记录（2026-08-31）

- **版本检查**：确认 **26.0.0 已于 2026-08-29 正式 Release**（详见上方「26.0.0 Release 版本说明」）
- **针对所有应用的变更**（官方变更说明页更新时间 2026-08-19）：
  - **默认浏览器权限管控**：应用需申请 `ohos.permission.DEFAULT_WEB_BROWSER` 权限方可展示在默认浏览器备选列表并被设置为默认浏览器；面向浏览器类应用，需满足品类标准并通过安全/隐私/用户体验三项审核；于 HarmonyOS 下一正式发布版本生效
  - **Agent Framework Kit 接口变更**：OnDataCallback 接口 method 参数类型由枚举 AgentOperation 变更为 string；RequestContext.getClientSessionId 方法删除（仅 targetSdkVersion ≥ 26.0.0 生效）
  - **ArkTS**：JSVM chromium/v8 内核 132→144；JSVM 支持 WASM 解释器，jitless 默认行为变更；async 函数类型判定修复；convertxml fastConvertToJsObject 丢失同级 text 节点问题修复
  - **Ability Kit**：部分公共事件行为变更，增加管控
- **Beta2 特性补全**：核对官方 OS 新增特性页（更新时间 2026-08-06）发现 2 个 Kit 的 Beta2 特性此前未收录，本次补全：
  - ✅ **Core File Kit**：新增压缩解压缩模块，提供数据压缩和解压缩能力（文件打包分发、减少存储占用、加速网络传输）
  - ✅ **UI Design Kit**：新增颜色选择与收藏管理（网格/光谱/滑块三种模式）；HdsSnackBar 左侧图标/标题内容/关闭按钮样式；HdsListItem 多态样式；HdsListItemCard 单选框样式
  - 已同步更新 `dev/references/core-file-kit.md`、`dev/references/ui-design-kit.md`
- **Kit 列表对比**：官方文档首页 Kit 与现有 references/ 文件完整对应，无新增 Kit
- **README.md**：版本信息表与版本变更追踪已同步更新为 26.0.0 Release 状态

### 更新记录（2026-09-07）

- **版本检查**：官方版本列表（更新时间 2026-08-29 17:40）确认最新版本仍为 26.0.0 Release（2026/08/28），未发布新版本（无 26.0.1 / 27.0.0 Beta 等）
- **OS 新增和增强特性页面**：更新时间由 2026-08-06 16:31 更新为 **2026-08-29 17:40**，新增「26.0.0 Release 新增和增强特性」章节（页面 URL 为 harmonyos-releases/os-new-feature-2600），本次收录 8 个 Kit 的 Release 阶段新增能力：
  - 应用框架：Ability Kit（`appMemoryOptimizer` 应用内存优化模块）、ArkUI（无转场动效 C API、系统材质等级、窗口事件过滤 C API、画中画自动启动、窗口姿态模式）、ArkTS（容器类对象跨线程拷贝传递）、ArkWeb（subframe 错误页、隐私模式/partitioned cookies、C API 获取 cookies）
  - 媒体：Audio Kit（录音流降噪模式设置与获取）
  - 系统：Device Security Kit（图片内容证真签名检测/验证/信息提取 API）、Performance Analysis Kit（JS Crash 检测 NativeModuleErrorInfo）
  - 图形：ArkGraphics 2D（OHNativeWindow 3D 元数据属性设置/获取 C API）
- **Kit 列表对比**：官方文档首页 Kit 与现有 references/ 文件完整对应，无新增 Kit（Mechanic Kit 仍列于官方 SDK 页面系统领域，已收录，无变化）
- **文档更新**：根 SKILL.md 新增「Release 阶段新增特性」章节并更新 API 26 变更追踪表格；dev/SKILL.md、system/SKILL.md、media/SKILL.md 补充 API 26 Release 阶段变更；更新 8 个 references 文件（app-framework、arkts、ui-development、arkweb、performance-analysis-kit、graphics2d、audio-kit、device-security）补充 API 26 特性章节
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史一致；文档统计（dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4，共 137 篇）与实际文件数一致；版本变更追踪章节已同步补充 Release 阶段特性说明

### 更新记录（2026-09-14）

- **版本检查**：官方版本列表（更新时间 2026-08-29 17:40）确认最新版本仍为 26.0.0 Release（2026/08/28），未发布新版本（无 26.0.1 / 27.0.0 Beta 等）
- **OS 新增和增强特性页面**：更新时间由 2026-08-29 17:40 更新为 **2026-09-09 14:41**，26.0.0 Release 章节新增「工具」小节：
  - ✅ **打包工具（DevEco Studio 打包工具）**：新增支持扫描重复 so 文件，帮助开发者识别包内重复 so 文件，根据实际需求减小包大小（官方指南：harmonyos-guides/packing-tool）
  - 其余 Release/Beta2/Beta1 特性逐项核对，与现有文档一致，无其他新增
- **Kit 列表对比**：官方文档首页 Kit 与现有 references/ 文件完整对比（应用框架 15、系统 36、媒体 10、图形 6、应用服务 28、AI 10），均已覆盖，无新增 Kit；Mechanic Kit 仍列于官方 SDK 页面系统领域，已收录，无变化
- **文档更新**：根 SKILL.md「Release 阶段新增特性」章节补充工具条目并更新 API 26 变更追踪表格；dev/SKILL.md「API 26 Release 变更追踪」补充打包工具新能力；`dev/references/publish.md` 构建工具部分补充扫描重复 so 文件说明
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史一致；文档统计（dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4，共 137 篇）与实际文件数一致；版本变更追踪章节已同步补充打包工具特性说明

### 更新记录（2026-09-21）

- **版本检查**：官方版本列表（更新时间 2026-08-29 17:40）确认最新版本仍为 26.0.0 Release（2026/08/28），未发布新版本（无 26.0.1 / 27.0.0 Beta 等）
- **OS 新增和增强特性页面**：更新时间由 2026-09-09 14:41 更新为 **2026-09-15 17:32**，逐项核对 Release / Beta2 / Beta1 三大章节（Release 9 个条目、Beta2 各领域 Kit 特性、Beta1 章节目录），内容与现有文档记录完全一致，本次官方更新无新增特性（疑似链接或措辞微调）
- **Kit 列表对比**：官方文档首页与 SDK 页面（六大领域 Kit 全列表）逐一对比（SDK 页面：应用框架 15、系统 37、媒体 10、图形 6、应用服务 28、AI 10），均已覆盖，无新增 Kit；文档首页系统领域少列 AOD Navigation / Confidential Space / Linx / Mechanic / Service Support 5 个 Kit、应用框架少列 Content Embed Kit，以 SDK 页面为准；Mechanic Kit、Data Protection Kit（与 Data Loss Prevention Kit 同一服务）状态无变化
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史一致；文档统计（dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4，共 137 篇）与实际文件数一致；版本变更追踪章节描述准确，无需修改

### 更新记录（2026-09-28）

- **版本检查**：官方版本概览页面（更新时间 2026-09-14 11:07）确认最新版本仍为 **26.0.0 Release**（2026/08/29），未发布新版本（无 26.0.1 / 27.0.0 Beta 等）；配套信息无变化（DevEco Studio 26.0.0.821、HarmonyOS SDK 26.0.0.105 / OpenHarmony 7.0）
- **OS 新增和增强特性页面**：更新时间仍为 **2026-09-15 17:32**，与上次核对一致，Release / Beta2 / Beta1 三大章节内容无变化，无新增特性
- **Kit 列表对比**：官方 SDK 页面六大领域 Kit（应用框架 15、系统 37、媒体 10、图形 6、应用服务 28、AI 10）与现有 references/ 文件完整对应，无新增 Kit
  - 📌 **文档首页 Kit 展示变化**：系统领域本次已列出 AOD Navigation / Confidential Space / Linx / Service Support 4 个 Kit（2026-09-21 核对时该页面缺失），仅 Mechanic Kit 仍未在文档首页展示（以 SDK 页面为准，已收录）；上述 Kit 均已有 references 文件，无需改动
  - Data Protection Kit（SDK 页面）与 Data Loss Prevention Kit（文档首页）为同一服务的不同分类名称，状态无变化
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史一致；文档统计（dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4，共 137 篇）与实际文件数一致；版本变更追踪章节描述准确，无需修改

### 更新记录（2026-10-08）

- **版本检查**：官方版本列表（更新时间 2026-08-29 17:40）确认最新版本仍为 **26.0.0 Release**（2026/08/29），未发布新版本（无 26.0.1 / 27.0.0 Beta 等）
- **DevEco Studio Patch 版本**：官方版本概览页面（更新时间由 2026-09-14 11:07 更新为 **2026-09-23 17:11**）新增 **DevEco Studio 26.0.0 Release (26.0.0.851) Patch 版本（2026-09-23 发布）**
  - 官方「新增和增强特性」明确标注**无新增和增强特性**，仅修复工具链问题：Hvigor 6.26.4→6.26.8、HarmonyOS Emulator 26.0.0.400→26.0.0.402；API 版本（26.0.0）与 HarmonyOS SDK（26.0.0.105）均无变化
  - 已同步更新根 SKILL.md（版本说明/版本历史/配套版本/工具链升级）、dev/SKILL.md、README.md、MIGRATION.md 中的 DevEco Studio 版本信息
- **OS 新增和增强特性页面**：更新时间仍为 **2026-09-15 17:32**，与上次核对一致，Release / Beta2 / Beta1 三大章节内容无变化，无新增特性
- **Kit 列表对比**：官方文档首页六大领域 Kit（应用框架 15、系统 36、媒体 10、图形 6、应用服务 28、AI 10）与现有 references/ 文件完整对应，无新增 Kit
  - Mechanic Kit 仍未在文档首页展示（SDK 页面已收录，以 SDK 页面为准）；Data Protection Kit 与 Data Loss Prevention Kit 为同一服务的不同分类名称，状态无变化
- **README.md 核对**：版本信息表已更新 DevEco Studio 26.0.0.851 Patch 信息；文档统计（dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4，共 137 篇）与实际文件数一致；版本变更追踪章节已同步补充 Patch 说明

### 更新记录（2026-10-12）

- **版本检查**：官方版本列表（更新时间由 2026-08-29 17:40 变为 **2026-10-08 18:09**）确认最新版本仍为 **26.0.0 Release**（2026/08/28），未发布新版本（无 26.0.1 / 27.0.0 Beta 等）；DevEco Studio 最新仍为 **26.0.0.851 Patch**（2026-09-23），HarmonyOS SDK 26.0.0.105 无变化
- **官方文档中心 URL 迁移**：版本说明相关页面路径由 `harmonyos-releases/` 迁移至 `doccenter-release-notes/`（如 harmonyos-releases/overview-allversion → doccenter-release-notes/overview-allversion、harmonyos-releases/os-new-feature-2600 → doccenter-release-notes/os-new-feature-2600），旧链接自动跳转仍可访问，版本列表页与 OS 特性页更新时间同步变为 2026-10-08 18:09
- **OS 新增和增强特性页面**：更新时间由 2026-09-15 17:32 变为 **2026-10-08 18:09**，逐项核对 Release（9 个条目）/ Beta2（应用框架、系统 20、媒体 5、图形 2、应用服务各领域 Kit）/ Beta1（39 个 Kit）三大章节，内容与现有文档记录完全一致，无新增特性（更新时间变化与 URL 迁移相关）
- **Kit 列表对比**：官方文档首页六大领域 Kit（应用框架 15、系统 36、媒体 10、图形 6、应用服务 28、AI 10）与现有 references/ 文件完整对应，无新增 Kit
  - Mechanic Kit 仍未在文档首页展示（SDK 页面已收录，以 SDK 页面为准）；Data Protection Kit 与 Data Loss Prevention Kit 为同一服务的不同分类名称，状态无变化
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史一致；文档统计（dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4，共 137 篇）与实际文件数一致；版本变更追踪章节描述准确，无需修改

### 更新记录（2026-10-19）

- **版本检查**：官方版本列表（更新时间 2026-10-08 18:09）确认最新版本仍为 **26.0.0 Release**（2026/08/28），未发布新版本（无 26.0.1 / 27.0.0 Beta 等）；HarmonyOS SDK 26.0.0.105 无变化
- **DevEco Studio 鸿蒙电脑版公测首发（本次新收录）**：官方版本概览页面（更新时间 2026-10-08 18:09）显示 **DevEco Studio（鸿蒙电脑版）26.0.0 Beta1（26.0.0.201）于 2026-10-08 首次发布公测版**
  - 提供开发、构建、调试、调优等能力，集成 DevEco Code 工具；官方新增和增强特性页明确标注「首次发布！」
  - 配套 HarmonyOS 26.0.0 Release SDK、Hvigor 7.26.8、ohpm 6.0.1，modelVersion 26.0.0；compatibleSdkVersion 最低 5.0.0(12)，compileSdkVersion 26.0.0，targetSdkVersion 5.0.0(12)~26.0.0
  - 命令行工具：codelinter 6.0.140 / hvigorw 7.26.8；获取方式为鸿蒙电脑应用市场 > 我的 > 应用尝鲜
  - 与 Windows/macOS 版 DevEco Studio 相比部分能力仍有差异（见官方「工具能力差异」说明）
  - Windows/macOS 版最新仍为 26.0.0.851 Patch（2026-09-23），无新 Patch
- **OS 新增和增强特性页面**：更新时间仍为 **2026-10-08 18:09**，Release / Beta2 章节逐项核对与现有文档记录完全一致，无新增特性
- **Kit 列表对比**：官方文档首页六大领域 Kit（应用框架 15、系统 36、媒体 10、图形 6、应用服务 28、AI 10）与现有 references/ 文件完整对应，无新增 Kit
  - Mechanic Kit 仍未在文档首页展示（SDK 页面已收录，以 SDK 页面为准）；Data Protection Kit 与 Data Loss Prevention Kit 为同一服务的不同分类名称，状态无变化
- **README.md 核对**：文档统计（dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4，共 137 篇）与实际文件数一致；版本信息表与版本变更追踪章节已同步补充鸿蒙电脑版 DevEco Studio 公测信息

### 更新记录（2026-10-26）

- **版本检查**：官方版本列表（更新时间 2026-10-08 18:09）确认最新版本仍为 **26.0.0 Release**（2026/08/28），未发布新版本（无 26.0.1 / 27.0.0 Beta 等）；HarmonyOS SDK 26.0.0.105 无变化
- **OS 新增和增强特性页面**：更新时间仍为 **2026-10-08 18:09**，Release 章节条目（Ability Kit、ArkGraphics 2D、ArkTS、ArkUI、ArkWeb、Audio Kit、Device Security Kit、Performance Analysis Kit、工具）逐项核对与现有文档一致，无新增特性，无 26.0.1 / 27.0.0 等新版本章节
- **Kit 列表对比**：官方文档首页六大领域 Kit（应用框架 15、系统 36、媒体 10、图形 6、应用服务 28、AI 10）与现有 references/ 文件完整对应，无新增 Kit
  - Mechanic Kit 仍未在文档首页展示（SDK 页面已收录，以 SDK 页面为准）；Data Protection Kit 与 Data Loss Prevention Kit 为同一服务的不同分类名称，状态无变化
- **DevEco Testing 26.0.0（本次新收录）**：官方版本说明导航中 DevEco Testing（开发套件测试服务工具，含 DevEco Testing Hyper、上架预检、性能/稳定性/UX/安全/功耗/功能体验基础质量测试、应用探索测试、回归测试及设备投屏、UIViewer 实用工具）有独立的「新增和增强特性」页面（更新时间 2026-10-08 18:09），此前未收录
  - 26.0.0 Release（26.0.0.500）：上架预检兼容性、稳定性、UX 测试支持平板设备
  - Beta2（26.0.0.400）：上架预检效率提升（综合预检检测时长 8 小时降至 6 小时）、内存泄露检测支持 Kotlin、支持命令行执行测试服务
  - Beta1（26.0.0.300）：稳定性检测增强（指定入口定向激发、覆盖更全的内存泄漏检测）、UX 检测支持直板机/折叠屏多设备布局对比
  - 官方版本概览页配套版本表格未列出 DevEco Testing（其为独立测试服务工具，非 DevEco Studio 组件）
  - 已同步更新 `dev/references/testing.md`（新增 DevEco Testing 测试服务小节及官方链接）、`dev/SKILL.md`（导航表格）
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史一致；文档统计（dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4，共 137 篇）与实际文件数一致；版本变更追踪章节已同步补充 DevEco Testing 说明

### 版本基线校正（2026-10-26）

本次为人工全量核对，官方版本未变化（最新仍为 26.0.0 Release，页面更新时间 2026-10-08 18:09，无 26.0.1 / 27.0.0），但发现知识库内部版本声明长期未同步，予以统一校正：

- **问题**：此前的更新只维护了根 SKILL.md 的版本历史，8 个子技能的「适用版本 / 版本说明」头部仍停留在旧版本——templates、media、samples 为「HarmonyOS 6.1 / API 23」，agc、ai-meta 为「HarmonyOS 6.1.1 / API 24」，system 为「API 26（Beta2）」，design 正文为「API 26 Beta2」，dev 的 frontmatter 为「HarmonyOS 6.1，基于 API 23」
- **校正**：8 个子技能（dev / system / media / ai-meta / design / agc / samples / templates）的全部版本声明统一为 **HarmonyOS 26.0.0 / API 26（Release）为最新基线，HarmonyOS 6.1.1 / API 24（Release）为存量兼容**，并注明 API 26 底座为 OpenHarmony 7.0
- **生产口径校正**：原「生产环境推荐 API 24」与官方 2026-10-08 版本使用建议不符——官方对 26.0.0 标注「新开发应用：推荐使用 / 已开发应用：推荐升级」，对 6.1.1(24) 标注「按需使用 / 按需升级」。已改为官方口径，并保留 API 24 存量设备占比 84.93% 的说明
- **README.md**：基准版本由「HarmonyOS 6.1.0 (API 23)」更正为「HarmonyOS 26.0.0 (API 26)」，徽章同步为 API 24/26
- **文档数量**：8 个 references/ 目录实际 .md 文件数 dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4，共 137 篇，与 README 统计一致，无需调整

### 更新记录（2026-11-02）

- **版本检查**：官方版本列表（更新时间 2026-10-08 18:09）确认最新版本仍为 **26.0.0 Release**（2026/08/28），未发布新版本（无 26.0.1 / 27.0.0 等）；HarmonyOS SDK 26.0.0.105 / OpenHarmony 7.0 无变化
- **DevEco Studio Patch（本次新收录）**：官方版本概览与 DevEco Studio「新增和增强特性」页面更新时间更新为 **2026-10-31 11:23**，新增 **DevEco Studio 26.0.0 Release (26.0.0.865) Patch 版本（2026-10-31 发布）**
  - 官方明确标注**无新增和增强特性**，仅修复工具链问题：Hvigor 6.26.8→6.26.9、Command Line 26.0.0.865；HarmonyOS Emulator（26.0.0.402）、ohpm（26.0.0.630）、Node.js（24.14.1）、modelVersion（26.0.0）无变化
  - API 版本（26.0.0）与 HarmonyOS SDK（26.0.0.105）均无变化，开发者可按需升级以获得更稳定的开发体验
  - 已同步更新根 SKILL.md（版本说明/版本历史/工具链升级）、dev/SKILL.md、README.md、templates/references/deveco-templates.md、MIGRATION.md
- **OS 新增和增强特性页面**：更新时间仍为 **2026-10-08 18:09**，Release 章节条目（Ability Kit、ArkGraphics 2D、ArkTS、ArkUI、ArkWeb、Audio Kit、Device Security Kit、Performance Analysis Kit、工具）逐项核对与现有文档一致，无新增特性
- **Kit 列表对比**：官方文档首页六大领域 Kit 与现有 references/ 文件完整对应，无新增 Kit；Mechanic Kit 仍未发布公开指南页，维持待收录状态
- **版本声明一致性检查**：根 SKILL.md 版本/更新时间行、8 个子技能 SKILL.md 版本声明、references/ 适用版本头部均为「26.0.0 / API 26（Release）为最新基线、6.1.1 / API 24（Release）为存量兼容」；未发现「生产环境推荐 API 24」或旧版本残留
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史一致，徽章 API 24/26、文档统计 137 篇与实际文件数一致

### 更新记录（2026-11-09）

- **版本检查**：官方版本列表（更新时间 2026-10-08 18:09）确认最新版本仍为 **26.0.0 Release**（2026/08/28），未发布新版本（无 26.0.1 / 27.0.0 等）；HarmonyOS SDK 26.0.0.105 / OpenHarmony 7.0 无变化；官方使用建议不变（26.0.0：新开发应用推荐使用 / 已开发应用推荐升级；6.1.1(24)：按需使用 / 按需升级）
- **OS 新增和增强特性页面**：更新时间仍为 **2026-10-08 18:09**，Release 章节条目（Ability Kit、ArkGraphics 2D、ArkTS、ArkUI、ArkWeb、Audio Kit、Device Security Kit、Performance Analysis Kit、工具）逐项核对与现有文档一致，无新增特性
- **Kit 列表对比**：官方文档首页六大领域 Kit（应用框架 15、系统 36、媒体 10、图形 6、应用服务 28、AI 10）与现有 references/ 文件完整对应，无新增 Kit
  - Mechanic Kit 仍未在文档首页展示（SDK 页面已收录）；Data Protection Kit 与 Data Loss Prevention Kit 为同一服务的不同分类名称，状态无变化
- **DevEco Studio 鸿蒙电脑版 Beta2（本次新收录）**：官方版本概览与鸿蒙电脑版「新增和增强特性」页面更新时间更新为 **2026-11-06 17:55**，新增 **DevEco Studio 26.0.0 Beta2（26.0.0.220）**（2026-11-06 发布）
  - 新增和增强特性：创建工程时工程模板新增 Car / Wearable / TV 设备类型；使用本地真机运行应用时支持通过无线连接方式进行调试
  - 配套关系：HarmonyOS 26.0.0 Release SDK、Hvigor 7.26.11（Beta1 为 7.26.8）、ohpm 6.0.1、modelVersion 26.0.0、Command Line 26.0.0.220、codelinter 6.0.140；compatibleSdkVersion 最低 5.0.0(12)，compileSdkVersion 26.0.0，targetSdkVersion 5.0.0(12)~26.0.0
  - Windows/macOS 版最新仍为 26.0.0.865 Patch（2026-10-31），API 版本（26.0.0）与 HarmonyOS SDK（26.0.0.105）均无变化
  - 已同步更新根 SKILL.md（版本说明/版本历史/DevEco Studio 工具链升级）、dev/SKILL.md、templates/references/deveco-templates.md、README.md
- **版本声明一致性检查**：根 SKILL.md 版本/更新时间行、8 个子技能 SKILL.md 版本声明均为「26.0.0 / API 26（Release）为最新基线、6.1.1 / API 24（Release）为存量兼容」；补正 9 个 references 文件头部残留的「HarmonyOS 6.1 / API 23」旧版本行（image-kit、crypto-architecture、live-view-kit、pdf-kit、map-kit、ui-design-kit、scan-kit、telephony-kit、share-kit），统一为 26.0.0 基线声明；未发现「生产环境推荐 API 24」残留
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史一致，徽章 API 24/26、文档统计 137 篇与实际文件数一致（dev 35、system 51、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4）

### 更新记录（2026-11-16）

- **版本检查（本次为新版本发布）**：官方版本列表确认新增 **26.0.1 Beta1**（API 26.0.1，2026/11/10 发布），配套 DevEco Studio 26.0.1 Beta1（26.0.1.290）、HarmonyOS SDK 26.0.1 Beta1（基于 OpenHarmony SDK Ohos_sdk_public 26.0.1.120）。官方标注「按需使用 / 按需升级」，仅供应新增特性尝鲜；Beta 版 DevEco Studio 开发的应用不能上架应用市场。26.0.0 Release 仍为最新稳定推荐版本（Windows/macOS 最新 26.0.0.865 Patch，鸿蒙电脑版 Beta2 26.0.0.220，SDK 26.0.0.105 / OpenHarmony 7.0 均无变化）
- **OS 新增和增强特性（26.0.1 Beta1）**：新增「26.0.1 Beta1」章节，覆盖 35 个 Kit 的新增/增强能力，详见下方「HarmonyOS 26.0.1 新增特性」章节
- **新增 Kit**：**Enterprise Foundation Kit（企业办公服务）** —— 面向企业应用的 2in1 能力，开放企业场景下的用户数据与应用沙箱数据备份/还原，支撑批量部署。已新建 `system/references/enterprise-foundation-kit.md`，并在 system/SKILL.md 导航与根 SKILL.md 系统领域 Kit 列表中登记
- **文档补充**：为 dev / system / media / ai-meta / agc 五个领域的 29 个 references 文件新增「26.0.1 Beta1 新增（2026-11-10）」小节（ArkTS、ArkUI、Ability Kit、Core File Kit、PDF Kit、Localization Kit、Performance Analysis Kit、File Manager Service Kit、Call Service Kit、UI Design Kit、MDM Kit、Basic Services Kit、Background Tasks Kit、Device Security Kit、Device Certificate Kit、Enterprise Data Guard Kit、Health Service Kit、Weather Service Kit、Input Kit、Wear Engine Kit、FAST Kit、Image Kit、Media Kit、ArkGraphics 2D、Spatial Recon Kit、Intents Kit、Core Speech Kit、CANN Kit、IAP Kit、AppGallery Kit、Data Protection Kit 等）
- **子技能同步**：dev/SKILL.md（版本表新增 26.0.1 行、版本说明、API 26.0.1 变更追踪）、system/SKILL.md（26.0.1 变更追踪 + 企业办公服务导航）、media/SKILL.md、ai-meta/SKILL.md、agc/SKILL.md 均新增 26.0.1 变更追踪章节；templates/references/deveco-templates.md 补充 DevEco Studio 26.0.1 Beta1 模板配套
- **版本声明一致性检查**：根 SKILL.md 版本行/更新时间行已更新为 2026-11-16；8 个子技能「适用版本 / 版本说明」仍为「26.0.0 / API 26（Release）为最新基线、6.1.1 / API 24（Release）为存量兼容」，与官方口径一致（26.0.1 为 Beta 尝鲜，不作为基线）；未发现「生产环境推荐 API 24」等旧表述
- **README.md 核对**：徽章与版本信息表已同步 26.0.1 Beta1；文档统计由 137 篇更新为 138 篇（system 51→52）

### 更新记录（2026-11-23）

- **版本检查**：官方版本列表仍为「最新版本(26.0.1)」，未发布 26.0.2 / 26.1.0 / 27.0.0；26.0.1 版本概览与 OS 新增和增强特性页更新时间均为 2026-11-13 18:44，26.0.0 版本概览与 OS 特性页更新时间均为 2026-11-11 10:53，配套关系（API 26.0.1 / DevEco Studio 26.0.1 Beta1 26.0.1.290 / SDK 26.0.1 Beta1 26.0.1.120）无变化
- **OS 新增和增强特性核对**：26.0.1 Beta1 的 35 个 Kit 条目、26.0.0 Release 的 8 个 Kit 与「工具」条目逐项比对，官方表述与现有文档一致，无新增或变更
- **官方首页 Kit 列表核对**：应用框架 / 系统 / 媒体 / 图形 / 应用服务 / AI 六领域 Kit 与 references 文件一一对应，无新增 Kit；Enterprise Foundation Kit（企业办公服务）与 Mechanic Kit 仍未在首页 Kit 列表展示，沿用「仅随版本特性发布、以指南页为准」的收录方式
- **references 内容补全**：补齐 4 个文件缺失的 26.0.1 能力——`system/references/map-kit.md`（3D 地球球体中线比例 `mapCommon.SphereParams`）、`agc/references/game-service.md`（实况窗后台保活本地调试、游戏触控区域 `GameTouchArea`、基础游戏服务支持 Car 设备）、`media/references/arkgraphics-3d.md`（Graphics Accelerate Kit 资源包后台下载开关查询与设置）、`system/references/security-kits.md`（User Authentication Kit 用户识别能力）
- **子技能同步**：system/SKILL.md、agc/SKILL.md、media/SKILL.md 的「API 26.0.1 Beta1 变更追踪」表格补齐 Map Kit、Game Service Kit、Graphics Accelerate Kit 三行
- **版本声明一致性检查**：根 SKILL.md 版本行与更新时间行、8 个子技能 SKILL.md 版本声明、references 适用版本头部均为「26.0.0 / API 26（Release）为最新基线、6.1.1 / API 24（Release）为存量兼容」；修正 `dev/references/publish.md` 头部将 API 23 / 22 表述为当前「稳定」的口径，标注为历史版本；未发现「生产环境推荐 API 24」残留
- **README.md 核对**：版本信息表、徽章（API 24/26、HarmonyOS 26）与实际基准一致；文档统计 138 篇（dev 35、system 52、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4）与实际文件数一致

### 更新记录（2026-11-30）

- **版本检查**：官方版本列表（更新时间 2026-11-17 16:15）最新仍为 **26.0.1 Beta1**（2026/11/10），未发布 26.0.2 / 26.1.0 / 27.0.0；26.0.0 Release 仍为推荐版本，官方使用建议不变（26.0.0：新开发应用推荐使用 / 已开发应用推荐升级；6.1.1(24)：按需使用 / 按需升级）
- **DevEco Studio 鸿蒙电脑版 Beta3（本次新收录）**：26.0.0 版本概览页面（更新时间 2026-11-23 21:09）新增 **DevEco Studio 26.0.0 Beta3（26.0.0.221）**（2026-11-23 发布）
  - 新增和增强特性：**鸿蒙电脑版 DevEco Code Plugin 首次发布**（官方新增和增强特性页仅此一项）
  - 配套关系：HarmonyOS 26.0.0 Release SDK、Hvigor 7.26.11、ohpm 6.0.1、modelVersion 26.0.0、Command Line 26.0.0.221、codelinter 6.0.140；compatibleSdkVersion 最低 5.0.0(12)，compileSdkVersion 26.0.0，targetSdkVersion 5.0.0(12)~26.0.0
  - Windows/macOS 版最新仍为 26.0.0.865 Patch（2026-10-31）；API 版本（26.0.0）与 HarmonyOS SDK（26.0.0.105 / OpenHarmony 7.0）均无变化
- **OS 新增和增强特性核对**：26.0.0 页（更新时间 2026-11-11 10:53）与 26.0.1 页（更新时间 2026-11-13 18:44）更新时间与上次核对一致，26.0.1 Beta1 的 35 个 Kit 条目与 26.0.0 Release 章节逐项比对无新增或变更
- **官方首页 Kit 列表核对**：应用框架 15、系统 35、媒体 10、图形 6、应用服务 28、AI 10 共 104 个 Kit，与 references 文件一一对应，无新增 Kit；Enterprise Foundation Kit（企业办公服务）与 Mechanic Kit 仍未在首页 Kit 列表展示，沿用「以指南页 / SDK 页面为准」的收录方式；Data Protection Kit 与 Data Loss Prevention Kit 仍为同一服务的不同分类名称
- **文档同步**：根 SKILL.md（版本行 / 更新时间 / 版本历史 / 26.0.0 版本说明）、dev/SKILL.md（版本说明）、templates/references/deveco-templates.md（DevEco Studio 版本提示）、README.md（版本信息表 / 版本变更追踪）同步 Beta3 信息
- **版本声明一致性检查**：根 SKILL.md 版本行与更新时间行、8 个子技能 SKILL.md 版本声明均为「26.0.0 / API 26（Release）为最新基线、6.1.1 / API 24（Release）为存量兼容」；references 中以 `> **适用版本**：` 开头的头部行均为 26.0.0 / API 26 口径，各 Kit 真实最低版本声明（如 5.1.0(18)+、6.0.2(22)+）原样保留；未发现「生产环境推荐 API 24」「API 26（Beta2）」等旧表述
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史一致；文档统计 138 篇（dev 35、system 52、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4）与实际文件数一致，徽章无需调整

### 更新记录（2026-12-07）

- **版本检查（本次为新版本发布）**：官方版本列表确认 **26.0.1 已于 2026/11/30 正式 Release**（API 26.0.1，DevEco Studio 26.0.1 Release 26.0.1.450，HarmonyOS SDK 26.0.1 Release 基于 OpenHarmony SDK Ohos_sdk_public 26.0.1.130），未发布 26.0.2 / 26.1.0 / 27.0.0；官方使用建议为 26.0.1「按需使用 / 按需升级」，26.0.0 仍为「推荐使用 / 推荐升级」，6.1.1(24) 为「按需使用 / 按需升级」
- **26.0.0 配套核对**：26.0.0 版本概览无变化——Windows/macOS 最新仍为 26.0.0.865 Patch（2026-10-31），鸿蒙电脑版最新仍为 Beta3（26.0.0.221，2026-11-23），SDK 26.0.0.105 / OpenHarmony 7.0 无变化
- **OS 新增和增强特性（26.0.1 Release 阶段）**：官方 OS 新增和增强特性页新增「26.0.1 Release」章节，在 Beta1 的 35 个 Kit 基础上新增 2 项能力
  - 应用框架：ArkUI 新增 C API，支持将外部 ArkUI 子树绑定到第三方框架无障碍树中指定的占位节点（`OH_ArkUI_AccessibilityBindExportTree`）及解绑接口（`OH_ArkUI_AccessibilityUnbindExportTree`）
  - 应用服务：Contact Kit 新增联系人重要日期类定义 `SignificantDate`
- **DevEco Studio 26.0.1 Release（26.0.1.450）**：工具链 Hvigor 6.26.20→6.26.22、Emulator 26.0.1.100→26.0.1.200、Command Line 26.0.1.450；新增 [Lite] Native C++ 工程模板（Lite Wearable）、App Killed 日志按类型/时间范围过滤、2in1 Foldable 品类 MateBook Fold S 模拟器、`abiFilters` 支持 armv8m/riscv32（仅 LiteWearable）、`filter.include` 指定打包 Native 产物、Native Leaks 会话数据导入导出、ArkTS Snapshot Comparison 聚类展示
- **DevEco Testing 26.0.1 Release（26.0.1.105）**：内存泄漏检测的 ArkUI 组件/ArkTS 对象泄漏类型问题支持提供引用链分析定位日志
- **Kit 列表对比**：官方文档首页六大领域 Kit（应用框架 15、系统 35、媒体 10、图形 6、应用服务 28、AI 10）与现有 references/ 文件完整对应，无新增 Kit；Enterprise Foundation Kit 与 Mechanic Kit 仍未在首页 Kit 列表展示，沿用「以指南页 / SDK 页面为准」的收录方式；Data Protection Kit 与 Data Loss Prevention Kit 仍为同一服务的不同分类名称
- **文档更新**：根 SKILL.md（版本行 / 更新时间 / 版本历史 / 26.0.1 章节 Release 阶段特性与工具链）、`dev/references/ui-development.md`（ArkUI 无障碍树绑定 C API）、`dev/references/app-service-kits.md`（Contact Kit SignificantDate）、`dev/references/testing.md`（DevEco Testing 26.0.1）、`templates/references/deveco-templates.md`（DevEco Studio 26.0.1 Release 配套）、dev/SKILL.md（版本表与 26.0.1 变更追踪）、README.md（版本信息表 / 版本变更追踪）
- **版本声明一致性检查**：根 SKILL.md 版本行与更新时间行、8 个子技能 SKILL.md 版本声明均为「26.0.0 / API 26（Release）为最新基线、6.1.1 / API 24（Release）为存量兼容」；references 中以 `> **适用版本**：` 开头的头部行均为 26.0.0 / API 26 口径，各 Kit 真实最低版本声明（如 5.1.0(18)+、6.0.2(22)+）原样保留；未发现「生产环境推荐 API 24」「API 26（Beta2）」等旧表述
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史一致；文档统计 138 篇（dev 35、system 52、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4）与实际文件数一致，徽章无需调整

### 更新记录（2026-12-14）

- **版本检查（本次无新版本）**：官方版本说明导航的「最新版本」仍为 **26.0.1**（Release，2026-11-30），未发布 26.0.2 / 26.1.0 / 27.0.0；26.0.0 仍为官方推荐版本（新开发应用「推荐使用」/ 已开发应用「推荐升级」），6.1.1(24) 为「按需使用 / 按需升级」
- **配套版本核对**：DevEco Studio（Windows/macOS）最新仍为 26.0.0.865 Patch（26.0.0 版本说明页更新于 2026-11-11），26.0.1 线仍为 26.0.1 Release（26.0.1.450）/ Beta1（26.0.1.290，页面更新于 2026-11-13）；HarmonyOS SDK 26.0.0.105 / 26.0.1（基于 OpenHarmony SDK 26.0.1.130）均无变化
- **OS 新增和增强特性页核对**：26.0.1 页更新时间仍为 2026-11-30 18:30，26.0.1 Release 阶段仍为 ArkUI 无障碍树绑定/解绑 C API 与 Contact Kit `SignificantDate` 两项；26.0.0 页无新增条目
- **API 变更清单通道核对**：官方将 26.0.1 的 API 变更分为「26.0.1 Release 引入的 API」（apidiff-26012，4 个 Kit）与「26.0.1 Beta1 引入的 API」（apidiff-26011，35 个 Kit）两级
  - Contacts Kit：新增 `Contact.significantDates`、`SignificantDate`（`dateType` / `dateValue` / `dateName`）、`SignificantDateType`（`DATE_TYPE_OTHER` / `DATE_TYPE_BIRTHDAY` / `DATE_TYPE_LUNAR_BIRTHDAY` / `DATE_TYPE_ANNIVERSARY`）；`contact.Event` 类及 `events` 字段自 26.0.1 起废弃，建议迁移至 `SignificantDate`
  - Input Kit：`pointer.setPointerStyle` / `setPointerStyleSync` 新增错误码 202（非系统应用调用）
  - Network Kit：`VpnConnection.create` 移除错误码 201 与 `ohos.permission.INTERNET` 声明要求
  - Ability Kit：`PhotoEditorExtensionContext.saveEditedContentWithImage` 入参命名由 `pixeMap` 更正为 `pixelMap`（签名不变）
- **Kit 列表对比**：官方文档首页六大领域 Kit（应用框架 15、系统 35、媒体 10、图形 6、应用服务 28、AI 10）共 104 个，与现有 references/ 文件一一对应，无新增 Kit；Enterprise Foundation Kit、Mechanic Kit 仍未在首页 Kit 列表展示，沿用「以指南页 / SDK 页面为准」的收录方式；Data Protection Kit 与 Data Loss Prevention Kit 仍为同一服务的不同分类名称。首页将 Content Embed Kit、Pen Kit、Desktop Extension Kit 等归入与本库领域表不同的分类，本库保持以功能视角归类，不调整目录结构
- **文档更新**：根 SKILL.md（更新时间 / 官方版本使用建议日期 / 版本历史 6.1.1 性质表述）、`dev/references/app-service-kits.md`（Contacts Kit `SignificantDate` 接口明细与 `contact.Event` 废弃说明）、README.md（版本信息表 / 版本变更追踪）
- **版本声明一致性检查**：根 SKILL.md 版本行与更新时间行、8 个子技能 SKILL.md 版本声明均为「26.0.0 / API 26（Release）为最新基线、6.1.1 / API 24（Release）为存量兼容」；references 中以 `> **适用版本**：` 开头的头部行均为 26.0.0 / API 26 口径，各 Kit 真实最低版本声明（如 5.1.0(18)+、6.0.2(22)+）原样保留；版本历史表中 6.1.1 的「生产推荐」表述已按官方口径改为「存量兼容，按需升级」，未发现「生产环境推荐 API 24」「API 26（Beta2）」等旧表述
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史最新三行一致；文档统计 138 篇（dev 35、system 52、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4）与实际文件数一致，徽章无需调整

### 更新记录（2026-12-21）

- **版本检查（本次无新版本）**：官方版本列表（更新时间 2026-11-30 18:30）最新仍为 **26.0.1**（Release，2026/11/30），未发布 26.0.2 / 26.1.0 / 27.0.0；使用建议为 26.0.0「新开发应用推荐使用 / 已开发应用推荐升级」、26.0.1「按需使用 / 按需升级」、6.1.1(24)「按需使用 / 按需升级」
- **配套版本核对**：26.0.0 版本概览页（更新时间 2026-11-23 21:09）无变化——DevEco Studio（Windows/macOS）最新仍为 26.0.0.865 Patch（2026-10-31），鸿蒙电脑版最新仍为 Beta3（26.0.0.221，2026-11-23），SDK 26.0.0.105 / OpenHarmony 7.0 不变；26.0.1 线仍为 26.0.1 Release（26.0.1.450）/ Beta1（26.0.1.290，DevEco Studio 26.0.1 特性页更新于 2026-11-13 18:44，Beta1 配套 Hvigor 6.26.20、ohpm 26.0.1.220、Emulator 26.0.1.100、modelVersion 26.0.1）
- **OS 新增和增强特性页核对**：
  - 26.0.0 页更新时间变为 2026-12-08 16:44，「26.0.0 Release 新增和增强特性」章节仍为已收录的 9 项（Ability Kit `appMemoryOptimizer`、ArkGraphics 2D 3D 元数据 C API、ArkTS 容器类跨线程拷贝传递、ArkUI 无转场动效 C API / 系统材质等级 / 窗口事件过滤 C API / 画中画自动启动 / 窗口姿态模式、ArkWeb subframe 错误页与隐私模式 cookies、Audio Kit 录音降噪模式、Device Security Kit 图片内容证真、Performance Analysis Kit `NativeModuleErrorInfo`、打包工具扫描重复 so 文件），逐条比对无新增
  - 26.0.1 页更新时间仍为 2026-11-30 18:30，Release 阶段仍为 ArkUI 无障碍树绑定/解绑 C API 与 Contact Kit `SignificantDate` 两项
- **Kit 列表对比**：官方文档首页六大领域 Kit（应用框架 15、系统 35、媒体 10、图形 6、应用服务 28、AI 10）共 104 个，与现有 references/ 文件一一对应，无新增 Kit、无 Kit 描述变更；Enterprise Foundation Kit、Mechanic Kit 仍未在首页 Kit 列表展示，沿用「以指南页 / SDK 页面为准」的收录方式；Data Protection Kit 与 Data Loss Prevention Kit 仍为同一服务的不同分类名称
- **版本声明一致性检查**：根 SKILL.md 版本行与更新时间行、8 个子技能 SKILL.md 版本声明均为「HarmonyOS 26.0.0 / API 26（Release）为最新基线；HarmonyOS 6.1.1 / API 24（Release）为存量兼容」；references 中以 `> **适用版本**：` 开头的头部行除各 Kit 真实最低版本声明（`HarmonyOS 5.1.0(18)+`、`HarmonyOS 6.0.2(22)+`、`HarmonyOS 6.0+` 等，按规则原样保留）外均为 26.0.0 / API 26 口径
  - 本次修正 `agc/references/analytics.md` 头部仅写「HarmonyOS 5 及以上」、未标注当前基线的偏差，补齐为「当前最新 HarmonyOS 26.0.0 = API 26（Release），兼容 6.1.1 = API 24（Release）」，最低版本事实原样保留
  - 设计规范类 references（`atomic-service-design`、`design-changes`、`hmi-system-features`、`ux-best-practices`）头部为「HarmonyOS 设计指南」，不含具体 API 版本声明，与设计文档属性一致，无需改动
  - 未发现「生产环境推荐 API 24」「API 26（Beta2）」「HarmonyOS 6.1 / API 23（稳定）」等旧表述
- **文档更新**：根 SKILL.md（更新时间 / 官方版本使用建议日期 / 本更新记录）、`agc/references/analytics.md`（适用版本头部基线）、README.md（版本信息表 / 版本变更追踪）
- **README.md 核对**：版本信息表与根 SKILL.md 版本历史最新三行一致；文档统计 138 篇（dev 35、system 52、media 11、ai-meta 6、design 14、agc 8、samples 8、templates 4）与实际文件数一致，徽章无需调整

---

## HarmonyOS 26.0.1 新增特性（API 26.0.1，Beta1 2026-11-10 / Release 2026-11-30）

### 版本说明

26.0.1 是 26.0.0 的增量版本，已于 2026-11-30 正式 Release（配套 DevEco Studio 26.0.1 Release 26.0.1.450、HarmonyOS SDK 26.0.1 Release 基于 OpenHarmony SDK Ohos_sdk_public 26.0.1.130），官方使用建议为「按需使用 / 按需升级」——如需体验尝鲜特性可使用该版本创建工程。历史 Beta1（2026-11-10）配套 DevEco Studio 26.0.1 Beta1（26.0.1.290）、HarmonyOS SDK 26.0.1 Beta1（基于 OpenHarmony SDK 26.0.1.120），Beta 版 DevEco Studio 开发的应用不能上架应用市场。开发态 modelVersion 26.0.1，compileSdkVersion 26.0.1，compatibleSdkVersion 最低 4.0.0(10)，targetSdkVersion 4.0.0(10)~26.0.1；Release 工具链 Hvigor 6.26.22、ohpm 26.0.1.220、HarmonyOS Emulator 26.0.1.200、codelinter 6.0.240、hstack 6.1.0、Node.js 24.14.1（Beta1 为 Hvigor 6.26.20、Emulator 26.0.1.100）。

### Release 阶段新增特性（Beta1 后，2026-11-30）

- **ArkUI**：新增 C API，支持将外部的 ArkUI 子树绑定到第三方框架无障碍树中指定的占位节点上（`OH_ArkUI_AccessibilityBindExportTree`），同时提供解绑接口（`OH_ArkUI_AccessibilityUnbindExportTree`），便于三方 UI 框架接入系统无障碍能力
- **Contact Kit**：新增联系人重要日期的类定义 `SignificantDate`，用于描述联系人的重要日期信息

### 应用框架

- **Ability Kit**：新增应用自身子进程信息查询（`childProcessManager.getChildProcessInfos`、`ApplicationContext.getUIAbilityChildProcessInfos` 及对应 C API，返回子进程 PID、父进程 PID 和进程名；覆盖不带页面的子进程与 UIAbility 子进程）；新增子进程信息读取与释放 C API；应用快启管理新增 `hyperSnapManager.getLastError`，获取指定场景下当前应用最后一次快启错误信息
- **ArkTS**：新增 `JSON.parseSendable`，解析 JSON 字符串时生成可跨线程共享的 Sendable 对象（适用于包含大量数字键的 JSON）；容器集 Map 新增 `containsValue`、`put`、`putAll`、`remove`
- **ArkUI**：
  - LazyForEach 新增 onDataReloaded 的同名接口，支持配置更新过程中是否复用旧子组件
  - 窗口管理新增窗口焦点状态 `WindowFocusState`、调整主窗 Z 序的位置参数 `WindowPositionParams`
  - Navigation 新增 `preloadPath` 预加载 NavDestination；NavigationConfiguration 新增 `clearContentStackOnPrimaryNavigation`（左起右清栈）
  - SubHeader / SubHeaderV2 支持设置尾部图标
  - 动画 C API 新增属性动画、关键帧动画、路径动画、动画组的句柄定义
  - TabContent 新增 `tabBarVisibility`；Text C API 新增 LineSpacingOptions（`onlyBetweenLines`）
- **ArkGraphics 2D**：文字绘制 C API 新增多个支持字体回退的文本对象创建接口
- **Background Tasks Kit**：新增更新包含数据传输类型的长时任务通知（`backgroundTaskManager.updateDataTransferProgress`）
- **Basic Services Kit**：设备管理 C API 新增 USB 管理（管理 USB 设备驱动）；新增板级硬件信息查询（CPU/主板/BIOS）；账号管理新增系统账号授权管理
- **Core File Kit**：新增卷（Volume）管理模块（外置存储磁盘设备与卷设备信息查询）；云盘管理新增带占位符同步根的注册与查询 C API
- **File Manager Service Kit**：新增自定义文件角标与右键菜单项；新增 C 接口将云盘同步根文件夹添加到文件管理应用侧边栏、设置同步文件夹图标
- **Localization Kit**：新增字体管理模块（第三方字体的安装、卸载、查询与字体服务状态监听）
- **PDF Kit**：新增自由绘制曲线与橡皮擦擦除；新增同时添加多个不同颜色的临时高亮矩形
- **UI Design Kit**：HdsColorPicker 新增显示状态控制及状态变化回调
- **Performance Analysis Kit**：hidebug C API 增强（hiprofiler 混合类型采集、2D 采集异步嵌套层数与栈深配置、DMABUF 资源类型、分配释放栈消减去重）；新增 external_log 日志管理者注册接口

### 系统

- **MDM Kit**：新增打印机 IP 白名单策略（设备/用户视角）、精确定时器管理、锁屏弱密码库、应用待机资源豁免、卡片发布到桌面
- **Device Security Kit**：新增自定义 DLP 文件访问与光盘刻录拦截通知类审计事件；新增侧载安全管控（查询是否允许加载外部二进制文件、拉起外部二进制源开关设置弹窗）
- **Device Certificate Kit**：新增 UkeyAuthExtensionAbility 及其上下文 UkeyAuthExtensionContext，用于自定义 UKey 认证 UI
- **Enterprise Data Guard Kit**：新增删除策略、进程 UID 可信任列表管理、加密 U 盘管理、数据盘企业恢复密钥、企业账号验证用户身份
- **Enterprise Foundation Kit【全新 Kit】**：企业办公服务，提供企业场景下的用户数据与应用沙箱数据备份/还原，支撑教学、办公等场景的批量部署（仅 PC/2in1，需 `ohos.permission.ENTERPRISE_MANAGE_BACKUP`）
- **Data Protection Kit**：新增隐私计算能力（隐私目标生成、隐私搜索、搜索结果检索）
- **User Authentication Kit**：新增用户识别能力，可查询最新识别结果或订阅结果变化，判断当前使用者是否与已登录系统用户匹配
- **Input Kit**：新增鼠标光标与光标类型外设管理；KeyCode 新增云台设备按键定义
- **Health Service Kit**：Lite Wearable 新增笼式网球/滑雪/户外跑步/户外骑行/自由训练/普拉提运动类型；新增运动数据交互 C API；Wearable 新增运动类型与训练负荷等数据开放
- **Wear Engine Kit**：新增穿戴表盘能力（表盘配置下发与预览）
- **Weather Service Kit**：新增朝霞晚霞天气数据
- **FAST Kit**：新增支持 Car 设备

### 媒体与图形

- **Image Kit**：ImageReceiver 新增 `setMemoryName`，为接收的图像缓冲区设置内存标识符
- **Media Kit**：屏幕录制 C API 新增支持创建虚拟扩展屏幕并录制其内容
- **Spatial Recon Kit**：新增端云重建鉴权签名（为待重建 mp4 派生云侧验签凭证）、3DGS 大场景分档渲染（`TiledGSRenderPreference`）、3DGS 漫游碰撞检测（`CameraCollisionDetector`）
- **XEngine Kit**：新增支持 Car 设备
- **Map Kit**：新增支持设置 3D 地球球体中线距离屏幕的比例值

### AI 与应用服务

- **Intents Kit**：新增应用注册热词并处理执行回调，智慧语音助手可响应更多操控应用界面可见 UI 元素的语音指令（可视可说）
- **Core Speech Kit**：新增文本转语音暂停/继续播报接口
- **CANN Kit**：新增支持 Car 设备
- **Call Service Kit**：新增外设 VoIP 通话控制（远端设备控制本机 VoIP 接听/挂断）；支持隐私查询企业服务信息，企业服务信息新增外卖服务类型数据
- **IAP Kit**：新增支付优惠查询（`iap.queryPaymentPromotions`），用户购买前可预览实际优惠
- **AppGallery Kit**：应用市场推荐、产品特性按需分发、生态查询服务、应用市场更新、应用归因、隐私管理、图标管理能力新增支持 Car 设备
- **Game Service Kit**：实况窗后台保活支持本地调试；新增游戏触控区域设置；基础游戏服务支持 Car 设备
- **Graphics Accelerate Kit**：游戏资源加速新增资源包后台下载开关的查询与设置

### 工具链（DevEco Studio 26.0.1）

**26.0.1 Release（26.0.1.450，2026-11-30）新增**：

- 工程模板新增用于 Lite Wearable 设备的 [Lite] Native C++ 模板
- 查看 App Killed（应用终止）日志支持按类型批量过滤与按时间范围过滤
- 2in1 Foldable 品类新增 MateBook Fold S 模拟器
- 工程级与模块级 `build-profile.json5` 的 `abiFilters` 支持配置为 armv8m 或 riscv32（仅 LiteWearable 设备）；`filter` 下新增 `include` 字段，用于指定需要打包的 Native 产物（支持隐藏目录下的文件，不支持隐藏文件）
- Native Leaks 泳道会话数据支持导入导出；ArkTS Snapshot 泳道 Comparison 区域支持聚类展示构造器或对象

**26.0.1 Beta1（26.0.1.290，2026-11-10）新增**：

- 支持开发 API 26.0.1 工程；支持批量导入和批量移除 CMake 工程构建生成的 so 库
- 签名信息默认存放至工程 `.sign/sign-config.json5`（与 build-profile.json5 同名方案时优先）
- 三折叠品类新增 Mate XT2 模拟器；Phone 模拟器支持 HiCar 投屏；模拟器支持共享内存输出画面帧；Lite Wearable 应用可推包到双模式 Wearable 设备
- Code Linter 新增检查规则；string 资源可视化编辑支持多选、复制粘贴与批量删除
- ArkTS Snapshot 与 Allocation 内存分析增强；Command Line 集成 codescanner（资源泄漏检查）、api-compat（API 行为变更查询）、appanalyzer（应用体检）；ohpm publish 支持 `--readme`

---

## HarmonyOS 26.0.0 新增特性（API 26，Beta2 2026-07-28 / Release 2026-08-29）

### 版本说明

26.0.0 Beta2 在 Beta1 基础上进一步增强，新增多个基于状态管理（V2）实现的组件；Ability Kit 新增基于 ModularObjectExtensionAbility 的模块化对象，支持应用将自身功能以模块化对象的形式开放给其他应用调用；Basic Services Kit 新增串口通信能力；Remote Communication Kit 新增国密 TLCP 协议和多路传输控制协议（MPTCP）支持；4 个新 Kit（AOD Navigation Kit、Confidential Space Kit、Linx Kit、Service Support Kit）正式加入。26.0.0 于 2026-08-29 正式 Release，上述特性全部包含在 Release 版本中。

### Release 阶段新增特性（Beta2 后，2026-08-29）

Release 阶段在 Beta2 基础上新增以下能力（官方 OS 新增和增强特性页更新时间 2026-09-15 17:32，内容与 2026-09-09 版一致）：

- **Ability Kit**：新增 `appMemoryOptimizer` 模块的接口，提供应用内存优化的能力，包括释放指定文件的文件页缓存、释放指定模块的文件页缓存等
- **ArkGraphics 2D**：新增 C API，支持为 OHNativeWindow 设置 3D 元数据属性值，同时提供获取属性值的接口
- **ArkTS**：新增支持容器类对象跨线程时通过拷贝（序列化）形式进行传递
- **ArkUI**：
  - 在动画接口定义中新增 C API，支持创建无转场效果的动效
  - 系统材质效果新增材质等级枚举，表示设备的算力等级；同时提供获取全局材质等级、判断当前设备是否支持沉浸式系统材质 ImmersiveMaterial 的接口
  - 窗口管理新增 C API，用于获取指定窗口注册的多模按键/鼠标/触摸事件的过滤函数
  - 窗口管理新增 C API，支持设置在拉起画中画的应用的主窗退至后台时是否自动启动画中画
  - 窗口管理新增支持查询当前窗口是否处于指定的窗口姿态模式，当前支持识别窗口是否处于桌面模式；同时提供姿态改变的事件监听
- **ArkWeb**：
  - 启用 mainframe 错误页功能的接口 `setErrorPageEnabled` 新增同名接口，用于同时启动 subframe 错误页功能，同时提供 subframe 错误页启用状态的查询能力
  - 获取指定 URL 对应 cookies 的接口 `fetchCookieSync` 和 `fetchCookie` 均新增同名接口，支持获取隐私模式下的 cookies，也支持获取第一方 partitioned cookies
  - 新增 C API，支持同步和异步方式获取指定 URL 的 cookies
- **Audio Kit**：新增 API 支持设置和获取当前录音流的降噪模式（ArkTS API 与 C API）
- **Device Security Kit**：新增图片内容证真能力，包括图片内容证真签名检测 API（检测图片中是否存在内容证真签名）、图片内容证真验证 API（验证图片中内容证真签名）、图片内容证真签名信息提取 API（从验签数据中提取签名信息）
- **Performance Analysis Kit**：JS Crash 检测新增支持 NativeModuleErrorInfo，可记录最早的 20 条 so 加载失败信息
- **工具（打包工具）**：打包工具新增支持扫描重复 so 文件，帮助开发者识别包内重复 so 文件，根据实际需求减小包大小（2026-09-09 官方页面更新补充收录）

### 应用框架

- **Ability Kit**：
  - 新增基于 `ModularObjectExtensionAbility` 的模块化对象，支持应用将自身功能以模块化对象的形式开放给其他应用调用（含 C API、Taihe IPC 通信、分发器 C API）
  - 新增 NativeAbility 数据信息 C API（获取 Ability 实例 ID、名称、napi_env 等）
  - 新增 ExtensionAbility 连接选项 C API（连接成功/断开/失败回调）
  - 新增自动填充请求信息定义能力
  - 包管理新增 `pluginBundleManager` 模块，提供应用对自分发插件的管理能力（安装、卸载本地插件）
- **Account Kit**：新增华为账号亲密圈服务，实现用户添加和选择亲友的能力
- **Agent Framework Kit**：新增通过 `AgentAbilityExtension` 实现智能体间 A2A 协议通信
- **ArkData**：数据共享能力新增支持发布多个值类型的配置用于多应用共享
- **ArkGraphics 2D**：字体绘制能力新增支持获取文字的轮廓路径，支持字体回退能力
- **ArkUI**：
  - 新增多个基于状态管理（V2）实现的组件：`ChipV2`、`ChipGroupV2`、`CounterV2`、`PopupV2`、`SwipeRefresherV2`、`TreeViewV2`
  - 新增智慧手势能力（使能、监听、选中态控制、动态决策），交互属性新增对智慧手势的响应
  - 滚动与滑动组件新增懒加载布局组件：`LazyVWaterFlowLayout`、`LazyColumnLayout`、`LazyDynamicLayout`
  - 响应式环境变量组件新增 `WithEnv` 容器和 `@CustomEnv` 自定义环境变量
  - 新增 `DatePickerComponent` 组件（选择日期和时间）、`SelectionContainer` 组件（跨节点文本选中、复制及菜单扩展）
  - 新增支持设置调测标签，帮助开发者分辨同类节点
  - `ChipGroup`、`SelectionMenu`、`Navigation`、`DatePickerDialog` 新增 `systemMaterial` 系统材质配置
  - C API 新增沉浸式材质类型和 API 声明
  - 组件动态属性新增悬浮状态样式；`UIContext` 的 `OverlayManager` 新增按层级配置浮层能力
  - 文本类组件新增尾部缩进属性（`tailIndents`）
  - 自定义组件生命周期新增 `@ComponentActive` 和 `@ComponentInactive` 装饰器
  - 窗口管理新增支持设置主窗或子窗支持的窗口模式；闪控球新增销毁事件监听
- **ArkTS**：`setMultithreadingDetectionEnabled` 接口新增多线程检测可配置参数（故障类型、采样频率、上报时间间隔）
- **Core File Kit**：新增支持压缩解压缩模块，为应用提供数据压缩和解压缩的能力，可用于文件打包分发、减少存储占用、加速网络传输等场景
- **UI Design Kit**：
  - 新增颜色选择与收藏管理功能，支持网格、光谱和滑块三种颜色选择模式，支持用户将常用颜色添加到收藏列表
  - HdsSnackBar 组件新增左侧图标、中间文本的标题和内容、右侧操作区关闭按钮图标的样式修改
  - HdsListItem 组件新增多态样式的设置功能
  - HdsListItemCard 组件单选框支持样式选择

### 系统

- **AOD Navigation Kit【全新 Kit】**：熄屏导航服务，提供应用接入熄屏导航的能力，支持轨迹、里程等关键导航信息在熄屏界面无需解锁查看
- **Basic Services Kit**：串口通信能力新增支持对串口通信的管理（获取设备列表、打开/关闭串口、读写数据、硬件流控信号管理）
- **Confidential Space Kit【全新 Kit】**：机密空间服务，在机密空间内部运行数据应用、处理隐私数据，防止隐私信息外泄
- **Device Security Kit**：
  - 新增设备开关机、音频接口插拔、视频接口插拔、账户管理等通知类审计事件
  - 新增应用进程执行、文件读结束的阻断类审计事件
  - 新增支持审计阻断类事件设置默认超时阻断策略
  - 新增支持全量查询阻断类/通知类客户端信息
- **Desktop Extension Kit**：
  - 新增查询接入快捷栏能力、设置快捷栏应用图标和进度条能力
  - 新增检查设备状态是否支持状态栏图标接入能力，以及图标悬浮状态回调能力
- **Enterprise Data Guard Kit**：新增进程管控时长管理（查询/设置进程管控策略、查询/添加/删除进程管控信息）
- **Enterprise Space Kit**：新增切换工作空间能力、跨空间消息提醒配置能力
- **Enterprise Threat Protection Kit**：病毒检测与处置服务新增威胁进程终止接口
- **FAST Kit**：
  - 新增高性能排序能力（通用数据类型排序）
  - 新增多项式零点求解器能力（一元多项式实数根计算）
  - 新增复数向量基础运算、信号处理与线性代数、向量归约与统计能力
  - 新增高性能哈希表数据结构能力
  - 新增系统优化能力（应用向系统提供性能场景信息，系统优化应用性能）
- **Graphics Accelerate Kit**：新增游戏伴随服务（伴随悬浮控件、游戏状态感知、音频采集与传输、游戏画面采集）
- **Linx Kit【全新 Kit】**：灵犀加速库，基于芯片底层架构实现软硬协同优化，提供 CPU 的性能加速能力
- **MDM Kit**：
  - 企业设备账号管理新增创建/移除/切换普通系统账号接口
  - 企业设备应用管理新增支持查询指定应用的窗口状态信息列表
- **NearLink Kit**：新增订阅配对/连接状态变化原因详情、扫描过滤条件（信号强度门限值过滤）
- **Network Kit**：WebSocket 连接可选参数新增 `supportOriginPort`，控制 Origin 字段是否携带自定义端口号
- **Online Authentication Kit**：
  - 新增用户认证失败切换其他认证方式的认证方式指示
  - 新增可选择的认证类型列表
  - 新增 `credentialDisclosurePropertyList` 参数，支持查看凭证披露属性列表
- **Performance Analysis Kit**：HiDebug 新增支持注册内存导出监听器，用于导出应用内存快照
- **Pen Kit**：新增手写笔跟手性加速接口，支持笔记类应用提升手写笔书写时延
- **Remote Communication Kit**：
  - 新增支持设置抛出异常时是否在异常信息中显示明文内容
  - 新增支持证书压缩和解压缩
  - 新增支持国密 TLCP 协议
  - 新增支持多路传输控制协议（MPTCP）
- **Service Collaboration Kit**：新增碰一碰场景 API（设备间通过顶端碰触发连接、传递信息、断开连接）
- **Service Support Kit【全新 Kit】**：服务与支持，为企业应用提供设备硬件检测能力（屏幕/电池/主板），用于门店二手回收场景

### 媒体

- **Audio Kit**：新增音频设备增强管理器功能；新增基于 C/C++ 的音频格式转换能力
- **AVSession Kit**：
  - 新增支持自定义播控中心的控制按钮显示布局
  - 新增支持设置/获取应用支持的播放倍速列表、循环模式列表、控制类型列表，及变化监听事件
- **Camera Kit**：C API 新增元数据对象扩展概念的声明
- **Media Kit**：
  - 新增 C API，支持对音频 PCM 数据处理后再播出
  - 新增 ArkTS API，支持广告插播能力（广告资源播放及事件监听）
  - 新增 ArkTS API，实现应用离线缓存下载在线资源
  - 新增 ArkTS API 和 C API，支持录屏过程中暂停录制与恢复录制
  - 新增 C API，支持对指定应用的所有窗口进行屏幕录制
- **Ringtone Kit**：新增查询不同铃声类型和文件类型对应的文件大小上限

### 图形

- **Spatial Recon Kit**：新增分块 3DGS（Tiled 3D Gaussian Splatting）渲染对象；新增高级回调函数类型（传入额外数据区分重建任务）
- **XEngine Kit**：空域 AI 超分特性 OpenGL ES 移除对 `OH_NativeBuffer` 的依赖，提升集成灵活性

### 应用服务

- **AppGallery Kit**：新增支持暂停下载任务；新增支持 Car 设备（应用归因、隐私管理、图标管理、应用市场推荐等）
- **Map Kit**：
  - 新增支持折线添加文字
  - 新增支持 3D 地球背景替换
  - 新增信号路线功能（预测弱信号/无信号路段，提醒下载离线地图）
  - 屏幕坐标和经纬度转换场景新增设置相对于地面的高度
  - 新增支持根据经纬度查询离线地图中未下载的区域
- **PDF Kit**：
  - 新增支持自定义渲染风格功能
  - 新增支持二进制数据读取 PDF 能力
  - 新增支持根据视图坐标点获取 PDF 页面索引
  - 新增支持视图坐标与 PDF 页面坐标的双向点转换和矩形转换

### DevEco Studio 工具链升级

26.0.0 配套 DevEco Studio 26.0.0 Release（26.0.0.821；Patch 26.0.0.851，2026-09-23；Patch 26.0.0.865，2026-10-31，均为无新增特性仅修复工具链；鸿蒙电脑版 Beta1 26.0.0.201 公测首发，2026-10-08；鸿蒙电脑版 Beta2 26.0.0.220，2026-11-06，工程模板新增 Car/Wearable/TV 设备类型、本地真机支持无线连接调试，配套 Hvigor 7.26.11；Windows/macOS Beta2 为 26.0.0.621），在 Beta1 基础上进一步增强开发体验。

---

## HarmonyOS 26.0.0 Beta1 新增特性（API 26，2026-06-12）

### 版本说明

26.0.0 Beta1 在 6.1.1(24) 的基础上进一步增强，本次发布对版本号格式进行了调整。ArkWeb 的 Chromium 内核从 132 升级为 144 版本。

### UI 与设计

- **系统材质效果增强**：所有支持通用属性的组件均支持 `systemMaterial` 属性，实现更好的沉浸光感效果
- **Chip 组件材质配置**：支持 `backgroundSystemMaterial` 和 `activatedBackgroundSystemMaterial` 配置
- **弹窗类组件材质效果**：Tips、Toast、对话框、操作菜单、自定义弹窗、半模态、Popup 均支持系统材质效果

### ArkUI 增强

- **组件级沉浸光感**：提供高品质视觉与动效体系
- **自定义组件全局复用**：支持配置复用池，提供全局复用能力
- **ContainerReader 容器断点组件**：基于容器尺寸而非窗口尺寸实现自适应布局
- **LazyVWaterFlowLayout 瀑布流**：懒加载垂直瀑布流布局容器，按需加载子组件
- **闪控窗**：窗口管理新增闪控窗能力，悬浮在桌面/应用界面上的小型窗口

### ArkWeb 增强

- **Chromium 内核升级**：从 132 升级为 144 版本
- **安全特性配置**：新增安全配置属性类

### Kit 能力新增

- **Accessory Kit【全新】**：配件接入服务，提供关联唤醒、系统服务联动、按需调度与安全授信管理
- **Ability Kit**：新增 AgentCard 支持、ArkTS 脚本应用 Skill 开发能力、ModularObjectExtensionAbility C API
- **Accessibility Kit**：新增关怀模式接入，提升长辈关怀功能及体验
- **Account Kit**：LoginWithHuaweiIDButton 支持文本多语言显示、自定义动效加载
- **Core File Kit**：支持沙箱目录共享为系统级可见、文件 mmap 能力、UNCACHE 参数、递归文件列表
- **Device Security Kit**：星盾机密风控引擎、统一风控凭证、超级隐私策略化管控、文件事件订阅与正则过滤
- **Graphics Accelerate Kit**：游戏预启动特性，提升启动体验；资源包下载能力查询
- **Notification Kit**：锁屏通知设置、半模态方式拉起通知设置界面
- **Online Authentication Kit**：新增 DID（去中心化身份）能力
- **FAST Kit**：实数快速傅里叶变换、智能序列预测
- **Core Vision Kit**：图像超分能力、文本语意搜索图片
- **Background Tasks Kit**：倒计时实例新增重复周期和重复次数参数
- **Data Augmentation Kit**：知识加工新增邮件智能分析模块（分类、摘要、待办抽取）
- **Driver Development Kit**：查询外接 USB Hub 并开发用户态驱动
- **Enterprise Data Guard Kit**：文件分级管控 getPolicy、isKia 接口
- **Enterprise Space Kit**：查询双空间状态、判断工作空间是否为企业空间
- **Input Kit**：输入事件注入模块，提供键盘和鼠标输入事件模拟能力
- **Nearlink Kit**：startScan 接口扫描周边星闪设备
- **Network Boost Kit**：setDataFlowDesc 接口，按五元组设置流描述
- **Performance Analysis Kit**：应用灰度采集、HiAppEvent 冻屏告警事件
- **Remote Communication Kit**：HTTP 版本选择、流式上传、有序表单、QUIC 客户端
- **Scan Kit**：查询设备是否支持默认/自定义界面扫码
- **Share Kit**：碰一碰分享获取轻碰位置信息（PC/2in1/Tablet）
- **AVCodec Kit**：H265 硬件编码器 CBRHQ、Audio Vivid 编码及 C API
- **Image Kit**：GIF/JFIF/TIFF/PNG/AVIS 图像元数据类、XMP 元数据
- **AR Engine**：闪光灯控制、预览流图片数据、3D 高斯模型加载、外部相机传感器
- **Spatial Recon Kit**：3DGS 高斯球编辑、空间照片能力
- **Game Service Kit**：近场快传免集成实现安装包传输
- **Live View Kit**：实况窗卡片辅助区模板，支持百分比进度环
- **PDF Kit**：多张页面指定区域转化为一张图片
- **Preview Kit**：文件加速 C API（扫描、预加载策略、可用性查询）
- **Push Kit**：推送实况窗消息支持 Wearable 设备
- **Scenario Fusion Kit**：场景化分享 Button 支持图片、视频、文本
- **UI Design Kit**：标题顶部/底部自定义区域更新节点配置
- **NDK**：JSVM 支持从外部内存创建 ArrayBuffer 对象

### DevEco Studio 工具链升级

- 支持开发 API 26.0.0 工程
- 按需加载模块，提升代码索引效率
- 新增 Code Scanner 工具，检查资源泄漏
- 支持同时预览 8 个档位断点的 UI 效果
- 新增 Car 设备模拟器
- 支持设备投屏到 DevEco Studio
- 支持解析应用崩溃 dump 文件

---

## HarmonyOS 6.1.1 Release 新增特性（API 24，Release 2026-05-26）

### API 24 Release 新增特性（Beta1 后新增）

#### Ability Kit
- **AbilityStage 生命周期增强**：新增 `onAboutToCreateAbility` 回调（首个 Ability 创建前）和 `onLaunchFromHypersnap` 回调（进程从应用快照启动时）

#### ArkTS
- **Local Handle 检测**：`enableLocalHandleDetection` 接口保证 EventHandler 和 libuv 任务在 scope 范围内执行，避免跨语言内存泄漏
- **XML 解析增强**：新增 `XmlSAXHandler`，支持 SAX 方式解析 XML

#### ArkWeb
- **下载任务回调增强**：新增 `getOriginalUrl` 和 `getReferrerUrl` 接口

#### Call Service Kit
- **企业服务信息查询**：企业员工来电/去电时，可通过手机号查询企业服务信息（目前支持快递类型）

#### Camera Kit
- **闪光灯状态订阅**：支持订阅/取消订阅闪光灯状态变化事件
- **OIS 光学防抖**：支持查询和设置 OIS 模式、轴向偏移量
- **手动曝光/对焦/ISO/光圈**：完整的手动拍摄专业能力
- **逻辑摄像头管理**：支持通过 `isLogicalCamera` 查询逻辑摄像头，通过 `constituentCameraDevices` 获取物理摄像头列表

#### CANN Kit
- **PC 大语言模型推理**：针对 PC 设备开放大语言模型推理 API，支持计算链路加速封装

#### MDM Kit
- **隐藏设置项管理**：支持对当前用户下被隐藏的设置项列表进行添加、删除、查询操作

### API 24 Beta1 新增特性（已包含在 Release 中）

#### UI 与设计
- **平行视界状态获取**：应用可获取平行视界当前分栏状态
- **自定义组件跨 Ability 迁移**：支持组件状态跨应用迁移
- **动态布局容器**：新增动态布局容器能力

#### ArkUI 增强
- 新增多个组件的 C API 支持
- List/Grid 组件长按聚拢动效增强

#### ArkTS 增强
- **虚拟机维测能力增强**：提供更详细的运行时诊断信息
- **taskpool 任务超时设置**：支持为任务池设置超时时间

#### ArkWeb 增强
- **下载任务回调增强**：更精细的下载进度控制
- **URL 白名单和安全控制接口**：增强网络安全能力

#### Kit 能力新增
- **Camera Kit**：新增延迟预览输出和影随人动能力
- **Audio Kit**：新增 MIDI C API 支持外接设备
- **FAST Kit**：新增并发哈希表、向量运算和滤波器功能
- **Performance Analysis Kit**：增强资源采集和崩溃日志分析能力
- **Content Embed Kit**：**全新 Kit** — 内容嵌入服务

#### DevEco Studio 工具链升级
- 支持开发 API 24 工程
- **Hot Reload 增强**：支持修改 C++ 代码和资源文件
- **AppFreeze 日志解析增强**：支持 Binder 通信信息、主线程任务队列和采样栈数据
- **ComMemory 模板**：分析 UI 界面各组件内存分配，定位内存泄漏问题

---

## HarmonyOS 6.1 新增特性（API 23，Release 2026-04-20）

### UI 与设计
- **悬浮标签页 + 迷你栏**：HdsTabs 组件支持 `barFloatingStyle`，可配合 `miniBar` 实现可折叠快捷栏
- **沉浸光感视效**：HDS 组件支持 `systemMaterialEffect`，系统自动适配性能与显示效果
- **平行视界**：支持 `easy_go.json` 配置，应用在大屏/折叠屏首次冷启动自动分栏

### ArkUI 增强
- List/Grid 组件支持**长按聚拢动效**
- 自定义组件新增 **Attach/Detach** 生命周期阶段
- Navigation **分栏样式可定制**

### ArkTS 增强
- **模块持久化** + **模块懒加载**：优化冷启动性能
- **Local Handle/Global Handle**：跨语言内存泄漏检测（ArkTS ↔ C++）
- ArkTS 快照增强

### Kit 能力新增
- **Ability Kit**：新增启动时间戳能力，精准性能调优
- **Form Kit**：待机屏保卡片 + 透明卡片
- **ArkWeb**：画中画/字体预下载/同层渲染/首屏渲染时间统计
- **Media Kit**：20+ 媒体格式 + 边播边缓存 + 窗口级录屏 + 双屏录制
- **AR Engine**：3D 空间重建会话管理 + 营销组件 + 多 Kit 扩展 PC/2in1/TV
- **Scan Kit 直达服务**：扫码直接拉起应用特定页面
- **Service Collaboration Kit**：跨设备互通能力增强
- **Device Security Kit**：新增防窥保护（DLP Anti-Peep）

### FaceAR / BodyAR
- **FaceAR**：人脸跟踪 + 几何数据 + 微表情捕捉（虚拟主播/动态特效）
- **BodyAR**：人体骨骼关键点识别（健身/舞蹈/虚拟穿搭）

### DevEco Studio 工具链升级
- 预置模拟器（一键启动）
- AI 智能辅助编程增强（自定义 Agent / 提示词库）
- AppAnalyzer 上架合规体检
- 热重载支持 import * / 动态 import / lazy import
- Code Linter 命令行代码检查
- ArkUI Inspector 交互事件查看
- Pura X Max 机型模拟器 + 三折叠模拟器 + WearableKid 模拟器

---

## 快速查询

| 需要做什么 | 去哪个 skill |
|-----------|-------------|
| Stage/UIAbility/ArkUI 基础开发 | `dev/` |
| 蓝牙/Wi-Fi/NFC/定位/星闪开发 | `system/` |
| 相机/音视频/相册/3D图形开发 | `media/` |
| 意图分发/语音合成/AI模型 | `ai-meta/` |
| 服务卡片/免安装应用 | `ai-meta/` |
| UI 设计/配色/字体/动效/人机交互 | `design/SKILL.md` |
| 参考官方示例代码 | `samples/SKILL.md` |
| 新建工程选模板/找设计资源 | `templates/SKILL.md` |
| 应用发布/AppGallery 上架 | `dev/` |
| 权限申请/用户授权 | `dev/references/permissions.md` |
| 应用上架/审核/灰度发布 | `agc/SKILL.md` |
| AGC 云函数/云数据库/云存储/云托管 | `agc/references/cloud-development.md` |
| App Linking/应用内消息/素材管理 | `agc/references/growth.md` |
| 云测试/云调试/接入检测 | `agc/references/quality.md` |
| 输入法/IPC/国际化/NDK | `dev/` |
| 数据增强/RAG/端侧问答 | `dev/references/data-augmentation-kit.md` |
| 车机/星闪/穿戴/驱动开发 | `system/` |
| 安全存储/DLP/用户认证 | `system/references/security-kits.md` |
| 企业管理/MDM/数据保护 | `system/references/enterprise-kits.md` |
| DRM版权保护/铃声设置 | `media/references/drm-ringtone-kit.md` |
| 3D图形/空间建模/GPU加速 | `media/references/arkgraphics-3d.md` |
| 基础AI/OCR/NLP/推理引擎 | `ai-meta/` |
| 应用质量/稳定性/功耗/安全隐私 | `dev/references/app-quality.md` |
| 行业实践/架构参考 | `dev/references/industry-practices.md` |
| 元服务设计/UX最佳实践 | `design/SKILL.md` |
| 分析服务/行业风向标 | `agc/references/analytics.md` |
| ArkTS语言/状态管理/并发 | `dev/references/arkts.md` |
| 文件基础服务/文件沙箱/压缩解压 | `dev/references/core-file-kit.md` |
| 华为账号/一键登录 | `dev/references/account-kit.md` |
| 文件管理服务/回收站 | `dev/references/file-manager-service-kit.md` |
| 最佳实践/架构设计 | `dev/references/best-practices.md` |
| 应用开发FAQ | `dev/references/app-faq.md` |
| ohpm-repo私仓 | `dev/references/deveco-service.md` |
| 协同服务/跨设备 | `system/references/service-collaboration-kit.md` |
| 应用测试/单元测试/UI测试 | `system/references/test-kit.md` |
| 企业威胁防护/杀毒 | `system/references/enterprise-threat-protection-kit.md` |
| 算法加速/数据结构 | `system/references/fast-kit.md` |
| 运动健康/步数心率 | `system/references/health-service-kit.md` |
| 天气服务/预报预警 | `system/references/weather-service-kit.md` |
| 控件设计规范 | `design/references/controls.md` |
| 多设备设计规范 | `design/references/multi-device-design.md` |
| 设计规范变更 | `design/references/design-changes.md` |
| PDF文件处理/批注/水印 | `dev/references/pdf-kit.md` |
| 扫码/码识别/直达服务 | `system/references/scan-kit.md` |
| 电话/蜂窝通信 | `system/references/telephony-kit.md` |
| 网络加速/远场通信 | `system/references/network-boost-remote-kit.md` |
| 熄屏导航/低功耗导航 | `system/references/aod-navigation-kit.md` |
| 机密空间/隐私数据处理 | `system/references/confidential-space-kit.md` |
| 灵犀加速/CPU性能优化 | `system/references/linx-kit.md` |
| 设备硬件检测/二手回收 | `system/references/service-support-kit.md` |
| 性能分析/事件跟踪/日志 | `dev/references/performance-analysis-kit.md` |
| 云开发/云函数/云数据库 | `agc/references/cloud-development.md` |
| 应用链接/延迟链接 | `agc/references/growth.md` |

---

## API 26 变更追踪（Beta2 2026-07-28 / Release 2026-08-29）

> API 26 详细变更请参见上方「HarmonyOS 26.0.0 新增特性」章节。

### 针对所有应用的变更（Release）

- **默认浏览器权限管控**：应用需申请 `ohos.permission.DEFAULT_WEB_BROWSER` 权限方可展示在默认浏览器备选列表并设置为默认浏览器（面向浏览器类应用，需通过安全/隐私/用户体验三项审核；下一正式版本生效）
- **Agent Framework Kit**：OnDataCallback 接口 method 参数类型由枚举 AgentOperation 变更为 string；RequestContext.getClientSessionId 方法删除（targetSdkVersion ≥ 26.0.0 生效）
- **ArkTS/JSVM**：chromium/v8 内核 132→144；JSVM 支持 WASM 解释器，jitless 默认行为变更；async 函数类型判定修复；convertxml 修复
- **Ability Kit**：部分公共事件行为变更，增加管控

### Kit 变更清单

| 领域 | Kit | 变更 |
|------|-----|------|
| 应用框架 | Ability Kit | ModularObjectExtensionAbility 模块化对象（C API）、NativeAbility 数据信息 C API、ExtensionAbility 连接选项 C API、自动填充请求信息、pluginBundleManager 插件管理；appMemoryOptimizer 应用内存优化（Release） |
| 应用框架 | Account Kit | 华为账号亲密圈服务 |
| 应用框架 | Agent Framework Kit | AgentAbilityExtension 智能体间 A2A 协议通信 |
| 应用框架 | ArkData | 数据共享多值类型配置发布 |
| 应用框架 | ArkGraphics 2D | 字体绘制获取文字轮廓路径、字体回退；OHNativeWindow 3D 元数据属性设置/获取 C API（Release） |
| 应用框架 | ArkUI | V2 状态管理组件（ChipV2/ChipGroupV2/CounterV2/PopupV2/SwipeRefresherV2/TreeViewV2）、智慧手势、懒加载布局组件、WithEnv/@CustomEnv、DatePickerComponent、SelectionContainer、调测标签、系统材质扩展、沉浸式材质 C API、悬浮状态样式、OverlayManager 层级浮层、文本尾部缩进、@ComponentActive/@ComponentInactive、窗口模式设置、闪控球销毁事件；无转场动效 C API、材质等级枚举、窗口事件过滤 C API、画中画自动启动、窗口姿态模式查询与监听（Release） |
| 应用框架 | ArkTS | setMultithreadingDetectionEnabled 多线程检测可配置参数；容器类对象跨线程拷贝传递（Release） |
| 应用框架 | ArkWeb | subframe 错误页启用与状态查询、隐私模式/partitioned cookies 获取、C API 同步/异步获取 cookies（Release） |
| 应用框架 | Core File Kit | 压缩解压缩模块（数据压缩/解压缩） |
| 应用框架 | UI Design Kit | 颜色选择与收藏管理、HdsSnackBar/HdsListItem/HdsListItemCard 组件样式增强 |
| 系统 | AOD Navigation Kit | **全新 Kit** — 熄屏导航服务 |
| 系统 | Basic Services Kit | 串口通信管理（设备列表、读写、流控） |
| 系统 | Confidential Space Kit | **全新 Kit** — 机密空间服务 |
| 系统 | Device Security Kit | 通知类审计事件（开关机/接口插拔/账户管理）、阻断类审计事件、默认超时阻断策略、全量查询客户端信息；图片内容证真签名检测/验证/信息提取 API（Release） |
| 系统 | Desktop Extension Kit | 快捷栏能力（查询接入、设置图标和进度条）、状态栏图标悬浮回调 |
| 系统 | Enterprise Data Guard Kit | 进程管控时长管理 |
| 系统 | Enterprise Space Kit | 切换工作空间、跨空间消息提醒配置 |
| 系统 | Enterprise Threat Protection Kit | 威胁进程终止接口 |
| 系统 | FAST Kit | 高性能排序、多项式零点求解器、复数向量运算、高性能哈希表、系统优化能力 |
| 系统 | Graphics Accelerate Kit | 游戏伴随服务 |
| 系统 | Linx Kit | **全新 Kit** — 灵犀加速库 |
| 系统 | MDM Kit | 账号管理（创建/移除/切换系统账号）、应用窗口状态查询 |
| 系统 | NearLink Kit | 配对/连接状态变化原因详情、扫描过滤条件 |
| 系统 | Network Kit | WebSocket supportOriginPort |
| 系统 | Online Authentication Kit | 认证方式切换指示、认证类型列表、credentialDisclosurePropertyList |
| 系统 | Performance Analysis Kit | HiDebug 内存导出监听器；JS Crash 检测 NativeModuleErrorInfo（记录最早 20 条 so 加载失败信息）（Release） |
| 系统 | Pen Kit | 手写笔跟手性加速接口 |
| 系统 | Remote Communication Kit | 异常明文显示、证书压缩解压、国密 TLCP、MPTCP |
| 系统 | Service Collaboration Kit | 碰一碰场景 API |
| 系统 | Service Support Kit | **全新 Kit** — 服务与支持 |
| 媒体 | Audio Kit | 音频设备增强管理器、C/C++ 音频格式转换；录音流降噪模式设置与获取（Release） |
| 媒体 | AVSession Kit | 播控布局自定义、播放倍速/循环模式/控制类型列表及监听 |
| 媒体 | Camera Kit | C API 元数据对象扩展 |
| 媒体 | Media Kit | PCM 数据处理、广告插播、离线缓存下载、录屏暂停恢复、指定应用窗口录屏 |
| 媒体 | Ringtone Kit | 查询铃声文件大小上限 |
| 图形 | Spatial Recon Kit | 分块 3DGS 渲染对象、高级回调函数 |
| 图形 | XEngine Kit | 空域 AI 超分移除 OH_NativeBuffer 依赖 |
| 应用服务 | AppGallery Kit | 暂停下载任务、Car 设备支持 |
| 应用服务 | Map Kit | 折线添加文字、3D 地球背景替换、信号路线、坐标高度、离线地图未下载区域查询 |
| 应用服务 | PDF Kit | 自定义渲染风格、二进制数据读取、视图坐标与 PDF 页面坐标双向转换 |
| 工具 | 打包工具（DevEco Studio） | 扫描重复 so 文件，识别包内重复 so 文件以减小包大小（Release，2026-09-09 补充收录） |

---

## API 26 Beta1 变更追踪（2026-06-12）

> API 26 Beta1 详细变更请参见上方「HarmonyOS 26.0.0 Beta1 新增特性」章节。

| 领域 | Kit | 变更 |
|------|-----|------|
| 应用框架 | Ability Kit | 新增 AgentCard、ArkTS 脚本应用 Skill 开发、脚本管理 API、ModularObjectExtensionAbility C API |
| 应用框架 | Accessibility Kit | 新增关怀模式接入，提升长辈关怀功能及体验 |
| 应用框架 | Account Kit | LoginWithHuaweiIDButton 支持文本多语言显示、自定义动效加载 |
| 应用框架 | ArkUI | systemMaterial 属性、组件级沉浸光感、全局复用、闪控窗、ContainerReader 容器断点组件、LazyVWaterFlowLayout 瀑布流 |
| 应用框架 | ArkWeb | Chromium 内核 132→144、安全特性配置 |
| 应用框架 | Background Tasks Kit | 倒计时实例新增重复周期（repeatInterval）和重复次数（repeatCount） |
| 应用框架 | Core File Kit | 沙箱目录共享、mmap 能力、UNCACHE 参数、递归文件列表 |
| 应用框架 | Data Augmentation Kit | 知识加工新增邮件智能分析模块（分类、摘要、待办抽取） |
| 应用框架 | NDK | JSVM 支持从外部内存创建 ArrayBuffer 对象 |
| 应用框架 | UI Design Kit | 标题顶部/底部自定义区域更新节点配置 |
| 系统 | Accessory Kit | **全新 Kit** — 配件接入服务 |
| 系统 | Device Security Kit | 星盾机密风控引擎、统一风控凭证、超级隐私管控、文件事件订阅、文件路径正则过滤 |
| 系统 | Driver Development Kit | 查询外接 USB Hub 并开发用户态驱动 |
| 系统 | Enterprise Data Guard Kit | 文件分级管控 getPolicy、isKia 接口 |
| 系统 | Enterprise Space Kit | 查询双空间状态、判断工作空间是否为企业空间 |
| 系统 | Graphics Accelerate Kit | 游戏预启动特性、资源包下载支持、isSupportAssetDownload 查询 |
| 系统 | Input Kit | 输入事件注入模块（键盘和鼠标事件模拟） |
| 系统 | Nearlink Kit | startScan 接口扫描周边星闪设备 |
| 系统 | Network Boost Kit | setDataFlowDesc 接口（五元组流描述） |
| 系统 | Notification Kit | 锁屏通知设置、半模态通知设置界面 |
| 系统 | Online Authentication Kit | DID（去中心化身份）能力 |
| 系统 | Performance Analysis Kit | 应用灰度采集、HiAppEvent 冻屏告警事件 |
| 系统 | Remote Communication Kit | HTTP 版本选择、流式上传、有序表单、QUIC 客户端 |
| 系统 | Scan Kit | 查询设备是否支持默认/自定义界面扫码 |
| 系统 | Share Kit | 碰一碰分享获取轻碰位置信息（PC/2in1/Tablet） |
| 媒体 | AVCodec Kit | H265 硬件编码器 CBRHQ、Audio Vivid 编码及 C API |
| 媒体 | AVSession Kit | 新增不同场景额外键的枚举 |
| 媒体 | Image Kit | GIF/JFIF/TIFF/PNG/AVIS 图像元数据类、XMP 元数据 |
| 图形 | AR Engine | 闪光灯控制、预览流图片数据、3D 高斯模型加载、外部相机传感器 |
| 图形 | ArkGraphics 2D | 坐标点处理类（取反、偏移量设置） |
| 图形 | Spatial Recon Kit | 3DGS 高斯球编辑（选择/变换/上色/删除）、空间照片能力 |
| 应用服务 | Game Service Kit | 近场快传免集成 Game Service Kit 实现安装包传输 |
| 应用服务 | Live View Kit | 实况窗卡片辅助区模板（百分比进度环） |
| 应用服务 | PDF Kit | 多张页面指定区域转化为一张图片 |
| 应用服务 | Preview Kit | 文件加速 C API（扫描、预加载策略、可用性查询、事件上报） |
| 应用服务 | Push Kit | 推送实况窗消息支持 Wearable 设备 |
| 应用服务 | Scenario Fusion Kit | 场景化分享 Button 支持图片、视频、文本 |
| AI | FAST Kit | 实数 FFT、智能序列预测 |
| AI | Core Vision Kit | 图像超分、文本语意搜索图片 |

---

## API 24 Release 变更追踪（2026-05-26）

> API 24 Release 详细变更请参见上方「HarmonyOS 6.1.1 Release 新增特性」章节。

### Release 新增（Beta1 后新增）

| 领域 | Kit | 变更 |
|------|-----|------|
| 应用框架 | Ability Kit | AbilityStage 新增 `onAboutToCreateAbility` 和 `onLaunchFromHypersnap` 回调 |
| 应用框架 | ArkTS | `enableLocalHandleDetection` 接口、XmlSAXHandler |
| 应用框架 | ArkWeb | 下载任务 `getOriginalUrl` 和 `getReferrerUrl` |
| 应用服务 | Call Service Kit | 企业服务信息查询（快递类型） |
| 媒体 | Camera Kit | 闪光灯状态订阅、OIS 光学防抖、手动曝光/对焦/ISO/光圈、逻辑摄像头管理 |
| AI | CANN Kit | PC 设备大语言模型推理 API |
| 系统 | MDM Kit | 隐藏设置项管理 |

### Beta1 变更（已包含在 Release 中）

| 领域 | Kit | 变更 |
|------|-----|------|
| 应用框架 | Ability Kit | AbilityStage 上下文能力增强，支持动态加载资源 |
| 应用框架 | ArkUI | 平行视界状态获取、自定义组件跨 Ability 迁移、动态布局容器 |
| 应用框架 | ArkTS | 虚拟机维测能力增强、taskpool 任务超时设置 |
| 应用框架 | ArkWeb | 下载任务回调增强、URL 白名单和安全控制接口 |
| 开发工具 | DevEco Studio | Hot Reload 增强（支持 C++ 和资源文件）、AppFreeze 日志解析、ComMemory 模板 |
| 媒体 | Camera Kit | 延迟预览输出、影随人动能力 |
| 媒体 | Audio Kit | MIDI C API 支持外接设备 |
| AI | FAST Kit | 并发哈希表、向量运算和滤波器 |
| AI | Content Embed Kit | **全新 Kit** — 内容嵌入服务 |
| 系统 | Performance Analysis Kit | 资源采集和崩溃日志分析增强 |

---

## API 23 稳定版变更追踪（2026-04-20）

| 领域 | Kit | 变更 |
|------|-----|------|
| 应用框架 | Ability Kit | 新增启动时间戳能力 |
| 应用框架 | Form Kit | 待机屏保卡片、透明卡片 |
| 应用框架 | ArkWeb | 画中画、字体预下载、同层渲染、首屏渲染时间统计 |
| 媒体 | Media Kit | 20+ 媒体格式、边播边缓存、窗口级录屏、双屏录制 |
| 图形 | AR Engine | 3D 空间重建、营销组件、多 Kit 扩展 |
| 系统 | Scan Kit | 直达服务 |
| 系统 | Service Collaboration Kit | 跨设备互通增强 |
| 系统 | Device Security Kit | 防窥保护（DLP Anti-Peep） |
| AI | Agent Framework Kit | 智能体组合服务 |

---

## 文档中心链接

- **文档首页**：https://developer.huawei.com/consumer/cn/doc/
- **SDK 下载**：https://developer.huawei.com/consumer/cn/sdk/
- **示例代码**：https://developer.huawei.com/consumer/cn/samples/
- **模板市场**：https://developer.huawei.com/consumer/cn/market/prod-list?origin=template
- **设计频道**：https://developer.huawei.com/consumer/cn/design/
- **AppGallery Connect**：https://developer.huawei.com/consumer/cn/doc/app/agc-help-overview-0000001100246618
- **AGC 应用分发**：https://developer.huawei.com/consumer/cn/doc/app/agc-help-app-0000002235710234
