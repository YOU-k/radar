# 多模态衰老时钟与生物年龄 · 方向背景报告

证据 96 篇 · 覆盖度 0.66 · 第 17 轮 · 更新 2026-12-27 · 数字核验删句 1

## 本次变更

- 新增 [68] Caloric restriction in primates identifies AHSG as an endogenous geroprotective mimetic.

## 摘要（TL;DR）

- 第一代表观时钟以实际年龄为训练目标，Horvath 用 353 个时钟 CpG 构建跨 51 种组织/细胞类型的预测器，测试误差约 3.6 年 [1]。
- 第二代时钟转向健康结局替代目标，Generation Scotland 队列 18,859 人、174 种新发疾病、10 年随访中第二、三代时钟显著优于第一代，13 种时钟与 57 种疾病共 176 个 Bonferroni 显著关联 [2]。
- 时钟的生物学解释仍是争议点：表观全基因组孟德尔随机化识别的可能因果 CpG 并未富集于现有表观时钟或年龄相关差异甲基化位点 [3]。
- 表观时钟可靠性受方法学约束：TranslAGE 评估 18 种 DNAm 标志物发现多数时钟技术重现性好但生物学可靠性低至中等，且技术重现性不能预测生物学可靠性 [4]。
- 跨组织可比性有限：83 人 284 份样本显示口腔与血液组织估计的平均差近 30 年，多数血液时钟与口腔组织相关性低 [5]。
- 蛋白质组时钟规模迅速扩展：UK Biobank 45,441 人、2,897 个血浆蛋白筛选出 204 个蛋白，与实际年龄 Pearson r=0.94，并在 CKB 3,977 人和 FinnGen 1,990 人中独立验证 [6]。
- 转录组时钟面临平台依赖与极端年龄误差：基于 ARCHS4 56,877 例的混合专家模型 MAE=7.58 年，百岁老人误差达 ±40 年 [7]。
- 多模态整合收益不止于精度：UK Biobank 44,498 人、2,916 种蛋白构建 11 个器官年龄模型，脑、动脉和整体年龄预测传统年龄 r²=0.97，器官年龄差与未来 17 年内多种疾病发病相关 [8]。
- 跨队列泛化是当前最突出薄弱环节且证据方向不一致：MRIBAG 报告腹部 MRI 特征共线性导致泛化较差、脑模型在外部队列存在域偏移 [9]。
- 终点定义正从“年龄差”转向“事件邻近度”：EPOCH 框架报告死亡率 EPOCH 时钟在预测系统性疾病终点上优于传统生物学年龄时钟，但样本规模未给出、相对优势尚缺独立复现 [10]。
- 单细胞时钟暴露群体平均掩盖的异质性：sc-ImmuAging 基于 1081 名健康欧洲人 PBMC 的约 130 万细胞为五类免疫细胞分别建模 [11]。
- 细胞衰老评分工具的核心争议是“通用标志物”是否存在：SenePy 发现仅 58/1540 细胞类型组合的标志物重叠显著 [12]。
- 空间转录组把衰老图谱推进到微环境结构：小鼠 9 种组织的空间转录组显示衰老敏感位点与组织结构熵升高共定位，靶向降低 IgG 缓解小鼠多组织衰老 [13]。
- 基准评测显示组学年龄预测是最难任务：LongevityBench 覆盖 17 项任务、5 个生物数据域，评测 18 个前沿 AI 系统，没有单一模型主导所有任务 [14]。
- 多模态与跨物种基础模型尚缺直接对照：Precious3GPT 融合文本、表格和知识图谱表征支持年龄预测等任务，但未在摘要中给出与其他基准的直接对照数值 [15]。
- 综述性证据指出统一验证仍缺：方法学综述把数据异质性、泛化性有限、可解释性不足和临床转化障碍列为主要挑战 [16]。
- 干预响应性是时钟作为替代终点的关键：TranslAGE 整合 51 项人类干预研究，发现不同干预与时钟的响应差异显著，文献碎片化使跨研究比较困难 [17]。
- 纵向与个体化轨迹是尚未充分展开的方向：一项纵向多组学研究摘要未提供方法、数据规模与结果，无法评估其与横断面多模态时钟的差异 [18]。

## 1 背景与定义

多模态衰老时钟的方向边界，首先由“训练目标”而非“输入模态”划定。以实际年龄为监督信号的第一代时钟（如 353 CpG 的 Horvath 时钟）确立了跨组织预测的基本范式 [1]，但其与死亡、疾病和功能结局的关联强度有限；转向以临床表型复合指标、生存时间或健康寿命为目标的第二代、第三代时钟后，疾病预测关联显著增强 [19][2][20]。**因此，本方向的核心问题不是“用多少种组学”，而是“预测什么”与“在什么人群、什么时间尺度上可复现”**。由此派生出三条彼此纠缠的主线：模态间的信号是否等价、年龄差是否可跨队列比较、以及时钟能否作为干预替代终点。

演化脉络上，单组学时钟已从血液甲基化扩展到蛋白组、代谢组、转录组、影像与单细胞/空间图谱，规模从数百人升至数十万人 [6][21][9][11]。**但模态扩张并未自动带来整合**：蛋白与代谢组时钟的作者明确其未纳入表观遗传层 [22]，表观时钟的生物学可靠性受免疫组成影响 [4]、跨组织一致性有限 [5]，转录组时钟在极端年龄方差大 [7]。多模态整合的实质进展体现在器官特异时钟与表型年龄差的联合建模 [23][24]，以及区分“标志物水平偏移”与“系统间协方差结构改变”的分析框架 [25]。

方法学层面的核心争议集中在偏差与不确定性。连续结局回归的系统预测偏差可扭曲甚至逆转下游关联 [26]，生物年龄不确定性（BAU）与年龄差弱相关且随分子信号不一致而升高 [27]，年龄偏倚校正被列为多器官时钟的前提 [23]。**跨队列泛化的证据方向并不一致**：表观与影像时钟在外部人群中准确性下降或存在域偏移 [28][9][29]，而轻量线性模型可在多国队列验证 [30]。这提示外推能力由模型复杂度、标志物可得性与人群构成共同决定，而非模态数量。

终点定义正从“年龄差”转向“事件邻近度”与“干预响应”。EPOCH 以器官与组学特异特征学习未来发病与死亡的邻近程度 [10]，蛋白质组时钟已被嵌入 2a 期临床试验作为衰老终点 [31]，自主代理平台与生成式框架则把时钟用于大规模干预筛选 [32][33]。**但这些应用的验证深度有限**：短期试验、单一疾病、计算筛选与动物模型之间的证据链尚未闭合，且 EPOCH 等新框架的样本规模与独立复现仍缺。

基准与基础模型构成方向的新兴基础设施。LongevityBench 覆盖 17 项任务、5 个数据域并评测 18 个前沿系统，报告**组学年龄预测是最难任务**、小型专用模型可匹配更大通用模型 [14]；ComputAgeBench 以 66 个血液甲基化数据集、19 种衰老加速疾病评测 13 个时钟 [34]；单细胞基准则显示冻结预训练表征下 Geneformer 在年龄预测上最佳，但 2000 个高变基因平均表现更高 [35]。**专用基础模型的优势并非在所有评测口径下成立**，而多模态多物种模型（Precious3GPT、GenVinci）尚缺与其他基准的直接对照 [15][36]。数据资源方面，Biolearn 提供统一整理与评估框架 [37]，Immunosenescence Inventory 与 LACA 分别聚焦免疫衰老与跨物种比较 [38][39]，但三者模态、物种与分析目标各异，**尚未形成统一的预测性能比较基准**。

细胞与组织层面的建模把方向边界推进到细胞类型特异与微环境结构。单细胞免疫时钟与注意力网络时钟显示细胞类型特异建模可暴露群体平均掩盖的异质性 [11][40]；细胞衰老评分工具则在“通用标志物是否存在”上取向相反 [12][41]；空间转录组把衰老信号定位到组织结构熵与免疫球蛋白聚集等微环境特征 [13]。类器官与扰动体系中的衰老建模仍以体外成纤维细胞筛选与成像 profiling 为主 [42][43]，**体内无创衰老细胞定量与可比较的扰动基准仍是空白** [44]。总体而言，本方向的边界正从“估计年龄”扩展到“预测事件、评估干预、定位细胞与微环境”，但跨模态、跨队列、跨物种的统一验证框架尚未建立。

