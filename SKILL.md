---
name: summarize
version: 1.3.0
description: |
  Summarize a web article, blog post, newsletter, HN thread, tweet, or any other
  long-form content the user shares a link to. Produces a structured Chinese
  Markdown summary with: (1) 基本信息 table, (2) core takeaway / thesis, (3)
  sectioned body with tables & blockquotes, (4) 值得关注的信息 — non-obvious
  meta-observations the reader would miss, (5) optional follow-up directions.
  Triggers on: "总结这个链接", "summarize this", "提炼一下", "这篇文章讲什么",
  "TL;DR + 重点", or any user request to extract structured insights from a URL.
  Skip when: the user just wants a one-liner, the content is already short
  (<300 words), or they want verbatim translation rather than synthesis.
  自动检测 digest / 周刊 / newsletter 类源材料，切换到链接增强模式，
  强制附加每条原文链接方便展开阅读。
  对 Hacker News / Reddit 类讨论线程，优先走 Algolia / .json API
  （curl HTML 在 iSH 出站经常被 GFW 墙，browser_use WebKit 偶发 about:blank）。
  对 podcast URL（Apple Podcasts / Spotify share / 小宇宙），先走 iTunes Lookup
  API 拿节目元数据 + show notes，避开 WebKit 区域锁定的网页播放器。
---

# Summarize

> 把任意长度的网页/文章/线程，**重写**成结构化、有信息密度的中文摘要。
> 目标：让读者**3 分钟内抓住核心论点 + 5 分钟内捕捉到非显然信号**。

## Core Principle

> **忠实转述 + 元观察 (faithful paraphrase + meta-observation)**

- **不是翻译**：不照搬原文段落，而是用你自己的话重新组织
- **不是 TL;DR**：不只是压缩，要**抽取结构**（论点的支撑点、对比、因果、趋势）
- **必须包含元观察**：在末尾"值得关注的信息"里点出**读者容易忽略的信号**——矛盾、隐藏背景、跨篇联系、评估局限

## Five-Section Template

每篇总结都按这个结构组织（章节可合并，但**基本信息和值得关注的信息**两段不能省）：

### § 1. 基本信息（必含）

一张 Markdown 表，至少覆盖：标题、作者/来源、发布日期、上下文背景、字数/规模/分数（如适用）。

```markdown
| 项目 | 内容 |
|------|------|
| **标题** | ... |
| **作者** | ... |
| **来源** | ... |
| **发布日期** | ... |
| **背景** | ... |
```

### § 2. 核心结论 / 核心问题

1-2 段，开门见山。
- **新闻/分析类**：用一段话讲清**作者的核心论点** + 关键数据
- **教程/资讯类**：列出**文章覆盖的几大主题**
- **争议/讨论类**：讲清**争议焦点** + 各方立场

### § 3. 章节式正文

按文章的**真实结构**或**主题聚类**拆成 3-8 个小节。
- 复杂对比 → 用**表格**
- 金句/作者原话 → 用 **blockquote**（控制在 1-2 句，超过就用转述）
- 步骤/列表 → 用 **ordered/unordered list**
- 同一主题下的多要点 → 用 **子标题（#### 三级）**

### § 4. 值得关注的信息（必含，**这是 skill 的灵魂**）

挑出 3-7 条**非显然信号**，类型包括：

| 类型 | 含义 | 触发场景 |
|------|------|---------|
| **隐藏背景** | 文章没明说但有上下文的真相 | "Animats 调侃作者会被 HFT 挖走" + "throwaw12 立即确认他在 Jane Street" |
| **跨篇联系** | 跟其他事件/文章/趋势的关联 | "iOS 27 反向 iOS 26：克制化趋势" |
| **内部矛盾** | 文章自己/评论里出现的不一致 | "AI 写文章 + AI 评文章 + 0 个 sources" |
| **被忽略的细节** | 数据/事实/限制 | "价格差异 1/200" |
| **评估局限** | 评测/统计方法的问题 | "4 个 prompt、1 个裁判、0 sources" |
| **文化/行业信号** | 折射出的更大趋势 | "FPGA + KAN → HFT 真实需求" |

