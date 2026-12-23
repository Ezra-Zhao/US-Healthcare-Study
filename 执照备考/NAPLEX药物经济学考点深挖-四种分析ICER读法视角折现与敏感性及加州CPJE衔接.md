# NAPLEX药物经济学考点深挖：四种分析、ICER 读法、视角与折现（加州 CPJE 衔接）

## 一、药物经济学在 NAPLEX 里考什么：先给框架

### 中文

这篇解决什么问题：NAPLEX（NABP 主管的北美药师执照考试）中的药物经济学不是算账游戏，而是「在有限资源下比较方案」的判读能力。本文结论：四种分析先分清——成本最小化（效果等同时比成本）、成本效益（效果用自然单位）、成本效用（效果用 QALY 等效用单位）、成本获益（效果也折成货币）。加州考生还要衔接 CPJE 的处方集（formulary）实务语境。依据：NABP 的 NAPLEX 内容大纲与药物经济学通行教材框架（如 ISPOR 的术语与指南口径）。

### English

NAPLEX pharmacoeconomics compares options under scarce resources. Four analyses: cost-minimization (equal outcomes, compare costs), cost-effectiveness (natural units), cost-utility (QALYs), and cost-benefit (outcomes in money). Sources: the NABP NAPLEX content outline and standard ISPOR terminology.

### Español（初译待校）

La farmacoeconomía del NAPLEX compara opciones con recursos escasos. Cuatro análisis: minimización de costos (resultados iguales), costo-efectividad (unidades naturales), costo-utilidad (QALY) y costo-beneficio (resultados en dinero). Fuentes: el esquema del NAPLEX de la NABP y la terminología ISPOR.

### 한국어（初译待校）

NAPLEX 약물경제학은 한정된 자원 하에서 대안을 비교합니다. 네 가지 분석: 비용최소화(효과 동일), 비용효과(자연 단위), 비용효용(QALY), 비용편익(효과를 화폐로). 출처: NABP NAPLEX 개요와 ISPOR 용어.

### Tiếng Việt（初译待校）

Kinh tế dược trong NAPLEX so sánh các phương án khi nguồn lực khan hiếm. Bốn phân tích: tối thiểu hóa chi phí (kết quả ngang nhau), chi phí-hiệu quả (đơn vị tự nhiên), chi phí-tiện ích (QALY), chi phí-lợi ích (kết quả bằng tiền). Nguồn: đề cương NAPLEX của NABP và thuật ngữ ISPOR.

### हिन्दी（初译待校）

NAPLEX फार्माकोइकोनॉमिक्स सीमित संसाधनों में विकल्पों की तुलना है। चार विश्लेषण: लागत-न्यूनतमीकरण (समान परिणाम), लागत-प्रभावशीलता (प्राकृतिक इकाई), लागत-उपयोगिता (QALY), लागत-लाभ (परिणाम धन में)। स्रोत: NABP NAPLEX रूपरेखा व ISPOR शब्दावली।

## 二、ICER 怎么读：增量比不是平均比

### 中文

规则：增量成本效果比 ICER＝（新方案成本－旧方案成本）÷（新方案效果－旧方案效果），看的是「多花的钱换多少额外效果」。虚构算例：新药年成本 12,000 美元、旧药 4,000 美元，新药年增 0.2 个 QALY，则 ICER＝(12,000－4,000)÷0.2＝40,000 美元／QALY，本地复算闭环。若新方案更便宜且效果更好，叫「占优」（dominant），不需要算 ICER；更贵且更差叫「被占优」。易错点：拿平均成本效果比冒充 ICER，考试最爱在此设陷阱。

### English

ICER = (cost of new − cost of old) ÷ (effect of new − effect of old). Example: ($12,000 − $4,000) ÷ 0.2 QALY = $40,000 per QALY. A cheaper and more effective option is dominant; a costlier and less effective one is dominated. Never substitute the average cost-effectiveness ratio for the ICER.

### Español（初译待校）

ICER = (costo nuevo − costo antiguo) ÷ (efecto nuevo − efecto antiguo). Ejemplo: (12.000 − 4.000) ÷ 0,2 QALY = 40.000 por QALY. Más barato y mejor es dominante; más caro y peor es dominado. No sustituya la razón promedio por el ICER.

### 한국어（初译待校）

ICER=(신규 비용−기존 비용)÷(신규 효과−기존 효과). 예: (12,000−4,000)÷0.2 QALY=QALY당 40,000달러. 더 싸고 더 좋으면 우세(dominant), 더 비싸고 나쁘면 열세(dominated)입니다. 평균 비율을 ICER로 대체하지 마십시오.

