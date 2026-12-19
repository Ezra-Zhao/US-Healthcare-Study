# NAPLEX 药剂计算考点深挖：浓度、稀释与流速框架（不给个体剂量）

> 选题说明：仓内已有《NAPLEX 计算与无菌配制考点深挖》合并篇与 USP <797> 相关内容，本篇按轮转要求专做「药剂计算」一格的框架深挖，只讲浓度、稀释与流速的通用解法，例题一律用无药名的通用数字，不写任何个体药物剂量与频次。来源：NABP《NAPLEX Content Outline》（现行版，计算属 Domain 1 药学实践基础）、USP 通则公开口径、加州药房委员会（California State Board of Pharmacy）发照口径。报考资格与州执照要求在文末单独注明。

## 一、浓度与稀释：先钉单位，再套关系式

### 中文

药剂计算的第一道门是浓度表达的互换，三种常见写法必须一眼互转。百分比浓度：%（质量/体积，w/v）指每 100 毫升溶液含溶质多少克——1% w/v 即每 100 毫升含 1 克，换算到每毫升就是 10 毫克（1 克＝1,000 毫克，1,000÷100＝10，复算一致）。配比强度（ratio strength）是同一件事的另一种写法：1:1,000 即 1 克溶于 1,000 毫升，等于 0.1%（1÷1,000＝0.001，复算一致）；看到配比强度先换成百分比，再往下算，是防错位的基本功。稀释走 C₁V₁＝C₂V₂ 一条关系式：用 10% 储备液配 500 毫升 2% 溶液，需储备液 500×2÷10＝100 毫升，余量以稀释剂补足（复算：100 毫升×10%＝10 克，500 毫升×2%＝10 克，溶质量守恒，一致）。冲配法（alligation）处理两种浓度混合：以 20% 与 5% 配 10%，高浓度份数＝10−5＝5 份、低浓度份数＝20−10＝10 份，比例 1:2（复算：5 份×20＋10 份×5＝150，150÷15 份＝10%，一致）。比重（specific gravity）是同体积下重量与水的比值：某液体 100 毫升重 120 克，比重即 1.20，重量与体积互换时靠它过桥。共同纪律：先统一单位、再列关系式、最后验数量级——NAPLEX 计算题多为填空型，单位错位一级就是十倍误差，没有选项可猜、也没有部分分。

### English

The first gate in pharmacy calculations is converting between concentration expressions. Percent strength (w/v) means grams of solute per 100 mL of solution: 1% w/v is 1 g per 100 mL, i.e. 10 mg per mL. Ratio strength is the same idea in another notation: 1:1,000 equals 0.1%. Dilution follows a single relation, C₁V₁ = C₂V₂: making 500 mL of a 2% solution from a 10% stock takes 500 × 2 ÷ 10 = 100 mL of stock, with diluent added to volume; the solute amount checks out on both sides (10 g = 10 g). Alligation handles mixing two strengths: to make 10% from 20% and 5%, take 5 parts of the higher and 10 parts of the lower strength, a 1:2 ratio, which back-calculates to exactly 10%. Specific gravity bridges weight and volume (100 mL weighing 120 g gives SG 1.20). The shared discipline: unify units first, write the relation, then sanity-check the order of magnitude — NAPLEX calculation items are largely fill-in, so a one-step unit slip is a tenfold error with no partial credit.

### Español（初译待校）

La primera puerta del cálculo farmacéutico es convertir expresiones de concentración. El porcentaje (p/v) indica gramos de soluto por 100 mL de solución: 1% p/v equivale a 10 mg por mL. La proporción (ratio strength) 1:1.000 equivale a 0,1%. La dilución sigue una sola relación, C₁V₁ = C₂V₂: para preparar 500 mL al 2% desde una solución madre al 10% se necesitan 100 mL de la madre, y la cantidad de soluto coincide en ambos lados (10 g). El método de aligación mezcla dos concentraciones: para obtener 10% desde 20% y 5% se toman 5 partes de la mayor y 10 de la menor (proporción 1:2). La gravedad específica conecta peso y volumen (100 mL que pesan 120 g dan 1,20). Disciplina común: unificar unidades, plantear la relación y verificar el orden de magnitud; en el NAPLEX un error de unidades multiplica por diez y no hay crédito parcial. (初译待校)

