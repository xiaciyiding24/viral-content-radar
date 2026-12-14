# 平台采集通道、口径与降级策略

梯队：A = 专用工具直采；B = 公开热榜/搜索页可读；C = 网页可搜但受限（反爬/登录墙）；D = 无公开入口，人工录入。

## 通用采集纪律

- 采集前记录元数据：平台 / 入口 URL / 排序参数 / 页码 / 是否登录态 / 采样时间（Asia/Shanghai）。
- 单平台候选 ≤ 3 页；单条内容核对 ≤ 6 次调用；按梯队顺序推进，A 梯队先跑。
- 遇登录墙、验证码、403/429：立即降级，不重试硬闯、不换 UA 绕行。
- 评论采样只取公开可见内容，引用时昵称打码，只保留「平台 + 点赞数 + 时间」。
- 同一内容跨平台只建一条主条目，其余标「同源分发」。

## 工具缺失时的降级矩阵

环境里没有下列工具时按此顺序替换，不要停在「没有工具」：

| 需要的工具 | 首选 | 降级 1 | 降级 2 |
|---|---|---|---|
| bili_search | 官方搜索接口 | 页面搜索 `search.bilibili.com/all?keyword=` | `web_search site:bilibili.com <关键词>` |
| bili_subtitle / bili_comments | 专用接口 | 页面抓简介与置顶评论 | 只读标题+封面，标注「未核正文」 |
| douyin_search / douyin_read_comments | 专用接口 | `www.douyin.com/search/<关键词>` | `web_search「抖音 <关键词> 热榜」` 取公开快照 |
| 页面读取 read_page | 直读 | 抓取工具 | `web_search` + `site:` 限定取摘要，标注「仅摘要」 |
| 收藏/榜单存档 | 官方榜单页 | Wayback/存档站 | `web_search「<平台> 年度 榜单 盘点」` |
| schedule_create | 定时任务 | 提示用户手动触发 | 在 index.md 顶部写「下次扫描日期」 |

## A 梯队（优先用，数据最全）

### B站
- 搜索：`bili_search`（keyword，order=pubdate 抓新 / click 抓热 / totalrank 综合，num=20-50）
- 核对正文：`bili_subtitle` 字幕原文、`bili_frames` 抽帧看画面、`bili_cover` 封面风格
- 受众采样：`bili_comments`（热门评论 + 点赞数）
- 热榜：`read_page https://www.bilibili.com/v/popular/rank/all`、每周必看 `https://www.bilibili.com/v/popular/weekly`
- 作者监控：`https://space.bilibili.com/<mid>/video`

### 抖音
- 搜索：`douyin_search`（query）；详情：`douyin_open_video`（index 或 url）
- 受众采样：`douyin_read_comments`
- 热榜降级：`read_page https://www.douyin.com/hot`；不可读时 `web_search「抖音热榜 今日」` 取快照并标注来源
- 作者监控：登录态可用时走主页，否则降级 `web_search site:douyin.com <作者名>`

## B 梯队（热榜 + 搜索可读）

### 微博
- 热搜：`read_page https://s.weibo.com/top/summary`（含热度值；近年常跳登录墙，被拒就降级 `web_search「微博热搜」` 快照 + 热搜存档站，标注「快照」）
- 检索：`read_page https://s.weibo.com/weibo?q=<关键词>`；需登录时降级 `web_search site:weibo.com`
- 受众采样：热搜词条下热门微博的公开评论摘录
- 历史窗：热搜存档站快照 + `web_search「微博 年度热搜 盘点」`

### 知乎
- 热榜：`read_page https://www.zhihu.com/billboard`（50 条含热度）
- 检索：`web_search site:zhihu.com <关键词>`，回答正文被截断时标「降级」
- 受众采样：回答评论区公开可见部分

### 今日头条
- 热榜：`read_page https://www.toutiao.com/hot-event/hot-board/?origin=toutiao_pc`
- 检索：`web_search site:toutiao.com <关键词>`
- 趋势窗：巨量算数 `https://trendinsight.oceanengine.com`（登录墙则降级公开引用）

### 西瓜视频
- 搜索：`read_page https://www.ixigua.com/search/<关键词>`；榜单降级 `web_search`
- 与抖音热榜交叉验证（同属字节系，趋势迁移快，可作迁移测试的加分证据）

## C 梯队（可搜但受限，注意降级声明）

### 微信公众号
- 搜索：`web_search site:mp.weixin.qq.com <关键词>`（首选）；或请用户粘贴链接后读正文
- 注意：搜狗微信搜索（weixin.sogou.com）已基本失效，不要再当主通道；偶发可读时也只能当补充
- 降级：新榜 `https://www.newrank.cn` 公开榜单页 + `web_search「微信公众号 榜单 <领域>」`
- 阅读数：无公开数据时只能引用新榜/清博等第三方或用户截图，必须标「来源：第三方」
- 趋势窗：新榜 `https://www.newrank.cn`、清博、微信指数（用户手机端截图投喂）

