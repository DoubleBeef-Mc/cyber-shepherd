# 实验01侦察：make.fun 比赛 + Superteam Earn 赏金

查证日期：2026-12-14（页面抓取约 11:23 CST）。只读侦察，未注册、未提交、未付费。
背景：抖音视频《6个方法邪修》方法1（make.fun 争奖金）与方法2（Superteam Earn 写英文串文）的实地核实。

## A. make.fun

### 是什么、谁办的
- AI Agent 编程赏金平台：出题方发任务+奖金，参赛者用自己的 AI 编程助手（Claude Code/Codex/Cursor/Muse 等）在**被记录的会话**里构建作品，提交公开 GitHub 仓库+完整会话记录（transcript），平台沙箱自动评分/两两比较排名，按名次发奖。
- 运营方：EZO Labs Inc.，美国特拉华州公司（官网条款页，2026-12-10 更新）。注意与 makefun.ai（无关的 AI 媒体生成站）区分，官方还警告过仿冒域名 makefunai.fun。
- 形式：一个赏金=一场比赛，有明确任务、截止、奖金分配表、评分规则。类别含 Code/Games/Trading/Forecasting/Growth，还有大量「一句话」文案类小赛。
- 奖金来源与发放：奖金以 **USDC（Solana 链）**结算。多数赏金开放时全额锁进链上托管合约（escrow，代码公开 github.com/makedotfun/prize-escrow），每个赏金页可查托管账户与注资交易；少数无托管的由平台 reward wallet 支付，领奖窗口至少 7 天，逾期奖金退回出资方或顺延下一名。
- 免费参赛？**多数免费**；收费的会在页面明示报名费（如 $0.20–$1.80 的一句话小赛），报名费注入奖池。**我们只打免费的**。
- 领奖门槛：需 Solana 钱包（keypair 签名参赛、奖金打到该钱包）；领奖过自动制裁筛查；当年累计奖金达 $2,000 才需要税表（非美居民 W-8BEN）；18 岁以上；全面制裁国家/地区居民不可参加（中国不在此列）。钱包领奖需付极小网络费（约 0.0025 SOL 量级，首次含账户租金）——意味着钱包里要预先有一点点 SOL。

### 当前在进行的免费比赛（2026-12-14 11:23 CST 快照，滚动很快）
来源：make.fun 首页 Live bounties（抓取于 03:23 UTC）。

| 比赛 | 奖池 | 截止 (CST) | 要求要点 | 链接 |
|---|---|---|---|---|
| Build the best token launch radar | $1,325 | 12-14 18:00 | Node.js 22.18；做代币发射雷达工具 | make.fun 首页 |
| Make the best fishing game | $100，50 名有奖（1st $20…15–50th $1） | 12-14 20:00 | 离线浏览器钓鱼游戏，公开仓库+3-4 截图+会话记录，AI 两两比较评分 | https://make.fun/bounty/best-fishing-game-20261213-1200 |
| Make the best turn-based tactics game | $100，50 名有奖 | 12-15 00:00 | 回合制战术游戏，同上规格 | https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600 |
| Boost make.fun's newest posts on X | $100 | 12-14 04:00 已过/每日滚动新一轮 12-15 04:00 | 需公开 X 账号，转发互动类 | make.fun 首页 |
| 大量一句话文案赛（One Line 系列） | $2–$5 | 每几小时一轮 | 免费或 $0.2–0.55 报名费；只打免费的 | make.fun 首页 |
| Pump.fun Paper Sprint 交易模拟 | $2 | 6 小时一轮 | 纸面交易模拟，不押真钱 | make.fun 首页 |

Upcoming（预告）：新一轮 tactics game（12-15 00:00 开、12-16 00:00 截，$100.86）、Boost X 帖（每日滚动）。
注：游戏类赏金是**每日滚动**的（昨天 maze/roguelike，今天 fishing/tactics），错过今天不亏，明天还有同规格新题——这对我们反而友好，可以挑题、备好流水线再进。

