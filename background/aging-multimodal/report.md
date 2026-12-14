# 多模态衰老时钟与生物年龄 · 方向背景报告

证据 92 篇 · 覆盖度 0.63 · 第 15 轮 · 更新 2026-12-14 · 数字核验删句 2

## 本次变更

- 新增 [26] Multimodal organ aging clocks from routine chest computed tomography

## 摘要（TL;DR）

- Horvath 多组织预测器整合 **82 个 Illumina 数据集、7844 个非癌样本、51 种组织/细胞类型**，从 21,369 个共有 CpG 中选出 **353 个时钟 CpG**，测试误差约 **3.6 年** [1]。
- 在 Generation Scotland 队列 **18,859 人**、174 种新发疾病、10 年随访中，13 种时钟与 57 种疾病共 **176 个 Bonferroni 显著关联**，GrimAge v2 和 DunedinPACE 各有 **72 个**显著关联 [2]。
- 在 83 人、9–70 岁的 **284 份**颊上皮、唾液、干血斑、白细胞层和外周血单核细胞样本中，口腔与血液组织的表观年龄平均差近 **30 年** [3]。
- UK Biobank 中基于 **2,897 个**血浆蛋白、**45,441 人**训练的时钟经 Boruta 筛选出 **204 个**蛋白，与实际年龄 Pearson **r=0.94** [4]。
- 基于 ARCHS4 **56,877 例**、2–114 岁、多组织 RNA-seq 的混合专家模型报告 **MAE=7.58 年**，但残差随年龄增大，百岁老人误差达 **±40 年** [5]。
- UK Biobank 血浆蛋白质组研究以 **2,916 种蛋白**估计 11 个器官的生物年龄，脑、动脉和整体年龄对传统年龄的预测 r² 达 **0.97** [6]。
- 迁移学习研究指出 Horvath 与 PedBE 等常用时钟在墨西哥儿童青少年目标队列中预测准确性下降，而该验证仅基于 **523 份血样** [7]。
- **sc-ImmuAging** 基于 **1081** 名 **18 至 97 岁**健康欧洲人 PBMC 的约 **130 万**细胞，用 LASSO、随机森林和 PointNet 为五类免疫细胞分别建模 [8]。
- **SenePy** 利用 **72** 个小鼠和 **64** 个人类加权单细胞转录组 signature 构建评分平台，发现仅 **58/1540** 细胞类型组合的标志物重叠显著 [9]。
- **LongevityBench** 以 17 项任务覆盖 5 个生物数据域，评测来自 6 个开发团队的 18 个前沿 AI 系统，结论是没有单一模型主导所有任务，且**组学年龄预测是最难的任务** [10]。

## 1 背景与定义

表观时钟的临床与流行病学证据已从单队列扩展到多队列荟萃与系统综述层面，但这一扩展同时暴露了“年龄加速”作为暴露变量的解释困难。四个老年人纵向队列的荟萃分析报告 Δage 每高 5 年全因死亡风险增加 21%、校正后仍增 16%，并给出 Δage 遗传度 0.43 [11]；13 个队列、13,089 人、2,734 例死亡的荟萃进一步比较 Horvath 353 CpG 与 Hannum 71 CpG 时钟，表观年龄与实足年龄相关 0.65–0.89，并指出血液细胞组成相关指标可提升死亡预测 [12]。系统综述纳入 299 篇文献、1050 个 EAA-因素关联与 53 种时钟，对选定配对做随机效应荟萃，报告若干 EAA 与生理、认知、社会和环境因素存在显著汇总关联并建立 TEAPEE 资源，但同时指出研究异质性大、部分关联证据有限、因果方向不明确 [13]。**这意味着“表观年龄加速”目前更像一个与多种暴露和结局相关的中介性指标，而非可直接解释为衰老速率的因果量。** 人群差异方面，353 CpG 时钟的多组织分析发现表观年龄加速存在种族和性别差异并与冠心病及相关风险因素相关 [14]；HIV 感染者在血液和脑组织中均显示显著增加的表观年龄加速 [15]；而 1936 年洛锡安出生队列在 70、73、76 岁的测量显示，表观年龄加速与 70 岁时体能认知横断面相关，却不预测 70 至 76 岁间的功能下降 [16]。**横断面关联与纵向预测力的这种分离，是表观时钟作为衰老速率指标必须面对的边界条件。**

在“时钟测的是什么”这一层，因果信息与通路级建模提供了两条不同的拆解路径。DamAge/AdaptAge 用表观全基因组孟德尔随机化识别可能因果影响衰老性状的 CpG，把甲基化变化分为损伤性与适应性两类，前者与死亡等不良结局相关、后者与有益适应相关，且两者对短期干预敏感 [17]。PathwayAge 放弃单 CpG、改用 GO/KEGG 通路级甲基化建模，在多队列和疾病组织中验证并识别疾病特异性衰老通路 [18]。与之并行，IC clock 把预测靶标从年龄换为内在能力，在 INSPIRE-T 队列 933 人 EPIC 数据上用弹性网筛选 91 个 CpG，IC 与年龄相关 rs=-0.65、DNAm IC 预测相关 0.61，并在 FHS 中验证其可预测死亡 [19]。**这些工作共同把“生物年龄”从单一标量推向“目标依赖的多重构造”：预测年龄、预测死亡、预测器官功能、预测内在能力，各自对应不同的 CpG 集合与解释框架，彼此不可互换。**

发育与生命周期视角则对成人时钟的静态假设提出挑战。把成人时钟位点拆回单个 CpG 的研究发现，其生命前二十年的轨迹高度异质且非线性，超过三分之一位点自出生即存在个体差异、高于非时钟位点，且出生变异与遗传背景和产前暴露相关 [20]；综述性工作则把 353 CpG 时钟与发育程序联系，提出发育相关基因作用在生命后期持续并变得有害 [21]。**若时钟位点的个体差异在出生时即已建立，那么“年龄加速”在多大程度上反映成年后的暴露累积、在多大程度上只是早期发育轨迹的延续，现有证据尚不能分离。** 这一空白直接关系到干预评估：TranslAGE 整合 51 项人类纵向干预研究、统一计算 16 种表观时钟与 94 种额外 DNAm 标志物，发现不同干预与时钟的响应差异显著，并指出文献碎片化与时钟面板不一致导致难以直接比较 [22]。**在时钟面板尚未标准化、且早期轨迹贡献未厘清之前，“某干预使表观年龄回拨若干年”的结论难以跨研究累积。**

可靠性问题在表观模态上被量化得最为具体，并已从技术层面上升到推断层面。跨组织可比性方面，83 人、284 份颊上皮、唾液、干血斑、白细胞层与外周血单核细胞样本显示口腔与血液组织表观年龄平均差近 30 年，多数血液时钟与口腔组织相关性低，Skin and Blood clock 一致性最高 [3]。推断层面，SARDINE 提出仅用 EWAS 汇总统计、时钟权重与参考甲基化协方差即可估计时钟与表型的关联，在 15,677 人、38 种表观标志物和 4 种表型上复现个体水平估计 [23]；而针对 ML/AI 连续结局回归的系统预测偏差研究指出，偏差可扭曲甚至逆转下游关联，产生“表观年龄越大肾功能越好”这类虚假关联，并提出约束优化回归框架改善校准 [24]。**技术重现性、跨组织可比性与下游关联有效性是三个不同层次的可靠性问题，现有文献常以其中一层的结果支持另一层的结论，这是该方向定义边界时最需要明确的区分。**

由此可以给出本方向的工作性边界。**多模态衰老时钟与生物年龄研究的对象，不是“年龄的预测精度”本身，而是可跨模态、跨组织、跨队列比较的衰老状态度量及其与结局的稳定关联**；其方法核心包括模态对齐与缺失模态处理、年龄偏倚与不确定性量化、跨队列校准与纵向增量学习；其效度检验至少应同时报告源队列拟合、外部队列校准与下游关联的稳健性。现有证据显示，单组学时钟在这三项上的表现并不同步：蛋白组时钟多依赖 UKB 单一平台、外部验证样本较小 [4]，转录组时钟在极端年龄误差达 ±40 年 [5]，影像时钟在源队列内可高度拟合实龄但跨机构稳健性未解 [25][26]。**因此，“多模态”的增益不能仅以源队列内的预测提升来论证，而须以跨模态一致性与跨队列可迁移性来定义。**

在评测与资源层面，方向正在形成“基准—基础模型—图谱”三层基础设施，但三层的衔接尚不完整。LongevityBench 以 17 项任务覆盖 5 个生物数据域、评测 18 个前沿系统，结论是没有单一模型主导所有任务且组学年龄预测最难 [10]；单细胞基准覆盖 5 个生物学问题、超过 250 万单细胞，发现冻结表征下 Geneformer 在时序年龄预测上最佳，但 2000 个高变基因的平均表现更高 [27]；ComputAgeBench 以“可靠时钟应能区分健康个体与衰老加速疾病个体”为核心假设，整合 66 个公开血液 DNA 甲基化数据集、19 种疾病、测试 13 个已发表模型 [28]。资源侧，Biolearn 提供标志物整理、协调与系统评估的统一框架 [29]，Immunosenescence Inventory 聚焦免疫衰老的多组学整合与免疫时钟计算 [30]，LACA 整合 134 个物种、超 1.48 亿细胞与 190 个注释细胞类型以支持跨物种寿命关联分析 [31]。**三者的覆盖范围各有取舍——ComputAgeBench 仅基于血液 DNA 甲基化、未覆盖其他模态 [28]，Immunosenescence Inventory 明确未提供统一预测性能基准 [30]——因此“某模型在某基准上最优”的结论目前无法跨基准拼接为统一排名。**

