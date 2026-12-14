# 海外副业筛选 · 信息源体系实地侦察

> 查证日期：2026-12-14（Asia/Shanghai 上午）｜用途：抖音玩法6「每天早上筛海外副业/AI赚钱新增，分能落地/值得学两筐，最多5条」
> 方法：browser.search + browser.open 实抓 RSS/页面。抓不到的源明确标注「未查证」，条目不编造。

## 0. 结论先行（三个改变打法的事实）

1. **Reddit RSS 已死**：多家 2026-11 的实测报道一致称 Reddit 于 **2026-11-13 关闭全部 `.rss` 订阅**（子版/搜索/用户/评论），且无官方替代；未登录 `.json` 返回 403，公开 Data API 亦在收尾（2026-10-31 停收新申请，2027-03 全关）。所以 Reddit 不能进「无人值守 RSS 流水线」，只能：①登录态人工/浏览器巡看；②第三方监控服务（F5Bot/Syften/Redlisten 等，付费或限额，未逐一查证价格）；③把它降级为「选题灵感+收入帖样本库」，不当每日新增源。
2. **真正能每天自动拉新增的，是 YouTube 频道 RSS + Product Hunt Atom + HN hnrss**。三者本次均实抓成功（PH、HN 拿到真实条目；YouTube RSS 格式经多源文档核实，但 browser.open 解析该 XML 只返回空元数据，未能用它读出条目——见 §2.1）。
3. **Indie Hackers 官方 RSS 未查证**：多个第三方配置清单写 `https://www.indiehackers.com/feed.xml`（也有写 `/feed`），本次实抓返回 **403**。另有清单提到 ihrss.io 为其 RSS（未实抓）。在解决 403 前，不要把它写进自动化承诺里。

---

## 1. 来源清单

### 1.1 YouTube 频道（英文为主）

分三类：AI赚钱/自动化实操、创业想法、副业访谈。订阅数为检索到的 2026-11/12 快照，会漂移，只看量级。

| 频道 | 主页/handle | channel_id | 量级/定位 | 在玩法6里的角色 |
|---|---|---|---|---|
| Matt Wolfe | https://www.youtube.com/@mreflow | `UChpleBmo18P08aKCIgti38g`（已查证，多源一致） | ~1.04M，周五 AI 新闻盘点+工具实测 | 「值得学」趋势源；新免费工具=新服务机会 |
| Greg Isenberg (Startup Ideas Podcast) | youtube.com/@GregIsenberg | 未查证（需从频道页源码解析） | ~750K（2026-12-04），嘉宾拆创业想法 | 「值得学」方法论；标题金额多无凭证，须标注 |
| Liam Ottley | youtube.com/@LiamOttley | 未查证 | ~876K，AI 自动化代理（AAA）卖服务 | 能落地模板（给本地商家卖自动化），但本人卖高价课，避坑样本 |
| Nate Herk | youtube.com/@nateherk | 未查证 | ~1.15M，n8n 工作流实操 | 能落地：可复制的工作流教程密度高 |
| Sabrina Ramonov | youtube.com/@sabrina_ramonov | 未查证 | ~460-472K，AI 提示词/agent/一人公司，更新密、Shorts 多 | 能落地小技巧；注意过滤 Shorts 噪音 |
| Julian Goldie SEO | （handle 未查证） | 未查证 | 400K+，AI+SEO/联盟 | 能落地（SEO 站），但其自有榜单把自己排第一，利益相关 |
| Ryan Scribner | https://www.youtube.com/channel/UC3mjMoJuFnjYRBLon_6njbQ | `UC3mjMoJuFnjYRBLon_6njbQ`（来自频道 URL） | 副业/被动收入/投资教程，美式 | 副业盘点类；大量美国券商开户返佣内容，对国内观众不可落地，要过滤 |
| Side Hustle Nation (Nick Loper) | youtube.com/@nickloper | `UCzOAAJUiSO2uyu1xyxw__2Q`（来自 vidIQ 频道页 URL） | ~51K，1302 视频，运营者访谈拆解 | 小而实：访谈型副业案例，适合「值得学」 |
| Alex Hormozi | youtube.com/@alexhormozi | 未查证 | ~4.71M，offer/获客/定价 | 纯方法论「值得学」，不产出具体副业条目，低频抽查即可 |
| Authority Hacker / Grace Leung / Mark Kashef / Jack Roberts | handle 未逐一查证 | 未查证 | AI+SEO/营销/agent 教程（2026-12-10 更新的反炒作榜单推荐） | 二线候选，先观察更新频率再入池 |

