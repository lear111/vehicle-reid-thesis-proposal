# 当前方向参考文献说明

核验日期：2026-12-07。当前十篇文献用于支持开题背景、方法讨论与数据选择，不代表已完成全面查新。正文编号与下表、BibTeX 条目相对应。

| 编号 | BibTeX 键 | 文献及发表状态 | 在本课题中的用途 |
|---|---|---|---|
| 1 | he2021transreid | TransReID，ICCV 2021 | 目标重识别特征学习与候选基线 |
| 2 | zheng2025kgnet | KGNet，Engineering Applications of Artificial Intelligence，2025 | 跨分辨率车辆重识别的直接研究依据 |
| 3 | chen2021corruption | Benchmarks for Corruption Invariant Person Re-identification，NeurIPS Datasets and Benchmarks 2021 | 参考退化评测组织；任务为行人 |
| 4 | agnolucci2024qualiclip | QualiCLIP，arXiv:2403.11176，2024，v3 修订于 2025 | 无参考感知质量评价的主要候选工具 |
| 5 | agnolucci2024arniqa | ARNIQA，WACV 2024 | 辅助质量评价与交叉核验 |
| 6 | lu2020objectqa | Object-QA，arXiv:2005.13116，2020 | 识别任务质量的先行研究，包含车辆应用 |
| 7 | shi2019pfe | Probabilistic Face Embeddings，ICCV 2019 | 不确定性匹配的已有研究；任务为人脸 |
| 8 | liu2026vpfa | VPFA，ICML 2026，PMLR 306 | 较新的跨分辨率特征对齐工作；任务为行人 |
| 9 | liu2016veri | Progressive Vehicle Re-identification，ECCV 2016 | VeRi-776 数据来源 |
| 10 | liu2016vehicleid | Deep Relative Distance Learning，CVPR 2016 | VehicleID 数据来源 |

## 本次核验的关键修正

- **QualiCLIP**：当前题名为 *Quality-Aware Image-Text Alignment for Opinion-Unaware Image Quality Assessment*。早期版本题名中使用 Real-World；本稿引用当前 v3。按已核验的一手页面记录为 arXiv 预印本，未标注 ECCV 2024。
- **Object-QA**：按 arXiv 预印本引用。上传 PDF 的会议名、ISBN 和出版 DOI 含占位内容，不将其录入文献库。
- **VPFA**：已核对 PMLR 正式论文集页面，可按 ICML 2026 引用。
- **VeRi-776**：ECCV 文献按会议论文记录；作者顺序为 Xinchen Liu、Wu Liu、Tao Mei、Huadong Ma。
- **VehicleID**：作者姓名以论文 PDF 为依据，包含 Yaowei Wang。
- **ARNIQA**：页码按作者官方仓库提供的引用格式记录为 189–198。

## 主要一手来源

- [TransReID：CVF](https://openaccess.thecvf.com/content/ICCV2021/html/He_TransReID_Transformer-Based_Object_Re-Identification_ICCV_2021_paper.html)
- [KGNet：作者托管 PDF](https://aihuazheng.github.io/publications/pdf/2025/2025-Keypoint-guided_feature_enhancement_and_alignment_for_cross-resolution_vehicle_re-identification.pdf)
- [退化鲁棒性：NeurIPS 官方 PDF](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/file/f457c545a9ded88f18ecee47145a72c0-Paper-round2.pdf)
- [QualiCLIP：arXiv](https://arxiv.org/abs/2403.11176v3)；[作者代码](https://github.com/miccunifi/QualiCLIP)
- [ARNIQA：作者代码及 BibTeX](https://github.com/miccunifi/ARNIQA)
- [Object-QA：作者上传论文](https://arxiv.org/pdf/2005.13116)
- [PFE：CVF PDF](https://openaccess.thecvf.com/content_ICCV_2019/papers/Shi_Probabilistic_Face_Embeddings_ICCV_2019_paper.pdf)
- [VPFA：PMLR 正式论文集](https://proceedings.mlr.press/v306/liu26fr.html)
- [VeRi：作者项目](https://vehiclereid.github.io/VeRi/)；[作者托管论文](https://xinchenliu.com/papers/2016_ECCV_PVID.pdf)
- [VehicleID：CVF PDF](https://openaccess.thecvf.com/content_cvpr_2016/papers/Liu_Deep_Relative_Distance_CVPR_2016_paper.pdf)；[作者项目](https://www.pkuml.org/resources/drdl.html)

## 引用边界

研究背景可以说明质量退化及相关方法已有研究基础。具体方法的有效性、新颖性及单卡开销仍需验证。论文中的报告结果不能作为本地复现结果；行人和人脸结论不能直接替代车辆实验。

原 v0.1 方向的文献保存在 Git 历史中。当前文献库只保留本稿实际引用的条目，后续随具体方法讨论补充。
