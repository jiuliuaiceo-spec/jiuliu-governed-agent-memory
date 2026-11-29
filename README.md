# Governed Agent Memory

玖陆（Jiuliu）开源的记忆与知识治理参考实现。它面向多 Agent 系统，提供可审计记忆、只读企业知识检索、五层运行轨迹和受控自成长的治理原则，供学习、对照和二次开发。

本仓库是 2026 年 11 月 5 日公开的 clean-room 参考内核，不是完整产品，也不是玖陆的生产系统或商业版。文中的治理原则仍然有效；商业能力不在本仓库范围内。仓库不含生产凭据、公司业务数据、私有适配器或部署配置。它不替代模型、任务系统或企业知识库，而是在它们之间提供可追溯的上下文绑定、权限边界、候选经验治理和运行证据。

本 GitHub 账号是玖陆AI 的开源账号，会定期开源。每个仓库是不是完整产品，以该仓库当时的说明为准。

## 核心保证

- 每一次记忆操作都必须带有 `task_id`、`event_id`、`conversation_id` 和 `connector_run_id`。
- `policy_hash` 与 `goal_hash` 在 retain、publish、consolidate 过程中保持绑定。
- 知识检索默认只读。
- 自成长使用显式的候选生命周期；候选不会被隐式批准。
- 记忆不可用时返回可见的降级结果，而不是悄悄使用过期上下文。
- 以五层轨迹作为运行证据：cognition、planning、execution、memory、supervision。

## 仓库结构

```text
.
├── governed_memory.py       # 无第三方依赖的 clean-room 参考内核
├── test_governed_memory.py  # 6 个单元测试
├── ARCHITECTURE.md          # 架构与功能介绍（中文）
├── TECHNICAL-ARTICLE.md     # 技术说明长文（中文）
├── README.md
├── LICENSE
├── NOTICE
└── .gitignore
```

## 快速开始

仅需 Python 标准库，无第三方依赖。

```bash
git clone https://github.com/jiuliuaiceo-spec/jiuliu-governed-agent-memory.git
cd jiuliu-governed-agent-memory
python -m unittest -v
```

## 进一步阅读

- [ARCHITECTURE.md](ARCHITECTURE.md)：架构、一次受治理运行、记忆与知识边界、自成长候选生命周期、降级与审计，以及生产使用边界。
- [TECHNICAL-ARTICLE.md](TECHNICAL-ARTICLE.md)：从「能记住」到「记得可治理」的完整说明。
- 已公开的同题说明：[从“能记住”到“记得可治理”：为什么企业 Agent 需要记忆治理层](https://x.com/JiuLiuAiyhbq/status/2118033477497229333)

## 本仓库不覆盖的范围

以下内容不在本参考实现中。生产使用前，应由采用方自行补齐真实身份提供商、审计存储、密钥管理、数据保留，并做独立安全评审（见 `ARCHITECTURE.md`「生产使用边界」）：

- 完整产品功能或商业版能力
- 生产部署配置、私有适配器和业务规则
- 生产凭据与企业业务数据

## 许可证

本仓库按 Apache License 2.0 授权。版权声明：Copyright 2026 Jiuliu Open Source Contributors。

---

# Governed Agent Memory

Jiuliu (玖陆) open-source reference implementation for memory and knowledge governance. It is intended for multi-agent systems and covers auditable memory, read-only enterprise knowledge retrieval, five-layer agent traces, and governed self-growth — for study, comparison, and derivative work.

This repository is the clean-room reference kernel published on 5 November 2026. It is not a complete product, and it is not Jiuliu's production system or commercial edition. The governance principles still hold. Commercial capabilities are out of scope for this repository. It contains no production credentials, company data, private adapters, or deployment configuration. It does not replace a model, a task system, or an enterprise knowledge base; it sits between them to provide traceable context binding, permission boundaries, candidate-experience governance, and runtime evidence.

This GitHub account is Jiuliu AI (玖陆AI)'s open-source account and publishes on a regular basis. Whether a given repository is a complete product is defined by that repository's own description at the time.

## Core guarantees

- Every memory operation requires `task_id`, `event_id`, `conversation_id`, and `connector_run_id`.
- `policy_hash` and `goal_hash` are bound across retain, publish, and consolidate.
- Knowledge retrieval is read-only by default.
- Self-growth uses an explicit candidate lifecycle; candidates are never implicitly approved.
- Unavailable memory returns a visible degraded result instead of silently using stale context.
- Five-layer traces are recorded as evidence: cognition, planning, execution, memory, supervision.

## Repository layout

```text
.
├── governed_memory.py       # dependency-free clean-room reference kernel
├── test_governed_memory.py  # six unit tests
├── ARCHITECTURE.md          # architecture notes (Chinese)
├── TECHNICAL-ARTICLE.md     # long-form technical article (Chinese)
├── README.md
├── LICENSE
├── NOTICE
└── .gitignore
```

## Quick start

Python's standard library is sufficient; there are no third-party dependencies.

```bash
git clone https://github.com/jiuliuaiceo-spec/jiuliu-governed-agent-memory.git
cd jiuliu-governed-agent-memory
python -m unittest -v
```

## Further reading

- [ARCHITECTURE.md](ARCHITECTURE.md): architecture, a governed run, memory and knowledge boundaries, the candidate lifecycle, degradation and audit, and production-use limits.
- [TECHNICAL-ARTICLE.md](TECHNICAL-ARTICLE.md): the full note on moving from "can remember" to "memory that can be governed".
- The same topic, already published: [X article](https://x.com/JiuLiuAiyhbq/status/2118033477497229333)

## What this repository does not cover

The following are outside this reference implementation. Before any production use, adopters should add a real identity provider, audit storage, key management, and data-retention controls, and should complete an independent security review (see "生产使用边界" in `ARCHITECTURE.md`):

- Full product features or commercial-edition capabilities
- Production deployment configuration, private adapters, and business rules
- Production credentials and enterprise business data

## License

Licensed under the Apache License, Version 2.0. Copyright 2026 Jiuliu Open Source Contributors.
