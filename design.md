# mkg 多 Agent 个人知识库 · 首版工程蓝图

更新时间：北京时间 2026-12-03 20:48。
结论先行：**建议基于 sage-wiki 的工程思想做二开，而不是把个人知识库和 Agent 记忆拆成两套系统。** 数据底座采用 OKF / Git-native Markdown，检索引擎借鉴 sage-wiki 的混合检索与知识图谱，多 Agent 侧增加共享工作区、长期记忆、任务交接和权限审计层。本期交付目标锁定为「多 Agent 可共享长期记忆和知识库，并完成任务前协同或交接」的最小闭环。

## 1. 目标与本期范围

### 本期目标

1. 建立一个可被多 Agent 读写的共享知识工作区，知识源继续以人类可读的 Markdown / OKF 资产为主。
2. Agent 能通过统一服务检索知识、读取共享上下文、写入任务记忆，并读取或接手其他 Agent 留下的任务状态。
3. 检索与问答必须返回可追溯到原文的出处；无证据时明确返回“知识库暂无依据”，不允许伪造引用。
4. 写入知识、任务结论、经验记忆和交接记录时有清晰来源、时间、Agent 身份和可审计版本。

### 本期不做

- 不做完整团队级权限中心、邀请体系、复杂组织结构。
- 不做全量持续学习 / 自动遗忘策略，本期只做“经验写回 + 可追溯复用”。
- 不做大规模 SaaS 化部署，优先单机 / 私有部署。
- 不引入 AGPL 组件到主分支闭源链路；OpenViking 只作为参考或隔离的自用备选。

## 2. 推荐架构

```text
Agent A / Agent B / 自定义 Agent
        │
        ▼
Agent Gateway（MCP + HTTP API：检索 / 记忆 / 任务 / 工作区）
        │
        ▼
Knowledge Core（ingest + chunk + embed + index + graph）
        │
        ├── OKF Vault：index.md + typed Markdown + YAML frontmatter
        ├── SQLite / PostgreSQL：资产、分块、向量、实体、任务与审计
        ├── Hybrid Retrieval：BM25 + vector + graph proximity + rerank
        └── Task & Memory Store：长期记忆、任务状态、交接记录
```

### 分层职责

| 层 | 职责 | 首版技术建议 |
|---|---|---|
| 格式层 | 保持知识可移植、可 diff、可 review | OKF：`index.md`、YAML frontmatter、`type: concept|howto|reference|decision|metric` |
| 编译层 | 从原始笔记抽取摘要、概念、关系并富集旧文档 | 参考 `xoai/sage-wiki` 的 LLM compile pipeline，以 Go 服务或独立编译任务实现 |
| 检索层 | 精确、语义、关系三类问题都可命中 | SQLite FTS5 / BM25 + 向量索引 + 图邻近，RRF 融合，必要时加 cross-encoder |
| Agent 记忆层 | 跨会话、跨 Agent 的经验、决策和任务状态 | 独立 memory/task 表或模块，按 scope、owner、project、confidence 建模 |
| 协同层 | 任务交接、只读上下文共享、隐私过滤、审计 | 工作区 / 资产 / 记录级 ACL，Git 级版本能力隐藏在服务后面 |
| 网关层 | 给人和 Agent 提供统一入口 | HTTP API + MCP，统一鉴权与审计 |

### 为什么不建议只做“向量库 + RAG”

- 精确类问题（函数名、报错码、配置名）BM25 或关键词更稳。
- 跨文档问题（某个设计决策牵连哪些模块）需要实体关系和图邻近。
- Agent 交接需要结构化任务状态，而不是把散落聊天记录再检索一遍。
- 个人知识资产必须保持 Git-native 和人类可读，否则长期维护成本会失控。

## 3. 数据模型

### OKF Vault 目录

```text
vault/
  index.md
  concepts/
  howtos/
  references/
  decisions/
  metrics/
  agents/
    memories/
    handoffs/
```

每个资产保留 YAML frontmatter，例如：

```yaml
---
id: deploy-timeout
title: 部署超时处理
type: howto
version: 1
source:
  path: howtos/deploy-timeout.md
  line_start: 1
  line_end: 24
visibility: private | workspace | shared
owner: lseven
agents:
  - codex
  - claude-code
tags:
  - deploy
  - timeout
---
```

### 核心表

1. `assets`：`id`、`path`、`type`、`title`、`owner`、`visibility`、`content_hash`、`current_version`。
2. `chunks`：`asset_id`、`chunk_index`、`heading_path`、`content`、`token_count`、`embedding`。
3. `entities`：规范化概念、人物、模块、服务、决策对象。
4. `relationships`：`source_entity_id`、`relation`、`target_entity_id`、`confidence`、`evidence_chunk_id`。
5. `agent_sessions`：Agent ID、会话 ID、目标、上下文摘要、时间范围。
6. `agent_memories`：Agent ID、scope、memory_type、content、source、confidence、created_at、expires_at（可选）。
7. `tasks`：任务 ID、标题、状态、创建 Agent、当前 Owner、依赖、结果摘要。
8. `task_handoffs`：任务 ID、from_agent、to_agent、handoff_summary、input_context、output_context、created_at。
9. `audit_events`：actor、actor_type、action、resource_type、resource_id、before/after hash、created_at。

