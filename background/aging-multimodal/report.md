# 多模态衰老时钟与生物年龄 · 方向背景报告

证据 95 篇 · 覆盖度 0.66 · 第 16 轮 · 更新 2026-12-20

## 本次变更

- 新增 [26] Circadian immune rhythms shape daily oscillations in human biological age
- 新增 [79] Spatial single-cell transcriptome-translatome co-profiling in the ageing brain.
- 新增 [41] First-in-class positron emission tomography tracer for in vivo imaging of senescence.

## 摘要（TL;DR）

- Horvath 整合 82 个 Illumina 27K/450K 数据集、7844 个非癌样本，从 21,369 个共有 CpG 中选出 353 个时钟 CpG，构建跨 51 种组织/细胞类型的预测器，测试误差约 3.6 年 [1]。
- 对时钟位点发育动态的纵向分析显示，超过三分之一的位点在出生时即存在个体差异，且高于非时钟位点 [2]。
- 在 Generation Scotland 的 18,859 人中比较 14 种时钟与 174 种新发疾病，完全校正模型下 13 种时钟与 57 种疾病共 176 个 Bonferroni 显著关联，GrimAge v2 和 DunedinPACE 各 72 个，第一代时钟关联有限 [3]。
- LinAge2 的 20 年全因死亡预测 AUC=0.8684，高于 PhenoAge Clinical 的 0.8479 和 ChronAge 的 0.8288 [4]。
- 基于表观全基因组孟德尔随机化识别的因果 CpG 并不富集于现有表观时钟或年龄相关差异甲基化位点，据此构建的 DamAge 追踪损伤性变化并与死亡等不良结局相关，AdaptAge 追踪适应性变化并与有益适应相关 [5]。
- TranslAGE 平台评估 18 种 DNAm 标志物发现，多数时钟技术重现性良好，但生物学可靠性仅为低至中等，调整免疫组成后进一步下降，且技术重现性不能预测生物学可靠性 [6]。
- 跨组织比较显示，口腔与血液组织的表观年龄平均差近 30 年，多数血液时钟与口腔组织相关性低，Skin and Blood clock 一致性最高 [7]。
- UK Biobank 中基于 2,897 个血浆蛋白、45,441 人训练的模型经 Boruta 筛选出 204 个蛋白，与实际年龄 Pearson r=0.94，年龄差与 27 个衰老表型、全因死亡和 26 种年龄相关疾病关联 [8]。
- 基于 ARCHS4 的混合专家模型在 56,877 例人类 RNA-seq（2–114 岁）上达 MAE=7.58 年，肺和脑预测最佳、肝较差，极端年龄误差显著增大，百岁老人达 ±40 年 [9]。
- 5 个器官 MetBAG 基于 274,247 人的 107 种非衍生代谢物，独立测试集 Pearson r 为 0.25<r<0.42，关联 525 个疾病终点 [10]。
- 有研究指出常用 ML/AI 连续结局回归存在系统预测偏差，可扭曲甚至逆转下游关联，例如产生“预测脑龄越大认知越好”或“表观年龄越大肾功能越好”的虚假关联 [11]。
- 多数时钟仍以单一大型生物库为主要训练来源，独立外部队列验证普遍不足，如 mCAS 仅 2,019 名中国人，外部验证与跨族群适用性未说明 [12]。

## 1 背景与定义

单组学时钟的扩张并未自动带来生物学年龄定义的收敛，反而暴露出一个更基本的问题：**“生物年龄”究竟指预测实足年龄的偏差、预测死亡与疾病风险的复合量，还是可被干预逆转的分子状态**。这三者在现有文献中常被混用，却对应不同的训练目标与验证标准。以实足年龄为目标的时钟在早衰症与重编程中偏离或重置 [1]，以临床表型为目标的 PhenoAge 在死亡与健康寿命预测上更优 [13]，而 DamAge/AdaptAge 把损伤性与适应性甲基化变化拆开，说明同一“年龄加速”方向可对应相反结局 [5]。PathwayAge 改用通路级建模以换取机制可解释性 [14]，代价是放弃位点级分辨率。**方向边界因此不应按模态划分，而应按“预测目标—验证结局—可干预性”三层来界定**：能预测死亡不等于能反映可逆衰老，能反映可逆衰老也不等于能跨队列泛化。

演化脉络上，时钟从跨组织通用走向器官特异与细胞类型特异，再走向多模态与基础模型，但每一步都伴随新的可比性问题。器官特异蛋白时钟在 UKB 与 CKB、NHS 上报告跨队列相关 0.98 与 0.93 [15]，而代谢组器官时钟在独立测试集仅 0.25<r<0.42 [10]，影像器官时钟留出测试 r 为 0.23–0.77 [16]；这些数字来自不同人群、模态与训练目标，**不能据此排出模态优劣**，只能说明“器官特异”这一标签下隐藏着差异极大的预测难度。单细胞层面同样如此：细胞类型特异时钟在免疫细胞上内外验证更优 [17]，跨组织通用时钟依托超 7000 万细胞训练但组织覆盖偏血液 [18]，而线虫神经元时钟显示同一体内不同神经元类型预测年龄可差近 2 倍 [19]——**“细胞类型特异”与“跨类型可比”在概念上尚未调和**。

核心问题之一是衰老信号的组织与细胞来源归属。异时心脏移植显示移植物生物年龄快速同化受体而非保留供体 [20]，提示系统环境可驱动组织生物年龄，这直接挑战了“组织时钟读数反映该组织内在衰老”的默认假设。空间转录组把免疫球蛋白表达细胞聚集与 IgG 积累定位为跨组织保守特征 [21]，单细胞图谱则显示乳腺、骨骼肌、皮肤、内皮等组织的衰老伴随细胞组成与谱系保真性改变 [22][23][24][25]。细胞组成变化会同时改变 bulk 时钟读数与细胞类型特异时钟的输入分布，**这使得“年龄加速”在多大程度上是细胞比例偏移、多大程度上是细胞内分子状态改变，目前多数时钟无法区分**；表观时钟昼夜振荡在校正细胞组成后消失 [26] 是这一混淆的直接例证。

细胞衰老识别则暴露出标志物层面的分歧。SenePy 报告 1540 个细胞类型组合中仅 58 个标志物重叠显著，主张标志物高度细胞类型特异 [27]；hUSI 则从 73 项研究学习通用衰老特征并在多种条件下优于 31 种评分方法 [28]。两者都声称跨条件适用，但前者强调特异性、后者强调通用性，**这一分歧不是技术细节，而是决定单细胞衰老时钟应以“通用评分”还是“细胞类型条件化评分”为架构的前提问题**。综述指出缺乏特异性标志物、衰老细胞稀少且异质动态是共同瓶颈 [29]，说明该分歧短期内难以由数据裁决。

多模态整合的现状是“同队列叠加多、真正模态对齐少”。现有工作多在 UK Biobank 等单一大型生物库内分别构建蛋白、代谢、影像时钟再关联比较 [30][31][16]，跨模态的显式对齐、缺失模态处理与增量更新仍少见；StackAge 整合蛋白与代谢物但未纳入表观层 [32]，EMRAge 系列虽跨电子病历、甲基化与多组学 [33]，但各模态时钟仍分别训练。**“多模态”目前更多指多模态输入并列，而非共享潜空间或相互约束的联合建模**。与此同时，偏差与不确定性方法学提示，仅报告年龄差均值可能产生方向相反的虚假关联 [11]，生物年龄不确定性随分子间年龄信号不一致而增加 [34]；这两项工作尚未被主流多模态时钟普遍采纳。

评测与基础模型层面出现了方向性张力。LongevityBench 以 17 项任务、5 个数据域评测 18 个前沿系统，结论是没有单一模型全能、组学年龄预测最难，且 0.6B–9B 的专用 Longevity-LLM 可匹配更大通用模型 [35]；Longevity-LLM v0.1 则主张中等规模 LLM 经微调可替代跨模态专用时钟，表观年龄 MAE 4.34 年 [36]。**“规模与专用性何者更关键”在现有证据下尚无定论**，且后者为初期报告、未说明数据规模与公开情况。单细胞基准进一步显示，冻结预训练表征下 Geneformer 在时序年龄预测最佳，但 2000 个高变基因的平均表现更高 [37]，提示基础模型表征未必优于简单特征。综述所称“表观时钟最准确” [38] 与基准所称“组学年龄预测最难” [35] 的张力，本质是**单模态内精度与跨任务跨模态综合能力两个不同评价维度的冲突**，报告不应将二者并列为同一结论。

