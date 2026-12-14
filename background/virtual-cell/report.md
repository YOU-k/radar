# 虚拟细胞与扰动响应预测 · 方向背景报告

证据 51 篇 · 覆盖度 0.56 · 第 14 轮 · 更新 2026-12-14

## 本次变更

- 新增 [46] A genome-scale siRNA perturbation atlas mapped by HiMAP-seq

## 摘要（TL;DR）

- scGen 用变分自编码器在潜空间学习扰动向量，通过加减该向量实现跨细胞类型与跨物种的响应预测[1]。
- scGPT 在超 3300 万个单细胞 RNA 测序图谱上预训练生成式 Transformer，并在扰动响应预测等下游任务上表现优异[2]。
- State 的细胞嵌入训练于 1.67 亿细胞，在大型数据集上效应区分度提升超过 30%[3]。
- scKITE 仅用 179,067 个预训练样本（不足先前强模型 0.5%），通过注入细胞注释与基因调控监督，在多下游任务上带来平均 28.8% 相对提升[4]。
- OCOO-T 用普通 Transformer 直接作用于连续表达谱，将预测建模为连续时间去噪过程，在 Tahoe100M、Replogle、PBMC 上达到最先进性能[5]。
- 知识图谱 KNN 工作证明，利用知识图谱的最简 KNN 模型在分布外扰动预测上击败几乎所有方法，并用强化学习优化推理 LLM 调整邻域，在 Replogle 2022 细胞系上达到当前 SOTA[6]。
- SCALE 将细胞表示为无序集合、预测处理群体而无需细胞级配对，在 CRISPR 数据 7 项指标上优于竞争方法，其预测的细胞因子差异经 3 名供体 PBMC 实验验证[7]。
- Chreode 将自身定位为一步式细胞世界模型，在 240万细胞小鼠胚胎图谱、7个数据集上预训练；在 GEARS 上其 DE20 MSE 从 0.2121 降至 0.1858（相对提升 12.4%）[8]。
- Cell 的愿景论文提出虚拟细胞世界模型（VCWM）框架，主张建模底层细胞系统本身以支持动作条件仿真、反事实推理与长程规划，但该文属综述性框架，未报告定量结果，也无实验验证[9]。
- 一项比较五种基础模型与两种深度学习模型的研究，在单/双基因扰动转录组预测（1,000 读出基因、62 双扰动、5,035 遗传互作）中发现没有任何模型优于简单线性基线[10]。
- 在 14 个数据集、18 个指标上，MSE 与 Pearson Δ 等常用指标常校准不良，降低了对阳性模型性能的敏感性；在良好校准指标下，深度学习扰动模型可优于无信息基线[11]。
- VCBench 发现基线在五个评分维度中的四个匹配或超过所有基础模型，且没有基础模型发布完整细胞级训练清单，数据污染对用户不可检测[12]。
- 用 2220 万细胞预训练 400 个模型、开展 6400 次实验后发现，性能在数据规模远小于现有语料时即达平台期，且无清晰数据缩放定律[13]。
- Virtual Cell Challenge 2026 要求在 Arc 生成的新数据集、未见细胞系上零样本预测基因敲低响应，以检验最优模型能否缩小临床前实验预测与人类生物学之间的差距[14]。
- 综述指出，单细胞 CRISPR 筛选方法仅能识别一个基因敲低对另一基因的因果效应，无法直接推断两基因间的因果效应，相关性方法难以获得因果解释[15]。

## 1 背景与定义

虚拟细胞与扰动响应预测的边界，可以从“预测什么”与“凭什么预测”两个维度划定。狭义上，它指给定对照细胞群体与扰动标签（基因敲低/过表达、药物、剂量、环境），预测处理后细胞的转录组或形态表型分布；广义上，它被扩展为可交互的细胞世界模型，要求支持动作条件仿真、反事实推理与长程规划[9]。这一扩展并非修辞：Chreode 明确只做一步式状态转移预测，不声称具备规划能力[8]，而 VCWM 愿景论文主张建模底层细胞系统本身、使干预在演化状态中传播，却未报告定量结果[9]。**当前领域内“虚拟细胞”一词同时指代三类不同对象——单任务扰动预测器、多任务基础模型、可规划世界模型，三者的评价标准并不通用**，这是理解后续所有性能争议的前提。与之相邻但应排除的是常规单细胞分析流程（聚类、注释、轨迹推断）与纯融资/营销发布；纳入的是有代码或有可核验技术细节的模型、基准、数据资源与闭环智能体。

演化脉络上，该方向经历了三次重心迁移。第一次是潜空间向量算术：scGen 用 VAE 在潜空间加减扰动向量，实现跨细胞类型与跨物种预测[1]，奠定“对照—扰动”映射框架。第二次是规模化预训练：scGPT 在超 3300 万细胞上预训练生成式 Transformer[2]，State 强调跨实验异质性、细胞嵌入训练于 1.67 亿细胞[3]，Tahoe-x1 将扰动模型扩至最高 30 亿参数[16]。第三次是生成机制与评测批判并行：扩散/流匹配（OCOO-T[5]、X-Cell[17]、D²R²[18]）与最优传输（SCALE[7]）成为主流骨干，同时一批基准开始系统质疑这些模型的真实增益[19][20]。**这条脉络的关键转折不是某个模型变强，而是评测从“报告最优指标”转向“检验指标本身是否有效”**。

核心问题可归为四组。其一是分布外泛化：扰动效应幅度强烈影响泛化与双扰动预测，细胞类型迁移中源—目标转录组距离越大准确率越低[21]；药物盲设置下性能显著恶化甚至失败，泛化主要限于同类内[22]。其二是数据划分泄漏：细胞级随机划分会让同克隆、同患者的“亲属”细胞连同标签进入训练集，暴露度决定泄漏通道、可检索性决定分数膨胀，患者队列中泄漏足以推翻临床结论[23]；EL-PERTURB 在分层 OOD 划分下报告 20 个模型泛化失败[24]。其三是“系统性变异”被误当预测能力：Systema 在十个数据集上量化扰动细胞与对照细胞间由选择偏差造成的一致差异，发现简单 perturbed mean 在 Pearson Δ 上跨所有数据集优于其他方法[19]；VCBench 报告基线在五个评分维度中的四个匹配或超过所有基础模型[12]。其四是因果解释的限度：单细胞 CRISPR 筛选仅能识别一个基因敲低对另一基因的效应，无法直接推断基因间因果效应，相关性方法难以获得因果解释[15]。