入池原则：**先 6 个**（Matt Wolfe、Greg Isenberg、Nate Herk、Sabrina Ramonov、Liam Ottley、Side Hustle Nation），其余观察。频道多了每日新增会淹没筛选（Sabrina 近乎日更、Hormozi 量大），玩法6 的卖点是「筛过」，不是「全」。

> channel_id 解析方法（入池前一次性做完）：打开频道页 → 查看源码搜 `feeds/videos.xml?channel_id=` 或 `channel_id=`；或频道 About 面板。handle 不能直接拼 RSS（`?handle=` 返回 400）。

### 1.2 Reddit 板块（活跃度为 2026-11 前后第三方读数，互相有出入，看量级）

| 板块 | 成员量级 | 内容特征 | 风险/备注 |
|---|---|---|---|
| r/sidehustle | ~3.3M | 最大的副业综合版，收入报告+求助帖 | dropshipping/联盟 spam 重，收入自报 |
| r/Entrepreneur | ~5.3M（另一源称 3.2-3.5M） | 创业综合 | 泛，副业浓度低 |
| r/passive_income | ~1.2-1.3M | 被动收入案例 | **hype/MLM/诈骗密度高**，多源明确警告 |
| r/WorkOnline | ~280K（较旧读数） | 在线工作机会 | 偏求职/零工 |
| r/SideProject、r/SaaS、r/microsaas、r/EntrepreneurRideAlong | 未逐一查证 | 独立开发发布+收入帖 | 与 PH/HN 重叠，但有真实 MRR 帖，值得人工巡看 |
| r/beermoney | ~1.4M（2025 读数） | 小额任务/问卷/返现 | 金额小、多需美国身份，不适合主线 |

**关键限制（见 §0.1）**：RSS/匿名 JSON 已关。Reddit 在体系里的正确位置是「每周人工深挖 1-2 次收入帖做样本」，不是每日自动源。收入帖可信度基线：2026-11 两项对 Reddit 收入帖的分析显示，**42% 发帖者在 30 天内放弃且收入 $0**，仅 8% 到 $500-2000/月、4% 到 $2000+/月；第 6 个月仍在跑的方法里，自由职业 AI 咨询中位 $600-1800/月为最高档。讲「海外副业」时把这组基线放前面，是账号可信度的地基。

### 1.3 其他源

| 源 | 定位 | 每日新增价值 |
|---|---|---|
| Product Hunt | 每日新产品发布榜 | 「能落地」灵感：别人刚上线的小工具=可模仿的微 SaaS/服务切口；注意 feed 是实时排名不是日归档 |
| Hacker News Show HN | 开发者自荐项目 | 免费/开源小工具多，适合「能落地」工具型条目；原始流噪音大（本次实抓前 10 条多为 1-2 分），须用 points 过滤 |
| Indie Hackers | 独立创业者收入帖/访谈 | 收入案例质量高，但 RSS 未查证（403），且部分内容 IH+ 付费墙（$198/年，2026-12-02 读数） |
| TrustMRR / Acquire 等收入榜单（经第三方日报转引） | Stripe 验证的 MRR 案例 | 本次经 radar.aibuildon.com 2026-12-14 日报看到 AutoReels 等案例；属二手转引，引用前须回原榜核对，未单独查证 |