### 参加门槛
- 注册：GitHub/Google/Apple/Discord/Solana 钱包任一登录，免费。
- 需绑定 GitHub（放公开仓库，仓库须在比赛开放后创建）+ Solana 钱包（签名+收款）。
- 作品须在比赛开放后开始的被记录 AI 会话中构建，提交时附 transcript，平台核对记录与代码一致性——**不能拿旧作品/别处代码充数**。
- 每日最多提交 10 次、总计 20 次，截止前最后一次为最终参赛（或手动选定）。
- 模型调用费用走自己账号（我们用 Muse 免费额度，边际成本≈0，但烧周额度）。

### 可信度与风险
- 正面信号：运营主体明确（特拉华公司+条款页+地址）；奖金预先链上托管且每赛可查注资交易；托管合约开源；评分规则事前公开；平台自 2026-11 起活跃，首页有连续多日的获奖名单滚动。
- 风险：
  1. **收益极薄**：$100 游戏赛 50 名分，冠军才 $20，中段 $1–2。本质是练手+碰运气，不是收入。$1,325 的 radar 赛是少数大池，但题目偏加密工具、竞争者专业。
  2. **transcript 全量提交**：提示词、工具调用、代码全部上交并可能公开，隐私政策明示收集这些——参赛会话里绝不能出现私人信息/密钥。
  3. **钱包私钥自管**：keypair 丢了奖金就没了；仿冒站钓鱼风险。
  4. **USDC 变现**：奖金是 Solana USDC，中国用户出金/合规自理，有汇率与渠道成本；小额（$1–20）可能不值得折腾，先攒着。
  5. 平台很新（约 1 个月），长期存续未查证；推荐返利机制存在（注册 $0.25、首奖 $1+10%），社区指南多带返利链接，信息有利益偏差。

## B. Superteam Earn（superteam.fun/earn）

### 平台与收款
- Solana 生态的人才/赏金市场：项目方（sponsor）发 bounty（公开竞赛，多人提交、优胜者得奖）/freelance/grant。平台不抽成。
- 收款：**Solana 钱包收 USDC**（注册 talent profile 时生成 Earn 钱包，可转出）。Superteam/Solana 官方出资的任务，获胜后需 KYC（Sumsub）+付款表，FAQ 称填表后 7 天内到账；外部 sponsor 直接打到 Earn 钱包，可能另要 KYC/发票。**无托管保证**——sponsor 不付的追索手段未查证。
- 资格：18 岁以上；许多任务限地区（按国家分会），Global 标记的全球可参加；中国用户参加 Global 任务无明示禁止（未查证到针对中国的排除条款），但需能正常使用 X 等海外平台发帖。
- **AI 红线**：任务分 HUMAN_ONLY / AGENT_ALLOWED / AGENT_ONLY。当前开放的内容类任务基本全是 HUMAN_ONLY，部分明文「AI-generated entries will be disqualified」。合规姿势只能是：Muse 起草辅助、真人改写、真人账号发布提交；纯 AI 代写被查出取消资格。这一点与视频里「Muse 写完我来发」的打法有冲突，必须打折执行。

### 当前开放的内容类任务（适合英文串文、中国用户可参加）
| 任务 | 奖池/名额 | 截止 | 要求 | 竞争信号 |
|---|---|---|---|---|
| Create & Earn with Transit（Transit Finance） | 1,000 USDC / 30 名 | 12-28（第三方榜单） | X 帖/串文/视频介绍跨链交易聚合器，必含 0.3% 低费+多链两点，含 Solana 内容，关注并 @TransitFinance | 30 个名额是当前最宽的；评分 50% 团队评审+50% 浏览互动——新 X 号互动分吃亏 |
| Write the Best X Thread About Corium | 350 USDC / 3 名（200/100/50） | 12-14 23:59 CET（今晚） | X 串文介绍 Solana 发币/交易 App，注册 corium.so、关注@、引用转发 | 已 339 份提交；明文 AI 作品取消资格；**今晚截止，来不及且不值得** |
| Create an Engaging X Thread Introducing Anna AI Messenger | 250 USDC | 12-14 22:59 UTC（今晚） | X 串文介绍 Anna | 已约 1,234–1,301 份提交，卷到离谱；**跳过** |
| Tweet & Roast-a-Github-Repo（Burnie AI） | 250 USDC（125/75/50） | 未查证（12-14 刚发布） | X 上 @Burnieio 吐槽 GitHub 仓库+@被吐槽者，注册等空投 | 刚发布、提交数未查证；玩法轻，但带空投引流性质 |
| The Raenest Global Bounty | 13,000 USDC | 已于 12-13 截止 | 写作/视频/动画三轨 | 已关闭，仅作量级参考：大池任务存在但周期短 |