**“复杂模型是否必要”是本方向最实质的未决争议，且双方证据都不可忽略。** 支持极简一侧：知识图谱 KNN 在分布外扰动预测上击败几乎所有方法，并以 RL 优化推理 LLM 调整邻域，在 Replogle 2022 上达 SOTA[6]；OCOO-T 用普通 Transformer 直接作用于连续表达谱即达最先进[5]；带 GO 特征的随机森林在四个 Perturb-seq 数据集上 Pearson Delta 全面高于 scGPT 与 scFoundation[20]。支持复杂一侧：指标校准研究在 14 个数据集、18 个指标上发现 MSE 与 Pearson Δ 常校准不良、降低对阳性模型的敏感性，在良好校准指标下深度学习扰动模型可优于无信息基线[11]。**两派结论的差异主要来自指标选择与数据特性，而非模型本身的高低；在统一校准指标与严格 OOD 划分下重跑，是本方向最迫切的空白之一。**

数据与评测基础设施正在同步重构。Tahoe-100M 以 Mosaic 平台将 50 个癌细胞系多重化为“细胞村”，产出 1 亿转录组、覆盖 1100 种药物-剂量条件[25]；基因组规模 Perturb-seq 覆盖 >250 万人类细胞[26]；原代 CD4⁺ T 细胞图谱覆盖 4 名供体 2200 万细胞[27]；ProteinTalks 基于 3800 万+ 条时序蛋白丰度测量[28]。评测侧，Virtual Cell Challenge 以反复举办的开放基准提供评估框架[29]，2026 届进一步要求在新数据集、未见细胞系上零样本预测敲低响应[14]；scArchon 以容器化流程标准化九种工具的比较[30]，AssayBench 以 1920 个 CRISPR 筛选、调整 nDCG 跨异质实验比较[31]。**这些资源的扰动类型、读出层与体系高度异质，跨研究数字缺乏统一协议，因此“某模型更优”的断言在多数情况下不可跨论文比较。**

闭环智能体代表了从“单次预测”到“失败后定向修正”的范式延伸。CellScientist 将高层假设空间与低层可执行实现空间耦合，把执行偏差路由回假设或实现层面，案例 PCC 由 0.3416 提升至 0.4368，并产生可审计精炼轨迹[32]；其局限是精炼依赖 LLM 代理、长程工作流仍脆弱[32]。**Chreode 的预测能力、VCWM 的系统愿景与 CellScientist 的执行级闭环各占“预测—仿真—精炼”链条的一段，尚无工作同时给出闭环能力与严格定量验证**，这是该方向定义尚未收敛的直接体现。

## 2 方法学


### 2.1 扰动响应生成模型

扰动响应生成模型最早沿潜空间向量算术展开：scGen 用变分自编码器在潜空间学习扰动向量，通过加减该向量实现跨细胞类型与跨物种的响应预测[1]。这一范式奠定了"对照—扰动"映射的基本框架，但后续工作普遍指出，仅依赖观察性表达图谱难以外推到训练分布之外[17]。

大规模预训练基础模型随后成为主线。**scGPT** 在超 **3300 万个**单细胞 RNA 测序图谱上预训练生成式 Transformer，并在扰动响应预测等下游任务上表现优异[2]。**State** 则强调跨实验的细胞异质性，其细胞嵌入训练于 **1.67 亿**细胞，在大型数据集上效应区分度提升超过 **30%**[3]。Tahoe-x1 将扰动训练模型扩至最高 **30 亿**参数，计算效率比先前细胞状态模型实现高 **3–30 倍**，在四个疾病相关基准上达最先进性能[16]。与之形成对照的是知识增强路线：scKITE 仅用 **179,067** 个预训练样本（不足先前强模型 **0.5%**），通过注入细胞注释与基因调控监督，在多下游任务上带来平均 **28.8%** 相对提升[4]，提示数据规模并非唯一缩放维度。

在生成机制上，扩散与流匹配成为主流选择，但设计取向分歧明显。**OCOO-T** 主张极简，用普通 Transformer 直接作用于连续表达谱，将预测建模为连续时间去噪过程，在 Tahoe100M、Replogle、PBMC 上达到最先进性能[5]；其作者同时承认，基于扩散/流匹配的方法学习对照到扰动分布仍具挑战[5]。X-Cell 走多模态先验路线，以交叉注意力整合自然语言、蛋白质语言模型与互作网络，在 Pearson Δ 等指标上优于现有最先进模型最高达 **五倍**，并展示零样本预测能力[17]。D²R² 则把预测重构为调控引导的基因级渐进生成，用掩码离散扩散逐步重建表达谱，在 Norman19 五项指标最优、H1 具竞争力，消融显示生物先验排序优于随机与不确定性启发式[18]。

非配对群体问题被单独提出。SCALE 指出对照与处理细胞以非配对群体测量，因而将细胞表示为无序集合、预测处理群体而无需细胞级配对，在 CRISPR 数据 **7 项**指标上优于竞争方法，其预测的细胞因子差异经 **3 名**供体 PBMC 实验验证[7]。scBalFlow 关注类别不平衡导致的弱响应偏置，采用两阶段解耦训练，第一阶段预测响应强度并用高斯增强推断缓解不平衡，第二阶段用 Flow Matching 合成高响应样本，在 SciPlex3 和 McFarland 等基准上显著优于现有 SOTA[33]。

