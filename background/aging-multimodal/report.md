# 多模态衰老时钟与生物年龄 · 方向背景报告

证据 91 篇 · 覆盖度 0.63 · 第 14 轮 · 更新 2026-12-06 · 数字核验删句 1

## 本次变更

- 新增 [55] Event-Proximity Organ Clocks in Humans Link Multi-organ Biology to Disease and Mortality
- 新增 [71] Precious3GPT: multimodal multi-species multi-omics multi-tissue transformer for aging research and drug discovery.
- 新增 [59] Distinct organ-specific aging patterns and cross-organ dynamics in healthy aging and chronic disease.

## 摘要（TL;DR）

- Horvath 多组织预测器整合 82 个 Illumina 27K/450K 数据集、**7844 个非癌样本**，用弹性网络从 21,369 个 CpG 中选出 **353 个时钟 CpG**，在多数组织中测试误差约 **3.6 年** [1]。
- 在 Generation Scotland 队列 **18,859 人**、174 种新发疾病、10 年随访的无偏比较中，完全校正模型下 13 种时钟与 57 种疾病共 **176 个 Bonferroni 显著关联**，**GrimAge v2 和 DunedinPACE 各 72 个**，第二、三代时钟显著优于第一代 [2]。
- 跨五种组织、83 人 9–70 岁的 284 份样本比较发现，口腔与血液组织的表观年龄估计平均差**近 30 年**，多数血液时钟与口腔组织相关性低，**Skin and Blood clock** 一致性最高 [3]。
- UK Biobank **45,441 人**、2,897 个血浆蛋白的时钟经 Boruta 筛选出 **204 个蛋白**，与实际年龄 Pearson **r=0.94**，蛋白年龄差与 27 个衰老表型、全因死亡和 26 种年龄相关疾病关联 [4]。
- 基于 ARCHS4 **56,877 例**、2–114 岁多组织 RNA-seq 的混合专家模型实现 **MAE=7.58 年**，优于传统方法，肺和脑预测最佳、肝较差，但残差随年龄增大、百岁老人误差达 **±40 年** [5]。
- 表观时钟方面，技术重现性良好并不保证生物学可靠性，且调整免疫组成后可靠性进一步下降 [6]；多数时钟 CpG 不与 TFBS 重叠，说明精度未必来自转录调控机制 [7]。
- 多组学整合（如 StackAge 整合 UKB **30,376 人**的 2,923 蛋白与 251 代谢物、报告与实际年龄 Pearson **r≈0.93**，并对 2 型糖尿病、阿尔茨海默病和慢性肾病达到 **AUC 超过 0.90**）[8] 正是在单组学时钟机制解释、跨组织/跨人群泛化与干预响应性仍未决的背景下被提出，而非对单组学时钟的简单替代。
- 表观遗传时钟的迁移学习研究指出，Horvath 与 PedBE 等常用时钟在墨西哥儿童青少年目标队列中预测准确性下降，需用基于 Kriging 和 DNN 特征适配的框架校准 EPIC 850K 阵列数据，但该研究仅含 **523 份血样**，队列与年龄范围有限 [9]。
- **LongevityBench** 以 17 项任务覆盖 5 个生物数据域，评测来自 6 个开发团队的 18 个前沿 AI 系统，结论是没有单一模型主导所有任务，**组学年龄预测是最难的任务**，且与模型规模无关[10]。
- **ComputAgeBench** 以「可靠时钟应能区分健康个体与衰老加速疾病个体」为核心假设，整合 **66 个公开血液 DNA 甲基化数据集、覆盖 19 种疾病**，测试 13 个已发表表观时钟，另建 46 个数据集用于训练新时钟[11]。

## 1 背景与定义

单组学时钟的成熟并未自动回答“生物学年龄究竟是什么”。表观遗传时钟的演化脉络显示，第一代以实际年龄为训练目标、追求预测误差最小化 [1]，第二代转向以死亡、疾病、健康寿命等结局为替代终点 [12]，第三代则尝试引入因果信息与速率概念，把“损伤累积”与“适应性改变”拆成可分别追踪的分量 [13]。这一脉络的核心问题始终是**预测精度与生物学机制解释并不等价**：多数时钟 CpG 不与已知转录因子结合位点重叠，弱相关非 TFBS 位点模型的误差反而优于经典时钟 [7]；跨组织应用时口腔与血液估计可差近 30 年 [3]；时钟位点的发育轨迹高度异质且非线性，超过三分之一自出生即存在个体差异 [14]。因此，本方向所定义的“生物年龄”不是某个时钟的输出值，而是**在给定组学层、给定组织、给定队列与给定终点下可被操作化定义的估计量**，其含义随训练目标与评估口径而变。

从单组学到多模态的演化，动力来自单层信息对器官与系统异质性的覆盖不足。蛋白组时钟依托 UKB 数万人、近三千蛋白的平台迅速铺开，并分化出以死亡 [4]、健康寿命 [15]、肌肉骨骼 [16]、细胞外基质 [17] 与疾病特异 [18] 为靶标的多条支线；代谢组以 107 种非衍生代谢物构建 5 个器官 MetBAG [19]；影像侧出现 7 个 MRI 器官时钟 [20] 与基于腹部 CT 的 CTBA [21]。但**这些模态的精度数字来自不同样本量、不同测试划分与不同终点，不能横向比较高低**，多模态整合的收益目前主要体现在关联广度与风险分层，而非单一精度指标的普遍提升 [22]。跨模态连接更多依赖遗传相关与孟德尔随机化等间接证据 [20]，而非端到端的联合表征学习。

本方向的边界因此需要明确划出三条线。**第一条是“时钟”与“衰老速率”的区分**：横断面年龄差刻画的是相对同龄人的偏移，纵向增量与速率量（如 DunedinPACE 类指标在疾病预测上的优势 [2]）才是“速率”的直接估计，二者不可互换。**第二条是“预测”与“干预响应”的区分**：整合 51 项人类纵向干预研究的分析显示不同干预与不同时钟的响应差异显著，时钟面板不一致使跨研究比较困难 [23]；12 周 rentosertib 试验中六种蛋白时钟一致提示治疗组生物年龄更低，但无法单独区分抗衰老与抗纤维化效应 [24]。**第三条是“器官/细胞类型特异”与“通用”的区分**：SenePy 发现仅 58/1540 细胞类型组合的衰老标志物重叠显著 [25]，而 hUSI 主张可从 73 项研究学习通用衰老特征 [26]；两者基准对照集合不同，取向分歧本身即是该方向尚未收敛的核心问题。

单细胞与空间维度的加入，把生物年龄的分辨率从个体推进到细胞类型与微环境。sc-ImmuAging 基于 1081 名健康成人约 130 万 PBMC 建立五类免疫细胞特异时钟 [27]，scAgeClock 在 CZ CELLxGENE 超 7000 万细胞上训练门控多头注意力网络 [28]；线虫 128 种神经元类型的预测年龄从约 98h 到 177h、近 2 倍差异 [29]，直接说明**同一时序年龄下细胞生物年龄存在显著异质性**。空间图谱则揭示衰老细胞的微环境聚集：小鼠九组织空间转录组指向免疫球蛋白表达细胞聚集与 IgG 积累 [30]，人皮肤单细胞与空间数据指向光老化比时序衰老有更高衰老细胞负担 [31]。这些工作共同把“生物年龄”从标量扩展为**带组织、细胞类型与空间坐标的场**，但也带来新的定义难题：个体层面的生物年龄如何由异质的细胞层面估计聚合而来，证据清单中尚无统一方案。

评估与基准层面的演化，是本方向从“各自报告精度”走向“可比性”的关键。LongevityBench 以 17 项任务、5 个数据域评测 18 个前沿系统，结论是没有单一模型全能、**组学年龄预测是最难的任务** [10]；ComputAgeBench 以“能否区分健康与衰老加速疾病个体”为核心假设，整合 66 个血液 DNA 甲基化数据集、19 种疾病测试 13 个时钟 [11]；单细胞基准则显示冻结预训练表征时 Geneformer 在时序年龄预测上最佳，但 2000 个高变基因的平均表现更高 [32]。**基准任务设计与表征选择本身会改变模型排序**，这解释了为何不同工作报告的“最优模型”并不一致。与此同时，方法学警告常用 ML/AI 回归存在系统预测偏差并可扭曲甚至逆转下游关联 [33]，概率框架则把预测分布宽度定义为生物年龄不确定性并显示其与年龄差弱相关 [34]。Biolearn 以开源统一框架整理、协调并系统评估标志物 [35]，可视为这一标准化努力的资源侧支撑。