### 한국어（初译待校）

약제 계산의 첫 관문은 농도 표기의 상호 변환입니다. 백분율 농도(w/v)는 용액 100mL당 용질 그램 수를 뜻합니다. 1% w/v는 100mL당 1g, 즉 mL당 10mg입니다. 비율 농도 1:1,000은 0.1%와 같습니다. 희석은 C₁V₁=C₂V₂ 하나의 관계식으로 풀립니다. 10% 원액으로 2% 용액 500mL를 만들려면 원액 100mL가 필요하고, 용질량(10g)이 양쪽에서 일치하는지 검산합니다. 혼합법(alligation)으로 20%와 5%를 섞어 10%를 만들 때는 고농도 5부분, 저농도 10부분, 즉 1:2 비율이 됩니다. 비중은 무게와 부피를 잇습니다(100mL가 120g이면 비중 1.20). 공통 원칙은 단위를 먼저 통일하고, 관계식을 세운 뒤, 자릿수를 검산하는 것입니다. NAPLEX 계산 문항은 대개 빈칸형이라 단위 한 단계 오류가 곧 열 배 오차가 됩니다. (초역 · 初译待校)

### Tiếng Việt（初译待校）

Cửa đầu tiên của tính toán dược là đổi qua lại các cách ghi nồng độ. Nồng độ phần trăm (kl/tt) là số gam chất tan trong 100 mL dung dịch: 1% tương đương 10 mg mỗi mL. Nồng độ tỉ lệ 1:1.000 tương đương 0,1%. Pha loãng theo một quan hệ duy nhất, C₁V₁ = C₂V₂: để pha 500 mL dung dịch 2% từ dung dịch gốc 10% cần 100 mL dung dịch gốc, và lượng chất tan hai vế bằng nhau (10 g). Phương pháp alligation trộn hai nồng độ: muốn được 10% từ 20% và 5% thì lấy 5 phần nồng độ cao và 10 phần nồng độ thấp, tỉ lệ 1:2. Tỉ trọng nối khối lượng với thể tích (100 mL nặng 120 g cho tỉ trọng 1,20). Kỷ luật chung: thống nhất đơn vị trước, lập quan hệ, rồi kiểm tra cấp độ lớn; trong NAPLEX, lệch một bậc đơn vị là sai mười lần và không có điểm từng phần. (Bản dịch sơ bộ · 初译待校)

### हिन्दी（初译待校）

औषधि-गणना का पहला द्वार सांद्रता-अभिव्यक्तियों का परस्पर रूपांतरण है। प्रतिशत सांद्रता (w/v) का अर्थ है प्रति 100 mL विलयन में विलेय के ग्राम: 1% w/v अर्थात प्रति mL 10 mg। अनुपात-सांद्रता 1:1,000 बराबर 0.1% है। तनुकरण एक ही संबंध से चलता है, C₁V₁ = C₂V₂: 10% स्टॉक से 2% का 500 mL बनाने के लिए 100 mL स्टॉक चाहिए, और दोनों ओर विलेय की मात्रा (10 g) मेल खाती है। मिश्रण-विधि (alligation) दो सांद्रताओं को मिलाती है: 20% और 5% से 10% बनाने के लिए उच्च का 5 भाग और निम्न का 10 भाग, अर्थात 1:2। विशिष्ट गुरुत्व भार और आयतन को जोड़ता है (100 mL का भार 120 g हो तो 1.20)। साझा अनुशासन: पहले इकाइयाँ एक करो, संबंध लिखो, फिर परिमाण-कोटि जाँचो — NAPLEX में इकाई की एक सीढ़ी की चूक दस गुना त्रुटि है। (प्रारंभिक अनुवाद · 初译待校)