每条**点到为止**（1-3 行），不要展开成长段落。

### § 5. 可选深入分析（收尾必加）

用 `需要我深入分析某个角度吗？比如：- xxx - yyy - zzz` 的格式，给读者 **3-4 个延伸方向**。
- **目的**：让对话自然延续，让用户知道接下来可以问什么
- **方向选择原则**：覆盖不同切面（技术 / 商业 / 历史 / 比较），不是同一维度的变体

## Visual Hierarchy Rules

- **多级标题**：用 `##`（一级） / `###`（二级） / `####`（三级），不要混用
- **Emoji 仅用于一级章节图标**（📋 🎯 📝 💡 🤔 📊），不要每行都加
- **表格列宽**：保持列内简洁，关键信息用 `**bold**` 强调
- **代码块/数字**：长数字、模型名、API 名称用 backticks
- **强调词**：避免对形容词加粗，**只对"具体数据/专有名词"加粗**

## Tone & Length

- **语气**：专业、克制、信息密度优先；**不要用"哇！"、"简直"、感叹号"！"等情绪词**
- **长度**：400-1500 字（中文）— 短于 400 意味着没抽出结构，长于 1500 意味着没压缩
- **句式**：陈述句为主，**不要"也许""可能""大概"模糊词**（除非原文有不确定性）
- **用词**：避免"非常""极其""相当"等空副词；用具体数字或对比替代

## Source Fidelity Rules

| 情况 | 处理方式 |
|------|---------|
| **作者原话是金句** | 1-2 句 blockquote 引用，标注归属 |
| **作者段落较长** | 转述+压缩，**不复制**超过 2 句 |
| **数据/数字/参数** | 全部保留，逐字精确 |
| **多个数据形成对比** | **用表格呈现**（不要堆 bullet）|
| **源材料含方法学缺陷** | 在"值得关注的信息"里点出（不要在正文里反驳作者）|

## Anti-Patterns（不要犯）

❌ **不要用 5 个字标题**（"AI 很不错" / "Worth Reading"）—— 必须信息密度
❌ **不要逐段翻译** —— 失去结构、变成机翻
❌ **不要加你的主观判断**（"我不喜欢这篇文章"）—— 读者要的是事实提炼，不是你的评价
❌ **不要忽略元观察** —— 这是 skill 的灵魂，没有 § 4 段等于没完成任务
❌ **不要无限延伸** —— § 5 给方向但不在本轮展开，让用户主动选择
❌ **不要把"待分析方向"塞进"值得关注的信号"** —— 两者职责不同

## Output Format (Skeleton)

```markdown
## 📋 基本信息

| 项目 | 内容 |
|------|------|
| ... | ... |

---

## 🎯 核心结论

> 1-2 段核心论点（用 blockquote 引出最重要的一句）

---

## 📝 章节式正文

### 主题一
...

### 主题二
| 对比 | A | B |
|------|---|---|
| ... | ... | ... |

> 关键金句（block-quote）

---

## 💡 值得关注的信息

1. **隐藏背景**：...
2. **跨篇联系**：...
3. **内部矛盾**：...
4. **被忽略的细节**：...
5. **评估局限**：...

---

需要我深入分析某个角度吗？比如：
- ...
- ...
- ...
```

## Quick Examples

**✅ 好的摘要**（具备结构 + 元观察）：
> § 1 表 5 行 + § 2 核心论点 + § 3 三大主题表格 + § 4 五条信号 + § 5 三个方向

**❌ 不合格的摘要**：
> "这篇文章讲的是 X，主要观点是 Y，作者认为 Z..."（无结构、无元观察、无方向）

## Workflow

1. **抓取**：`browser_use navigate` → `wait_for_dom_stable` → 必要时 `scroll` / `screenshot`
   - 若浏览器被防爬/付费墙，备用 `curl` + 解析
   - **HN / Reddit 链接 → 切到 Discussion Thread Mode**（Algolia / .json API），不要走 HTML 抓取
   - **Apple Podcasts / 播客分享链接 → 切到 Podcast Source Mode**（iTunes Lookup API），不要尝试在 WebKit 播音频
   - **News digest / 周报 / 月报** → 切到 Digest Mode
   - 若内容很短（< 300 字），仍跑模板但压缩正文