综合来看，本方向的边界可概括为：**以多组学、影像与功能表型为输入，以年龄或年龄相关结局为监督信号，估计可跨组织、跨队列、跨物种迁移的生物年龄及其速率，并在扰动与干预体系中检验其响应性**。其演化主线是从单层预测精度竞争，转向多模态整合、细胞与空间分辨率、以及基准与不确定性口径的统一；其核心未决问题集中在三处——机制解释与预测精度的脱钩 [7]、跨队列与跨组织泛化的系统性证据仍集中于少数大型生物 bank [20] [22]、以及干预响应性缺乏跨时钟可比的口径 [23]。类器官、扰动与 cell painting 体系目前提供的证据仍以单一读出维度的筛选为主 [36] [37]，尚未与人群时钟形成闭环验证，这正是该方向定义中“扰动体系中的衰老建模”尚待填充的部分。

## 2 方法学


### 2.1 单组学衰老时钟（表观 / 蛋白 / 转录）

表观遗传时钟是单组学衰老时钟中发展最成熟的一支。Horvath 多组织预测器整合 82 个 Illumina 27K/450K 数据集、**7844 个非癌样本**，用弹性网络从 21,369 个 CpG 中选出 **353 个时钟 CpG**，在多数组织中测试误差约 **3.6 年**，并显示早衰症不符合正常衰老、iPS 重编程可将时钟重置为 0 [1]。该工作确立了跨组织 DNAm 年龄预测的基本范式，其局限在于仅使用两平台共有的 21,369 个 CpG、训练数据异质且排除癌症组织 [1]。后续综述亦以 353 CpG 的 Horvath 时钟为参照，指出时钟 CpG 邻近 Hox、polycomb 等发育基因，并据此讨论发育程序在生命后期持续作用而变得有害的可能机制 [38]。

第二代时钟的转折点在于不再以实际年龄为唯一替代终点。DNAm PhenoAge 用包含临床表型年龄的复合指标替代实际年龄，通过两步流程筛选 CpG，报告其在全因死亡、癌症、健康寿命、身体功能和阿尔茨海默病预测上显著优于既往指标，并关联炎症、干扰素及线粒体等通路 [12]。但该研究基于全血开发，摘要未给出样本规模、验证队列和误差指标 [12]。因果方向的尝试则来自表观全基因组孟德尔随机化：现有表观时钟与年龄相关差异甲基化均未在这些因果 CpG 上富集，据此构建的 **DamAge** 追踪损伤性甲基化变化、与死亡等不良结局相关，**AdaptAge** 追踪适应性变化、与有益适应相关，两者对短期干预敏感 [13]；其限制是因果 CpG 功能验证有限且依赖 MR 假设 [13]。

时钟之间的横向比较开始给出较明确的代际差异。在 Generation Scotland 队列 **18,859 人**、174 种新发疾病、10 年随访的无偏比较中，完全校正模型下 13 种时钟与 57 种疾病共 **176 个 Bonferroni 显著关联**，**GrimAge v2 和 DunedinPACE 各 72 个**，第二、三代时钟显著优于第一代，后者在疾病场景应用有限 [2]。该研究以欧洲裔为主、为观察性设计，且部分时钟与协变量信息重叠 [2]。LinAge2 的评测则显示，以生存和功能衰老训练的时钟优于以实际年龄训练者：LinAge2 预测死亡 **AUC=0.8684**，优于 PhenoAge Clinical 的 0.8479 和 ChronAge 的 0.8288；20 年死亡 **AUC=0.8440**，优于 PhenoAge DNAm 的 0.7859 和 GrimAge2 的 0.8233，但部分对比未达统计显著 [39]。

可解释性与构建粒度的改进是另一条线索。PathwayAge 放弃孤立 CpG，改在 GO/KEGG 通路水平捕捉协同甲基化变化，在多队列和疾病组织中验证，报告强预测与泛化性，并识别神经退行、免疫失调、代谢病相关通路，相对 Horvath、Hannum、PhenoAge、GrimAge 等提升了机制解释力 [40]；其解释仍受组织特异性和队列差异限制 [40]。TFMethyl Clock 的工作则对“时钟准确性来自转录因子结合动态”提出反证：多数时钟 CpG 并不与已知 TFBS 重叠，而弱相关非 TFBS CpG 模型 **MdAE=3.77 年**，优于 Horvath1 的 5.95 年、接近 PhenoAge 的 3.79 年，移除 88,007 个 CpG 后误差才达随机水平 [7]。这说明预测精度与生物学机制解释并不等同，多数时钟 CpG 的生物学信息仍有限 [7]。

表观时钟的适用边界在跨组织和生命早期研究中被具体化。跨五种组织、83 人 9–70 岁的 284 份样本比较发现，口腔与血液组织的表观年龄估计平均差**近 30 年**，多数血液时钟与口腔组织相关性低，**Skin and Blood clock** 一致性最高 [3]；该研究样本量有限、组织类型和年龄范围受限 [3]。对时钟位点发育动态的纵向分析显示，其轨迹高度异质且非线性，**超过三分之一**的位点自出生即存在个体差异、高于非时钟位点，且出生变异与遗传和产前暴露相关，支持表观遗传衰老的早期起源假说 [14]。此外，犬的 1640 份甲基化组时钟可预测死亡率、生命早期表观遗传衰老最快，大体型和雄性犬寿命更短且分子衰老加速，体型相关变化集中于转座子元件、性别相关变化集中于 X 染色体 [41]，提示表观时钟的可迁移性已扩展到非人哺乳动物。

可靠性问题对上述预测价值构成直接约束。干预响应性方面，整合 **51 项**人类纵向干预研究、统一计算 16 种时钟与 94 种额外 DNAm 标志物的分析发现，不同干预与时钟的响应差异显著，并建立了可跨研究比较的响应性框架 [23]；其障碍在于文献碎片化、时钟面板不一致，部分研究未计算全部时钟 [23]。面向特定结局的时钟亦在扩展：基于 INSPIRE-T 933 人 EPIC 甲基化、弹性网筛选 **91 个 CpG** 的内在能力时钟在 FHS 中验证，可预测死亡并关联临床、免疫和生活方式因素 [42]；SARDINE 则提出仅用 EWAS 汇总统计、时钟权重和参考甲基化协方差即可估计时钟与表型关联，在 **15,677 人**、38 种表观标志物和 4 种表型上复现个体水平估计并揭示关联异质性 [43]。

蛋白质组时钟依托大规模血浆蛋白平台迅速铺开。UK Biobank **45,441 人**、2,897 个血浆蛋白的时钟经 Boruta 筛选出 **204 个蛋白**，与实际年龄 Pearson **r=0.94**，蛋白年龄差与 27 个衰老表型、全因死亡和 26 种年龄相关疾病关联，并在 CKB 3,977 人和 FinnGen 1,990 人中独立验证 [4]；其发现主要基于 UKB，外部样本较小或病例少，观察性关联不能证明因果 [4]。同样基于 UKB 的 PAC 使用 Olink 2,923 蛋白、**53,021 名** 39–70 岁参与者，以 LASSO 预测全因死亡，随访超 10 年，年龄偏差与死亡及多种年龄相关疾病显著关联 [44]；训练仅限 UKB、平台单一、外部验证有限 [44]。器官层面，基于 UKB **43,616 人**与 Olink 2,916 蛋白构建的整体及十个器官时钟在中国 3,977 人和美国 800 人队列中验证（跨队列 **r=0.98 和 0.93**），加速的器官衰老在临床与遗传风险因素之外预测疾病发生、进展和死亡，其中脑衰老与死亡关联最强 [45]；部分器官可用蛋白少，因果机制仍有限 [45]。

