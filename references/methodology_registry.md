# 方法论条目台账（Traceability Registry）

> 用途：为 `design_methodology.md` 中每条方法论提供**可审计的来源记录**，支持后续审核、更新与淘汰。
> Purpose: an **auditable source record** for every entry in `design_methodology.md`, supporting later review, update, and retirement.
> 每次更新方法论时，按 `methodology_update_protocol.md` 在此同步追加/修改一行。
> On every methodology update, append/modify a row here per `methodology_update_protocol.md`.
> 状态：active（生效）/ superseded（被取代）/ deprecated（废弃）/ pending（待验证）。
> Status: active (in effect) / superseded (replaced) / deprecated (obsolete) / pending (to verify).

仅 active 的限定事实可引用。pending 包括仅凭题名定位的线索及未经核实的适用性。星级不适用于跨体系推断。
Only active, scoped facts count as support. Pending entries are search leads, including title-only matches. General checks in the method table are proposals. An indexed abstract cannot verify unseen methods.

## 台账主表 | Registry master table

| 编号 ID | 摘要 Summary | 层级 Layer | 来源标签 Src | 具体出处 / DOI / 标准号 Specific source / DOI / standard | 置信 Conf | 更新日期 Updated | 状态 Status |
|---|---|---|---|---|---|---|---|
| L1.01 | 构效关系 / Structure–property | L1 理论 | [CS] | [10.1021/acsnano.2c08919](https://doi.org/10.1021/acsnano.2c08919) review, transition metals | ★★ | 2026-12-28 | active |
| L1.02 | d 带与吸附 / d-band | L1 理论 | [CS] | [10.1039/D4CY00550C](https://doi.org/10.1039/D4CY00550C) abstract, Tm and Ir 5d | ★★ | 2026-12-28 | active |
| L1.03 | 电子与几何 / Electronic and geometric effects | L1 理论 | [CS] | [10.1021/acscatal.4c03088](https://doi.org/10.1021/acscatal.4c03088) abstract, Er–Co₃O₄ | ★★ | 2026-12-28 | active |
| L1.04 | 机理分型 / Mechanism candidates | L1 理论 | [CS] | [10.3390/molecules29020537](https://doi.org/10.3390/molecules29020537) acidic OER review + [10.1021/acscentsci.3c01439](https://doi.org/10.1021/acscentsci.3c01439) HER abstract, fit sensitivity | ★★ | 2026-12-28 | active |
| L1.05 | 活性与稳定性 / Activity and stability | L1 理论 | [CS] | [10.1038/s41467-024-54987-4](https://doi.org/10.1038/s41467-024-54987-4) abstract, W–O and NiIrOₓ | ★★ | 2026-12-28 | active |
| L1.06 | 缺陷 / Defects | L1 理论 | [CS] | [10.1002/anie.202405798](https://doi.org/10.1002/anie.202405798) GB and [10.1002/anie.202411603](https://doi.org/10.1002/anie.202411603) disorder, separate abstracts | ★★ | 2026-12-28 | active |
| L1.07 | 双功能界面 / Bifunctional interfaces | L1 理论 | [CS] | [10.1039/D3CY00616F](https://doi.org/10.1039/D3CY00616F) title, mechanistic lead | ★ | 2026-12-28 | pending |
| L2.01 | 强静电吸附 / SEA | L2 方法 | [CS] | [10.1016/j.nanoen.2020.105465](https://doi.org/10.1016/j.nanoen.2020.105465) abstract, PtCo | ★★ | 2026-12-28 | active |
| L2.02 | 低熔点金属 / Low-melting dopants | L2 方法 | [CS] | [10.1038/s41467-023-41590-2](https://doi.org/10.1038/s41467-023-41590-2) Fig. 2, diffusion models + [10.1038/s41563-024-01901-4](https://doi.org/10.1038/s41563-024-01901-4) abstract, PtM | ★★★ | 2026-12-28 | active |
| L2.03 | 配体锚定 / Aniline | L2 方法 | [CS] | [10.1016/j.apsusc.2026.166776](https://doi.org/10.1016/j.apsusc.2026.166776) abstract, PtCo/NC | ★★ | 2026-12-28 | active |
| L2.04 | 双金属前驱体 / Bimetallic precursor | L2 方法 | [CS] | [10.1002/anie.9440254](https://doi.org/10.1002/anie.9440254) abstract, medium-sized PtCo | ★★ | 2026-12-28 | active |
| L2.05 | 焦耳热 / Joule heating | L2 方法 | [CS] | [10.1016/j.isci.2025.114602](https://doi.org/10.1016/j.isci.2025.114602) review, ultrafast heating | ★★ | 2026-12-28 | active |
| L2.06 | 模板 / Templating | L2 方法 | [CS] | [10.1039/D5NH00300H](https://doi.org/10.1039/D5NH00300H) abstract, mesoporous Fe–N@C | ★★ | 2026-12-28 | active |
| L2.07 | 微波与连续流 / Microwave flow | L2 方法 | [CS] | [10.1039/C9RA10140C](https://doi.org/10.1039/C9RA10140C) abstract, flow reactor | ★★ | 2026-12-28 | active |
| L2.08 | 改进 Adams 法 / Modified Adams fusion | L2 方法 | [CS] | [10.3390/catal9040318](https://doi.org/10.3390/catal9040318) abstract, IrO₂ | ★★ | 2026-12-28 | active |
| L2.09 | 掺杂与后处理 / Doping and treatment | L2 方法 | [CS] | [10.1016/j.ijhydene.2023.05.189](https://doi.org/10.1016/j.ijhydene.2023.05.189) abstract, N/S carbon nanotubes | ★★ | 2026-12-28 | active |
| L2.10 | 晶界与无序 / Boundaries and disorder | L2 方法 | [CS] | [10.1002/anie.202405798](https://doi.org/10.1002/anie.202405798) GB + [10.1002/anie.202411603](https://doi.org/10.1002/anie.202411603) LD-B, abstracts | ★★ | 2026-12-28 | active |
| L2.20 | XRD / HAADF-STEM | L2 工具 | [CS] | [10.1038/s41467-026-73971-8](https://doi.org/10.1038/s41467-026-73971-8) PtCo, text on Supplementary Fig. 19 and microscopy | ★★ | 2026-12-28 | active |
| L2.21 | XPS / EXAFS | L2 工具 | [CS] | [10.1038/s41467-021-23705-9](https://doi.org/10.1038/s41467-021-23705-9) Pt₁/CoBOₓ spectroscopy, Fig. 2 and EXAFS discussion, method example only | ★★ | 2026-12-28 | active |
| L2.22 | Raman / DEMS | L2 工具 | [CS] | [10.1021/acscatal.4c03088](https://doi.org/10.1021/acscatal.4c03088) Raman and [10.1002/anie.202101698](https://doi.org/10.1002/anie.202101698) Ni-based DEMS, abstracts | ★★ | 2026-12-28 | active |
| L2.23 | DFT / ML | L2 工具 | [CS] | [10.1038/s41467-023-41590-2](https://doi.org/10.1038/s41467-023-41590-2) Fig. 2, DFT diffusion barriers only | ★★ | 2026-12-28 | active |
| L2.24 | Materials Project | L2 工具 | [EXT] | [Materials Project FAQ](https://docs.materialsproject.org/frequently-asked-questions), citation and predictions | ★★ | 2026-12-28 | active |
| L2.30 | 尺寸效应 / Size | L2 结构 | [CS] | [10.1016/j.nanoen.2020.105465](https://doi.org/10.1016/j.nanoen.2020.105465) and [10.1002/anie.9440254](https://doi.org/10.1002/anie.9440254) abstracts, different PtCo systems | ★★ | 2026-12-28 | active |
| L2.31 | 金属间有序化 / Ordering | L2 结构 | [CS] | [10.1038/s41467-023-41590-2](https://doi.org/10.1038/s41467-023-41590-2) PtCo ordering, abstract | ★★ | 2026-12-28 | active |
| L2.32 | 核壳 / Core–shell | L2 结构 | [CS] | [10.1016/j.chempr.2018.11.010](https://doi.org/10.1016/j.chempr.2018.11.010) abstract, acidic OER | ★★ | 2026-12-28 | active |
| L2.33 | 载体 / Supports | L2 结构 | [CS] | [10.1039/D4QI00637B](https://doi.org/10.1039/D4QI00637B) title, zinc–air lead | ★ | 2026-12-28 | pending |
| L2.34 | 单原子与双原子 / Single and dual sites | L2 结构 | [CS] | [10.1002/adfm.202522854](https://doi.org/10.1002/adfm.202522854) title, ternary PtCoFe lead | ★ | 2026-12-28 | pending |
| L3.01 | 退火温度 / Ordering temperature | L3 参数 | [CS] | [10.1038/s41563-024-01901-4](https://doi.org/10.1038/s41563-024-01901-4) and [10.1016/j.apsusc.2026.166776](https://doi.org/10.1016/j.apsusc.2026.166776) abstracts, distinct strategies | ★★ | 2026-12-28 | active |
| L3.02 | 冷却 / Cooling | L3 参数 | [EXP] | [CN110404555A](https://patents.google.com/patent/CN110404555A/zh) examples, natural cooling only. Rate effect unverified | ★ | 2026-12-28 | pending |
| L3.03 | 气氛 / Atmosphere | L3 参数 | [CS] | [10.3390/ma11081473](https://doi.org/10.3390/ma11081473) §§2.4, 3.1 Pt/PtNi annealing, coarsening | ★★ | 2026-12-28 | active |
| L3.04 | 粒径 / Size target | L3 参数 | [CS] | [10.1016/j.nanoen.2020.105465](https://doi.org/10.1016/j.nanoen.2020.105465) and [10.1002/anie.9440254](https://doi.org/10.1002/anie.9440254) abstracts | ★★ | 2026-12-28 | active |
| L3.05 | 掺杂量 / Doping level | L3 参数 | [EXP] | No direct dose window. Verify for target material | ★ | 2026-12-28 | pending |
| L3.06 | 组分配比 / Composition | L3 参数 | [CS] | [10.1016/j.nanoen.2020.105465](https://doi.org/10.1016/j.nanoen.2020.105465) abstract, L1₀-PtCo phase label only | ★★ | 2026-12-28 | active |
| L3.07 | 后处理 / Post-treatment | L3 参数 | [CS] | [10.1016/j.mcat.2025.115122](https://doi.org/10.1016/j.mcat.2025.115122) title, PtCo/C dealloying lead | ★ | 2026-12-28 | pending |
| L4.01 | 分级验证 / Test tiers | L4 验证 | [CS] | [10.3390/ma11081473](https://doi.org/10.3390/ma11081473) §§3.2–3.3 ORR | ★★ | 2026-12-28 | active |
| L4.02 | 标准范围 / Standards | L4 验证 | [EXT] | T/CASMES 400-2024 and T/CRES 0030-2025, titles only. Clauses unverified | ★ | 2026-12-28 | pending |
| L4.03 | ORR 历史目标 / Historical ORR target | L4 验证 | [EXT] | [DOE component targets](https://www.energy.gov/cmei/fuels/doe-technical-targets-polymer-electrolyte-membrane-fuel-cell-components), transportation electrocatalysts, mass activity row, footnote e, P.1 | ★★ | 2026-12-28 | active |
| L4.04 | 酸性 OER / Acidic OER | L4 验证 | [CS] | [10.1002/anie.202405798](https://doi.org/10.1002/anie.202405798) abstract, electrode and PEMWE endpoints | ★★ | 2026-12-28 | active |
| L4.05 | 碱性 HER / Alkaline HER | L4 验证 | [CS] | [10.1039/D1NR03221F](https://doi.org/10.1039/D1NR03221F) abstract, NAs@C | ★★ | 2026-12-28 | active |
| L4.06 | 有序度 / Ordering validation | L4 验证 | [CS] | [10.1038/s41467-026-73971-8](https://doi.org/10.1038/s41467-026-73971-8) text on Supplementary Fig. 19 | ★★ | 2026-12-28 | active |
| L4.07 | 耐久 / Durability | L4 验证 | [CS] | [10.1021/acs.jpcb.7b07047](https://doi.org/10.1021/acs.jpcb.7b07047) abstract, Ru dissolution + [10.1002/anie.202405798](https://doi.org/10.1002/anie.202405798) abstract, hold | ★★ | 2026-12-28 | active |
| L4.08 | 放大 / Scale-up | L4 验证 | [CS] | [10.1038/s41563-024-01901-4](https://doi.org/10.1038/s41563-024-01901-4) abstract, Pt-M-M′ scale | ★★ | 2026-12-28 | active |

## 变更记录（Change Log）
| 日期 Date | 编号 ID | 变更 Change | 说明 Note |
|---|---|---|---|
| 2026-07-22 | L1–L4(初始部分) | 初始建库<br>Initial build | 从公开文献提炼四维方法论<br>Four-dimension methodology from public literature |
| 2026-07-23 | 全表 All | 体系化重构<br>Systematic rebuild | 升级为四层体系；融合 catalyst-search 检索文献([CS])；增加来源标签/置信度/状态；新增 HER/OER/PtCo 相关条目<br>Upgraded to 4-layer; fused catalyst-search [CS]; added source/confidence/status; new HER/OER/PtCo entries |
| 2026-07-23 | L1.01/L1.03/L1.05/L2.05-09/L2.32/L2.33/L3.07 | 来源补检<br>Source backfill | 经 catalyst-search 补检公开文献后升级为 [CS]，补 DOI<br>Upgraded to [CS] via catalyst-search backfill with DOIs |
| 2026-12-28 | L1–L4 | 来源与置信度核对 / Source audit | Scoped claims and linked locators. Flagged unresolved leads. Reconciled IDs, ratings, statuses and dates with method tables. |

> **审计入口 | Audit entry**：如需核查某条方法论依据，按"编号→本表→具体出处/DOI"逐级溯源。
> To audit an entry's basis, trace "ID → this table → specific source/DOI".