## 4. Agent 协同与交接流程

### 正常知识写入

```text
Agent 完成任务
→ 提取可复用结论
→ 生成/更新 OKF 资产或 agent memory
→ 记录 source、agent、confidence、时间
→ 增量编译与索引
→ 审计写入
```

### 任务交接

```text
Agent A 创建或更新任务
→ 写入任务目标、当前状态、已完成结论、未完成风险
→ 创建 task_handoff，明确 to_agent
→ Agent B 通过 gateway 拉取任务
→ B 只读取授权范围内的上下文
→ B 按 need-to-search 检索知识库
→ B 继续执行并回写结果
```

最小 API：

1. `POST /tasks`：创建任务与初始上下文。
2. `PATCH /tasks/:id/claim`：Agent 领取任务。
3. `POST /tasks/:id/handoff`：写入交接上下文与目标 Agent。
4. `GET /tasks/:id/context`：返回授权上下文与推荐检索入口。
5. `POST /memory/upsert`：写长期记忆或经验。
6. `POST /ingest`：上传 / 更新 Markdown 资产。
7. `POST /search`：混合检索并返回 chunk evidence。
8. `POST /ask`：约束模型只基于检索证据作答并返回引用。

## 5. 实施阶段

### Phase 1：知识库最小闭环

- 初始化 OKF vault 与 schema migration。
- 实现 Markdown ingest：frontmatter 解析、标题树感知分块、增量更新。
- 实现 SQLite FTS5 + 向量索引，同一 asset 版本原子替换。
- 实现 BM25 + vector 的 RRF 融合检索。
- 实现 `/search` 和基础 `/ask`，答案必须带 `asset_path`、`line_start`、`line_end`、`chunk_id`。

验收：

- 一个精确类问题由关键词 / BM25 命中。
- 一个语义类问题由向量命中。
- 一个跨文档聚合问题通过图邻近或混合检索命中。
- 每个答案都能点回原始 Markdown 段落；无证据时返回“知识库暂无依据”。

### Phase 2：多 Agent 记忆与交接

- 实现 Agent Gateway、任务、记忆和交接 API。
- 引入 workspace / asset 级 visibility 与最小权限读取。
- 实现会话上下文摘要与任务状态恢复。
- 实现经验写回：任务完成后生成或更新 decision / howto / memory。
- 每个 Agent 请求和写入都进入审计日志。

验收：

- Agent A 完成任务后，Agent B 能领取交接任务，读取授权上下文并继续执行。
- Agent A 沉淀的经验，Agent B 不人工搬运即可通过 memory search 复用。
- 不同 Agent 查询同一知识得到一致结果。
- 私密资产不会出现在未授权 Agent 的检索结果和审计明文里。

### Phase 3：编译、图谱与团队化

- 引入 sage-wiki 风格的 LLM compile：摘要、概念抽取、旧文章富集、互链。
- 建立实体 / 关系 / evidence 图，支持 GraphRAG 查询。
- 提供浏览器阅读界面、检索调试页、来源高亮。
- 增加同步、权限、评论、版本回溯和完整审计视图。

验收：

- 新文档进入后，老文档中的相关概念被正确富集。
- 关系型问题的答案能返回 evidence graph。
- 团队成员能在不接触 Git 命令的情况下看历史、回溯版本、定位段落评论。

## 6. 测试与质量门禁

1. **单元测试**：frontmatter 解析、分块、哈希、权限判断、检索融合排序。
2. **索引一致性测试**：更新、删除、冲突版本后 chunk / graph / memory 不残留脏数据。
3. **检索评测集**：固定 30~50 个问题，覆盖精确、语义、跨文档、无答案四类，输出 Recall@k、MRR、引用准确率。
4. **权限测试**：以不同 Agent / 用户身份验证 workspace、asset、memory 的可见性。
5. **交接测试**：多 Agent 场景固定脚本，验证任务领取、上下文隔离、经验复用、审计完整。
6. **契约测试**：HTTP API 与 MCP schema 不破坏既有 Agent 调用。

## 7. 风险与决策

| 风险 / 议题 | 建议决策 |
|---|---|
| 直接复用 OpenViking | 暂缓。它是 AGPL-3.0，且更偏运行时记忆基建；先把 OKF 与检索闭环做稳。 |
| 只 fork sage-wiki | 保留其 pipeline 思想，但主链路建议自建服务化 Gateway / Memory / Task。若后续直接依赖，需确认 Go 版本、存储 schema、扩展点和许可证。 |
| LLM 编译成本 | Phase 1 先用结构化分块 + 混合检索跑通，Phase 3 才引入 LLM 编译与图谱。 |
| Agent 记忆污染 | 记忆必须带来源、置信度和授权范围；低置信度内容不能自动升级成决策知识。 |
| 知识漂移 | ingest 采用内容哈希 + 增量 upsert/delete，删除原文时同步删除索引和图谱证据。 |

## 8. 首批交付物

1. 仓库骨架：`/vault`、`/server`、`/migrations`、`/docs`。
2. `docker-compose.yml`：本地 API、索引服务和数据库。
3. Agent 接入文档：HTTP / MCP 调用示例。
4. 检索评测集与自动化验收脚本。
5. Phase 1 / Phase 2 的任务拆分与验收清单。
