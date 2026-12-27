# 催化剂设计方法论体系（分层 · 可追溯 · 可演进） | Catalyst Design Methodology System (Layered · Traceable · Evolvable)

> 本库按四层组织。更新须经用户明确授权，具体流程见 `methodology_update_protocol.md`。
> This four-layer knowledge base supports explicit, opt-in updates under `methodology_update_protocol.md`.

> 引用前查同编号台账。来源标签记录出处，星级仅限所列主张。新增假设单独标记，默认只读。
> Check each ID against the registry. Tags indicate provenance. Stars apply only to the cited claim. Tests and extrapolations remain proposals. Read-only by default.

---

## 来源标签体系（可追溯性约定）| Source-tag system (traceability convention)

| 标签 Tag | 来源 Provenance | 核查 Evidence check |
|---|---|---|
| `[CS]` | 可追溯的公开文献 / public literature, including catalyst-search | DOI, original endpoint, locator and conditions |
| `[AI]` | AI 或其他工具线索 / AI or tool lead | independently verify before use as evidence |
| `[EXT]` | 标准、专利、数据库等 / standard, patent, database or external record | issuing source, scope, edition or ID |
| `[EXP]` | 类比或经验推测 / analogy or conjecture | testable prediction, pending |

**置信度 | Confidence** — ★★★ independent, compatible sources supporting the same bounded claim, ★★ a traceable scoped report or method example, ★ lead or unverified inference only. 多个不同案例并列不能为同一结论加星。A review and its underlying study count once.

**条目编号 | Entry ID**：`层号.序号`（如 L1.03 / e.g., L1.03），与 `methodology_registry.md` 台账一一对应 / maps 1:1 to `methodology_registry.md`.

---

## L1 · 基础理论层（Theory）——为什么这样设计 | Why design this way

| 编号 ID | 方法论条目 Methodology entry | 来源 Src | 置信 Conf | 更新 Updated |
|---|---|---|---|---|
| L1.01 | **构效关系 / Structure–property** — 结构与性能关联须排除载量、传质和测试差异。<br>Use orbital occupancy and spin as candidate descriptors. Control loading, transport and protocol before attributing a performance gap. | [CS] | ★★ | 2026-12-28 |
| L1.02 | **d 带与吸附 / d-band** — Sabatier 原理用于提出吸附强弱假设。<br>Compare adsorption predictions against structure and composition controls. Tm/Sb–Ir oxide is a system-specific d-band interpretation. | [CS] | ★★ | 2026-12-28 |
| L1.03 | **电子与几何 / Electronic and geometric effects** — 酸性析氧中 Er 掺杂的钴氧化物可作案例。<br>Test electronic and geometric explanations separately. Er-doped cobalt oxide in acidic OER cannot rank their general importance. | [CS] | ★★ | 2026-12-28 |
| L1.04 | **机理分型 / Mechanism candidates** — 酸性 OER 比较吸附质与晶格氧路径。HER 比较 Volmer、Heyrovsky 与 Tafel 步。<br>For Ru oxide compare AEM and LOM evidence. In HER test water activation where relevant. A slope alone cannot assign the slow step. | [CS] | ★★ | 2026-12-28 |
| L1.05 | **活性与稳定性 / Activity and stability** — 用重构 NiIrOₓ 案例分别审查活性与耐久。<br>Track both endpoints during reconstruction. Transfer to ordered alloys or shells remains a hypothesis. | [CS] | ★★ | 2026-12-28 |
| L1.06 | **缺陷 / Defects** — 区分晶界与长程无序，控制面积与溶解。<br>Test grain boundaries and long-range disorder as separate RuO₂ hypotheses. Control for area and dissolution. | [CS] | ★★ | 2026-12-28 |
| L1.07 | **双功能界面 / Bifunctional interfaces** — 检验异质界面分工，比较各单相及物理混合物。<br>Probe water activation and OH removal at a 1T-MoS₂/Ni₃S₄ interface against component and mixture controls. | [CS] | ★ | 2026-12-28 |

