# 交叉验证裁定 — 2026-12-21 09:55轮（US-Healthcare-Study）

- 审方：DeepSeek（deepseek-chat）异模型独立审，与写作模型不同。
- 审项：H1–H11（见 prompt.txt），覆盖 FSBPT NPTE-PT 大纲结构与肌肉骨骼权重、中段／止点分流、断裂红旗与 Thompson 分界、JOSPT 2024 指南 A 级负荷推荐与「完全休息不作数」、离心与重慢阻力等效、止点型去压迫、加州 PTBC 报考与发照口径、四则虚构算例、两篇补译增量只复述原文事实。
- 结果：H1–H11 全部 CONFIRMED，零 FLAG（原始回复见 deepseek-raw.json）。
- 一手源核对（写前）：FSBPT NPTE-PT Test Content Outline（2024 年 1 月生效，225 题／180 计分、肌肉骨骼 44–54 道）；JOSPT 中段跟腱病临床实践指南 2024 修订版（Chimenti 等，J Orthop Sports Phys Ther 2024;54(12)，A 级负荷、每周至少 3 次、完全休息不适用、足跟垫 C 级、矫形器无推荐、低强度激光不用）；PTBC 官网考试信息页与新毕业生流程页（NPTE 225 题 5 小时、CAL-JAM 50 题 1 小时线上 ATT 后 96 小时内、BreEZe 申请、30 天确认／45 天发照）。
- 本地复核：两篇新文剂量模式 grep 零命中；算例 (5－3)÷3≈66.7%、3×12＝36、4－4＝0、6＋6＝12 本地复算一致；补译 2 篇 git diff 各 +10 行、0 删除。
- 终局：PASS，无改稿。
