# 本工作区规则示例（复制为 AGENTS.md 使用）

> 由 dsh-agent-instructions 插件自动加载进每个会话。完整流程见
> `professional-delivery` 技能（对代理说"加载 professional-delivery 技能"即可）。

## 铁律（软件构建任务必须遵守）

1. **规格先行**：没有书面验收标准（docs/PRD.md、ADR、spec）不写代码；禁止 vibe coding。
2. **验证即完成**：声称完成前必须实际运行 test + typecheck + lint + 安全扫描，并把输出贴出来；"应该没问题"不算证据。
3. **门禁制**：P0 需求 → P1 架构 → P2 规格 → P3 实现 → P4 质量与安全 → P5 UX → P6 部署 → P7 运营。上一道门禁不过，不进入下一阶段；每次门禁结果记录到 docs/gate-log.md。
4. **人审节点**：架构决策、引入新依赖、凭据/权限、生产部署、数据迁移——先问用户，批准后再执行。
5. **禁止幻觉**：引用的版本号、API 用法、论文必须以文档或实际运行结果为准；不确定就查证或标注"待核实"。
6. **小步提交**：一个逻辑改动一次提交；每个 diff 都要经过独立评审（用没看过实现过程的子代理）。

## 触发规则

- 涉及编写/修改/发布软件时：先加载 `professional-delivery` 技能，按其 P0–P7 门禁执行。
- 违反门禁被叫停时：把原因写入 docs/gate-violations.md 并请求用户签字，不得自行跳过。

## 目录约定

- 规格与决策：docs/PRD.md、docs/adr/ADR-NNN.md、docs/spec/
- 门禁记录：docs/gate-log.md、docs/gate-violations.md
- 调研笔记：_knowledge_base/