2. **读全文**：用 `get_readable` 或 `get_text` 提取内容，**不要只读开头**
3. **判断内容类型 → 选模式**：
   - **digest / 周刊 / newsletter**：扫 H2/H3 数量 + outbound 链接数 → 切到 Digest Mode
   - **讨论线程（HN / Reddit / X）**：评论嵌套树 → 切到 Discussion Thread Mode
   - **播客单期节目**：URL 含 `podcasts.apple.com/*/id\d+\?i=\d+` → 切到 Podcast Source Mode
   - **普通文章 / 教程 / 新闻**：默认模式，跳到 step 5
4. **识别结构**：先扫一遍标出 H1/H2/H3，**保留作者原有结构意图**
5. **提炼主题**：用你自己的话写下 3-8 个主题，写成章节标题
6. **填充五段**：按模板输出
7. **元观察验证**：回头看 § 4，**至少 3 条不能是文章里直接说的**——必须是 reader-must-infer 信号
8. **方向收尾**：3-4 个不同切面的深入方向

## Digest / Newsletter Mode（聚合型内容扩展）

> 当**被总结的对象本身就是一份目录清单**（周刊、月报、newsletter、技术 digest、榜单），摘要必须附加每条原始链接，否则读者无法展开阅读。**链接缺失 = 任务失败**。

### 触发条件（满足任一即可）

| 信号 | 示例 |
|------|------|
| 标题含「周刊 / 周报 / 月报 / monthly / weekly / digest / newsletter / issue / 期」 | 阮一峰科技爱好者周刊、TLDR Newsletter、ByteByteGo Weekly |
| 页面有 6+ 个并列小节，每节是独立条目 + 简短描述 | 月度精选、推荐榜单 |
| 单页 outbound 链接 ≥ 10 个 | Hacker News Best、GitHub Trending 汇总 |
| 作者身份是 curator / editor（信息搬运者） | 阮一峰、Ben Thompson、Simon Willison |

### 链接提取

```js
// 页面已加载完成后，用 execute_js 批量抓链接
const anchors = Array.from(document.querySelectorAll(
  'article a, .entry-content a, main a, div#main-content a, div.post-content a'
));
return anchors.map(a => ({
  text: (a.innerText || '').trim().slice(0, 120),
  href: a.href
}));
```

SPA / 单页应用结构不规则时，备用方案：
- `get_backbone max_depth=3` 拿 DOM 结构
- 按 H2/H3 锚点把 anchor 列表分段配对

### 输出模板（digest 变体）

**§ 1 基本信息**：补一行「周刊主页 / 投稿入口 / 联系 / 订阅 RSS」

**§ 3 章节式正文** —— 每个并列板块用表格强制附链接：

```markdown
### 板块名（10 条）

| # | 标题 | 链接 |
|---|------|------|
| 1 | xxx | [原文](https://...) |
| 2 | yyy | [@xxx 投稿](https://github.com/...) ｜[原文](https://...) |
```

**头条长文**（如 rsync 争论、AI 客服漏洞）不强行表格化，仍用 § 章节式正文，但**每个核心论据后附 source link**。

### Anti-Patterns（digest 专属）

❌ 不要把所有链接堆在文末「参考资料」——读者要的是**就地展开**，不是二次跳转  
❌ 不要省略板块名——保留作者原有结构意图（「工具 / AI 相关 / 资源 / 文章 / 言论」等）  
❌ 不要只给标题不给链接——digest 模式下**链接是核心价值**，缺失 = 任务失败  
❌ 不要把投稿 issue 链接当成原文链接——除非作者本人在 issue 内写完整内容，否则要标注「投稿来源」  
❌ 不要给同一篇文章重复两遍链接——一次表格里给一次即可

### 与默认模式的差异

