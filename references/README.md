# 参考文献核验说明

本目录用于保存开题报告所引用文献的 BibTeX 信息和来源链接。

## 引用等级

- **正式发表论文**：已在期刊或会议正式发表。
- **预印本**：例如 arXiv，引用时必须标注为预印本，不能写成已正式发表。
- **官方代码/数据说明**：用于核对实现和数据字段，不等同于学术论文。

## 本轮重点核验的文献

1. **Generalization Limits in Vehicle Re-Identification**：arXiv:2606.01981，2026-06-01 提交。该文提出 Seen Types / Unseen Types 和 Same-view / Different-view 评测分析。它是本课题问题动机的重要依据，但属于预印本。
2. **TransReID**：ICCV 2021。官方 GitHub 仓库包含 VeRi 数据集配置和单 GPU 训练说明。
3. **A Meta-Learning Approach for Domain Generalisation Across Visual Modalities in Vehicle Re-Identification**：CVPRW 2023。提供车辆重识别中采用 meta-train / meta-test 模拟域变化的相关先例，但研究重点是视觉模态泛化。
4. **Unity in Diversity**：IEEE TIP 2026。研究多专家知识对抗学习与协同的车辆重识别域泛化方法。
5. **MSMV-Net / MDF-ReIDNet**：2025/2026 年局部、多尺度、多视角和难样本相关工作，提示本课题不宜仅以常规多尺度融合或 hard mining 作为创新点。

## 注意事项

- 预印本的结论需要谨慎表述。
- 不从搜索摘要直接推断未阅读的算法细节。
- 对比实验应区分“自己复现的结果”和“论文报告的结果”。
- 后续补充参考文献时，优先保存 DOI、arXiv ID、正式出版信息和官方代码链接。
