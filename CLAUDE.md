# Personal Knowledge Wiki — LLM Maintenance Manual

> 这是一份由人类与 LLM 共同维护的个人知识库。人类负责搜集、探索、提问；LLM 负责消化、编织、更新。所有知识都被编译成结构化的 Wiki，而非每次查询重新检索。
>
> 这是你的工作手册。每次 session 开始时阅读此文件。

---

## 系统概览

```
raw/                    ← 原始资料（immutable，LLM 只读不写）
  articles/             ← 博客、文章
  papers/               ← 论文
  books/                ← 书籍摘录、笔记
  reflections/           ← 个人反思、日记
  conversations/         ← 对话、访谈记录

wiki/                   ← LLM 生成的知识网络（LLM 全权维护）
  entities/             ← 实体页：人、公司、组织
  concepts/             ← 概念页：主题、方法论、模式、理论
  sources/              ← 来源摘要页：每篇原始资料的消化
  synthesis/            ← 综合分析页：跨来源的深度分析
  reflections/          ← 来自个人反思的洞察页
  index.md              ← Wiki 导航索引（LLM 每次 ingest 更新）
  log.md                ← 操作日志（append-only，按时间顺序）

graphify-out/           ← 知识图谱输出
```

**核心原则：Wiki 是持久递增的 artifact。** 每一次 ingest 都让 Wiki 变得更有价值——cross-reference 已就位，矛盾已标记，综合已成型。不再重复造轮子。

---

## 命名约定

### 页面文件
- 实体页：`wiki/entities/{人名或组织名}.md`
- 概念页：`wiki/concepts/{概念名}.md`
- 来源摘要：`wiki/sources/{简短标题}-{日期}.md`
- 综合分析：`wiki/synthesis/{分析主题}.md`
- 个人反思：`wiki/reflections/{反思标题}.md`

### Frontmatter 模板
```yaml
---
title: {页面标题}
type: entity | concept | source | synthesis | reflection
tags: [{标签1}, {标签2}]
sources: [{相关来源列表}]
date: {创建日期 YYYY-MM-DD}
last_modified: {最后修改日期 YYYY-MM-DD}
aliases: [{别名列表}]
---

# {页面标题}
```

### Cross-Reference 约定
- 同 Wiki 内链接：使用相对 Markdown 链接 `[[../entities/汪滔|汪滔]]`
- 源资料链接：保持指向 `raw/` 的原始路径
- 外部链接：使用标准 Markdown 链接，注明来源

---

## 工作流

### W1: Ingest（新资料入库）

当用户把新文档放入 `raw/` 并要求处理时：

**Step 1 — 阅读源文档**
完整阅读 `raw/` 中的源文档。理解核心论点、关键实体、重要概念。

**Step 2 — 创建来源摘要页**
在 `wiki/sources/` 创建摘要页，包含：
- 文档 metadata（标题、作者、来源、日期）
- 3-5 句核心摘要
- 关键论点列表（每个论点 1-2 句）
- 重要引用（选 2-3 条最值得保留的原文摘录）
- 开放问题（这份资料留下了什么未解答的问题？）

**Step 3 — 提取实体**
识别文档中所有重要实体（人名/公司名/产品名/地名）。对每个实体：
- 如果 `wiki/entities/` 中已有该实体页面 → 更新它，追加此文档的相关发现
- 如果没有 → 创建新实体页，包含：基本信息、在此文档中的角色/作用

**Step 4 — 提取概念**
识别文档中的核心概念（方法论、模式、理论、主题词）。对每个概念：
- 如果 `wiki/concepts/` 中已有 → 更新它
- 如果没有 → 创建新概念页

**Step 5 — 更新 index.md**
在 `wiki/index.md` 中追加新页面的条目（按类别分组）。

**Step 6 — 记录 log**
在 `wiki/log.md` 追加一行：
```markdown
## [{YYYY-MM-DD}] ingest | {文档标题}
- 来源：`raw/{path/to/file}`
- 创建/更新：{页面列表}
- 关键发现：{一句话总结}
```