基础模型路线与专用模型路线之间的张力，构成了当前最实质的方法论分歧。Longevity-LLM v0.1 将 Qwen3-14B 在 DNA 甲基化、蛋白质组、临床生物标志物与 RNA 表达上经监督与强化学习微调，强化微调后表观年龄预测 MAE 为 4.34 年、超过 Horvath 多组织时钟，蛋白质组谱生成显著优于所有前沿 LLM [32]；LongevityBench 原文亦报告 0.6B–9B 的 Longevity-LLM 匹配或超过更大前沿系统 [10]；Precious3GPT 融合文本、表格与知识图谱表征，构建多模态多物种多组学多组织 Transformer [33]。**但“专用小模型优于通用大模型”的判断来自各研究内部的对照，任务设定、对照选择与评价指标不同，尚不能跨队列直接比较高下；Longevity-LLM 未说明数据规模与公开情况、Precious3GPT 摘要未给出样本数，可复现性仍是待解问题 [32][33]。**

细胞与扰动体系中的衰老建模，则把方向从“测量”推进到“可干预性检验”，但目前各模态证据彼此孤立。单细胞层面，sc-ImmuAging 基于 1081 名 18 至 97 岁健康欧洲人 PBMC 约 130 万细胞、为五类免疫细胞分别建模，并能揭示 COVID-19 感染后单核细胞与 BCG 接种后 CD8+T 细胞的年龄改变异质性 [8]；scAgeClock 采用门控多头注意力网络、利用 CZ CELLxGENE 超 7000 万细胞训练 [34]。细胞衰老识别本身存在取向冲突：SenePy 发现仅 58/1540 细胞类型组合的标志物重叠显著、已知标志物高度细胞类型特异 [9]，而 hUSI 从 73 项公开 RNA-seq 研究学习通用衰老特征、在多种条件下优于 31 种方法 [35]。扰动侧，人成纤维细胞的可解释转录组年龄预测器用于 cDNA 过表达筛选，鉴定出剪接因子 SRSF1 可产生强烈年轻化转录特征且不丧失细胞身份，但限于体外模型、样本规模与体内验证未提及 [36]；Cell Painting 自 2013 年提出以来已发展为标准化图像型 profiling 手段，但相关证据为综述、未提供统一定量基准 [37]。**成像表型筛选与转录组重编程筛选分属两种模态，前者提供扰动响应框架但无定量基准、后者给出具体因子但缺乏规模与体内信息，二者尚不能相互印证；类器官体系中的衰老建模在本证据清单中亦未见可提取的定量结果，这是该方向定义边界时应明确标注的空白。**

最后，系统环境对组织生物年龄的驱动作用，对“时钟分数即细胞内在衰老程度”的默认假设构成直接挑战。异时心脏移植的多组学分析显示，移植心脏的 DNA 甲基化与基因表达生物年龄快速同化受体年龄、而非保留供体年龄 [38]。**若组织生物年龄可被系统环境快速改写，则时钟测量更接近“组织当前状态”而非“细胞累积损伤”，这既为干预提供了窗口，也要求纵向设计区分状态波动与速率改变。** 与之呼应，概率框架从预测年龄分布的均值与宽度分别导出 BAG 与生物年龄不确定性，在超过 45 万名 UK Biobank 参与者中显示二者弱相关、且不确定性随个体分子间年龄信号不一致而增加 [39]；EPOCH 框架则直接学习个体对未来发病与死亡的邻近程度，报告其死亡率时钟在预测系统性疾病终点上优于传统生物学年龄时钟 [40]。**“生物年龄应作为实龄的回归目标还是结局风险的直接预测目标”尚未形成共识，而这一选择决定了多模态整合时应对齐的是年龄轴还是风险轴——这是本方向在定义层面最需要前置澄清的问题。**

## 2 方法学


### 2.1 单组学衰老时钟（表观 / 蛋白 / 转录）

表观遗传时钟是单组学衰老时钟中发展最成熟的一支。Horvath 多组织预测器整合 **82 个 Illumina 数据集、7844 个非癌样本、51 种组织/细胞类型**，用弹性网络从 21,369 个共有 CpG 中选出 **353 个时钟 CpG**，测试误差约 **3.6 年**，并显示早衰症不符合正常衰老、iPS 重编程可将表观时钟重置为 0 [1]。该工作也确立了后续争论的一个基点：时钟预测的是年龄，还是生物学年龄——同一研究只能提示后者，无法直接证明 [1]。综述性工作进一步把 353 CpG 时钟与发育程序联系起来，指出时钟 CpG 邻近 Hox、polycomb 等发育基因，且时钟从胚胎发育到老年持续运行 [21]。

以实际年龄为训练目标的第一代时钟之后，第二代转向以结局为替代指标。DNAm PhenoAge 用包含临床表型年龄的复合指标替代实际年龄，通过两步流程筛选 CpG，报告其在全因死亡、癌症、健康寿命、身体功能和阿尔茨海默病预测上优于既往指标 [41]。但该研究基于全血开发，摘要未给出样本规模与误差指标，机制解释有限 [41]。更大规模的无偏比较支持这一代际差异：在 Generation Scotland 队列 **18,859 人**、174 种新发疾病、10 年随访中，完全校正模型下 13 种时钟与 57 种疾病共 **176 个 Bonferroni 显著关联**，GrimAge v2 和 DunedinPACE 各有 **72 个**显著关联，而第一代时钟关联有限 [2]。LinAge2 的评测同样显示，以生存和功能衰老训练的时钟优于以实际年龄训练的时钟，其 20 年全因死亡 **AUC=0.8440**，优于 PhenoAge DNAm 的 0.7859 和 GrimAge2 的 0.8233 [42]。

表观时钟的生物学解释仍是争议焦点。一项工作分析时钟 CpG 与转录因子结合位点的重叠，发现多数时钟 CpG 并不落在已知 TFBS 上，说明时钟精度并非主要由 TF 结合动态驱动；但仅用弱相关的非 TFBS CpG 建模，**MdAE=3.77 年**，优于 Horvath1 的 5.95 年、接近 PhenoAge 的 3.79 年，且移除 88,007 个 CpG 后误差才降至随机水平 [43]。另一条路线用表观全基因组孟德尔随机化识别可能因果的 CpG，构建分别追踪损伤性与适应性甲基化变化的 **DamAge** 和 **AdaptAge**，发现前者与死亡等不良结局相关、后者与有益适应相关，且两者对短期干预敏感 [17]。PathwayAge 则放弃单 CpG，改用 GO/KEGG 通路级甲基化建模，在多队列和疾病组织中验证并识别神经退行、免疫失调、代谢病相关通路 [18]。这些尝试共同指向一个问题：现有时钟的 CpG 集合未必承载清晰的调控机制 [43][17]。

表观时钟的可靠性问题开始被系统量化。跨组织可比性是另一处硬约束：在 83 人、9–70 岁的 **284 份**颊上皮、唾液、干血斑、白细胞层和外周血单核细胞样本中，口腔与血液组织的表观年龄平均差近 **30 年**，多数血液时钟与口腔组织相关性低，**Skin and Blood clock** 一致性最高 [3]。这直接限制了把血液训练时钟外推到口腔样本的做法 [3]。

表观时钟也被用于超越“年龄”的靶标。IC clock 在 INSPIRE-T 队列 **933 人** EPIC 甲基化数据上用弹性网筛选 **91 个 CpG** 预测内在能力，IC 与年龄负相关 **rs=-0.65**，DNAm IC 预测相关 **0.61**，并在 FHS 中验证其可预测死亡、关联临床与免疫及生活方式因素 [19]。发育视角的研究把成人时钟位点拆回单个 CpG，发现其生命前二十年的轨迹高度异质且非线性，**超过三分之一**位点自出生即存在个体差异、高于非时钟位点，且出生变异与遗传背景和产前暴露相关 [20]。干预响应性方面，TranslAGE 整合 **51 项**人类纵向干预研究，统一计算 16 种表观时钟和 94 种额外 DNAm 标志物，发现不同干预与时钟的响应差异显著，并指出文献碎片化、时钟面板不一致导致难以直接比较 [22]。方法学上，SARDINE 提出仅用 EWAS 汇总统计、时钟权重和参考甲基化协方差即可估计时钟与表型的关联，在 **15,677 人**、38 种表观标志物和 4 种表型上复现个体水平估计 [23]。