一个反复出现的争议是复杂架构是否必要。知识图谱 KNN 工作证明，利用知识图谱的最简 KNN 模型在分布外扰动预测上击败几乎所有方法，并用强化学习优化推理 LLM 调整邻域，在 Replogle 2022 细胞系上达到当前 SOTA[6]。这与 OCOO-T 的极简主张相呼应，却与 X-Cell、D²R² 等重先验、重架构的路线形成张力；各研究报告的指标与数据集不同，无法直接比较高低。

调控网络与机制可解释性构成另一条支线。D-SPIN 从跨数千扰动条件的单细胞 mRNA-seq 推断可解释生成式调控网络，识别细胞命运关键调控因子并模拟未观测剂量组合下的免疫细胞群变化[34]。TFActProfiler 整合 ChIP、motif 与 curated 先验及大规模 RNA-seq 学习带符号定量 TF–mRNA 系数，在多细胞类型 TF 敲低基准上优于现有 TF 活性推断方法，且无需额外训练即可预测 TF 扰动转录组响应[35]。RegVelo 联合建模剪接动力学与基因调控互作，经 CRISPR-Cas9 敲除与 Perturb-seq 验证，确立 tfec 为早期驱动因子、elf1 为色素细胞命运调控因子[36]。DynaVelo 以生成式神经常微分方程学习表达与 TF motif 活性联合动态，重现野生型小鼠生发中心 B 细胞体内分叉动态，并揭示 Arid1a 和 Ctcf 杂合缺失下的变化[37]。CauTrigger 将 do-calculus 整合进分层深度潜变量模型，分离因果与虚假潜因子，在合成与真实多层调控数据集上优于现有方法[38]。

时间维度与跨情境泛化被进一步细分。PerturbGen 训练于超 **1 亿**单细胞转录组，预测沿细胞轨迹的扰动响应，在免疫挑战、造血与皮肤发育三套数据中预测 IL1B 敲除减弱后续细胞因子-干扰素程序，与 IL-1β 刺激逆转一致[39]。Speciesformer 在含 **1.31 亿**细胞的 SpeciesCorpus 上预训练，学习可迁移的细胞状态与状态转变，区分保守生物学原理与物种、组织特异变异[40]。UniPert-G2CP 则以两阶段框架统一多模态分子扰动表征，实现遗传到化学的表型迁移学习，在大规模遗传与化学筛选数据上揭示耐药机制[41]。

药物效应与图像型虚拟细胞代表了应用侧的两类落地。scDEFT 将药物视为细胞表征的条件算子，在 **116 万**细胞 IBD 图谱（3 队列、2 类药物、51 供体）上状态变化预测达 headroom 的 **45%**，治疗前应答分层 AUROC **0.70**，而标准预测器仅达随机水平[42]。图像侧，CellFluxRL 用强化学习后训练 CellFlux，设计生物功能、结构有效性与形态正确性三类共 **7 个**奖励，在所有奖励上持续优于基线[43]；PerturbBridge 则在训练中对预测扰动图像直接施加扰动特异性表型监督，在 BBBC021 上 MoA 准确率 **77.8%**（CellProfiler）/ **74.9%**（DINOv2），较 CellFlux 提升 **5.7/7.5 个百分点**，JUMP Hit@10 **12.15%**，AllenCell Hit@1 **69.29%**[44]。这类工作的评价依赖显微图像基准，与转录组基准不可直接对照。

数据层面的配套进展同样影响建模上限。Superb-seq 整合 Cas9 编辑检测、T7 原位转录与单细胞 RNA 测序，在 **3 个**细胞系 **3.5 万**个细胞上同时捕获编辑结果与转录组；在 **1 万**个 K562 细胞中用 **7 条** gRNA 靶向 **4 个**染色质重塑基因，检出 **5761** 个编辑细胞、全部在靶位点及 **36** 个脱靶位点，较 Perturb-seq 更准确估计下游表达扰动效应[45]。这提示扰动响应模型的泛化争议，部分根源在于训练数据本身对干预与脱靶效应的刻画精度。

### 2.2 细胞世界模型与闭环智能体

细胞世界模型的核心分歧在于“世界模型”是预测器还是可交互系统。Chreode 将自身定位为**一步式细胞世界模型**，用结构化残差转移算子预测动作条件下的细胞状态转移，把分布演化从推理时移到训练时以实现单次生成，并在 **240万细胞小鼠胚胎图谱、7个数据集**上预训练；在 GEARS 上其 DE20 MSE 从 **0.2121 降至 0.1858**（相对提升 12.4%），在 Weinreb 与 Veres 上 Sinkhorn 距离优于匹配的从头训练模型 [8]。但该工作明确只做预测建模，不声称具备规划或推演能力 [8]。与之相对，Cell 的愿景论文提出虚拟细胞世界模型（VCWM）框架，主张建模底层细胞系统本身、使干预在演化状态中传播，从而支持动作条件仿真、反事实推理与长程规划，而非仅优化特定任务端点；该文属综述性框架，未报告定量结果，也无实验验证 [9]。两者构成“可验证的预测能力”与“可规划的系统愿景”之间的张力。

闭环智能体则把问题从单次预测转向失败后的定向修正。CellScientist 指出 LLM 辅助建模面临精炼路由问题：预测偏差通过可执行实现被观察到，但相关修正可能落在建模假设、表示设计、实现或任务约束等不同层级，缺乏结构化反馈传播时，迭代可能只修代码而未修正导致偏差的假设 [32]。其方法将高层假设空间与低层可执行实现空间耦合，形成假设—实现—假设闭环，在形态学与转录组基准及单细胞扰动评估中，案例 PCC 由 **0.3416 提升至 0.4368**，最终可执行模型在固定协议下优于参考基线并产生可审计的精炼轨迹 [32]；局限在于精炼依赖 LLM 代理、长程工作流仍脆弱 [32]。相较之下，Chreode 与 VCWM 均未涉及这种执行级反馈闭环，三者在“预测—仿真—精炼”链条上各占一段，尚未有工作同时给出闭环能力与定量验证。