类器官、扰动与成像体系为“可干预性”提供了单组学时钟难以给出的证据类型，但尚未与人群时钟接轨。Cell Painting 自 2013 年提出以来持续优化协议、特征提取、质控与批次校正 [39]，却仍缺统一定量基准；成纤维细胞可解释转录组年龄预测器结合 cDNA 过表达筛选鉴定 SRSF1 可诱导年轻化转录特征 [40]，但仅限体外、样本规模与体内验证未提及；体内衰老细胞 PET 示踪剂 [18F]FPyGal 目标为支持个性化衰老治疗，摘要未报告定量性能 [41]。ClockBase Agent 以 40 余种时钟再分析 43,602 个干预-对照比较 [42]，AURORA 以生成式框架筛选候选并在线虫验证 [43]，二者均依赖已有时钟输出、实验验证有限。**扰动体系中的年轻化读数能否映射到人群时钟的年龄差下降，目前缺少同一体系内并行测量两类读数的直接证据**，这是类器官与扰动建模接入衰老时钟主线的关键缺口。

资源与标准化建设已具规模但评估目标各异。Biolearn 提供统一整理、协调与评估框架 [44]，Immunosenescence Inventory 整合免疫衰老多组学并提供免疫时钟工具 [45]，LACA 覆盖 134 个物种、超 1.48 亿细胞与 190 个注释细胞类型 [46]，ComputAgeBench 以 66 个血液甲基化数据集、19 种衰老加速疾病评测 13 个表观时钟 [47]。这些资源分别面向标志物评估、免疫衰老与跨物种长寿比较，**尚未形成跨模态、跨物种的统一预测性能基准**；而跨物种脂质组学显示脂酰链延长是保守标志且呈比值性重塑 [48]，提示跨物种时钟若只对齐单一分子增减，可能错过保守的比值型变化。

综合来看，本方向的边界应由三个未决问题划定：其一，**生物年龄的操作定义**（实龄偏差、风险复合量、可逆状态）尚未统一，导致不同时钟的“加速”不可直接比较；其二，**组织与细胞来源归属**未解，系统环境可同化移植物年龄 [20]，细胞组成变化可混淆 bulk 读数 [26]，使器官与细胞类型特异时钟的解释力受限；其三，**跨队列泛化与不确定性量化**仍是共同薄弱环节，多数时钟以单一大型生物库训练、独立外部验证不足，偏差校正与不确定性报告尚未成为标准步骤 [11][34]。多模态整合在预测系统性疾病与死亡上的增益已有证据支持，但**从“并列多模态输入”走向“共享表征与相互约束的联合建模”，并把扰动体系的年轻化读数与人群时钟校准到同一尺度**，是本方向尚未完成的核心工作。

## 2 方法学


### 2.1 单组学衰老时钟（表观 / 蛋白 / 转录）

单组学衰老时钟的起点是表观遗传时钟。Horvath 整合 82 个 Illumina 27K/450K 数据集、7844 个非癌样本，用弹性网络回归从 21,369 个共有 CpG 中选出 **353 个时钟 CpG**，构建跨 51 种组织/细胞类型的预测器，测试误差约 **3.6 年**；该时钟在早衰症中偏离正常衰老，iPS 重编程则将其重置为 0 [1]。后续综述指出，这类时钟位点邻近 Hox、polycomb 等发育相关基因，且从胚胎发育到老年持续运行，据此提出发育程序驱动衰老的解释框架 [49]。对时钟位点发育动态的纵向分析进一步显示，其轨迹高度异质且非线性，**超过三分之一**的位点在出生时即存在个体差异，且高于非时钟位点，变异与遗传背景和产前暴露相关 [2]。

第一代时钟以实际年龄为训练目标，第二代转向临床表型与死亡结局。DNAm PhenoAge 用包含临床表型的复合指标替代实际年龄，经两步流程筛选 CpG，在全因死亡、癌症、健康寿命、身体功能和阿尔茨海默病预测上优于既往指标 [13]。大规模无偏比较支持这一代际差异：在 Generation Scotland 的 **18,859 人**中比较 14 种时钟与 174 种新发疾病，完全校正模型下 13 种时钟与 57 种疾病共 **176 个** Bonferroni 显著关联，GrimAge v2 和 DunedinPACE 各 72 个，第一代时钟关联有限 [3]。LinAge2 的基准评测同样显示，以生存和功能衰老训练的时钟优于以实际年龄训练的时钟，其 20 年全因死亡预测 **AUC=0.8684**，高于 PhenoAge Clinical 的 0.8479 和 ChronAge 的 0.8288 [4]。

表观时钟的生物学解释与因果性仍存争议。基于表观全基因组孟德尔随机化识别的因果 CpG 并不富集于现有表观时钟或年龄相关差异甲基化位点；据此构建的 DamAge 追踪损伤性变化并与死亡等不良结局相关，AdaptAge 追踪适应性变化并与有益适应相关 [5]。对转录因子结合位点的分析发现，多数时钟 CpG 不与已知 TFBS 重叠，提示时钟精度并非主要由 TF 结合动态驱动；但仅用弱相关非 TFBS CpG 建模的 TFMethyl Clock 仍达 **MdAE=3.77 年**，优于 Horvath1 的 5.95 年、接近 PhenoAge 的 3.79 年 [50]。PathwayAge 则放弃孤立 CpG，改用 GO/KEGG 通路级甲基化建模，在多队列和疾病组织中预测年龄并识别神经退行、免疫失调、代谢病相关通路 [14]。

可靠性问题对上述结论构成约束。TranslAGE 平台评估 18 种 DNAm 标志物发现，多数时钟技术重现性良好，但生物学可靠性仅为低至中等，调整免疫组成后进一步下降，且技术重现性不能预测生物学可靠性 [6]。跨组织比较显示，口腔与血液组织的表观年龄平均差**近 30 年**，多数血液时钟与口腔组织相关性低，Skin and Blood clock 一致性最高 [7]。昼夜节律分析中，31 个表观时钟有 15 个呈 24 小时振荡，但校正细胞组成后节律消失，提示振荡源于白细胞比例变化而非细胞内在甲基化周期 [26]。干预响应方面，整合 51 项人类干预研究、统一计算 16 种时钟与 94 种额外 DNAm 标志物的分析显示，不同干预与时钟的响应差异显著 [51]。SARDINE 框架则表明仅用 EWAS 汇总统计即可在 **15,677 人**中复现个体水平估计，并揭示标志物与衰老、疾病、生活方式关联的异质性 [52]。

蛋白质组时钟以血浆蛋白为输入，规模与验证范围迅速扩展。UK Biobank 中基于 2,897 个血浆蛋白、**45,441 人**训练的模型经 Boruta 筛选出 **204 个蛋白**，与实际年龄 Pearson r=0.94，年龄差与 27 个衰老表型、全因死亡和 26 种年龄相关疾病关联，并在 CKB（3,977 人）和 FinnGen（1,990 人）中独立验证 [8]。PAC 基于 UKB 53,021 名 39–70 岁参与者的 2,923 个 Olink 蛋白、以 LASSO 预测全因死亡，随访超 10 年，年龄偏差与死亡及多种年龄相关疾病显著关联 [53]。器官特异时钟进一步细分：在 UKB 43,616 人及 CKB 3,977 人、NHS 800 人上构建整体与十个器官时钟，跨队列 r 分别为 **0.98 和 0.93**，脑衰老与死亡关联最强，精简蛋白面板可保持性能 [15]。

蛋白时钟的应用已延伸到健康寿命、特定系统与疾病分层。HPS 基于 UKB 53,018 人、2,920 种蛋白构建，在 43,119 名基线健康者中 12,427 人（**28.8%**）发生健康寿命终点事件，低 HPS 与更高死亡风险和慢性阻塞性肺病等年龄相关状况相关 [54]。ECM 时钟仅用 **14 个**血浆蛋白，发现 ECM 蛋白随龄呈 U 型轨迹、最低点约 40–50 岁，可区分健康与疾病 [55]。肌肉骨骼时钟 MSKAge 与 MSKAgeMort 基于 21,070 名 UKB 参与者，MSKAgeMort 与实际年龄相关 r 女性=0.93、男性=0.88，加速指标可预测死亡与肌肉骨骼疾病 [56]。疾病衰老时钟针对 31 种年龄相关疾病，在 44,526 名 UKB 参与者中疾病年龄差可将同龄人 10 年发病率区分达 **20 倍**，每增加 1 年差距使 2 型糖尿病风险升高 24%、慢性肾病 21% [57]。纵向数据方面，KORA 队列 9105 份样本、4100 人的 LC-MS 血浆蛋白组显示年龄加速与生活方式和临床风险因素相关，个体内血脂异常和肾功能受损与年龄加速增加相关 [58]。