## 2 方法学


### 2.1 单组学衰老时钟（表观 / 蛋白 / 转录）

单组学衰老时钟的起点是表观遗传时钟。Horvath 整合 82 个 Illumina 27K/450K 数据集、7844 个非癌样本，用弹性网络回归从 21,369 个 CpG 中选出 **353 个时钟 CpG**，构建跨 51 种组织/细胞类型的多组织 DNAm 年龄预测器，测试误差约 **3.6 年**；该时钟在早衰症中不符合正常衰老，iPS 重编程可将其重置为 0 [1]。这一工作确立了以实际年龄为训练目标的第一代时钟范式，后续综述亦以该 353 CpG 时钟为跨组织预测的代表 [45]。

第二代时钟转向以健康结局为替代目标。DNAm PhenoAge 用包含临床表型年龄的复合指标替代实际年龄，经两步流程筛选 CpG，在全因死亡、癌症、健康寿命、身体功能和阿尔茨海默病预测上显著优于既往指标 [19]。大规模无偏比较支持这一代际差异：在 Generation Scotland 队列 18,859 人、174 种新发疾病、10 年随访中，第二、三代时钟显著优于第一代，完全校正模型下 13 种时钟与 57 种疾病共 **176 个 Bonferroni 显著关联**，GrimAge v2 和 DunedinPACE 各 72 个 [2]。LinAge2 的基准评测同样显示，以生存和功能衰老训练的时钟优于以实际年龄训练的时钟，其 20 年全因死亡预测 AUC=**0.8684**，优于 PhenoAge Clinical 0.8479 和 ChronAge 0.8288 [20]。

时钟的生物学解释仍是争议点。表观全基因组孟德尔随机化识别出的可能因果 CpG 并未富集于现有表观时钟或年龄相关差异甲基化位点；据此构建的 DamAge 追踪损伤性甲基化变化并与死亡等不良结局相关，AdaptAge 追踪适应性变化并与有益适应相关 [3]。另一项分析发现多数时钟 CpG 不与已知转录因子结合位点重叠，提示时钟准确性并非主要由 TF 结合动态驱动；但弱相关非 TFBS CpG 模型 MdAE=**3.77 年**，优于 Horvath1 的 5.95 年、接近 PhenoAge 的 3.79 年 [46]。PathwayAge 则改在 GO/KEGG 通路层面整合甲基化变化，在多队列和疾病组织中验证并识别神经退行、免疫失调、代谢病相关通路 [47]。内在能力时钟从另一角度切入，在 INSPIRE-T 933 人 EPIC 数据上以弹性网筛选 **91 个 CpG** 预测内在能力，DNAm IC 预测相关 0.61，并在 FHS 中验证可预测死亡 [48]。

表观时钟的可靠性、组织可比性与发育起源构成三类方法学约束。TranslAGE 平台评估 18 种 DNAm 标志物，发现多数时钟技术重现性好，但生物学可靠性低至中等，调整免疫组成后进一步下降，且技术重现性不能预测生物学可靠性 [4]。跨组织比较中，83 人 284 份样本显示口腔与血液组织估计的平均差近 **30 年**，多数血液时钟与口腔组织相关性低，Skin and Blood clock 一致性最高 [5]。纵向儿童队列则显示时钟位点发育轨迹高度异质且非线性，超过三分之一位点自出生即存在个体差异，高于非时钟位点 [49]。昼夜节律研究进一步提示，31 个表观时钟中 15 个呈 24 小时振荡，但校正细胞组成后节律消失，说明振荡源于白细胞比例变化而非细胞内在甲基化周期 [50]。

干预响应性是时钟能否作为替代终点的关键。TranslAGE 整合 51 项人类干预研究，统一计算 16 种表观时钟和 94 种额外 DNAm 标志物，发现不同干预与时钟的响应差异显著，并指出文献碎片化、时钟面板不一致使跨研究比较困难 [17]。汇总统计层面的方法也在扩展：SARDINE 仅用 EWAS 汇总统计、时钟权重和参考甲基化协方差即可估计时钟与表型关联，在 15677 人、38 种表观标志物上复现个体水平估计 [51]。犬甲基化组时钟（894 只犬、1640 份样本）可预测死亡率，生命早期表观遗传衰老最快，大体型和雄性犬分子衰老加速 [52]。

蛋白质组时钟以血浆蛋白为输入，规模与结局覆盖迅速扩展。UK Biobank 45,441 人、2,897 个血浆蛋白经 LightGBM 与 Boruta 筛选出 **204 个蛋白**，与实际年龄 Pearson r=0.94，ProtAgeGap 与 27 个衰老表型、全因死亡和 26 种年龄相关疾病关联，并在 CKB 3,977 人和 FinnGen 1,990 人中独立验证 [6]。PAC 基于 UKB 53,021 人、2,923 个 Olink 蛋白以 LASSO 训练，随访超 10 年，年龄偏差与全因死亡及多种年龄相关疾病显著关联 [53]。器官特异时钟在 UKB 43,616 人构建整体与十个器官系统时钟，在中国 3,977 人和美国 800 人队列中跨队列 r 分别为 0.98 和 0.93，脑衰老与死亡关联最强 [54]。肌肉骨骼时钟 MSKAge 与 MSKAgeMort 在 21,070 人中开发，MSKAgeMort 与实际年龄相关 r 女性=0.93、男性=0.88 [55]。ECM 时钟仅用 **14 个血浆蛋白**，发现 ECM 蛋白随龄呈 U 型轨迹、最低点约 40-50 岁 [56]。

蛋白组时钟的目标也从实际年龄扩展到健康寿命与疾病分层。HPS 基于 UKB 53,018 人、2,920 个蛋白构建，43,119 名基线健康者中 12,427 人（28.8%）发生健康寿命终点事件，HPS 与多种生物学年龄指标相关 [57]。疾病衰老时钟针对 31 种年龄相关疾病，在 44,526 名 UKB 参与者中疾病年龄差可将同龄人 10 年发病率区分达 **20 倍**，每增加 1 年差距使 2 型糖尿病风险升高 24%、慢性肾病 21% [58]。纵向数据方面，KORA 队列 9105 份样本、4100 人、25-88 岁的 LC-MS 血浆蛋白组显示年龄加速与生活方式和临床风险因素相关，个体内血脂异常和肾功能受损与年龄加速增加相关 [59]。代谢组时钟 MetaboAgeMort 在 UKB 239,291 人中选出 185 个死亡相关代谢标志物，提升 10 年死亡预测并关联可调因素与遗传位点 [60]；StackAge 则整合 30,376 人的 2,923 个蛋白与 251 个代谢物，与实际年龄 Pearson r≈0.93，2 型糖尿病、阿尔茨海默病和慢性肾病 AUC 超过 0.90 [22]。

转录组时钟面临平台依赖与组织特异性的双重限制。Pasta 采用“age-shift”学习框架，跨组织、bulk 与单细胞 RNA-Seq 及微阵列数据预测相对年龄，优于 MultiTIMER 和 tAge，可区分衰老、静息和干细胞状态，p53 相关基因贡献显著 [61]。基于 ARCHS4 56,877 例、2-114 岁的混合专家模型 MAE=**7.58 年**，肺和脑预测最佳、肝较差，极端年龄误差显著增大，百岁老人达 ±40 年 [7]。K-Dense 多智能体系统在 ARCHS4 57,584 样本、28 组织上实现 R²=0.854、MAE=**4.26 年**，并提供校准置信区间以标记过渡期和极端年龄预测 [62]。DeepQA 针对仅在健康样本训练却在健康与非健康样本推断的偏差，在 3060 样本、31 数据集上于两类受试者均显著优于现有方法 [63]。小鼠肝脏时钟 LivAge 在早衰综合征中显示转录组年龄增加，并可评估 Snell Dwarf、Ames Dwarf、GHR 缺陷及热量限制等干预 [64]。昼夜节律分析中 3 个转录组时钟均呈振荡，一致在下午预测更老、夜间更年轻 [50]。

跨组学与跨物种证据提示单组学时钟各有盲区。StackAge 的作者明确指出其仅整合血浆蛋白与代谢组、未纳入表观遗传层 [22]；而表观时钟的生物学可靠性受免疫组成影响 [4]、跨组织一致性有限 [5]，转录组时钟在极端年龄方差大 [7]。这些差异说明不同组学时钟捕捉的衰老维度并不等同，也构成后续多模态整合的直接动因。