| 维度 | 默认模式 | Digest 模式 |
|------|---------|------------|
| 元观察重点 | 论点 + 隐藏背景 | 跨篇联系 + 板块结构信号 |
| 表格使用 | 对比类内容 | **每个并列板块** |
| 链接密度 | 偶尔引用 | **强制每条附链接** |
| 长度 | 400-1500 字 | 800-2000 字（链接占空间） |

---

## Discussion Thread Mode（HN / Reddit / X 类讨论线程）

> 当 URL 指向一个**带嵌套评论的讨论线程**时，默认按本节抓取 + 组织。
> 核心变化：① 抓取阶段用 API 替代 HTML 解析；② 章节式正文按**立场聚类**而非按文章结构。

### 抓取优先级（按可用性降序）

| # | 方案 | 命令 / 端点 | 适用 | 已知问题 |
|---|------|------------|------|----------|
| 1 | **Algolia API** | `curl -sL https://hn.algolia.com/api/v1/items/<id>` | **HN 首选** | 评论发布后前几小时 `points=null` |
| 2 | **Reddit .json** | `curl -sL https://www.reddit.com/r/<sub>/comments/<id>/.json -A "Mozilla/5.0"` | **Reddit 首选** | 触发 anti-bot 时返回 403，需加 UA |
| 3 | `browser_use` | navigate + wait_for_dom_stable + get_readable | X / Twitter / 无 API 平台 | iSH WebKit 偶发 about:blank 重置 |
| 4 | `curl` HTML | `curl -sL <url> -A "..."` | **fallback**，国内镜像可用时 | iSH 出站到 HN/Wiki/Google 被 GFW 墙 |

**经验**：iSH shell 出站到 `news.ycombinator.com` / `en.wikipedia.org` / `www.google.com` / `*.twitter.com` 全部被 GFW 在 TCP 层 RST，**curl 直接 EXIT 28**。`browser_use` WebKit 偶发"navigate 报成功但 `document.body.innerText.length=0`"的 about:blank 重置——此时**退到 Algolia / Reddit .json API**。Algolia 域名（`hn.algolia.com`）未被墙，是 HN 抓取最稳链路。

### Algolia JSON 结构

```json
{
  "id": 48668199,
  "type": "story",
  "title": "Ask HN: Where is our profession (programmer) going?",
  "author": "syntaxbush",
  "points": 63,
  "created_at": "2026-06-25T02:41:47.000Z",
  "created_at_i": 1782355307,
  "text": "<p>...</p>",          // 含 HTML 标签 + 实体
  "children": [                  // 递归嵌套，整棵树都在一份 JSON 里
    { "id": ..., "author": ..., "text": ..., "points": ..., "children": [...] }
  ]
}
```

### 清洗 + 扁平化（Python，已实测）

```python
import json, re
from html import unescape

def clean(s):
    if not s: return ''
    s = re.sub(r'<[^>]+>', '', s)
    s = unescape(s)
    return re.sub(r'\s+', ' ', s).strip()

def flatten(node, depth=0, out=None):
    out.append({
        'id': node['id'], 'author': node.get('author', '[deleted]'),
        'points': node.get('points'), 'depth': depth,
        'reply_count': len(node.get('children', [])),
        'text': clean(node.get('text') or ''),
        'created': node.get('created_at', ''),
    })
    for c in node.get('children', []):
        flatten(c, depth+1, out)
    return out

data = json.loads(open('/tmp/hn.json').read())
all_comments = flatten(data)
```

### 章节组织（取代默认模式）

讨论线程**不按作者结构拆**，而是按**立场聚类**成 3-6 个派别：

1. **拉平 + 排序**：先按 `depth ≤ 1` 过滤顶层评论，再按 `len(text)` 降序拿前 10–12 条长评论 + 按 `reply_count` 降序拿前 5 条高互动评论
2. **聚类成派**：人工（或让 LLM）把评论归到 3–6 个立场簇，例如：
   - 「认同 OP / 描述现象」
   - 「反对 OP 前提 / 提供对照」
   - 「长期预测 - 替代论」
   - 「长期预测 - 重组论」
   - 「哲学/方法论反驳」
