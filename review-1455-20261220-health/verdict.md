# 交叉验证裁定（2026-12-20 14:55轮，就医仓）

- 审方：DeepSeek（deepseek-chat）异模型审，断言 H1–H16。
- 初审结果：H1–H9、H11–H16 共 15 条 CONFIRMED；H10 FLAG；OVERALL 初判 FAIL。
- FLAG 处置（回一手源裁定，FLAG 不成立、无改稿）：
  - 审方理由：CDC 博客非 CMS 支付政策权威源、断言过强、"独立就诊多自费"为无据概括。
  - 裁定证据（本轮实查）：①CDC Public Health Genomics 博客原文经 curl 逐字回读——"genetic counselors are not recognized by CMS as healthcare providers... Medicare doesn't reimburse for genetic counseling services from a certified genetic counselor... patients cannot see a genetic counselor independently without seeing a physician or nurse practitioner unless they pay for the services out-of-pocket"，本篇表述与之逐项对应，且本篇已写明医师/NP 覆盖通道，审方所称"有限覆盖路径"已在文内。②NSGC《Billing and Reimbursement for Genetic Counselors》工具包 PDF 本轮下载并 pdftotext 提取，第 86–87 行原文："Since Medicare currently does not recognize genetic counselors as medical providers, you will not be able to bill Medicare, unless you do so as 'incident to' a physician's services"——与本篇 incident-to 口径一致。③Cornell LII 42 U.S.C. § 1861 全文文本 grep "genetic" 出现 0 次——法定执业者定义未含遗传咨询师，为不认可的成文法根源。
  - 结论：H10 维持原文，FLAG 驳回。
- 终局：PASS（16 条断言全部成立，其中 H10 经一手源裁定后成立），两篇新文无改稿。
- 零剂量复核：两篇新文 + 两篇补译增量本地 grep 剂量数值模式（mg/mcg/µg/IU 等）均为 0 命中；仅免责声明中出现"不写任何药物剂量"字样。