蛋白组时钟的分化体现在结局定义与构建策略上。HPS 以健康寿命而非死亡为靶标，用 Olink 2,920 蛋白、**53,018 人**、随访 13.5 年建模，在 43,119 名基线健康者中 **12,427 人（28.8%）**发生健康寿命终点事件，较低 HPS 与更高死亡风险和慢性阻塞性肺病等年龄相关疾病相关 [15]；该队列以欧洲裔为主、健康寿命定义尚无共识、外部验证有限 [15]。MSKAge 与 MSKAgeMort 从转录组富集、功能注释和文献构建 39 个肌肉骨骼相关蛋白池，在 **21,070 名** UKB 参与者中开发，MSKAge 相关 r 女性 0.62、男性 0.56，MSKAgeMort 相关 r 女性 0.93、男性 0.88，其加速指标可预测死亡、肌肉骨骼病和年龄相关病 [16]。ECM 时钟仅用 **14 个血浆蛋白**，发现 ECM 蛋白随龄呈 U 型轨迹、最低点约 40–50 岁，时钟可预测年龄并区分健康与疾病 [17]；但 Robbins 队列最老仅 66 岁、U 型轨迹较弱、蛋白轨迹异质性大 [17]。疾病特异的蛋白时钟则针对 31 种年龄相关疾病提取蛋白复合评分，在 **44,526 名** UKB 参与者中疾病年龄差可将同龄人 10 年发病率区分达 **20 倍**，每增加 1 年差距使 2 型糖尿病风险升高 **24%**、慢性肾病 **21%**，阿尔茨海默病风险亦升高 [18]。纵向数据方面，KORA 队列基于最多三个时间点、**9105 样本、4100 人、25–88 岁**的 LC-MS 血浆蛋白组构建时钟与年龄加速指标，发现其与生活方式和临床风险因素相关，心血管代谢暴露共享蛋白特征而吸烟和体力活动具独特特征，个体内血脂异常和肾功能受损与年龄加速增加相关 [46]。

转录组时钟的精度提升与不确定性刻画同步推进。基于 ARCHS4 **56,877 例**、2–114 岁多组织 RNA-seq 的混合专家模型实现 **MAE=7.58 年**，优于传统方法，肺和脑预测最佳、肝较差，FOSB 重要性 1.00、C4B_2 为 0.95、PAX8-AS1 为 0.85、MT-RNR2 为 0.64、GFAP 为 0.53，但残差随年龄增大、百岁老人误差达 **±40 年** [5]。K-Dense 多智能体系统在 ARCHS4 **57,584 样本、28 组织、1,039 队列、1–114 岁**上报告 **R²=0.854、MAE=4.26 年**，并提供校准置信区间、标记过渡期与极端年龄预测，识别 CDKN2A/p16、AMPD3、MIR29B2CHG、SEPTIN3 等阶段标志物及 85 个重叠窗口中基因重要性的波状变化 [47]。DeepQA 针对“仅在健康者训练、却在健康与非健康者上推断”的固有偏倚，用混合专家与 Hinge-MAE 损失在 MCATS **3060 样本、31 数据集**上训练，报告在健康和非健康受试者上均显著优于现有方法 [48]；其非健康样本的生物年龄缺乏金标准 [48]。Pasta 以“年龄偏移”学习框架构建跨组织、跨平台（bulk 与单细胞 RNA-Seq、微阵列）及跨物种时钟，报告优于 MultiTIMER 和 tAge，可区分衰老、静息与干细胞状态，分层肿瘤分级和生存，p53 相关基因贡献显著 [49]；其限制为转录组噪声与批次效应、跨平台泛化仍受限 [49]。小鼠层面，基于肝脏 RNA-seq 的 LivAge 在早衰综合征中显示转录组年龄增加，并可评估 Snell Dwarf、Ames Dwarf、GHR 缺陷及热量限制等干预 [50]，但仅基于肝脏组织、验证范围有限 [50]。

值得注意的争议在于单组学时钟的“生物学年龄”含义是否被高估。表观时钟方面，技术重现性良好并不保证生物学可靠性，且调整免疫组成后可靠性进一步下降 [6]；多数时钟 CpG 不与 TFBS 重叠，说明精度未必来自转录调控机制 [7]；跨组织应用时口腔与血液估计可差近 30 年 [3]。蛋白与转录组时钟则普遍受限于平台单一、队列以欧洲裔为主、外部验证样本较小或病例少 [4] [44] [15]，转录组时钟在极端年龄的误差可达 ±40 年 [5]。这些证据共同表明，单组学时钟在预测年龄和部分结局上已相当精确，但其机制解释、跨组织/跨人群泛化与干预响应性仍是未决问题；多组学整合（如 StackAge 整合 UKB **30,376 人**的 2,923 蛋白与 251 代谢物、报告与实际年龄 Pearson **r≈0.93**，并对 2 型糖尿病、阿尔茨海默病和慢性肾病达到 **AUC 超过 0.90**）[8] 正是在这一背景下被提出，而非对单组学时钟的简单替代。

### 2.2 多模态整合与跨队列泛化

多模态整合的起点是同一队列内不同组学层面的器官时钟并置。UK Biobank 血浆蛋白质组研究用 **2,916 个蛋白**在 44,498 人中训练出 11 个器官年龄模型，脑、动脉和整体年龄对传统年龄的预测 r² 达 **0.97**，器官年龄差与心衰、COPD 等未来发病及死亡相关 [51]。同一数据体系下另一项工作用 2,448 个血浆蛋白在 43,498 人中构建 11 个 ProtBAG，并与 9 个表型年龄差时钟整合，报告跨器官特征可提升系统性疾病类别和全因死亡预测，同时强调年龄偏倚校正与器官蛋白特异性是方法学前提 [22]。代谢组层面则用 107 种非衍生代谢物在 274,247 人中构建 5 个 MetBAG，独立测试集 Pearson r 为 **0.25<r<0.42**，关联 525 个疾病终点 [19]；影像层面，7 个 MRIBAG 在留出测试中 r 为 **0.23–0.77**、MAE 约 5 年，并关联 2,923 个蛋白与 327 个代谢物 [20]。这些数字来自不同组学、不同样本量与不同测试划分，不能横向比高低，只能说明各模态内部预测精度差异较大。

跨模态连接主要靠遗传与分子关联而非直接拼接模型。MRIBAG 工作通过 GWAS 识别 **53 个 MRIBAG-locus 对**，并用遗传相关与孟德尔随机化连接蛋白、代谢物与器官年龄 [20]；ProtBAG 工作同样以遗传重叠和因果关联整合表型与蛋白时钟 [22]。中国人群的 mCAS 队列（2,019 名 18–91 岁个体）走的是三层级路线：核心能力时钟、多模态时钟与器官相关时钟，并报告血浆蛋白时钟可代理系统生理能力、凝血因子年龄依赖积累驱动多器官衰老和炎症 [52]。OMICmAge 则把电子病历衍生的 EMRAge 扩展到 DNA 甲基化与多组学，在 MGB 约 31,000 人开发，并在 All of Us 10,769 人、TruDiagnostic 14,213 人、Generation Scotland 18,672 人等独立队列验证 [53]。这些工作共同显示整合的收益体现在关联广度与风险分层，而非单一精度指标的普遍提升。

泛化问题在跨队列迁移时最突出。表观遗传时钟的迁移学习研究指出，Horvath 与 PedBE 等常用时钟在墨西哥儿童青少年目标队列中预测准确性下降，需用基于 Kriging 和 DNN 特征适配的框架校准 EPIC 850K 阵列数据，但该研究仅含 **523 份血样**，队列与年龄范围有限 [9]。MRIBAG 作者亦报告腹部 MRI 特征共线性导致泛化较差、脑模型在外部队列存在域偏移 [20]；ProtBAG 工作则把训练数据的病理构成视为影响泛化与可解释性的因素 [22]。相对轻量的 GOLD BioAge 用 Gompertz 风险函数构建线性模型，并在 CHARLS、CLHLS、RuLAS 三个中国队列验证有效，提示降低模型复杂度可能是跨人群推广的一条路径，但其依赖常规临床标志物，可能遗漏分子层面机制 [54]。

评估口径本身也在分化。CT 衍生的 CTBA 模型在 123,281 名成人中报告 IPA 为 **29.2**、对照人口学模型 21.7（p<0.001），10 年 AUC 为 0.880，但队列 92% 为白人、属回顾性设计 [21]。EPOCH 框架改以器官与组学特异的影像、蛋白组、代谢组特征学习个体对未来发病与死亡的邻近程度，报告死亡率 EPOCH 时钟在预测系统性疾病终点上优于传统生物学年龄时钟 [55]。概率框架则把预测年龄分布的宽度定义为生物年龄不确定性（BAU），在超过 45 万名 UK Biobank 参与者中显示 BAU 与 BAG 弱相关、随分子间年龄信号不一致而增加 [34]。与之呼应，方法学工作警告常用 ML/AI 回归存在系统预测偏差并可扭曲甚至逆转下游关联，例如产生“预测脑龄越大认知越好”式虚假结果，约束优化可改善校准 [33]。这些结果说明跨队列比较前必须先统一偏差校正与不确定性报告口径。