3. **§ 3 用表格呈现「立场矩阵」**（不堆 bullet）：
   ```markdown
   | 立场 | 代表评论者 | 核心论据 |
   |------|-----------|---------|
   | **会消失，类似 "Computer"** | linzhangrun、entropyneur | "Computer" 1950 年代是职位，15 年消失 |
   | **会重组，不会消失** | fibonachos、fullstackchris | 写代码从来不是难点，**理解问题 + 设计解法**才是 |
   ```
4. **金句必须 blockquote**：讨论帖的金句密度比文章高得多（1979 IBM 原则、WYSIWYG 类比都是单句精辟），用 `>` 引出 + 标归属
5. **元观察专属信号**（讨论帖专属 § 4 类型）：
   - **「OP 立场偏差」**：OP 自己是不是当事人/既得利益者/已离场者
   - **「投票数据缺失」**：Algolia 早期 `points=null`，要标注"评分系统数据缺失"
   - **「历史先例被低估」**：评论里出现的类比（WYSIWYG / Computer 职位 / 制造业）哪些被作者忽视了
   - **「软广识别」**：评论里推销自家产品的厂商声音（如 AINAScan / YC 公司 founder）需要明示
   - **「金句归属」**：一条 30 年前的原则（1979 IBM）被某评论者引用，**追源**比当金句重要

### Reddit / X 适配

| 平台 | 端点 | 备注 |
|------|------|------|
| **Reddit** | `https://www.reddit.com/r/<sub>/comments/<id>/.json` | 返回 `[post, comments]` 两层 list；comments 用 `data.children` 嵌套 `more` 占位符要二次 lazy-load |
| **X / Twitter** | ❌ 公开 API 已死 | 只能 `browser_use` + 截图 + 手动识别；长 thread 用 `scroll_and_collect` |
| **Lobsters** | `https://lobste.rs/r/<id>.json` | 类似 HN Algolia，但结构更扁 |
| **Slashdot** | 无公开 API | 必须 browser_use 或 curl HTML |

### Anti-Patterns（讨论帖专属）

❌ **不要逐条翻译评论** —— 必须**聚类成派别**才能体现立场光谱  
❌ **不要只列 top-voted 评论** —— HN 高赞评论常被讽刺/段子占满，**实质立场在低赞长评里**  
❌ **不要忽略子线程** —— depth ≥2 的回复往往反驳顶层立场，最有意思的反驳在此  
❌ **不要把厂商软广当独立观察** —— AINAScan / YC founder 类的评论要标注「厂商声音」  
❌ **不要假设 points 字段可信** —— 发布后 2-4 小时内为 `null`，要明示「评分数据缺失」  

---

## Podcast Source Mode（Apple Podcasts / 小宇宙 / Spotify share link）

> 当 URL 指向**单期播客节目**（而非节目主页 / 个人主页 / 评论线程），默认按本节抓取 + 组织。
> 核心约束：**网页播放器被区域锁定 + 无 transcript API**——只能拿到**元数据 + show notes**，不能拿到谈话内容。摘要必须明示这一局限。

### 抓取优先级（按可用性降序）

| # | 方案 | 命令 / 端点 | 适用 | 已知问题 |
|---|------|------------|------|----------|
| 1 | **iTunes Lookup API** | `curl -sL "https://itunes.apple.com/lookup?id=<SHOW_ID>&entity=podcastEpisode&limit=200&country=CN" -A "Mozilla/5.0 ..."` | **所有公开播客首选**——show ID 从 URL `id=\d+` 抓 | 部分小众 podcast id 未录入 iTunes 目录（概率 < 5%） |
| 2 | `browser_use` 拿 show notes | `navigate` 节目页 + `get_text` / `screenshot` | iTunes API 拿不到时 fallback | WebKit 经常区域锁死视频 / 音频，但**文本 metadata 通常仍可见** |
| 3 | RSS feed 直接抓 | feedUrl 字段（iTunes API 已返回），`curl -sL <feed.xml>` | Apple Podcasts 网页完全被墙时 | 中文商业访谈很多走小宇宙代发（`feed.xyzfm.space/<token>`），RSS 多半可达 |

