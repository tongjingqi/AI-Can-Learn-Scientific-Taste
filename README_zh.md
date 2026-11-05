<div align="center">

# AI Can Learn Scientific Taste

<a href='https://arxiv.org/abs/2603.14473'><img src='https://img.shields.io/badge/arXiv-2603.14473-b31b1b.svg'></a>
<a href='https://huggingface.co/collections/OpenMOSS-Team/ai-can-learn-scientific-taste'><img src='https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Models%20%26%20Datasets-yellow'></a>
<a href='https://huggingface.co/papers/2603.14473'><img src='https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Paper-yellow'></a>
<a href='https://tongjingqi.github.io/AI-Can-Learn-Scientific-Taste/'><img src='https://img.shields.io/badge/🌐%20Project-Page-blue'></a>
<a href='https://paperank.open-moss.com/'><img src='https://img.shields.io/badge/🎮%20Demo-Online-orange'></a>
<a href='LICENSE'><img src='https://img.shields.io/badge/License-Apache%202.0-green.svg'></a>

[English](README.md) | 中文

<p><sub>第一单位：Shanghai Innovation Institute。</sub></p>

</div>

<div align="center">
  <a href="https://huggingface.co/papers/2603.14473">
    <img src="assets/huggingface_paper_gold_day.svg"/>
  </a>
</div>

## 🎊 最新动态

- [2026.07] 📊 已更新 2025 年 Future-Year 基准与评估结果（904 对）。
- [2026.07] 🤗 SciJudge-2506 系列已在 Hugging Face 更新。[[Collection](https://huggingface.co/collections/OpenMOSS-Team/ai-can-learn-scientific-taste)]
- [2026.03] 🎮 在线 Demo 现已上线！[[Demo](https://paperank.open-moss.com/)]
- [2026.03] 📄 论文已发布在 arXiv 上。[[arXiv](https://arxiv.org/abs/2603.14473)]
- [2026.03] 🤗 模型已发布在 Hugging Face 上。[[Collection](https://huggingface.co/collections/OpenMOSS-Team/ai-can-learn-scientific-taste)]

## 📌 目录

- [摘要](#-摘要)
- [RLCF 概述](#️-rlcf-概述)
- [核心组件](#-核心组件)
- [主要结果](#-主要结果)
- [引用](#-引用)
- [许可证](#️-许可证)

## 📜 摘要

科学发现依赖专家判断力与前瞻性，我们将其称为科研品味：即判断和提出具有长期科学影响潜力的研究想法的能力。

人工智能能否习得这种能力仍是一个开放问题。在此，我们提供证据表明，人工智能能够学习科学判断与创意生成。

我们提出基于社区反馈的强化学习（Reinforcement Learning from Community Feedback, RLCF），这是一种利用科学共同体的大规模信号作为监督的训练范式。我们首先在领域和时间匹配的高引用与低引用论文对上训练 Scientific Judge，使其判断研究想法；随后训练 Scientific Thinker，以提出具有高潜在影响力的研究想法。

实验表明，30B Scientific Judge 超越了强 LLM 基线（如 GPT-5.4 Thinking），并且 Scientific Judge 能够泛化到未来年份论文、未见领域和其他社区指标。此外，Scientific Thinker 提出的研究想法比基线具有更高的潜在影响力。这些结果表明，人工智能能够习得科研品味，向着可帮助加速科学发现的人工智能系统迈出了重要一步。

<div align="center">
  <img src="assets/overview.png" width="100%" alt="基于社区反馈的强化学习概览" />
</div>

## 🏗️ RLCF 概述

RLCF 包含三个阶段：

1. **构建社区偏好**
   将引用量转化为配对偏好信号，方法是匹配同一领域、同一发表时期的论文。
2. **使用 Scientific Judge 进行偏好建模**
   使用 GRPO 训练一个生成式奖励模型，对一对论文摘要进行推理，预测哪篇更可能产生更高影响力。
3. **使用 Scientific Thinker 进行偏好对齐**
   以 Scientific Judge 作为奖励模型，使用基于比较的 GRPO 优化策略模型，生成更高影响力的研究想法。

## 🧩 核心组件

### Scientific Judge

- 一个生成式奖励模型，对配对论文摘要进行推理，预测哪篇具有更高的潜在影响力。
- 使用 GRPO 在 720K 个领域和时间匹配的基于引用的偏好对上训练。
- 既可作为研究想法的评估器，也可作为 Scientific Thinker 训练的奖励模型。

### Scientific Thinker

- 以 Scientific Judge 为奖励模型训练的科学创意策略。
- 以论文标题和摘要为输入，提出与社区偏好一致的、具有更高潜在影响力的后续研究想法。
- 使用基于比较的 GRPO 针对开放式创意生成进行优化。

### SciJudgeBench

- **720,341** 个偏好对，对应 **1,440,682** 条配对层面的论文记录；同一论文可能出现在多个配对中，因此这不是独立论文数量。
- 来源于**计算机科学**、**数学**、**物理**及**其他**科学领域的 arXiv 论文。
- 在域内、**时间 OOD**（来自 2025 年论文的 904 对）、**指标 OOD**（ICLR 同行评审分数与 Altmetric 注意力分数）、跨领域迁移及受控比较等设置下评估，另以 **bioRxiv** 作为补充生物学评估。

## 📈 主要结果

我们的论文表明，科研品味可以被学习和迁移：

- **科学判断力随数据规模和模型规模增长**而提升。
- **Scientific Judge-Qwen3-30B 的域内准确率达到 82.7%**，超过所有列出的强 LLM 基线，其中 GPT-5.4 Thinking 为 81.6%。
- **习得的判断力可迁移至未来年份论文：**在由 2025 年论文构成、更新后的 904 对测试集上，Qwen3-4B 从 64.7% 提升至 80.9%（+16.2 个百分点），Qwen3-30B-A3B 从 71.7% 提升至 83.1%（+11.4 个百分点）。
- **习得的判断力可跨领域和社区指标泛化**，包括 bioRxiv 生物学迁移、ICLR 同行评审偏好和 Altmetric 注意力；其增益在作者/机构及主题受控比较中仍然保持。
- **Scientific Thinker 在域内和域外设置中，对三个强 LLM 基线的平均胜率均达到 54.2%**，其基座策略模型的对应结果分别为 30.3% 和 27.8%。

<div align="center">
  <img src="assets/performance_teaser.png" width="100%" alt="主要性能结果" />
</div>

## 🔎 引用

如果我们的工作对您有帮助，请考虑引用：

```bibtex
@misc{tong2026ailearnscientifictaste,
    title={AI Can Learn Scientific Taste},
    author={Jingqi Tong and Mingzhe Li and Hangcheng Li and Yongzhuo Yang and Yurong Mou and Weijie Ma and Hongji Chen and Xiaoran Liu and Qinyuan Cheng and Ming Zhang and Qiguang Chen and Weifeng Ge and Qipeng Guo and Tianlei Ying and Tianxiang Sun and Yining Zheng and Zhiheng Xi and Xinchi Chen and Jun Zhao and Ning Ding and Xuanjing Huang and Yu-Gang Jiang and Xipeng Qiu},
    year={2026},
    eprint={2603.14473},
    archivePrefix={arXiv},
    primaryClass={cs.CL},
    url={https://arxiv.org/abs/2603.14473},
}
```

## ⚖️ 许可证

本项目采用 Apache License 2.0 许可证。详见 [LICENSE](LICENSE)。