转录组时钟面临平台依赖与组织特异性的双重限制。Pasta 采用“age-shift”学习框架，覆盖 bulk 与单细胞 RNA-Seq 及芯片数据，在跨组织和跨物种预测上优于 MultiTIMER 和 tAge，可区分衰老、静息与干细胞状态，p53 相关基因贡献显著 [59]。基于 ARCHS4 的混合专家模型在 **56,877 例**人类 RNA-seq（2–114 岁）上达 **MAE=7.58 年**，肺和脑预测最佳、肝较差，极端年龄误差显著增大，百岁老人达 ±40 年 [9]。K-Dense 多智能体系统在 57,584 样本、28 组织、1,039 队列上构建集成时钟，**R²=0.854、MAE=4.26 年**，并提供校准置信区间以标记过渡期和极端年龄预测 [60]。DeepQA 针对仅在健康样本上训练却在健康与非健康样本上推断的偏差，用混合专家与 Hinge-MAE 损失在 3060 样本、31 数据集上训练，在健康和非健康受试者上均优于现有方法 [61]。小鼠肝脏 RNA-seq 时钟 LivAge 则显示早衰模型中转录组年龄增加，并可评估 Snell Dwarf、Ames Dwarf、GHR 缺陷及热量限制等干预 [62]。

跨模态与跨物种证据提示单组学时钟的边界。StackAge 整合 UKB 30,376 人的 2,923 种蛋白与 251 种代谢物，与实际年龄 Pearson r≈0.93，对 2 型糖尿病、阿尔茨海默病和慢性肾病的 AUC 超过 0.90，但未整合表观遗传层 [32]。代谢组时钟 MetaboAgeMort 基于 UKB **239,291 人**、选出 185 个死亡相关代谢标志物，提升 10 年死亡预测并关联可调因素与遗传位点 [63]。跨物种方面，犬甲基化组时钟基于 894 只犬的 1640 份样本，可预测死亡率且生命早期表观遗传衰老最快，大体型和雄性犬分子衰老加速，体型相关变化集中于转座子元件 [64]。昼夜节律研究还显示 3 个转录组时钟均呈振荡，一致在下午预测更老、夜间更年轻，与表观时钟的细胞组成解释形成对照 [26]。

### 2.2 多模态整合与跨队列泛化

多模态衰老时钟的整合首先体现在同一队列内跨组学层面的叠加。UK Biobank 血浆蛋白质组研究以 2,916 种蛋白为 44,498 人估计 11 个器官年龄，脑、动脉和整体年龄预测传统年龄 r²=0.97，器官年龄差可关联未来 17 年内多种疾病发病 [30]；同一数据体系下另一项工作用 2,448 种血浆蛋白在 43,498 人中构建 11 个 ProtBAG，并与 9 个多器官表型年龄差整合，报告跨器官特征可提升系统性疾病类别和全因死亡预测 [31]。代谢组层面，5 个器官 MetBAG 基于 274,247 人的 107 种非衍生代谢物，独立测试集 Pearson r 为 0.25<r<0.42，关联 525 个疾病终点 [10]；影像层面，7 个 MRIBAG 在 313,645 人中留出测试 Pearson r 0.23–0.77、MAE 约 5 年，并关联 2,923 种血浆蛋白与 327 种代谢物 [16]。这些工作共享 UK Biobank 或 MULTI 联盟数据，但蛋白、代谢物与影像时钟的预测相关性差异明显，且 MetBAG 作者自述相关性仅中等 [10]。

整合的收益在临床与表型端也有体现。基于电子病历的 EMRAge 在约 31,000 人中开发，再以 DNA 甲基化和多组学分别生成 DNAmEMRAge 与 OMICmAge，并在 All of Us 10,769、TruDiagnostic 14,213、Generation Scotland 18,672 等独立队列验证，报告与慢病和死亡强相关 [33]。中国 mCAS 队列纳入 2,019 名 18–91 岁个体，构建核心能力时钟、多模态时钟与器官相关时钟三层框架，发现血浆蛋白时钟可代理系统生理能力 [12]。以色列 10K 项目在 1 万名 40–70 岁健康人中整合临床、生理、行为、环境与多组学参数，揭示男女衰老模式差异 [65]。GOLD BioAge 则以 Gompertz 风险函数构建轻量线性模型，在 NHANES、UK Biobank 及 CHARLS、CLHLS、RuLAS 三个中国队列验证 [66]。这些研究的人群与模态组合各异，尚不能直接比较性能高低，但共同指向多模态信息对系统性疾病与死亡预测的增益。

影像与常规检查数据的多模态化提供了另一条路径。腹部 CT 的 CTBA 模型在 123,281 名成人中提取 8 个心脏代谢标志物，预测长寿的 IPA 为 29.2，优于人口学模型的 21.7（p<0.001），但队列以白人为主（92%）且外部验证有限 [67]。TomoClock 融合 46,344 例胸部 CT 与放射报告句子构建十器官时钟，各器官年龄与实龄相关 0.80–0.95、全局年龄相关 0.96，心脏年龄差检测心脏增大的 AUC 为 0.857 [68]。EPOCH 框架则基于器官与组学特异的影像、蛋白组和代谢组特征学习疾病与死亡邻近度，报告死亡率 EPOCH 时钟在预测系统性疾病终点上优于传统生物学年龄时钟 [69]。这些结果说明影像模态可与分子模态互补，但 CTBA 的人群构成与 TomoClock、EPOCH 的样本规模信息不完整，限制了横向比较。

跨队列泛化是上述工作共同的薄弱环节。表观遗传时钟方面，Horvath 与 PedBE 时钟在 523 份墨西哥儿童青少年血样中预测准确性下降，迁移学习被用于缩小目标队列差距 [70]。MRIBAG 作者明确指出腹部 MRI 特征共线性导致泛化较差、脑模型在外部存在域偏移 [16]；ProtBAG 工作也强调训练数据的病理构成影响泛化与可解释性 [31]。GOLD BioAge 虽在三个中国队列验证，作者仍认为跨人群泛化需更多验证 [66]；OMICmAge 的局限同样包括跨队列泛化与临床效用待验证 [33]。mCAS 仅 2,019 名中国人，外部验证与跨族群适用性未说明 [12]。可见多数时钟仍以单一大型生物库为主要训练来源，独立外部队列验证普遍不足。

方法学层面的偏差与不确定性直接影响跨队列可比性。有研究指出常用 ML/AI 连续结局回归存在系统预测偏差，可扭曲甚至逆转下游关联，例如产生“预测脑龄越大认知越好”或“表观年龄越大肾功能越好”的虚假关联，并提出约束优化回归框架改善校准 [11]。另一项工作从预测年龄分布的均值与宽度推导生物年龄差与生物年龄不确定性（BAU），在超过 45 万名 UK Biobank 参与者中发现 BAU 与 BAG 弱相关，并随个体分子间年龄信号不一致而增加 [34]。这两项工作提示，仅报告年龄差均值可能掩盖偏差与不确定性，而年龄偏倚校正已被 ProtBAG 与 MRIBAG 等工作列为必要步骤 [31][16]。

多模态时钟的应用场景正在从风险预测扩展到干预评估与机制筛选。在 rentosertib 治疗特发性肺纤维化的 12 周 2a 期试验中，六种蛋白质组时钟（ProtAge、OrganAgemortality、OrganAgechrono、PAC、ipfP3GPT、PAOPAC）一致预测治疗组生物年龄更低，但作者指出蛋白质组时钟无法单独区分衰老与疾病特异效应，需借助通路分析 [71]。ClockBase Agent 整合 40 余种衰老时钟再分析人鼠甲基化与 RNA-seq 数百万样本，评估 43,602 个干预-对照比较，发现超 500 种干预显著降低生物年龄，并报告更多干预加速而非延缓衰老 [42]。AURORA 生成式多模态框架通过降低年龄差的干预计算筛选预测 Neisseria flavescens 为顶级候选，并在线虫中验证活菌可延长寿命和健康寿命 [43]。这些工作依赖已有时钟的预测输出，实验验证有限，且单一疾病、短期试验或模式生物的结果能否外推至人群仍待检验。

器官层面的异质性也构成整合的约束。UK Biobank 78 项生物标志物分析显示，心血管、肺和代谢系统标志物表达水平显著改变，而肾脏、免疫、肝脏和肌肉骨骼系统协方差结构改变更明显 [72]，提示不同器官的衰老信号可能体现在水平与协方差两种不同维度，简单拼接多器官年龄差未必能捕捉这种差异。纵向多组学刻画个体化衰老轨迹的研究目前仅报告了研究目标，未提供可提取的方法、规模与结果 [73]，因此个体化轨迹与跨队列泛化之间的关系尚缺乏直接证据。总体而言，现有证据支持多模态整合在预测系统性疾病与死亡上的增益，但跨队列泛化、偏差校正与不确定性量化仍是尚未解决的核心问题。