**经验**：`podcasts.apple.com/cn/podcast/.../id<SHOW_ID>?i=<EPISODE_ID>` 在 iSH WebKit 里**网页播放器 90% 弹 "Content Restricted"**，但 show notes div 经常还能渲染（章节时间戳、嘉宾简介、关联节目）。iTunes Lookup API（`itunes.apple.com/lookup`）跟 `podcasts.apple.com` 是**两个独立域名**——前者未被 GFW / 区域墙，后者频繁被锁，所以**第一步就走 API**。Spotify / 小宇宙 share link 没有公开 Lookup API，需要先跳转或反查。

### iTunes Lookup JSON 结构

```json
{
  "resultCount": 149,
  "results": [
    {
      "wrapperType": "track",
      "kind": "podcast",
      "collectionId": 1000000000000,
      "trackId": 1000000000000,
      "artistName": "<主持人/机构>",
      "collectionName": "<节目名>",
      "feedUrl": "https://<host>/<token>/",
      "trackCount": 100,
      "releaseDate": "YYYY-MM-DDTHH:MM:SSZ",
      "primaryGenreName": "科技"
    },
    {
      "wrapperType": "podcastEpisode",
      "trackName": "<集数. 嘉宾/主题：副标题>",
      "trackId": 1000000000001,
      "collectionId": 1000000000000,
      "releaseDate": "YYYY-MM-DDTHH:MM:SSZ",
      "trackTimeMillis": 7200000,
      "trackViewUrl": "https://podcasts.apple.com/.../id...?i=1000000000001",
      "description": "<show notes, 通常含简介 + 章节时间戳 + 关联节目 + 免责声明>",
      "country": "CHN"
    },
    ...
  ]
}
```

### 从 URL 提取 Show ID + Episode ID

```bash
# 形如 https://podcasts.apple.com/<region>/podcast/<slug>/id<SHOW_ID>?i=<EPISODE_ID>
URL="https://podcasts.apple.com/cn/podcast/<slug>/id1000000000000?i=1000000000001"
SHOW_ID=$(echo "$URL" | grep -oP 'id\d+' | tr -d 'id')
EPISODE_ID=$(echo "$URL" | grep -oP 'i=\d+' | tr -d 'i=')
```

### 定位目标 episode + 提取 show notes

```python
import json
data = json.load(open('/var/minis/workspace/podcast_episodes.json'))

# 找节目 metadata（results[0], wrapperType=track, kind=podcast）
podcast = next(r for r in data['results'] if r.get('kind') == 'podcast')

# 找目标 episode（用 episodeId 精确匹配；fallback: 特征词匹配 trackName）
episodes = [r for r in data['results'] if r.get('wrapperType') == 'podcastEpisode']
target = next((e for e in episodes if e.get('trackId') == int(EPISODE_ID)), None)
if not target:
    target = next((e for e in episodes if '<特征词>' in e.get('trackName','')), None)

# 用字段
print(podcast['collectionName'], podcast['artistName'], podcast['trackCount'])
print(target['trackName'], target['releaseDate'], target['trackTimeMillis'])
print(target['description'])  # show notes, 通常含简介 + 章节时间戳
```

### 章节时间戳解析（show notes 末尾常见格式）

| 格式 | 示例 | 解析 |
|------|------|------|
| 显式时间戳 | `MM:SS 主题名` | `MM:SS / HH:MM:SS 主题名` |
| 隐性主题段 | `嘉宾名：xxx...` | speaker label + 段落，按空行分段 |
| 关联节目块 | `《和张祥雨聊，xxx》` | 节目级引用，标注于 § 3 / § 4 跨篇联系 |

把 show notes 解析成章节表（`时间 → 标题`），落到 § 3 正文里作为「节目脉络」表格。

### § 1 基本信息补充字段

- **节目 / 集数 / 总集数** —— `trackCount` 字段
- **RSS Feed** —— `feedUrl`（如果能拿全文 RSS，纳入 fallback）
- **免责声明** —— show notes 末尾常见 `本内容不作为投资建议`，原样列出
- **时长** —— `trackTimeMillis / 1000 / 60` 分钟