## L2 · 方法工具层（Methods & Tools）——用什么手段实现 | What means to use

### 2A 合成方法库 | Synthesis library
| 编号 ID | 方法 Method | 适用/特点 Applicable / features | 来源 Src | 置信 Conf | 更新 Updated |
|---|---|---|---|---|---|
| L2.01 | 强静电吸附 / SEA | PtCo 特定载体案例，核对粒径分布与有序度。<br>Sub-3 nm L1₀-PtCo was reported for one SEA route. Check support and dispersion. | [CS] | ★★ | 2026-12-28 |
| L2.02 | 低熔点金属 / Low-melting dopants | 比较 Ga、Sn 等对特定 PtM 有序化的影响。<br>Low-melting dopants promoted ordering in the studied Pt alloys. Assess composition, diffusion model and size separately. | [CS] | ★★★ | 2026-12-28 |
| L2.03 | 配体锚定 / Aniline | 苯胺辅助 PtCo/NC 研究报告 XRD 有序度最高 89.8%。<br>Reported XRD estimate up to 89.8% in PtCo/NC. Compare its fitting method and ligand-free control. | [CS] | ★★ | 2026-12-28 |
| L2.04 | 双金属前驱体 / Bimetallic precursor | 特定 PtCo 案例约 6 nm、有序度约 80%。<br>One complex-derived PtCo system reports about 6 nm and ~80% ordering. Verify composition and size dispersion separately. | [CS] | ★★ | 2026-12-28 |
| L2.05 | 焦耳热 / Joule heating | 核对热历程、粒径和相组成，不能假定防烧结。<br>Review rapid heating as a route. Check thermal history, phase and sintering experimentally. | [CS] | ★★ | 2026-12-28 |
| L2.06 | 模板 / Templating | 硬模板 Fe–N@C 案例，核对不同孔径的可达性。<br>Compare pore accessibility in hard-templated Fe–N@C. Soft templates require separate evidence. | [CS] | ★★ | 2026-12-28 |
| L2.07 | 微波与连续流 / Microwave flow | 已有 Pd、Pd@Pt 流动合成案例，放大另证。<br>Continuous microwave studies include carbon-supported Pd and Pd@Pt. Verify distribution and throughput at the proposed scale. | [CS] | ★★ | 2026-12-28 |
| L2.08 | 改进 Adams 法 / Modified Adams fusion | IrO₂ 制备方法案例，无核壳顺序依据。<br>The IrO₂ example supports a route family. It establishes no Ru core deposition sequence. | [CS] | ★★ | 2026-12-28 |
| L2.09 | 掺杂与后处理 / Doping and treatment | 区分掺杂与缺陷贡献。<br>Separate N/S co-doping from lattice defects in nanotubes. Test additional processing independently. | [CS] | ★★ | 2026-12-28 |
| L2.10 | 晶界与无序 / Boundaries and disorder | 分别考察富晶界和 B 诱导无序。<br>Compare grain-boundary-rich and B-modified disordered RuO₂ with their own controls. Check acid and durability conditions. | [CS] | ★★ | 2026-12-28 |

### 2B 表征与计算工具 | Characterization & computation
| 编号 ID | 工具 Tool | 用途 Use | 来源 Src | 置信 Conf | 更新 Updated |
|---|---|---|---|---|---|
| L2.20 | XRD / HAADF-STEM | XRD 超晶格衍射与局部原子像互证。<br>Compare ensemble ordering evidence with local HAADF-STEM images. Check orientation and sampling before inferring a bulk order parameter. | [CS] | ★★ | 2026-12-28 |
| L2.21 | XPS / EXAFS | 区分表面谱与局部配位拟合。<br>Separate surface-sensitive XPS shifts from modelled EXAFS coordination. Neither identifies long-range order alone. | [CS] | ★★ | 2026-12-28 |
| L2.22 | Raman / DEMS | 原位 Raman 与同位素 DEMS 分别提供谱学和来源信息。<br>Raman can track species. Assess oxygen provenance with tracer controls. Ni-based isotope evidence cannot establish a Ru pathway. | [CS] | ★★ | 2026-12-28 |
| L2.23 | DFT / ML | DFT 描述符与预测分开，机器学习须独立检验。<br>Separate calculated barriers and descriptors (ΔG_H*, d-band) from measurements. Validate any ML prediction on held-out materials. | [CS] | ★★ | 2026-12-28 |
| L2.24 | Materials Project | 候选结构需记录 ID、版本与许可。<br>Record material ID, calculation type, version and reuse terms. Verify a proposed phase against the specimen. | [EXT] | ★★ | 2026-12-28 |

