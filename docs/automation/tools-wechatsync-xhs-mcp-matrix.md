# 四个分发工具实操核查（Wechatsync / xiaohongshu-mcp / social-auto-upload / MatrixMedia）

查证日期：2026-12-14。来源：各 GitHub 仓库 README/元数据、第三方实测（注明）。与既有手册（README 铁律、xiaohongshu-douyin.md、bilibili-wechat.md、kuaishou-zhihu-weibo-jike-and-tool.md）一致，无矛盾；social-auto-upload 细节以既有深挖为准，本文只补与另三件的对比与分工。

**先说结论**：四个工具都能「填表/进草稿」，但默认行为大多是**直接发布**。按我们的红线（真人点发布、不 AI 托管互动、平台功能勾 AI 声明、cookie 不进仓库），可用组合是：**长文同步用 Wechatsync 草稿模式；视频/图文多平台填表用 social-auto-upload（有窗口、停在发布前）或 MatrixMedia 草稿模式（二选一，别叠加）；xiaohongshu-mcp 只用只读搜索/详情做线索采集，发布与互动功能禁用。**

| 工具 | 仓库 | Stars* | 最近推送* | License | 形态 |
|---|---|---|---|---|---|
| Wechatsync | github.com/wechatsync/Wechatsync | ~6.8k | 2026-12-12 | GPL-3.0 | Chrome 扩展 + CLI + MCP |
| xiaohongshu-mcp | github.com/xpzouying/xiaohongshu-mcp | ~17.7k | 2026-12-14 | Apache-2.0 | Go MCP/HTTP 服务 + post-to-xhs Skill |
| social-auto-upload | github.com/dreammis/social-auto-upload | ~17.5k | 2026-11-27 | MIT | Python+Patchright CLI `sau` + Skills |
| MatrixMedia（矩媒） | github.com/hanliang97/MatrixMedia | ~2.0k | 2026-12-14 | GPL-2.0 | Electron GUI + CLI + HTTP API + MCP |

\*2026-12-14 GitHub API 实查。四者均未归档、2026 年 11–12 月仍有推送，维护活跃；但都依赖平台前端/内部接口，改版即失效是常态。

## 1. Wechatsync（文章跨平台同步）

- **原理**：Chrome 扩展读浏览器已有登录态 cookie，调用各平台 Web 内部 API 把文章推到**草稿箱**；不模拟登录、不经第三方服务器（作者声明，代码开源可审计）。注意：小红书/抖音/头条等部分适配器在私有 submodule，不在开源部分——这几个平台的实际行为无法审计，慎用。
- **平台/形态**：30+ 平台（知乎、头条、掘金、CSDN、简书、微博、小红书、抖音图文、B站专栏、百家号、公众号、WordPress 等），只做**文章**，图片自动转存到目标平台。
- **安装**：Chrome 网上应用店装扩展（或 Release zip 手动加载）；CLI：`npm install -g @wechatsync/cli`，需先在扩展设置启用「MCP 连接」拿 Token；MCP 接 Claude Desktop/Code。CLI/MCP 运行时 Chrome 必须开着（扩展执行实际同步）。
- **草稿 vs 直发**：**默认草稿模式**，同步后人工检查再发布——四件里最贴合红线。
- **AI 声明**：未见自动勾选各平台 AI 声明的功能（未查证）；草稿阶段由真人逐平台勾。
- **风险**：cookie 只在本机浏览器，但扩展权限大（读各站 cookie），只从官方商店/Release 装；平台内部 API 变化致适配器失效；批量同步同一篇到多平台本身不违规，但各平台对搬运/重复内容有限流，知乎/头条需改标题导语做差异化。

**实操（本地 agent）**：Chrome 登录知乎/掘金/头条 → 母库 posts/ 定稿 Markdown → `wechatsync sync 文章.md -p zhihu,juejin,toutiao`（或扩展点选）→ 逐平台打开草稿：改标题/导语、勾 AI 声明、查图片 → **停下，用户点发布** → 记录链接回母库。

## 2. xiaohongshu-mcp + post-to-xhs

- **原理**：本地 Go 服务（默认 localhost:18060，MCP+HTTP API），浏览器自动化驱动小红书网页版；需扫码登录，登录态存本地。另有 x-mcp 浏览器插件版（作者推荐非技术用户，跑在常用浏览器）。
- **能力**：发布图文/视频、搜索、推荐流、笔记详情+评论、点赞/收藏/评论/回复、博主主页。post-to-xhs Skill（仓库 skills/ 内）支持图文与长文两种模式，标题≤20 字、正文≤1000 字、图文必须有图；Skill 要求发布前用户确认。
- **草稿 vs 直发**：**直接发布**（可定时），无草稿模式；有窗口模式可预览后确认，无头模式直接发。
- **AI 声明**：未见自动勾选（未查证）；直发意味着没机会补勾——与红线冲突。
- **风险**：最高。小红书明令封禁 AI 托管账号，自动发布+自动互动正是打击对象；单账号多端登录冲突、新号实名弹窗；作者自注「学习用途、避免平台打击」，建议日发 <50（对我们仍太高）。搜索/详情只读相对低风险，但仍是自动化访问，须低频、采集账号与发布账号隔离。