### 2.3 单细胞与空间衰老图谱

单细胞衰老时钟正从组织混合样本走向细胞类型特异与跨组织通用两条路线。sc-ImmuAging 基于 **1081 名健康欧洲人** PBMC 的约 **130 万细胞**，用 LASSO、随机森林和 PointNet 为五类免疫细胞分别建模，内外验证优于对照，并揭示 COVID-19 感染后单核细胞与 BCG 接种后 CD8+T 细胞的年龄改变异质性 [17]。scAgeClock 则用门控多头注意力神经网络，依托 CZ CELLxGENE 超 **7000 万细胞**、**40 余种人体组织**与 **400 种细胞类型**训练，精度高于偏最小二乘、弹性网等基线，但组织覆盖仍偏血液、外部验证有限 [18]。另一项工作把单细胞转录组转成基因名序列的“细胞句子”微调预训练大语言模型，在数百万细胞上实现单细胞分辨率年龄预测，并提名可降低预测转录年龄的候选基因，但跨物种泛化与干预靶点尚待实验确认 [74]。时钟能否跨细胞类型比较年龄，在神经元层面得到直接检验：BitAge 与 Stochastic Clock 预测线虫 **128 种神经元类型**的年龄从约 **98h 到 177h**、近 **2 倍**差异，两时钟相关 Pearson **0.65**（P=5.5×10−17），较老神经元更易早期退化，翻译抑制可延缓之 [19]。

细胞衰老识别是单细胞图谱的另一核心问题，争议集中在通用标志物是否成立。SenePy 用 **72 个小鼠**和 **64 个人类**加权单细胞转录组 signature 构建评分平台，优于体外来源 signature，Cdkn2a 等随龄增加（FDR p=0.01），但 **1540 个细胞类型组合中仅 58 个**标志物重叠显著，说明通用 signature 易被细胞异质性掩盖 [27]。hUSI 从 **73 项**公开 RNA-seq 研究学习通用衰老特征，在 bulk 与单细胞多种条件下优于 **31 种**评分方法，并可用于 COVID-19 肺与黑色素瘤组织 [28]。两项工作都主张跨条件通用评分，但前者强调标志物的组织细胞特异性，后者强调通用性，分歧尚未解决；综述亦指出缺乏特异性标志物、衰老细胞稀少且异质动态是共同瓶颈 [29]。

