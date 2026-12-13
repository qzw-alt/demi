# Oriental Destiny — 短视频引擎（2026-12-13）

目标: 给 `oriental-destiny.com` 灌第一批真实用户。站已建好（漏斗：免费排盘 → $29 报告 → $199 法物），缺的是流量。
前提: 伟烨已确认 **每天 2-3 条、可不出镜**。

---

## 0. 现在的真实状态（复核过，不是猜）

| 项 | 实测 |
|---|---|
| 流量 | 曝光几十/天，点击个位数 —— 等于零 |
| 页面 | 164 个 HTML，sitemap 147 条 |
| 其中 `fate-YYYY-MM-DD.html` | **83 个**（占 sitemap 一半以上），每天生成一页，约 2,094 词，相邻两页差异约 56% |
| 外链 | 0（2026-07-06 审计记录），未补 |
| GSC 授权 | ❌ 数据包的服务账号只能看 chinahospitalsguide，看不到这个域 |
| 首页 | 已经是「五行测验」+ 免费表单（不是 $199；$199 是页面下方 upsell）|
| GA4 事件 | 齐全（calculator_start / complete / email_capture / begin_checkout / purchase）|

**结论：站不缺功能，缺的是「一个能被搜索或被刷到的入口」。**

---

## 1. 三个必须先做的结构动作（不是内容）

### ① 83 个 fate 页 → noindex
没人搜 "fate 2026-10-17"。这些页占掉 sitemap 一半，稀释整站质量信号。

做法（每个 fate 页 `<head>` 里加一行，或 `_headers` 统一处理）:
```html
<meta name="robots" content="noindex,follow">
```
sitemap.xml 里同步删掉 83 条 → 147 降到 64 条真实页。

### ② GSC 授权（1 分钟，伟烨操作）
1. 打开 Google Search Console → 选 `oriental-destiny.com` 属性
2. 设置 → 用户和权限 → 添加用户
3. 填 `ga4-data@chinahospitalsguide.iam.gserviceaccount.com`，权限选「受限」

加完我就能拉这个域的 GSC + 一并做每日快照。

### ③ 修 GA ID 笔误
`feng-shui-front-door-color.html` 用的是 `G-TGBDZRZZEJ`（两个字母颠倒），正确是 `G-TBGDZRZZEJ`。

---

## 2. 视频格式（三种，全部不用出镜）

| 格式 | 时长 | 结构 | 素材 |
|---|---|---|---|
| **A. 结果揭示**（主力，占 60%）| 15-25s | 钩子（"如果你出生在…"）→ 屏幕录制排盘 → 结果卡 → 一句话结论 → "免费排盘，链接在主页" | 打开 element-calculator / instant_reading 录屏 |
| **B. 清单**（占 30%）| 20-30s | "3 个迹象说明你八字火太旺" → 逐条 + 文字卡 | 静态文字卡 + AI 配音 |
| **C. 故事**（占 10%）| 30s | "为什么你前任是 Yang Wood" → 讲一个类型 → 落到"测你自己的" | 文字卡 + 截图 |

**统一规则**
- 前 2 秒必须出现「你」或「你的出生日」——这个品类靠自我相关留人
- 结尾固定一句：`Free chart in bio`（不用口播，打字卡）
- 每条视频只指向一个页面，主页 bio 只放一个链接：免费排盘

---

## 3. 30 个现成钩子（按现有页面一一对应）

### Day Master 系列（8 条，指向 what-is-day-master / element-calculator）
1. `Your Day Master explains why you keep attracting the same person`
2. `Born on a Jia day? You're the tree that can't be moved.`
3. `If your chart is all Fire, this is why you burn out every 3 months`
4. `The 5 Day Masters and how each one handles money`
5. `Yang Wood vs Yin Wood — same element, completely different person`
6. `Why Water Day Masters ghost people (it's not what you think)`
7. `Your Day Master is the one thing Western astrology can't tell you`
8. `I read 100 charts. The Metal Day Masters all had the same problem.`

### 关系系列（8 条，指向 relationship-pattern-not-type / one-sided-relationship-bazi / bazi-compatibility-reading）
9. `There's a reason you always become the "strong one" in relationships`
10. `Your chart can show why you overgive — and it's not a personality flaw`
11. `Bazi compatibility: the one combination that always ends the same way`
12. `He wasn't avoidant. His chart had no Water.`
13. `If you're always the one texting first, check your Hour Pillar`
14. `The "capable compliment trap" — why being told you're independent hurts`
15. `Why you wait for a sign instead of asking directly (and what your chart says)`
16. `Two charts, one pattern: the couple that keeps breaking up every 6 months`

### 五行/元素系列（6 条，指向 birth-element-personality-career-guide / element-calculator）
17. `Which element are you? (60 seconds, no sign-up)`
18. `Fire people: your career problem isn't skill, it's pacing`
19. `Earth charts are the ones everyone leans on — and nobody asks about`
20. `If your element is Wood, you're built for growth and terrible at rest`
21. `The element you're missing is the thing you keep chasing in other people`
22. `5 elements, 5 ways to burn out`

### 器物/风水系列（4 条，指向 amethyst / pixiu / bagua-mirror / money-frog）
23. `What a pixiu actually does (and what it can't do)`
24. `Amethyst isn't for "calm" — here's what it's for in feng shui`
25. `Do feng shui bracelets work? An honest answer from someone who sells them`
26. `Bagua mirror: the one place you should never hang it`

### 机制/科普系列（4 条，指向 ten-gods-in-bazi / luck-cycles-da-yun / li-chun-bazi-beginning-of-spring）
27. `Your luck changes every 10 years — here's when yours flips`
28. `Ten Gods explained in 30 seconds (no jargon)`
29. `Li Chun: why Chinese astrology's year starts on Feb 4, not Jan 1`
30. `Bazi vs Western astrology — what each one can actually tell you`

---

## 4. 前 7 天排期（每天 3 条 = 21 条，正好用掉上面的 21 个）

| 天 | 早 | 中 | 晚 |
|---|---|---|---|
| D1 | #17（最普适，先跑量）| #1 | #23 |
| D2 | #3 | #9 | #27 |
| D3 | #2 | #12 | #24 |
| D4 | #4 | #13 | #28 |
| D5 | #18 | #10 | #25 |
| D6 | #5 | #14 | #29 |
| D7 | #21 | #16 | #30 |

发布时段（美东）: 早 7-9 点、午 12-14 点、晚 19-22 点。三个账号同一条内容可分别发（TikTok / Reels / Shorts）。

---

## 5. 判据（第 7 天看这三个数，不看播放量）

| 指标 | 及格线 | 含义 |
|---|---|---|
| 3 秒留存 | > 60% | 钩子是否有效 |
| 完播率 | > 25% | 内容节奏 |
| 主页点击 / 视频播放 | > 0.5% | 是否有意愿去用工具 |

**只有第三个指标能带来收入。** 播放量高但主页点击低 = 自嗨内容，换钩子。

---

## 6. 不要做的事

- ❌ 不投广告（$29 客单配 CPC 必亏）
- ❌ 不做"今天你的运势"类内容（fate 页已经是这个路子的教训：没有搜索需求）
- ❌ 不在视频里出现"治愈/诊断/心理治疗"字样（医疗宣称风险）
- ❌ 不为了发而发：3 条里至少 2 条要能落到具体页面，否则主页点了没内容可看