## 3 数据与资源

虚拟细胞与扰动响应预测所依赖的数据资源，正从单一模态、单一细胞类型向多尺度、多体系并行扩展。在转录组层面，**Tahoe-100M** 通过 Mosaic 平台将 50 个遗传背景不同的癌细胞系多重化为平衡的“细胞村”，在低批次效应下产出 **1 亿转录组**、覆盖 1100 种药物-剂量条件，并系统量化增殖、细胞毒性、谱系特异性脆弱性与细胞周期变化 [25]。与之互补的是基因功能维度的图谱：基因组规模 Perturb-seq 以 CRISPRi 靶向全部表达基因、覆盖 **>250 万人类细胞**，据此发现核糖体生物发生、转录与线粒体呼吸的新调控因子 [26]；HiMAP-seq 则走阵列式 siRNA 敲低加靶向 bulk 测序的路线，对 9,286 个基因敲低获得 **29,449 个转录组**、提取 8,119 个基因的稳健特征，并鉴定 ZNF816 为 CD274(PD-L1) 的直接转录激活因子 [46]。两者在读出分辨率（单细胞 vs bulk）与扰动方式（CRISPRi vs siRNA）上不同，所报告的数字来自不同研究设计，不宜直接比较规模高低。

在“更接近生理情境”的方向上，证据显示扰动图谱正从细胞系走向原代细胞与体内组织。原代人 CD4⁺ T 细胞的探针式 perturb-seq 覆盖 4 名供体的 **2200 万细胞**，同时测量静息与刺激后的转录组效应，发现活跃调控因子及其所控程序随刺激条件剧变，并将扰动特征关联自身免疫病风险 [27]；其局限在于仅 4 名供体，供体间异质性可能限制泛化。iGOF-Perturb-seq 进一步把功能获得性筛选搬进体内，在小鼠星形胶质细胞中构建约 **1000 个转录因子**的功能图谱，鉴定 Ferd3l 为治疗候选 [47]，但仅限小鼠模型与星形胶质细胞，向人类转化仍需验证。空间维度上，SPAC-seq 与 TARDIS 将基因扰动与空间表型、通路关联，揭示 Icam1 缺失促转移、Cd44 与巨噬细胞 Spp1 互作等机制 [48]，不过其通量与适用组织范围的限制未被明确说明。

面向预测建模，资源建设开始与模型架构协同设计。**ProteinTalks** 基于扰动乳腺癌细胞系生成的 **3800 万+ 条时序蛋白丰度测量**，学习可迁移的动态潜表示，在药物疗效与协同预测、耐药蛋白发现、患者分层及类器官候选药物排序上普遍优于所选基准，并可迁移至患者类器官与临床活检 [28]；其证据主要来自乳腺癌细胞系，需更多体系验证。与之配套的评价基础设施由 Arc Institute 的 **Virtual Cell Challenge** 提供，该竞赛以反复举办的开放基准形式给出评估框架与专用数据集，推动扰动响应预测这一目标 [29]，但其摘要未报告具体实验数据或定量结果。值得注意的是，上述资源在扰动类型（药物、CRISPRi、siRNA、过表达）、读出层（转录组、蛋白质组、空间表型）与体系（细胞系、原代细胞、小鼠）上高度异质，跨研究的性能数字缺乏统一评估协议，这也正是专门基准竞赛被提出的现实动因。

## 4 评测与效度批判

评测效度的第一层问题出在数据划分本身。单细胞数据具有分组结构：同一克隆、患者或批次的细胞共享标签，细胞级随机划分会把测试细胞的“亲属”连同标签放进训练集，模型可以靠记忆亲属而非学习可迁移规则来获得高分；分组验证能消除这种泄漏，但会大幅减少可用样本。该工作提出从暴露度与可检索性两个属性在训练前估计泄漏，并给出 **leakcheck** 工具，在谱系条形码与患者数据中显示暴露度决定泄漏通道、可检索性决定分数膨胀，患者队列中的泄漏足以推翻临床结论 [23]。与之呼应，**EL-PERTURB** 采用分层分布外划分，在必需基因与全基因组 Perturb-seq 数据上压力测试 6 类架构的 20 个扰动预测模型，指出既有基准多依赖随机划分而掩盖系统性失效模式，模型在真实 OOD 条件下泛化失败 [24]。

第二层问题是“系统性变异”被误当作预测能力。**Systema** 在十个单细胞扰动数据集（三种技术、五种细胞系，测试扰动数 63–1,362 不等）中量化了扰动细胞与对照细胞之间由选择偏差或混杂因素造成的一致转录差异，指出常用指标易受这类偏差影响而高估性能；在其比较中，简单的 **perturbed mean** 在 Pearson Δ 上跨所有数据集优于其他方法，Pearson Δ20 除 Frangieh 外也更高或相当，双基因扰动中 matching mean 显著更优，而 CPA、GEARS、scGPT 等并未占优 [19]。类似地，**scArchon** 以 Snakemake 构建可复现、模块化的平台，用一致指标（MSE、Wasserstein 距离等）与聚合排名标准化评估 trVAE、scDisInFact、scVIDR、scPRAM、scGen、SCREEN、CPA、scPreGAN、CellOT 九种工具，但其范围限于非遗传扰动，基因敲除被作为独立问题排除在外 [30]。

第三层是“深度模型不如简单基线”的争议及其反批评。一项比较五种基础模型与两种深度学习模型的研究，在单/双基因扰动转录组预测（1,000 读出基因、62 双扰动、5,035 遗传互作）中发现没有任何模型优于简单线性基线，并强调关键基准测试对方法开发的重要性 [10]。另一项基准在 Adamson（68,603）、Norman（91,205）、Replogle K562（162,751）与 RPE1（162,733）Perturb-seq 数据上测试 scGPT 与 scFoundation，报告 **Train Mean** 的 Pearson Delta 为 0.711/0.557/0.373/0.628，scGPT 为 0.641/0.554/0.327/0.596，scFoundation 为 0.552/0.459/0.269/0.471，而带 GO 特征的随机森林达 0.739/0.586/0.480/0.648；作者同时指出当前 Perturb-Seq 基准数据扰动特异性方差低，不适合评估此类模型 [20]。对此的反驳来自指标校准：在 14 个数据集、18 个指标上，MSE 与 Pearson Δ 等常用指标常校准不良，降低了对阳性模型性能的敏感性；在良好校准指标下，深度学习扰动模型可优于无信息基线 [11]。可见“深度模型是否优于基线”的结论高度依赖指标选择与数据特性，而非单一胜负。