### § 4 元观察专属类型（播客专属）

- **「内容可获取性」**：明示「只能拿到 show notes + 元数据，不能拿到 2 小时访谈内容」，避免用户误以为摘要覆盖全片
- **「嘉宾背景推断」**：从公开履历（公司 / 学历 / 历史创业）反推访谈语境——这部分**必须可验证**，不能编造。嘉宾身份如能 cross-check（Wikipedia / 公司官网 / Wind 之类的企业库），就标注信源
- **「章节密度的隐含信号」**：show notes 把某个主题放 15 分钟还是 1 小时 14 分钟不是任意的——**前期 = 节目组认为最重要 / 后期 = 延展观察或哲学反思**
- **「show notes 末行」**：很多中文访谈 show notes 末行是「期待 XX 年，我们和 XX 共同进步」类温和期许 + 章节目录 + 关联节目 + 免责声明——这三段常一起出现
- **「配套访谈」**：Apple Podcasts show notes 末尾常有 cross-promotion（如「相关：另一期第 X 期」），是天然的跨篇联系信号

### 限制 / Anti-Pattern

❌ **不要假装你听到了 2 小时访谈内容**——只拿到 show notes 就只说 show notes  
❌ **不要把 show notes 的 description 翻译 / 转述当成节目正文**——它是节目组的预告文案，不是访谈本身  
❌ **不要无中生有嘉宾背景**——只在公开可查的范围内 cross-check（公司官网 / 维基百科 / 公开演讲视频标题）  
❌ **不要把 Spotify / 小宇宙的 share link 直接当成 Apple Podcasts ID**——必须先解析  
❌ **show notes description 通常 < 500 字符，不要硬撑五段式**——足够就 § 1 + 章节表 + 元观察 + 方向  
❌ **transcript 不公开就别硬挖**——播客普遍无公开文字稿，硬挖会触发平台风控  

### 小宇宙 / Spotify 适配

| 平台 | 端点 | 备注 |
|------|------|------|
| **小宇宙** | `https://www.xiaoyuzhoufm.com/episode/<id>` 页面 `__NEXT_DATA__` JSON | 无公开 API，但 HTML 里嵌 SSR 数据，curl + grep 可拿 |
| **Spotify** | `https://open.spotify.com/episode/<id>` 无公开 API | 退到 Apple Podcasts 反查同名 / 同 show，或承认无 transcript |
| **Apple Podcasts URL 反查** | Apple Podcasts Web 上 `?i=<EPISODE_ID>` 是稳定的 | 即使网页被墙，URL 里的 ID 仍可作为 iTunes API 的 EPISODE_ID |

### 与默认 / Digest / Discussion 模式的差异

| 维度 | 默认 | Digest | Discussion | Podcast |
|------|------|--------|------------|---------|
| 主要 source | HTML / RSS | HTML 内嵌 outbound 链 | 评论嵌套树 | iTunes API JSON |
| 内容可获得性 | 全文 | 标题 + 简介 | 评论原文 | **show notes only** |
| § 3 主线 | 文章结构 | 板块结构 | 立场聚类 | **章节时间戳 + 嘉宾背景** |
| § 4 元观察重点 | 论点 / 隐藏背景 | 跨篇联系 / 板块结构 | 立场偏差 / 数据缺失 | **内容可获取性 / 嘉宾验证** |
| 长度 | 400-1500 字 | 800-2000 字 | 1000-2000 字 | 500-1200 字（受 show notes 长度限制） |

---

## Skip Conditions

- 用户要的不是摘要（如："把这段翻译成英文" / "这是不是事实" / "列举 X"）→ 不触发
- 内容已经被压缩过（用户已发来"TL;DR..."）→ 不触发
- 用户明确说"只要一句话" / "一句话总结" → 仍可触发，但压缩到 § 1 + § 2 两段
- 链接是登录墙/404/被删 → 告知用户并提供建议（参考 X/Twitter 删除案例的处理方式）
