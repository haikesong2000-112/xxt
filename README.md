# 作业助手（xxt）· 学习通 / 雨课堂

[![Build APK from zip](https://github.com/haikesong2000-112/xxt/actions/workflows/build-from-zip.yml/badge.svg)](https://github.com/haikesong2000-112/xxt/actions/workflows/build-from-zip.yml)

一个面向「学习通 / 超星」与「雨课堂」的课程 / 作业辅助安卓应用：原生 Java + 系统 WebView，内置自动作业扫描、AI 讲解、课件中心、错题本、中英文切换，并集成开源项目 **OCS 网课助手**（刷课）。无广告、无统计 SDK。

**依赖与第三方组件**：Android 端仅引入 `androidx.webkit:webkit:1.11.0`（OCS 脚本 document-start 注入）；前端离线内置 `marked`、`DOMPurify`、`highlight.js`、`KaTeX`（位于 `assets/vendor/`，MIT 等开源许可）以及 OCSJS 用户脚本（MIT，见 `assets/ocs.LICENSE.txt`）。核心扫描 / 提取逻辑仍为原生 Java（`HttpURLConnection`、`javax.crypto`、`org.json`）。

本仓库同时附带另一个独立小项目「日本語マスター」（`jpmaster_apk_project.zip`），与学习通 / 雨课堂无关。

## 直接下载

- 到 [Releases · apk-latest](https://github.com/haikesong2000-112/xxt/releases/tag/apk-latest) 下载最新自动构建的 APK（`xuexitong-debug.apk`）。
- 或到 Actions 最近一次成功运行的 Artifacts 下载 `xuexitong-apk`。
- 应用名「作业助手」，包名 `org.local.xxt`，最低 Android 5.0（**建议 Android 6.0+**：加密保存密码 / API Key / 自动登录需要系统 Keystore AES），体积约 1.4 MB（含内置 Markdown 库、KaTeX 字体与 OCS 脚本）。
- 权限（共 8 项，以 `AndroidManifest.xml` 为准）：`INTERNET`、`ACCESS_NETWORK_STATE`（联网）；`FOREGROUND_SERVICE`、`FOREGROUND_SERVICE_SPECIAL_USE`、`WAKE_LOCK`（OCS 刷课前台服务与保活）；`SYSTEM_ALERT_WINDOW`（圆形悬浮窗）；`POST_NOTIFICATIONS`（前台服务常驻通知，Android 13+）；`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`（引导忽略电池优化）。

> 默认 CI 产物为 debug 签名；不同次构建签名可能不同，更新前请先卸载旧版，或按下文配置固定签名 Secrets。

## 功能

**两个平台可一键切换（学习通 / 雨课堂），AI 设置、历史记录、错题本、主题在两个平台间共享。**

### 学习通（超星）
- 使用学习通官方登录接口在本机完成登录；读取本人课程与作业列表（扫描 / 提取模块只读，不提交作业、不签到；请求间隔 1.2 秒）。
- 作业状态总览：待交 / 已过期 / 待批阅 / 待互评 / 已完成；**统计卡片可直接点击筛选**，支持导出 CSV。

### 雨课堂（含荷塘 / 长江 / 黄河分区）
- **四种区域可选**：雨课堂（www.yuketang.cn）、荷塘雨课堂（pro.yuketang.cn）、长江雨课堂、黄河雨课堂（各区域会话互不通用）。
- 应用内打开雨课堂官方网页登录页（微信扫码 / 手机登录），登录成功后自动读取 `sessionid` 并校验；也支持在「高级」里手动粘贴 `sessionid` / 整段 Cookie。
- 扫描所选课程章节里 `leaf_type=6` 的习题 / 作业：显示已完成 / 未作答 / 已截止（截止时间以平台 `score_deadline` 为准）；扫描 / 提取模块只读，请求间隔 0.8 秒。
- 提取习题题面：题干、选项、我的答案 / 已揭示的正确答案、图片下载到本地，生成与学习通一致的离线详情页与 zip；题目含雨课堂加密字体时自动下载字体并内嵌渲染（页面显示正常）。
- 提取后的详情页复用全部 AI 能力（AI 讲解、举一反三、乱序再测、重新排版、知识点总结、错题本、历史记录、导出 PDF）。

### 刷课（内嵌 OCS 网课助手）
- 工具宫格「**刷课 OCS**」打开内置浏览器，默认进入当前平台（学习通 / 雨课堂），并自动带上本应用已登录的 Cookie；顶部「平台」可切换：学习通（超星）、雨课堂、知到智慧树、中国大学 MOOC、职教云 / 智慧职教。
- 内嵌开源项目 [ocsjs/ocsjs](https://github.com/ocsjs/ocsjs) 的官方用户脚本 `ocs.user.js`（v5.10.7，MIT License，未修改），通过自研 `ocs_shim.js` 提供油猴 / 脚本猫 GM_* 兼容层，并在所有 frame 的 document-start 注入（旧 WebView 自动降级为主 frame 注入）。
- `GM_xmlhttpRequest` 经原生桥转发并自动携带 WebView Cookie，不受 CORS 限制；OCS 的自动播放、答题、提交等行为由脚本自行执行，属第三方脚本功能。

### 通用
- 提取作业 / 习题内容：题目文字 + 图片下载到本地，生成可离线查看的 `index.html` 与 zip；支持系统打印导出 PDF。
- AI 能力（自备任意 OpenAI 兼容接口的 API Key）：
  - AI 讲解（三档详细度）、举一反三、知识点总结、拍照搜题、错题本
  - 乱序再测（选择题答题卡）、图片转文字重新排版
  - 自带迷你 Markdown + LaTeX 渲染器（离线可用）
- 主题：跟随系统 / 浅色 / 深色；提取与搜题历史记录；扫描结果按平台分别缓存。

## v1.8.0 更新（自动扫描作业 + 自动读取课件 + 移除全部历史功能）

- **进入软件自动扫描作业并读取课件列表**：首页/模块登录后自动执行一次（每个进程仅一次，`/api/autosync/claim` 控制）：自动拉取课程 → 对默认课程（未结课课程）自动启动扫描 → 自动读取当前/第一门课程的课件列表；无需手动点击「开始扫描作业」或「读取课件列表」（相关按钮已隐藏/移除）。
- **持久化保存，固定不丢失**：扫描结果由后端任务完成时写入 `CacheStore`（`scan_results_xxt` / `scan_results_ykt`），课件列表按平台+课程写入 `cw_list_<platform>_<course>`，选中课程写入 `cw_selected_<platform>`；重启或切换页面后直接读取本地缓存显示，不会自动重新抓取或丢失。
- **刷新按键**：首页「刷新（重新扫描作业并读取课件）」、扫描/课件窗口顶部「刷新」均调用 `refreshAllData()`：立即重新拉取课程、强制重新扫描作业并重新读取课件列表；其他模块的刷新仅刷新对应页面数据。
- **移除全部历史功能与数据**：
  - 删除模块历史（`ModuleHistory.java`、`/api/mh/*`、各模块「历史记录」按钮/面板、`mhAdd` 等）；
  - 删除提取历史（`/api/history/*`、历史记录窗口、`ExtractHistoryActivity`）；
  - 删除 AI 历史（`AiHistory.java`、`/api/aihist/*`、AI 历史窗口、`AiHistoryActivity`；AI 调用不再读写历史缓存，结果由各模块自身持久化）；
  - 删除首页「最近操作」、课件中心「上次操作」文案及错题本历史快照；
  - 启动时清理旧版本遗留的历史数据（`xxt_mh`、`xxt` 中的 `history` / `ai_history`）。
- 首页模块入口精简为：作业扫描、课件中心、AI 设置、拍照搜题、错题本、刷课悬浮窗；英文词典同步移除历史词条并补充自动同步/刷新文案。
- 版本号 `1.8.0`，证书指纹保持不变（固定签名）。

## v1.7.0 更新（Markdown 库彻底替换 + 启动自动抓取与直接持久化 + UI 重排 + 英文补全）

- **Markdown 彻底替换**：删除 `ui.js` / `detail.js` 中遗留的旧迷你 Markdown / LaTeX 渲染器代码（约 900 行），所有 Markdown 统一由 `window.renderMd`（marked + DOMPurify + highlight.js + KaTeX）渲染；`DETAIL_JS_VER=8`，旧详情页在「提取历史 → 重新提取」后即可用新渲染器。补充了 GFM 表格 / 任务列表 / 代码高亮 / 公式 / 引用 / 长链接换行等样式，减少乱码与错位。
- **启动自动抓取课程**：打开应用（首页）且已登录时，自动拉取当前平台课程列表并刷新（无需手动点扫描/读取）；扫描、课件中心窗口打开时先用本地缓存秒开，再后台自动刷新。
- **直接持久化，不依赖“历史”**：新增 `CacheStore`（`/api/cache/get|set|remove`，SharedPreferences `xxt_cache`）：
  - 课程列表按平台缓存（`courses_xxt` / `courses_ykt`）；
  - 扫描结果写入原生缓存 `scan_results_<platform>`（同时保留 localStorage 兼容），重新打开自动显示；
  - 课件中心最后下载的课件与 AI 结果保存到 `cw_last`，打开模块直接恢复（可打开课件 / 查看 AI 内容）；
  - 拍照搜题最后结果（缩略图 + 提示词 + 解答）保存到 `shot_last`，打开模块直接恢复；
  - AI 设置、错题本、AI 历史、提取历史本身已持久化。
- **刷新按键**：各模块窗口顶部新增「刷新」按钮（`modRefresh`），按模块刷新课程 / 课件 / 设置 / 历史 / 错题本；首页新增「刷新课程与状态」按钮；由用户自行决定何时刷新。
- **UI 排版优化**：追加整体样式规范（卡片圆角与间距、按钮最小高度与换行、顶部栏吸顶与横向滚动、首页宫格等高、课程行省略、表单控件宽度、错题/历史/课件条目排版、Markdown 排版、KaTeX 横向滚动、图片自适应、溢出控制等）。
- **英文模式补全**：i18n 词典扩充至 400+ 条（覆盖全部静态页面文本、属性占位符、按钮、提示、动态状态、错误前缀、确认框与详情页常用文案），并处理中文标点转英文标点；首页 / 课件 / AI 设置等页面在英文模式下已无未翻译中文（用户数据如课程名、姓名除外）。
- 版本号 `1.7.0`，证书指纹保持不变（固定签名）；不限体积，继续使用完整库与字体资源。

## v1.6.1 更新（文档与实现对齐、前端拆分、Lint / 资源门禁）

- **文档与 GitHub 信息对齐**：修正 README 顶部「原生 Java、零第三方依赖、权限仅两项」等过时描述，明确列出 `androidx.webkit:webkit:1.11.0`、内置 JS 库（marked / DOMPurify / highlight.js / KaTeX）与 OCSJS；权限列表按 `AndroidManifest.xml` 如实列出 8 项；同步更新仓库描述与 Release 说明，移除「只读查询、零第三方依赖」旧文案；更新仓库结构图（多窗口 / 悬浮窗 / 历史 / 语言 / 测试等文件）。
- **前端拆分**：`ui.html` 拆为 `ui.html`（约 32 KB 结构）、`ui.css`（样式）、`ui.js`（逻辑），便于维护与语法检查。
- **模块拆分**：错题本存储与操作（`/api/wrongbook/*`、错题快照历史）从 `Chaoxing.java` 拆到独立的 `WrongBook.java`；`Chaoxing.java` 继续承担学习通核心与 AI 调用，后续可继续按同样方式拆分。
- **Lint 门禁**：`app/build.gradle` 改为 `lint { abortOnError true }`，修复 `Settings.canDrawOverlays` 与 Keystore `KeyGenParameterSpec` 的 NewApi 问题，`gradle lintDebug` 通过；CI 工作流新增 `gradle lintDebug` 步骤。
- **前端资源门禁**：新增 `tests/check-assets.js`，校验关键资源存在、JS 语法（`node --check`）、`ui.html` 引用关系与 KaTeX 字体数量；CI 工作流在编译前自动执行。
- **CI 修正**：修复工作流中乱码步骤名（JDK / Gradle / lint / Release 发布），Release 首次创建时的标题与说明更新为当前功能范围。
- 版本号 `1.6.1`，证书指纹保持不变（固定签名）。
- 仍待改进：`Chaoxing.java` 仍偏大（AI 提示词与调用可继续拆出）、`OcsFloatService` 与 `OcsActivity` 仍有少量重复的 HTTP 桥代码、尚无 JVM 单元测试（目前只有 lint + 资源检查两道门禁）；学习通 / 雨课堂为非官方接口，平台改版可能导致失效。

## v1.6.0 更新（悬浮窗可调尺寸与排版 + 课件登录修复 + Markdown 库 + 提示词优化 + 中英文切换）

- **OCS 悬浮窗自由调整与排版**：面板默认更大（最宽 820dp、占屏高约 78%），拖动底部「◢ 拖动调整大小」可自由调整宽高，拖动标题栏可移动窗口，尺寸与位置持久化；标题栏新增 `A- / A+` 调节网页字号（80%～160%，默认 115%，WebView `textZoom` + 最小字体 12）；注入行距 / 字距优化样式，缓解桌面版页面在悬浮窗里字体拥挤。
- **课件中心登录修复**：修复课件模块打开或登录后未主动拉取课程导致「请先登录并读取课程列表」的问题——`loadCourses()` 完成后同步刷新课件课程下拉框，`cw` 模块初始化时加载课程；登录会话由 `AppCore` 单例保持，登录后自动显示课件列表。
- **Markdown 渲染库**：内置 `marked 12.0.2`（GFM 表格、任务列表、删除线、自动链接）、`DOMPurify 3.1.6`（防 XSS 消毒）、`highlight.js 11.9.0`（代码高亮）、`KaTeX 0.16.11`（`$...$`、`$$...$$`、`\(...\)`、`\[...\]` 数学公式）与统一入口 `mdlib.js`；主界面与生成的详情页（内联库 + KaTeX 字体资源）均使用新渲染器，旧渲染器保留作降级兜底。
- **AI 提示词优化**：统一强化各功能提示词（题目讲解分「题目要点 / 解题步骤 / 易错提醒」、举一反三严格 JSON 与唯一答案、知识点总结四段结构、拍照搜题分「题目识别 / 答案 / 详细步骤 / 易错点」、例题总结 / AI 出例题 / 课件总结与转写结构化输出、准确性约束与公式规范）。
- **英文语言切换**：新增 `i18n.js`，首页头部、模块顶部栏和详情页底部均有 `EN / 中文` 按钮；切换后界面文字（含动态渲染内容与原生确认框）自动翻译并记住选择，同时通过 `/api/lang/set` 通知后端，使 AI 输出语言跟随界面语言（中文 / English）。
- 版本号 `1.6.0`，证书指纹保持不变（固定签名）。

## v1.5.0 更新（多窗口架构 + 各模块历史回溯 + OCS 圆形悬浮窗与后台保活）

- **多界面架构**：首页（`MainActivity`）只做平台切换、登录状态、模块入口与「最近操作」；每个功能模块拥有独立 Activity 窗口（`ScanActivity` / `CoursewareActivity` / `AiSettingsActivity` / `ShotActivity` / `AiHistoryActivity` / `ExtractHistoryActivity` / `WrongBookActivity`），共用 `BaseWebActivity` 与 `AppCore` 单例核心，各窗口之间不互相覆盖状态，关闭模块后重新打开可继续。
- **模块操作历史（除 OCS 外每个模块都有）**：新增 `ModuleHistory`（`/api/mh/*`，存储在 `xxt_mh` SharedPreferences），自动保存每次操作内容并支持在模块顶部「历史记录」中浏览、恢复、删除、清空：
  - 作业扫描：每次扫描完成自动保存完整结果（即使窗口已关闭，后台任务完成后也会写入），可一键恢复任意一次扫描；若扫描仍在后台运行，重新打开窗口会自动续接进度。
  - 课件中心：保存每次下载的课件与 AI 生成结果（本节课总结 / 提炼例题 / 出例题），打开模块自动恢复上次结果，可直接重新打开课件或查看 AI 内容。
  - AI 设置：每次保存自动生成设置快照（不含 API Key），可一键恢复当时的模型 / Base URL / 提示词 / 详细度等。
  - 拍照搜题：每次解答保存缩略图 + 提示词 + 结果，可回溯查看或继续使用上次图片。
  - 错题本：后端在加入 / 删除 / 清空时自动保存错题快照，可在历史里恢复到任意一次状态（新增 `/api/wrongbook/replace`）。
  - AI 历史 / 提取历史本身即历史模块。
- **OCS 刷课改为圆形悬浮窗**：新增 `OcsFloatService`（前台服务），在其他应用或本应用任意窗口之上显示可拖动圆形按钮「OCS」；点一下展开 / 最小化 OCS 面板，面板内含运行 OCSJS 的 WebView，最小化时保留 2×2 透明窗口让 OCS 继续运行；面板顶部有「— 最小化」「× 停止」。未授予悬浮窗权限时自动回退到全屏 `OcsActivity`。
- **刷课持续运行机制**：前台服务 + 常驻通知（低重要性，带「停止刷课」动作，Android 14 使用 `specialUse` 前台服务类型）、`START_STICKY` 自动重建、`onTaskRemoved` 不停止、`PARTIAL_WAKE_LOCK` 保持 CPU 运行；启动前依次引导授予悬浮窗权限、通知权限，并提示允许忽略电池优化。OCS 的 `GM_xmlhttpRequest` 经原生桥转发，不受 WebView 后台节流与 CORS 限制。
- 新增权限：`FOREGROUND_SERVICE`、`FOREGROUND_SERVICE_SPECIAL_USE`、`SYSTEM_ALERT_WINDOW`、`POST_NOTIFICATIONS`、`WAKE_LOCK`、`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`。
- 版本号 `1.5.0`（本地默认 versionCode 8），证书指纹保持不变（固定签名）。

## v1.4.1 更新（固定签名）

- **修复每次构建签名不一致的问题**：此前 GitHub Actions 每次都用临时 debug keystore 签名，导致 v1.1 ~ v1.4.0 各版本签名不同、无法直接覆盖安装。现已在仓库 Secrets 配置固定签名（`XXT_KEYSTORE_B64` / `XXT_STORE_PASS` / `XXT_KEY_ALIAS` / `XXT_KEY_PASS`），云端构建与本地构建使用同一把密钥，之后所有新版本签名保持一致，可直接覆盖安装。
- 固定证书 SHA-256 指纹：`CD:90:4F:B8:E5:21:05:8C:4C:96:5B:1A:88:60:94:3A:2E:7E:83:E6:8F:A5:80:65:B0:DC:30:E3:82:03:77:E4`（keystore 只保存在构建机私有目录与本仓库 Secrets，不随源码分发）。
- ⚠️ 由于 v1.4.0 及更早版本使用的是旧签名，**从旧版升级到 v1.4.1 需要先卸载一次旧版**；从 v1.4.1 起后续版本可直接覆盖升级。
- 本地使用同一把密钥编译：`C:\Users\jhc03\.codebuddy\xxt-signing\build-local.ps1`（读取同目录 `signing.properties`，勿提交到仓库或网盘）。

## v1.4.0 更新（接入 OCS 刷课 + 条约文案调整）

- **新增刷课功能**：工具宫格新增「刷课 OCS」，`OcsActivity` 内嵌开源项目 [ocsjs/ocsjs](https://github.com/ocsjs/ocsjs) 的 `ocs.user.js`（v5.10.7，MIT，未修改），并配套 `ocs_shim.js`（GM_getValue / GM_setValue / GM_getTab / GM_saveTab / GM_notification / GM_xmlhttpRequest / GM_addValueChangeListener 等接口兼容层）。
- **注入方式**：优先使用 `androidx.webkit` 的 `WebViewCompat.addDocumentStartJavaScript` 在 document-start、所有 frame 注入（需要支持该特性的系统 WebView）；不支持时自动降级为 `onPageStarted/onPageFinished` 的 `evaluateJavascript` 注入。
- **原生网络桥**：OCS 的 `GM_xmlhttpRequest` 经 `OcsActivity.OcsBridge` 用 `HttpURLConnection` 转发，自动附带 `CookieManager` 中对应 URL 的 Cookie；响应通过 `postMessage` 分发到所有 frame。该桥只暴露 `ocsHttp` / `ocsToast`，不暴露主界面的核心 `Android` 桥。
- **会话复用**：从学习通 / 雨课堂进入刷课时，自动把本应用已保存的会话 Cookie 写入 OCS WebView；也可在 OCS 页面内自行登录（如智慧树、中国大学 MOOC）。
- **修复**：主 WebView 补齐 `onJsAlert / onJsConfirm / onJsPrompt` 原生对话框，页面里 `confirm()` 不再直接返回 false（清空历史 / 错题本等确认按钮恢复可用）。
- **软件条约 / 文案调整**：移除界面底部「不提交作业、不签到、不刷课」及「只读」表述；核心扫描 / 提取模块仍为只读，OCS 刷课由第三方脚本执行，可能自动播放、答题、提交，使用风险与合规责任由使用者自行承担。
- 新增 `OcsActivity.java`、`assets/ocs.user.js`、`assets/ocs_shim.js`、`assets/ocs.LICENSE.txt`；`app/build.gradle` 新增 `androidx.webkit:webkit:1.11.0`；版本号 `1.4.0`。

## v1.3.0 更新（课件抓取 + 课件 AI + AI 历史缓存）

- **课件中心（学习通 / 雨课堂通用入口）**：工具宫格新增「课件中心」，选择课程后即可读取并下载课件，生成可离线查看的课件浏览页（`files/courseware/.../index.html`）。
  - **雨课堂**：读取课程活动里的每次课（上课记录）→ 该次课的全部课件（幻灯片）→ 逐页下载图片（课件图片无需额外鉴权），最多 120 页。
  - **学习通**：读取章节目录 → 展开章节读取知识卡片里的资源（文档 / 视频 / 音频任务点）。文档（PPT / PDF / Word 等学习通转成的 PDF 预览）下载后用系统 `PdfRenderer` 渲染为页面图片；视频尝试直接下载 mp4 并用 `MediaMetadataRetriever` 抽取关键帧；受防盗链 / 加密保护而无法下载的视频会给出在线地址。
- **课件 AI（需要支持视觉的模型）**：对已下载课件提供三种一键功能——「AI 总结本节课内容」「AI 提炼例题」「AI 出例题」。实现方式：视觉模型逐页转写（每批 4 页，最多 60 页）→ 再由文本模型按任务生成 Markdown。详情页（学习通 / 雨课堂提取的作业）新增「总结例题」「AI 出例题」两个整份作业级别的按钮。
- **AI 历史（所有 AI 生成内容持久保存）**：新增 `AiHistory`，讲解、举一反三、知识点总结、例题总结、AI 出例题、拍照搜题、图片转写、课件总结等全部结果按「请求指纹」保存在本机并列入「AI 历史」卡片；再次请求相同内容**直接返回缓存**（无需重新生成、不再消耗 API），可点「重新生成」强制刷新；支持查看全文、删除单条、清空。
- 工程新增 `AiHistory.java`、`MediaTools.java`、`CoursewareXxt.java`；`MainActivity` 新增 `/api/cw/*` 路由，`openLocal` 白名单扩展到 `files/courseware/`；`versionName=1.3.0`，`DETAIL_JS_VER=6`。

## v1.2.0 更新（新增雨课堂）

- **新增雨课堂只读核心 `Yuketang.java`**：课程列表 → 课程进度（优先新版 `c27/online_courseware/.../course/progress`，失败自动回退 `mooc-api/.../course/chapter`）→ `leaf_type=6` 习题 → `leaf_info` 取 `leaf_type_id` → `get_exercise_list` 取题面，解析单选 / 多选 / 判断 / 填空 / 简答等题型，统一转换成与学习通相同的题目结构，直接复用 `detail.js` 的全部 AI 与复习功能。
- **应用内雨课堂登录 `YktLoginActivity.java`**：WebView 打开对应区域官方 `/web` 页面，自动检测 `sessionid` Cookie 并返回；不采集账号密码、不注入脚本；会话经 `/api/v3/user/basic-info` 校验后仍用 Android Keystore AES-256-GCM 加密存储（独立 `xxt_ykt` SharedPreferences），退出登录即清除。
- **雨课堂加密字体处理**：题面 HTML 中的 `xuetangx-com-encrypted-font` 转为 `ykt-enc` 并在详情页 `@font-face` 引入下载到 `images/` 的字体文件；离线可正常显示；纯文本题干会标注加密字体提示，避免 AI 误读。
- **UI 多平台化**：应用更名「作业助手」；顶部新增学习通 / 雨课堂分段切换（雨课堂为绿色主题强调色）；雨课堂登录卡含区域选择、官方网页登录按钮与手动 Sessionid 高级入口；保留全部 AI 设置 / 回忆 / 错题本。
- 工作流未变：**每次更新推送到 `main` 会自动重新打包、编译并更新 Release `apk-latest` 的 APK**。

## v1.1.0 更新（安全加固、勘误与 UI 优化）

### 修复评价中指出的问题

- **敏感信息加密存储**：学习通密码、AI API Key、会话 Cookie 改用 Android Keystore 中**不可导出**的 AES-256-GCM 密钥加密后再写入 SharedPreferences（密文前缀 `enc:v1:`）；旧版明文数据首次启动时原地迁移；Android 5.x 无法加密时不再落盘明文。
- **禁用明文 HTTP**：`usesCleartextTraffic="false"`；AI Base URL 自动升级为 HTTPS，避免 Key 走明文。
- **WebView 收紧**：关闭 `file://` 跨源访问、Content 访问、多窗口 / 自动弹窗、表单保存与混合内容；JS 桥只放行 `/api/*` 并限制请求体大小。
- **本地页面白名单**：`openLocal` 仅允许打开 `<files>/detail/` 目录下真实存在的 `.html`，防止目录穿越读取任意文件。
- **CSV 导出文件名加固**：统一过滤非法字符、补全 `.csv` 后缀、限制长度。
- **CI 签名安全**：移除旧版「自动生成 keystore 并提交回公开仓库」的做法（公开仓库泄露签名私钥可被伪造同包名更新包）；改为可选 GitHub Secrets 提供固定 keystore。
- **开源规范化**：新增根 README、MIT LICENSE、仓库描述与 topics；工作流自动发布 APK 到 Release `apk-latest`，方便直接下载。

### 代码勘误

- 修正 AI 设置页错误说明（「AI 看不到图片」→ 仅在勾选「该模型能看图」时才随请求发送题目图片）。
- 修复切换服务商预设后仍沿用上一家模型名、预设下拉框不回显当前 Base URL 的问题。
- 修复手动填写模型名时「能看图」复选框被强制改写、选图后无法重复选择同一张图、登录后未恢复上次扫描结果的问题。
- 详情页 `DETAIL_JS_VER` 升级到 `4`，历史里点「重新提取」即可刷新旧页面脚本与样式。
- 修复详情页在「跟随系统」深色模式下首屏闪白。

### UI 优化

- 全新浅色 / 深色配色与渐变主色，卡片圆角、阴影、层次与聚焦态统一。
- 顶栏增加品牌标识与副标题；登录页改为居中卡片 + 图标，支持显示 / 隐藏密码、回车直接登录。
- AI 设置 / 拍照搜题 / 历史记录 / 错题本改为 2×2 工具宫格，**一次只展开一张卡片**；未配置 AI Key 时显示「未配置」角标。
- 统计卡片升级为可点击筛选按钮并带选中指示条；空状态、进度条、按钮交互与 toast 统一美化。
- 适配安全区、小屏与桌面宽度，支持 `prefers-reduced-motion`。

## 仓库结构

| 路径 | 说明 |
|---|---|
| `xuexitong_apk_project.zip` | 作业助手完整工程（学习通 + 雨课堂，源码、资源、说明、CI 模板） |
| `jpmaster_apk_project.zip` | 日本語マスター（独立日语学习 App，与学习通 / 雨课堂无关） |
| `.github/workflows/build-from-zip.yml` | 解压 `xuexitong_apk_project.zip` → 编译 APK → 上传 Artifact → 发布到 Release `apk-latest` |
| `README.md` / `LICENSE` | 项目说明与 MIT 许可证 |

工程压缩包内：

```
apk_project/
├── app/src/main/java/org/local/xxt/
│   ├── Chaoxing.java       学习通核心：登录 / 课程 / 作业扫描 / 提取（含 AI 调用、主题/语言设置、历史与 AI 历史路由）
│   ├── Yuketang.java       雨课堂核心：四区域会话 / 课程进度 / 习题扫描 / 题面提取 / 加密字体
│   ├── CoursewareXxt.java  学习通课件：章节目录 / 知识卡片 / 文档与视频下载
│   ├── MediaTools.java     PDF 页面渲染、视频抽帧、课件离线浏览页生成
│   ├── AppCore.java        应用级单例核心与 /api/* 统一路由（跨窗口共享实例与后台任务）
│   ├── BaseWebActivity.java 各窗口共享的 WebView 容器、JS 桥与 OCS 悬浮窗权限流程
│   ├── ModuleActivity.java  功能模块窗口基类；ScanActivity / CoursewareActivity / AiSettingsActivity /
│   │                        ShotActivity / WrongBookActivity
│   ├── OcsActivity.java     刷课全屏模式（未授予悬浮窗权限时的回退）
│   ├── OcsFloatService.java OCS 圆形悬浮窗 + 前台服务保活 + 可调尺寸/字号面板
│   ├── CacheStore.java      持久化缓存（课程 / 扫描结果 / 课件列表 / 最后课件 / 拍照搜题）
│   ├── YktLoginActivity.java 雨课堂官方网页登录页（WebView，自动捕获 sessionid）
│   ├── WrongBook.java      错题本存储与接口（/api/wrongbook/*）
│   ├── SecretVault.java    敏感信息加密（Android Keystore AES-256-GCM）
│   └── MainActivity.java   首页窗口（模块入口 / 登录状态 / 刷课悬浮窗开关）
├── app/src/main/assets/
│   ├── ui.html / ui.css / ui.js   首页与各模块窗口界面（v1.6 起样式与脚本已拆出）
│   ├── detail.js                  生成的作业详情页脚本（内联进详情页）
│   ├── mdlib.js / i18n.js         Markdown 统一渲染入口 / 中英文切换
│   ├── vendor/                    marked、DOMPurify、highlight.js、KaTeX 及字体
│   └── ocs.user.js / ocs_shim.js / ocs.LICENSE.txt   OCSJS 脚本、GM_* 兼容层与 MIT 许可
├── app/src/main/AndroidManifest.xml
├── build.gradle / settings.gradle / gradle.properties
├── ci/build-from-zip.yml  ← 与仓库根目录工作流相同
└── ci/build-apk.yml       ← 源码直接放在仓库根目录时用的简化工作流
README_APK.md              完整使用与实现说明（含各功能细节）
```

## 自己构建（GitHub Actions 云编译，无需电脑）

1. Fork 本仓库（或新建仓库），把 `xuexitong_apk_project.zip` 放在仓库根目录；
2. 确保 `.github/workflows/build-from-zip.yml` 存在（本仓库已配置好）；
3. 推送到 `main` / `master` 或手动触发 Actions → **Build APK from zip**；
4. 构建完成后在 **Releases → apk-latest** 直接下载 `xuexitong-debug.apk`，或到本次运行的 Artifacts 下载 `xuexitong-apk`。

详细图文步骤（手机操作版）见压缩包内 `README_APK.md`。

### 可选：固定签名（以后可直接覆盖安装）

默认每次 CI 使用临时 debug 签名，不同次构建的包签名不同，更新前需先卸载旧版。若希望直接覆盖安装：

1. 本机生成一次 keystore（只生成一次，妥善保管）：

   ```sh
   keytool -genkeypair -keystore xxt.keystore -alias xxt -keyalg RSA -keysize 2048 -validity 10000 \
     -storepass 你的口令 -keypass 你的口令 -dname "CN=XXT, OU=Personal, O=Moy, L=Beijing, S=Beijing, C=CN"
   ```

2. 转成单行 base64：
   - Linux / macOS：`base64 -w0 xxt.keystore`
   - Windows PowerShell：`[Convert]::ToBase64String([IO.File]::ReadAllBytes("xxt.keystore"))`
3. 在仓库 **Settings → Secrets and variables → Actions** 新建 Secrets：
   - `XXT_KEYSTORE_B64`：上面的 base64 文本
   - `XXT_STORE_PASS`、`XXT_KEY_PASS`：keystore 口令 / 别名口令
   - `XXT_KEY_ALIAS`：`xxt`
4. **不要把 keystore 提交到仓库**。工作流只在构建时临时还原到 `$RUNNER_TEMP`。

### 本地构建

- Android Studio 打开 `apk_project`（JDK 17、Gradle 8.5、AGP 8.2.2、compileSdk 34、build-tools 34.0.0）。
- 或命令行：`cd apk_project && gradle assembleDebug`（需已配置 Android SDK 34）。

## 隐私与安全说明

- 核心扫描 / 提取模块的请求只发往 `chaoxing.com` 相关域名、`yuketang.cn` 相关域名以及你自己在 AI 设置里填写的服务商地址；**无任何第三方统计、广告或上报**。
- 使用「刷课 OCS」时，OCS 脚本会在平台页面内运行，并可能按其配置请求 OCS 作者声明的服务（如 ocsjs.com、enncy.cn、icodef.com、zerrorai.com 等，详见脚本 `@connect`）以及你在脚本内设置的题库 / AI 服务；这些请求由 OCS 脚本发起，与本应用核心模块无关。
- 学习通密码、AI API Key、学习通与雨课堂会话 Cookie 均在本机用 Android Keystore 加密后存储，密钥不可导出；卸载应用后旧密文即失效。退出登录会清除对应平台的账号密码 / 会话；AI 设置里可覆盖 / 清空 Key。
- 雨课堂登录通过应用内官方网页完成，不采集账号密码；也可手动粘贴 `sessionid`（只保存在本机并加密）。
- `Android/data/org.local.xxt/files/` 下的提取页面、图片、字体、CSV 会在卸载应用时被系统删除。
- 学习通登录加密参数来自网页端登录逻辑（AES-128-CBC）；雨课堂使用网页端公开接口。两者均非官方 API，平台改版可能导致功能失效，请勿高频请求。

## 免责声明

- 本应用与超星 / 学习通、雨课堂 / 学堂在线、智慧树、中国大学 MOOC、职教云等平台官方均无任何关联。
- 核心作业扫描与提取模块只读查询平台课程 / 作业 / 习题列表与已发布题面；**「刷课 OCS」功能内嵌的是第三方开源脚本 [ocsjs/ocsjs](https://github.com/ocsjs/ocsjs)（MIT License，版权归 enncy 所有），它会在平台页面上自动执行播放、答题、提交等操作，并非本应用核心模块的行为**。是否使用由你自行决定，使用前请确认不违反所在学校规定与平台用户协议。
- 仅供个人学习、复习与技术交流；请勿将本工具用于考试作弊、代写作业、刷分或其他违规用途。
- AI 生成内容可能出错，请自行核对。使用本工具（包括 OCS 刷课）导致的账号风控、限制、成绩作废或其他后果均由使用者自行承担。

## 更新约定

每次修改软件源码时，同步更新 GitHub 仓库 `haikesong2000-112/xxt`（重新打包 `xuexitong_apk_project.zip`、更新文档并推送到 `main`），由 Actions 自动重新编译并更新 Release `apk-latest` 与桌面交付目录。

## 许可证

[MIT](LICENSE) © 2026 Moy