## 二、流速框架：体积除以时间，滴速多一步换算

### 中文

静脉输液流速题的骨架只有两层。第一层是毫升/小时：流速＝总体积÷总时间。例：1,000 毫升计划 8 小时输完，流速＝1,000÷8＝每小时 125 毫升（复算：125×8＝1,000，一致）。第二层是滴/分钟，只在题目给滴系数（drop factor，滴/毫升）时才出现：滴速＝（毫升/小时×滴系数）÷60。承上例，若输液器滴系数为 15 滴/毫升，滴速＝125×15÷60≈31 滴/分钟（复算：31.25 取整为约 31，一致）。常见失分点有三：一是把「每分钟滴数」与「每小时毫升数」混写；二是时间单位不统一就直接相除（分钟与小时混用）；三是滴系数张冠李戴（宏观滴管与微量滴管的滴系数不同，题目给哪个用哪个，微量滴管常见 60 滴/毫升，此时滴/分钟在数值上恰等于毫升/小时，可作快速验算）。与浓度题合流时顺序固定：先由浓度算出所需体积，再由体积与时间算流速，两步分开写、不许一步跳到底。复习抓手：把每道题都写成「单位链」——每个数字带单位、约分后只剩目标单位，单位链断在哪一步，错就出在哪一步。

### English

Intravenous flow-rate problems have only two layers. Layer one is mL per hour: rate = total volume ÷ total time — 1,000 mL over 8 hours gives 125 mL/h (check: 125 × 8 = 1,000). Layer two, drops per minute, appears only when a drop factor (gtt/mL) is given: gtt/min = (mL/h × drop factor) ÷ 60; with a 15 gtt/mL set, 125 × 15 ÷ 60 ≈ 31 gtt/min. The three classic traps are mixing up gtt/min with mL/h, dividing before unifying time units, and using the wrong set's drop factor — with a 60 gtt/mL microdrip set, gtt/min numerically equals mL/h, a handy cross-check. When a problem combines concentration and rate, the order is fixed: concentration first to get the volume, then volume and time to get the rate, written as two separate steps. The study habit that prevents most errors is the unit chain: carry units on every number and cancel until only the target unit remains.

### Español（初译待校）

Los problemas de velocidad de infusión tienen dos capas. La primera es mL por hora: velocidad = volumen total ÷ tiempo total; 1.000 mL en 8 horas dan 125 mL/h. La segunda, gotas por minuto, solo aparece si se da el factor de goteo (gotas/mL): gotas/min = (mL/h × factor) ÷ 60; con un equipo de 15 gotas/mL, 125 × 15 ÷ 60 ≈ 31 gotas/min. Los tres errores clásicos son confundir gotas/min con mL/h, dividir sin unificar las unidades de tiempo y usar el factor de otro equipo; con microgoteo de 60 gotas/mL, las gotas/min coinciden numéricamente con los mL/h, una comprobación útil. Cuando el problema combina concentración y velocidad, el orden es fijo: primero la concentración para obtener el volumen, después volumen y tiempo para la velocidad. El hábito que evita la mayoría de errores es la cadena de unidades: cada número con su unidad, cancelando hasta dejar solo la unidad buscada. (初译待校)

### 한국어（初译待校）

정맥 주입 속도 문제는 두 층으로 이루어집니다. 첫째 층은 시간당 mL로, 속도=전체 부피÷전체 시간입니다. 1,000mL를 8시간에 주면 시간당 125mL입니다(검산: 125×8=1,000). 둘째 층인 분당 방울 수는 방울 계수(gtt/mL)가 주어질 때만 등장합니다. 분당 방울 수=(시간당 mL×방울 계수)÷60이며, 15gtt/mL 세트에서는 125×15÷60≈31방울/분입니다. 흔한 함정은 분당 방울 수와 시간당 mL를 혼동하는 것, 시간 단위를 통일하지 않고 나누는 것, 다른 세트의 방울 계수를 쓰는 것입니다. 60gtt/mL 미세 세트에서는 분당 방울 수가 시간당 mL와 수치상 같아 빠른 검산이 됩니다. 농도와 속도가 결합된 문제는 순서가 고정입니다. 먼저 농도로 부피를 구하고, 그다음 부피와 시간으로 속도를 구합니다. 단위 사슬(모든 숫자에 단위를 붙여 약분) 습관이 대부분의 오류를 막습니다. (초역 · 初译待校)