---

## 2. 定期获取新增条目的技术方式（逐个验证）

### 2.1 YouTube 频道 RSS ✅ 格式已核实 / ⚠️ 本次工具未读出条目

```
https://www.youtube.com/feeds/videos.xml?channel_id=UCxxxxxxxxxxxxxxxxxxxxxx
```

- 返回 Atom XML，**最近 15 条**上传（含 Shorts），含标题/链接/发布时间/描述/缩略图/播放量；无分页，更早的要 YouTube Data API（需 key）。
- 去 Shorts 版：把 channel_id 开头 `UC` 换成 `UULF`，用 `?playlist_id=UULF...`；Shorts 专用 `UUSH...`；全部上传播放列表 `UU...`。此为非官方约定，多源称 2026-10/11/12 实测可用，但 YouTube 可随时改，保留 channel_id 版作兜底。
- handle 不能直接用，必须先解析成 UC 开头的 24 位 channel_id。
- **本次实抓**：`browser.open` 打开 Matt Wolfe 的 feed URL 成功返回页面（标题为频道名），但正文只解析出空的 video_thumbnails/title/description/keywords，**没有读到条目列表**。即：格式正确性由多份 2026-10~12 的实测文档背书，但「用当前 browser 工具链读 YouTube RSS 条目」未打通。落地自动化时用普通 HTTP 抓取+XML 解析即可（无需登录、无 CORS 问题——CORS 只影响浏览器内 fetch）；在 Muse 云端定时任务里应以脚本抓取验证，不要依赖 browser.open 读 XML。

### 2.2 Reddit RSS/JSON ❌ 已关闭（2026-11-13）

- 旧格式（已失效）：`https://www.reddit.com/r/{sub}/new/.rss`、`.../search.rss?q=...&restrict_sr=1`、`https://www.reddit.com/r/{sub}/hot.json`。
- 2026-11-24 第三方实测：search.rss 返回 Not Found，子版/用户.rss 返回 429，old.reddit 重定向登录页，未登录.json 返回 403。Reddit 官方口径：社区外 RSS 无替代。
- 替代路径（均未逐一实测价格/可用性）：登录态人工巡看；F5Bot/Syften/BoomReddit 等关键词监控；Redlisten/FetchLayer 等付费 RSS 转接（有免费额度说法）；注册 OAuth 应用走 Data API（但公开 API 2027-03 关闭，不值得为它建长期管线）。

### 2.3 Product Hunt RSS ✅ 实抓成功

```
https://www.producthunt.com/feed
https://www.producthunt.com/feed?category=ai # 分类版（query 形式；旧 /topics/[slug]/feed 已 404）
```

- Atom 格式。本次 2026-12-14 实抓成功，拿到带发布时间/更新时间/产品链接的真实条目（见 §4）。
- 注意：feed 反映**实时排名**，条目全天进出重排，不是「昨日榜单归档」；早上抓一次并按 published 时间过滤近 24-48h，再与昨日已见 ID 去重。

### 2.4 Hacker News Show HN ✅ 实抓成功

```
https://hnrss.org/show # Show HN（社区服务 hnrss，非官方）
https://hnrss.org/show?points=50 # 只看 ≥50 分（另有 comments=、q=关键词、count=≤100）
https://news.ycombinator.com/rss # 官方首页 RSS（30 条）
https://news.ycombinator.com/showrss # 官方 Show HN RSS（据 2026-09 实测报道，未本次实抓）
```

- 本次实抓 `hnrss.org/show` 成功：RSS 2.0，含标题/原文链接/评论链接/points/评论数/pubDate，最新条目为 2026-12-13。
- 原始 show 流质量低（新帖多为 1-2 分、0 评论），**必须加 points 过滤**（建议 points=20 起步，再按产出量调）。本次尝试 `?points=20` 时 browser.open 网络失败，未能实抓验证过滤后条目——格式本身有多源文档背书，标注为「格式已核实、过滤版未实抓」。
- hnrss 偶有 502，需重试逻辑；它基于 Algolia 索引，有几分钟延迟。