第四层是任务覆盖面与能力维度的碎片化。**VCBench** 将四个独立虚拟细胞框架综合为七个能力维度，评估 Geneformer、scGPT、UCE、TranscriptFormer、Arc State 与线性及最近邻基线，发现基线在五个评分维度中的四个匹配或超过所有基础模型；TranscriptFormer 在跨模态 RNA 到蛋白预测上 Pearson 提升 **53%**，但时间排序性能崩溃；多尺度整合与计算机模拟实验作为端到端任务在结构上不可测试，且没有基础模型发布完整细胞级训练清单，数据污染对用户不可检测 [12]。**AssayBench** 则把表型筛选预测建模为基因排序任务，基于 **1920 个 CRISPR 筛选**、五类细胞表型、每筛选约 13,826 个基因，引入调整 nDCG 以跨异质实验比较，报告零样本通用 LLM 优于生物学专用 LLM 和可训练基线，微调、集成与提示优化可进一步提升，但现有方法远未达经验性能上限 [31]。两者共同说明：单一任务基准难以刻画“虚拟细胞”能力，而跨任务比较又受指标与实验异质性制约。

第五层是泛化边界的实证。一项覆盖 25 个数据集（23 个公开加 2 个自建，含 CRISPR、药物、免疫刺激）、13 个代表性方法与多种基线、24 个指标的系统评测显示，扰动效应幅度强烈影响泛化与双扰动预测，细胞类型迁移中源—目标转录组距离越大准确率越低，且实验系统多限于细胞系，原代与体内适用性有限 [21]。在药物响应方向，单药癌症药物响应预测模型通常能做癌症盲预测，但药物盲性能显著下降、部分模型完全失败，药物盲泛化主要限于同类内，作者将其归因于数据集药物集合有限及实验噪声影响化学特征学习 [22]。预训练规模也并非万能：用 **2220 万细胞**预训练 400 个模型、开展 **6400 次**实验后发现，性能在数据规模远小于现有语料时即达平台期，且无清晰数据缩放定律，提示应平衡模型容量、数据规模与算力 [13]。

最后是因果解释与评测目标的错位。综述指出，把统计关联解读为因果效应需要超出标准统计分析的额外假设，单细胞 CRISPR 筛选方法仅能识别一个基因敲低对另一基因的因果效应，无法直接推断两基因间的因果效应，相关性方法难以获得因果解释 [15]。更早的 Perturb-seq 流形工作则把高维单细胞表型映射为细胞状态流形，实现通路无偏排序与遗传互作的原则性分类，但其依赖生长表型挖掘强遗传互作，覆盖有限 [49]。评测目标也在向更严苛的泛化推进：**Virtual Cell Challenge 2026** 要求在 Arc 生成的新数据集、未见细胞系上零样本预测基因敲低响应，以检验最优模型能否缩小临床前实验预测与人类生物学之间的差距 [14]；而一项针对真实场景的标准化模块化基准则报告，常用设置下性能被高估、严格条件下性能显著下降，简单线性模型仅能捕捉全局转录趋势而无法恢复细粒度扰动特异效应，不同指标还会导致模型排名显著差异 [50]。这些结果共同指向：当前评测的效度问题不在单一环节，而在划分、指标、任务定义与因果假设的整条链条上。

## 5 产业动态

（本节暂无入库证据）

## 6 空白与趋势

从上述证据看，这一方向正沿三条主线分化，而三条主线各自都留下了明确的空白。

**趋势一：生成范式从"潜空间向量算术"转向"分布级传输与调控引导生成"，但评价协议未同步。** scGen 式的潜向量加减已被视为基线[1]，后续工作分别以非配对集合传输（SCALE，CRISPR 数据 7 项指标领先）[7]、极简流匹配（OCOO-T，Tahoe100M/Replogle/PBMC 最先进）[5]、掩码离散扩散加调控策略优化（D²R²，Norman19 五项最优）[18]、类别不平衡两阶段流匹配（scBalFlow）[33] 推进。**但各研究报告的数据集与指标互不相同，无法横向比较**；而 Systema 已证明在统一指标下 perturbed mean 可跨数据集优于 CPA、GEARS、scGPT[19]，说明新范式的增益尚未在共同协议下被确认。空白在于：**缺少在同一划分、同一指标族下对传输类、扩散类、流匹配类方法的对照评测**。

**趋势二：评测批判从"模型排名"深入到"划分泄漏与指标校准"，但批判尚未反馈进模型设计。** 细胞级随机划分泄漏已被量化，leakcheck 可在训练前估计暴露度与可检索性[23]；EL-PERTURB 用分层 OOD 划分压力测试 20 个模型并报告系统性失效[24]；指标校准研究则反驳"深度模型不如基线"，指出在良好校准指标下深度扰动模型可优于无信息基线[11]。**这三类结论彼此张力明显，却几乎没有工作把泄漏估计或校准指标直接嵌入训练目标**。空白在于：**以抗泄漏划分为约束、以校准指标为优化目标的扰动模型训练流程**，目前无人给出。