### Tiếng Việt（初译待校）

Bài toán tốc độ truyền dịch chỉ có hai lớp. Lớp một là mL mỗi giờ: tốc độ = tổng thể tích ÷ tổng thời gian; 1.000 mL trong 8 giờ cho 125 mL/giờ. Lớp hai, giọt mỗi phút, chỉ xuất hiện khi đề cho hệ số giọt (giọt/mL): giọt/phút = (mL/giờ × hệ số giọt) ÷ 60; với bộ truyền 15 giọt/mL, 125 × 15 ÷ 60 ≈ 31 giọt/phút. Ba cái bẫy quen thuộc là lẫn giọt/phút với mL/giờ, chia khi chưa thống nhất đơn vị thời gian, và dùng nhầm hệ số giọt của bộ truyền khác; với bộ microdrip 60 giọt/mL, số giọt/phút bằng đúng số mL/giờ, một cách kiểm tra nhanh. Khi bài toán kết hợp nồng độ và tốc độ, thứ tự cố định: tính nồng độ trước để ra thể tích, rồi mới lấy thể tích và thời gian tính tốc độ. Thói quen tránh sai hiệu quả nhất là chuỗi đơn vị: mọi con số đều mang đơn vị và triệt tiêu dần cho đến khi chỉ còn đơn vị đích. (Bản dịch sơ bộ · 初译待校)

### हिन्दी（初译待校）

अंतःशिरा प्रवाह-दर की समस्याओं की केवल दो परतें हैं। पहली परत mL प्रति घंटा है: दर = कुल आयतन ÷ कुल समय; 1,000 mL को 8 घंटे में देने पर 125 mL/घंटा (जाँच: 125 × 8 = 1,000)। दूसरी परत, बूँद प्रति मिनट, तभी आती है जब बूँद-गुणांक (gtt/mL) दिया हो: gtt/min = (mL/घंटा × गुणांक) ÷ 60; 15 gtt/mL सेट पर 125 × 15 ÷ 60 ≈ 31 gtt/min। तीन प्रचलित जाल हैं — gtt/min और mL/h को मिलाना, समय-इकाइयाँ एक किए बिना भाग देना, और ग़लत सेट का गुणांक लगाना; 60 gtt/mL माइक्रोड्रिप पर gtt/min संख्यात्मक रूप से mL/घंटा के बराबर होता है, जो त्वरित जाँच है। जब समस्या सांद्रता और दर दोनों को जोड़े, क्रम स्थिर है: पहले सांद्रता से आयतन, फिर आयतन और समय से दर। इकाई-शृंखला की आदत — हर संख्या के साथ इकाई लिखकर काटते जाना — अधिकांश त्रुटियाँ रोकती है। (प्रारंभिक अनुवाद · 初译待校)

---

**报考资格与州执照要求（单独注明）**：NAPLEX 由全美药房委员会联合会（NABP）主办，考生须先由拟申请执照的州药房委员会确认报考资格（药学学位与实习时数等以各州当期规则为准），再经 NABP 取得考试资格并预约。加州坐标：加州药师发照由加州药房委员会（California State Board of Pharmacy）主管，须通过 NAPLEX 与加州药学法考试 CPJE（加州不考 MPJE），其余申请、指纹与实习时数要求以该委员会当期公布为准。

**来源**：NABP《NAPLEX Content Outline》与 NABP 考试公告；USP 通则公开口径；加州药房委员会发照页。数字例题均为无药名通用数字并已本地复算。

