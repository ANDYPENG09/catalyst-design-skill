---
name: catalyst-design
version: 1.0.6
homepage: https://github.com/ANDYPENG09/catalyst-design-skill
category: chemistry
platforms: [linux, macos, windows]
metadata:
  agents: [WorkBuddy, Claude Code, Cursor, OpenClaw, Hermes, QClaw, ima, Codex]
description: Catalyst design guidance skill. Based on a layered, traceable, and dynamically evolving methodology system (fusing catalyst-search retrieval results, user-acquired materials via AI/skills, and external channels), it provides advice on catalyst composition selection, structural design, synthesis strategy, and performance optimization. Runs standalone; also collaborates with catalyst-search — consuming its structured literature output (matrix) for sharper targeting and updating its methodology only on explicit request.
agent_created: true
---

# Catalyst Design

## When to use

- Users asking how to design a catalyst, which composition to pick, how to optimize performance, synthesis-route advice, catalyst formulation, electrocatalyst design, or how to choose synthesis conditions.
- Typical input: design goal (reaction type + material system / performance need). Optional: catalyst-search literature results.
- Covers HER, OER, ORR, PEMWE, overall water splitting, photocatalysis, and plastic upcycling, among other systems.

## When NOT to use

- Pure literature search — use `catalyst-search`; this skill does not re-search.
- Non-catalysis material design (e.g., battery cathodes, semiconductor devices) — not applicable.
- Looking up a specific DOI or full text — use WebSearch / WebFetch directly.

## Prerequisites

- Ships with its own knowledge base (`references/`) and templates (`templates/`); runs with no external dependencies.
- Optional: when WebSearch / WebFetch are available, the skill may trace a specific rule's origin (not required).

## Input interface

- **Required**: design goal — reaction type plus material system or performance need.
- **Optional**: the structured literature output of `catalyst-search` (the `literature_matrix.md` table, supporting conclusions, and validation suggestions).
  - With literature — give targeted advice using its specific systems and metrics, and cite the support.
  - Without literature — give general advice from the built-in methodology (see `references/design_methodology.md`).

## Methodology system (layered, multi-source, traceable, evolvable)

Use the four layers to distinguish reported results, design hypotheses and validation. The files stay read-only unless the user expressly requests a knowledge-base update.

- Full layered knowledge base: `references/design_methodology.md` (each entry carries a source tag, confidence, and update date).
- Dynamic update mechanism: `references/methodology_update_protocol.md`.
- Traceability registry: `references/methodology_registry.md` (trace by ID to source / DOI).

### Four-layer framework

- **L1 — Theory**: structure–property relations, d-band center, Sabatier principle, competing mechanisms (AEM / LOM, Volmer–Heyrovsky), activity and stability, defects and bifunctional hypotheses.
- **L2 — Methods and tools**: synthesis library (SEA, low-melting doping, ligand anchoring, single-source pyrolysis, Joule heating, templating, grain-boundary engineering), characterization and computation (XRD, STEM, XPS, EXAFS, DFT, ML), structural design (size, ordering, core–shell, support, single- and dual-atom sites).
- **L3 — Parameters**: compare thermal history, atmosphere, size, composition and post-treatment within each studied system. Keep reported conditions distinct from proposed tests.
- **L4 — Validation**: select the reaction, device, control, benchmark and durability endpoint. Verify which standard and edition apply before referring to any protocol.

### Source tags (traceability)

`[CS]` traceable public literature including catalyst-search · `[AI]` AI lead · `[EXT]` external record · `[EXP]` untested inference. Confidence: ★–★★★.

Check the registry first. Only scoped `active` claims support advice. Mark `pending` leads or unmatched extrapolations as unverified. A DOI alone cannot validate a claim.

## Workflow

1. **Parse input**. Extract reaction and material or performance need, plus medium, configuration, loading, normalization and endpoint where relevant. Ask only for missing details that change the choice. An unspecified material may be the design question.
2. **Match rules by layer**. Map the goal to L1 theory (mechanism direction) → L2 methods (synthesis / characterization) → L3 parameters (study context) → L4 validation (evaluation path).
3. **Generate advice**. Separate observation, author interpretation, computation and proposed transfer. Cite source ID, locator, tag and confidence for each material claim. Keep opposing evidence visible. Offer route comparisons and discriminating controls. Never convert literature values into hazardous recipes, equipment settings or site instructions. Leave execution and safety to qualified personnel.
4. **Dynamic backfill (evolve, opt-in)**. Only when the user explicitly asks to update the knowledge base (e.g., "update your methodology" / "remember this"): validate new rules per `references/methodology_update_protocol.md` and backfill the skill's own `references/design_methodology.md` and `references/methodology_registry.md` (source, DOI, confidence, status). Otherwise keep the built-in methodology read-only and do **not** modify any skill files. For under-evidenced (only `[EXP]`) directions, suggest a literature check without assuming an upgrade.
5. **Output**. Follow `templates/design_proposal.md` including its citation fields. Optional companion formatting help is available in catalyst-search. Never invent missing publication details.