蛋白质组时钟依托血浆蛋白的高通量检测快速扩张，规模是其主要优势。UK Biobank 中基于 **2,897 个**血浆蛋白、**45,441 人**训练的时钟经 Boruta 筛选出 **204 个**蛋白，与实际年龄 Pearson **r=0.94**，其年龄差与 27 个衰老表型、全因死亡和 26 种年龄相关疾病关联，并在 CKB（3,977 人）和 FinnGen（1,990 人）中独立验证 [4]。同样基于 UKB 的 PAC 使用 Olink 2923 蛋白、**53,021 名** 39–70 岁参与者，以 LASSO 训练预测全因死亡，随访超 10 年，报告 PAC 年龄偏差与死亡及多种年龄相关疾病显著关联 [44]。

蛋白组时钟的靶标也从死亡扩展到健康寿命与特定系统。HPS 基于 UKB **53,018 人**、2,920 种蛋白构建，随访 **13.5 年**，在 43,119 名基线健康者中有 **12,427 人（28.8%）**发生健康寿命终点事件，较低 HPS 与更高死亡风险和慢性阻塞性肺病等年龄相关疾病相关 [45]。MSKAge 与 MSKAgeMort 在 **21,070 名** UKB 参与者中开发，MSKAge 相关女性 **r=0.62**、男性 **r=0.56**，MSKAgeMort 相关女性 **r=0.93**、男性 **r=0.88**，其加速指标可预测死亡、肌肉骨骼疾病和年龄相关疾病 [46]。ECM 时钟仅用 **14 个**血浆蛋白，报告 ECM 蛋白随龄呈 U 型轨迹、最低点约 **40–50 岁**，并称该时钟可区分健康与疾病，但 Robbins 队列最老仅 66 岁、U 型轨迹较弱 [47]。疾病特异的蛋白组时钟则针对 **31 种**年龄相关疾病构建，在 **44,526 名** UKB 参与者中，疾病年龄差可将同龄人 10 年发病率区分达 **20 倍**，每增加 1 年差距使 2 型糖尿病风险升高 **24%**、慢性肾病 **21%** [48]。纵向数据提供了另一类证据：KORA 队列 **9105 样本、4100 人、25–88 岁**、最多三个时间点的 LC-MS 血浆蛋白组显示，蛋白质组年龄加速与生活方式和临床风险因素相关，心血管代谢暴露共享蛋白组特征，而吸烟和体力活动具独特特征 [49]。

转录组时钟的突出困难是平台与组织异质性，近期工作多以大规模聚合数据和模型结构应对。Pasta 采用“年龄偏移”学习框架，声称可跨 bulk 与单细胞 RNA-Seq、微阵列及物种预测相对年龄，在对比中优于 MultiTIMER 和 tAge，能区分衰老、静息与干细胞状态，并可分层肿瘤分级和生存，p53 相关基因贡献显著 [50]。基于 ARCHS4 **56,877 例**、2–114 岁、多组织 RNA-seq 的混合专家模型报告 **MAE=7.58 年**，肺和脑预测最佳、肝较差，FOSB 重要性 **1.00**、C4B_2 为 0.95、PAX8-AS1 为 0.85、MT-RNR2 为 0.64、GFAP 为 0.53，但残差随年龄增大，百岁老人误差达 **±40 年** [5]。K-Dense 在 ARCHS4 **57,584 样本、28 组织、1,039 队列、1–114 岁**上报告 **R²=0.854、MAE=4.26 年**，并提供校准置信区间以标记过渡期和极端年龄的预测 [51]。DeepQA 则针对“仅在健康样本上训练、却在健康与非健康样本上推断”的偏倚，用混合专家与 Hinge-MAE 损失在 **3060 样本、31 数据集**上训练，报告在健康和非健康受试者上均优于现有方法 [52]。这些 MAE 数字来自不同数据集与组织构成，不宜直接横向比较高低 [5][51]。

转录组时钟也延伸到模式动物与干预评估。LivAge 基于小鼠肝脏 RNA-seq 训练，在早衰综合征模型中显示转录组年龄增加，并用于评估 Snell Dwarf、Ames Dwarf、GHR 缺陷及热量限制等干预，但仅基于肝脏组织、验证范围有限 [53]。跨物种方面，犬表观时钟利用 **894 只犬的 1640 份**甲基化组，可预测死亡率且生命早期表观遗传衰老最快，大体型和雄性犬寿命更短且分子衰老加速，体型相关甲基化变化集中于转座子元件、性别相关变化集中于 X 染色体 [54]。多组学整合虽超出单组学范畴，但提供了单组学时钟的相对定位：StackAge 整合 UKB **30,376 人**的 2,923 蛋白与 251 代谢物，与实际年龄 Pearson **r≈0.93**，并报告 2 型糖尿病、阿尔茨海默病和慢性肾病 **AUC 超过 0.90**，其对照即 Horvath、Hannum、MileAge 等单组学时钟 [55]。代谢组时钟 MetaboAgeMort 在 UKB **239,291 人**中选出 **185 个**死亡相关代谢标志物，训练 167,506、测试 71,785 人，报告其提升 10 年死亡预测并关联疾病、可调因素和遗传位点 [56]。

综合来看，单组学时钟的分歧不在“能否预测年龄”，而在预测目标、组织适用范围与可靠性三条轴上。以实际年龄为目标的第一代时钟在疾病场景中效用有限，而以死亡、健康寿命或器官功能为目标的时钟关联更强，但这类目标本身依赖队列定义，如健康寿命终点事件比例 **28.8%** 即来自特定 UKB 子集 [2][45]。组织与平台外推是共同的薄弱环节：血液训练的表观时钟在口腔组织平均差近 **30 年**，转录组时钟在极端年龄误差达 **±40 年**，蛋白组时钟则多依赖 UKB 单一平台、外部验证样本较小 [3][5][4]。可靠性研究进一步提示，技术重现性好并不等于生物学可靠，这使“时钟分数变化即干预有效”的推断需要更谨慎的对照 [57][22]。

### 2.2 多模态整合与跨队列泛化

多模态整合的起点是同一队列内跨器官、跨组学的拼接。UK Biobank 血浆蛋白质组研究以 **2,916 种蛋白**估计 11 个器官的生物年龄，脑、动脉和整体年龄对传统年龄的预测 r² 达 **0.97**，器官年龄差与心衰、慢阻肺等未来发病及死亡相关 [6]。同一数据体系下另一项工作用 **2,448 种血浆蛋白**构建 11 个 ProtBAG，强调年龄偏倚校正与器官蛋白特异性，并报告跨器官特征整合可提升系统性疾病类别和全因死亡预测 [58]。代谢组方向则把框架扩展到 **107 种非衍生代谢物**、274,247 人，5 个 MetBAG 在独立测试集中与年龄的 Pearson r 为 **0.25<r<0.42**，平均绝对误差约 6 年，并关联 525 个疾病终点 [59]。三者的预测强度差异既反映组学层本身的信息量，也反映器官定义与建模策略的不同，不宜跨研究直接比较高低。

影像模态提供了另一条并行路线。七个 MRI 器官时钟（脑、心、肝、脾、脂肪、肾、胰）在留出测试中 Pearson r 为 **0.23–0.77**、MAE 约 5 年，并关联 2,923 种蛋白与 327 种代谢物 [25]；该工作明确指出腹部 MRI 特征共线性导致泛化较差、脑模型在外部队列存在域偏移。基于腹部 CT 的 CTBA 模型以 8 个心脏代谢标志物预测长寿，其 IPA 为 **29.2**，优于同一研究内人口学模型的 21.7 [60]，但队列以白人为主（92%）、外部验证有限。TomoClock 用 46,344 例胸部 CT 与放射报告句子构建十器官时钟，各器官年龄与实龄相关 **0.80–0.95**、全局相关 0.96，心脏年龄差检测心脏增大的 AUC 为 0.857 [26]。这些数字说明影像时钟在源队列内可高度拟合实龄，但跨机构、跨扫描协议的稳健性仍是未解问题。

跨队列泛化在表观遗传时钟上暴露得最直接。迁移学习研究指出 Horvath 与 PedBE 等常用时钟在墨西哥儿童青少年目标队列中预测准确性下降，需借助 Kriging 与 DNN 特征适配校准 EPIC 850K 阵列数据，而该验证仅基于 **523 份血样** [7]。多组学电子病历路线则展示了更大规模的异质队列验证：OMICmAge 等在 MGB 约 31,000 人中开发，并在 All of Us 10,769 人、TruDiagnostic 14,213 人、Generation Scotland 18,672 人中进行验证 [61]。GOLD BioAge 走的是轻量化路线，以 Gompertz 风险函数把常规临床标志物映射到死亡风险，并在 CHARLS、CLHLS、RuLAS 三个中国队列验证 [62]。三类工作对"泛化"的定义并不一致：有的指跨人群校准，有的指跨平台迁移，有的指跨国家队列的外部验证，因此其结论不能互相替代。