### Tiếng Việt（初译待校）

ICER = (chi phí mới − chi phí cũ) ÷ (hiệu quả mới − hiệu quả cũ). Ví dụ: (12.000 − 4.000) ÷ 0,2 QALY = 40.000 mỗi QALY. Rẻ hơn và tốt hơn là trội (dominant); đắt hơn và kém hơn là bị trội. Đừng thay tỷ lệ trung bình cho ICER.

### हिन्दी（初译待校）

ICER = (नई लागत − पुरानी लागत) ÷ (नया प्रभाव − पुराना प्रभाव)। उदाहरण: ($12,000 − $4,000) ÷ 0.2 QALY = $40,000 प्रति QALY। सस्ता व बेहतर विकल्प dominant है; महंगा व बदतर dominated। औसत अनुपात को ICER न बनाएं।

## 三、视角与敏感性：同一个方案换个视角结论会翻

### 中文

规则：分析视角决定算哪些成本——患者视角算自付，支付方视角算赔付，医疗系统视角算直接医疗成本，社会视角还要算误工等间接成本；处方集决策常用支付方或系统视角。时间跨度超过一年，成本与效果通常要折现，美国药物经济学通行做法常用 3% 年折现率作基准情形（以第二届成本效果专家组 Second Panel 的建议为代表口径）。敏感性分析检验关键假设变了结论是否稳健，单因素与概率敏感性分析是常考概念。易错点：题目没给视角就自己默认社会视角——先读题干的决策者是谁。

### English

Perspective decides which costs count: patient, payer, health-system, or societal (including productivity losses). Costs and effects beyond one year are usually discounted, with 3% per year a common U.S. base case (Second Panel convention). Sensitivity analysis tests whether conclusions survive changed assumptions.

### Español（初译待校）

La perspectiva decide qué costos cuentan: paciente, pagador, sistema de salud o sociedad (incluida la pérdida de productividad). Costos y efectos a más de un año se descuentan, con un 3% anual como caso base común en EE. UU. (convención del Second Panel). El análisis de sensibilidad prueba si la conclusión resiste cambios de supuestos.

### 한국어（初译待校）

관점에 따라 포함 비용이 달라집니다: 환자, 지불자, 의료체계, 사회(생산성 손실 포함). 1년을 넘는 비용과 효과는 할인하며 미국에서는 연 3%가 흔한 기준 사례입니다(Second Panel 관행). 민감도 분석은 가정이 바뀌어도 결론이 유지되는지 검증합니다.

### Tiếng Việt（初译待校）

Góc nhìn quyết định chi phí nào được tính: bệnh nhân, bên chi trả, hệ thống y tế, hay xã hội (gồm mất năng suất). Chi phí và hiệu quả beyond một năm thường được chiết khấu, 3%/năm là trường hợp cơ sở phổ biến ở Mỹ (quy ước Second Panel). Phân tích độ nhạy kiểm tra kết luận có vững khi giả định thay đổi không.

### हिन्दी（初译待校）

दृष्टिकोण तय करता है कौन-सी लागत गिनी जाए: रोगी, भुगतानकर्ता, स्वास्थ्य-प्रणाली, या समाज (उत्पादकता हानि सहित)। एक वर्ष से आगे की लागत व प्रभाव पर छूट लगती है, अमेरिका में 3% वार्षिक सामान्य आधार है (Second Panel परंपरा)। संवेदनशीलता विश्लेषण जांचता है कि धारणाएं बदलने पर निष्कर्ष टिकता है या नहीं।

## 四、落到药师实务：处方集、依从性与加州衔接

### 中文

规则：药物经济学结论最终落在处方集分层、事先授权与患者自付设计上；药师的考点动作是识别「临床等效时选成本更低者」「用依从性数据解释真实世界效果打折」——试验里的疗效（efficacy）到真实世界要经依从性折损为效果（effectiveness）。加州衔接：CPJE 语境下，药师在加州《商业与职业法典》第 4052 条等的执业范围内做药物治疗管理与替代沟通，经济学判读是 formulary 沟通的底层能力。本文不涉及任何具体药物剂量。易错点：把「便宜」直接等同「成本效果好」——便宜但效果差很多，ICER 仍可能难看。

### English

Results land in formulary tiers, prior authorization, and copay design. Trial efficacy is discounted by real-world adherence into effectiveness. In California, pharmacists practice under Business & Professions Code §4052 et seq.; economic literacy underlies formulary communication. This article states no drug doses. Cheap is not the same as cost-effective.