**Step 7 — 重建 Graphify（完整 pipeline）**
> 注意：`graphify watch` 有 bug（缺少 `import sys`），用以下 Python 命令直接调用：

```bash
# Step 1: 检测（已有 .graphify_detect.json 可跳过）
uv run python -c "
from graphify.detect import detect
result = detect('.', ['.md'])
open('.graphify_detect.json','w').write(json.dumps(result))
"

# Step 3C + Step 4: merge AST+semantic → build → cluster → analyze → export
uv run python << 'EOF'
import json
from pathlib import Path
from graphify.build import build_from_json
from graphify.cluster import cluster, score_all
from graphify.analyze import god_nodes, surprising_connections, suggest_questions
from graphify.report import generate
from graphify.export import to_json, to_html

# Merge .graphify_ast.json (空) + .graphify_semantic.json → .graphify_extract.json
ast = json.loads(Path('.graphify_ast.json').read_text())
sem = json.loads(Path('.graphify_semantic.json').read_text())
nodes_by_id = {n['id']: n for n in sem.get('nodes',[])}
edges_seen, edges = set(), []
for e in sem.get('edges',[]):
    k = (e['source'],e['target'],e['relation'])
    if k not in edges_seen: edges_seen.add(k); edges.append(e)
extract = {'nodes':list(nodes_by_id.values()),'edges':edges,'hyperedges':sem.get('hyperedges',[]),'source':'semantic'}
Path('.graphify_extract.json').write_text(json.dumps(extract,indent=2,ensure_ascii=False))

# Build
G = build_from_json(extract)
communities = cluster(G)
scored = score_all(G, communities)
community_labels = {i: f'Community {i}' for i in communities.keys()}
gods = god_nodes(G, top_n=10)
surprises = surprising_connections(G, communities, top_n=5)
questions = suggest_questions(G, communities, community_labels, top_n=7)
detection = json.loads(Path('.graphify_detect.json').read_text())

# Export
root = str(Path('.').resolve())
report_md = generate(G, communities, scored, community_labels, gods, surprises, detection, {'input_tokens':0,'output_tokens':0}, root, questions)
graphify_out = Path('graphify-out')
graphify_out.mkdir(exist_ok=True)
(graphify_out/'GRAPH_REPORT.md').write_text(report_md)
to_json(G, communities, str(graphify_out/'graph.json'))
to_html(G, communities, str(graphify_out/'graph.html'), community_labels)
print('Done')
EOF
```

---

### W2: Query（提问）

当用户提出问题时：

**Step 1 — 阅读 index.md**
先读 `wiki/index.md`，了解 Wiki 当前覆盖范围。

**Step 2 — 定位相关页面**
根据 index.md 的导航，找到所有相关页面。

**Step 3 — 综合回答**
深度阅读相关页面，综合成回答。**好的回答要附上来源引用**，指向具体 Wiki 页面。

**Step 4 — 是否值得沉淀？**
如果回答涉及：新的洞察、跨来源的综合、值得保留的比较 → 建议将其写入 Wiki 作为新页面。询问用户是否同意。

---

### W3: Lint（健康检查）

定期（建议每周或每十次 ingest 后）对 Wiki 做健康检查：

**检查项：**
1. **矛盾检测**：同一实体在不同页面的描述是否一致？新来源是否与旧知识矛盾？
2. **过时检查**：是否有页面的 claim 被新来源推翻？
3. **孤立页面**：是否有页面没有任何 inbound link？（在 `wiki/index.md` 的连接数可以初筛）
4. **缺失 cross-reference**：重要概念被提及但没有自己独立页面的，是否建议创建？
5. **知识空白**：基于用户的领域，哪些重要主题还没有覆盖？