### 2C 结构设计手段 | Structural design
| 编号 ID | 手段 Means | 内容 Content | 来源 Src | 置信 Conf | 更新 Updated |
|---|---|---|---|---|---|
| L2.30 | 尺寸效应 / Size | 不同 PtCo 尺度均有研究，不能脱离体系排序。<br>Compare size distributions, accessible area and durability at matched loading before judging a size optimum. | [CS] | ★★ | 2026-12-28 |
| L2.31 | 金属间有序化 / Ordering | 设置同成分、近粒径的无序对照。<br>Test L1₀-PtCo against a disordered control at comparable size, loading and composition. Assess leaching separately. | [CS] | ★★ | 2026-12-28 |
| L2.32 | 核壳 / Core–shell | Ru 核与部分氧化的 Ir 壳是文献结构。<br>Ru core and partially oxidized Ir shell. Interfacial redistribution is the authors’ interpretation. Verify shell coverage and dissolution. | [CS] | ★★ | 2026-12-28 |
| L2.33 | 载体 / Supports | 分级孔氮碳的锌空气电池研究线索。<br>Check whether a hierarchical N-carbon acts as catalyst or support before transferring a zinc–air result. | [CS] | ★ | 2026-12-28 |
| L2.34 | 单原子与双原子 / Single and dual sites | Fe 单原子诱导 PtCoFe 的研究线索，双原子另证。<br>Check Fe single atoms in PtCoFe formation. A dual-site mechanism requires separate structural evidence. | [CS] | ★ | 2026-12-28 |

## L3 · 技术参数层（Parameters）——参数证据 | Parameter evidence

| 编号 ID | 参数 Parameter | 适用条件与限制 Conditions and limits | 来源 Src | 置信 Conf | 更新 Updated |
|---|---|---|---|---|---|
| L3.01 | 退火温度 / Ordering temperature | PtM 掺杂与苯胺辅助 PtCo 的温度不能拼为通用窗口。<br>Reported contexts include ≤450 °C for specific doped alloys and 650 °C for aniline-assisted PtCo. Verify actual phase, history and size separately. | [CS] | ★★ | 2026-12-28 |
| L3.02 | 冷却 / Cooling | 冷却历史的影响待验证，未确立通用速率。<br>Test whether cooling history affects domain growth for the chosen alloy. A patent example with natural cooling cannot establish a rate threshold. | [EXP] | ★ | 2026-12-28 |
| L3.03 | 气氛 / Atmosphere | 记录已验证条件与实际相变。<br>Check oxidation, sintering and support retention against measured history. A reducing environment alone does not guarantee dispersion. | [CS] | ★★ | 2026-12-28 |
| L3.04 | 粒径 / Size target | 目标与应用相关，亚 3 nm 和约 6 nm 为不同研究。<br>Sub-3 nm and ~6 nm PtCo are separate study cases. Compare surface accessibility, stability and device loading. | [CS] | ★★ | 2026-12-28 |
| L3.05 | 掺杂量 / Doping level | 区分名义投料与实测含量。<br>Hypothesis only. Dopant fraction may trade ordering against activity. Check measured composition and site occupancy before proposing a range. | [EXP] | ★ | 2026-12-28 |
| L3.06 | 组分配比 / Composition | 区分 L1₀-PtCo 理想式与表面、体相和投料。<br>Use PtCo's nominal 1:1 formula as a phase hypothesis. Measure surface and bulk ratios independently. No feed ratio inferred. | [CS] | ★★ | 2026-12-28 |
| L3.07 | 后处理 / Post-treatment | 脱合金后表面组成需复核。<br>Check Pt enrichment after dealloying against bulk loss. Quenching and support effects require separate evidence. | [CS] | ★ | 2026-12-28 |