**实操（本地 agent）**：**只启用只读**：search/详情查线索（关键词巡查，低频，见 local-agent-guide.md 频率上限），结果按线索格式汇总。**禁用** publish/like/comment/follow 全部写操作；小红书发布走 social-auto-upload 有窗口填表或纯手动。

## 3. social-auto-upload（既有手册已深挖，此处只记分工要点）

- Python+Patchright 驱动本机浏览器，CLI `sau` + 19 个 Agent Skills；视频 17 平台、图文（抖音/小红书/快手等）、文章（公众号/知乎等，公众号末步管理员扫码）。登录扫码存 cookie 到本机 `cookies/`，按 `--account` 隔离。
- 默认**直接发布**（可定时）；知乎文章有 `--prepare-only` 只填草稿，其余平台靠有窗口模式人工叫停。AI 声明：部分平台参数可选自主声明（第三方实测提及），发布前必须逐平台核对勾选状态，不能假设已勾。
- 风险：无头模式易触发风控/验证码，重要账号用有窗口；DOM 改版致失效；cookie 目录绝不进仓库（既有铁律）。WebUI 有安全问题，只用本地 CLI（既有结论）。

**实操**：`sau <平台> login --account main` 扫码 → 有窗口 `upload-video/upload-note` 填表 → 查封面/话题/AI 声明 → **停在发布按钮前，用户点** → 状态不明先查后台，绝不自动重发。

## 4. MatrixMedia（矩媒）

- **原理**：Electron 桌面端 + Puppeteer，账号会话分区 `persist:<账号><平台>` 本地保存；GUI/CLI/HTTP API（127.0.0.1:30088）/MCP 四入口。CLI 登录仅抖音/视频号（终端二维码），其余平台先 GUI 登录一次后复用。
- **平台/形态**：视频 8 平台（抖音、快手、百家号、B站、头条、视频号、小红书、番茄视频），多账号矩阵；MCP 另有掘金/头条文章、评论回复（默认 dry-run）。**只做视频**（文章仅掘金/头条），不做图文笔记。
- **草稿 vs 直发**：可直发可定时；支持草稿模式（退出码 4=已转存草稿待检查，第三方实测建议首跑 `draft:true`）。
- **AI 声明**：**四件里唯一明确支持**：HTTP API `creativeStatement`/`creativeStatements` 按平台设创作声明（如 `ai_generated`）——但仍须发布前在后台抽查是否真勾上。
- **风险**：小红书对 Electron 内置窗口检测严格、出现「AI 托管」警告，作者已加真实 Chrome 发布模式（同步 cookie 到本机 Chrome）；未签名安装包（macOS Gatekeeper 拦截）；多账号矩阵本身是平台打击形态，我们单账号用其草稿/声明能力即可，**不用矩阵批量**；HTTP API 只绑本机，勿暴露公网。

**实操**：装 Release 包 → GUI 逐平台扫码登录 → CLI/MCP 以草稿模式发视频（带 `creativeStatements` AI 声明）→ 后台抽查草稿与声明 → **用户点发布**。与 social-auto-upload 功能重叠，**二选一**：要图文/文章选 sau；只发视频且看重创作声明参数选 MatrixMedia。

## 推荐分工（按红线）

| 场景 | 工具 | 模式 |
|---|---|---|
| 公众号长文同步知乎/掘金/头条 | Wechatsync | 草稿，真人勾声明+发布 |
| 抖音/B站/快手/视频号视频、图文 | social-auto-upload 或 MatrixMedia（二选一） | 有窗口/草稿，停在发布前 |
| 小红书线索采集 | xiaohongshu-mcp 只读 | 低频搜索/详情，采集号隔离 |
| 小红书发布 | sau 有窗口填表或手动 | 禁用 xhs-mcp 直发与互动 |
| 公众号发布 | sau 文章（管理员扫码末步）或手动 | 扫码即人工闸门 |

**禁用清单**：一切自动点赞/评论/关注/回复（xhs-mcp interact、MatrixMedia 评论 confirm）；无头直发；定时发布绕过人工确认（新号期）；多账号矩阵批量；cookie/Token 进仓库或发聊天。

**通用流程**：母库 posts/ 定稿 → 本地 agent 用上表工具填草稿 → 7 项检查（标题/封面/话题/AI 声明/链接/错别字/平台差异化）→ 停下报用户 → 用户点发布+真人互动 → 链接回写母库。工具失效先查其 GitHub issue/更新，禁止失败后高频重试。
