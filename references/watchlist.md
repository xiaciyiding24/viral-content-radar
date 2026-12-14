# 长期监控清单与记录规范

## watchlist.json schema

```json
[
  {
    "id": "w001",
    "type": "author",
    "platform": "bilibili",
    "name": "某位UP主",
    "target": "mid:123456",
    "channel": "space-page",
    "cadence": "daily",
    "alertRules": {
      "newContent": true,
      "viewThreshold": 100000,
      "growthSpike": 3
    },
    "baseline": {
      "createdAt": "2026-12-11",
      "sampleSize": 10,
      "medianView": 42000,
      "postsPerWeek": 2,
      "mainTopics": ["AI科普", "职场"],
      "note": "首扫只建基线，第二天起才做突变判定"
    },
    "since": "2026-12-11",
    "notes": "关注的 AI 科普作者"
  }
]
```

字段说明：

- `type`：author（作者）/ keyword（关键词）/ topic（话题）/ board（榜单）。
- `target`：采集标识，作者用 `mid:` / `sec_uid:`，关键词用词本身，榜单用 URL。
- `channel`：对应 `platforms.md` 的采集通道名。
- `cadence`：daily / weekly / manual。
- `alertRules.viewThreshold`：绝对值阈值（播放/阅读/互动量，按平台口径）。
- `alertRules.growthSpike`：相对基线的倍数，数字型，便于脚本比较。
- `baseline`：首扫生成，变化检测的前提；新对象没有 baseline 时只记录不告警。

## 生成清单时的规则

- 用户口述对象时先解析成「平台 + 标识」：给了主页链接/ID 就直接用；只给昵称就先搜一次确认，搜到多个同名号时列出来让用户选。
- 一次最多登记 10 个对象，超过就分批，避免单次扫描预算失控。
- 清单里禁止出现手机号、微信号、住址等个人信息。

## 采集节奏与预算

| 类型 | 默认节奏 | 每次预算 |
|---|---|---|
| author | 每天 | 每个作者 1 次主页读取 |
| keyword / topic | 每周 | 每个词 2 页搜索 |
| board | 每周 | 1 次榜单读取 |

- 用户说「长期监控/每天盯」时：用 `schedule_create` 建定时任务，prompt 写明「按 watchlist.json 跑流程 D，写 monitor/YYYY-MM-DD.md，命中告警时跑流程 B+C 并汇报」；环境无该工具则提示用户手动触发，并在 index.md 顶部写下次扫描日期。
- 节奏随时可调：改 `cadence` 即可，不重建清单。
- 单次扫描总调用超预算时，按「告警优先级 > author > keyword > board」顺序降级跳过，并在记录里写「本次跳过 XXX」。

## 首扫建基线（必做）

1. 读取对象近 10 条作品。
2. 计算：播放中位数、发布频率（条/周）、题材分布、互动率中位数。
3. 写入 `baseline`，当次不出告警。
4. 数据不足 10 条时按实际条数记录，并在 note 写「样本不足，阈值待校准」。

## 变化检测（三类事件）

1. **新作品**：清单对象发布新内容 → 记录标题/时间/链接/早期数据（发布 2h 内的数据标「早期」）。
2. **数据突变**：播放/阅读 ≥ `viewThreshold`，或达到基线 `medianView` 的 `growthSpike` 倍 → 标「爆」，自动触发流程 B 拆解；同时看增速（发布 24h 内的比值）避免老作品误报。
3. **风格转变**：题材、结构、发布频率连续 2 期以上变化 → 写事件，说明「旧风格 vs 新风格」，并给出「是否值得跟进」判断。

去重：同一作品重复出现只在首次记录，后续只更新数据。

## 监控记录模板（monitor/YYYY-MM-DD.md）

```markdown
# 监控记录 YYYY-MM-DD
- 采样时间：HH:mm（Asia/Shanghai）
- 清单版本：watchlist.json（N 个对象，本次执行 X 个）

## 扫描概览
- 命中事件：新作品 a / 数据突变 b / 风格转变 c
- 跳过对象与原因：…

## 事件明细
### [爆] 平台-作者《标题》
- 数据：播放 X（阈值 Y，基线 Z，倍数 k），点赞 Z，发布于 T；采样 T2
- 动作：拆解卡 → 链接；出品包 → 链接（或「未复刻：原因」）

### [新] 平台-作者《标题》
- 早期数据 + 一句话内容

### [变] 平台-作者：风格转变
- 旧风格 vs 新风格，连续期数，建议

## 告警核对
- 报准了 / 报早了 / 漏报了（复盘时回填，附说明）
```

## 监控索引（monitor/index.md）

一行一条时间线：`日期 | 对象 | 事件类型 | 关键数据 | 链接`。用于跨周回顾、阈值校准与对外汇报。

## 阈值校准（每月复盘）

1. 统计近 30 天三类结果：**报准**（告警后确实成爆款）、**报早**（告警后热度回落，属误报）、**漏报**（事后发现爆款但未告警）。
2. 漏报 > 2 条：下调 `viewThreshold` 或 `growthSpike`。
3. 报早 > 报准：上调阈值，或加「发布 24h 后再判定」的冷却期。
4. 把校准结论与新旧阈值写进当月最后一条监控记录，并更新 `watchlist.json`。