### 2.5 Indie Hackers RSS ⚠️ 未查证

- 第三方配置清单（GitHub 上的 feed 清单、OpenClaw issue 等）一致写 `https://www.indiehackers.com/feed.xml`，个别写 `/feed`；另有创始人雷达站标注 ihrss.io。
- 本次实抓 `/feed.xml` 返回 **403**。可能是反爬而非不存在。结论：在换抓取方式验证成功前，Indie Hackers 只作人工巡看源，不进自动管线承诺。

### 2.6 每日管线建议形态

```
每日早间（北京时间）定时任务：
拉取：YouTube RSS×6 频道（UULF 去 Shorts 版优先）+ PH /feed（+category=ai）+ hnrss show?points=20
过滤：published 在近 36h 内；与 seen 列表去重（存 video_id / PH post id / HN item id）
打分：按 §3 标准自动初筛 → 候选池（预计每日 20-60 条原始新增）
人工/agent 复核：挑 ≤5 条分两筐，写清为什么留 + 坑
Reddit/Indie Hackers：每周 1-2 次人工巡看补案例，不进每日管线。
```

---

## 3. 筛选标准建议

### 3.1 「能落地」筐（观众看完这周能动手）

逐条过五关，缺一降级到「值得学」或丢弃：

1. **启动成本**：≤¥500 或纯免费工具链优先；要买课/囤货/投流的直接标注金额。
2. **身份与收款**：是否需要海外身份/美国银行账户/Stripe/PayPal/Etsy/YouTube 合作伙伴计划资格。**这是对国内观众最关键的一关**——很多海外副业死在这里（如美国券商返佣、本地服务、需 SSN 的平台）。能用国内身份+跨境收款工具走通的才算真落地；走不通的明说「这条国内做不了，看方法」。
3. **时间**：每周投入小时数、多久见到第一笔钱（用中位预期，不用截图预期；基线见 §1.2）。
4. **技能门槛**：无代码/低代码/AI 辅助可完成；需专业资质（医疗、法律、金融牌照）的排除。
5. **可验证性**：有公开产品页/价格页/收入榜单/评论区质疑可查；只有作者口述收入的降级。

### 3.2 「值得学」筐（做不了或不该照抄，但方法论/趋势有价值）

- 方法论可迁移：获客、定价、offer 设计、选题/分发（如 Hormozi、Greg 的框架类）。
- 趋势信号：新模型/新免费工具带来的新服务切口（如 Matt Wolfe 周报里的新工具）、平台规则变化（如 YouTube 对 AI 批量内容的变现政策）。
- 反面教材：高收入截图背后的真实结构（卖课、联盟、幸存者偏差），拆给观众看也是价值。

### 3.3 避坑标准：卖课割韭菜识别信号（任一命中，条目须带警告或丢弃）

1. **收入主要来自卖课/社群**而非所教业务本身（如 AI 代理课 $5K-7K、付费社群 $99/月——Liam Ottley/Nate Herk 均有此类产品，引用其免费内容可以，但要标注利益结构）。
2. **标题金额无凭证**：Greg Isenberg 频道 51 个视频的第三方核查（2026-12-04）发现，抽查的 10 个标题金额无一能追溯到文件凭证。凡「$X/月」标题，默认按营销话术处理，除非有 Stripe/榜单验证。
3. **评论区暗号引流**：「评论 AI 发你全套流程」+ 工具联盟链接——2026-12 检索到的多条 AI 副业短视频（如房产 AI 视频 $10K/月、AI 修复视频 $12K/月）均为此套路，且伴随未授权使用他人房源照片/仿制他人频道等合规问题。
4. **只晒收入不晒成本与失败率**；用「被动收入/睡后赚钱」话术且回避每周工时。
5. **需先付费**：买课、买软件年费、买「启动包」才能开始，且退款条件苛刻。
6. **平台规则风险**：批量 AI 内容农场（YouTube 2026 年已收紧 inauthentic content 变现）、仿制他人内容、刷量——短期能赚也属高风险，标注封号/断变现风险。
7. **身份冒用**：需要租用/购买海外账号、身份、收款账户的，直接排除（合规+资金安全双杀）。