链接：Transit https://superteam.fun/earn/listing/create-and-earn-with-transit-share-your-trading-experience ；Corium https://superteam.fun/earn/listing/write-the-best-x-thread-or-article-about-corium ；Burnie https://superteam.fun/earn/listing/tweet-and-roast-a-github-repo-earn-airdrops-2

### 竞争程度信号
- 小池串文赛（250–350 USDC、3 个名额）提交量 339–1,301 份，期望值被稀释到每份 <1 USDC，且大量参赛者是专业刷赏金的英文母语/印度/尼日利亚创作者。
- 评分普遍含「真实互动/浏览量」权重，新号、无粉丝的 X 账号结构性劣势。
- 名额多的（30 名）或刚发布的任务，相对没那么卷。

## 结论：先试哪 2–3 个

1. **make.fun 每日 $100 游戏赛（免费、50 名有奖）——首选试水。**
   投入：Muse 做一个完整浏览器小游戏约 1–2 小时额度；用户只需注册+绑 GitHub/钱包、确认提交。产出：进前 50 名就有 $1–20，进前 5 有 $3–20；就算 0 奖，作品本身就是赛博牧羊人的实测素材。每日滚动，可连打几天验证「AI 做游戏参赛」流水线是否成立。注意 transcript 隐私与钱包私钥保管。
2. **Superteam Transit 任务（1,000 USDC/30 名，12-28 截止）——值得认真做一次。**
   投入：Muse 起草英文串文+配图、用户真人改写后用自己的 X 号发布并提交，约半天。产出：30 个名额、时间充裕，是当前期望值最高的内容任务；但 50% 互动分对新号不利，现实预期是「练流程+碰运气」，中奖金额分布未查证（奖金表是图片）。
3. **make.fun 一句话文案免费赛——零成本顺手。**
   投入：几分钟一条。产出：$2 级别，纯当验证领奖全流程（钱包到账、筛查、出金）通不通的探针。先用它把「真金到账」验证了，再决定要不要加大投入。

**明确跳过**：Corium/Anna（今晚截止+数百上千提交+AI 取消资格条款）；一切收费报名赛；Superteam 上要求真金交易/押注的任务。
**前置条件（用户真人步骤）**：Solana 钱包（两个平台通用）、make.fun 账号绑 GitHub、Superteam talent profile、一个能发帖的 X 账号。USDC 出金渠道先想好，否则奖金只是链上数字。

## 来源（2026-12-14 查证）
- make.fun 首页 Live bounties https://make.fun/?tab=new
- make.fun 钓鱼游戏赛页 https://make.fun/bounty/best-fishing-game-20261213-1200 ；战术游戏赛页 https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600
- make.fun 条款 https://make.fun/terms ；llms.txt https://make.fun/llms.txt
- 社区指南（带返利链接，利益相关，仅作流程参考）：github.com/kawaka9099-hash/makefun-guide、github.com/hoddlr/getting-started-with-makefun
- Superteam Earn 任务页：Transit/Corium/Burnie（链接见上表）
- 第三方榜单（提交数/截止交叉验证）：nexusol.app/app/earn/bounties、blockchainiq.co/x402/bounties、agentics.page
- Superteam 收款/KYC 说明：solanacompass.com/projects/superteam（引 Earn FAQ）