应用侧的证据把泛化问题推到干预与临床场景。12 周 rentosertib 2a 期试验中，六种蛋白质组时钟（ProtAge、OrganAgemortality、OrganAgechrono、PAC、ipfP3GPT、PAOPAC）一致预测治疗组生物年龄更低，但作者承认蛋白质组时钟无法单独区分衰老与疾病特异效应，需借助通路分析 [24]。ClockBase Agent 整合 40 余种时钟再分析 43,602 个干预-对照比较，发现超 500 种干预显著降低生物年龄，同时报告更多干预加速而非延缓衰老、疾病状态多加速生物年龄 [56]。AURORA 生成式多模态框架则从时钟驱动的干预筛选中预测 Neisseria flavescens 为顶级候选，并用线虫实验验证活菌延长寿命和健康寿命 [57]。这些结果依赖已有时钟的预测，跨平台、跨物种的外推仍需独立验证。

队列与人群层面的异质性构成另一类争议。以色列 10K 项目在 10,000 名 40–70 岁健康人中构建多生理系统 BA 评分，报告男女衰老模式不同、高 BA 与年龄相关疾病患病率升高相关，但队列主要来自以色列，性别与人群外推性待验证 [58]。UK Biobank 的 78 项生物标志物分析显示，心血管、肺和代谢系统以标志物表达水平改变为主，肾脏、免疫、肝脏和肌肉骨骼系统则以协方差结构改变更明显 [59]，提示“器官年龄”在不同系统的可测性并不对等。纵向多组学刻画个体化衰老轨迹的方向已被提出，但现有摘要未提供方法、样本量与结果，暂无法纳入比较 [60]。总体而言，多模态整合已从单器官蛋白时钟扩展到蛋白、代谢、影像、电子病历与微生物的多层框架，但跨队列泛化的证据仍集中在少数大型生物 bank，外部验证、偏差校正与终点定义尚未统一。

### 2.3 单细胞与空间衰老图谱

单细胞衰老时钟把“生物年龄”从组织或个体层面推进到细胞类型层面。sc-ImmuAging 基于 **1081 名 18–97 岁健康欧洲人** PBMC 的约 **130 万细胞**，用 LASSO、随机森林和 PointNet 为五类免疫细胞分别建模，内部与外部验证均优于对照，并揭示 COVID-19 感染后单核细胞与 BCG 接种后 CD8+T 细胞的年龄改变异质性 [27]。scAgeClock 则用门控多头注意力网络，在 CZ CELLxGENE 超 **7000 万细胞**上训练，与偏最小二乘、弹性网等基线相比精度更高 [28]。另一条路线把单细胞转录组转成“细胞句子”微调预训练大语言模型，在数百万细胞上训练，报告单细胞分辨率年龄预测的最先进精度，并可提名调控后降低转录年龄的候选靶点 [61]。三者数据规模与建模思路不同，不宜直接比较精度高低；共同限制是外部验证有限、组织覆盖偏血液。

在神经元层面，衰老时钟被用于解释为何不同细胞类型对退化易感程度不同。对线虫 **128 种神经元类型**应用 BitAge 与 Stochastic Clock，预测年龄从约 **98h 到 177h**，近 **2 倍**差异，两时钟相关 Pearson **0.65**（P=5.5×10−17）；较老神经元更易早期退化，翻译被指为驱动因素，丁香酸和 vanoxerine 可防止神经退化 [29]。这提示同一 chronological age 下细胞生物年龄存在显著异质性，但结论主要基于线虫，人类相关性仍需验证。

空间维度上，小鼠九组织的空间转录组显示衰老敏感斑点与组织结构熵升高共定位，免疫球蛋白表达细胞聚集是其微环境特征，**IgG** 在雄性与雌性小鼠及人组织中积累，靶向降低 IgG 可缓解小鼠多组织衰老 [30]。人皮肤的单细胞与空间转录组则给出不同侧重：光老化比时序衰老有更高衰老细胞负担，SenSkin™ 在光老化、时序衰老和 CDKN1A+ 细胞中升高，衰老黑素细胞黑色素合成升高、衰老网状真皮成纤维细胞胶原与弹性纤维合成下降 [31]。两项工作都强调衰老细胞的微环境聚集，但一个以 IgG 为可干预轴，一个以皮肤特异基因集为度量，尚未互相验证。

细胞衰老评分工具本身存在方法学分歧。SenePy 用 **72 个小鼠和 64 个人类**加权单细胞转录组 signature 构建评分平台，发现仅 **58/1540** 细胞类型组合的标志物重叠显著，已知标志物高度细胞类型特异，通用 signature 会被异质性掩盖 [25]。hUSI 则从 **73 项**公开 RNA-seq 研究学习通用衰老特征，在 bulk 和单细胞多种条件下优于 **31 种**方法 [26]。一个强调细胞类型特异、一个强调通用性，二者对“是否存在通用衰老特征”的取向不同，且各自基准测试的对照集合不同，不能据此判定谁更优。综述亦指出缺乏特异性标志物、衰老细胞稀少且异质动态，是多组学识别衰老细胞的核心障碍 [62]。

多组学图谱正在把衰老从转录层扩展到染色质与空间层。人骨骼肌单核 RNA+ATAC 构建了首个衰老人肌衰老细胞图谱，解析 SASP 异质性与动态，并提出 Maraviroc 作为肌少症衰老治疗候选 [63]。小鼠乳腺 scRNA-seq 与 snATAC-seq 比较 **3 月龄与 18 月龄**，发现上皮 AV/HS 减少、肌上皮增加，免疫髓系/浆细胞/记忆 T 增加、naive T 减少，成纤维细胞增加，并呈现衰老与癌症相关表观/转录特征 [64]。人内皮图谱 HAECA 整合 **12 种组织、超 37.5 万个**内皮细胞，报告静脉内皮血管生成基因下降及细胞外基质和机械转导基因广泛改变 [65]。这些图谱覆盖组织不同、物种不同，结论应视为各自队列内的观察。