**趋势三：数据资源向多体系、多读出层扩张，但跨资源整合与统一表征缺失。** Tahoe-100M 给出 1 亿转录组、50 细胞系、1100 药物-剂量条件[25]；基因组规模 Perturb-seq 覆盖 >250 万细胞[26]；原代 CD4⁺ T 细胞图谱覆盖 4 供体 2200 万细胞[27]；ProteinTalks 基于 3800 万+ 时序蛋白丰度测量[28]；SPAC-seq 引入空间表型读出[48]。**这些资源在扰动类型、读出层与体系上高度异质，跨研究数字缺乏统一协议**，Virtual Cell Challenge 正是对此的回应[29]，2026 届进一步要求未见细胞系零样本预测[14]。空白在于：**同时覆盖转录组、蛋白质组与空间表型的联合扰动基准**，以及能在异质读出间迁移的表征，尚无入库证据显示已被构建。

**趋势四："细胞世界模型"的愿景与可验证能力之间存在断层。** Chreode 自称一步式细胞世界模型，在 240 万细胞小鼠胚胎图谱、7 个数据集预训练，GEARS 上 DE20 MSE 由 0.2121 降至 0.1858，但明确只做预测、不声称规划能力[8]；VCWM 框架主张动作条件仿真、反事实推理与长程规划，属综述性框架、无定量结果[9]。**"可规划的世界模型"目前只有定义，没有可核验实现**。空白在于：**具备多步反事实推演并被定量验证的细胞世界模型**，以及区分"预测器"与"世界模型"的操作性判据。

**趋势五：闭环智能体刚起步，且与预测模型、世界模型尚未接通。** CellScientist 用假设—实现—假设闭环把执行偏差路由回假设层，案例 PCC 由 0.3416 提升至 0.4368，但依赖 LLM 代理、长程工作流脆弱[32]。**尚无工作把闭环精炼同时接到生成模型与世界模型仿真上**，也未见闭环在 OOD 划分下的效度检验。空白在于：**以抗泄漏基准为反馈信号的闭环智能体**，以及闭环带来的增益能否在严格 OOD 条件下保持。

**趋势六：机制可解释性与因果假设被反复强调，但因果识别边界尚未进入模型评测。** D-SPIN 从数千扰动条件推断可解释生成式调控网络[34]，TFActProfiler 无需额外训练即可预测 TF 扰动响应[35]，RegVelo 经 CRISPR 敲除与 Perturb-seq 验证[36]；但综述明确指出单细胞 CRISPR 筛选仅能识别敲低对另一基因的效应，无法直接推断基因间因果效应[15]。**当前基准几乎不检验模型输出是否满足其声称的因果语义**。空白在于：**把因果识别假设显式写入任务定义与评分规则的扰动基准**。

**趋势七：规模扩张的收益正在饱和，知识注入与极简基线构成反向证据。** 2220 万细胞预训练 400 个模型、6400 次实验显示性能早达平台且无清晰缩放定律[13]；scKITE 仅用 179,067 样本即带来平均 28.8% 相对提升[4]；知识图谱 KNN 加 RL 调邻域在 Replogle 2022 达 SOTA[6]；AssayBench 报告零样本通用 LLM 优于生物学专用 LLM 与可训练基线[31]。**这些结果共同指向"架构与先验设计比参数规模更关键"，但尚无工作系统比较知识注入、极简基线与大规模预训练三者在同一 OOD 协议下的性价比**。空白在于：**以算力—数据—先验为三轴的受控缩放研究**，尤其在扰动响应任务上。

## 7 未归类新证据

这篇综述提出 **AI 虚拟细胞（AIVC）** 的统一技术框架，将其分解为跨尺度表征工程、功能子模块设计与多组件动态调控机制三个方面，并系统梳理了现有模型与数据集资源（如 **GeneCompass、Tahoe-100M** 等）[51]。作者认为，传统实验与生化分析虽能提供重要洞见，但受限于时空分辨率与处理能力，难以理解动态的跨尺度生物事件，而 AI 突破催生的 AIVC 通过整合多组学数据提供了新的研究方式 [51]。

该文属于综述性质，汇总现有模型与数据集，未自行分析样本，因此不提供新的实验对照或性能数字 [51]。作者同时指出，**数据异质性与模型可解释性**等挑战尚未解决，AIVC 仍处早期阶段 [51]。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 扰动响应生成模型 | 朝阳 | 方法谱系从 scGen 的潜空间加性扰动 [1] 一路扩到 State 的跨上下文响应预测 [3] 与 X-Cell 的因果扰动规模化 [17]，说明范式仍在快速换代而非收敛；同时 scGPT [2] 这类基础模型被大量当作骨干复用，但 2.2 与 4 的证据显示其扰动预测效度尚未确立，方法层仍在"谁做骨干、怎么建模动力学"上开放竞争 |
| 2.2 细胞世界模型与闭环智能体 | 萌芽 | 雷达样本中仅 3 篇且全部为 2026 年，Chreode 提出一步式时序动力学与扰动预测的世界模型 [8]，CellScientist 给出双空间分层编排的闭环精炼 [32]，加上 Cell 的观点性框架文 [9]，概念先行、可复现的大规模验证尚未出现，属少量探索性工作 |
| 3 数据与资源 | 朝阳 | 基因组规模 Perturb-seq 图谱 [26] 提供了训练底座，Virtual Cell Challenge 把评测做成"图灵测试"式的公共赛题 [29]，2026 年又出现空间分辨功能基因组学筛选 [48]，数据模态与规模仍在扩张，资源侧尚未定型 |
| 4 评测与效度批判 | 朝阳（且已形成硬约束） | 关键负结果明确：深度学习扰动效应预测尚不能超过简单基线 [10]，基础细胞模型在后扰动 RNA-seq 预测上的基准同样不乐观 [20]；Systema 进一步把评测从"拟合表达"推进到超越表达的遗传扰动响应评价 [19]。批判性工作密集出现且被高引，说明评测口径正在重写，是当前最有话语权的入口 |
| 5 产业动态 | 证据不足 | 雷达样本中该节 n=0，无可核验技术细节的发布可引，无法据此判断阶段 |

