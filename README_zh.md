<a href="https://simon-tisa.github.io/KAN-Medical-Imaging-Review/"><img src="assets/figures/hero_banner.svg" width="100%" alt="KAN-MedIA Evidence Atlas · 138 medical imaging studies" /></a>

**[打开证据图谱 ↗](https://simon-tisa.github.io/KAN-Medical-Imaging-Review/)** · [期刊原文](https://doi.org/10.1016/j.compmedimag.2026.102827) · [补充表 S1–S4](data/) · [完整研究目录](docs/CATALOG_138_STUDIES.md) · [English](README.md)

## 医学图像分析中的 Kolmogorov–Arnold 网络综述

[A review of Kolmogorov–Arnold networks for medical image analysis](https://doi.org/10.1016/j.compmedimag.2026.102827)<br>
**Jieyun Bai**<sup>1,&#42;</sup> · **Zhongguo Cai**<sup>1</sup> · Rongshun Yang · Karim Lekadir · Shuo Li<sup>&#42;</sup><br>
¹ Jieyun Bai 与 Zhongguo Cai 为共同第一作者，贡献相同。&#42; 通讯作者。<br>
*Computerized Medical Imaging and Graphics* · 136 (2026) 102827 · [DOI](https://doi.org/10.1016/j.compmedimag.2026.102827)

**模型表现更好，KAN 贡献了多少？** 我们整理了 138 项研究。其中 68 项报告整体模型优于对照，但这 68 项中只有 **28 项** 为 KAN 本身的贡献提供了中等强度的证据。另 40 项同时改动了其他模块或缺少合适的对照。全部研究中，没有一项达到最严格的 A 级标准。

| 研究问题 | 在网页中探索 |
| :--- | :--- |
| 每项研究的证据等级如何确定？ | [筛选 138 项研究，查看分级依据并导出数据](https://simon-tisa.github.io/KAN-Medical-Imaging-Review/#explorer) |
| KAN 的边函数如何变化？ | [调整五种基函数的参数，与固定激活函数比较](https://simon-tisa.github.io/KAN-Medical-Imaging-Review/#sandbox) |
| 如何设计一组可比较的实验？ | [检查对照条件，生成 16 项报告清单](https://simon-tisa.github.io/KAN-Medical-Imaging-Review/#advisor) |

<details>
<summary>展开论文图 4 和证据筛选过程</summary>

<div align="center">
  <img src="assets/paper_figures/fig4_review_overview.png" alt="Fig. 4 — 综述五维全景框架图" width="100%" />
  <p><em><strong>论文原图 Fig. 4（研究全景框架）：</strong>从表示理论与架构定位、模块化 KAN 工具箱（A–D）、核心医学影像任务应用，到评估/可解释性/部署规范与未来可检验研究方向（示意缩略图源自公开数据集 MedMNIST/BreastMNIST、BUSI 与 Brain Tumor MRI；源自 Bai et al., CMIG 136 (2026) 102827, © 2026 Elsevier Ltd.，仅作非商业学术导读展示，不包含在代码 MIT 协议内）。</em></p>
</div>

### 证据概览

1. **全链路可审计证据重构（`5,108 → 138`）**：系统检索 Crossref、Europe PMC、arXiv 与 OpenAlex 共 `5,108` 条记录，两轮去重后对 `3,029` 条记录逐一完成题录初筛（[`表 S4`](data/S4_title_abstract_screening_ledger.csv)），追踪评估 `162` 份报告（[`表 S2`](data/S2_report_level_screening_ledger.csv)），最终合并同实验多版本后纳入 **`138` 项独立医学影像研究**（其中 **Tier A 直接影像/体数据/信号输入 `127` 项**，**Tier B 医学影像显式派生定量/图表示 `11` 项**）。
2. **表面报喜 ≠ KAN 独立贡献（核心发现）**：在 `138` 项研究中，虽有 `68` 项报告全模型优于主对比基线（另有 `30` 项混合/折中、`4` 项无增益/劣于基线、`36` 项不可比），但 **没有任何一项（`0 / 138`）满足最严格的 A 级完整预算匹配析因归因标准**！仅 `48` 项提供了 **B 级中等独立证据**，而 `46` 项同时叠加了注意力、Mamba 状态空间块或多尺度融合等混杂改动（**C 级弱/复合证据**），`44` 项归因证据不足（**D 级**）。
3. **局部受控模块 > 盲目替换成熟主干**：现有证据表明，KAN 更适合作为**任务条件化的有界功能模块**嵌入成熟的 CNN、Transformer、Mamba 或物理驱动管线中进行受控测试，而非直接全面取代优化成熟的视觉主干网络。
4. **函数可观察 ≠ 临床可解释**：KAN 的一维可学习边函数提供了**结构级函数透明性（Functional transparency）**，但要上升为**模型可解释性**与**临床可解释性**，仍需严格的数值保真度、跨随机种子稳定性、概率校准及临床医生工作流验证。

</details>

## 本地预览

在仓库根目录直接打开 `docs/index.html`，或运行 `python3 -m http.server 8000 -d docs`，然后访问 `http://localhost:8000`。图谱支持中英文、深浅色模式和离线浏览。报告清单记录自查进度，证据分级仍需逐项审查实验方法与结果。

---

## 1. 证据重构与 138 项独立研究定量统计

<table>
  <tr>
    <td width="52%" align="center">
      <img src="assets/paper_figures/fig3_evidence_composition.png" alt="Fig. 3 — 138 项研究任务与输入层级构成" width="100%" />
      <br /><sub><strong>论文原图 Fig. 3：</strong>内环为输入层级（Tier A: 127, Tier B: 11），外环为 7 类核心医学图像分析任务分布。</sub>
    </td>
    <td width="48%" align="center">
      <img src="assets/paper_figures/fig2_publication_trend.png" alt="Fig. 2 — 年度发表趋势" width="100%" />
      <br /><sub><strong>论文原图 Fig. 2：</strong>138 项独立研究首次公开报告年份分布（2026 年截至 2 月 28 日检索窗口）。</sub>
    </td>
  </tr>
</table>

<div align="center">
  <img src="assets/figures/attribution_synthesis.svg" alt="表 S1 交叉统计合成看板：全模型方向 vs KAN 归因证据 & 任务 x 模块分布" width="100%" />
</div>

<details>
<summary><strong>点击展开论文原图 Fig. 1 — PRISMA 回顾性证据重构与筛选全流程图（5,108 → 138）</strong></summary>
<br />
<div align="center">
  <img src="assets/paper_figures/fig1_prisma_flow.png" alt="Fig. 1 — PRISMA 筛选流程图" width="82%" />
</div>
</details>

---

## 2. 理论基础与四大 KAN 模块化集成机制（`A–D`）

<div align="center">
  <img src="assets/paper_figures/fig7_pipeline_integration.png" alt="Fig. 7 — 医学影像流水线中的四类 KAN 插入位置" width="100%" />
  <p><em><strong>论文原图 Fig. 7：</strong>端到端医学影像分析管线中的四类典型 KAN 插入位置（机制 A–D）。</em></p>
</div>

<table>
  <tr>
    <td width="46%" align="center">
      <img src="assets/paper_figures/fig5_mlp_vs_kan.png" alt="Fig. 5 — MLP 与 KAN 结构对比" width="100%" />
      <br /><sub><strong>论文原图 Fig. 5：</strong>传统 MLP（节点固定激活+边标量权重）与 KAN（边可学习一维函数 φ(x)）对比。</sub>
    </td>
    <td width="54%" align="center">
      <img src="assets/paper_figures/fig6_kan_variants_streams.png" alt="Fig. 6 — KAN 代表性变体与医学影像应用流" width="100%" />
      <br /><sub><strong>论文原图 Fig. 6：</strong>从效率优化、基函数设计与视觉混合变体到四大医学影像应用流。</sub>
    </td>
  </tr>
</table>

- **机制 A — 骨干级融合 (`n = 33`, `23.9%`)**：在主干编码器中重复堆叠 KANConv 或 KAN 注意力层（如 `MedViT V2`、`MedKAN`、`KACNet`、`DEQ-KAN`）。高分辨率阶段重复求值基函数开销较大，需严格匹配参数与算力预算。
- **机制 B — 瓶颈 / Token 级融合 (`n = 84`, `60.9%`)**：保留成熟卷积/ViT/Mamba 编码器，仅在 U 型网络低分辨率瓶颈层、跳跃融合或潜在 Token 处嵌入 KAN（如 `U-KAN`、`KM-UNet`、`KEU-Net`、`UKAN-EP`、`Semi-KAN`）。目前在医学图像分割中最为主流，最易于做单模块替换消融。
- **机制 C — 物理先验与隐式神经表征模块 (`n = 6`, `4.3%`)**：在已知物理前向算子或连续形变速度场中引入领域匹配的基函数（如 `CEST-LKAN` 洛伦兹谱线拟合、`KAN-INR` / `KAN-IDIR` 配准、`TC-KANRecon` 重建）。需同时设置通用样条基与固定激活 MLP-INR 双重对照。
- **机制 D — 任务特定函数预测头 (`n = 15`, `10.9%`)**：保留成熟骨干提取特征，仅将末端分类、回归或生存风险层替换为轻量 KAN 头（如 `CoxKAN`、`SBTAYLOR-KAN`、`KACQ-DCNN`）。提取出的符号风险公式必须经过跨种子稳定性与外部中心验证。

👉 **点击查看按 A–D 分类整理、带 DOI/arXiv 直达链接的 [`138 篇完整研究目录 (CATALOG_138_STUDIES.md)`](docs/CATALOG_138_STUDIES.md)。**

---

## 3. 受控实验假设选择图与四维最低报告规范

<div align="center">
  <img src="assets/paper_figures/fig8_hypothesis_selection_map.png" alt="Fig. 8 — 医学影像受控 KAN 研究假设选择图" width="96%" />
  <p><em><strong>论文原图 Fig. 8：</strong>面向不同数据规模与函数透明性需求象限的 KAN 模块选型与受控基线设计图。</em></p>
</div>

为推动后续医学影像 KAN 研究走向可复现、可归因与临床可转化，我们在第 4.4 节提出了**四部分最低报告规范**（可在交互式网页中直接勾选导出）：
1. **数据与患者级任务指标**：披露患者/影像/中心数，严格按患者划分数据集，报告不确定性区间及跨中心外部验证。
2. **隔离的 KAN 独立贡献证据**：在完全相同的宿主网络内提供固定激活对照与单一变量 KAN 消融，尽量匹配参数与 FLOPs 预算，完整披露基函数族、网格数 $G$、阶数 $p$、初始化与正则化。
3. **可靠性、校准与曲线稳定性**：报告 Brier 分数与 ECE 校准误差，检验不确定性与错误率关联，量化边函数曲线或符号公式跨随机种子的稳定性。
4. **硬件资源与可复现性**：分别报告参数量、FLOPs、峰值显存（VRAM）、预热后推理延迟与吞吐量，说明硬件/精度并开源代码与划分清单。

---

## 重建网页数据与图表

在仓库根目录运行以下命令。Python 3.9 及以上版本可根据表 S1–S4 生成网页数据、文献索引和 SVG 图。论文原图默认复用已提交的 PNG。重新渲染这些原图还需要原始制图压缩包 `LATEX_SOURCE_FLAT.zip`（仓库未附）及 macOS 的 Swift 与 PDFKit，详见[渲染脚本](scripts/render_paper_figures.py)。

```bash
python3 scripts/build_all.py
```

---

## 引用方式 (Citation)

```bibtex
@article{bai2026kan_review,
  title   = {A review of {Kolmogorov--Arnold} networks for medical image analysis},
  author  = {Bai, Jieyun and Cai, Zhongguo and Yang, Rongshun and Lekadir, Karim and Li, Shuo},
  journal = {Computerized Medical Imaging and Graphics},
  volume  = {136},
  pages   = {102827},
  year    = {2026},
  issn    = {0895-6111},
  doi     = {10.1016/j.compmedimag.2026.102827},
  url     = {https://doi.org/10.1016/j.compmedimag.2026.102827}
}
```
