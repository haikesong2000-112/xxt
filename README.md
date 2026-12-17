# 作业助手（xxt）· 学习通 / 雨课堂

[![Build APK from zip](https://github.com/haikesong2000-112/xxt/actions/workflows/build-from-zip.yml/badge.svg)](https://github.com/haikesong2000-112/xxt/actions/workflows/build-from-zip.yml)

一个只读的「学习通 / 超星」+「雨课堂」作业扫描 + AI 讲解安卓小工具：原生 Java + 系统 WebView，**零第三方依赖、无广告、无统计 SDK**。
本仓库同时附带另一个独立小项目「日本語マスター」（`jpmaster_apk_project.zip`），与学习通 / 雨课堂无关。

## 直接下载

- 到 [Releases · apk-latest](https://github.com/haikesong2000-112/xxt/releases/tag/apk-latest) 下载最新自动构建的 APK（`xuexitong-debug.apk`）。
- 或到 Actions 最近一次成功运行的 Artifacts 下载 `xuexitong-apk`。
- 应用名「作业助手」，包名 `org.local.xxt`，最低 Android 5.0（**建议 Android 6.0+**：加密保存密码 / API Key / 自动登录需要系统 Keystore AES），权限仅 `INTERNET`、`ACCESS_NETWORK_STATE`，体积约 210 KB。

> 默认 CI 产物为 debug 签名；不同次构建签名可能不同，更新前请先卸载旧版，或按下文配置固定签名 Secrets。

## 功能

**两个平台可一键切换（学习通 / 雨课堂），AI 设置、历史记录、错题本、主题在两个平台间共享。**

### 学习通（超星）
- 使用学习通官方登录接口在本机完成登录；读取本人课程与作业列表（**只读**：不提交作业、不签到、不刷课，请求间隔 1.2 秒）。
- 作业状态总览：待交 / 已过期 / 待批阅 / 待互评 / 已完成；**统计卡片可直接点击筛选**，支持导出 CSV。

### 雨课堂（含荷塘 / 长江 / 黄河分区）
- **四种区域可选**：雨课堂（www.yuketang.cn）、荷塘雨课堂（pro.yuketang.cn）、长江雨课堂、黄河雨课堂（各区域会话互不通用）。
- 应用内打开雨课堂官方网页登录页（微信扫码 / 手机登录），登录成功后自动读取 `sessionid` 并校验；也支持在「高级」里手动粘贴 `sessionid` / 整段 Cookie。
- 扫描所选课程章节里 `leaf_type=6` 的习题 / 作业：显示已完成 / 未作答 / 已截止（截止时间以平台 `score_deadline` 为准），**只读**：不提交答案、不签到、不做任何写操作，请求间隔 0.8 秒。
- 提取习题题面：题干、选项、我的答案 / 已揭示的正确答案、图片下载到本地，生成与学习通一致的离线详情页与 zip；题目含雨课堂加密字体时自动下载字体并内嵌渲染（页面显示正常）。
- 提取后的详情页复用全部 AI 能力（AI 讲解、举一反三、乱序再测、重新排版、知识点总结、错题本、历史记录、导出 PDF）。

### 通用
- 提取作业 / 习题内容：题目文字 + 图片下载到本地，生成可离线查看的 `index.html` 与 zip；支持系统打印导出 PDF。
- AI 能力（自备任意 OpenAI 兼容接口的 API Key）：
  - AI 讲解（三档详细度）、举一反三、知识点总结、拍照搜题、错题本
  - 乱序再测（选择题答题卡）、图片转文字重新排版
  - 自带迷你 Markdown + LaTeX 渲染器（离线可用）
- 主题：跟随系统 / 浅色 / 深色；提取与搜题历史记录；扫描结果按平台分别缓存。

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
│   ├── Chaoxing.java       学习通核心：登录 / 课程 / 作业扫描 / 提取（同时提供 AI / 历史 / 错题本 / 主题）
│   ├── Yuketang.java       雨课堂核心：四区域会话 / 课程进度 / 习题扫描 / 题面提取 / 加密字体
│   ├── YktLoginActivity.java 雨课堂官方网页登录页（WebView，自动捕获 sessionid）
│   ├── SecretVault.java    敏感信息加密（Android Keystore AES-256-GCM）
│   └── MainActivity.java   WebView + JS 桥（已加固，/api/yt/* 路由到雨课堂）
├── app/src/main/assets/   ui.html、detail.js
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

- 所有请求只发往 `chaoxing.com` 相关域名（学习通登录 / 课程 / 作业 / 图片）、`yuketang.cn` 相关域名（雨课堂网页登录 / 课程 / 习题 / 字体 / 图片）以及你自己在 AI 设置里填写的服务商地址；**无任何第三方统计、广告或上报**。
- 学习通密码、AI API Key、学习通与雨课堂会话 Cookie 均在本机用 Android Keystore 加密后存储，密钥不可导出；卸载应用后旧密文即失效。退出登录会清除对应平台的账号密码 / 会话；AI 设置里可覆盖 / 清空 Key。
- 雨课堂登录通过应用内官方网页完成，不采集账号密码、不注入脚本；也可手动粘贴 `sessionid`（只保存在本机并加密）。
- `Android/data/org.local.xxt/files/` 下的提取页面、图片、字体、CSV 会在卸载应用时被系统删除。
- 学习通登录加密参数来自网页端登录逻辑（AES-128-CBC）；雨课堂使用网页端公开接口。两者均非官方 API，平台改版可能导致功能失效，请勿高频请求。

## 免责声明

- 本项目**只读**查询学习通与雨课堂的课程 / 作业 / 习题列表与已发布题面，不提交答案、不签到、不刷课；与超星 / 学习通、雨课堂 / 学堂在线官方均无任何关联。
- 仅供个人学习、复习与技术交流（例如 Android WebView + AI 接口集成示例）；请遵守所在学校规定与平台用户协议，**不要**用于代写作业、考试作弊或其他违规用途。
- AI 生成内容可能出错，请自行核对。使用本工具导致的账号风控、限制或其他后果由使用者自行承担。

## 更新约定

每次修改软件源码时，同步更新 GitHub 仓库 `haikesong2000-112/xxt`（重新打包 `xuexitong_apk_project.zip`、更新文档并推送到 `main`），由 Actions 自动重新编译并更新 Release `apk-latest` 与桌面交付目录。

## 许可证

[MIT](LICENSE) © 2026 Moy