### 3.4 每条的固定输出格式（建议）

`标题（中文改写）｜来源+日期+原链接｜筐：能落地/值得学｜为什么留（一句话）｜门槛：成本/身份收款/时间｜坑（一句话）`

---

## 4. 实抓样本（2026-12-14 上午）

### 4.1 原始条目池（真实抓取，15 条）

**Product Hunt feed**（实抓 https://www.producthunt.com/feed ，时间为 published）：

| # | 条目 | 日期 | 链接 |
|---|---|---|---|
| P1 | CabinCRM — A simple CRM that lives on your Mac. Pay once | 2026-12-12 | https://www.producthunt.com/products/cabincrm |
| P2 | DocsAlot Support Widget — AI support answers from your docs, right on your website | 2026-12-11 | https://www.producthunt.com/products/docsalot-2 |
| P3 | Aucert — Expert AI agents that verify every mobile release | 2026-12-11 | https://www.producthunt.com/products/aucert |
| P4 | Free AI Mastering — AI mastering that runs in your browser | 2026-12-11 | https://www.producthunt.com/products/free-ai-mastering |
| P5 | Agent+ by Tarrasmart — Every missed chat in one inbox, plus tools to sell | 2026-12-06 | https://www.producthunt.com/products/agent-by-tarrasmart |
| P6 | ArtifactKit — One home for the artifacts you make with any AI agent | 2026-12-04 | https://www.producthunt.com/products/artifactkit |

**HN Show HN**（实抓 https://hnrss.org/show ，2026-12-13 的新帖，未过滤，points 普遍 1-2）：

| # | 条目 | 日期 | 链接 |
|---|---|---|---|
| H1 | Show HN: AI Council – Code graph and file-anchored knowledge for coding agents | 2026-12-13 | https://news.ycombinator.com/item?id=50874379 |
| H2 | Show HN: Cornell Notes from YouTube Videos | 2026-12-13 | https://news.ycombinator.com/item?id=50874266 |
| H3 | Show HN: Monoleaf – Yet Another Markdown Viewer（本地、无后端、GPL） | 2026-12-13 | https://news.ycombinator.com/item?id=50874144 |
| H4 | Show HN: Hiveit – Self-hosted product analytics (Docker, pg and ClickHouse) | 2026-12-13 | https://news.ycombinator.com/item?id=50873946 |
| H5 | Show HN: OpenNN – a C++ neural network library benchmarked against PyTorch | 2026-12-13 | https://news.ycombinator.com/item?id=50874601 |

**YouTube**（经检索核实标题与日期；RSS 条目未能用 browser.open 读出，见 §2.1）：

| # | 条目 | 日期 | 来源 |
|---|---|---|---|
| Y1 | AI News: 5 Things That Blew My Mind This Week（Nano Banana 3、Midjourney V9、Canva 免费 agent Cora 等） | 2026-12-11 | Matt Wolfe @mreflow |
| Y2 | GPT-6.3 Astra: How I'd Make Money With It（与 Alex Finn） | 2026-12-11/12 | Greg Isenberg |
| Y3 | Build a 1-Person Business with AI Agents（嘉宾称三人团队 $80M run rate，**未独立核实**） | 2026-12-09 | Greg Isenberg |
| Y4 | Voice AI is getting too good（含 AI secret shopper、摄像头维修分诊两个创业想法） | 2026-12-03 | Greg Isenberg |