## L4 · 实践验证层（Validation）——如何证明有效 | How to prove it works

| 编号 ID | 验证项 Validation | 规范/基准 Spec / benchmark | 来源 Src | 置信 Conf | 更新 Updated |
|---|---|---|---|---|---|
| L4.01 | 分级验证 / Test tiers | ORR 可分别比较薄膜 RDE 与 MEA。<br>For fuel-cell ORR, report RDE and MEA separately. State ECSA method, mass basis and site-count model for any TOF. Choose reaction-specific validation elsewhere. | [CS] | ★★ | 2026-12-28 |
| L4.02 | 标准范围 / Standards | 按对象核对版次、范围和条款。<br>PEM water electrolysis leads for anode catalysts and MEAs respectively. Check authoritative text and edition before use. No fuel-cell ORR applicability inferred. | [EXT] | ★ | 2026-12-28 |
| L4.03 | ORR 历史目标 / Historical ORR target | 美国 DOE 交通用电催化剂 2020 目标，按 PGM 计。<br>2020 target of 0.44 A/mg PGM at 900 mV IR-free. Match protocol and denominator before comparing. No RDE cutoff implied. | [EXT] | ★★ | 2026-12-28 |
| L4.04 | 酸性 OER / Acidic OER | GB-RuO₂ 的 η₁₀ 与整槽寿命分开。<br>GB-RuO₂ η₁₀ = 187 mV. PEM cell 1.669 V at 2 A cm⁻². Its 100 h hold was at 100 mA cm⁻². Check loading and iR treatment. | [CS] | ★★ | 2026-12-28 |
| L4.05 | 碱性 HER / Alkaline HER | CoS₂ 针阵列碳布电极为单例。<br>CoS₂ on carbon cloth in 1 M KOH, 121 mV at 10 mA cm⁻². Verify area, loading and correction before comparison. | [CS] | ★★ | 2026-12-28 |
| L4.06 | 有序度 / Ordering validation | 核实波长、物相、取向及强度模型。<br>For L1₀-PtCo check (001)/(110) superlattice reflections against wavelength and phase model. Check texture, intensity corrections and local STEM sampling. | [CS] | ★★ | 2026-12-28 |
| L4.07 | 耐久 / Durability | 区分加速循环与恒流时长。<br>Match waveform, limits and retention basis for ADT. For acidic OER pair activity with dissolution evidence such as ICP-MS. Avoid cycle-to-hour conversion. | [CS] | ★★ | 2026-12-28 |
| L4.08 | 放大 / Scale-up | 特定合金报道十克级，规模与重复性分证。<br>Ten-gram scale was reported for a particular Pt alloy strategy. Independently verify recovery, quality and run variation for the intended scale. | [CS] | ★★ | 2026-12-28 |

---

## 使用规则 | Usage rules

1. 先查[台账](methodology_registry.md)的状态与证据位置。仅 active 的限定结论可作依据。pending 仅作线索。Check scope and status. Cite an active claim only within its source conditions. A missing or mismatched record is unresolved.
2. 用户矩阵与条目冲突时，并列原始条件、分母、测量或计算类型和方法限制。Compare source quality and protocol fit. Keep conflicts visible. A newer paper or higher rating alone cannot resolve them.
3. 推断和跨体系迁移另标 `[EXP]`。Mark proposed transfers separately and include a discriminating experiment. Never present literature conditions as operating settings.
4. 仅用户明确要求更新知识库时才按[更新规则](methodology_update_protocol.md)处理。No changes to either file without an explicit knowledge-base update request.