人群多样性是另一个争议点。mCAS 队列纳入 **2,019 名** 18–91 岁中国人，构建核心能力时钟、多模态时钟与器官相关时钟三层框架，报告血浆蛋白时钟可代理系统生理能力、凝血因子年龄依赖积累驱动多器官衰老与炎症 [63]；其样本量与 UK Biobank 数十万人级研究相差一个量级以上，跨族群适用性未说明。以色列 10K 项目以 1 万名 40–70 岁健康人、每 2 年随访的深度表型数据揭示男女衰老模式差异，高 BA 与年龄相关疾病患病率升高相关 [64]。UK Biobank 的 78 项生物标志物分析进一步显示，心血管、肺和代谢系统以标志物表达水平改变为主，而肾脏、免疫、肝脏和肌肉骨骼系统以协方差结构改变更明显 [65]，提示"器官年龄"的可估计性本身依赖该器官信号以何种统计形式呈现。

方法学层面的分歧集中在偏差与终点定义。有研究系统刻画了 ML/AI 连续结局回归的系统预测偏差，指出其可扭曲甚至逆转下游关联，例如产生"预测脑龄越大认知越好"或"表观年龄越大肾功能越好"的虚假关联，并提出约束优化回归框架改善校准 [24]。与之呼应，概率框架从预测年龄分布的均值与宽度分别导出 BAG 与生物年龄不确定性（BAU），在超过 **45 万名** UK Biobank 参与者中显示 BAU 与 BAG 弱相关、并随个体分子间年龄信号不一致而增加 [39]。EPOCH 框架则改变预测目标本身，直接学习个体对未来发病与死亡的邻近程度，报告死亡率 EPOCH 时钟在预测系统性疾病终点上优于传统生物学年龄时钟 [40]。这些工作共同表明，"生物年龄"究竟应作为实龄的回归目标还是作为结局风险的直接预测目标，尚未形成共识。

在应用端，多模态时钟已开始进入干预评估与假设生成。一项 12 周特发性肺纤维化 2a 期试验比较 ProtAge、OrganAgemortality、OrganAgechrono、PAC、ipfP3GPT、PAOPAC 六种蛋白质组时钟，六者一致预测治疗组生物年龄更低，但作者承认蛋白质组时钟无法单独区分衰老与疾病特异效应，需借助通路分析间接分离抗衰老与抗纤维化作用 [66]。ClockBase Agent 整合 40 余种衰老时钟再分析人鼠甲基化与 RNA-seq 数百万样本、43,602 个干预-对照比较，报告超 500 种干预显著降低生物年龄，同时发现更多干预加速而非延缓衰老、疾病状态多加速生物年龄 [67]。AURORA 生成式多模态框架则把时钟用于干预计算筛选，预测 Neisseria flavescens 为顶级候选，并以线虫实验验证活菌可延长寿命和健康寿命 [68]。这类"时钟即筛选器"的用法依赖已有时钟的预测效度，其结论强度受限于时钟本身的跨队列稳健性。

总体来看，多模态整合的收益在多项研究中被报告为对系统性疾病和死亡预测的提升 [58][25]，但代价是模态可得性、平台差异与器官定义带来的异质性。纵向多组学被提出用于刻画个体化衰老轨迹，然而现有摘要未提供可提取的方法细节与定量结果 [69]，这一方向目前仍缺少可比较的实证支撑。跨队列泛化的真正瓶颈，可能不在于模型容量，而在于年龄偏倚、不确定性量化与终点定义这些方法学选择能否在不同人群与平台间保持一致。

### 2.3 单细胞与空间衰老图谱

单细胞转录组已被用于构建细胞类型特异的衰老时钟。**sc-ImmuAging** 基于 **1081** 名 **18 至 97 岁**健康欧洲人 PBMC 的约 **130 万**细胞，用 LASSO、随机森林和 PointNet 为五类免疫细胞分别建模，内外验证表现优于对照，并能揭示 COVID-19 感染后单核细胞和 BCG 接种后 CD8+T 细胞的年龄改变异质性 [8]。与之不同，**scAgeClock** 采用门控多头注意力神经网络，利用 CZ CELLxGENE 超 **7000 万**细胞数据训练，在与其他基线模型比较中精度更高，可在单细胞水平估计转录组年龄 [34]。另有工作把单细胞转录组表示为基因名序列的「细胞句子」，微调预训练大语言模型，在数百万细胞上训练后实现单细胞分辨率年龄预测，并提名调控后降低转录年龄的候选靶点 [70]。这些时钟的差异主要在建模策略与数据来源，而非同一队列内的直接比较。

在神经元层面，衰老时钟被用于区分易感与耐受细胞类型。对线虫 **128** 种神经元类型的预测年龄从约 **98h** 到 **177h**，近 **2 倍**差异，两个时钟相关 Pearson **0.65**（P=5.5×10−17）；较老神经元更易早期退化，药理学抑制翻译可预防，并筛选出丁香酸和 vanoxerine 保护神经元 [71]。该结果基于线虫，作者指出与人类脑衰老转录模式的相关性仍需进一步验证 [71]。

细胞衰老的识别方法本身存在显著异质性争议。**SenePy** 利用 **72** 个小鼠和 **64** 个人类加权单细胞转录组 signature 构建评分平台，发现仅 **58/1540** 细胞类型组合的标志物重叠显著，已知标志物高度细胞类型特异，通用 signature 会被细胞异质性掩盖 [9]。**hUSI** 则从 **73** 项公开 RNA-seq 研究学习通用衰老特征，在 bulk 和单细胞多种条件下优于 **31** 种方法，并用于 COVID-19 肺组织和黑色素瘤组织 [35]。两者取向相反——一个强调细胞类型特异、一个强调通用——提示「通用衰老评分」与「细胞类型特异评分」之间尚无定论；综述亦指出缺乏特异性标志物、衰老细胞稀少且异质动态是共同瓶颈 [72]。

空间维度上，小鼠九组织的空间转录组显示衰老敏感斑点与组织结构熵升高共定位，免疫球蛋白表达细胞聚集是其微环境特征，**IgG** 在雄性和雌性小鼠衰老组织及人组织中积累，靶向降低 IgG 可缓解小鼠多组织衰老 [73]。人皮肤的单细胞与空间转录组构建了 **SenSkin™** 皮肤特异衰老基因集，发现光老化的衰老细胞负担高于时序衰老，衰老黑素细胞黑色素合成升高、衰老网状真皮成纤维细胞胶原和弹性纤维合成下降 [74]。纹状体的 Slide-tags 单核空间转录组分析 **19** 例死后供体、**110 万**细胞，揭示纹状体一致分为 **六个区**，每区由分子不同的棘状投射神经元群体界定，并构建配套小鼠图谱识别 **四个**同源区以推断衰老相关变化 [75]。

多组学图谱进一步把衰老变化落到染色质与空间组织层面。小鼠乳腺 scRNA-seq 与 snATAC-seq 比较 **3 月龄**与 **18 月龄**，发现上皮 AV/HS 减少、肌上皮增加，免疫髓系/浆细胞/记忆 T 增加、naive T 减少，成纤维细胞增加，并呈现衰老与癌症相关的表观与转录特征 [76]。人骨骼肌单核 RNA+ATAC 多组学构建了首个衰老人肌衰老细胞图谱，解析 SASP 异质性与动态，并提出 Maraviroc 作为肌少症衰老治疗候选 [77]。食蟹猴下丘脑-垂体-睾丸轴的空间 ATAC-RNA 联合单核/单细胞 RNA 测序覆盖幼年、青春期、成年和老年阶段，发现 KNDy 神经元在静息样与兴奋样状态间转换并发生空间重排 [78]。