### 快手
- 搜索：`read_page https://www.kuaishou.com/search/video?searchKey=<关键词>`（登录墙则 `web_search site:kuaishou.com`）
- 热榜：快手热榜页；不可得时 `web_search「快手热榜」`

### 小红书
- 搜索：`web_search site:xiaohongshu.com <关键词>`（站内搜索需登录，不硬闯）
- 详情：用户投喂链接后读正文
- 数据站：千瓜、新红（部分免费页）；官方月度趋势报告用 `web_search` 找发布页
- 量级口径：笔记多为「点赞/收藏」而非播放，评分时用点赞+收藏合计做互动量

### 美篇
- 搜索：`read_page https://www.meipian.cn/search?q=<关键词>`；结构变化时 `web_search site:meipian.cn`
- 热文：首页推荐流

### 百家号
- 搜索：`web_search site:baijiahao.baidu.com <关键词>`
- 热榜：首页推荐不可读时降级 `web_search「百家号 热榜」`

### 贴吧
- 搜索：`read_page https://tieba.baidu.com/f/search/res?kw=<关键词>`
- 热榜：`read_page https://tieba.baidu.com/hottopic`

## D 梯队（无公开入口，人工录入）

### 微信视频号
- 无公开网页搜索。流程：请用户从微信「视频号-搜索」截图或分享链接投喂；给了链接先尝试读取，失败则请用户截图。
- 录入字段：平台 / 作者 / 标题 / 点赞 / 评论 / 转发 / 发布时间 / 一句话内容 / 来源（截图时间）。
- 趋势降级：用「视频号 年度报告 / 官方榜单」类公开报道补齐。

## 指标口径对照（防止跨平台横比）

| 平台 | 主指标 | 口径说明 |
|---|---|---|
| B站 | 播放量（VV） | 播放次数，非人数；点赞率 ≈ 点赞/播放 |
| 抖音 | 播放量 | 播放次数；完播率与转发率更关键 |
| 西瓜 | 播放量 | 同字节系，可与抖音交叉但不与图文横比 |
| 小红书 | 点赞 + 收藏 | 无公开阅读数，互动量为准 |
| 微博 | 热度值 / 转评赞 | 热搜热度是加权值，不能当阅读量 |
| 知乎 | 热度 / 赞同 | 热榜热度为排序值，非阅读 |
| 公众号 | 阅读数（第三方） | 仅第三方榜单或截图，标来源 |
| 快手 | 播放量 | 同短视频口径 |
| 头条/百家 | 阅读量 | 推荐流分发，受推荐权重影响大 |
| 视频号 | 点赞/转发（截图） | 人工录入，可信度最低，需标注 |

短视频类互动率经验基准（仅供参考，非实测，报告里不得当结论引用）：点赞/播放 3%-8% 为健康，评论/播放 0.3%-1%，转发/点赞 ≥ 5% 说明有社交货币。

## 趋势数据站（一个月以上时间窗的 backbone）

| 站点 | 用途 | 访问方式 |
|---|---|---|
| 新榜 newrank.cn | 公众号/视频号/抖音/快手榜单与历史存档 | 直读，需登录则降级榜单报道 |
| 巨量算数 trendinsight.oceanengine.com | 抖音/头条关键词热度曲线 | 登录墙 → 公开引用 |
| 百度指数 index.baidu.com | 全网搜索趋势 | 登录墙 → 公开引用 |
| 微信指数 | 微信生态热度 | 用户截图投喂 |
| 千瓜 / 新红 | 小红书笔记与达人数 | 部分免费页，其余降级 |
| 飞瓜 / 蝉妈妈 | 抖音、快手带货与内容榜 | 登录墙 → 公开榜单报道 |
| B站排行榜 / 每周必看 / 入站必刷 | B站官方存档 | 直读 |
| 微博热搜存档站 | 历史热搜 | 直读或 web_search |
| 各平台年度报告（B站百大、微博之夜、知乎年度问答等） | 一年窗趋势锚点 | web_search |

## 通道存活复核（每月首扫必做）

平台入口会变（登录墙收紧、页面改版、站点关停）。每月第一次扫描时，对本月要用的关键入口各抽测 1 次：

1. 抽测清单：B站热榜、知乎热榜、头条热榜、微博热搜、西瓜搜索、贴吧热榜 + 本月涉及的 C 梯队入口。
2. 同一入口连续 2 次（跨两次任务）失败 → 把该平台主通道正式改为降级通道，直接更新本文件，不让失效 URL 留在主路径。
3. 复核结果写一行进当月第一份扫描报告的「覆盖率与降级声明」：哪个入口被降级、什么时候、替代通道是什么。

## 用户增补平台登记区

探测可行后按表格追加，勿改主流程：

| 平台 | 采集通道 | 梯队 | 备注 |
|---|---|---|---|
| （示例）即刻 | `web_search site:okjike.com` | C | 搜摘要，详情需登录 |