### 2.2 多模态整合与跨队列泛化

多模态整合的核心进展，是把器官特异性时钟从单一组学扩展到蛋白、代谢、影像与临床表型的组合。血浆蛋白层面，UK Biobank 44,498 人、2,916 种蛋白的 LASSO 模型构建了 **11 个器官年龄模型**，脑、动脉和整体年龄预测传统年龄 r²=0.97，器官年龄差与未来 17 年内多种疾病发病相关 [8]。同一队列 43,498 人、2,448 种蛋白的 11 个 ProtBAG 进一步与 9 个多器官表型年龄差整合，报告跨器官特征可提升系统性疾病类别和全因死亡预测，并强调年龄偏倚校正与器官蛋白特异性 [23]。代谢组层面，274,247 人、107 种非衍生代谢物构建的 5 个 MetBAG 平均绝对误差约 6 年，独立测试集 Pearson r 为 0.25<r<0.42，关联 525 个疾病终点 [21]。影像层面，313,645 人的 7 个 MRIBAG 在留出测试中 Pearson r 0.23–0.77、MAE 约 5 年，并关联 2,923 种蛋白与 327 种代谢物 [9]；腹部 CT 的 CTBA 模型在 123,281 名成人中 IPA 为 29.2，优于人口学模型的 21.7 [29]；胸部 CT 的 TomoClock 融合 46,344 例影像与放射报告句子，各器官年龄与实龄相关 0.80–0.95、全局 0.96 [65]。

多模态整合的收益并非只体现在预测精度上。以色列 10K 项目对 1 万名 40–70 岁健康人的临床、生理、行为、环境与多组学参数建模，报告男女衰老模式存在差异，高生物年龄评分与年龄相关疾病患病率升高相关 [66]。Mass General Brigham Biobank 约 31,000 人的 EMRAge 经弹性网扩展到 DNAmEMRAge 与 OMICmAge，并在 All of Us 10,769、TruDiagnostic 14,213、Generation Scotland 18,672 等独立队列验证 [24]。中国 mCAS 队列 2,019 名 18–91 岁人群建立三层级框架（核心能力时钟、多模态时钟、器官相关时钟），报告血浆蛋白时钟可代理系统生理能力，凝血因子年龄依赖积累驱动多器官衰老和炎症 [67]。UK Biobank 7 系统 78 项生物标志物的分析则提示，心血管、肺和代谢系统以标志物表达水平改变为主，肾脏、免疫、肝脏和肌肉骨骼系统以协方差结构改变更明显 [25]。这些工作共同表明，不同模态捕捉的衰老信号并不等价，器官层面的整合需要区分“水平偏移”与“系统间耦合变化”。

跨队列泛化是当前最突出的薄弱环节，且不同研究给出的证据方向不一致。表观遗传时钟方面，Horvath 与 PedBE 时钟在 523 份墨西哥儿童青少年血样中预测准确性下降，迁移学习被用于缩小目标队列差距 [28]。影像时钟方面，MRIBAG 报告腹部 MRI 特征共线性导致泛化较差、脑模型在外部队列存在域偏移 [9]；CTBA 队列以白人为主（92%）、外部验证有限 [29]。相对地，GOLD BioAge 以 Gompertz 风险函数构建轻量线性模型，在 NHANES、UK Biobank 及 CHARLS、CLHLS、RuLAS 三个中国队列验证有效 [30]。这种差异提示，模型复杂度、标志物可得性与人群构成共同决定外推能力，而非单纯由模态数量决定。

方法学争议集中在偏差与不确定性两个方向。有研究指出常用 ML/AI 连续结局回归存在系统预测偏差，可扭曲甚至逆转下游关联，例如产生“预测脑龄越大认知越好”或“表观年龄越大肾功能越好”的虚假关联，约束优化回归框架可改善校准与下游推断 [26]。另一条路线从预测年龄分布的宽度出发，在超过 45 万名 UK Biobank 参与者中定义生物年龄不确定性 BAU，报告 BAU 与 BAG 弱相关、随个体分子间年龄信号不一致而增加 [27]。这与 ProtBAG 工作强调的年龄偏倚校正 [23] 指向同一问题：年龄差本身可能混入模型校准误差，跨队列比较前需先处理偏差结构。

终点定义也在从“年龄差”转向“事件邻近度”。EPOCH 框架基于器官与组学特异的影像、蛋白组和代谢组特征学习个体对未来发病与死亡的邻近程度，报告死亡率 EPOCH 时钟在预测系统性疾病终点上优于传统生物学年龄时钟 [10]。这一思路与 MetBAG 关联 525 个疾病终点 [21]、ProtBAG 提升全因死亡预测 [23] 形成呼应，但 EPOCH 的样本规模在摘要中未给出，其相对优势尚缺独立复现。

多模态时钟的应用场景已延伸到干预评估与候选筛选。在 rentosertib 治疗特发性肺纤维化的 12 周 2a 期试验中，ProtAge、OrganAgemortality、OrganAgechrono、PAC、ipfP3GPT、PAOPAC 六种蛋白质组时钟一致预测治疗组生物年龄更低，但需借助通路分析间接区分抗衰老与抗纤维化效应 [31]。ClockBase Agent 整合 40 余种时钟再分析人鼠甲基化与 RNA-seq 数百万样本、43,602 个干预-对照比较，报告超 500 种干预显著降低生物年龄 [32]。AURORA 生成式多模态框架通过降低年龄差的干预筛选预测 Neisseria flavescens 为顶级候选，并在线虫中验证活菌延长寿命和健康寿命 [33]。老年食蟹猴 40 个月 30% 热量限制研究则显示多维生物衰老时钟减缓、组织范围衰老转录组与组织学特征逆转，并鉴定 AHSG 为内源性候选 [68]。这些结果说明时钟可作为干预读出，但短期试验、单一疾病与计算筛选的验证深度仍有限。

纵向与个体化轨迹是尚未充分展开的方向。一项纵向多组学研究仅说明旨在刻画个体化衰老轨迹，摘要未提供方法、数据规模与结果 [18]，因此无法评估其与横断面多模态时钟的差异。就已报告的证据看，跨队列泛化的关键约束仍是平台差异、器官富集定义、人群构成与偏差校正，而非模态数量的简单叠加。

### 2.3 单细胞与空间衰老图谱

单细胞转录组衰老时钟已从泛组织预测走向细胞类型特异建模。sc-ImmuAging 基于 **1081 名健康欧洲人** PBMC 的约 **130 万细胞**，用 LASSO、随机森林和 PointNet 为五类免疫细胞分别建模，内外验证优于对照，并揭示 COVID-19 感染后单核细胞与 BCG 接种后 CD8+T 细胞的年龄改变异质性 [11]。scAgeClock 则以门控多头注意力神经网络在 CZ CELLxGENE 大规模单细胞数据上训练，精度高于偏最小二乘、弹性网等基线，但组织覆盖仍偏血液、外部验证有限 [40]。另一路线把单细胞转录组转成基因名序列的“细胞句子”微调预训练大语言模型，在数百万细胞上实现单细胞分辨率年龄预测，并提名可降低预测转录年龄的候选基因，但跨物种泛化与干预靶点尚需实验确认 [69]。在神经元层面，BitAge 与 Stochastic Clock 对线虫 **128 种神经元类型**预测年龄约 **98h 至 177h**、近 2 倍差异，两时钟相关 Pearson **0.65**（P=5.5×10−17），并据此筛选出丁香酸和 vanoxerine [70]。这些工作共同显示细胞类型特异的时钟能暴露群体平均掩盖的异质性，但各研究队列、物种与建模目标不同，精度数字不可直接横向比较。

细胞衰老评分工具面临的核心争议是“通用标志物”是否存在。SenePy 用 **72 个小鼠和 64 个人类**加权单细胞转录组 signature 构建评分平台，发现仅 **58/1540** 细胞类型组合的标志物重叠显著，通用 signature 受细胞异质性掩盖，已知标志物高度组织细胞特异 [12]。hUSI 则从 **73 项**公开 RNA-seq 研究用 One-Class Logistic Regression 学习通用衰老特征，在 bulk 和单细胞多种条件下优于 **31 种**方法，并用于 COVID-19 肺和黑色素瘤组织，但作者也指出衰老异质性高、负样本质量不足 [41]。两者取向相反——一个强调细胞类型特异、一个追求跨条件通用——提示评分工具的适用边界取决于待测组织与细胞组成。综述亦指出，缺乏特异性标志物、衰老细胞稀少且表型异质动态，是计算多组学识别衰老细胞的主要障碍 [71]。