## Output interface

- Design proposal covering composition, structure, synthesis, conditions, and validation; format per `templates/design_proposal.md`.
- Use verified GB/T 7714 fields for literature. Mark gaps and keep hypotheses outside the bibliography.

## Division of labor

- Literature search is `catalyst-search`'s job; this skill does not re-search, only consumes that output or uses its built-in knowledge.
- To trace a specific rule's origin, WebSearch / WebFetch may be used (optional).

## Notes

- Advice must be grounded in the built-in methodology or supplied literature; no ungrounded claims.
- A measured activity result does not prove a mechanism, future performance or stability under another protocol.
- Advice must include an actionable validation path (characterization, testing) for user verification.
- **Safety and permissions**: by default this skill only *reads* its own `references/` and `templates/`; it runs no system commands and makes no network requests beyond optional WebSearch / WebFetch; use only public identifiers for optional source checks and never transmit private records. **Optional self-update**: step 4 ("Dynamic backfill") can *write* to the skill's own `references/design_methodology.md` and `references/methodology_registry.md` — but **only when you explicitly enable it** (e.g., "update your methodology"). It never writes to your own files or project directories.

## Example

**Goal** — acidic OER η₁₀ below 200 mV and more than 500 h of stability, material open.

- **Decision** — shortlist grain-boundary-rich RuO₂ for a matched comparison. Clarify whether durability means an electrode or PEM cell, at what current, and with what permitted drift. Do not claim the combined target yet.
- **Evidence** — L4.04 `[CS]` ★★, [He et al., abstract](https://doi.org/10.1002/anie.202405798). Reported η₁₀ is 187 mV. The electrode ran over 550 h in 0.1 M HClO₄. The PEM cell test lasted 100 h at 100 mA cm⁻². Its 2 A cm⁻² polarization point cannot extend that duration.
- **Design inference** — L2.10 → `[EXP]` ★. Compare a boundary-rich route with a lower-boundary RuO₂ control at matched support and loading. Check morphology, accessible area, dissolution and potential drift at the agreed current. If the gap disappears after area normalization, weaken the boundary-specific activity explanation. Device durability remains a separate test.

## Project home

- **GitHub**: https://github.com/ANDYPENG09/catalyst-design-skill — source, updates, and issue tracker.
- **Companion skill**: https://github.com/ANDYPENG09/catalyst-search-skill — catalysis literature search.

---

# 催化剂设计指导

## 何时使用

- 用户咨询:催化剂怎么设计、选什么组分、怎么优化性能、合成路线建议、催化剂配方、电催化剂设计、合成条件怎么选等。
- 典型输入:设计目标(反应类型 + 材料体系 / 性能诉求)。可选:catalyst-search 的文献检索结果。
- 覆盖反应:HER、OER、ORR、PEMWE、全解水、光催化、塑料升级回收等。

## 何时不使用

- 纯文献检索任务 —— 用 `catalyst-search`,本技能不重复检索。
- 非催化领域的材料设计(如电池正极、半导体器件)—— 不适用。
- 仅需查一个具体 DOI 或论文全文 —— 直接用 WebSearch / WebFetch。

## 前置条件

- 本技能自带知识库(`references/`)与模板(`templates/`),无需外部依赖即可运行。
- 可选:当 WebSearch / WebFetch 可用时,可补查特定规律的出处(非必需)。

## 输入接口

- **必填**:设计目标,含反应类型 + 材料体系或性能诉求。
- **可选**:`catalyst-search` 的结构化文献输出,即 `literature_matrix.md` 格式的文献矩阵表 + 支撑结论 + 验证建议。
  - 提供了文献 —— 结合文献中的具体体系与指标,给出针对性建议并标注文献支撑。
  - 未提供文献 —— 基于内置设计方法论(见 `references/design_methodology.md`)给出通用建议。

## 设计方法论体系(分层、多来源、可追溯、可演进)

四层方法分别支持文献结果、设计假设与验证。默认只读，仅在用户明确要求更新知识库时才可回填。

- 完整分层知识库:`references/design_methodology.md`(每条带来源标签 + 置信度 + 更新日期)。
- 动态更新机制:`references/methodology_update_protocol.md`。
- 可追溯条目台账:`references/methodology_registry.md`(编号 → 出处 / DOI 逐级溯源)。

### 四层体系

- **L1 基础理论层**：构效关系、d 带中心、Sabatier 原理、机理假设（AEM / LOM、Volmer–Heyrovsky）、活性与稳定性、缺陷和双功能协同假设。
- **L2 方法工具层**:合成方法库(SEA、低熔点掺杂、配体锚定、单源热解、Joule heating、模板、晶界工程等);表征与计算工具(XRD、STEM、XPS、EXAFS、DFT、ML);结构设计手段(尺寸、有序化、核壳、载体、单/双原子)。
- **L3 技术参数层**：在各研究体系内比较热历史、气氛、尺寸、配比与后处理。区分文献条件和待验证方案。
- **L4 实践验证层**：按反应、装置选择对照、基准及耐久终点，核实标准范围和版次。

### 来源标签(可追溯性)

`[CS]` 可追溯公开文献（含 catalyst-search）· `[AI]` AI 线索 · `[EXT]` 外部记录 · `[EXP]` 待验证推断。置信度 ★–★★★。

先核台账。仅以 `active` 条目的限定事实作依据。`pending` 和跨体系类比须标待验证，DOI 本身不能证明结论。

## 工作流

1. **解析输入**。明确反应及材料或性能诉求，并按需核对介质、配置、载量、归一化及终点。仅追问影响选择的信息，材料本身可以是待选项。
2. **按四层匹配规律**。目标映射到 L1 理论(选机理方向)→ L2 方法工具(选合成 / 表征手段)→ L3 参数(限定适用条件)→ L4 验证(定评测路径)。
3. **生成建议**。分列实测、作者解释、计算和迁移假设，标明编号、位置、标签及置信度，保留相反证据。提供路线比较和判别对照。不将文献值转为危险配方、设备设定或现场指令，执行和安全由合格人员负责。
4. **动态回填(演进,需显式启用)**。仅当用户明确要求更新知识库时(例如"更新你的方法论 / 记住这条"),才按 `references/methodology_update_protocol.md` 校验后回填本技能自身的 `references/design_methodology.md` 与 `references/methodology_registry.md`(含来源、DOI、置信、状态)。否则保持内置方法论只读,**不**修改任何技能文件。证据不足(仅 `[EXP]`)的方向,可建议补检，核实前不得升级。
5. **输出**。按 `templates/design_proposal.md` 及其中的著录字段输出。可选用 catalyst-search 的引用模板，缺项不能猜填。

## 输出接口

- 设计建议书(组分 / 结构 / 合成 / 条件 / 验证),格式见 `templates/design_proposal.md`。
- 用已核实字段按 GB/T 7714 著录，注明缺项。推断单列，不作为文献。

## 与其他能力分工

- 文献检索由 `catalyst-search` 负责;本技能不重复检索,仅消费其输出或基于内置知识给建议。
- 如需补查特定设计规律的出处,可用 WebSearch / WebFetch(可选,非必需)。

## 注意事项

- 建议须有据(内置方法论或所提供文献),不凭空断言。
- 实测活性不证明机理、未来性能或另一条件下的稳定性。
- 设计建议须附带可执行的验证路径(表征 / 测试),便于用户复核。
- **安全与权限**:默认情况下本技能仅*读取*自带 `references/`、`templates/`;不执行系统命令,除可选的 WebSearch / WebFetch 外不发起网络请求,仅用公开标识核查来源，不外传私有记录。**可选的自更新**:工作流第 4 步"动态回填"可*写入*本技能自身的 `references/design_methodology.md` 与 `references/methodology_registry.md` 以演进知识库——但**仅在您显式启用时**(例如"更新你的方法论")才会发生,且绝不会写入您自己的文件或项目目录。

## 示例

**目标**为酸性 OER η₁₀ 低于 200 mV、稳定超过 500 h，材料待选。

- **决定**。富晶界 RuO₂ 可进入对照筛选。先明确耐久指电极还是整槽、测试电流及允许漂移。暂不能判定联合达标。
- **证据**。L4.04 `[CS]` ★★，[He 等摘要](https://doi.org/10.1002/anie.202405798)报告 η₁₀ 为 187 mV，电极在 0.1 M HClO₄ 中运行超过 550 h。整槽在 100 mA cm⁻² 下测试 100 h，2 A cm⁻² 的极化点不能替代耐久测试。
- **设计推断**。L2.10 → `[EXP]` ★。在匹配载体与载量时比较高低晶界密度的 RuO₂，核对形貌、可达面积、溶解及约定电流下的电位漂移。若按面积归一后差异消失，削弱晶界特异活性解释。器件耐久另证。

## 项目主页

- **GitHub**:https://github.com/ANDYPENG09/catalyst-design-skill —— 源码、更新与 Issue 反馈。
- **配套技能**:https://github.com/ANDYPENG09/catalyst-search-skill —— 催化文献检索。
