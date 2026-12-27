# 催化剂设计建议书（模板）| Catalyst Design Proposal (template)

> 本模板为 catalyst-design 的标准输出格式。若消费了 catalyst-search 的文献矩阵，请在"文献支撑"列明对应文献序号（与 literature_matrix 序号一致）。
> This is catalyst-design's standard output format. If you consumed catalyst-search's matrix, cite the matching literature numbers (consistent with literature_matrix) under "Literature support".

## 设计目标 | Design goal
- 反应类型 | Reaction type：___（HER / OER / ORR / PEMWE / 光催化 / photocatalysis）
- 材料体系 / 性能诉求 | Material system / performance need：___
- 介质、工况、目标值及容差 | Medium, configuration, target and tolerance：___
- 证据未覆盖的项目标待验证，不适用项可省略。Mark gaps explicitly and omit irrelevant fields.

## 一、组分选择 | I. Composition selection
- 活性组分 | Active component：___（依据 | basis：___）
- 载体 | Support：___（依据 | basis：___）
- 助剂/掺杂 | Promoter/dopant：___

## 二、结构设计 | II. Structural design
- 几何结构 | Geometry：尺寸 / 分散度 / 有序化 / 核壳（建议 | suggestion：___）
  - size / dispersion / ordering / core-shell
- 电子结构 | Electronic：掺杂 / MSI 调控（建议 | suggestion：___）
  - doping / MSI tuning
- 载体结构 | Support structure：孔道 / 缺陷（建议 | suggestion：___）
  - pores / defects

## 三、合成策略 | III. Synthesis strategy
- 推荐方法 | Recommended method：___（如 SEA / Joule heating / 模板法 / 微波辅助 / e.g., SEA / Joule heating / templating / microwave）
- 选择理由 | Rationale：___

## 四、条件与适用范围 | IV. Conditions and scope
- 文献体系、条件、证据位置 | Study system, reported conditions and locator：___
- 未验证的迁移假设 | Transfer assumption and uncertainty：___
- 评价依据、适用对象及版本 | Protocol, scope and edition if verified：___

## 五、验证建议 | V. Validation suggestions
- 表征 | Characterization：XRD 晶相与相干畴 / phase and coherent domains, TEM 粒子与取样 / particles and sampling, XPS 表面化学 / surface chemistry
- 按反应选终点 | Reaction-specific endpoints：___（如 ORR 半电池与器件分列，OER 活性、溶解与恒流耐久分列 / separate ORR half-cell and device data, or OER activity, dissolution and holds）
- 介质、载量、分母、校正、判据 | Medium, loading, denominator, corrections and criterion：___
- 对照、相反预测及下一步 | Control, falsifying result and next decision：___

## 六、方法论溯源（每条建议标注依据）| VI. Methodology traceability (cite basis per suggestion)
> 依据 catalyst-design 四层方法论体系，标注每条关键建议所用条目编号与来源标签，便于审核。
> Per catalyst-design's four-layer system, label each key suggestion's entry ID and source tag for audit.

| 建议要点 Suggestion | 方法论编号 Methodology ID | 来源标签 Src tag | 置信 Conf | DOI/出处 DOI/source |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

来源标签 | Source tags：[CS] 可追溯公开文献 / [AI] 用户经 AI·skill 获取 / [EXT] 外部渠道 / [EXP] 经验推测。
Source tags: [CS] public literature / [AI] user via AI·skill / [EXT] external / [EXP] empirical guess.

## 七、文献支撑 | VII. Literature support
- [1] 作者 Authors. 题名 Title[J]. 期刊 Journal, 年 Year, 卷(期) Volume(issue), 页码或文章号 Pages or article ID. DOI or verified URL.
- 对应矩阵行号、证据位置、可支持的结论及限制 | Matrix row, locator, scoped claim and limits：___
- 缺项标未核实。推断另列，不编文献。Mark gaps unverified. Keep hypotheses outside the bibliography.

## 八、可回填的新规律（供方法论演进）| VIII. New rules to backfill (for evolution)
> 默认仅列候选。仅在明确要求更新知识库且通过核查时才同步两表。
> List proposals only. Update both tables only after explicit opt-in and verification per `references/methodology_update_protocol.md`.

- 新条目 | New entry：___｜层级 | Layer：___｜来源 | Source：___｜置信 | Conf：___｜状态 | Status：pending/active

---
*说明：本建议基于分层方法论体系与（可选的）文献检索结果生成；具体合成须以小试验证，并遵守安全与环保规范。*
*Note: this proposal is generated from the layered methodology system and (optional) literature search; actual synthesis must be validated by experiment and follow safety & environmental rules.*