**整体判断**：这个方向整体处于**朝阳期偏早期**——生成模型层方法未收敛（潜空间加性 → 基础模型骨干 → 因果/跨上下文 → 世界模型），数据资源仍在扩张，而评测层已经用**负结果**给整个领域设了硬门槛：**深度学习扰动预测尚未稳定跑赢简单基线** [10] [20]。窗口期判断：**评测与效度重写这一层大约还有 12–18 个月**的高价值窗口（Systema 类框架刚起 [19]，Virtual Cell Challenge 刚把赛题立起来 [29]）；**世界模型/闭环智能体层窗口更长但风险更高**，因为目前只有概念与少量预印本 [8] [32]，缺乏公认任务定义。最大不确定性有两条：一是**评测口径未定**——若社区最终以"超越简单基线"为硬门槛，当前一批生成模型的卖点会被大幅折价；二是**数据分布偏移**——现有图谱多为细胞系、单一扰动模态 [26]，向原代/类器官/空间上下文迁移时效度是否保持，尚无证据。

**接下来怎么做**：

1. **把"效度批判 + 可复现基准"作为主切入点，而不是再训一个生成模型。** 用公共 Perturb-seq 图谱 [26] 与 Virtual Cell Challenge 的赛题设定 [29]，复现 [10] 与 [20] 的负结果，并加入 Systema 式的"超越表达"评价维度 [19]。产出：一套带简单基线、可一键复跑的评测脚本 + 一篇批判性 benchmark。现在做的理由：负结果已被高引（179/47），说明社区缺的是**统一、可扩展的评测实现**，而不是又一份结论。

2. **把类器官多组学做成"分布外效度"测试床，这是你合作项目的天然差异化。** 现有证据几乎全部建立在细胞系扰动图谱上 [26]，而空间分辨功能基因组学刚开始出现 [48]。切入点：在类器官上做小规模 CRISPR/药物扰动 + 单细胞多组学，专门测"细胞系训练的模型迁移到类器官是否失效"。产出：一个 OOD 迁移评测集 + 失效模式分析。现在做的理由：这是**别人短期补不上的数据壁垒**，且直接回答领域最大不确定性。

3. **在生成模型侧选"因果/跨上下文"路线做增量，而不是重训基础模型。** 以 State [3] 与 X-Cell [17] 为对照实现，把 scGen 式潜空间加性假设 [1] 作为必须打败的基线，重点检验"跨上下文泛化"是否只是上下文标签泄漏。产出：一个轻量、有代码的因果潜动力学改进 + 诚实的消融。现在做的理由：方法未收敛，**改进空间在评测口径重写期最容易被认可**；且不需要算力去拼 scGPT 级预训练 [2]。

4. **用公共数据先做一个"世界模型最小闭环"demo，抢概念的定义权。** 参照 Chreode 的一步式时序动力学 [8] 与 CellScientist 的闭环精炼编排 [32]，但把评价锚在 [9] 提出的世界模型框架上，明确"预测—选择下一实验—更新"的闭环任务定义与失败判据。产出：开源闭环 demo + 任务定义预印本。现在做的理由：该节雷达样本仅 3 篇且全为 2026 年，**任务定义尚空**，先定义者定标准；风险是可能做过早，故只投入小规模人力。

5. **暂不投入产业合作叙事，把精力压在数据与评测两节。** 雷达样本中产业动态节 n=0，无可核验技术细节可引，无法据此判断落地节奏；相对地，数据资源 [29] 与评测 [19] 两节证据密度高、CNS 占比高（雷达样本中分别为 0.75 与 0.44），是**投入产出比最高的两块**。建议把博后周期的主力放在第 1、2 条，第 3、4 条作为方法侧副线。

## 参考文献

