# 实验02：好价线报 + 海外副业筛选 信息源侦察

查证日期：2026-12-14。详细手册见子文件：
- [02a 国内好价线报源](02a-deals-sources.md)
- [02b 海外副业筛选源](02b-sidehustle-sources.md)

## A. 好价线报推荐组合（每3小时扫描）
1. **线报酷开放 API**（主扫描）：`new.xianbao.fun/api/v1/feed` 免登录免密钥、结构化 price 字段，已聚合微博/好单/豆瓣/值得买/慢慢买。⚠️ feed 只保留最新20条（约15分钟），3小时扫 feed 会漏绝大部分——必须用 articles 时间分页 / search 关键词+价格区间 / rank 三小时榜。
2. **SMZDM via RSSHub**（精选层）：`/smzdm/ranking/pinlei/11/3` 三小时榜与扫描周期对齐 + 刚需词订阅；建议自建 RSSHub。实测 m.smzdm.com/youhui/ 免登录、分钟级更新、标题自带价格条件。
3. **慢慢买 MCP searchZheKou**（核价层）：命中后查参考好价，需自备 Key。
4. **Telegram @lycorisstore via RSSHub**（可选）：活跃度未查证，接入前验活。

过滤要点：纸巾须解析包数/抽数换算单价（元/100抽）；倒卖毛利在线报源算不出（无转卖价），只能候选召回；条件价（弹券/首购/88VIP）降权标注。京东/拼多多百亿补贴无个人公开聚合源，靠爆料间接覆盖。

## B. 海外副业筛选
- **Reddit RSS 已于2026-11-13全面关闭**，不能进每日管线，降级每周人工巡看。基线：42%收入帖发帖者30天内放弃且收入$0。
- **每日自动源 = YouTube 频道RSS + Product Hunt feed + HN Show（加points过滤）**；Indie Hackers RSS 未查证（403）。
- 频道池先6个：Matt Wolfe（channel_id已查证）、Greg Isenberg、Nate Herk、Sabrina Ramonov、Liam Ottley、Side Hustle Nation（部分ID待解析，子文件有方法）。
- 筛选五关：成本/身份收款/时间/技能/可验证性；7条卖课识别信号见子文件。

### 实抓15条筛出5条示例（2026-12-14）
能落地：DocsAlot Support Widget（PH 12-11，文档型AI客服挂件卖部署服务）、CabinCRM（PH 12-12，反订阅小工具样本）、Cornell Notes from YouTube（HN 12-13，微工具SEO长尾，需求未验证）。
值得学：Greg Isenberg《Build a 1-Person Business with AI Agents》（12-09，方法论可迁移、金额说法无凭证正好验真）、Matt Wolfe周报（12-11，趋势→服务切口，含赞助需区分）。

## 下一步
解析4个YouTube channel_id并脚本实测三条管线；核查国内身份海外收款路径（能落地判定地基）；线报酷改用时间分页接口实测漏报率。