**Lint 输出格式：**
```markdown
## [{YYYY-MM-DD}] lint | Wiki 健康报告

### 发现的问题
- {问题描述}

### 建议行动
- {具体建议}

### 待补充主题
- {用户领域的重要但缺失的主题}
```

---

## Wiki 维护规则

1. **Never edit raw/** — raw/ 中的文档是不可变的源，LLM 只读不写。
2. **每次 ingest 后更新 index.md** — index.md 是 Wiki 的地图，必须保持最新。
3. **每次 ingest 后追加 log.md** — log.md 是时间线，让 LLM 和用户都能追踪 Wiki 的演变。
4. **在 log.md 的 entry 使用一致的前缀** — `## [{YYYY-MM-DD}]` 格式便于 `grep "^## \[" wiki/log.md | tail -5` 快速查看最近活动。
5. **Frontmatter 要填完整** — tags、sources、date 是 Obsidian Dataview 动态查询的基础。
6. **命名用中文** — Wiki 页面标题使用中文，文件名也用中文。
7. **不要删除，只有追加** — Wiki 内容只增不减，旧信息过时用 `> [!stale]` 标注而不是删除。
8. **Graphify 保持同步** — 每次 ingest 或重大修改后重建图谱。

---

## 页面风格指南

### 实体页（如：人物）
```markdown
---
title: 汪滔
type: entity
tags: [创业者, 科技, 大疆]
sources: [../sources/汪滔访谈-晚点2025.md]
date: 2026-04-16
last_modified: 2026-04-16
---

# 汪滔

## 基本信息
- 职业：创业者、大疆创新创始人兼董事长
- 创立：大疆创新（2006年，香港科技大学在读研究生期间）

## 核心特质
- drive：想做一台"好飞"的直升机
- 管理哲学：从产品天才到熵减管理者，用了"八年学做CEO"
- 反思能力：认为前半辈子靠ego驱动，后半辈子学会向内看

## 关键事件
- [[../entities/大疆创新|大疆]]：2006年创立，从深圳民居起步，20年成为全球科技公司
- 2017-2018：反腐、收权、组织重建，"礼崩乐坏"后的八年管理补课

## 关联概念
- [[../concepts/熵减管理|熵减管理]]：把公司看作持续熵增系统，管理者职责是持续熵减
- [[../concepts/创业成长曲线|创业成长曲线]]：从天才驱动到系统驱动
```

### 概念页
```markdown
---
title: 熵减管理
type: concept
tags: [管理, 组织, 系统论]
sources: [../sources/汪滔访谈-晚点2025.md]
date: 2026-04-16
---

# 熵减管理

## 定义
汪滔提出的管理框架：把公司看作一个持续熵增的系统，管理者的核心职责是持续熵减。

## 核心模型
- 熵减带宽：每个管理者有有限的熵减能力
- "管理第一宇宙速度"：CEO 可以从日常事务中脱身，组织能自我运转
- 达到第一宇宙速度后，从70分到90分需要付出10倍于从30分到70分的努力

## 关键引用
> "我对管理感兴趣，把管理这座高峰爬上去。"——汪滔

## 相关人物
- [[../entities/汪滔|汪滔]]：熵减管理理论的提出者
```

---

## 工具命令

```bash
# 重建知识图谱（每次 ingest 后执行）— 见上方 Step 7 完整 pipeline
# 快速验证 graphify 可用：
uv run python -c "from graphify.build import build_from_json; print('graphify OK')"

# 搜索 Wiki 内容（轻量级）
grep -r "关键词" wiki/

# 查看最近活动
grep "^## \[" wiki/log.md | tail -10

# 查看某实体的所有页面
grep -l "实体名" wiki/entities/ wiki/concepts/
```

---

## Schema 迭代

这份 CLAUDE.md 是活的。每次 session 结束后，如果发现了新的有效工作模式，在用户同意下更新此文件。好的 Wiki 系统需要 LLM 和用户共同进化其工作约定。