1. scGen predicts single-cell perturbation responses. Nature Methods 2019. https://doi.org/10.1038/s41592-019-0494-8
2. scGPT: toward building a foundation model for single-cell multi-omics using generative AI. Nature Methods 2024. https://doi.org/10.1038/s41592-024-02201-0
3. Predicting cellular responses to perturbation across diverse contexts with State. Cell 2026. https://doi.org/10.1016/j.cell.2026.07.052
4. Towards a knowledge-enhanced single-cell foundation model.  2026. https://arxiv.org/abs/2609.14970
5. OCOO-T : A Simple and Scalable Virtual Cell Model for Transcriptional Perturbation Response Prediction.  2026. https://arxiv.org/abs/2606.12838v2
6. Knowledge Graphs and Reasoning LLMs for Finding Simple Yet Effective Transcriptomic Perturbation Predictors.  2026. https://arxiv.org/abs/2606.08816v1
7. SCALE:Scalable Conditional Atlas-Level Endpoint transport for virtual cell perturbation prediction.  2026. https://arxiv.org/abs/2603.17380v3
8. Chreode: A Cell World Model for One-Step Temporal Dynamics and Perturbation Prediction.  2026. https://arxiv.org/abs/2605.28111v1
9. A world model of the virtual cell.. Cell 2026. https://doi.org/10.1016/j.cell.2026.08.042
10. Deep-learning-based gene perturbation effect prediction does not yet outperform simple linear baselines. Nature methods 2025. https://doi.org/10.1038/s41592-025-02772-6
11. Deep learning perturbation models can outperform baselines on calibrated metrics.. Nature biotechnology . https://doi.org/10.1038/s41587-026-03307-w
12. VCBench: A Multi-Dimensional Benchmark for Single-Cell Foundation Models. bioRxiv 2026. https://doi.org/10.64898/2026.06.18.733146
13. Evaluating the role of pretraining dataset size and diversity on single-cell foundation model performance.. Nature methods 2026. https://doi.org/10.1038/s41592-026-03120-y
14. Virtual Cell Challenge 2026: Benchmarking zero-shot generalization across cellular contexts.. Cell 2026. https://doi.org/10.1016/j.cell.2026.08.004
15. Causal effect estimation from trans-regulatory single-cell CRISPR screens.. Cell genomics 2026. https://doi.org/10.1016/j.xgen.2026.101251
16. Tahoe-x1: Scaling Perturbation-Trained Single-Cell Foundation Models to 3 Billion Parameters. bioRxiv 2025. https://doi.org/10.1101/2025.10.23.683759
17. X-Cell: Scaling Causal Perturbation Prediction Across Diverse Cellular Contexts via Diffusion Language Models.  2026. https://doi.org/10.64898/2026.03.18.712807
18. $D^{2}R^{2}$: Discrete Diffusion with Regulation Reinforcement for Single-Cell Perturbation Prediction.  2026. https://arxiv.org/abs/2608.15288v1
19. Systema: a framework for evaluating genetic perturbation response prediction beyond systematic variation. Nature biotechnology 2026. https://doi.org/10.1038/s41587-025-02777-8
20. Benchmarking foundation cell models for post-perturbation RNA-seq prediction. BMC genomics 2025. https://doi.org/10.1186/s12864-025-11600-2
21. A systematic comparison of single-cell perturbation response prediction models.. Science advances 2026. https://doi.org/10.1126/sciadv.aed3414
22. Monotherapy cancer drug-blind response prediction is limited to intraclass generalization.. PLoS computational biology 2026. https://doi.org/10.1371/journal.pcbi.1013232
23. Cell-level random splits leak group-owned answers in single-cell benchmarks. bioRxiv 2026. https://doi.org/10.64898/2026.09.09.750484
24. Genetic Perturbation Prediction Models Fail Out-of-Distribution: A Rigorous Benchmark and Systematic Evaluation.  . https://doi.org/10.64898/2026.10.16.759604
25. Tahoe-100M: Mapping drug-induced molecular phenotypes at single-cell resolution.. Cell 2026. https://doi.org/10.1016/j.cell.2026.08.035
26. Mapping information-rich genotype-phenotype landscapes with genome-scale Perturb-seq. bioRxiv 2021. https://doi.org/10.1016/j.cell.2022.05.013
27. Genome-scale perturb-seq in primary human CD4&lt;sup&gt;+&lt;/sup&gt; T cells maps context-specific regulators of T cell programs and human immune traits.. Cell 2026. https://doi.org/10.1016/j.cell.2026.08.002
28. An operational perturbation proteomics-based virtual cell model.. Nature 2026. https://doi.org/10.1038/s41586-026-11001-9
29. Virtual Cell Challenge: Toward a Turing test for the virtual cell. Cell 2025. https://doi.org/10.1016/j.cell.2025.06.008
30. scArchon: a scalable benchmarking framework for assessing single-cell perturbation models.. Genome biology 2026. https://doi.org/10.1186/s13059-026-04104-z
31. AssayBench: An Assay-Level Virtual Cell Benchmark for LLMs and Agents.  2026. https://arxiv.org/abs/2605.10876v1
32. CellScientist: Dual-Space Hierarchical Orchestration for Closed-Loop Refinement of Virtual Cell Models.  2026. https://arxiv.org/abs/2605.07335v1
33. scBalFlow: A Staged Flow Matching Framework for Imbalanced Single-Cell Drug Perturbation Prediction.. Bioinformatics (Oxford, England) 2026. https://doi.org/10.1093/bioinformatics/btag682
34. D-SPIN constructs regulatory network models from scRNA-seq that reveal organizing principles of perturbation response.. Cell 2026. https://doi.org/10.1016/j.cell.2026.04.028
35. A transcription factor regulatory atlas for activity inference and perturbation prediction. Nucleic Acids Research 2026. https://doi.org/10.1093/nar/gkag897
36. RegVelo: Gene-regulatory-informed dynamics of single cells.. Cell 2026. https://doi.org/10.1016/j.cell.2026.04.022
37. Deep dynamical models of single-cell multiomic velocities predict loss-of-function and rescue perturbations in B cells.. Nature biotechnology . https://doi.org/10.1038/s41587-026-03348-1
38. CauTrigger: deciphering biological system state transitions by hierarchical causal decomposition.. Nature methods . https://doi.org/10.1038/s41592-026-03274-9
39. Predicting how perturbations reshape cellular trajectories with PerturbGen.  2026. https://doi.org/10.64898/2026.03.04.709254
40. Speciesformer learns conserved cellular states for cross-species generative virtual cell modeling.  . https://doi.org/10.64898/2026.09.22.752128
41. UniPert-G2CP bridges genetic and chemical screens from molecular representation to phenotype modeling.. Cell 2026. https://doi.org/10.1016/j.cell.2026.06.005
42. scDEFT: A deep learning framework for drug-effect prediction and counterfactual reasoning.  2026. https://arxiv.org/abs/2609.10831
43. CellFluxRL: Biologically-Constrained Virtual Cell Modeling via Reinforcement Learning.  2026. https://arxiv.org/abs/2603.21743v4
44. PerturbBridge: Direct Phenotypic Supervision for Cellular Perturbation Generation.  . https://arxiv.org/abs/2610.17066
45. Joint single-cell capture of Cas9 edits and transcriptomes reveals on- and off-target effects on gene expression.. Nature methods . https://doi.org/10.1038/s41592-026-03319-z
46. A genome-scale siRNA perturbation atlas mapped by HiMAP-seq.  . https://doi.org/10.64898/2026.12.07.771289
47. Mapping transcription factor functions in astrocytes using in vivo gain-of-function Perturb-seq.. Science (New York, N.Y.) 2026. https://doi.org/10.1126/science.adw2156
48. Uncovering spatially resolved functional genomics with CRISPR screen sequencing.. Cell 2026. https://doi.org/10.1016/j.cell.2026.04.049
49. Exploring genetic interaction manifolds constructed from rich single-cell phenotypes. Science 2019. https://doi.org/10.1126/science.aax4438
50. Benchmarking virtual cell models for in-the-wild perturbation response.  2026. https://arxiv.org/abs/2604.27646v1
51. Artificial intelligence-enabled multi-scale virtual cell: perspective, challenges, and opportunities.. Briefings in bioinformatics 2026. https://doi.org/10.1093/bib/bbag104