声明：个人学习笔记，不构成医疗建议；全文不写任何个体药物剂量与频次。


---

## 补译增量（2026-12-19 14:55轮）

中文引导：本篇六语小节已齐，但流速一节的西、韩、越、印四语相对中文主文明显压缩。本节只复述原文已有事实与已复算的通用数字例做核心摘要补强，不新增事实、不写任何个体药物剂量，原文只增不删。

- English: Flow-rate problems have two layers — mL per hour equals total volume divided by total time (1,000 mL over 8 hours gives 125 mL/h), and drops per minute appear only with a stated drop factor, gtt/min = (mL/h × drop factor) ÷ 60, so a 15 gtt/mL set gives about 31 gtt/min; with a 60 gtt/mL microdrip set, gtt/min numerically equals mL/h, and the unit-chain habit — carrying units on every number until only the target unit remains — prevents most errors.
- Español（初译待校）：Los problemas de velocidad de infusión tienen dos capas: los mL por hora equivalen al volumen total dividido por el tiempo total (1.000 mL en 8 horas dan 125 mL/h), y las gotas por minuto solo aparecen con un factor de goteo dado, gotas/min = (mL/h × factor) ÷ 60, de modo que un equipo de 15 gotas/mL da unas 31 gotas/min; con microgoteo de 60 gotas/mL, las gotas/min coinciden numéricamente con los mL/h, y el hábito de la cadena de unidades —llevar la unidad en cada número hasta dejar solo la buscada— evita la mayoría de errores. (初译待校)
- 한국어（初译待校）：주입 속도 문제는 두 층입니다. 시간당 mL는 전체 부피를 전체 시간으로 나눈 값이고(1,000mL를 8시간에 주면 시간당 125mL), 분당 방울 수는 방울 계수가 주어질 때만 등장하며 분당 방울 수=(시간당 mL×방울 계수)÷60이라 15gtt/mL 세트에서는 약 31방울/분이 됩니다. 60gtt/mL 미세 세트에서는 분당 방울 수가 시간당 mL와 수치상 같고, 모든 숫자에 단위를 붙여 목표 단위만 남기는 단위 사슬 습관이 대부분의 오류를 막습니다. (초역 · 初译待校)
- Tiếng Việt（初译待校）：Bài toán tốc độ truyền dịch có hai lớp: mL mỗi giờ bằng tổng thể tích chia tổng thời gian (1.000 mL trong 8 giờ cho 125 mL/giờ), và giọt mỗi phút chỉ xuất hiện khi đề cho hệ số giọt, giọt/phút = (mL/giờ × hệ số giọt) ÷ 60, nên bộ truyền 15 giọt/mL cho khoảng 31 giọt/phút; với bộ microdrip 60 giọt/mL, số giọt/phút bằng đúng số mL/giờ, và thói quen chuỗi đơn vị — mọi con số đều mang đơn vị cho đến khi chỉ còn đơn vị đích — ngăn được phần lớn sai sót. (Bản dịch sơ bộ · 初译待校)
- हिन्दी（初译待校）：प्रवाह-दर की समस्याओं की दो परतें हैं — mL प्रति घंटा बराबर कुल आयतन भाग कुल समय (1,000 mL को 8 घंटे में देने पर 125 mL/घंटा), और बूँद प्रति मिनट तभी आती है जब बूँद-गुणांक दिया हो, gtt/min = (mL/घंटा × गुणांक) ÷ 60, इसलिए 15 gtt/mL सेट पर लगभग 31 gtt/min आती है; 60 gtt/mL माइक्रोड्रिप सेट पर gtt/min संख्यात्मक रूप से mL/घंटा के बराबर होती है, और इकाई-शृंखला की आदत — हर संख्या के साथ इकाई लिखते जाना जब तक केवल लक्ष्य इकाई न बचे — अधिकांश त्रुटियाँ रोकती है। (प्रारंभिक अनुवाद · 初译待校)