### Español（初译待校）

Los resultados aterrizan en niveles de formulario, autorización previa y copagos. La eficacia de los ensayos se descuenta por la adherencia real hasta volverse efectividad. En California, el farmacéutico ejerce bajo el Código de Negocios y Profesiones §4052 y ss. Barato no es sinónimo de costo-efectivo. Este artículo no indica dosis.

### 한국어（初译待校）

결론은 처방집 등급, 사전승인, 본인부담 설계로 이어집니다. 임상시험의 효능(efficacy)은 실제 순응도를 거쳐 효과(effectiveness)로 할인됩니다. 캘리포니아 약사는 사업직업법 제4052조 이하 범위에서 활동하며, 본 글은 어떤 약물 용량도 제시하지 않습니다. 싸다고 비용효과적인 것은 아닙니다.

### Tiếng Việt（初译待校）

Kết quả rơi vào bậc formulary, phê duyệt trước và thiết kế đồng chi trả. Hiệu lực thử nghiệm (efficacy) bị chiết khấu bởi tuân thủ thực tế thành hiệu quả (effectiveness). Ở California, dược sĩ hành nghề theo Bộ luật Kinh doanh & Nghề nghiệp §4052 trở đi; bài này không nêu liều thuốc nào. Rẻ không đồng nghĩa chi phí-hiệu quả.

### हिन्दी（初译待校）

परिणाम फॉर्मूलरी स्तर, पूर्व-अनुमति व सह-भुगतान डिज़ाइन में उतरते हैं। परीक्षण efficacy वास्तविक पालन से छूटकर effectiveness बनती है। कैलिफ़ोर्निया में फार्मासिस्ट Business & Professions Code §4052 आदि के तहत कार्य करते हैं; इस लेख में कोई दवा खुराक नहीं है। सस्ता होना लागत-प्रभावी होना नहीं है।

---

> 声明：本文为个人学习笔记，不构成法律、税务或医疗建议；具体事项请咨询持牌专业人士。

---

## 补译增量（2026-12-23 11:55轮）

中文引导：本节为补译增量，只复述原文已有事实，不新增事实、不涉及任何药物剂量。原文核心：NAPLEX 药物经济学比较有限资源下的方案，四种分析为成本最小化、成本效益、成本效用（QALY）与成本获益；ICER 是增量比而非平均比，虚构算例 (12,000－4,000)÷0.2＝40,000 美元／QALY；更便宜且更有效为占优。以下为韩／越／印三语核心摘要。

### 한국어（初译待校）

NAPLEX 약물경제학은 한정된 자원 하에서 대안을 비교합니다. 네 가지 분석은 비용최소화(효과 동일), 비용효과(자연 단위), 비용효용(QALY), 비용편익(효과를 화폐로)입니다. ICER는 평균비가 아니라 증분비로, 가상 계산 (12,000－4,000)÷0.2＝QALY당 40,000달러입니다. 더 싸고 더 효과적이면 우세(dominant)입니다. (初译待校)

### Tiếng Việt（初译待校）

Kinh tế dược trong NAPLEX so sánh các phương án khi nguồn lực khan hiếm. Bốn phân tích là tối thiểu hóa chi phí (kết quả ngang nhau), chi phí-hiệu quả (đơn vị tự nhiên), chi phí-tiện ích (QALY) và chi phí-lợi ích (kết quả bằng tiền). ICER là tỷ lệ gia tăng chứ không phải tỷ lệ trung bình, ví dụ hư cấu (12.000 － 4.000) ÷ 0,2 ＝ 40.000 đô la mỗi QALY. Rẻ hơn và hiệu quả hơn là trội (dominant). (初译待校)

### हिन्दी（初译待校）

NAPLEX फार्माकोइकोनॉमिक्स सीमित संसाधनों में विकल्पों की तुलना है। चार विश्लेषण हैं: लागत-न्यूनतमीकरण (समान परिणाम), लागत-प्रभावशीलता (प्राकृतिक इकाई), लागत-उपयोगिता (QALY) और लागत-लाभ (परिणाम धन में)। ICER औसत अनुपात नहीं, वृद्धिशील अनुपात है; काल्पनिक गणना (12,000 － 4,000) ÷ 0.2 ＝ 40,000 डॉलर प्रति QALY। सस्ता और अधिक प्रभावी विकल्प प्रभावी (dominant) कहलाता है। (初译待校)
