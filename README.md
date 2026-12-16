# 张宇辰 · Yuchen Zhang

正在寻找**大模型算法实习**，方向为 LLM 后训练与评测。

## 教育背景

- **北京师范大学** · 应用统计硕士在读 · 2026.09 至 2028.06（预计）
- **中国地质大学（武汉）** · 统计学本科 · 2022.09 至 2026.06

## 代表项目

### [PostTrainLab](https://github.com/slate-zyc/PostTrainLab) · 小模型后训练与对齐

基于 Qwen2.5-0.5B 搭建 SFT、Reward Model、DPO 和 PPO 实验流程。使用 PyTorch 实现 PPO 训练循环，包含逐 token KL 惩罚、GAE 与裁剪目标。从同一 SFT checkpoint 出发训练 DPO 和 PPO，并在统一的偏好排序和生成评测中比较两者。

[PPO 核心代码](https://github.com/slate-zyc/PostTrainLab/blob/main/src/posttrainlab/ppo_loss.py) · [DPO 与 PPO 对照结果](https://github.com/slate-zyc/PostTrainLab/blob/main/docs/PPO_RESULTS.md)

### [MiniLoRA](https://github.com/slate-zyc/MiniLoRA) · 中文医疗问答 LoRA 消融与评测

比较 LoRA rank 和训练样本量，并在同一份 100 题测试集上用 AI Judge 评测基座和两个 LoRA 模型。五组消融中，`rank8_5000` 的验证损失最低。在三个模型都获得完整评分的 45 道题上，它比原始 LoRA 平均低 0.69 分（满分 8 分），分差主要来自重复控制和可读性。

[消融结果](https://github.com/slate-zyc/MiniLoRA/blob/main/results/lora_ablation_summary.csv) · [同题评测与配对 Bootstrap](https://github.com/slate-zyc/MiniLoRA/blob/main/model_eval/results/test_all_models/temp0.3_length256_repeat1.1/score_summary.md)

## 技术笔记

[LLMnotebook](https://github.com/slate-zyc/LLMnotebook) 整理了 Transformer、指令微调、偏好对齐和推理优化等主题。