组织层面的单细胞图谱已覆盖多种器官与物种。小鼠乳腺 scRNA-seq 与 snATAC-seq 比较 **3 月龄与 18 月龄** C57BL/6J 小鼠，发现上皮 AV/HS 减少、肌上皮增加，免疫髓系/浆细胞/记忆 T 增加、naive T 减少，成纤维细胞增加，并呈现衰老与癌症相关的表观与转录特征 [22]。人骨骼肌单核 RNA-seq 与 ATAC-seq 构建首个衰老人肌衰老细胞图谱，解析 SASP 异质性与动态，并提出 Maraviroc 作为肌少症候选策略，但人肌肉 SnC/SASP 信息稀疏、既往证据存在冲突 [23]。人皮肤单细胞与空间转录组构建 SenSkin™ 基因集，发现光老化衰老细胞负担高于时序衰老，衰老黑素细胞黑色素合成升高、衰老网状真皮成纤维细胞胶原与弹性纤维合成下降 [24]。内皮方面，HAECA 整合 **12 种人体组织**、超 **37.5 万个内皮细胞**，发现静脉内皮血管生成基因下降及细胞外基质与机械转导基因广泛改变 [25]。资源型图谱规模更大：小鼠单核图谱覆盖 **13 个器官、5 个年龄段**、雌雄两性共 **93 只小鼠、20,317,820 个细胞核**，默认核心集含 **32 只野生型小鼠、11 个器官**，但摘要未报告具体分析结果 [https://huggingface.co/datasets/transhumanist-already-exists/pansci-mouse-aging-snrna]。

脑与灵长类图谱把分辨率推进到区域与细胞类型。恒河猴图谱覆盖 **11 个脑区、55 只 0.5–21 岁**个体、**530 万细胞**，识别衰老耗竭的脆弱神经元群体及仅在单细胞分辨率可见的胶质细胞组成变化，并发现与阿尔茨海默病特征重叠 [75]。综述则从细胞类型中心视角总结脑衰老的细胞互作与年轻化干预，指出单细胞技术仍受样本、批次与因果推断限制 [76]。

空间维度上，小鼠 **9 种组织**的空间转录组显示衰老敏感 spots 与组织结构熵升高共定位，免疫球蛋白表达细胞聚集是其特征，IgG 在雌雄小鼠及人组织衰老中积累并可诱导巨噬/小胶质细胞促衰老，降低 IgG 可缓解多组织衰老，但研究以雄性小鼠为主、人类因果性待验证 [21]。人纹状体 Slide-tags 单核空间转录组分析 **19 例**死后供体、**110 万细胞**，揭示纹状体一致分为 **六个区**并由分子不同的棘状投射神经元群体界定，配套小鼠图谱识别 **四个同源区**并推断衰老相关变化 [77]。食蟹猴下丘脑-垂体-睾丸轴用空间 ATAC-RNA 结合单核/单细胞 RNA 测序覆盖幼年、青春期、成年与老年阶段，发现 KNDy 神经元在静息样与兴奋样状态间转换并发生空间重排 [78]。方法学上，qRIBOmap 结合竞争性探针杂交与 80S 核糖体选择性识别，在同一细胞内共测转录组与翻译组并原位定量翻译效率，用于解析衰老脑的转录-翻译调控，但摘要未报告样本规模与定量验证结果 [79]。

### 2.4 衰老生物学基准与基础模型

衰老生物学的人工智能评测正从分散的专用模型走向标准化基准。**LongevityBench** 以 **17 项任务、5 个生物数据域**评估来自 6 个开发团队的 **18 个前沿 AI 系统**，结论是没有单一模型主导所有任务，且**组学年龄预测是最难的任务**，与模型规模无关；作者同时微调 5 个 **0.6B–9B** 的多任务 Longevity-LLM，使其匹配或超过更大的前沿系统 [35]。在更窄的表观遗传模态上，**ComputAgeBench** 提出以“可靠时钟应能区分健康个体与衰老加速疾病个体”为核心假设的统一评测框架，整合 **66 个公开血液 DNA 甲基化数据集、覆盖 19 种衰老加速疾病**，测试 **13 个已发表表观时钟**，并另建 46 个数据集用于训练新时钟 [47]。单细胞层面的基准则评估 **10 个通用单细胞基础模型、3 个衰老专用模型**及传统方法，覆盖 5 个生物学问题、超过 **250 万单细胞转录组**；在冻结预训练表征下 Geneformer 在时序年龄预测与年龄伪时间一致性上最佳，但 **2000 个高变基因的平均表现更高**，且多个模型在三种疾病背景中捕捉到正向分子年龄偏移 [37]。这些基准的共同取向是把“能否区分疾病或加速衰老”作为时钟有效性的检验，但覆盖模态仍以血液甲基化和单细胞转录组为主。

基础模型路线试图用单一模型跨越模态与任务。**Longevity-LLM v0.1** 将 Qwen3-14B 在 DNA 甲基化、蛋白质组、临床生物标志物和 RNA 表达数据上经监督与强化学习微调，强化微调后表观年龄预测 **MAE 为 4.34 年**，超过 Horvath 多组织时钟，蛋白质组谱生成显著优于所有前沿 LLM [36]；该工作为初期阶段性报告，未说明数据规模与公开情况。**Precious3GPT（P3GPT）** 融合文本、表格和知识图谱表征，定位为多模态多物种多组学多组织 Transformer，支持年龄预测、靶点发现、样本分类、药物敏感性预测及组学响应复现等任务 [80]。**GenVinci** 依托 **ImageOmicsNet-300M** 语料库（含 3 亿单细胞与空间转录组谱、2490 万 H&E 预测虚拟空间转录组谱及 4623 张 H&E 切片，其中 1782 张来自衰老小鼠器官、人皮肤连续切片跨 50 年），从常规 2D 组织学重建 3D 组织场景并零样本泛化预测空间基因表达以映射衰老 [81]。值得注意的是，LongevityBench 中专用小模型可匹敌通用大模型 [35]，而 Longevity-LLM 主张中等规模 LLM 可替代跨模态专用时钟 [36]，两者对“规模与专用性何者更关键”的侧重并不一致。

综述性证据勾勒出方法演进与尚未解决的争议。一篇覆盖 **2016–2024 年 125 篇同行评审研究**的叙述性综述梳理了 CNN、RNN、GAN、LLM 和扩散模型在衰老时钟、合成数据生成、药物发现和多模态健康评估中的应用，但缺乏定量荟萃分析 [82]。关于生物年龄预测器与人类数字孪生的综述认为**表观时钟在预测生物年龄和健康表型上最准确**，并指出数字孪生落地受数据整合、隐私、互操作性和纵向建模限制 [38]；这一“表观时钟最准确”的判断与 LongevityBench 将组学年龄预测列为最难任务 [35] 形成张力，前者侧重单一模态内的预测精度，后者侧重跨任务、跨模态的综合能力。另一篇综述讨论临床衰老时钟从表观遗传向多组学、多模态整合的演进，认为集成学习与深度学习推动了准确性、可解释性和泛化性进展，但全文不可得，具体数据与定量性能无法提取 [83]。系统综述则把 AI 生物年龄预测拆解为生物标志物选择、特征工程、模型开发、偏倚校正和性能评估，强调异步衰老与多模态融合，并将数据异质性、泛化性有限、可解释性不足和临床转化障碍列为主要挑战 [84]。

在干预评估这一应用端，验证要求被单独提出。有观点性论文主张 AI 与 LLM 对 geroprotective 干预的评估应做到正确、有用、全面、可解释，并考虑因果、跨学科、标准、纵向数据和已知衰老生物学，建议采用 **LLM + 知识图谱 + 检索增强生成**的流程并开展基准测试，避免盲目信任 AI；该文未提供具体实验验证或定量结果 [85]。这与前述基准工作形成呼应：评测框架解决“模型能否读懂衰老数据”，验证要求则追问“模型输出能否支撑干预决策”，而后者目前仍停留在原则层面，缺少可执行的定量标准。

### 2.5 类器官、扰动与 Cell Painting 衰老建模

在细胞状态成像与扰动建模方面，**Cell Painting** 自 **2013** 年提出以来，作为基于显微成像的细胞标记 assay，旨在捕获细胞状态并优化图像型 profiling，其协议、特征提取、质控和批次校正持续改进，已应用于机制、毒性及多组学整合等场景 [39]。该综述未提供统一定量基准，依赖公开数据集与计算实验技术进展 [39]。

在扰动筛选与衰老建模的衔接上，一项研究构建了人成纤维细胞的**可解释转录组年龄预测器**，并开展 cDNA 过表达筛选，鉴定出 RNA 加工与剪接因子 **SRSF1**，其诱导可产生强烈的年轻化转录特征且不丧失细胞身份，体外实验显示可恢复年轻表型 [40]；该工作仅限体外成纤维细胞模型，样本规模与体内验证未提及 [40]。与之相对，另一项工作开发并表征了首类用于体内无创检测和定量衰老细胞的 PET 示踪剂 **[18F]FPyGal**，目标是支持衰老治疗药物的个性化应用，但摘要未报告定量性能与体内验证细节 [41]。三者分别处于成像 profiling、体外转录组重编程筛选与体内示踪的不同层面，证据间尚无可直接比较的定量结果。

### 2.6 跨物种与跨组织衰老标志（脂质组等）

跨物种、多组织脂质组学比较显示，**脂酰链延长**是小鼠、线虫、果蝇和人类衰老的保守标志，人类心脏病进展中也出现类似延长 [48]。衰老并非单一脂质分子的增减，而是表现为向长链脂质转变并伴随短链脂质耗竭的**比值性重塑** [48]。

在干预层面，饮食限制可缩短小鼠心脏脂质，提示该重塑过程具有可调控性；研究进一步鉴定脂质重塑因子 **Plb1** 参与调控这一过程 [48]。

## 3 数据与资源

在衰老生物标志物的数据整合与评估方面，**Biolearn** 作为开源库提供了统一框架，用于整理、协调和系统评估多种衰老生物标志物，并依托多公开数据集比较其跨人群表现、稳健性与泛化性 [44]。该框架依赖已有公开数据，临床验证仍待推进 [44]。与之互补，**Immunosenescence Inventory** 聚焦免疫衰老，整合单细胞转录组、bulk转录组、表观组及TCR/BCR等多物种数据，提供免疫细胞识别与免疫时钟计算工具，并以 ImmPort、InnateDB、Aging Atlas 等既有数据库为参照 [45]；但其整合依赖已有数据，未提供统一预测性能基准，单细胞免疫衰老覆盖仍有限 [45]。

在跨物种资源层面，**LACA** 整合了 **134 个物种**的单细胞转录组数据及最大寿命信息，包含超 **1.48 亿细胞**和 **190 个注释细胞类型**，并提供长寿基因比较、基因-寿命相关性和细胞-寿命相关性等跨物种分析工具 [46]。上述资源分别面向标志物评估、免疫衰老多组学与跨物种长寿比较，数据覆盖与评估目标各异，尚未形成统一的预测性能基准 [44][45][46]。

## 4 应用与结果

在死亡与疾病风险预测方面，DNA甲基化年龄差（Δage）与晚年全因死亡风险的关联最早在四个老年人纵向队列中得到检验，Δage每高5年死亡风险增加21%，校正健康、生活方式和遗传因素后仍增加16%，且Δage遗传度为0.43 [86]。随后一项扩展至**13个队列、13,089人（2,734例死亡）**的荟萃分析比较了Horvath 353 CpG与Hannum 71 CpG时钟，表观年龄与实足年龄相关系数为0.65–0.89，年龄加速预测全因死亡，且纳入血液细胞组成信息可提升预测 [87]。同一353 CpG时钟在多组织数据中显示表观年龄加速存在种族和性别差异，并与冠心病及相关风险因素相关 [88]；在HIV感染场景中，11个甲基化数据集的血液和脑组织均观察到感染者的表观年龄加速显著增加 [89]。不过，Lothian Birth Cohort 1936（70岁n=920、73岁n=299、76岁n=273）发现表观年龄加速仅与70岁时的步行速度、握力、肺功能和认知横断面相关，**并不预测70至76岁间的功能下降** [90]，提示时钟与结局的关联在不同设计下并不一致。

在关联证据的系统整合上，一项系统综述检索299篇文献，提取**1050个EAA-因素关联、涉及53种甲基化时钟**，随机效应荟萃分析发现若干EAA与生理、认知、社会和环境因素存在显著汇总关联，并建立四级分类与TEAPEE数据库 [91]；该综述同时指出研究异质性大、部分关联证据有限且因果方向不明确 [91]。

在干预与器官层面，40个月二甲双胍干预雄性食蟹猴的研究利用多组织转录组、DNA甲基化、蛋白和代谢组构建猴衰老时钟，显示**脑衰老约回退6年**，并伴随脑结构保护和认知增强，部分由Nrf2激活介导 [92]。异时心脏移植的多组学分析则发现移植心脏的DNA甲基化和基因表达生物年龄快速同化受体年龄而非保留供体年龄，且该效应仅限移植物、不影响受体全身生物年龄 [20]。此外，一项仅有标题的预印本提出干细胞衰老时钟，称生物学年龄偏差与急性髓系白血病临床结局相关，但未给出具体数值与验证细节 [93]。

## 5 评测、可复现性与争议

（本节暂无入库证据）

## 6 空白与趋势

综合上述证据，该方向的趋势与空白可归纳为以下几条。

1. **时钟训练目标正从“拟合实际年龄”转向“预测结局与区分疾病”，但两者尚未统一。** 无偏比较显示第三代时钟（GrimAge v2、DunedinPACE）与疾病关联最强、第一代时钟关联有限 [3]，LinAge2 以生存训练优于以实际年龄训练 [4]，ComputAgeBench 更直接把“能否区分健康与衰老加速疾病”作为时钟有效性假设 [47]。**但以结局为训练目标会引入标签与队列依赖，目前缺少在同一数据上同时评估“年龄校准”与“结局判别”的联合基准**；LongevityBench 将组学年龄预测列为最难任务 [35]，与“表观时钟最准确”的综述判断 [38] 之间的张力，正说明评价口径尚未收敛。

2. **多模态整合多停留在“同队列内并列建模”，真正的模态对齐与缺失模态处理仍是空白。** 现有工作以 UK Biobank 蛋白、代谢物、影像时钟的并列报告为主 [31][10][16]，StackAge 整合蛋白与代谢物但未纳入表观层 [32]，EPOCH 虽跨影像-蛋白-代谢学习疾病邻近度 [69]，**但尚无工作系统处理模态缺失、异步采样与模态间尺度不可比的问题**；器官层面证据还提示不同器官的衰老信号分别体现在水平与协方差结构 [72]，简单拼接年龄差可能丢失信息。

3. **跨队列泛化与偏差/不确定性量化是被反复点名却少有人正面解决的瓶颈。** 多项工作自述外部验证不足或存在域偏移 [16][31][66][33]，儿童队列中 Horvath/PedBE 准确性下降需迁移学习补救 [70]；方法学上已证明连续结局回归的系统偏差可逆转下游关联 [11]，并有人提出生物年龄不确定性（BAU）指标 [34]。**但“偏差校正 + 不确定性报告 + 跨队列校准”尚未成为时钟发布的标配流程**，Biolearn 提供了统一评估框架 [44]，却仍缺临床验证。

4. **单细胞与空间时钟正走向细胞类型特异，但“跨细胞类型可比性”与“通用衰老标志物”两个问题均未解决。** sc-ImmuAging 走细胞类型特异路线 [17]，scAgeClock 走跨组织通用路线 [18]，线虫神经元时钟直接显示不同神经元类型预测年龄可差近 2 倍 [19]；SenePy 发现 1540 个细胞类型组合中仅 58 个标志物重叠显著 [27]，而 hUSI 主张通用评分 [28]。**分歧本身即空白：缺少在统一单细胞数据上同时检验“通用性”与“细胞类型特异性”的基准**，单细胞基础模型评测也显示 2000 个高变基因的平均表现高于冻结表征 [37]。

5. **基础模型与专用小模型的路线之争尚未有定论，且评测覆盖模态偏窄。** LongevityBench 显示专用小模型可匹敌通用大模型 [35]，Longevity-LLM 则主张中等规模 LLM 可替代跨模态专用时钟 [36]，P3GPT 定位多模态多物种多组学 [80]，GenVinci 从组织学重建空间表达 [81]。**但现有基准仍以血液甲基化和单细胞转录组为主 [47][37]，影像、空间、类器官与扰动体系的标准化评测几乎空白**；干预评估的验证要求也仍停留在原则层面，缺少可执行定量标准 [85]。

6. **类器官、扰动与 cell painting 体系中的衰老建模明显滞后于组学时钟。** Cell Painting 自 2013 年提出并持续改进，但该综述未提供统一定量基准 [39]；成纤维细胞转录组年龄预测器加 cDNA 筛选鉴定 SRSF1 的工作仅限体外、样本规模未报告 [40]；体内衰老细胞 PET 示踪剂 [41] 亦未报告定量性能。**三者分处成像 profiling、体外重编程筛选与体内示踪层面，彼此无可比定量结果，也尚未与主流组学时钟建立映射**；ClockBase Agent 虽以 40 余种时钟再分析 43,602 个干预-对照比较 [42]，AURORA 以生成式框架筛选候选并在线虫验证 [43]，但均依赖已有时钟输出、实验验证有限，**扰动体系与时钟之间的闭环验证仍是空白**。

7. **纵向、增量学习与个体化轨迹建模证据稀薄。** 现有纵向证据多为单队列关联 [58]，异时心脏移植提示系统环境可快速改写器官生物年龄 [20]，但个体化多组学衰老轨迹研究仅报告研究目标、未提供可提取方法与结果 [73]；数字孪生综述亦将纵向建模列为落地限制 [38]。**“增量学习 + 纵向校准 + 干预响应追踪”的组合目前几乎没有公开数据或系数支撑**，是下一阶段最值得投入的方向。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 单组学衰老时钟（表观/蛋白/转录） | **成熟** | 方法已收敛为「训练集拟合年龄→独立队列验证死亡率/疾病风险」的固定范式，增量工作为主：甲基化时钟的原始定义 [1] 与 lifespan/healthspan 表观标志 [13] 已确立基准，后续蛋白组时钟 [8] 与因果富集表观年龄 [5] 是在同一范式上换模态/换解释，而非改变方法框架；雷达样本中该节中位引用仅 **5**、CNS 占比 **0.16**，说明新增工作多为常规验证。 |
| 2.2 多模态整合与跨队列泛化 | **朝阳** | 近两年集中出现跨模态、跨器官、跨队列的系统性工作：血浆蛋白组连接脑与免疫衰老 [30]、MRI 多器官时钟 [16]、表型组全关联揭示性别特异动态 [65]；但模态对齐、缺失模态、跨队列校正尚无统一协议，方法未收敛，雷达样本中该节 **92%** 为 2024–2026、CNS 占比 **0.47**。 |
| 2.3 单细胞与空间衰老图谱 | **朝阳** | 空间转录组揭示免疫球蛋白相关衰老 [21]、单细胞免疫衰老时钟刻画个体异质性 [17]、健康乳腺单细胞衰老图谱 [22] 显示图谱产出密集但「如何从单细胞/空间数据定义可泛化的衰老速率」尚未定型；雷达样本中该节 CNS 占比 **0.67**、中位引用 **13**，属高关注未收敛。 |
| 2.4 衰老生物学基准与基础模型 | **萌芽** | 已有基准与验证规范雏形：ComputAgeBench 表观时钟基准 [47]、AI 干预评估的验证要求 [85]，以及数字孪生视角的综述 [38]；但雷达样本中该节中位引用 **0**、CNS 占比 **0.09**，尚无被广泛采用的衰老基础模型或统一 benchmark，属少量探索。 |
| 2.5 类器官、扰动与 Cell Painting 衰老建模 | **证据不足** | 仅 3 条且多为方法/工具侧：Cell Painting 十年综述 [39]、转录组重编程筛选鉴定 SRSF1 [40]；后者是扰动筛选而非类器官衰老建模，缺少第二篇直接针对「类器官/扰动体系中的衰老时钟」的证据，无法定阶段。 |
| 2.6 跨物种与跨组织衰老标志（脂质组等） | **证据不足** | 雷达样本仅 1 条：长链脂质标记衰老并约束寿命 [48]，无第二篇独立证据支撑阶段判断。 |
| 3 数据与资源 | **萌芽** | 出现统一 curation/评估框架 [44] 与免疫衰老多组学数据库 [45]、跨物种单细胞长寿资源 [46]；但资源分散、尚无成为领域默认入口的数据库，雷达样本中仅 **3** 条。 |
| 4 应用与结果 | **成熟** | 表观时钟预测全因死亡 [86]、meta 分析预测时间到死亡 [87]、种族/性别与冠心病关联 [88] 已把「时钟→结局关联」做成标准应用；雷达样本中该节中位引用 **524**、近两年占比仅 **0.22**，新增以应用复现为主。 |
| 5 评测、可复现性与争议 | **证据不足** | 雷达样本该节 **n=0**，无任何证据可引用；但 2.4 中的验证要求 [85] 与统一评估框架 [44] 提示该议题实际存在，只是未被归入本节。 |

## 整体判断

这个方向整体处于**「单组学时钟已成熟、多模态整合与单细胞/空间图谱处于朝阳期、基准与基础模型仍在萌芽」的分层阶段**，不是单一阶段。雷达样本中 **70%** 证据落在 2024–2026、CNS 占比 **35%**，但增量集中在 2.2/2.3（多模态与单细胞空间），而 2.1/4 的老时钟范式已高度收敛、中位引用低（**5**）或近两年占比低（**0.22**），说明「再做一个甲基化/蛋白组时钟」的边际价值在快速下降。窗口期判断：**多模态整合与跨队列泛化的方法窗口大约还有 12–24 个月**——[30]、[16] 这类大队列多器官时钟正在快速占位，一旦主流队列（UKB/血浆蛋白组/MRI）上的对齐与缺失模态方案被几篇大文章定型，后来者只能做增量；**衰老基准/基础模型窗口更长（2–3 年）但风险更高**，因为 [47] 这类 benchmark 尚无人垄断，但领域数据异质性大、缺乏统一标签。最大不确定性有三：一是**「生物年龄」缺乏 ground truth**，所有时钟都在用年龄/死亡率/疾病做代理，跨队列泛化能否成立取决于队列间批次与人群差异而非模型本身；二是**单细胞/空间图谱的「衰老速率」定义未收敛**（[17] 的个体异质性与 [21] 的空间衰老信号尚未打通到可预测的时钟）；三是**类器官/扰动体系证据极少**（2.5 仅 3 条、2.6 仅 1 条），既可能是空白也可能是雷达覆盖不足，不能据此断言机会大小。

## 接下来怎么做

1. **把「缺失模态 + 跨队列校正」做成方法主线，而不是再做一个新时钟。** 切入点：用公开多组学队列（血浆蛋白组 + 甲基化 + 影像表型）构造模态缺失场景，做模态对齐与跨队列域适应，产出可复用的校准层与开源系数。为什么现在：2.2 近两年爆发但方法未收敛（[30]、[16]、[65]），且已有统一评估框架 [44] 可作为评测口径，先占「校准/泛化」这一层比再刷一个 clock 更耐久。

2. **用单细胞/空间公共数据做「细胞类型分辨的衰老速率」建模，直接对接你的单细胞背景。** 切入点：以 [22] 这类健康组织单细胞图谱和 [21] 的空间衰老信号为训练/验证，构建细胞类型特异的年龄回归 + 异质性分解，产出可迁移到类器官体系的评分器。为什么现在：2.3 雷达样本 CNS 占比 **0.67** 但方法未定型，[17] 已证明单细胞时钟能刻画个体异质性，下一步自然是「空间 + 细胞类型」的泛化，且这是你与合作项目（类器官 + 多组学）最短的桥。

3. **把类器官 + 多组学扰动体系做成「扰动响应型衰老时钟」的稀缺验证集。** 切入点：在类器官中做多组学（转录组 + 甲基化/蛋白）纵向采样与扰动（含 [40] 式筛选设计），训练「扰动→衰老速率变化」的模型，产出小样本但高信息量的基准数据集。为什么现在：2.5 仅 **3** 条、2.6 仅 **1** 条，雷达样本显示该体系几乎无建模工作，而 [85] 明确指出 AI 干预评估缺验证规范——谁先提供带扰动的类器官衰老数据，谁就定义评测标准；这也正好是你合作项目的天然产出。

4. **参与/对标衰老 benchmark，做「可复现性」而非「新模型」。** 切入点：以 [47] 的 ComputAgeBench 为基线，补上多模态与单细胞模态的评测切片，产出开源评测脚本与失败模式分析。为什么现在：2.4 中位引用 **0**、CNS 占比 **0.09**，说明基准层尚空；[38] 也在呼吁从时钟走向数字孪生，评测缺口明确。对博后而言，benchmark 类工作引用寿命长、合作成本低。

5. **用公共数据先做 demo，验证「跨物种/跨组织标志」能否进入时钟。** 切入点：以 [48] 的脂质标志和 [46] 的跨物种单细胞资源做小规模概念验证，检验脂质/代谢模态加入多模态时钟是否带来增量。为什么现在：2.6 证据仅 **1** 条、属明显空白，但风险也最高，适合作为低成本 side project 而非主线；若 demo 显示增量，再升级为正式方向。

## 参考文献

1. DNA methylation age of human tissues and cell types. Genome Biology 2013. https://doi.org/10.1186/gb-2013-14-10-r115
2. Characterising developmental dynamics of adult epigenetic clock sites.. EBioMedicine 2024. https://doi.org/10.1016/j.ebiom.2024.105425
3. An unbiased comparison of 14 epigenetic clocks in relation to 174 incident disease outcomes.. Nature communications 2025. https://doi.org/10.1038/s41467-025-66106-y
4. LinAge2: providing actionable insights and benchmarking with epigenetic clocks.. npj aging 2025. https://doi.org/10.1038/s41514-025-00221-4
5. Causality-Enriched Epigenetic Age Uncouples Damage and Adaptation. bioRxiv 2023. https://doi.org/10.1038/s43587-023-00557-0
6. Biological Versus Technical Reliability of Epigenetic Clocks and Implications for Disease Prognosis and Intervention Response.. Aging cell 2026. https://doi.org/10.1111/acel.70635
7. Cross-tissue comparison of epigenetic aging clocks in humans.. Aging cell 2025. https://doi.org/10.1111/acel.14451
8. Proteomic aging clock predicts mortality and risk of common age-related diseases in diverse populations. Nature Medicine 2023. https://doi.org/10.1038/s41591-024-03164-7
9. Transcriptomic age prediction using mixture-of-experts models reveals tissue-specific aging signatures in large-scale human RNA-sequencing data. medRxiv 2025. https://doi.org/10.1101/2025.06.28.25330474
10. Multi-organ metabolome biological age implicates cardiometabolic conditions and mortality risk.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59964-z
11. Trustworthy ML/AI for Aging Clocks: Preventing Systematic Prediction Bias in Biological Age Estimation. bioRxiv 2026. https://doi.org/10.64898/2026.05.27.728155
12. Multimodal clocks of human aging.. Cell 2026. https://doi.org/10.1016/j.cell.2026.04.025
13. An epigenetic biomarker of aging for lifespan and healthspan. bioRxiv 2018. https://doi.org/10.18632/aging.101414
14. Decoding disease-specific ageing mechanisms through pathway-level epigenetic clock: insights from multi-cohort validation.. EBioMedicine 2025. https://doi.org/10.1016/j.ebiom.2025.105829
15. Organ-specific proteomic aging clocks predict disease and longevity across diverse populations.. Nature aging 2025. https://doi.org/10.1038/s43587-025-01016-8
16. MRI-based multi-organ clocks for healthy aging and disease assessment.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03999-8
17. Single-cell immune aging clocks reveal inter-individual heterogeneity during infection and vaccination.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00819-z
18. scAgeClock: a single-cell transcriptome-based human aging clock model using gated multi-head attention neural networks.. npj aging 2026. https://doi.org/10.1038/s41514-026-00379-5
19. Aging clocks delineate neuron types vulnerable or resilient to neurodegeneration and identify neuroprotective interventions.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01067-5
20. Transplanted hearts assimilate the recipient’s biological age. bioRxiv 2026. https://doi.org/10.64898/2026.09.15.751836
21. Spatial transcriptomic landscape unveils immunoglobin-associated senescence as a hallmark of aging.. Cell 2024. https://doi.org/10.1016/j.cell.2024.10.019
22. Comprehensive single-cell aging atlas of healthy mammary tissues reveals shared epigenomic and transcriptomic signatures of aging and cancer.. Nature aging 2024. https://doi.org/10.1038/s43587-024-00751-8
23. Multiomics and cellular senescence profiling of aging human skeletal muscle uncovers Maraviroc as a senotherapeutic approach for sarcopenia.. Nature communications 2025. https://doi.org/10.1038/s41467-025-61403-y
24. Mapping epidermal and dermal cellular senescence in human skin aging.. Aging cell 2024. https://doi.org/10.1111/acel.14358
25. Uncovering the transcriptional hallmarks of endothelial cell aging via integrated single-cell analysis.. Nature aging . https://doi.org/10.1038/s43587-026-01247-3
26. Circadian immune rhythms shape daily oscillations in human biological age.  . https://arxiv.org/abs/2612.17687
27. Unveiling the cell-type-specific landscape of cellular senescence through single-cell transcriptomics using SenePy.. Nature communications 2025. https://doi.org/10.1038/s41467-025-57047-7
28. A transcriptome-based human universal senescence index (hUSI) robustly predicts cellular senescence under various conditions.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00886-2
29. Advancing biological understanding of cellular senescence with computational multiomics.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02314-y
30. Plasma proteomics links brain and immune system aging with healthspan and longevity.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03798-1
31. Refining the generation, interpretation and application of multi-organ, multi-omics biological aging clocks.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00928-9
32. StackAge: an ensemble-based clock for precise quantification of biological age using multi-omics data.. Briefings in bioinformatics 2026. https://doi.org/10.1093/bib/bbag271
33. OMICmAge quantifies biological age by integrating multi-omics with electronic medical records.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01073-7
34. Uncertainty redefines biological age.  . https://doi.org/10.64898/2026.09.26.26364091
35. An open benchmark and language models for AI in aging biology.. Cell 2026. https://doi.org/10.1016/j.cell.2026.08.026
36. The End of Aging Clocks: Training Foundation Models to Reason in Aging and Longevity. bioRxiv 2026. https://doi.org/10.64898/2026.03.28.714980
37. Benchmarking single-cell foundation models for aging biology.  . https://doi.org/10.64898/2026.09.21.753191
38. From ageing clocks to human digital twins in personalising healthcare through biological age analysis.. NPJ digital medicine 2025. https://doi.org/10.1038/s41746-025-01911-9
39. Cell Painting: a decade of discovery and innovation in cellular imaging.. Nature methods 2024. https://doi.org/10.1038/s41592-024-02528-8
40. Transcriptomic reprogramming screen identifies SRSF1 as a regulator of aging.. Nature aging . https://doi.org/10.1038/s43587-026-01234-8
41. First-in-class positron emission tomography tracer for in vivo imaging of senescence.. Cell . https://doi.org/10.1016/j.cell.2026.11.032
42. Autonomous AI Agents Discover Aging Interventions from Millions of Molecular Profiles. bioRxiv 2025. https://doi.org/10.1101/2023.02.28.530532
43. Multi-modality profiling identifies Neisseria flavescens as a central geroprotective oral commensal in humans.. Nature aging . https://doi.org/10.1038/s43587-026-01220-0
44. A unified framework for systematic curation and evaluation of aging biomarkers.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00987-y
45. Immunosenescence Inventory-a multi-omics database for immune aging research.. Nucleic acids research 2025. https://doi.org/10.1093/nar/gkae1102
46. LACA: a cross-species single-cell resource for exploring longevity and aging-associated cellular and molecular programs.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1129
47. ComputAgeBench: Epigenetic Aging Clocks Benchmark. bioRxiv 2025. https://doi.org/10.1145/3711896.3737382
48. Longer lipids mark aging and constrain lifespan.. Nature aging . https://doi.org/10.1038/s43587-026-01223-x
49. Epigenetic clocks and programmatic aging.. Ageing research reviews 2024. https://doi.org/10.1016/j.arr.2024.102546
50. Enhancing the performance and interpretability of epigenetic clocks.. Nucleic acids research 2026. https://doi.org/10.1093/nar/gkag661
51. Responsiveness of epigenetic aging biomarkers to longevity interventions in humans.. Nature medicine 2026. https://doi.org/10.1038/s41591-026-04562-9
52. SARDINE unlocks EWAS summary statistics for large-scale epigenetic biomarker analysis.  . https://doi.org/10.64898/2026.11.05.763758
53. Proteomic aging clock (PAC) predicts age‐related outcomes in middle‐aged and older adults. Aging Cell 2024. https://doi.org/10.1111/acel.14195
54. A proteomic signature of healthspan.. Proceedings of the National Academy of Sciences of the United States of America 2025. https://doi.org/10.1073/pnas.2414086122
55. An Extracellular Matrix Aging Clock Based on Circulating Matrisome Proteins Predicts Biological Aging and Disease.. Aging cell 2026. https://doi.org/10.1111/acel.70474
56. Construction and Validation of Plasma Protein-Based Musculoskeletal Biological Age and Genetic and Environmental Risk Profiles.. Aging cell 2026. https://doi.org/10.1111/acel.70636
57. Disease aging clocks in the plasma proteome stratify risk and track preclinical progression.  . https://doi.org/10.21203/rs.3.rs-10675323/v1
58. Intraindividual longitudinal changes of the proteome reveal dynamic markers of biological aging.  . https://doi.org/10.64898/2026.10.01.755909
59. Pasta, a Versatile Transcriptomic Clock, Maps the Chemical and Genetic Determinants of Aging and Rejuvenation. bioRxiv 2025. https://doi.org/10.1002/advs.76740
60. Guided multi-agent AI invents highly accurate, uncertainty-aware transcriptomic aging clocks. bioRxiv 2025. https://doi.org/10.1101/2025.09.08.674588
61. DeepQA: A Unified Transcriptome-Based Aging Clock Using Deep Neural Networks.. Aging cell 2025. https://doi.org/10.1111/acel.14471
62. LivAge: An Online Aging Clock for Murine Transcriptomic Age Estimation.. Aging cell 2026. https://doi.org/10.1111/acel.70677
63. A Novel Metabolomic Aging Clock Predicting Health Outcomes and Its Genetic and Modifiable Factors. Advancement of science 2024. https://doi.org/10.1002/advs.202406670
64. Epigenetic aging and transposon dysregulation reflect size-related lifespan compression in dogs.. Science (New York, N.Y.) . https://doi.org/10.1126/science.aeb2986
65. Phenome-wide associations of human aging uncover sex-specific dynamics.. Nature aging 2024. https://doi.org/10.1038/s43587-024-00734-9
66. Gompertz Law-Based Biological Age (GOLD BioAge): A Simple and Practical Measurement of Biological Ageing to Capture Morbidity and Mortality Risks.. Advanced science (Weinheim, Baden-Wurttemberg, Germany) 2025. https://doi.org/10.1002/advs.202501765
67. Biological age model using explainable automated CT-based cardiometabolic biomarkers for phenotypic prediction of longevity.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56741-w
68. Multimodal organ aging clocks from routine chest computed tomography.  . https://doi.org/10.64898/2026.12.10.26369992
69. Event-Proximity Organ Clocks in Humans Link Multi-organ Biology to Disease and Mortality.  . https://doi.org/10.64898/2026.11.25.26369010
70. BRIDGING THE GAP: ENHANCING THE GENERALIZABILITY OF EPIGENETIC CLOCKS THROUGH TRANSFER LEARNING.. The annals of applied statistics 2026. https://doi.org/10.1214/26-aoas2136
71. Integration of proteomic aging clocks in a phase 2a clinical trial supports simultaneous geroprotective assessment.. Nature Biotechnology 2026. https://doi.org/10.1038/s41587-026-03286-y
72. Distinct organ-specific aging patterns and cross-organ dynamics in healthy aging and chronic disease.. GeroScience . https://doi.org/10.1007/s11357-026-02693-y
73. Longitudinal multiomics reveals personalized aging trajectories.. Nature aging . https://doi.org/10.1038/s43587-026-01248-2
74. Universal Single-Cell Transcriptomic Aging Clock powered by LLMs reveals targets to slow cellular aging. Innovation in aging 2025. https://doi.org/10.1093/geroni/igaf122.4305
75. Single-cell, multi-region profiling of the macaque brain across the lifespan.. Cell . https://doi.org/10.1016/j.cell.2026.09.014
76. Brain aging and rejuvenation at single-cell resolution.. Neuron 2025. https://doi.org/10.1016/j.neuron.2024.12.007
77. Mesoscale molecular architecture of the striatum across cell types and adult aging.. Cell . https://doi.org/10.1016/j.cell.2026.10.029
78. A spatiotemporal atlas of maturation and aging of the male monkey hypothalamic-pituitary-testicular axis.. Cell stem cell . https://doi.org/10.1016/j.stem.2026.10.014
79. Spatial single-cell transcriptome-translatome co-profiling in the ageing brain.. Nature . https://doi.org/10.1038/s41586-026-11434-2
80. Precious3GPT: multimodal multi-species multi-omics multi-tissue transformer for aging research and drug discovery.. Aging . https://doi.org/10.18632/aging.206447
81. GenVinci reconstructs 3D molecular tissue scenes from histology to map senescence across aging and disease.  . https://doi.org/10.64898/2026.11.17.767412
82. Deep learning and generative artificial intelligence in aging research and healthy longevity medicine.. Aging 2025. https://doi.org/10.18632/aging.206190
83. The Evolving Landscape of Clinical Aging Clocks: From Epigenetic to Multi-Omics Integration.. Aging cell 2026. https://doi.org/10.1111/acel.70579
84. Artificial intelligence approaches in biological age prediction: current status and challenges.. British journal of biomedical science 2026. https://doi.org/10.3389/bjbs.2026.16141
85. Validation Requirements for AI-based Intervention-Evaluation in Aging and Longevity Research and Practice. Ageing Research Reviews 2024. https://doi.org/10.1016/j.arr.2024.102617
86. DNA methylation age of blood predicts all-cause mortality in later life. Genome Biology 2015. https://doi.org/10.1186/s13059-015-0584-6
87. DNA methylation-based measures of biological age: meta-analysis predicting time to death. Aging 2016. https://doi.org/10.18632/aging.101020
88. An epigenetic clock analysis of race/ethnicity, sex, and coronary heart disease. Genome Biology 2016. https://doi.org/10.1186/s13059-016-1030-0
89. HIV-1 Infection Accelerates Age According to the Epigenetic Clock. Journal of Infectious Diseases 2015. https://doi.org/10.1093/infdis/jiv277
90. The epigenetic clock is correlated with physical and cognitive fitness in the Lothian Birth Cohort 1936. International Journal of Epidemiology 2015. https://doi.org/10.1093/ije/dyu277
91. Breaking new ground on human health and well-being with epigenetic clocks: A systematic review and meta-analysis of epigenetic age acceleration associations.. Ageing research reviews 2024. https://doi.org/10.1016/j.arr.2024.102552
92. Metformin decelerates aging clock in male monkeys.. Cell 2024. https://doi.org/10.1016/j.cell.2024.08.021
93. A stem cell aging clock links biological age deviation to clinical outcome in acute myeloid leukemia. bioRxiv 2026. https://doi.org/10.64898/2026.02.12.703707
94. A blood-based epigenetic clock for intrinsic capacity predicts mortality and is associated with clinical, immunological and lifestyle factors.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00883-5
95. [dataset] transhumanist-already-exists/pansci-mouse-aging-snrna.  . https://huggingface.co/datasets/transhumanist-already-exists/pansci-mouse-aging-snrna
