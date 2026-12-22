# 2026-12-21 16:55轮交叉验证记录（就医仓）

- 审方：DeepSeek（deepseek-chat）异模型审，prompt 与原始输出见同目录 prompt.txt / deepseek-review.txt。
- 结果：H1、H2、H4、H5、H7、H8、H9、H10 共 8 条 CONFIRMED；H3、H6、Z1 三条 FLAG，均经一手源裁定为误报驳回，终局 PASS、无改稿。

## FLAG 裁定

- H3（HUD 门槛 8,000 人）：驳回。审方所据 4,000 人为 2016 年前旧数；《21 世纪治愈法》第 3052 节已将门槛改为「每年不超过 8,000 人」——FDA 现行 HDE 指引（2019-09-06）与 2019-07-31《联邦公报》文本均逐字坐实 8,000，本篇无误。
- H6（无 NCD 无 LCD）：驳回。多家 Medicare Advantage 政策文件引 CMS Coverage Database 明载「Medicare does not have an NCD or LCD for Gastric Electrical Stimulation」，Regence M-SUR111 政策更逐项列 Noridian LCDs 与 Articles 均为 None，与本篇一致；审方未给出任何 LCD 编号，属无据推定。
- Z1（零剂量专项）：证据范围型驳回——审方未收到两篇新文全文，无法核验属其核查范围所限；本地机检两篇新文剂量模式（数字＋mg/mcg/ml/毫克等）零命中、「剂量」字样各仅 1 处且在「不写剂量」声明内，补译两节亦无剂量，实质项 CONFIRMED。

## 本地复核

- 新文 2 篇剂量模式 grep 零命中；虚构算例 70－18＝52、1＋2＝3、3－0＝3 本地复算闭环。
- 补译 2 篇 git diff 各 +16 行、0 删除，原文只增不删。
