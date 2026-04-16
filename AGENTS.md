# Personal Knowledge Wiki

## 系统架构

三层架构 + Graphify 知识图谱：

```
raw/          → 原始资料（immutable，LLM只读不写）
wiki/         → LLM生成的知识网络（LLM全权维护）
graphify-out/ → Graphify知识图谱输出
```

## 维护手册

详细工作流、规范、工具命令：**见 CLAUDE.md**。每次session开始时优先阅读CLAUDE.md。

## 快速规则

1. **不要编辑 `raw/`** — 原始文档是不可变源
2. **每次ingest后重建图谱**：`python3 -c "from graphify.watch import _rebuild_code; from pathlib import Path; _rebuild_code(Path('.'))"`
3. **Graphify图谱** — 在 `graphify-out/GRAPH_REPORT.md` 查看全局结构，在 `graphify-out/wiki/index.md` 做Wiki导航的替代视图
4. **Wiki结构**：
   - `wiki/entities/` — 实体页（人、公司）
   - `wiki/concepts/` — 概念页（主题、方法论）
   - `wiki/sources/` — 来源摘要页
   - `wiki/synthesis/` — 综合分析页
   - `wiki/index.md` — Wiki导航索引
   - `wiki/log.md` — 操作日志（append-only）
5. **新的咨询问题** → 参考Wiki已有知识综合回答，好的答案建议沉淀回Wiki

## Graphify 使用

> **注意**：`graphify_python` 需要额外安装（pip install graphify-python）。如果不存在，Wiki维护暂不依赖Graphify，以wiki/index.md为主要导航。

- 回答架构/知识性问题前：读 `graphify-out/GRAPH_REPORT.md` 了解全局结构和社区划分
- 如果 `graphify-out/wiki/index.md` 存在，优先通过它导航而非读原始文件
- 每次修改代码文件后：运行 `python3 -c "from graphify.watch import _rebuild_code; from pathlib import Path; _rebuild_code(Path('.'))"` 保持图谱最新

## graphify

This project has a graphify knowledge graph at graphify-out/.

Rules:
- Before answering architecture or codebase questions, read graphify-out/GRAPH_REPORT.md for god nodes and community structure
- If graphify-out/wiki/index.md exists, navigate it instead of reading raw files
- After modifying code files in this session, run `graphify update .` to keep the graph current (AST-only, no API cost)