组织层面的单细胞图谱已覆盖多个器官与物种。小鼠乳腺的 scRNA-seq 与 snATAC-seq 整合比较 **3 月龄与 18 月龄** C57BL/6J 小鼠，发现上皮 AV/HS 减少、肌上皮增加，免疫髓系/浆细胞/记忆 T 增加、naive T 减少，成纤维细胞增加，并呈现衰老与癌症相关的表观与转录特征 [72]。人类内皮细胞图谱 HAECA 整合 **12 种人体组织、超 37.5 万个内皮细胞**，发现静脉内皮血管生成基因表达下降及细胞外基质和机械转导相关基因广泛改变 [73]。小鼠跨器官资源覆盖 **13 个器官、5 个年龄段、雌雄两性**，共 **93 只小鼠的 20,317,820 个细胞核**，默认核心集含 32 只野生型小鼠、11 个器官，但摘要未报告具体分析结果 [https://huggingface.co/datasets/transhumanist-already-exists/pansci-mouse-aging-snrna]。灵长类方面，恒河猴脑图谱覆盖 **11 个脑区、55 只 0.5–21 岁**个体、**530 万细胞**，识别衰老耗竭的脆弱神经元群体及仅在单细胞分辨率可见的胶质细胞组成变化，并发现与阿尔茨海默病特征重叠 [74]。脑衰老综述则从细胞类型中心视角总结年龄相关变化与细胞互作，并评述单细胞组学如何无偏评估年轻化干预，但受样本、批次和因果推断限制 [75]。

空间转录组把衰老图谱从细胞组成推进到微环境结构。小鼠 **9 种组织**的空间转录组显示，衰老敏感位点（SSS）与组织结构熵升高共定位，免疫球蛋白表达细胞聚集是其微环境特征；IgG 在雄性和雌性小鼠及人组织中积累，可诱导巨噬细胞和小胶质细胞促衰老，靶向降低 IgG 缓解小鼠多组织衰老 [13]。人皮肤的单细胞与空间转录组构建了 SenSkin™ 皮肤特异衰老基因集，发现光老化比时序衰老有更高衰老细胞负担，衰老细胞倾向聚集，衰老黑素细胞黑色素合成升高、衰老网状真皮成纤维细胞胶原和弹性纤维合成下降 [76]。人骨骼肌单核 RNA-seq 与 ATAC-seq 构建首个衰老人肌衰老细胞图谱，解析 SASP 异质性与动态，并提出 Maraviroc 作为 senotherapeutic 候选，但作者指出人肌肉 SnC/SASP 信息稀疏、既往证据存在冲突 [77]。

空间多组学进一步把染色质、翻译等维度纳入同一组织坐标。Slide-tags 单核空间转录组分析 **19 例死后供体、110 万细胞**，揭示纹状体一致分为六个区，每区由分子不同的棘状投射神经元群体界定并具空间协调的神经元-星形胶质细胞互作网络，配套小鼠图谱识别四个同源区并推断衰老相关变化 [78]。食蟹猴下丘脑-垂体-睾丸轴用空间 ATAC-RNA 测序结合单核与单细胞 RNA 测序，覆盖幼年、青春期、成年和老年阶段，刻画 KNDy 神经元、促性腺细胞、支持细胞和间质细胞的转录、染色质及空间变化，发现 KNDy 神经元在静息样与兴奋样状态间转换并发生空间重排 [79]。qRIBOmap 结合竞争性探针杂交与 80S 核糖体选择性识别，在同一细胞内以分子分辨率共测转录组与翻译组并原位定量翻译效率，用于解析衰老脑中的转录-翻译调控，但摘要未报告样本规模与定量验证结果 [80]。总体而言，空间方法在组织架构与微环境互作上提供了单细胞解离无法保留的信息，但多数研究仍以小鼠或有限供体为主，人类因果性与跨物种外推尚待验证。

### 2.4 衰老生物学基准与基础模型

衰老生物学基准的建立首先针对的是评测缺失问题。LongevityBench 覆盖 **17 项任务、5 个生物数据域**，评测来自 6 个开发团队的 **18 个前沿 AI 系统**，结果显示没有单一模型主导所有任务，且**组学年龄预测是最难的任务**，无论模型规模如何 [14]。同一工作微调的 5 个 **0.6B–9B Longevity-LLM** 可匹配或超过更大的前沿系统 [14]。与之呼应，Longevity-LLM v0.1 以 Qwen3-14B 在 DNA 甲基化、蛋白质组、临床生物标志物和 RNA 表达数据上经监督与强化微调，强化微调后表观年龄预测 **MAE 为 4.34 年**，超过 Horvath 多组织时钟，蛋白质组谱生成显著优于所有前沿 LLM [81]。不过后者自述为初期阶段性报告、模型规模有限且未说明数据规模与公开情况 [81]，而前者已公开基准、模型与研究界面 [14]。

针对单一模态的标准化评测也已出现。ComputAgeBench 以“可靠时钟应能区分健康个体与衰老加速疾病个体”为核心假设，整合 **66 个公开血液 DNA 甲基化数据集、覆盖 19 种衰老加速疾病**，测试 **13 个已发表表观遗传时钟模型**，另建 46 个数据集用于训练新时钟 [34]。其局限在于仅基于血液 DNA 甲基化、未覆盖其他模态，且全文未提供具体模型性能数值 [34]。单细胞层面的基准则评估 **10 个通用单细胞基础模型、3 个衰老专用模型**及传统方法，覆盖 5 个生物学问题、超过 **250 万单细胞转录组**；冻结预训练表征时 Geneformer 在时序年龄预测和年龄伪时间一致性上最佳，但 **2000 个高变基因平均表现更高**，多个模型在三种疾病背景中捕捉到正向分子年龄偏移 [35]。这说明专用基础模型的优势并非在所有评测口径下都成立。

多模态与跨物种基础模型代表了另一条路线。Precious3GPT 融合文本、表格和知识图谱表征，构建多模态多物种多组学多组织 Transformer，支持年龄预测、靶点发现、样本分类、药物敏感性预测及组学响应复现等任务 [15]。GenVinci 则基于 **ImageOmicsNet-300M** 语料库（含 3 亿单细胞与空间转录组谱、2490 万 H&E 预测虚拟空间转录组谱及 4623 张 H&E 切片，其中 1782 张来自衰老小鼠器官、人皮肤连续切片跨 50 年），从常规 2D 组织学重建 3D 组织场景，零样本泛化预测空间基因表达并映射衰老 [36]。两者均未在摘要中给出与其他基准的直接对照数值，因此难以判断其相对专用时钟的量化增益。

综述性证据对上述进展给出了方法学定位与保留意见。一篇覆盖 2016–2024 年 **125 篇同行评审研究**的叙述性综述总结了 CNN、RNN、GAN、LLM 和扩散模型在衰老时钟、合成数据生成、药物发现和多模态健康评估中的应用，但自述缺乏定量荟萃分析 [82]。另有综述认为表观时钟在预测生物年龄和健康表型上最准确，并讨论其与人类数字孪生的整合，同时指出数据整合、隐私、互操作性和纵向建模构成落地限制 [83]；一篇聚焦临床衰老时钟的综述强调 AI 集成学习与深度学习推动准确性、可解释性和泛化性进展，但全文不可得、具体数据与定量性能无法提取 [84]。方法学综述则把数据异质性、泛化性有限、可解释性不足和临床转化障碍列为主要挑战，并强调异步衰老与多模态融合 [16]。在干预评估方面，有观点文章主张评估应正确、有用、全面、可解释并考虑因果、跨学科、标准、纵向数据和已知衰老生物学，建议采用 LLM 结合知识图谱与检索增强生成并开展基准测试，但未提供具体实验验证或定量结果 [85]。这些综述与观点类证据共同指向一个尚未解决的张力：基准与专用模型已在特定任务上给出可比较的数字，但跨模态、跨队列的泛化与临床转化仍缺乏统一验证。

### 2.5 类器官、扰动与 Cell Painting 衰老建模

在细胞状态成像与扰动建模方面，**Cell Painting** 自 **2013** 年提出，作为基于显微成像的细胞标记检测方法，用于捕获细胞状态并优化图像型 profiling [43]。十年间其协议、特征提取、质控与批次校正持续改进，并已用于机制、毒性及多组学整合等应用；但该文为综述，未提供统一定量基准，依赖公开数据集与计算实验技术进展 [43]。

在扰动筛选与衰老检测的互补路径上，一项研究构建了人成纤维细胞的**可解释转录组年龄预测器**，并通过 cDNA 过表达筛选鉴定出 RNA 加工与剪接因子 **SRSF1**，其诱导可产生强烈的年轻化转录特征且不丧失细胞身份，体外实验显示可恢复年轻表型；局限在于仅体外成纤维细胞模型，样本规模与体内验证未提及 [42]。与之相对，另一项工作开发并表征首类用于体内无创检测和定量衰老细胞的 PET 示踪剂 **[18F]FPyGal**，目标是支持衰老治疗药物的个性化应用，但摘要未报告定量性能与体内验证细节 [44]。三者分别侧重成像 profiling、转录组重编程筛选与体内示踪，证据层面尚缺乏可直接比较的定量基准。

### 2.6 跨物种与跨组织衰老标志（脂质组等）

跨物种、多组织脂质组学比较显示，**脂酰链延长**是小鼠、线虫、果蝇和人类衰老的保守标志，人类心脏病进展中也出现类似的脂质延长 [86]。衰老并非单一脂质分子的增减，而表现为**向长链脂质转变并伴随短链脂质耗竭的比值性重塑** [86]。

在干预层面，饮食限制可缩短小鼠心脏脂质，提示该脂质重塑具有可调控性；研究进一步鉴定出脂质重塑因子 **Plb1** 参与调控这一过程 [86]。

## 3 数据与资源

在衰老生物标志物的数据与评估资源方面，**Biolearn** 作为开源库提供了统一框架，用于整理、协调和系统评估多种衰老生物标志物，覆盖多公开数据集，旨在解决跨人群验证缺乏标准化方法、标志物设计分散及数据集结构不一致等问题 [37]。该框架可揭示标志物在不同数据集间的表现、稳健性与泛化性，但其依赖已有公开数据，临床验证仍待推进 [37]。与之互补，**Immunosenescence Inventory** 聚焦免疫衰老，整合单细胞转录组、bulk转录组、表观组及TCR/BCR等多物种数据，并提供免疫细胞识别与免疫时钟计算工具 [38]；该数据库以 ImmPort、InnateDB、Aging Atlas 等既有数据库为参照，但未提供统一预测性能基准，单细胞免疫衰老覆盖仍有限 [38]。

在跨物种单细胞层面，**LACA** 整合了 **134 个物种**的单细胞转录组数据及其最大寿命信息，包含超 **1.48 亿细胞**和 **190 个注释细胞类型**，并提供长寿基因比较、基因-寿命相关性和细胞-寿命相关性等分析工具 [39]。与前述面向标志物评估或免疫衰老的数据库不同，LACA 的定位是跨物种长寿与衰老细胞分子程序的比较分析 [39]；三者在数据模态、物种覆盖和分析目标上各有侧重，尚未形成统一的预测性能比较基准 [37][38]。

## 4 应用与结果

在死亡与疾病风险预测方面，表观遗传时钟的年龄加速指标已从单队列扩展到多队列荟萃分析。早期研究在四个老年人纵向队列中计算DNA甲基化年龄与实际年龄之差（Δage），发现**Δage每高5年死亡风险增加21%，校正健康、生活方式和遗传因素后仍增加16%**，且Δage遗传度为0.43 [87]。随后一项扩展至**13个队列、13,089人（2,734例死亡）**的荟萃分析比较了Horvath 353 CpG与Hannum 71 CpG时钟，表观年龄与实足年龄相关系数为0.65-0.89，年龄加速与全因死亡风险增加相关，且纳入血液细胞组成信息可提升预测 [88]。在特定人群与疾病中，353 CpG时钟显示表观年龄加速存在种族和性别差异，并与冠心病及相关风险因素相关 [89]；HIV感染者相比未感染对照在血液和脑组织均表现出显著增加的表观年龄加速 [90]。不过，这些关联多为横断面观察，且血液细胞组成对估计的影响、种族/民族亚组有限等问题被列为局限 [88][89]。

时钟与功能表型的关联则呈现不一致。在Lothian Birth Cohort 1936中，表观年龄加速与70岁时的步行速度、握力、肺功能和认知能力横断面相关，但**不预测70至76岁间的功能下降** [91]。一项系统综述与荟萃分析检索299篇文献、提取**1050个EAA-因素关联和53种甲基化时钟**，对选定配对做随机效应荟萃分析，发现若干EAA与生理、认知、社会和环境因素存在显著汇总关联，并建立四级分类与TEAPEE数据库；但研究异质性大、部分关联证据有限、因果方向不明确 [92]。横断面相关与纵向预测能力之间的落差，是当前证据的主要争议点之一 [91][92]。

在干预与器官层面，衰老时钟开始用于评估可塑性与干预效果。异时心脏移植的多组学分析显示，移植心脏的DNA甲基化和基因表达生物年龄**快速同化受体年龄**而非保留供体年龄，且该效应仅限移植物、不影响受体全身生物年龄，提示系统环境驱动组织生物年龄 [93]。在雄性食蟹猴的40个月干预研究中，研究者利用多组织转录组、DNA甲基化、蛋白和代谢组构建猴衰老时钟，发现二甲双胍显著延缓衰老指标，**脑衰老约回退6年**，并保护脑结构、增强认知，部分由Nrf2激活介导；局限为仅雄性食蟹猴、样本量未明确、人类转化需进一步验证 [94]。此外，一项仅见标题的干细胞衰老时钟研究提出生物学年龄偏差与急性髓系白血病临床结局相关，但数据规模、验证与公开性均不明，具体定量结果未给出 [95]。

## 5 评测、可复现性与争议

（本节暂无入库证据）

## 6 空白与趋势

综合上述证据，该方向的趋势与空白可归纳为以下六条。

1. **从“预测实际年龄”转向“预测事件邻近度与干预响应”，但终点定义尚未统一。** 第一代时钟以实际年龄为目标，第二、三代转向健康结局，无偏比较显示第二、三代时钟在 174 种新发疾病上显著优于第一代 [2]，LinAge2 的 20 年死亡预测亦优于以实际年龄训练的时钟 [20]。更进一步，EPOCH 直接学习个体对未来发病与死亡的邻近程度，报告在系统性疾病终点上优于传统生物学年龄时钟 [10]，但其样本规模未在摘要中给出、相对优势缺独立复现。**空白在于：年龄差、事件邻近度、干预响应三类终点之间缺乏同一队列、同一评测口径下的系统对照**，现有证据分散在不同队列与不同模态，无法判断何种终点在何种应用场景下更优。

2. **多模态整合的收益已被反复报告，但“模态互补性”缺少可检验的量化框架。** 蛋白、代谢、影像与临床表型的器官特异时钟已覆盖数十万人规模 [8][21][9]，ProtBAG 与 9 个表型年龄差的整合报告跨器官特征可提升系统性疾病与死亡预测 [23]，UK Biobank 7 系统 78 项标志物的分析则区分了“水平偏移”与“协方差结构改变”两类衰老信号 [25]。但 StackAge 自述仅整合蛋白与代谢组、未纳入表观层 [22]，而表观时钟的生物学可靠性受免疫组成影响 [4]、跨组织一致性有限 [5]。**空白在于：缺少在统一数据与统一评测下量化“加入某一模态带来多少增量”的实验设计**，也缺少对缺失模态场景（临床最常见）的系统评估。

3. **跨队列泛化的证据方向不一致，偏差校正尚未成为标准流程。** 一方面，Horvath 与 PedBE 在墨西哥儿童青少年血样中准确性下降、需迁移学习 [28]，MRIBAG 报告腹部 MRI 特征共线性导致泛化差、脑模型存在域偏移 [9]，CTBA 队列以白人为主、外部验证有限 [29]；另一方面，GOLD BioAge 以轻量线性模型在 NHANES、UK Biobank 及三个中国队列均验证有效 [30]，器官特异蛋白时钟在中国与美国队列的跨队列相关达 0.98 与 0.93 [54]。同时，ML/AI 连续结局回归的系统预测偏差可扭曲甚至逆转下游关联 [26]，生物年龄不确定性 BAU 与 BAG 弱相关、随分子间年龄信号不一致而增加 [27]。**空白在于：缺少把偏差结构、不确定性量化与人群构成纳入同一外推性评估框架的基准**；Biolearn 提供了统一整理与评估的开源框架 [37]，但尚未覆盖多模态与纵向场景。

4. **单细胞与空间图谱快速扩张，但“细胞类型特异 vs 通用标志物”的争议未解，且图谱与时钟尚未打通。** SenePy 发现仅 58/1540 细胞类型组合的标志物重叠显著、通用 signature 被异质性掩盖 [12]，hUSI 则追求跨条件通用并在 bulk 与单细胞多种条件下优于 31 种方法 [41]，两者取向相反。**空白在于：这些图谱多停留在描述性资源层面，尚未系统转化为可跨组织、跨物种迁移的细胞类型特异时钟**；sc-ImmuAging 与 scAgeClock 仍以血液为主、外部验证有限 [11][40]，而空间多组学（如 qRIBOmap 的转录-翻译共测）尚未报告样本规模与定量验证 [80]。

5. **AI 基准与基础模型已起步，但评测覆盖与专用模型的真实增益仍不明确。** LongevityBench 覆盖 17 项任务、5 个数据域，评测 18 个前沿系统，结论是**组学年龄预测最难、无单一模型全能**，而 0.6B–9B 的专用 Longevity-LLM 可匹配更大通用模型 [14]。单细胞基准则显示冻结预训练表征时 Geneformer 最佳，但 2000 个高变基因平均表现更高 [35]，说明专用基础模型的优势并非在所有口径下成立。多模态基础模型 Precious3GPT [15] 与 GenVinci [36] 均未在摘要中给出与专用时钟的直接对照数值。**空白在于：缺少跨模态、跨队列、含缺失模态与纵向增量的统一基准**；ComputAgeBench 仅覆盖血液 DNA 甲基化且未提供具体性能数值 [34]，Longevity-LLM v0.1 自述为初期报告、未说明数据规模与公开情况 [81]。

6. **类器官、扰动与成像体系中的衰老建模明显滞后于组学时钟，且缺乏可比较的定量基准。** Cell Painting 自 2013 年提出并持续改进协议与批次校正，但相关综述未提供统一定量基准 [43]；成纤维细胞可解释转录组年龄预测器经 cDNA 过表达筛选鉴定 SRSF1 可诱导年轻化转录特征，但仅限体外模型、样本规模与体内验证未提及 [42]；[18F]FPyGal 作为体内衰老细胞 PET 示踪剂，摘要未报告定量性能与体内验证细节 [44]。扰动侧虽有 ClockBase Agent 再分析 43,602 个干预-对照比较 [32] 与 AURORA 生成式筛选并在线虫验证 [33]，但**空白在于：类器官与 cell painting 体系尚未建立与组学时钟可对齐的衰老评分与扰动响应基准**，也缺少把体外年轻化信号映射到体内时钟读出的桥接验证；跨物种脂质组学提示的脂酰链延长保守标志 [86] 尚未被纳入任何多模态时钟的模态集合。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 单组学衰老时钟（表观/蛋白/转录） | **成熟** | 表观时钟的方法框架已收敛并被反复验证：Horvath 泛组织甲基化年龄 [1] 与 PhenoAge [19] 构成两代基准，后续工作多为增量扩展；蛋白组时钟 [6] 与因果富集表观年龄 [3] 表明新模态/新解释仍在产出，但核心范式（监督回归到年龄+死亡率验证）未变。雷达样本中该节 n=31、中位引用 5、CNS 占比 0.16，符合「方法收敛、增量为主」的画像。 |
| 2.2 多模态整合与跨队列泛化 | **朝阳** | 近两年集中爆发且方法未收敛：血浆蛋白组连接脑-免疫衰老 [8]、MRI 多器官时钟 [9]、表型组性别特异动态 [66] 分别代表蛋白-影像-表型三条不同整合路线，尚无统一对齐/缺失模态处理标准；AI agent 挖掘干预 [32] 显示范式仍在扩张。雷达样本中该节 n=20、**近两年占比 0.92**、CNS 占比 0.5，是典型的「爆发但未收敛」。 |
| 2.3 单细胞与空间衰老图谱 | **朝阳** | 空间转录组揭示免疫球蛋白相关衰老 [13]、单细胞免疫衰老时钟揭示个体异质性 [11]、乳腺单细胞衰老图谱 [72] 均为近两年高影响力产出，但「单细胞时钟」的建模口径（细胞类型特异 vs 组织级、衰老细胞注释标准）尚未统一。雷达样本中该节 n=18、CNS 占比 0.67、中位引用 13，属高关注、方法待收敛。 |
| 2.4 衰老生物学基准与基础模型 | **萌芽** | 已有基准与规范类工作但数量少、引用低：ComputAgeBench 表观时钟基准 [34]、AI 干预评估验证要求 [85]、数字孪生综述 [83]。雷达样本中该节 n=11、**中位引用 0**、CNS 占比 0.09，说明尚无被广泛采纳的基准或基础模型，属早期探索。 |
| 2.5 类器官、扰动与 Cell Painting 衰老建模 | **证据不足** | 雷达样本仅 3 篇且无直接「类器官衰老时钟」建模证据：Cell Painting 十年综述 [43] 是成像方法综述而非衰老建模，转录组重编程筛选 [42] 与 PET 衰老示踪剂 [44] 属扰动/成像但非时钟建模。不足以判定阶段。 |
| 2.6 跨物种与跨组织衰老标志（脂质组等） | **证据不足** | 雷达样本仅 1 篇（长链脂质标志 [86]），无法形成阶段判断。 |
| 3 数据与资源 | **萌芽** | 统一衰老标志物 curation/evaluation 框架 [37]、免疫衰老多组学数据库 [38]、跨物种单细胞长寿资源 LACA [39] 均为 2025 年新出，资源刚起步、尚未形成被引用的标准数据集生态。 |
| 4 应用与结果 | **成熟** | 甲基化年龄预测死亡率 [87]、meta 分析预测时间到死亡 [88]、种族/性别/冠心病表观时钟分析 [89] 构成大量高引用应用证据（雷达样本中位引用 524），但多为既有钟的下游应用，方法增量有限。 |
| 5 评测、可复现性与争议 | **证据不足** | 雷达样本该节 **n=0**，无证据可判。 |

## 整体判断

这个方向整体处于**「单组学时钟已成熟、多模态整合与单细胞/空间图谱正处朝阳期、基准与基础模型尚在萌芽」的分层阶段**。雷达样本中近两年占比 **0.7**、CNS 占比 **0.35**，且 2.2/2.3 两节近两年占比分别达 **0.92/0.75**，说明当前增量主要来自多模态与单细胞/空间，而非传统甲基化时钟。窗口期估计 **12–24 个月**：多模态整合（模态对齐、缺失模态、跨队列校正）尚无公认方法，是当前最可占位的空档；一旦 ComputAgeBench 类基准 [34] 与统一 curation 框架 [37] 被社区采纳，方法竞争会迅速转向「在标准基准上刷分」，先发优势收窄。最大不确定性有三：**（1）** 多模态时钟的临床/监管验证标准未定，AI 干预评估验证要求 [85] 只是倡议；**（2）** 单细胞/空间衰老的「衰老细胞」注释与时钟定义不统一，跨数据集可比性存疑；**（3）** 类器官/扰动体系证据在雷达样本中几乎缺席（2.5 节 n=3 且无直接建模），该切口是否成立取决于能否拿到可公开的扰动-多组学配对数据。

## 接下来怎么做

1. **切入「多模态缺失模态 + 跨队列校正」方法层，用公共数据做 demo。** 用血浆蛋白组 [8] 与 MRI 多器官时钟 [9] 的公开系数/数据，构建「蛋白+影像+表型」在模态缺失下的对齐与插补框架，产出可复现 benchmark 与开源包。现在做是因为 2.2 节近两年占比 **0.92** 但方法未收敛，且尚无统一基准；你的多模态建模背景正好对口。

2. **把单细胞衰老时钟做成「细胞类型特异 + 跨组织可迁移」的建模问题。** 以单细胞免疫衰老时钟 [11] 与乳腺单细胞图谱 [72] 为锚点，解决细胞类型特异时钟的迁移与校准，产出跨组织单细胞衰老评分工具。现在做是因为 2.3 节 CNS 占比 **0.67**、方法口径未统一，先定义口径者占优。

3. **与类器官 + 多组学合作项目绑定，抢占 2.5 节空白。** 用合作项目的类器官扰动多组学数据，参照 Cell Painting 成像范式 [43] 与转录组重编程筛选 [42]，建立「扰动-衰老状态」预测模型并公开数据。现在做是因为雷达样本中该节仅 **n=3** 且无直接时钟建模，属证据不足的空白区，先发可定义问题。

4. **参与/对标衰老基准建设，把方法挂到标准评测上。** 以 ComputAgeBench [34] 与统一 curation 框架 [37] 为接口，把你的多模态/单细胞模型接入统一评测，产出可复现报告。现在做是因为 2.4 节中位引用 **0**、基准尚未定型，早期贡献者易成为事实标准。

5. **用跨物种单细胞资源做泛化验证，补强跨队列/跨物种叙事。** 借助 LACA 跨物种单细胞资源 [39] 与免疫衰老数据库 [38]，检验你的时钟在跨物种/跨组织上的泛化与失效模式，产出泛化性分析。现在做是因为资源 2025 年刚出、尚未被充分使用，且能直接回应 2.2 节「跨队列泛化」的核心缺口。

## 参考文献

1. DNA methylation age of human tissues and cell types. Genome Biology 2013. https://doi.org/10.1186/gb-2013-14-10-r115
2. An unbiased comparison of 14 epigenetic clocks in relation to 174 incident disease outcomes.. Nature communications 2025. https://doi.org/10.1038/s41467-025-66106-y
3. Causality-Enriched Epigenetic Age Uncouples Damage and Adaptation. bioRxiv 2023. https://doi.org/10.1038/s43587-023-00557-0
4. Biological Versus Technical Reliability of Epigenetic Clocks and Implications for Disease Prognosis and Intervention Response.. Aging cell 2026. https://doi.org/10.1111/acel.70635
5. Cross-tissue comparison of epigenetic aging clocks in humans.. Aging cell 2025. https://doi.org/10.1111/acel.14451
6. Proteomic aging clock predicts mortality and risk of common age-related diseases in diverse populations. Nature Medicine 2023. https://doi.org/10.1038/s41591-024-03164-7
7. Transcriptomic age prediction using mixture-of-experts models reveals tissue-specific aging signatures in large-scale human RNA-sequencing data. medRxiv 2025. https://doi.org/10.1101/2025.06.28.25330474
8. Plasma proteomics links brain and immune system aging with healthspan and longevity.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03798-1
9. MRI-based multi-organ clocks for healthy aging and disease assessment.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03999-8
10. Event-Proximity Organ Clocks in Humans Link Multi-organ Biology to Disease and Mortality.  . https://doi.org/10.64898/2026.11.25.26369010
11. Single-cell immune aging clocks reveal inter-individual heterogeneity during infection and vaccination.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00819-z
12. Unveiling the cell-type-specific landscape of cellular senescence through single-cell transcriptomics using SenePy.. Nature communications 2025. https://doi.org/10.1038/s41467-025-57047-7
13. Spatial transcriptomic landscape unveils immunoglobin-associated senescence as a hallmark of aging.. Cell 2024. https://doi.org/10.1016/j.cell.2024.10.019
14. An open benchmark and language models for AI in aging biology.. Cell 2026. https://doi.org/10.1016/j.cell.2026.08.026
15. Precious3GPT: multimodal multi-species multi-omics multi-tissue transformer for aging research and drug discovery.. Aging . https://doi.org/10.18632/aging.206447
16. Artificial intelligence approaches in biological age prediction: current status and challenges.. British journal of biomedical science 2026. https://doi.org/10.3389/bjbs.2026.16141
17. Responsiveness of epigenetic aging biomarkers to longevity interventions in humans.. Nature medicine 2026. https://doi.org/10.1038/s41591-026-04562-9
18. Longitudinal multiomics reveals personalized aging trajectories.. Nature aging . https://doi.org/10.1038/s43587-026-01248-2
19. An epigenetic biomarker of aging for lifespan and healthspan. bioRxiv 2018. https://doi.org/10.18632/aging.101414
20. LinAge2: providing actionable insights and benchmarking with epigenetic clocks.. npj aging 2025. https://doi.org/10.1038/s41514-025-00221-4
21. Multi-organ metabolome biological age implicates cardiometabolic conditions and mortality risk.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59964-z
22. StackAge: an ensemble-based clock for precise quantification of biological age using multi-omics data.. Briefings in bioinformatics 2026. https://doi.org/10.1093/bib/bbag271
23. Refining the generation, interpretation and application of multi-organ, multi-omics biological aging clocks.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00928-9
24. OMICmAge quantifies biological age by integrating multi-omics with electronic medical records.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01073-7
25. Distinct organ-specific aging patterns and cross-organ dynamics in healthy aging and chronic disease.. GeroScience . https://doi.org/10.1007/s11357-026-02693-y
26. Trustworthy ML/AI for Aging Clocks: Preventing Systematic Prediction Bias in Biological Age Estimation. bioRxiv 2026. https://doi.org/10.64898/2026.05.27.728155
27. Uncertainty redefines biological age.  . https://doi.org/10.64898/2026.09.26.26364091
28. BRIDGING THE GAP: ENHANCING THE GENERALIZABILITY OF EPIGENETIC CLOCKS THROUGH TRANSFER LEARNING.. The annals of applied statistics 2026. https://doi.org/10.1214/26-aoas2136
29. Biological age model using explainable automated CT-based cardiometabolic biomarkers for phenotypic prediction of longevity.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56741-w
30. Gompertz Law-Based Biological Age (GOLD BioAge): A Simple and Practical Measurement of Biological Ageing to Capture Morbidity and Mortality Risks.. Advanced science (Weinheim, Baden-Wurttemberg, Germany) 2025. https://doi.org/10.1002/advs.202501765
31. Integration of proteomic aging clocks in a phase 2a clinical trial supports simultaneous geroprotective assessment.. Nature Biotechnology 2026. https://doi.org/10.1038/s41587-026-03286-y
32. Autonomous AI Agents Discover Aging Interventions from Millions of Molecular Profiles. bioRxiv 2025. https://doi.org/10.1101/2023.02.28.530532
33. Multi-modality profiling identifies Neisseria flavescens as a central geroprotective oral commensal in humans.. Nature aging . https://doi.org/10.1038/s43587-026-01220-0
34. ComputAgeBench: Epigenetic Aging Clocks Benchmark. bioRxiv 2025. https://doi.org/10.1145/3711896.3737382
35. Benchmarking single-cell foundation models for aging biology.  . https://doi.org/10.64898/2026.09.21.753191
36. GenVinci reconstructs 3D molecular tissue scenes from histology to map senescence across aging and disease.  . https://doi.org/10.64898/2026.11.17.767412
37. A unified framework for systematic curation and evaluation of aging biomarkers.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00987-y
38. Immunosenescence Inventory-a multi-omics database for immune aging research.. Nucleic acids research 2025. https://doi.org/10.1093/nar/gkae1102
39. LACA: a cross-species single-cell resource for exploring longevity and aging-associated cellular and molecular programs.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1129
40. scAgeClock: a single-cell transcriptome-based human aging clock model using gated multi-head attention neural networks.. npj aging 2026. https://doi.org/10.1038/s41514-026-00379-5
41. A transcriptome-based human universal senescence index (hUSI) robustly predicts cellular senescence under various conditions.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00886-2
42. Transcriptomic reprogramming screen identifies SRSF1 as a regulator of aging.. Nature aging . https://doi.org/10.1038/s43587-026-01234-8
43. Cell Painting: a decade of discovery and innovation in cellular imaging.. Nature methods 2024. https://doi.org/10.1038/s41592-024-02528-8
44. First-in-class positron emission tomography tracer for in vivo imaging of senescence.. Cell . https://doi.org/10.1016/j.cell.2026.11.032
45. Epigenetic clocks and programmatic aging.. Ageing research reviews 2024. https://doi.org/10.1016/j.arr.2024.102546
46. Enhancing the performance and interpretability of epigenetic clocks.. Nucleic acids research 2026. https://doi.org/10.1093/nar/gkag661
47. Decoding disease-specific ageing mechanisms through pathway-level epigenetic clock: insights from multi-cohort validation.. EBioMedicine 2025. https://doi.org/10.1016/j.ebiom.2025.105829
48. A blood-based epigenetic clock for intrinsic capacity predicts mortality and is associated with clinical, immunological and lifestyle factors.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00883-5
49. Characterising developmental dynamics of adult epigenetic clock sites.. EBioMedicine 2024. https://doi.org/10.1016/j.ebiom.2024.105425
50. Circadian immune rhythms shape daily oscillations in human biological age.  . https://arxiv.org/abs/2612.17687
51. SARDINE unlocks EWAS summary statistics for large-scale epigenetic biomarker analysis.  . https://doi.org/10.64898/2026.11.05.763758
52. Epigenetic aging and transposon dysregulation reflect size-related lifespan compression in dogs.. Science (New York, N.Y.) . https://doi.org/10.1126/science.aeb2986
53. Proteomic aging clock (PAC) predicts age‐related outcomes in middle‐aged and older adults. Aging Cell 2024. https://doi.org/10.1111/acel.14195
54. Organ-specific proteomic aging clocks predict disease and longevity across diverse populations.. Nature aging 2025. https://doi.org/10.1038/s43587-025-01016-8
55. Construction and Validation of Plasma Protein-Based Musculoskeletal Biological Age and Genetic and Environmental Risk Profiles.. Aging cell 2026. https://doi.org/10.1111/acel.70636
56. An Extracellular Matrix Aging Clock Based on Circulating Matrisome Proteins Predicts Biological Aging and Disease.. Aging cell 2026. https://doi.org/10.1111/acel.70474
57. A proteomic signature of healthspan.. Proceedings of the National Academy of Sciences of the United States of America 2025. https://doi.org/10.1073/pnas.2414086122
58. Disease aging clocks in the plasma proteome stratify risk and track preclinical progression.  . https://doi.org/10.21203/rs.3.rs-10675323/v1
59. Intraindividual longitudinal changes of the proteome reveal dynamic markers of biological aging.  . https://doi.org/10.64898/2026.10.01.755909
60. A Novel Metabolomic Aging Clock Predicting Health Outcomes and Its Genetic and Modifiable Factors. Advancement of science 2024. https://doi.org/10.1002/advs.202406670
61. Pasta, a Versatile Transcriptomic Clock, Maps the Chemical and Genetic Determinants of Aging and Rejuvenation. bioRxiv 2025. https://doi.org/10.1002/advs.76740
62. Guided multi-agent AI invents highly accurate, uncertainty-aware transcriptomic aging clocks. bioRxiv 2025. https://doi.org/10.1101/2025.09.08.674588
63. DeepQA: A Unified Transcriptome-Based Aging Clock Using Deep Neural Networks.. Aging cell 2025. https://doi.org/10.1111/acel.14471
64. LivAge: An Online Aging Clock for Murine Transcriptomic Age Estimation.. Aging cell 2026. https://doi.org/10.1111/acel.70677
65. Multimodal organ aging clocks from routine chest computed tomography.  . https://doi.org/10.64898/2026.12.10.26369992
66. Phenome-wide associations of human aging uncover sex-specific dynamics.. Nature aging 2024. https://doi.org/10.1038/s43587-024-00734-9
67. Multimodal clocks of human aging.. Cell 2026. https://doi.org/10.1016/j.cell.2026.04.025
68. Caloric restriction in primates identifies AHSG as an endogenous geroprotective mimetic.. Cell metabolism . https://doi.org/10.1016/j.cmet.2026.11.022
69. Universal Single-Cell Transcriptomic Aging Clock powered by LLMs reveals targets to slow cellular aging. Innovation in aging 2025. https://doi.org/10.1093/geroni/igaf122.4305
70. Aging clocks delineate neuron types vulnerable or resilient to neurodegeneration and identify neuroprotective interventions.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01067-5
71. Advancing biological understanding of cellular senescence with computational multiomics.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02314-y
72. Comprehensive single-cell aging atlas of healthy mammary tissues reveals shared epigenomic and transcriptomic signatures of aging and cancer.. Nature aging 2024. https://doi.org/10.1038/s43587-024-00751-8
73. Uncovering the transcriptional hallmarks of endothelial cell aging via integrated single-cell analysis.. Nature aging . https://doi.org/10.1038/s43587-026-01247-3
74. Single-cell, multi-region profiling of the macaque brain across the lifespan.. Cell . https://doi.org/10.1016/j.cell.2026.09.014
75. Brain aging and rejuvenation at single-cell resolution.. Neuron 2025. https://doi.org/10.1016/j.neuron.2024.12.007
76. Mapping epidermal and dermal cellular senescence in human skin aging.. Aging cell 2024. https://doi.org/10.1111/acel.14358
77. Multiomics and cellular senescence profiling of aging human skeletal muscle uncovers Maraviroc as a senotherapeutic approach for sarcopenia.. Nature communications 2025. https://doi.org/10.1038/s41467-025-61403-y
78. Mesoscale molecular architecture of the striatum across cell types and adult aging.. Cell . https://doi.org/10.1016/j.cell.2026.10.029
79. A spatiotemporal atlas of maturation and aging of the male monkey hypothalamic-pituitary-testicular axis.. Cell stem cell . https://doi.org/10.1016/j.stem.2026.10.014
80. Spatial single-cell transcriptome-translatome co-profiling in the ageing brain.. Nature . https://doi.org/10.1038/s41586-026-11434-2
81. The End of Aging Clocks: Training Foundation Models to Reason in Aging and Longevity. bioRxiv 2026. https://doi.org/10.64898/2026.03.28.714980
82. Deep learning and generative artificial intelligence in aging research and healthy longevity medicine.. Aging 2025. https://doi.org/10.18632/aging.206190
83. From ageing clocks to human digital twins in personalising healthcare through biological age analysis.. NPJ digital medicine 2025. https://doi.org/10.1038/s41746-025-01911-9
84. The Evolving Landscape of Clinical Aging Clocks: From Epigenetic to Multi-Omics Integration.. Aging cell 2026. https://doi.org/10.1111/acel.70579
85. Validation Requirements for AI-based Intervention-Evaluation in Aging and Longevity Research and Practice. Ageing Research Reviews 2024. https://doi.org/10.1016/j.arr.2024.102617
86. Longer lipids mark aging and constrain lifespan.. Nature aging . https://doi.org/10.1038/s43587-026-01223-x
87. DNA methylation age of blood predicts all-cause mortality in later life. Genome Biology 2015. https://doi.org/10.1186/s13059-015-0584-6
88. DNA methylation-based measures of biological age: meta-analysis predicting time to death. Aging 2016. https://doi.org/10.18632/aging.101020
89. An epigenetic clock analysis of race/ethnicity, sex, and coronary heart disease. Genome Biology 2016. https://doi.org/10.1186/s13059-016-1030-0
90. HIV-1 Infection Accelerates Age According to the Epigenetic Clock. Journal of Infectious Diseases 2015. https://doi.org/10.1093/infdis/jiv277
91. The epigenetic clock is correlated with physical and cognitive fitness in the Lothian Birth Cohort 1936. International Journal of Epidemiology 2015. https://doi.org/10.1093/ije/dyu277
92. Breaking new ground on human health and well-being with epigenetic clocks: A systematic review and meta-analysis of epigenetic age acceleration associations.. Ageing research reviews 2024. https://doi.org/10.1016/j.arr.2024.102552
93. Transplanted hearts assimilate the recipient’s biological age. bioRxiv 2026. https://doi.org/10.64898/2026.09.15.751836
94. Metformin decelerates aging clock in male monkeys.. Cell 2024. https://doi.org/10.1016/j.cell.2024.08.021
95. A stem cell aging clock links biological age deviation to clinical outcome in acute myeloid leukemia. bioRxiv 2026. https://doi.org/10.64898/2026.02.12.703707
96. [dataset] transhumanist-already-exists/pansci-mouse-aging-snrna.  . https://huggingface.co/datasets/transhumanist-already-exists/pansci-mouse-aging-snrna