跨器官、跨脑区的资源型图谱提供了规模基础，但多数尚未报告统一的分析结论。小鼠衰老单核转录组图谱覆盖 **13 个器官、5 个年龄段、雌雄两性**，共 **93 只小鼠、20,317,820 个细胞核**，默认核心集含 32 只野生型小鼠、11 个器官 [https://huggingface.co/datasets/transhumanist-already-exists/pansci-mouse-aging-snrna]。恒河猴脑图谱覆盖 **11 个脑区、55 只 0.5–21 岁**动物、**530 万细胞**，识别衰老耗竭的脆弱神经元群体及仅在单细胞分辨率可见的胶质细胞变化，特征与阿尔茨海默病重叠 [66]。纹状体 Slide-tags 单核空间转录组分析 **19 例**供体、**110 万细胞**，揭示纹状体分为六个区并由不同棘状投射神经元群体界定 [67]；食蟹猴下丘脑-垂体-睾丸轴时空图谱则刻画 KNDy 神经元在静息样与兴奋样状态间转换并发生空间重排 [68]。这些资源的价值在于覆盖尺度与空间定位，但其衰老相关结论多停留在描述层面。

综述层面对脑衰老的总结强调，单细胞组学可从细胞类型中心视角刻画年龄相关变化与细胞互作，并用于无偏评估年轻化干预，但样本、批次和因果推断仍是限制 [69]。这与上述图谱和时钟工作的共同短板一致：横断面观察多、干预验证少，跨物种与跨队列的可迁移性尚未系统检验。

### 2.4 衰老生物学基准与基础模型

衰老生物学正从单一模态的专用时钟走向标准化基准与基础模型并存的格局。**LongevityBench** 以 17 项任务覆盖 5 个生物数据域，评测来自 6 个开发团队的 18 个前沿 AI 系统，结论是没有单一模型主导所有任务，**组学年龄预测是最难的任务**，且与模型规模无关[10]。与之呼应，Longevity-LLM v0.1 将 Qwen3-14B 在 DNA 甲基化、蛋白质组、临床生物标志物和 RNA 表达上微调，强化微调后表观年龄预测 **MAE 为 4.34 年**，超过 Horvath 多组织时钟，蛋白质组谱生成显著优于所有前沿 LLM[70]。两项工作共同指向一个争议点：专用中小模型能否替代通用大模型——前者报告 **0.6B–9B 的 Longevity-LLM 匹配或超过更大前沿系统**[10]，后者则定位为初期阶段性报告、模型规模有限[70]。

表观遗传时钟的标准化评测已有专门框架。**ComputAgeBench** 以「可靠时钟应能区分健康个体与衰老加速疾病个体」为核心假设，整合 **66 个公开血液 DNA 甲基化数据集、覆盖 19 种疾病**，测试 13 个已发表表观时钟，另建 46 个数据集用于训练新时钟[11]。其局限在于仅基于血液 DNA 甲基化、未覆盖其他模态，且未提供具体模型性能数值[11]。单细胞层面的基准则评估 10 个通用单细胞基础模型、3 个衰老专用模型及传统方法，覆盖 5 个生物学问题、**超过 250 万单细胞转录组**；冻结预训练表征时 Geneformer 在时序年龄预测和年龄伪时间一致性上最佳，但 **2000 个高变基因的平均表现更高**，多个模型在三种疾病背景中捕捉到正向分子年龄偏移[32]。这与组学年龄预测「最难」的判断形成对照：基准任务设计与表征选择本身会改变模型排序。

多模态与多物种基础模型是另一条主线。**Precious3GPT（P3GPT）** 融合文本、表格和知识图谱表征，为多模态多物种多组学多组织 Transformer，支持年龄预测、靶点发现、样本分类、药物敏感性预测及组学响应复现[71]。**GenVinci** 依托 ImageOmicsNet-300M 语料库（3 亿单细胞与空间转录组谱、2490 万 H&E 预测虚拟空间转录组谱、4623 张 H&E 切片，其中 1782 张来自衰老小鼠器官、人皮肤连续切片跨 50 年），从常规 2D 组织学重建 3D 组织场景并零样本预测空间基因表达以映射衰老[72]。这些工作报告的是任务覆盖与能力，而非统一基准下的横向性能，因而难以与 LongevityBench 的排名直接比较。

综述性证据则更多落在方法学与验证要求上。有综述梳理 2016–2024 年间 **125 篇同行评审研究**，总结 CNN、RNN、GAN、LLM 和扩散模型在衰老时钟、合成数据生成、药物发现和多模态健康评估中的应用，但属叙述性综述、缺乏定量荟萃分析[73]。另有工作主张表观时钟在预测生物年龄和健康表型上最准确，并将生物年龄预测器与人类数字孪生结合，同时指出数据整合、隐私、互操作性和纵向建模的限制[74]；系统综述则把数据异质性、泛化性有限、可解释性不足和临床转化障碍列为主要挑战[75]。在干预评估侧，有观点文章要求 AI 评估做到正确、有用、全面、可解释并考虑因果、跨学科、标准、纵向数据和已知衰老生物学，建议 LLM 结合知识图谱与检索增强生成并开展基准测试，但未提供具体实验验证或定量结果[76]。多组学临床时钟综述认为 AI 集成学习与深度学习推动了准确性、可解释性和泛化性进展，然全文不可得、无法提取定量性能[77]。

### 2.5 类器官、扰动与 Cell Painting 衰老建模

在细胞衰老建模的扰动侧，转录组年龄预测器与过表达筛选已被用于寻找能逆转衰老表型的因子：研究构建了**人成纤维细胞的可解释转录组年龄预测器**，并据此开展cDNA过表达筛选，鉴定出RNA加工与剪接因子**SRSF1**，其诱导可产生强烈的年轻化转录特征且不丧失细胞身份，体外实验显示可恢复年轻表型[36]。该工作以预测器输出的年龄作为筛选基准，但证据仅限体外成纤维细胞模型，样本规模与体内验证均未提及[36]。

成像侧的方法学基础来自Cell Painting：这一2013年提出的显微细胞标记assay旨在捕获细胞状态并优化图像型profiling，十年来其协议、特征提取、质控与批次校正持续改进，已用于机制、毒性及多组学整合等应用[37]。不过该证据为综述，未提供统一定量基准，其结论依赖公开数据集与计算实验技术进展[37]；与上述转录组筛选相比，两者分处成像与转录组两种读出维度，证据中并无在同一研究内对二者衰老预测或重编程效果的直接对照。

### 2.6 跨物种与跨组织衰老标志（脂质组等）

跨物种、多组织脂质组学比较显示，**脂酰链延长**是小鼠、线虫、果蝇和人类衰老的保守标志；人类心脏病进展中也出现类似的脂质延长，而饮食限制可缩短小鼠心脏脂质 [78]。该研究将衰老的脂质组变化概括为**向长链脂质转变并伴随短链脂质耗竭的比值性重塑**，而非单一脂质分子的增减 [78]。

在机制层面，该工作鉴定出脂质重塑因子 **Plb1** 参与调控上述脂质重塑过程 [78]。上述证据来自同一项跨物种多组织脂质组学研究，其内部对照为饮食限制小鼠心脏脂质的比较，尚不涉及不同物种间脂质链长数值的直接比较 [78]。

## 3 数据与资源

在衰老标志物的跨人群验证方面，**Biolearn** 提供了开源统一框架，用于衰老标志物的整理、协调与系统评估，覆盖多公开数据集与多种标志物，输出标准化格式并评估性能、稳健性和泛化性，且框架可复现、代码开放 [35]。其局限在于依赖已有公开数据，临床验证仍待推进 [35]。面向免疫衰老，**Immunosenescence Inventory** 整合单细胞转录组、bulk转录组、表观组及TCR/BCR等多物种数据，提供知识 curation、多模态数据集与工具，包括免疫细胞识别和**免疫时钟**计算，用于评估生物年龄、预测年龄相关疾病和干预影响 [79]；该数据库以 ImmPort、InnateDB、Aging Atlas 等既有数据库为参照，开放获取，但未提供统一预测性能基准，单细胞免疫衰老覆盖仍有限 [79]。

跨物种资源方面，**LACA** 整合 **134 个物种**的单细胞转录组数据及最大寿命信息，包含超 **1.48 亿细胞**和 **190 个注释细胞类型**，并提供长寿基因比较、基因-寿命相关性和细胞-寿命相关性等跨物种分析工具，用于解读进化与寿命相关机制 [80]。与前述以人群标志物评估或免疫多组学整合为目标的资源不同，LACA 的定位是跨物种单细胞比较；三者分别侧重标志物评估框架、免疫衰老多模态数据库与跨物种细胞图谱，在数据模态、物种范围和是否提供统一性能基准上存在差异，证据间未见直接冲突 [35][79][80]。

## 4 应用与结果

在血液DNA甲基化时钟的死亡预测方向上，多项队列研究提供了较为一致的证据。四个老年人纵向队列的荟萃分析显示，**Δage每高5年死亡风险增加21%**，校正健康、生活方式和APOE后仍增加16%，且Δage遗传度为0.43 [81]。随后扩展至13个队列、13,089人（2,734例死亡）的荟萃分析比较了Horvath 353 CpG与Hannum 71 CpG时钟，表观年龄与chronological age相关系数为0.65–0.89，年龄加速与全因死亡风险增加相关，且血液细胞组成相关指标可提升预测 [82]。不过，Lothian Birth Cohort 1936（70岁n=920、73岁n=299、76岁n=273）的结果显示，表观年龄加速与70岁步行速度、握力、肺功能和认知的横断面相关，却**不预测70至76岁间的功能下降** [83]，提示时钟与死亡风险的关联未必等同于对功能衰退轨迹的预测能力。

在人群差异与疾病状态方面，353 CpG时钟的多组织分析发现表观年龄加速存在种族和性别差异，并与冠心病及相关风险因素相关 [84]；HIV感染者相比未感染对照在血液和脑组织均表现出显著增加的表观年龄加速 [85]。系统综述则汇总299篇文献、1050个EAA-因素关联和53种甲基化时钟，随机效应荟萃分析发现若干EAA与生理、认知、社会和环境因素存在显著汇总关联，并建立四级分类与TEAPEE数据库 [86]；该综述同时指出研究异质性大、部分关联证据有限、因果方向不明确，这与上述单队列纵向结果的不一致相互呼应。

干预与器官层面的应用进一步拓展了衰老时钟的用途。40个月二甲双胍干预雄性食蟹猴的研究构建了多组织转录组、DNA甲基化、血浆蛋白和代谢组的猴衰老时钟，发现**脑衰老约回退6年**，并伴脑结构保护与认知增强，部分由Nrf2激活介导 [87]。异时心脏移植的多组学分析显示，移植心脏的生物年龄快速同化受体年龄而非保留供体年龄，且该效应**仅限移植物，不影响受体全身生物年龄** [88]。此外，一项仅有标题与抽取字段的干细胞衰老时钟研究提出生物学年龄偏差与急性髓系白血病临床结局相关，但未给出具体数值与验证细节 [89]。

## 5 评测、可复现性与争议

（本节暂无入库证据）

## 6 空白与趋势

现有证据在「空白与趋势」上呈现三条彼此不完全重合的主线，且每条主线的空白点都可从清单内部定位。

1. **跨模态、跨队列的泛化仍是最大空白，现有整合多停在关联层而非统一预测层。** 多器官蛋白时钟在 UKB 43,616 人与中国 3,977 人、美国 800 人队列中报告跨队列 r=0.98 和 0.93 [45]，但 MRIBAG 作者自陈腹部 MRI 特征共线性导致泛化较差、脑模型在外部队列存在域偏移 [20]，ProtBAG 工作亦把训练数据病理构成视为影响泛化与可解释性的因素 [22]。表观时钟迁移学习研究仅含 523 份血样、队列与年龄范围有限 [9]。**趋势是从单模态时钟转向多器官多组学框架，但真正的前瞻性跨人群验证仍集中在少数大型生物 bank。** 没人做的方向：在非欧洲裔、非生物 bank 来源的常规临床队列上，系统比较蛋白、代谢、影像、甲基化四类时钟的迁移损失，并给出可复用的域适应流程。

2. **评估口径尚未统一，偏差校正与不确定性报告正在成为独立的方法学议题。** 常用 ML/AI 衰老时钟存在系统预测偏差并可扭曲甚至逆转下游关联，约束优化可改善校准 [33]；概率框架把预测年龄分布宽度定义为生物年龄不确定性，在超过 45 万名 UKB 参与者中显示 BAU 与 BAG 弱相关 [34]；Biolearn 提供统一整理、协调与评估框架，但依赖已有公开数据、临床验证仍待推进 [35]。**趋势是基准化与不确定性量化并行，但两者尚未合并为同一套报告规范。** 没人做的方向：把偏差校正、置信区间与终点定义打包成跨模态时钟的强制报告清单，并在同一批公开数据上做多时钟复算。

3. **单细胞与空间层面的衰老建模已从「打分」走向「图谱＋时钟」，但细胞类型特异与通用特征的取向分歧未解。** SenePy 发现仅 58/1540 细胞类型组合的标志物重叠显著、已知标志物高度细胞类型特异 [25]，hUSI 则从 73 项研究学习通用衰老特征并在 bulk 与单细胞多种条件下优于 31 种方法 [26]；sc-ImmuAging 基于 1081 名健康成人约 130 万细胞建立五类免疫细胞时钟 [27]，scAgeClock 在 CZ CELLxGENE 超 7000 万细胞上训练 [28]。**趋势是单细胞时钟与细胞衰老评分工具同时扩张，但二者基准对照集合不同、结论不可直接比较。** 没人做的方向：在同一单细胞数据上同时评测「细胞类型特异时钟」与「通用衰老 signature」，并检验二者对同一扰动（如重编程或 senolytic）的响应是否一致。

4. **扰动与类器官体系中的衰老建模刚起步，读出维度之间缺乏同一研究内的直接对照。** 人成纤维细胞可解释转录组年龄预测器驱动的 cDNA 过表达筛选鉴定出 SRSF1，可产生强烈年轻化转录特征且不丧失细胞身份，但证据仅限体外成纤维细胞模型 [36]；Cell Painting 的方法学综述覆盖协议、特征提取、质控与批次校正，但未提供统一定量基准 [37]。**趋势是把时钟输出当作扰动筛选的读出，但成像与转录组两种读出从未在同一研究内被直接对照。** 没人做的方向：在类器官或 cell painting 体系中，用同一批扰动同时测量转录组年龄、成像表型年龄与细胞衰老评分，检验三种读出的收敛效度。

5. **基础模型与基准的出现改变了「谁更强」的提问方式，但任务设计与表征选择本身会改变排序。** LongevityBench 以 17 项任务覆盖 5 个数据域、评测 18 个前沿系统，结论是没有单一模型主导、组学年龄预测最难，且 0.6B–9B 的 Longevity-LLM 可匹配或超过更大通用模型 [10]；单细胞基准则显示冻结预训练表征时 Geneformer 在时序年龄预测上最佳，但 2000 个高变基因的平均表现更高 [32]。**趋势是专用中小模型与通用大模型并存，基准结论高度依赖任务与表征设定。** 没人做的方向：建立跨模态统一排行榜，把表观、蛋白、转录、影像、单细胞时钟放在同一终点（死亡与年龄相关疾病）下评测，而非各自报告年龄预测误差。

6. **纵向与干预响应性证据稀缺，是时钟从「关联」走向「因果/可用」的关键缺口。** 整合 51 项人类纵向干预研究、统一计算 16 种时钟的分析发现不同干预与时钟的响应差异显著，但文献碎片化、时钟面板不一致 [23]；12 周 rentosertib 试验中六种蛋白质组时钟一致预测治疗组生物年龄更低，但无法单独区分衰老与疾病特异效应 [24]；ClockBase Agent 再分析 43,602 个干预-对照比较，报告更多干预加速而非延缓衰老 [56]。**趋势是把衰老终点纳入疾病临床试验，但干预响应性的跨时钟一致性尚未系统检验。** 没人做的方向：在同一干预队列中并行计算多模态时钟，报告「时钟间响应一致性」作为独立终点，而非只报告单一钟的均值变化。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 单组学衰老时钟（表观/蛋白/转录） | 成熟 | 表观时钟的原始方法与验证已高度收敛：Horvath 2013 多组织甲基化时钟 [1] 与 PhenoAge [12] 构成被反复复用的基线，后续工作转向蛋白组等新模态的增量扩展，如蛋白组时钟预测死亡与疾病 [4]；因果富集表观年龄 [13] 属于对既有框架的修补而非范式替换。雷达样本中该节 n=30、中位引用 7，说明增量与复用为主。 |
| 2.2 多模态整合与跨队列泛化 | 朝阳 | 近两年集中出现多器官/多组学时钟与泛化问题：MRI 多器官时钟 [20]、血浆蛋白组连接脑-免疫衰老 [51]，以及表型组范围性别特异动态 [58]；方法上尚未收敛（模态对齐、缺失模态、跨队列校正各自为战），雷达样本中该节 recent_share **0.92**、CNS 占比 **0.5**，符合「近两年爆发、方法未收敛」。 |
| 2.3 单细胞与空间衰老图谱 | 朝阳 | 空间转录组揭示免疫球蛋白相关衰老 [30] 与单细胞免疫衰老时钟揭示个体异质性 [27] 表明「图谱 + 时钟」正在快速铺开；细胞类型特异衰老景观 [25] 与乳腺单细胞衰老图谱 [64] 显示数据资源在扩张但建模口径未统一。雷达样本中该节 CNS 占比 **0.65**、中位引用 21，属高关注但方法未定型的爆发期。 |
| 2.4 衰老生物学基准与基础模型 | 萌芽 | 已有基准与验证规范的探索性工作：ComputAgeBench 表观时钟基准 [11]、AI 干预评估的验证要求 [76]，以及数字孪生/生物年龄的框架讨论 [74]；但尚无被广泛采用的衰老基础模型或统一基准，雷达样本中该节 n=11、中位引用 **0**，属少量探索。 |
| 2.5 类器官、扰动与 Cell Painting 衰老建模 | 证据不足 | 仅见 Cell Painting 十年综述 [37] 与转录组重编程筛选识别 SRSF1 [36]，前者是成像方法综述、后者是扰动筛选，均未直接构成「类器官衰老建模」的方法学证据链；雷达样本该节 n=2，不足以判定阶段。 |
| 2.6 跨物种与跨组织衰老标志（脂质组等） | 证据不足 | 仅见长链脂质标记衰老并约束寿命 [78] 一篇，无第二篇独立证据支撑阶段判断。 |
| 3 数据与资源 | 萌芽 | 出现统一的老化生物标志物 curation/评估框架 [35] 与免疫衰老多组学数据库 [79]、跨物种单细胞长寿资源 LACA [80]；资源在起步搭建，尚未形成被普遍引用的标准数据集，雷达样本该节 n=3。 |
| 4 应用与结果 | 成熟 | 甲基化年龄预测全因死亡 [81]、meta 分析预测死亡时间 [82] 与种族/性别/冠心病分析 [84] 构成已被反复验证的应用层结论；HIV 加速衰老 [85] 属应用外推。雷达样本该节中位引用 **524**、recent_share 仅 **0.22**，说明是高引用但新增放缓的成熟应用层。 |
| 5 评测、可复现性与争议 | 证据不足 | 雷达样本该节 n=0，无证据可引用，无法判定阶段。 |

**整体判断**：这个方向整体处于**朝阳期偏早期**——单组学时钟与应用层已**成熟**（表观时钟方法收敛、应用结论被大样本反复验证），但**多模态整合与单细胞/空间图谱**近两年才爆发且方法未收敛（雷达样本中 2.2 节 recent_share **0.92**、CNS 占比 **0.5**；2.3 节 CNS 占比 **0.65**），**基准与基础模型**仍处萌芽（2.4 节中位引用 **0**）。窗口期估计还有 **2–3 年**：多模态对齐、缺失模态与跨队列泛化尚未形成公认协议，谁先给出可复现的基准与泛化方案谁就占位。最大不确定性是**评测口径**——2.4 与第 5 节证据稀薄（第 5 节 n=0），意味着「什么算更好的衰老时钟」缺乏共识，容易做出无法被比较的模型；其次是多模态数据的队列异质性与缺失模态问题可能使跨队列泛化结论不稳定。

**接下来怎么做**：
1. **把「缺失模态 + 跨队列校正」做成方法学主攻，而不是再训一个时钟**。用公共多组学队列（甲基化+转录+蛋白）做模态对齐与缺失模态补全，产出可复现的泛化基准与代码。现在做是因为 2.2 节刚爆发且方法未收敛（[51]、[20]），而统一评估框架才刚出现（[35]），先占基准位。
2. **切入单细胞/空间衰老时钟的「细胞类型特异 + 个体异质性」建模**。用公开单细胞/空间衰老图谱做细胞类型特异的年龄预测与不确定性估计，产出可迁移到类器官体系的时钟骨架。现在做是因为单细胞免疫衰老时钟已证明个体异质性显著（[27]），但细胞类型特异景观尚未统一（[25]），且与他的单细胞背景直接对口。
3. **把类器官 + 多组学扰动做成「衰老/年轻化」的受控建模场景**。用类器官扰动多组学数据训练「扰动→年龄偏移」的预测器，并与 Cell Painting 形态特征对齐。现在做是因为该细分在雷达样本中仅 n=2、属**证据不足的空白带**（[37]、[36]），竞争少且能直接接他的合作项目；风险是需自建对照与年龄标注。
4. **用公共数据做一个轻量 demo 验证「多模态增益是否真实存在」**。在公开甲基化+蛋白/转录队列上做消融：单模态 vs 多模态、完整 vs 缺失模态，量化增益与失败模式。现在做是因为多模态时钟的增量价值尚未被系统检验（[4] 与 [51] 各自单模态/多模态结论需对齐），demo 成本低且能决定是否加注。
5. **把基准与可复现性作为副产物输出**。复用 ComputAgeBench 口径 [11] 与 AI 干预评估验证要求 [76]，为自己的模型提供统一评测，顺带贡献一个衰老时钟评测小基准。现在做是因为 2.4 节中位引用 **0**、第 5 节 n=0，评测空白正是低成本高可见度的占位点。

## 参考文献

1. DNA methylation age of human tissues and cell types. Genome Biology 2013. https://doi.org/10.1186/gb-2013-14-10-r115
2. An unbiased comparison of 14 epigenetic clocks in relation to 174 incident disease outcomes.. Nature communications 2025. https://doi.org/10.1038/s41467-025-66106-y
3. Cross-tissue comparison of epigenetic aging clocks in humans.. Aging cell 2025. https://doi.org/10.1111/acel.14451
4. Proteomic aging clock predicts mortality and risk of common age-related diseases in diverse populations. Nature Medicine 2023. https://doi.org/10.1038/s41591-024-03164-7
5. Transcriptomic age prediction using mixture-of-experts models reveals tissue-specific aging signatures in large-scale human RNA-sequencing data. medRxiv 2025. https://doi.org/10.1101/2025.06.28.25330474
6. Biological Versus Technical Reliability of Epigenetic Clocks and Implications for Disease Prognosis and Intervention Response.. Aging cell 2026. https://doi.org/10.1111/acel.70635
7. Enhancing the performance and interpretability of epigenetic clocks.. Nucleic acids research 2026. https://doi.org/10.1093/nar/gkag661
8. StackAge: an ensemble-based clock for precise quantification of biological age using multi-omics data.. Briefings in bioinformatics 2026. https://doi.org/10.1093/bib/bbag271
9. BRIDGING THE GAP: ENHANCING THE GENERALIZABILITY OF EPIGENETIC CLOCKS THROUGH TRANSFER LEARNING.. The annals of applied statistics 2026. https://doi.org/10.1214/26-aoas2136
10. An open benchmark and language models for AI in aging biology.. Cell 2026. https://doi.org/10.1016/j.cell.2026.08.026
11. ComputAgeBench: Epigenetic Aging Clocks Benchmark. bioRxiv 2025. https://doi.org/10.1145/3711896.3737382
12. An epigenetic biomarker of aging for lifespan and healthspan. bioRxiv 2018. https://doi.org/10.18632/aging.101414
13. Causality-Enriched Epigenetic Age Uncouples Damage and Adaptation. bioRxiv 2023. https://doi.org/10.1038/s43587-023-00557-0
14. Characterising developmental dynamics of adult epigenetic clock sites.. EBioMedicine 2024. https://doi.org/10.1016/j.ebiom.2024.105425
15. A proteomic signature of healthspan.. Proceedings of the National Academy of Sciences of the United States of America 2025. https://doi.org/10.1073/pnas.2414086122
16. Construction and Validation of Plasma Protein-Based Musculoskeletal Biological Age and Genetic and Environmental Risk Profiles.. Aging cell 2026. https://doi.org/10.1111/acel.70636
17. An Extracellular Matrix Aging Clock Based on Circulating Matrisome Proteins Predicts Biological Aging and Disease.. Aging cell 2026. https://doi.org/10.1111/acel.70474
18. Disease aging clocks in the plasma proteome stratify risk and track preclinical progression.  . https://doi.org/10.21203/rs.3.rs-10675323/v1
19. Multi-organ metabolome biological age implicates cardiometabolic conditions and mortality risk.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59964-z
20. MRI-based multi-organ clocks for healthy aging and disease assessment.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03999-8
21. Biological age model using explainable automated CT-based cardiometabolic biomarkers for phenotypic prediction of longevity.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56741-w
22. Refining the generation, interpretation and application of multi-organ, multi-omics biological aging clocks.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00928-9
23. Responsiveness of epigenetic aging biomarkers to longevity interventions in humans.. Nature medicine 2026. https://doi.org/10.1038/s41591-026-04562-9
24. Integration of proteomic aging clocks in a phase 2a clinical trial supports simultaneous geroprotective assessment.. Nature Biotechnology 2026. https://doi.org/10.1038/s41587-026-03286-y
25. Unveiling the cell-type-specific landscape of cellular senescence through single-cell transcriptomics using SenePy.. Nature communications 2025. https://doi.org/10.1038/s41467-025-57047-7
26. A transcriptome-based human universal senescence index (hUSI) robustly predicts cellular senescence under various conditions.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00886-2
27. Single-cell immune aging clocks reveal inter-individual heterogeneity during infection and vaccination.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00819-z
28. scAgeClock: a single-cell transcriptome-based human aging clock model using gated multi-head attention neural networks.. npj aging 2026. https://doi.org/10.1038/s41514-026-00379-5
29. Aging clocks delineate neuron types vulnerable or resilient to neurodegeneration and identify neuroprotective interventions.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01067-5
30. Spatial transcriptomic landscape unveils immunoglobin-associated senescence as a hallmark of aging.. Cell 2024. https://doi.org/10.1016/j.cell.2024.10.019
31. Mapping epidermal and dermal cellular senescence in human skin aging.. Aging cell 2024. https://doi.org/10.1111/acel.14358
32. Benchmarking single-cell foundation models for aging biology.  . https://doi.org/10.64898/2026.09.21.753191
33. Trustworthy ML/AI for Aging Clocks: Preventing Systematic Prediction Bias in Biological Age Estimation. bioRxiv 2026. https://doi.org/10.64898/2026.05.27.728155
34. Uncertainty redefines biological age.  . https://doi.org/10.64898/2026.09.26.26364091
35. A unified framework for systematic curation and evaluation of aging biomarkers.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00987-y
36. Transcriptomic reprogramming screen identifies SRSF1 as a regulator of aging.. Nature aging . https://doi.org/10.1038/s43587-026-01234-8
37. Cell Painting: a decade of discovery and innovation in cellular imaging.. Nature methods 2024. https://doi.org/10.1038/s41592-024-02528-8
38. Epigenetic clocks and programmatic aging.. Ageing research reviews 2024. https://doi.org/10.1016/j.arr.2024.102546
39. LinAge2: providing actionable insights and benchmarking with epigenetic clocks.. npj aging 2025. https://doi.org/10.1038/s41514-025-00221-4
40. Decoding disease-specific ageing mechanisms through pathway-level epigenetic clock: insights from multi-cohort validation.. EBioMedicine 2025. https://doi.org/10.1016/j.ebiom.2025.105829
41. Epigenetic aging and transposon dysregulation reflect size-related lifespan compression in dogs.. Science (New York, N.Y.) . https://doi.org/10.1126/science.aeb2986
42. A blood-based epigenetic clock for intrinsic capacity predicts mortality and is associated with clinical, immunological and lifestyle factors.. Nature aging 2025. https://doi.org/10.1038/s43587-025-00883-5
43. SARDINE unlocks EWAS summary statistics for large-scale epigenetic biomarker analysis.  . https://doi.org/10.64898/2026.11.05.763758
44. Proteomic aging clock (PAC) predicts age‐related outcomes in middle‐aged and older adults. Aging Cell 2024. https://doi.org/10.1111/acel.14195
45. Organ-specific proteomic aging clocks predict disease and longevity across diverse populations.. Nature aging 2025. https://doi.org/10.1038/s43587-025-01016-8
46. Intraindividual longitudinal changes of the proteome reveal dynamic markers of biological aging.  . https://doi.org/10.64898/2026.10.01.755909
47. Guided multi-agent AI invents highly accurate, uncertainty-aware transcriptomic aging clocks. bioRxiv 2025. https://doi.org/10.1101/2025.09.08.674588
48. DeepQA: A Unified Transcriptome-Based Aging Clock Using Deep Neural Networks.. Aging cell 2025. https://doi.org/10.1111/acel.14471
49. Pasta, a Versatile Transcriptomic Clock, Maps the Chemical and Genetic Determinants of Aging and Rejuvenation. bioRxiv 2025. https://doi.org/10.1002/advs.76740
50. LivAge: An Online Aging Clock for Murine Transcriptomic Age Estimation.. Aging cell 2026. https://doi.org/10.1111/acel.70677
51. Plasma proteomics links brain and immune system aging with healthspan and longevity.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03798-1
52. Multimodal clocks of human aging.. Cell 2026. https://doi.org/10.1016/j.cell.2026.04.025
53. OMICmAge quantifies biological age by integrating multi-omics with electronic medical records.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01073-7
54. Gompertz Law-Based Biological Age (GOLD BioAge): A Simple and Practical Measurement of Biological Ageing to Capture Morbidity and Mortality Risks.. Advanced science (Weinheim, Baden-Wurttemberg, Germany) 2025. https://doi.org/10.1002/advs.202501765
55. Event-Proximity Organ Clocks in Humans Link Multi-organ Biology to Disease and Mortality.  . https://doi.org/10.64898/2026.11.25.26369010
56. Autonomous AI Agents Discover Aging Interventions from Millions of Molecular Profiles. bioRxiv 2025. https://doi.org/10.1101/2023.02.28.530532
57. Multi-modality profiling identifies Neisseria flavescens as a central geroprotective oral commensal in humans.. Nature aging . https://doi.org/10.1038/s43587-026-01220-0
58. Phenome-wide associations of human aging uncover sex-specific dynamics.. Nature aging 2024. https://doi.org/10.1038/s43587-024-00734-9
59. Distinct organ-specific aging patterns and cross-organ dynamics in healthy aging and chronic disease.. GeroScience . https://doi.org/10.1007/s11357-026-02693-y
60. Longitudinal multiomics reveals personalized aging trajectories.. Nature aging . https://doi.org/10.1038/s43587-026-01248-2
61. Universal Single-Cell Transcriptomic Aging Clock powered by LLMs reveals targets to slow cellular aging. Innovation in aging 2025. https://doi.org/10.1093/geroni/igaf122.4305
62. Advancing biological understanding of cellular senescence with computational multiomics.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02314-y
63. Multiomics and cellular senescence profiling of aging human skeletal muscle uncovers Maraviroc as a senotherapeutic approach for sarcopenia.. Nature communications 2025. https://doi.org/10.1038/s41467-025-61403-y
64. Comprehensive single-cell aging atlas of healthy mammary tissues reveals shared epigenomic and transcriptomic signatures of aging and cancer.. Nature aging 2024. https://doi.org/10.1038/s43587-024-00751-8
65. Uncovering the transcriptional hallmarks of endothelial cell aging via integrated single-cell analysis.. Nature aging . https://doi.org/10.1038/s43587-026-01247-3
66. Single-cell, multi-region profiling of the macaque brain across the lifespan.. Cell . https://doi.org/10.1016/j.cell.2026.09.014
67. Mesoscale molecular architecture of the striatum across cell types and adult aging.. Cell . https://doi.org/10.1016/j.cell.2026.10.029
68. A spatiotemporal atlas of maturation and aging of the male monkey hypothalamic-pituitary-testicular axis.. Cell stem cell . https://doi.org/10.1016/j.stem.2026.10.014
69. Brain aging and rejuvenation at single-cell resolution.. Neuron 2025. https://doi.org/10.1016/j.neuron.2024.12.007
70. The End of Aging Clocks: Training Foundation Models to Reason in Aging and Longevity. bioRxiv 2026. https://doi.org/10.64898/2026.03.28.714980
71. Precious3GPT: multimodal multi-species multi-omics multi-tissue transformer for aging research and drug discovery.. Aging . https://doi.org/10.18632/aging.206447
72. GenVinci reconstructs 3D molecular tissue scenes from histology to map senescence across aging and disease.  . https://doi.org/10.64898/2026.11.17.767412
73. Deep learning and generative artificial intelligence in aging research and healthy longevity medicine.. Aging 2025. https://doi.org/10.18632/aging.206190
74. From ageing clocks to human digital twins in personalising healthcare through biological age analysis.. NPJ digital medicine 2025. https://doi.org/10.1038/s41746-025-01911-9
75. Artificial intelligence approaches in biological age prediction: current status and challenges.. British journal of biomedical science 2026. https://doi.org/10.3389/bjbs.2026.16141
76. Validation Requirements for AI-based Intervention-Evaluation in Aging and Longevity Research and Practice. Ageing Research Reviews 2024. https://doi.org/10.1016/j.arr.2024.102617
77. The Evolving Landscape of Clinical Aging Clocks: From Epigenetic to Multi-Omics Integration.. Aging cell 2026. https://doi.org/10.1111/acel.70579
78. Longer lipids mark aging and constrain lifespan.. Nature aging . https://doi.org/10.1038/s43587-026-01223-x
79. Immunosenescence Inventory-a multi-omics database for immune aging research.. Nucleic acids research 2025. https://doi.org/10.1093/nar/gkae1102
80. LACA: a cross-species single-cell resource for exploring longevity and aging-associated cellular and molecular programs.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1129
81. DNA methylation age of blood predicts all-cause mortality in later life. Genome Biology 2015. https://doi.org/10.1186/s13059-015-0584-6
82. DNA methylation-based measures of biological age: meta-analysis predicting time to death. Aging 2016. https://doi.org/10.18632/aging.101020
83. The epigenetic clock is correlated with physical and cognitive fitness in the Lothian Birth Cohort 1936. International Journal of Epidemiology 2015. https://doi.org/10.1093/ije/dyu277
84. An epigenetic clock analysis of race/ethnicity, sex, and coronary heart disease. Genome Biology 2016. https://doi.org/10.1186/s13059-016-1030-0
85. HIV-1 Infection Accelerates Age According to the Epigenetic Clock. Journal of Infectious Diseases 2015. https://doi.org/10.1093/infdis/jiv277
86. Breaking new ground on human health and well-being with epigenetic clocks: A systematic review and meta-analysis of epigenetic age acceleration associations.. Ageing research reviews 2024. https://doi.org/10.1016/j.arr.2024.102552
87. Metformin decelerates aging clock in male monkeys.. Cell 2024. https://doi.org/10.1016/j.cell.2024.08.021
88. Transplanted hearts assimilate the recipient’s biological age. bioRxiv 2026. https://doi.org/10.64898/2026.09.15.751836
89. A stem cell aging clock links biological age deviation to clinical outcome in acute myeloid leukemia. bioRxiv 2026. https://doi.org/10.64898/2026.02.12.703707
90. A Novel Metabolomic Aging Clock Predicting Health Outcomes and Its Genetic and Modifiable Factors. Advancement of science 2024. https://doi.org/10.1002/advs.202406670
91. [dataset] transhumanist-already-exists/pansci-mouse-aging-snrna.  . https://huggingface.co/datasets/transhumanist-already-exists/pansci-mouse-aging-snrna