跨器官、跨物种的资源型图谱正在扩大尺度。人内皮细胞图谱 **HAECA** 整合 **12** 种人体组织、超 **37.5 万**个内皮细胞，发现静脉内皮血管生成基因表达下降及细胞外基质和机械转导相关基因广泛改变 [79]。小鼠单核转录组图谱覆盖 **13** 个器官、**5** 个年龄段、雌雄两性，共 **93** 只小鼠 **20,317,820** 个细胞核，默认核心集含 **32** 只野生型小鼠、**11** 个器官 [https://huggingface.co/datasets/transhumanist-already-exists/pansci-mouse-aging-snrna]。恒河猴脑图谱覆盖 **11** 个脑区、**55** 只 **0.5–21 岁**恒河猴、**530 万**细胞，识别衰老耗竭的脆弱神经元群体及仅在单细胞分辨率可见的胶质细胞组成变化，其特征与阿尔茨海默病重叠 [80]。这些图谱多为描述性资源，摘要未报告统一的分析结论，其价值在于为跨器官比较提供细胞类型与基因表达层面的基础 [https://huggingface.co/datasets/transhumanist-already-exists/pansci-mouse-aging-snrna]。

### 2.4 衰老生物学基准与基础模型

衰老生物学正从单一模态的专用时钟走向标准化基准与基础模型并行的阶段。**LongevityBench** 以 17 项任务覆盖 5 个生物数据域，评测来自 6 个开发团队的 18 个前沿 AI 系统，结论是没有单一模型主导所有任务，且**组学年龄预测是最难的任务**，与模型规模无关 [10]。与之呼应，单细胞层面的基准评估了 10 个通用单细胞基础模型、3 个衰老专用模型及传统方法，覆盖 5 个生物学问题、超过 250 万单细胞转录组，发现冻结预训练表征下 Geneformer 在时序年龄预测和年龄伪时间一致性上最佳，但**2000 个高变基因的平均表现更高** [27]。表观遗传方向则有 ComputAgeBench，以「可靠时钟应能区分健康个体与衰老加速疾病个体」为核心假设，整合 66 个公开血液 DNA 甲基化数据集、覆盖 19 种疾病，测试 13 个已发表模型，并另建 46 个数据集用于训练新时钟 [28]。这些基准的共同取向是把评测从单一数据集性能转向跨任务、跨模态的标准化比较，但覆盖范围各有取舍：ComputAgeBench 仅基于血液 DNA 甲基化，未覆盖其他模态 [28]。

基础模型路线试图用统一模型替代大量模态专用的专家模型。Longevity-LLM v0.1 将 Qwen3-14B 在 DNA 甲基化、蛋白质组、临床生物标志物和 RNA 表达数据上经监督与强化学习微调，强化微调后**表观年龄预测 MAE 为 4.34 年**，超过 Horvath 多组织时钟，蛋白质组谱生成显著优于所有前沿 LLM [32]。LongevityBench 原文亦报告 **0.6B–9B 的 Longevity-LLM 匹配或超过更大前沿系统** [10]。Precious3GPT 则融合文本、表格和知识图谱表征，构建多模态多物种多组学多组织 Transformer，支持年龄预测、靶点发现、样本分类、药物敏感性预测及组学响应复现等任务 [33]。组织层面，GenVinci 基于 ImageOmicsNet-300M 语料库（含 3 亿单细胞与空间转录组谱、2490 万 H&E 预测虚拟空间转录组谱及 4623 张 H&E 切片，其中 1782 张来自衰老小鼠器官、人皮肤连续切片跨 50 年），从常规 2D 组织学重建 3D 组织场景并零样本预测空间基因表达以映射衰老 [81]。值得注意的是，「专用小模型优于通用大模型」这一判断目前来自不同研究内部的对照，尚不能跨队列直接比较高低。

综述性证据勾勒出同一演进方向，但多停留在框架层面。有综述梳理 2016–2024 年间 125 篇同行评审研究，总结 CNN、RNN、GAN、LLM 和扩散模型在衰老时钟、合成数据生成、药物发现和多模态健康评估中的应用，属叙述性综述、缺乏定量荟萃分析 [82]。另有综述认为表观时钟在预测生物年龄和健康表型上最准确，并讨论其与「人类数字孪生」结合，但落地受数据整合、隐私、互操作性和纵向建模挑战限制 [83]。临床衰老时钟的综述强调 AI、集成学习和深度学习推动多组学多模态整合在准确性、可解释性和泛化性上的进展，然全文不可得，具体性能与验证队列无法提取 [84]。方法学系统综述则把流程拆为生物标志物选择、特征工程、模型开发、偏倚校正和性能评估，指出数据异质性、泛化性有限、可解释性不足与临床转化障碍 [85]。

争议与空白集中在评测标准和验证要求上。针对干预评估，有观点文章主张 AI 评估应正确、有用、全面、可解释，并考虑因果、跨学科、标准、纵向数据和已知衰老生物学，建议 LLM 结合知识图谱与检索增强生成并开展基准测试，但未提供具体实验验证或定量结果 [86]。这与基准研究形成张力：LongevityBench 显示组学年龄预测最难 [10]，而 Longevity-LLM 报告其在表观年龄预测上超过 Horvath 多组织时钟 [32]，二者任务设定与对照不同，提示「最难任务」的判断依赖基准设计与评价指标。此外，多项工作报告了公开基准、模型或代码 [10][28]，但 Longevity-LLM 未说明数据规模与公开情况 [32]，Precious3GPT 的摘要亦未给出样本数 [33]，可复现性仍是待解问题。

### 2.5 类器官、扰动与 Cell Painting 衰老建模

在细胞状态成像方向，Cell Painting 自 **2013 年**提出以来，已从一种显微细胞标记 assay 发展为标准化的图像型 profiling 手段，用于捕获细胞状态与对扰动的响应 [37]。其协议、特征提取、质控与批次校正持续改进，并已应用于机制研究、毒性评估和多组学整合 [37]。不过该证据为综述，未提供统一定量基准，其结论依赖公开数据集与计算实验技术的进展 [37]。

在扰动筛选方向，一项研究构建了人成纤维细胞的**可解释转录组年龄预测器**，并据此开展 cDNA 过表达筛选，以寻找能把衰老转录组重编程为年轻状态的因子 [36]。筛选鉴定出 RNA 加工与剪接因子 **SRSF1**，其诱导可产生强烈的年轻化转录特征且不丧失细胞身份，体外实验显示可恢复年轻表型 [36]。该工作限于体外成纤维细胞模型，样本规模与体内验证未提及 [36]。两项证据分属成像表型与转录组筛选两种模态，前者提供扰动响应的成像 profiling 框架但无定量基准，后者给出具体重编程因子但缺乏体内与规模信息，尚不能相互印证。

### 2.6 跨物种与跨组织衰老标志（脂质组等）

跨物种、多组织脂质组学比较显示，**脂酰链延长**是小鼠、线虫、果蝇和人类衰老的保守标志，人类心脏病进展中也出现类似延长 [87]。衰老并非单一脂质种类的变化，而是表现为向长链脂质转变并伴随短链脂质耗竭的**比值性重塑** [87]。

在干预层面，同一研究内的对照显示**饮食限制可缩短小鼠心脏脂质**，提示脂质链长变化对寿命调控条件敏感 [87]。研究进一步鉴定脂质重塑因子 **Plb1** 参与调控该过程 [87]。

## 3 数据与资源

在资源建设层面，现有工作沿两条路径展开：一是面向标志物评估的标准化框架，二是面向多模态与跨物种的专门数据库。**Biolearn** 作为开源库，针对跨人群验证缺乏标准化方法、标志物设计分散及数据集结构不一致等问题，提供整理、协调与系统评估衰老标志物的统一框架，并基于多公开数据集比较不同标志物的性能、稳健性与泛化性，其开源地址为 https://Bio-Learn.github.io [29]。与之互补，**Immunosenescence Inventory** 聚焦免疫衰老，整合单细胞转录组、bulk转录组、表观组及 TCR/BCR 等多物种数据，提供知识 curation、多模态数据集与工具，支持免疫细胞识别和免疫时钟计算，并以 ImmPort、InnateDB、Aging Atlas 等既有数据库为参照 [30]。

跨物种资源方面，**LACA** 整合 **134 个物种**的单细胞转录组数据及最大寿命信息，包含超 **1.48 亿细胞**和 **190 个注释细胞类型**，提供长寿基因比较、基因-寿命相关性和细胞-寿命相关性等分析工具 [31]。三项工作在定位上存在差异：Biolearn 侧重评估流程的统一与可复现，Immunosenescence Inventory 侧重免疫系统的多组学整合与免疫时钟计算，LACA 侧重跨物种单细胞层面的寿命关联分析；其中 Immunosenescence Inventory 明确指出未提供统一预测性能基准、单细胞免疫衰老覆盖仍有限，Biolearn 亦指出其依赖已有公开数据、临床验证仍待推进 [29][30]。

## 4 应用与结果

在血液 DNA 甲基化时钟的死亡预测方向上，证据从单一时钟扩展到多队列荟萃与系统综述。四个老年人纵向队列的荟萃分析显示，**Δage 每高 5 年全因死亡风险增加 21%，校正健康、生活方式与 APOE 后仍增加 16%**，且 Δage 遗传度为 0.43 [11]。随后扩展到 **13 个队列、13,089 人、2,734 例死亡**，比较 Horvath 353 CpG 与 Hannum 71 CpG 时钟，表观年龄与实足年龄相关系数为 0.65–0.89，年龄加速与全因死亡风险增加相关，且血液细胞组成相关指标可提升预测 [12]。更广的系统综述纳入 299 篇文献、1050 个 EAA-因素关联与 53 种时钟，对选定配对做随机效应荟萃分析，报告若干 EAA 与生理、认知、社会和环境因素存在显著汇总关联，并建立 TEAPEE 数据库 [13]；该综述同时指出研究异质性大、部分关联证据有限、因果方向不明确 [13]。

在人群差异与暴露因素上，353 CpG 时钟的多组织分析发现表观年龄加速存在种族和性别差异，并与冠心病及相关风险因素相关 [14]；HIV 感染者在血液和脑组织中均显示显著增加的表观年龄加速 [15]。与上述横断面关联形成对照的是纵向功能结局：在 Lothian Birth Cohort 1936 中，表观年龄加速与 70 岁时的步行速度、握力、肺功能和认知能力横断面相关，但**不预测 70 至 76 岁间的功能下降** [16]。这提示时钟与 contemporaneous 功能状态相关，而对功能变化的预测力有限，与死亡预测证据之间存在结局类型上的差异。

干预与器官层面的应用进一步拓展了时钟的用途。40 个月二甲双胍干预雄性食蟹猴的研究构建了多组织转录组、DNA 甲基化、血浆蛋白与代谢组的猴衰老时钟，发现二甲双胍显著延缓衰老指标，**脑衰老约回退 6 年**，保护脑结构并增强认知，部分由 Nrf2 激活介导 [88]。异时心脏移植的多组学分析则显示，移植心脏的生物年龄快速同化受体年龄而非保留供体年龄，且该效应仅限移植物、不影响受体全身生物年龄 [38]。此外，一项仅有标题与摘要框架的干细胞衰老时钟研究提出生物学年龄偏差与急性髓系白血病临床结局相关，但未提供具体定量结果与验证细节 [89]。

## 5 评测、可复现性与争议

（本节暂无入库证据）

## 6 空白与趋势

现有证据已把“空白”暴露得比较具体，以下趋势与缺口均以清单内研究为依据，按可操作程度排列。

1. **跨模态、跨平台的统一评测仍是空白，现有基准各自为政。** LongevityBench 覆盖 5 个生物数据域、17 项任务，结论是组学年龄预测最难且无单一模型全能 [10]；ComputAgeBench 只基于血液 DNA 甲基化、19 种疾病、13 个已发表模型 [28]；单细胞基准覆盖 5 个生物学问题、超 250 万细胞，却只评转录组 [27]。**三者任务集、模态与对照互不重叠，同一时钟在不同基准下的相对排名无法拼接。** Biolearn 提供了整理与评估框架，但明确依赖已有公开数据、临床验证待推进 [29]。**目前没有人做“同一批时钟 × 同一批样本 × 多模态”的交叉基准。**

2. **缺失模态与不确定性量化几乎无人系统处理。** 概率框架从预测年龄分布导出 BAG 与 BAU，在超 45 万 UKB 参与者中显示 BAU 与 BAG 弱相关 [39]；约束优化回归框架针对 ML/AI 连续结局的系统预测偏差，指出其可产生方向相反的虚假关联 [24]。但清单内没有任何研究在真实多模态队列中检验“部分模态缺失时时钟如何降级、降级后关联是否仍成立”。**多模态整合的收益被反复报告 [58][25]，而模态不可得时的性能衰减曲线尚属空白。**

3. **纵向/增量学习缺少可比较的实证。** 纵向多组学被提出用于刻画个体化衰老轨迹，但摘要未提供可提取的方法细节与定量结果 [69]；KORA 的 9105 样本、最多三个时间点蛋白组提供了纵向数据形态 [49]，却未报告增量学习的建模方案。**现有大规模时钟绝大多数是横断面训练，个体内轨迹与“时钟变化率”的可估计性尚未被系统验证。**

4. **器官定义与年龄偏倚校正缺乏共识，直接阻碍跨研究比较。** ProtBAG 工作专门讨论年龄偏倚校正、器官蛋白特异性、样本量与训练病理等方法学问题 [58]；MetBAG 的 5 个器官时钟在独立测试集中与年龄相关仅 0.25<r<0.42 [59]，而蛋白组整体时钟报告 r=0.94 [4]。**这些差异有多少来自组学信息量、多少来自器官划分与偏倚校正，目前无法拆解。** 一个可做的方向是：在同一队列内固定样本、只变器官定义与校正策略，做消融式比较。

5. **类器官与扰动体系的衰老建模仍停留在单点验证。** 可解释转录组年龄预测器加 cDNA 过表达筛选鉴定出 SRSF1，但限于体外成纤维细胞、样本规模与体内验证未提及 [36]；Cell Painting 已发展为标准化图像 profiling 手段，然该证据为综述、未提供统一定量基准 [37]。**“成像表型 + 转录组时钟 + 扰动”三者在同一体系内的联合建模尚无人做**，而这是把时钟从观测工具变成干预筛选器的关键环节。ClockBase Agent 已展示时钟即筛选器的用法 [67]，AURORA 以线虫实验验证候选 [68]，但两者都未在类器官或 cell painting 体系中闭环。

6. **基础模型的公开性与可复现性是明显缺口。** Longevity-LLM 报告强化微调后表观年龄 MAE 4.34 年、超过 Horvath 多组织时钟，但未说明数据规模与公开情况 [32]；Precious3GPT 摘要未给出样本数 [33]；GenVinci 依赖 3 亿单细胞与空间转录组谱、4623 张 H&E 切片构建语料 [81]。**在 LongevityBench 已指出“组学年龄预测最难”的背景下 [10]，专用小模型超过通用大模型的判断目前只来自各研究内部对照，缺少第三方在公开权重与公开划分上的复现。**

7. **跨族群与跨扫描/检测平台的泛化证据高度不对称。** 表观方向有迁移学习研究指出常用时钟在墨西哥儿童青少年队列准确性下降，但验证仅 523 份血样 [7]；蛋白组方向外部验证样本量多在数千人级（CKB 3,977、FinnGen 1,990）[4]；影像方向 CTBA 队列白人占 92%、外部验证有限 [60]，MRI 器官时钟自述腹部特征共线性导致泛化较差、脑模型存在域偏移 [25]。**非欧洲族群的时钟开发多停留在单队列（如 mCAS 2,019 名中国人 [63]），缺少与 UKB 级队列的可比验证。**

8. **“生物年龄”的预测目标本身尚未收敛，这是最根本的空白。** EPOCH 直接学习个体对未来发病与死亡的邻近程度，报告其在系统性疾病终点上优于传统生物学年龄时钟 [40]；而第一代以实龄为目标的时钟在 174 种疾病的无偏比较中关联有限 [2]。**同一术语下并存“回归实龄”“预测死亡”“预测发病邻近度”三类目标，导致文献中的时钟优劣判断大量不可通约。** 清单内尚无研究在同一数据划分下并列比较这三类目标的下游效用。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 单组学衰老时钟（表观/蛋白/转录） | 成熟 | 表观时钟已有 Horvath 2013 [1] 与 PhenoAge [41] 两个被高度引用的锚点，方法框架（甲基化系数 + 年龄回归 + 死亡率/疾病关联验证）已收敛；蛋白组时钟 [4] 与因果富集表观年龄 [17] 属于在同一框架上的模态扩展与解释性增量，而非范式变化。雷达样本中该节 n=30、median citations 7、CNS share 0.17，也符合「经典工作老、新工作增量」的形态。 |
| 2.2 多模态整合与跨队列泛化 | 朝阳 | 近两年集中出现多器官/多组学时钟：MRI 多器官时钟 [25]、血浆蛋白组连接脑-免疫-健康寿命 [6]、表型组性别特异动态 [64]；但各工作模态组合、对齐方式、缺失模态处理与跨队列校正均不统一，尚无公认基准，方法明显未收敛。雷达样本中该节 recent_share **0.92**、CNS share **0.47**，是典型的近两年爆发 + 高影响力集中。 |
| 2.3 单细胞与空间衰老图谱 | 朝阳 | 空间转录组揭示免疫球蛋白相关衰老 [73]、单细胞免疫衰老时钟揭示个体异质性 [8]、乳腺单细胞衰老图谱 [76] 表明「细胞类型特异衰老时钟」正在成形，但组织覆盖、衰老细胞注释标准、时钟可迁移性都未定。雷达样本中该节 CNS share **0.65**、median citations 21，影响力高但方法仍在铺图阶段。 |
| 2.4 衰老生物学基准与基础模型 | 萌芽 | 已有 ComputAgeBench 表观时钟基准 [28] 与 AI 干预评估的验证要求 [86]，但前者只覆盖表观时钟、后者是规范性讨论；生成式 AI 在衰老研究的综述 [82] 与数字孪生 [83] 仍属展望。雷达样本中该节 median citations **0**、CNS share 0.09，说明尚无被广泛引用的基准或基础模型落地，属少量探索性工作。 |
| 2.5 类器官、扰动与 Cell Painting 衰老建模 | 证据不足 | 仅 Cell Painting 十年综述 [37] 与转录组重编程筛选识别 SRSF1 [36] 两篇，前者是成像方法综述、后者是扰动筛选，均未直接建立「类器官衰老时钟」；雷达样本该节 n=2，不足以判定阶段。 |
| 2.6 跨物种与跨组织衰老标志（脂质组等） | 证据不足 | 仅脂质长度标记衰老并约束寿命一篇 [87]，无第二篇独立证据支撑阶段判断。 |
| 3 数据与资源 | 萌芽 | 统一衰老生物标志物 curation/evaluation 框架 [29]、免疫衰老多组学数据库 [30]、跨物种单细胞长寿资源 LACA [31] 显示资源层刚起步，三者覆盖维度不同且互不衔接，尚无被社区默认采用的数据标准。 |
| 4 应用与结果 | 成熟 | 甲基化年龄预测全因死亡 [11]、表观时钟 meta 分析预测死亡时间 [12]、种族/性别/冠心病关联 [14] 构成已反复验证的应用结论层；雷达样本该节 median citations **524**、recent_share 0.22，说明是高引用老结论为主、新应用增量。 |
| 5 评测、可复现性与争议 | 证据不足 | 雷达样本该节 n=0，无证据可引用，不能据此判断领域不存在评测争议，只能说明本样本未覆盖。 |

**整体判断**：这个方向整体处于「单组学时钟已成熟、多模态整合与单细胞/空间图谱正朝阳」的叠加态。**成熟层**（表观/蛋白时钟、死亡与疾病关联应用）方法收敛、增量为主，新进入者难以靠再训一个时钟立足；**朝阳层**（多模态对齐、跨队列泛化、单细胞/空间衰老时钟）近两年爆发且 CNS 集中（雷达样本 2.2 节 recent_share **0.92**、CNS share **0.47**；2.3 节 CNS share **0.65**），但方法未收敛、缺公认基准，窗口期估计还有 **2–3 年**——一旦 ComputAgeBench 类基准扩展到多模态、或某套缺失模态/跨队列校正方案被社区默认采用，窗口即关闭。最大不确定性有三：一是**基准与评测缺位**（2.4 节 median citations **0**，评测节雷达样本 n=0），导致「谁的时钟更好」无法裁决，方法优劣可能由数据规模而非方法决定；二是**模态对齐与缺失模态**没有统一表述，跨队列泛化结论可能不可复现；三是**类器官/扰动体系**（2.5 节仅 2 篇）能否成为衰老建模的验证闭环尚不确定，若不能，多模态时钟仍停留在观察性关联。

**接下来怎么做**：

1. **做「缺失模态 + 跨队列校正」的多模态时钟方法学，而不是再训一个时钟**。切入点：用公开多组学队列（表观 + 蛋白 + 转录 + 影像子集）构造人为缺失模态与跨队列迁移设定，方法上做模态对齐 + 缺失鲁棒训练 + 队列校正，产出可复现 benchmark 与开源系数。为什么现在做：2.2 节近两年爆发但方法未收敛 [6] [25]，且已有基准只覆盖表观时钟 [28]，多模态评测是明显空位。

2. **把单细胞/空间衰老时钟做成「细胞类型特异 + 可迁移」的模型，而非再画一张图谱**。切入点：用公开单细胞/空间衰老图谱做训练与留出组织验证，方法上做细胞类型条件化时钟与跨组织迁移评估，产出细胞类型级衰老速率估计与不确定性度量。为什么现在做：单细胞免疫衰老时钟已证明个体异质性可建模 [8]，但图谱工作仍以描述为主 [73] [76]，方法学切口清晰。

3. **优先把类器官 + 多组学合作项目做成「扰动体系里的衰老时钟」**。切入点：在类器官扰动/重编程体系中采集多组学（转录组 + 甲基化或成像），用 Cell Painting 式成像特征与分子组学联合建模，产出「扰动 → 衰老速率变化」的预测器。为什么现在做：该细分雷达样本仅 2 篇、阶段证据不足，属低竞争高不确定区；已有扰动筛选识别衰老调控因子的先例 [36] 与 Cell Painting 成像方法基础 [37]，正好接上他的合作项目，且能反过来为多模态时钟提供干预验证闭环。

4. **用公共数据做一个「衰老生物标志物统一评测」的 demo，抢占基准话语权**。切入点：整合现有公开系数与数据资源，按统一 curation/evaluation 框架复现并横评表观、蛋白、转录、影像时钟，产出开源评测代码与排行榜。为什么现在做：统一评测框架刚出现 [29]，资源层仍碎片化 [30] [31]，此时做基准成本最低、被引用概率最高；这也是把博后的算法能力转化为领域基础设施的最短路径。

5. **谨慎投入纯基础模型/数字孪生叙事，除非能绑定评测**。切入点：若要碰 2.4 节，应以「基准 + 可复现验证协议」为载体（如把 AI 干预评估的验证要求 [86] 落成可执行测试集），而不是再写一篇生成式 AI 综述 [82] 或数字孪生展望 [83]。为什么：该节雷达样本 median citations **0**、CNS share 0.09，说明尚无落地锚点，纯叙事型工作短期难有方法学回报。

## 参考文献

1. DNA methylation age of human tissues and cell types. Genome Biology 2013. https://doi.org/10.1186/gb-2013-14-10-r115
2. An unbiased comparison of 14 epigenetic clocks in relation to 174 incident disease outcomes.. Nature communications 2025. https://doi.org/10.1038/s41467-025-66106-y
3. Cross-tissue comparison of epigenetic aging clocks in humans.. Aging cell 2025. https://doi.org/10.1111/acel.14451
4. Proteomic aging clock predicts mortality and risk of common age-related diseases in diverse populations. Nature Medicine 2023. https://doi.org/10.1038/s41591-024-03164-7
5. Transcriptomic age prediction using mixture-of-experts models reveals tissue-specific aging signatures in large-scale human RNA-sequencing data. medRxiv 2025. https://doi.org/10.1101/2025.06.28.25330474
6. Plasma proteomics links brain and immune system aging with healthspan and longevity.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03798-1
7. BRIDGING THE GAP: ENHANCING THE GENERALIZABILITY OF EPIGENETIC CLOCKS THROUGH TRANSFER LEARNING.. The annals of applied statistics 2026. https://doi.org/10.1214/26-aoas2136
8. Single-cell immune aging clocks reveal inter-individual heterogeneity during infection and vaccination.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00819-z
9. Unveiling the cell-type-specific landscape of cellular senescence through single-cell transcriptomics using SenePy.. Nature communications 2025. https://doi.org/10.1038/s41467-025-57047-7
10. An open benchmark and language models for AI in aging biology.. Cell 2026. https://doi.org/10.1016/j.cell.2026.08.026
11. DNA methylation age of blood predicts all-cause mortality in later life. Genome Biology 2015. https://doi.org/10.1186/s13059-015-0584-6
12. DNA methylation-based measures of biological age: meta-analysis predicting time to death. Aging 2016. https://doi.org/10.18632/aging.101020
13. Breaking new ground on human health and well-being with epigenetic clocks: A systematic review and meta-analysis of epigenetic age acceleration associations.. Ageing research reviews 2024. https://doi.org/10.1016/j.arr.2024.102552
14. An epigenetic clock analysis of race/ethnicity, sex, and coronary heart disease. Genome Biology 2016. https://doi.org/10.1186/s13059-016-1030-0
15. HIV-1 Infection Accelerates Age According to the Epigenetic Clock. Journal of Infectious Diseases 2015. https://doi.org/10.1093/infdis/jiv277
16. The epigenetic clock is correlated with physical and cognitive fitness in the Lothian Birth Cohort 1936. International Journal of Epidemiology 2015. https://doi.org/10.1093/ije/dyu277
17. Causality-Enriched Epigenetic Age Uncouples Damage and Adaptation. bioRxiv 2023. https://doi.org/10.1038/s43587-023-00557-0
18. Decoding disease-specific ageing mechanisms through pathway-level epigenetic clock: insights from multi-cohort validation.. EBioMedicine 2025. https://doi.org/10.1016/j.ebiom.2025.105829
19. A blood-based epigenetic clock for intrinsic capacity predicts mortality and is associated with clinical, immunological and lifestyle factors.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00883-5
20. Characterising developmental dynamics of adult epigenetic clock sites.. EBioMedicine 2024. https://doi.org/10.1016/j.ebiom.2024.105425
21. Epigenetic clocks and programmatic aging.. Ageing research reviews 2024. https://doi.org/10.1016/j.arr.2024.102546
22. Responsiveness of epigenetic aging biomarkers to longevity interventions in humans.. Nature medicine 2026. https://doi.org/10.1038/s41591-026-04562-9
23. SARDINE unlocks EWAS summary statistics for large-scale epigenetic biomarker analysis.  . https://doi.org/10.64898/2026.11.05.763758
24. Trustworthy ML/AI for Aging Clocks: Preventing Systematic Prediction Bias in Biological Age Estimation. bioRxiv 2026. https://doi.org/10.64898/2026.05.27.728155
25. MRI-based multi-organ clocks for healthy aging and disease assessment.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03999-8
26. Multimodal organ aging clocks from routine chest computed tomography.  . https://doi.org/10.64898/2026.12.10.26369992
27. Benchmarking single-cell foundation models for aging biology.  . https://doi.org/10.64898/2026.09.21.753191
28. ComputAgeBench: Epigenetic Aging Clocks Benchmark. bioRxiv 2025. https://doi.org/10.1145/3711896.3737382
29. A unified framework for systematic curation and evaluation of aging biomarkers.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00987-y
30. Immunosenescence Inventory-a multi-omics database for immune aging research.. Nucleic acids research 2025. https://doi.org/10.1093/nar/gkae1102
31. LACA: a cross-species single-cell resource for exploring longevity and aging-associated cellular and molecular programs.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1129
32. The End of Aging Clocks: Training Foundation Models to Reason in Aging and Longevity. bioRxiv 2026. https://doi.org/10.64898/2026.03.28.714980
33. Precious3GPT: multimodal multi-species multi-omics multi-tissue transformer for aging research and drug discovery.. Aging . https://doi.org/10.18632/aging.206447
34. scAgeClock: a single-cell transcriptome-based human aging clock model using gated multi-head attention neural networks.. npj aging 2026. https://doi.org/10.1038/s41514-026-00379-5
35. A transcriptome-based human universal senescence index (hUSI) robustly predicts cellular senescence under various conditions.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00886-2
36. Transcriptomic reprogramming screen identifies SRSF1 as a regulator of aging.. Nature aging . https://doi.org/10.1038/s43587-026-01234-8
37. Cell Painting: a decade of discovery and innovation in cellular imaging.. Nature methods 2024. https://doi.org/10.1038/s41592-024-02528-8
38. Transplanted hearts assimilate the recipient’s biological age. bioRxiv 2026. https://doi.org/10.64898/2026.09.15.751836
39. Uncertainty redefines biological age.  . https://doi.org/10.64898/2026.09.26.26364091
40. Event-Proximity Organ Clocks in Humans Link Multi-organ Biology to Disease and Mortality.  . https://doi.org/10.64898/2026.11.25.26369010
41. An epigenetic biomarker of aging for lifespan and healthspan. bioRxiv 2018. https://doi.org/10.18632/aging.101414
42. LinAge2: providing actionable insights and benchmarking with epigenetic clocks.. npj aging 2025. https://doi.org/10.1038/s41514-025-00221-4
43. Enhancing the performance and interpretability of epigenetic clocks.. Nucleic acids research 2026. https://doi.org/10.1093/nar/gkag661
44. Proteomic aging clock (PAC) predicts age‐related outcomes in middle‐aged and older adults. Aging Cell 2024. https://doi.org/10.1111/acel.14195
45. A proteomic signature of healthspan.. Proceedings of the National Academy of Sciences of the United States of America 2025. https://doi.org/10.1073/pnas.2414086122
46. Construction and Validation of Plasma Protein-Based Musculoskeletal Biological Age and Genetic and Environmental Risk Profiles.. Aging cell 2026. https://doi.org/10.1111/acel.70636
47. An Extracellular Matrix Aging Clock Based on Circulating Matrisome Proteins Predicts Biological Aging and Disease.. Aging cell 2026. https://doi.org/10.1111/acel.70474
48. Disease aging clocks in the plasma proteome stratify risk and track preclinical progression.  . https://doi.org/10.21203/rs.3.rs-10675323/v1
49. Intraindividual longitudinal changes of the proteome reveal dynamic markers of biological aging.  . https://doi.org/10.64898/2026.10.01.755909
50. Pasta, a Versatile Transcriptomic Clock, Maps the Chemical and Genetic Determinants of Aging and Rejuvenation. bioRxiv 2025. https://doi.org/10.1002/advs.76740
51. Guided multi-agent AI invents highly accurate, uncertainty-aware transcriptomic aging clocks. bioRxiv 2025. https://doi.org/10.1101/2025.09.08.674588
52. DeepQA: A Unified Transcriptome-Based Aging Clock Using Deep Neural Networks.. Aging cell 2025. https://doi.org/10.1111/acel.14471
53. LivAge: An Online Aging Clock for Murine Transcriptomic Age Estimation.. Aging cell 2026. https://doi.org/10.1111/acel.70677
54. Epigenetic aging and transposon dysregulation reflect size-related lifespan compression in dogs.. Science (New York, N.Y.) . https://doi.org/10.1126/science.aeb2986
55. StackAge: an ensemble-based clock for precise quantification of biological age using multi-omics data.. Briefings in bioinformatics 2026. https://doi.org/10.1093/bib/bbag271
56. A Novel Metabolomic Aging Clock Predicting Health Outcomes and Its Genetic and Modifiable Factors. Advancement of science 2024. https://doi.org/10.1002/advs.202406670
57. Biological Versus Technical Reliability of Epigenetic Clocks and Implications for Disease Prognosis and Intervention Response.. Aging cell 2026. https://doi.org/10.1111/acel.70635
58. Refining the generation, interpretation and application of multi-organ, multi-omics biological aging clocks.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00928-9
59. Multi-organ metabolome biological age implicates cardiometabolic conditions and mortality risk.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59964-z
60. Biological age model using explainable automated CT-based cardiometabolic biomarkers for phenotypic prediction of longevity.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56741-w
61. OMICmAge quantifies biological age by integrating multi-omics with electronic medical records.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01073-7
62. Gompertz Law-Based Biological Age (GOLD BioAge): A Simple and Practical Measurement of Biological Ageing to Capture Morbidity and Mortality Risks.. Advanced science (Weinheim, Baden-Wurttemberg, Germany) 2025. https://doi.org/10.1002/advs.202501765
63. Multimodal clocks of human aging.. Cell 2026. https://doi.org/10.1016/j.cell.2026.04.025
64. Phenome-wide associations of human aging uncover sex-specific dynamics.. Nature aging 2024. https://doi.org/10.1038/s43587-024-00734-9
65. Distinct organ-specific aging patterns and cross-organ dynamics in healthy aging and chronic disease.. GeroScience . https://doi.org/10.1007/s11357-026-02693-y
66. Integration of proteomic aging clocks in a phase 2a clinical trial supports simultaneous geroprotective assessment.. Nature Biotechnology 2026. https://doi.org/10.1038/s41587-026-03286-y
67. Autonomous AI Agents Discover Aging Interventions from Millions of Molecular Profiles. bioRxiv 2025. https://doi.org/10.1101/2023.02.28.530532
68. Multi-modality profiling identifies Neisseria flavescens as a central geroprotective oral commensal in humans.. Nature aging . https://doi.org/10.1038/s43587-026-01220-0
69. Longitudinal multiomics reveals personalized aging trajectories.. Nature aging . https://doi.org/10.1038/s43587-026-01248-2
70. Universal Single-Cell Transcriptomic Aging Clock powered by LLMs reveals targets to slow cellular aging. Innovation in aging 2025. https://doi.org/10.1093/geroni/igaf122.4305
71. Aging clocks delineate neuron types vulnerable or resilient to neurodegeneration and identify neuroprotective interventions.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01067-5
72. Advancing biological understanding of cellular senescence with computational multiomics.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02314-y
73. Spatial transcriptomic landscape unveils immunoglobin-associated senescence as a hallmark of aging.. Cell 2024. https://doi.org/10.1016/j.cell.2024.10.019
74. Mapping epidermal and dermal cellular senescence in human skin aging.. Aging cell 2024. https://doi.org/10.1111/acel.14358
75. Mesoscale molecular architecture of the striatum across cell types and adult aging.. Cell . https://doi.org/10.1016/j.cell.2026.10.029
76. Comprehensive single-cell aging atlas of healthy mammary tissues reveals shared epigenomic and transcriptomic signatures of aging and cancer.. Nature aging 2024. https://doi.org/10.1038/s43587-024-00751-8
77. Multiomics and cellular senescence profiling of aging human skeletal muscle uncovers Maraviroc as a senotherapeutic approach for sarcopenia.. Nature communications 2025. https://doi.org/10.1038/s41467-025-61403-y
78. A spatiotemporal atlas of maturation and aging of the male monkey hypothalamic-pituitary-testicular axis.. Cell stem cell . https://doi.org/10.1016/j.stem.2026.10.014
79. Uncovering the transcriptional hallmarks of endothelial cell aging via integrated single-cell analysis.. Nature aging . https://doi.org/10.1038/s43587-026-01247-3
80. Single-cell, multi-region profiling of the macaque brain across the lifespan.. Cell . https://doi.org/10.1016/j.cell.2026.09.014
81. GenVinci reconstructs 3D molecular tissue scenes from histology to map senescence across aging and disease.  . https://doi.org/10.64898/2026.11.17.767412
82. Deep learning and generative artificial intelligence in aging research and healthy longevity medicine.. Aging 2025. https://doi.org/10.18632/aging.206190
83. From ageing clocks to human digital twins in personalising healthcare through biological age analysis.. NPJ digital medicine 2025. https://doi.org/10.1038/s41746-025-01911-9
84. The Evolving Landscape of Clinical Aging Clocks: From Epigenetic to Multi-Omics Integration.. Aging cell 2026. https://doi.org/10.1111/acel.70579
85. Artificial intelligence approaches in biological age prediction: current status and challenges.. British journal of biomedical science 2026. https://doi.org/10.3389/bjbs.2026.16141
86. Validation Requirements for AI-based Intervention-Evaluation in Aging and Longevity Research and Practice. Ageing Research Reviews 2024. https://doi.org/10.1016/j.arr.2024.102617
87. Longer lipids mark aging and constrain lifespan.. Nature aging . https://doi.org/10.1038/s43587-026-01223-x
88. Metformin decelerates aging clock in male monkeys.. Cell 2024. https://doi.org/10.1016/j.cell.2024.08.021
89. A stem cell aging clock links biological age deviation to clinical outcome in acute myeloid leukemia. bioRxiv 2026. https://doi.org/10.64898/2026.02.12.703707
90. Organ-specific proteomic aging clocks predict disease and longevity across diverse populations.. Nature aging 2025. https://doi.org/10.1038/s43587-025-01016-8
91. Brain aging and rejuvenation at single-cell resolution.. Neuron 2025. https://doi.org/10.1016/j.neuron.2024.12.007
92. [dataset] transhumanist-already-exists/pansci-mouse-aging-snrna.  . https://huggingface.co/datasets/transhumanist-already-exists/pansci-mouse-aging-snrna