**未抓到/未查证**：Reddit 当日新增（RSS 已关，未登录抓取）、Indie Hackers 当日新增（feed 403）。二手信号一条：第三方日报（radar.aibuildon.com，2026-12-14）转引 TrustMRR 称 AutoReels（AI 无脸短视频自动化）30 天收入 $20,670、Stripe 验证 $18.8K MRR——**未回原榜核对，不进今日 5 条**，仅作「收入榜单可作案例源」的例证。

### 4.2 筛出的 5 条示例（两筐）

****

1. **DocsAlot Support Widget（P2，PH 2026-12-11）**
为什么留：把「用商家自己的文档做 AI 客服挂件」做成可售卖的小服务，是国内观众能复制的切口——不需要发明产品，给本地/跨境小商家做部署+调教收服务费；启动成本近零（免费模型额度+现成 RAG 工具）。
门槛/坑：若自己做 SaaS 收海外订阅，收款（Stripe 等）是主要障碍，先卖服务、后做产品；客服答错的责任边界要写进合同。
2. **CabinCRM（P1，PH 2026-12-12）**
为什么留：「本地运行、一次性付费」的反订阅小工具正在 PH 上拿到位置——给观众一个可模仿的定价与定位样本：小而美工具不必做订阅，买断+本地隐私本身就是卖点。
门槛/坑：需要开发能力（或 AI 编程辅助）；Mac 生态受众窄，国内做同类要想清分发渠道与收款。
3. **Cornell Notes from YouTube Videos（H2，HN 2026-12-13）**
为什么留：YouTube 视频转康奈尔笔记——单功能小工具、SEO 长尾词明确、成本极低，是「一个周末能上线验证」的典型；适合讲清微工具冷启动的完整链路。
门槛/坑：HN 当日仅 1 分、0 评论，说明需求未被验证；同类免费工具多，变现靠细分人群（如留学生/考研），别指望广告。

****

4. **Build a 1-Person Business with AI Agents（Y3，Greg Isenberg 2026-12-09）**
为什么留：agent 分部门运营一人公司的组织方法论可迁移到国内做内容/服务的人；同时是绝佳的「验真教学」素材——嘉宾 $80M run rate 的说法无公开凭证，正好演示 §3.3 的标题金额核查法。
坑：数字未核实，引用时必须标注；频道描述区常带自有业务引流。
5. **AI News: 5 Things That Blew My Mind This Week（Y1，Matt Wolfe 2026-12-11）**
为什么留：本期含 Canva 免费 AI agent Cora 实测——免费设计 agent 意味着「给小商家做整套视觉物料」的服务门槛再降一档，是趋势到落地的转化点；周报形态本身也是玩法6 的对标样本。
坑：含赞助段落（Hyperagent），工具推荐要区分赞助与实测。

**落选说明（演示筛选逻辑）**：H5 OpenNN/H1 AI Council 技术含量高但与副业无关；P3 Aucert 面向移动发布团队、客单与资质门槛高；Y2 新模型赚钱讨论热度高但信息半衰期太短、易变标题党；AutoReels 收入案例诱人但二手转引未核实，按规则不进当日 5 条。

---

## 5. 待办与风险

- [] 入池前一次性解析 4 个未查证 channel_id（Greg Isenberg、Liam Ottley、Nate Herk、Sabrina Ramonov），并实测各自 UULF 去 Shorts feed。
- [] 用脚本（非 browser.open）实测 YouTube RSS、hnrss points 过滤、PH category=ai 三条管线，确认字段与去重键。
- [] Indie Hackers 403 的替代抓法（ihrss.io 或登录态）未查证；Reddit 第三方监控的价格与合规未查证。
- [] 收款路径（国内身份做海外小工具/服务的合规收款方式）是「能落地」判定的地基，需单独一篇核查，不要在视频里凭经验讲。
- 风险：YouTube UULF 等非官方 feed 约定、hnrss 社区服务、PH feed 排名语义都可能变动；管线要留兜底与失败告警，别让某天早上开天窗。
