# 单细胞与空间组学基础模型与虚拟细胞 · 方向背景报告

证据 105 篇 · 覆盖度 0.65 · 第 16 轮 · 更新 2026-12-14 · 数字核验删句 3

## 本次变更

- 新增 [35] A genome-scale siRNA perturbation atlas mapped by HiMAP-seq
- 新增 [59] A foundation model integrates spatial proteomics datasets.

## 摘要（TL;DR）

- scGPT 在超 **3300 万个细胞**上预训练，报告迁移学习后在注释、整合、扰动预测和基因网络推断等任务上表现优异 [1]。
- Geneformer 在约 **3000 万个单细胞转录组**上以自监督方式学习网络层级并编码进注意力权重，微调后在染色质与网络动力学任务上持续提升准确率，并在有限患者数据下识别出心肌病候选治疗靶点 [2]。
- 一项用 **2220 万细胞**语料预训练 **400 个模型**、开展 **6400 次实验**，发现性能在数据规模远小于当前训练语料时就趋于平台，**未观察到明确的数据缩放定律**，因而建议平衡模型容量、数据规模与算力 [3]。
- 一项零样本评估在 5 个数据集上比较 Geneformer 和 scGPT 与 HVG、Harmony、scVI 基线，发现两种基础模型在 AvgBIO 上多数低于这些简单基线，HVG 在所有指标上优于二者，scGPT 仅在 PBMC 12k 上部分优于 scVI/Harmony [4]。
- 一项逐层评估对 scFoundation（**100M 参数**）和 Tahoe-X1（**1.3B 参数**）在轨迹推断与扰动响应预测上提取各层嵌入，发现最优层是任务依赖的——轨迹在 **60% 深度**达峰、比最终层高 **31%**；也是情境依赖的——扰动最优层随 T 细胞激活状态在 **0–96%** 间漂移，静息细胞反而首层最佳 [5]。
- **CellWorld** 批评现有 ST 基础模型以重建被掩码的基因身份或表达值为目标，可能鼓励复现测定特异的技术变异、限制表征迁移性，因而把预测目标改为潜在细胞表征（JEPA 式），用空间 Transformer 建模细胞交互，以可见上下文加部分表达提示预测被掩码细胞的潜在表征 [6]。
- **scContam** 用 MinHash 基因集指纹加基于损失的成员推断攻击（MIA-scFM）逐细胞审计，在 PBMC 3k 与胰腺胰岛图谱上分别有 **80.4%、77.0%** 的细胞指纹 p<0.05，而截断后的 AIDA v2 与 Tahoe-100M 为 **0%**；MIA AUROC 随模型容量数据比从 0.494 升至 0.690 再到 0.881 [7]。
- 在四个 Perturb-seq 数据集上，差分空间 **Train Mean** 基线（0.711/0.557/0.373/0.628）优于 scGPT（0.641/0.554/0.327/0.596）与 scFoundation（0.552/0.459/0.269/0.471），而结合 GO 特征的随机森林最佳（0.739/0.586/0.480/0.648）[8]。
- 有研究提出阳性对照基线与指标校准框架，在 **14 个数据集、18 个指标**上发现 MSE、Pearson Δ 等常用指标常校准不良，降低了对阳性模型性能的敏感性；在良好校准指标下，深度学习扰动模型可优于无信息基线 [9]。
- 就应用与结果而言，核心判断是**现有模型仅展示了单个组件**——图谱整合、轨迹推断、可迁移表示与回顾性响应程序，**尚无前瞻验证的肝脏模拟器** [10]。

## 1 背景与定义

单细胞与空间组学基础模型的定义边界，目前由三条相互交叠的线索划定：以 Transformer 在千万至亿级细胞转录组上自监督预训练的细胞表征模型（scGPT、Geneformer、CellFM 等），以扰动响应预测为目标的虚拟细胞框架（GEARS、SCALE、Chreode、Tahoe-x1 等），以及把组织学图像、空间转录组与蛋白组纳入统一表征的多模态模型（PAST、OmiCLIP、mSTAR、MultiVI 等）[1][2][11][12][13][14][15][16][17]。这一方向的共同前提是：细胞状态可以被压缩为低维表征，且该表征在未见细胞类型、未见扰动与跨模态条件下仍保留可迁移的生物学结构 [18]。虚拟细胞则在此之上追加了一个更强的要求——不仅要表征状态，还要生成状态转移，即预测干预后细胞群体分布如何变化 [19][20]。**因此本方向的核心问题不是「能否拟合表达矩阵」，而是「表征与生成是否编码了可外推的因果/调控结构」**，而现有证据对这一点的回答远未统一 [21]。

演化脉络上，第一阶段是图谱与整合工具的积累：scIB 基准在 13 个整合任务上系统比较 16 种工具，确立了批次去除与生物变异保留的双重评价范式 [22]；Human Cell Atlas 相关综述把细胞图谱的用途从细胞普查扩展到 3D 图谱、基因型-表型连接、4D 发育图谱与基础模型五种形态 [23]；SCimilarity 则把「图谱」重新定义为可查询的度量空间，在 2340 万细胞、412 项研究上实现跨组织细胞搜索 [24]。第二阶段是预训练范式的移植：Geneformer 与 scGPT 把细胞类比句子、基因类比词元，用掩码式自监督把网络层级压入注意力权重 [2][1][18]；随后规模迅速升级到 1 亿人类细胞（CellFM）与 3.5 亿细胞、16 物种（scPRINT-2）[11][25]。第三阶段是**目标函数与建模范式的分化**：RegFormer 用 Mamba 状态空间并注入 GRN 先验 [26]，scDifformer 引入扩散模块与后训练阶段 [27]，CellWorld 把空间模型的预测目标从基因重建改为潜在细胞表征 [6]，NexuST 交错基因级与细胞级建模 [28]，STRAND 把扰动条件从基因名改为调控 DNA 序列 [29]。第四阶段是**评测与批判性反思成为独立议题**：预训练污染审计、简单线性基线反超、指标校准失效、分布外划分压力测试相继出现，把「基础模型是否真的更好」变成需要逐项拆解的经验问题 [7][30][9][31]。

扰动数据基础设施构成了这一方向的监督信号边界，也解释了为何各模型结论难以横向比较。基因组规模 Perturb-seq 在 K562 与 RPE1 中覆盖超过 250 万人类细胞，但限于两个细胞系且 CRISPRi 为敲低而非敲除、读出仅转录组 [32]；CROP-seq 通过把 gRNA 盒插入 3'LTR 使池化筛选具备单细胞读出 [33]；Perturb-FISH 把 MERFISH 与 gRNA 原位扩增结合，将扰动读出推进到空间背景 [34]；HiMAP-seq 以阵列式 siRNA 加靶向 bulk 测序构建 9,286 个基因敲低的 29,449 个转录组 [35]；Tahoe-100M 则覆盖超过 1 亿细胞、50 个细胞系与 379 种化合物、约 56,000 个细胞系-药物-剂量组合 [36]。**这些资源在读出模态、扰动类型（敲低/敲除/过表达/化学）、细胞系覆盖与剂量设计上互不重叠，任何跨研究的「规模更大所以更强」判断都不成立**，只能结合研究设计解读 [32][37]。

空间与多模态子方向的边界同样需要明确：它并非单细胞基础模型的简单延伸，而是引入了配对数据依赖这一硬约束。PAST 依赖约 2000 万配对细胞图像-转录组实例 [14]，OmiCLIP 依赖 ST-bank 的 220 万配对 patch 并明确指出配对依赖是泛化性的待验证之处 [15]，mSTAR 则把专家报告与基因表达一并纳入以突破纯视觉或图像-文本路线的信息缺失 [16]。与之并行的是空间映射与对齐工具（moscot 把时序、空间、时空映射统一为 W/GW/FGW 型最优传输 [38]）与平台异质性证据（四种亚细胞分辨率 ST 平台在灵敏度、分割、注释上差异显著 [39]；细胞分割基准覆盖 5 种技术、15 个数据集 [40]）。**这意味着空间基础模型的性能报告同时受模型、平台与分割流程三重混杂，单模型跨平台的可比性尚未建立**。

虚拟细胞的概念边界则比「扰动预测模型」更宽也更严。AIVC 愿景主张多尺度多模态大神经网络、从数据直接学习细胞行为而无需显式规则 [19]；虚拟细胞挑战赛以开放循环基准的形式提供评估框架与专用数据集 [20]；可信虚拟细胞路线图则要求数据、设计、基准与实验验证构成完整证据链，并批评静态图谱、仅转录组读出与分布内基准不足以预测新条件下的行为 [21]。与之相对，细胞行为假设语法走的是白箱路线，把自然语言细胞规则一一映射为可执行 agent-based 模型 [41]。**两条路线在「虚拟细胞」名下尚未收敛为统一评估标准：一方追求从数据直接学习的黑箱预测，另一方追求规则到方程可追溯的白箱模拟，二者的可比性目前无法建立** [19][41]。

综合来看，本方向的边界可由四个判据界定：是否有公开权重与可复现代码、是否在大规模图谱或扰动数据上预训练、是否以状态转移/跨模态整合而非单一数据集分析为目标、是否被纳入系统性评测（含负面结果）。按此判据，机制可解释性研究（SAE 特征分解与因果电路追踪）虽不产出新模型，却直接界定了现有基础模型「编码了什么、没编码什么」，应视为本方向的定义性组成部分而非外围工作 [42][43][44][45]；同理，预训练污染审计与简单基线反超的证据，界定了「基础模型」这一标签在单细胞领域的实际含金量 [7][30][8]。**当前最稳固的共识是：模型内化了有组织的生物学知识，但因果调控逻辑编码极少；最不稳固的是：这些表征在下游任务上是否稳定优于简单基线** [42][44][9]。

## 2 方法学


### 2.1 单细胞基础模型

单细胞基础模型的主流路线，是用 Transformer 在千万至亿级细胞转录组上做自监督预训练，再把学到的表征迁移到注释、整合、扰动预测等下游任务。**scGPT** 在超 **3300 万个细胞**上预训练，报告迁移学习后在注释、整合、扰动预测和基因网络推断等任务上表现优异 [1]；**Geneformer** 在约 **3000 万个单细胞转录组**上以自监督方式学习网络层级并编码进注意力权重，微调后在染色质与网络动力学任务上持续提升准确率，并在有限患者数据下识别出心肌病候选治疗靶点 [2]。两者都把"细胞类比句子、基因类比词元"作为建模出发点 [18]。规模竞赛随后升级：CellFM 预训练于 **1 亿人类细胞**，在多种任务上达到或超过 Geneformer、scGPT、scFoundation、UCE 等模型 [11]；scPRINT-2 覆盖 **3.5 亿细胞、16 个物种**，在表达去噪、细胞嵌入和细胞类型预测上报告 SOTA，并具备表达插补与反事实推理的生成能力 [25]。

架构上的分化值得注意。RegFormer 认为 Transformer 在序列长度和长程依赖上有局限，改用 **Mamba 状态空间建模**并注入基因调控网络先验，在 2500 万人类细胞上预训练，在细胞注释、GRN 重建、遗传扰动预测和药物响应建模等基准上持续优于 scGPT 和 Geneformer [26]。scDifformer 则在 Transformer 之上加**扩散模块与专门的后训练阶段**，三阶段设计在 7 个组织和多项独立研究中提升跨数据集表现，尤其在强批次效应下，并在空间转录组 spot 去卷积上表现优异 [27]。这类"预训练+后训练"的组合，与早期单纯扩大预训练语料的思路形成对照。

对"越大越好"的直接质疑来自两项工作。一项用 **2220 万细胞**语料预训练 **400 个模型**、开展 **6400 次实验**，发现性能在数据规模远小于当前训练语料时就趋于平台，**未观察到明确的数据缩放定律**，因而建议平衡模型容量、数据规模与算力 [3]。另一项零样本评估在 5 个数据集上比较 Geneformer 和 scGPT 与 HVG、Harmony、scVI 基线，发现两种基础模型在 AvgBIO 上多数低于这些简单基线，HVG 在所有指标上优于二者，scGPT 仅在 PBMC 12k 上部分优于 scVI/Harmony [4]。这与前述工作报告的优越性能构成明显张力，差异至少部分来自评测设定（零样本 vs 微调）与基线选择，提示下游收益高度依赖是否允许任务特定训练。

表征的读取方式也被重新审视。一项逐层评估对 scFoundation（**100M 参数**）和 Tahoe-X1（**1.3B 参数**）在轨迹推断与扰动响应预测上提取各层嵌入，发现最优层是任务依赖的——轨迹在 **60% 深度**达峰、比最终层高 **31%**；也是情境依赖的——扰动最优层随 T 细胞激活状态在 **0–96%** 间漂移，静息细胞反而首层最佳 [5]。这直接挑战了基准中普遍只取最终层嵌入的默认做法，不过该结论仅基于两个模型和两类任务。

降低对大规模表达预训练依赖的另一条路径是用文本先验替代。与之相对，以序列为中心的做法试图摆脱固定基因注释：LucaCell 用预训练 mRNA 序列嵌入表示基因、将表达离散化为 bin 后用 Transformer 编码，在 **8500 万**人类和小鼠单细胞上预训练，实现人、小鼠和狐猴肾脏数据的跨物种跨模态细胞类型迁移，并做到无比对微生物嵌入、区分 **50 多种细菌**且保留种内结构 [46]。

跨物种与虚拟细胞是近期扩张最快的子方向。TranscriptFormer 在多达 **1.12 亿细胞、12 个物种、跨越 15.3 亿年进化**的数据上联合建模基因身份与表达水平，在分布内与分布外细胞类型分类上报告 SOTA，可零样本识别疾病状态并跨物种转移注释，发育轨迹与系统发育关系自然涌现 [47]。Speciesformer 在含 **1.31 亿细胞**的 SpeciesCorpus 上预训练，目标是把进化表征学习与虚拟细胞状态生成结合，学习可迁移的细胞状态与状态转变并区分保守原理与物种/组织特异变异，但摘要未给出定量基准结果 [48]。EpiZoo 把这一思路推到表观基因组，将百万维单细胞表观基因组谱转换为紧凑"细胞句子"，以克服现有模型依赖基因组坐标、局限于单一物种的问题 [49]。

检索与样本级建模构成另一类"基础模型"用法。SCimilarity 用深度度量学习同时优化监督三元组损失和无监督重构损失，学习统一可解释的细胞表征；较早版本在 **2270 万细胞、399 项研究**上训练，验证了跨组织查询能力，发现最初在间质性肺病中识别的巨噬细胞亚群也存在于其他纤维化疾病、组织和 3D 水凝胶系统 [50]；后续版本报告 **2340 万细胞、412 项研究、56 训练/15 测试数据集**，在查询敏感性与整合性能间取得最佳平衡（**β=0.001**），但依赖 Cell Ontology 注释质量 [24]。MrVI 则针对多样本队列，用层次深度生成模型与交叉注意力建模样本协变量效应，无需先验聚类即可识别样本分组并进行无注释差异表达与丰度分析，整合性能优于常用方法 [51]。

模态扩展也已出现。ProtCell 面向单细胞蛋白组学，基于 **98 个数据集约 3.8 亿细胞**预训练，在 Transformer 编码器中结合蛋白身份嵌入与连续丰度嵌入、通过掩码丰度建模学习细胞级与蛋白级表征，可连接碎片化蛋白组谱实现可迁移注释和批次校正，并扩展有限面板推断未测量的细胞毒性蛋白程序 [52]。综述层面则给出一个冷静判断：早期 scRNA-seq 嵌入模型和基础模型在实验生物学家中应用有限，而大规模图谱的积累使"用 AI 在庞大数据背景下解读新数据集"的需求变得明确，单细胞表观/多组学检测与 Perturb-seq 带来新的建模机会 [53]。这与零样本评估的负面结果、以及预训练规模收益趋平台的经验发现一起，指向同一问题：模型能力报告与真实可用性之间仍缺一致的评测标准。

### 2.2 空间与多模态模型

在空间与多模态方向，一条主线是把组织学图像与空间转录组配对，学习跨模态表征。**PAST** 基于约 **2000 万个配对细胞图像-转录组实例**（49 个组织切片、15 种肿瘤/组织背景）联合编码细胞形态与基因表达，可从常规 H&E 切片实现单细胞基因表达预测、虚拟免疫组化和多模态生存分析 [14]；其 arXiv 版本称训练规模为 2000 万配对病理图像与单细胞转录组、覆盖泛癌，并在多种癌症下游任务中超越现有方法 [54]。与之思路相近但粒度不同，**OmiCLIP** 用 CLIP 对比学习对齐 H&E patch 与由高表达基因符号拼接成的“基因句子”，基于 **ST-bank 的 220 万配对 patch**（1007 样本、32 器官），配套 Loki 平台提供组织对齐、注释、细胞分解、检索与基因预测五项功能，并在多项任务上优于 22 种 SOTA 方法 [15]。两者都依赖配对图像-转录组数据，OmiCLIP 明确指出这一依赖是其泛化性的待验证之处 [15]。

病理基础模型的另一条线是把报告文本与基因表达一并纳入。**mSTAR** 整合病理切片、专家报告与基因表达三种模态，用 **26,169 切片-模态对、10,275 患者、32 癌种、1.16 亿 patch** 做两阶段预训练（先切片级对比学习训练聚合器，再把全切片上下文注入 patch 特征提取器），在 15 类 97 项任务中表现优异，并显示多模态预训练可用更少数据达到竞争性能 [16]。这与仅用视觉或图像- caption 的做法形成对照，后者被该文指为忽视了报告与基因表达的独特信息 [16]。在评测侧，已有工作对公开自监督病理基础模型（CTransPath、Phikon、UNI、Virchow 等）做临床基准比较，系统考察参数量、算法与训练数据对下游临床任务性能的影响，并指出数字病理数据缺乏与 WSI 算力需求是主要瓶颈 [55]。更早的 Cell Painting 综述则代表图像型 profiling 的传统路径：2013 年提出，经协议优化、特征提取改进与批次校正增强，可捕获细胞对扰动的响应并用于解析化合物作用机制与毒性，未来方向是整合其他高内涵数据类型 [56]。

空间转录组基础模型内部出现了明确的预训练目标之争。**CellWorld** 批评现有 ST 基础模型以重建被掩码的基因身份或表达值为目标，可能鼓励复现测定特异的技术变异、限制表征迁移性，因而把预测目标改为潜在细胞表征（JEPA 式），用空间 Transformer 建模细胞交互，以可见上下文加部分表达提示预测被掩码细胞的潜在表征 [6]。其预训练使用 **4600 万细胞、3 平台 11 器官**、4 个模型变体（5.74M–94.56M 参数），报告 **CellWorld-Small（5.74M）在全部 11 个线性探针和 7 个空间基准上超越所有基线**，且仅用 5% 语料的冻结 Large 在 7 个空间基准上超越全部微调基线；作者强调空间迁移更依赖生物来源多样性与充分优化而非细胞数量 [6]。**NexuST** 走的是分层路线，反复交错基因级分子建模与细胞级空间建模使两层在端到端预训练中相互优化，构建 **HumanST-46M**（72 个数据集、11 个器官、三种成像平台、4570 万人类细胞），在四个留出数据集约 260 万细胞上于细胞类型注释、区域预测、基因恢复等任务达到 SOTA 或具竞争力 [28]。两者都强调大规模细胞语料，但目标函数与建模范式不同，且各自基准不重叠，难以直接比较优劣。

生成式与视觉语言路线把分子证据当作可编辑的输入。**VINTER** 在 **145 万组织学-文本对**上对齐，将组织学图像、实测基因表达和空间邻域作为单一序列读取，输出每个组织类别的概率，并因基因以文本形式输入而可在固定图像下编辑分子证据；联合三源信息后其组织注释精度优于空间域方法和空间基础模型 [57]。这一“可编辑分子证据”的能力是前述图像-转录组对齐模型未报告的。

单细胞多模态整合提供了另一类基础组件。**MultiVI** 用深度生成模型（VAE 分别建模基因表达与染色质可及性，通过惩罚对齐两模态潜空间，并模块化扩展至表面蛋白）整合多模态与单模态数据，提供校准的不确定性估计，能准确估计缺失模态的差异表达/可及性，并在相关群体存在时实现样本外预测，已集成于 scvi-tools [17]。**CLM-X** 则以多路 Transformer 与统一 token 化、分阶段掩码重建预训练，在百万级单模态与多模态数据上支持 RNA-only、ATAC-only 和配对 RNA-ATAC 输入，在五个下游任务、10 个数据集上持续超越现有多模态方法与单模态基础模型，RNA-ATAC 跨模态翻译和扰动预测优势明显 [58]。两者都面向 RNA 与 ATAC 的联合建模，但前者侧重概率生成与缺失模态推断，后者侧重统一架构下的跨模态翻译。

空间映射与对齐方面，**moscot** 把生物映射任务统一为 W、GW 或 FGW 型最优传输问题，支持多模态与图谱规模数据，在 **170 万细胞**小鼠胚胎等数据中实现高效对齐，计算时间与内存较既往 OT 工具降数个数量级，并实验验证 NEUROD2 调控 epsilon 细胞形成 [38]。

评测与数据基础方面的证据提示平台与方法差异不可忽略。对四种亚细胞分辨率高通量 ST 平台（Stereo-seq v1.3、Visium HD FFPE、CosMx 6K、Xenium 5K）在三种人肿瘤连续切片上的统一评测，以 CODEX 蛋白和 scRNA-seq 为真值，发现各平台在灵敏度、特异性、扩散控制、细胞分割、注释、空间聚类及转录本-蛋白对齐上差异显著，但结论受限于仅 3 种肿瘤、4 个平台 [39]。细胞分割的系统基准覆盖 5 种 ST 技术、15 个数据集、12 种人鼠组织，比较 11 种图像、转录组和多模态方法，并提出生物学信息评估指标，同样揭示方法间在分割质量、转录本回收、细胞组成、形态、表达纯度和空间组织上的显著差异 [40]。此外，有研究宣称构建了整合空间蛋白组数据集的基础模型，但摘要缺失，具体方法、数据规模与关键结果无法获知 [59]。

### 2.3 扰动响应与虚拟细胞

扰动响应预测正从静态的“对照—处理”映射转向对细胞状态转移过程的建模。SCALE 指出对照与处理细胞通常以非配对群体形式测量，因而将细胞视为无序集合，用共享集合感知编码器与条件 DiT 学习潜在传输，无需细胞级匹配，在遗传、化学、发育、免疫扰动中恢复表达变化与群体结构，CRISPR 七项指标全面超越竞争方法，其预测的细胞因子差异经三供体 PBMC 实验验证 [12]。Chreode 则把分布演化从推理时移至训练时，以结构化残差转移算子实现一步式状态转移预测，在 240 万细胞小鼠胚胎图谱上预训练，作为 GEARS 可迁移嵌入将 Norman Perturb-seq 的 DE20 MSE 从 **0.2121 降至 0.1858**（相对提升 **12.4%**）[60]。两者都强调分布级而非均值级预测，但 SCALE 侧重非配对群体的端点到端点传输，Chreode 侧重时序动力学与世界模型式的一步转移。

在扰动表征的粒度上存在明显分歧。STRAND 批评基因级扰动模型把同一基因不同位点的干预坍缩为同一表征，转而以调控 DNA 序列编码为条件参数化条件传输，在 K562、Jurkat、RPE1 上低样本判别分提升达 **33%**，未见基因基准取得最佳平均排名，新细胞系迁移 Pearson 提升达 **0.14**，基因组覆盖从约 **1.5%** 扩至约 **95%** [29]。AROMA 走多模态增强推理路线，整合文本证据、图拓扑与蛋白序列特征建模扰动—靶依赖，构建 **PerturbReason 数据集（>498k 样本）** 与两个知识图谱，在多细胞系超越现有方法，未见细胞系零样本与知识稀疏长尾场景下保持稳健 [61]。二者都试图突破“基因名即扰动”的简化，但 STRAND 依赖序列编码质量，AROMA 依赖知识图谱与检索质量，各自的可扩展性瓶颈不同。

基础模型微调是另一条主线。有工作引入药物条件适配器，仅训练 **<1% 参数**即可在全部泛化设置达 SOTA，尤其在新细胞系少样本与零样本泛化上显著优于基线，但其扰动数据集仅覆盖数百分子、少数细胞系 [62]。Tahoe-x1 则将扰动训练的单细胞基础模型扩展到最高 **30 亿参数**，在含 Tahoe-100M 扰动图谱的大规模数据上预训练，于基因必需性、癌症标志基因、细胞类型分类和留出情境扰动响应预测四项基准均达 SOTA，计算效率较先前细胞状态模型提升 **3–30 倍** [13]。值得注意的是，跨模态继续预训练的结果对“规模至上”构成挑战：70M 参数的 Tahoe-x1 在 48,843 个蛋白质组样本（440 项质谱研究）上单 epoch 训练后，在多数原评测基准上匹配或超过 **1B 和 3B** 参数 RNA-only 模型，并提升对 held-out 蛋白扰动基准的迁移，而 RNA-only 缩放未带来同等收益 [63]。这与 Tahoe-x1 的规模叙事形成有益张力：数据模态的精心策划可能比单纯增大参数更有效。

生成式模型在化学扰动与疾病场景中各有布局。PRnet 以 SMILES 与剂量构建扰动嵌入，结合未扰动表达谱生成响应分布，在新化合物、通路和细胞系预测上优于替代方法，实验验证小细胞肺癌与结直肠癌候选化合物，并构建覆盖 **88 细胞系、52 组织**的扰动图谱，为 **233 种疾病**推荐药物 [64]。PerturbNet 强调预测扰动引起的细胞状态分布变化而非仅均值，可预测未见化学和遗传扰动，其对比基线包括 scGen、CPA、chemCPA、GEARS、Biolord，但跨细胞类型与组合扰动泛化仍受限 [65]。UNAGI 基于 VAE-GAN 从疾病时间序列单细胞数据解析细胞动力学并做计算机药物筛选，整合 CMAP 药物数据库，对比 Seurat、SCANPY、scVI、scGPT、GEARS 等，其虚拟扰动仍需实验验证 [66]。这些工作在“预测新化学空间”上目标一致，但对分布建模的强调程度与验证深度不一。

时序与多组学动力学提供了扰动预测的另一视角。DynaVelo 以生成式神经常微分方程从单细胞多组学数据学习基因表达与转录因子 motif 活性的联合动态，对向量场做计算机扰动，重现野生型小鼠生发中心 B 细胞的体内分叉动态，揭示 Arid1a 和 Ctcf 杂合缺失下的动态变化，并恢复已知 TF—基因边、预测突变体中受破坏的边，但验证限于 B 细胞体系 [67]。这与 Chreode 的一步式转移形成方法对照：前者显式建模连续动力学，后者把演化折叠进训练时的残差算子。

实验数据基础设施决定了上述模型的监督信号边界。Perturb-seq 将单细胞 RNA-seq 与 CRISPR 扰动结合，分析约 **200,000 个**免疫细胞和细胞系，准确识别扰动靶点、基因 signature、细胞状态与遗传互作 [68]；同一技术被用于解剖未折叠蛋白反应，两个全基因组 CRISPRi 筛选鉴定约 **100 个**命中基因，解耦三条 UPR 分支 [69]。CROP-seq 通过将 gRNA 盒插入慢病毒 3'LTR 使其成为可检测 mRNA，实现池化筛选的单细胞转录组读出，编辑效率与 LentiGuide-Puro 高度相似 [33]。最新的全基因组扰动测序在 **4 名供体、2200 万**原代 CD4+ T 细胞上覆盖静息与刺激态，发现调控因子及所控基因程序随刺激条件大幅变化，并提名极化与衰老表型调控因子、关联自身免疫病风险 [70]。这些数据集规模与条件的差异，直接解释了各模型在泛化评测上的口径不可直接比较。

评估与可信度问题正被单独提出。虚拟细胞挑战赛以开放、循环的基准竞赛形式提供评估框架与专用数据集，推动扰动响应预测的模型开发，但作为框架性文献未给出具体模型结果 [20]。有路线图主张虚拟细胞模型只有在数据、设计、基准与实验验证的证据链明确时才具决策相关性，提出分子状态、干预、生物背景、正交表型四层经验框架，并批评静态图谱、仅转录组读出与分布内基准不足以预测新条件下的行为，评估应转向泛化到未见细胞类型与扰动 [21]。另一篇综述强调从计算评估到 CRISPR 与类器官实验验证的闭环流程，同时指出监管接受、数据隐私与可解释性仍是障碍 [71]。这与 AIVC 愿景中“预测、生成、可查询”三大能力及多尺度多模态大神经网络的设计主张相呼应，后者也承认多尺度建模、海量互作组件与非线性动力学是主要挑战 [19]。

在机制可解释性方向，有工作提出细胞行为假设语法，将自然语言细胞规则一一映射为数学方程以构建 agent-based 模型，案例覆盖肿瘤生长、侵袭、免疫治疗响应与脑发育，并可用 Allen Brain Atlas 空间转录组参数化，但依赖标注细胞状态与规则质量 [41]。这条路线与前述深度生成模型形成方法论对照：一方追求从数据直接学习的黑箱预测，另一方追求规则到方程可追溯的白箱模拟，二者在“虚拟细胞”名下尚未收敛为统一评估标准。

### 2.4 机制可解释性与表征分析

机制可解释性研究目前主要沿稀疏自编码器（SAE）特征分解与因果电路追踪两条路线展开，但两者对单细胞基础模型是否编码调控逻辑给出了偏负面的回答。对Geneformer V2-316M与scGPT全人模型各层残差流激活训练TopK SAE，分别得到**82525与24527个特征**，其中99.8%在SVD下不可见，29–59%可注释到通路，但仅**3/48（6.2%）转录因子**显示调控靶标特异性，多组织对照下为10.4%[42]。因果电路追踪在4个条件、96,892条边、80,191次前向传播上比较两模型，发现约53%生物一致性与65–89%抑制主导不随架构和细胞类型变化，跨模型共识1,142个域对（10.6倍富集），但CRISPRi基因级验证方向准确率仅**56.4%**，提示编码的是共表达而非因果调控[43]。另一项系统评估以37项分析、153个统计检验覆盖四种细胞类型与两种扰动模态，发现注意力虽呈分层组织（早期层蛋白互作、晚期层转录调控），却对扰动预测无增量价值：**基因级基线AUROC 0.81–0.88**优于注意力/相关性边的0.70，消融调控头亦无退化[44]。对Geneformer L5层全部4065个SAE特征的穷举追踪得到1,393,850条显著下游边（较选择性采样扩27倍），三阶冗余比0.59低于配对0.74且呈零协同，并发现1.8%特征占据大量连接的重尾枢纽结构、40%顶级枢纽无注释，层位置决定分化方向性（L17特征100%推向成熟，L0/L11为0.00–0.58）[45]。

在表征的生物学组织层面，证据显示模型内部确实存在可利用的几何结构。从scGPT中提取的紧凑造血算法在Tabula Sapiens 564,253细胞上验证，伪时间深度排序**|ρ|=0.439**优于次优0.331，CD4/CD8与单核/巨噬AUROC分别为0.867与0.951，且比MLP探针快34.5倍、参数少约1000倍[72]。在三个模型（scGPT、scFoundation、Geneformer）隐藏表示上训练的SAE揭示出多样生物与技术信号，且不同训练协议与架构的编码方式不同；这些特征具有功能可干预性——抑制批次特征改善整合并保留生物信号，激活药物特征使对照细胞浓度依赖地向药物扰动状态转变[73]。

围绕调控推断，争议集中在重建式预训练目标能否承载调控信号。有工作观察到scFM在GRN推断上表现不佳，归因于标准重建目标未显式捕获潜在调控信号，现有零样本方法有时甚至不及随机预测，因而提出GRN泛化基准并用虚拟值扰动与梯度轨迹从冻结模型中蒸馏基因间特征[74]；这与前述“注意力无增量价值、调控头可消融”的结论方向一致，但亦有CSSI将GRN恢复提升至多**1.85×**的报道[44]，说明改进读出方式仍可能部分挽回调控信息。方法学上，CauTrigger将do-calculus整合进分层深度潜变量模型，分离因果与虚假潜因子并递归重建调控层级，在合成与真实多层调控数据集上优于现有方法，但其依赖观察数据的因果假设、真实数据验证范围有限[75]。总体而言，现有证据支持“模型内化了有组织的生物学知识、但因果调控逻辑编码极少”这一判断，而如何在读出端与预训练目标上弥补这一缺口仍是未决问题。

### 2.5 形态与图像表型基础模型

图像表型基础模型的核心问题正从“能否提取特征”转向“特征空间是否保留任务相关的生物学关系”。Cell Painting 与 pooled 光学 CRISPR 筛选结合的自监督平台 CellPaint-POSH，在 **163,090 个单细胞**上显示自监督机器学习特征预测性能高于专家形态特征，形态表型可按已知功能聚类基因并在无通路报告基因时揭示基因关联网络[76]。但特征质量并非普遍成立：在 U2OS JUMP-MOA 参考板 90 个化合物上零样本比较，活性阳性数 CellPaintSSL **85/90**、OpenPhenom 81/90、uniDINO 82/90，CellPaintSSL 活性 mAP 显著高于另两者(p<0.0001)，而 MOA 注释恢复仅部分且因模型而异[77]。这与综述给出的 CLOOME 零样本 MoA top-10 准确率 **61.3%** 对 CellProfiler 24.5% 的对比一致指向深度学习表征的优势，但该综述同时指出部分场景手工特征仍具竞争力，时序与 3D 数据方法、质控标准及特征解释仍不成熟[78]。

在生成侧，PerturbBridge 针对虚拟细胞模型仅匹配真实图像分布、未显式优化扰动特异性生物响应的问题，提出随机数据到数据桥模型，在训练中对预测扰动图像直接施加扰动特异性表型监督，生物梯度经特征提取器回传[79]。其在 BBBC021 上 MoA 准确率 CellProfiler **77.8%**（较 CellFlux +5.7 点）、DINOv2 74.9%（+7.5 点），JUMP Hit@10 12.15%、中位秩 74，AllenCell Hit@1 69.29%[79]。预训练规模方面，系统评估对比式(DINO)、掩码生成式(MAE、iTPN)及混合式(DINOv2)自监督模型的工作，在 JUMP-CP 全部未标注化学扰动数据（**119,876 化合物、约 177 万图像、7 个实验室**）上预训练，于 JUMP-Target2 留出集上最佳 SSL 模型在化合物重复检索上优于 CellProfiler[80]。需注意上述检索与 MoA 指标分别来自不同数据集与评估协议，不宜跨研究直接比较高低；共同的方法学争议在于，预训练特征空间的前提性质量并不保证目标生物学关系的恢复[77]。

## 3 数据与资源

在扰动筛选数据方面，基因组规模的**Perturb-seq**将多重CRISPRi与scRNA-seq结合，在K562与RPE1细胞系中覆盖超过**250万**人类细胞，实现全表达基因的敲低筛选，并据此研究RNA剪接、分化、染色体不稳定等多维表型[32]。同一技术路线的另一项工作则从CRISPR介导的pooled Perturb-seq高维单细胞表型构建“细胞状态流形”，将每个扰动与遗传互作投射到流形特定位置，用于调控通路排序与遗传互作分类[81]。与上述基于scRNA-seq的读出不同，**Perturb-FISH**将MERFISH与gRNA原位扩增结合，在空间背景下同时解码扰动与转录组，在LPS刺激巨噬细胞中与匹配的Perturb-seq比较验证，并进一步结合钙成像用于ASD风险基因CRISPRi筛选及肿瘤异种移植3D组织验证[34]。在非单细胞读出的扰动图谱上，HiMAP-seq采用阵列式siRNA敲低结合靶向bulk转录组测序构建**HiGPA**，涵盖9,286个基因敲低的29,449个转录组，获得8,119个基因的稳健特征，并据此重建人类基因调控网络、鉴定ZNF816为CD274(PD-L1)的直接转录激活因子[35]。

空间与图谱资源方面，全小鼠脑MERFISH图谱对约**800万**细胞成像超过1100个基因，整合scRNA-seq后生成包含超过5000转录簇、约300主要细胞类型的全脑图谱，并注册到小鼠脑共坐标框架以量化各脑区细胞组成、识别空间模块[37]。在人类群体尺度上，CARDINAL项目构建覆盖成年生命历程的外周血单细胞图谱，纳入来自两个英国队列6003名个体的近**1000万**免疫细胞，旨在解析衰老、环境暴露、感染史与疾病对免疫变异和疾病易感性的共同影响[82]。面向药物响应，**Tahoe-100M**图谱覆盖超过1亿细胞、50个人细胞系与379种化合物，采用3D球状体混合细胞系、24小时三剂量处理及组合条形码池化测序，覆盖约56,000个细胞系-药物-剂量组合，报告了Dabrafenib在非BRAF依赖细胞系中的意外敏感性及CDK抑制剂引起G1或G2/M阻滞等基因型特异响应[36]。

上述资源被置于向基础模型演进的框架中讨论：Human Cell Atlas相关综述提出细胞图谱作为细胞普查、3D图谱、基因型-表型连接、4D发育图谱及生物学基础模型五种用途，指向从数据收集走向图谱整合与统一基础模型[23]。值得注意的是，各资源在读出模态与规模上差异明显——scRNA-seq扰动筛选、空间转录组扰动、bulk扰动图谱与群体/全脑图谱各有覆盖边界，例如基因组规模Perturb-seq仅限两个细胞系且CRISPRi为敲低而非敲除、表型限于转录组[32]，全脑图谱仅限小鼠且基因面板有限需整合scRNA-seq[37]，这些限制决定了不同数据集之间不宜直接比较规模高低，而应结合其研究设计与读出维度看待。

## 4 应用与结果

面向肝脏的虚拟细胞建模已被系统归纳为三条互补路线：生成模型、动力学/运输模型，以及预训练/基础模型；扰动响应预测被提出作为跨层评估的抓手[10]。该综述将现有证据分为直接肝脏验证、含肝脏基准、通用单细胞证据与概念应用四类，并强调评估需覆盖供体、病因、分期与平台等维度[10]。

就应用与结果而言，核心判断是**现有模型仅展示了单个组件**——图谱整合、轨迹推断、可迁移表示与回顾性响应程序，**尚无前瞻验证的肝脏模拟器**[10]。单细胞与空间图谱能刻画肝小叶肝细胞分区、纤维化巨噬细胞—星状细胞生态位、胆管细胞反应、免疫重塑及肝细胞癌生态系统等状态分布，但其本身不能预测肝损伤是否进展，也无法预测肝脏对未测试药物、毒物或遗传扰动的响应[10]。因此该领域的差距不在描述能力，而在**前瞻性验证**的缺失[10]。

## 5 评测、可复现性与争议

单细胞基础模型的评测正从「跑几个下游任务」转向对评测本身的方法论审查。最尖锐的质疑来自预训练污染：**scContam** 用 MinHash 基因集指纹加基于损失的成员推断攻击（MIA-scFM）逐细胞审计，在 PBMC 3k 与胰腺胰岛图谱上分别有 **80.4%、77.0%** 的细胞指纹 p<0.05，而截断后的 AIDA v2 与 Tahoe-100M 为 **0%**；MIA AUROC 随模型容量数据比从 0.494 升至 0.690 再到 0.881 [7]。这意味着高引用基准上的零样本成绩可能反映预训练暴露而非泛化，且作者指出生产级模型抗实例记忆、分布污染需单独检测 [7]。

与污染问题并列的是「简单基线是否足够」的争议。有工作用仅依赖精细归一化与线性方法的无参数流程，在多个常用基准取得 SOTA 或近 SOTA，并在新细胞类型与未见物种的分布外任务上超越基础模型 [30]。扰动预测方向的证据更一致地不利于复杂模型：在四个 Perturb-seq 数据集上，差分空间 **Train Mean** 基线（0.711/0.557/0.373/0.628）优于 scGPT（0.641/0.554/0.327/0.596）与 scFoundation（0.552/0.459/0.269/0.471），而结合 GO 特征的随机森林最佳（0.739/0.586/0.480/0.648）[8]；另一项在 K562 CRISPRa 双扰动数据（224 扰动、19,264 基因）上的评测中，五个基础模型与两个深度学习模型均未超过加性基线，遗传互作预测也不优于 no change 基线 [83]。PertEval-scFM 同样报告零样本 scFM 嵌入未持续优于基线，尤其在分布偏移下 [84]。

但这一结论本身受到指标层面的挑战。有研究提出阳性对照基线与指标校准框架，在 **14 个数据集、18 个指标**上发现 MSE、Pearson Δ 等常用指标常校准不良，降低了对阳性模型性能的敏感性；在良好校准指标下，深度学习扰动模型可优于无信息基线 [9]。这构成与上述「基线胜出」结论的直接张力：同一类模型在不同指标校准下的排序可能反转。另有基准指出当前 Perturb-Seq 数据集扰动特异性方差偏低，评估价值本身有限 [8]；PerturBench 则揭示广泛使用模型存在模式崩溃，主张用秩指标补充 RMSE，并发现无单一架构明显占优、简单架构具竞争力且随数据规模扩展良好 [85]。

泛化性评测进一步暴露划分策略的问题。**EL-PERTURB** 采用分层分布外划分，在必需基因与全基因组 Perturb-seq 数据上压力测试 6 类架构的 **20 个**扰动预测模型，结论是现有基准多依赖随机划分而掩盖系统性失效模式，模型在真实 OOD 条件下泛化失败 [31]。覆盖 27 种方法、29 个数据集、6 类指标的综合评测也强调方法选择需谨慎，并指出细胞上下文嵌入对提升泛化性的必要性 [86]。

零样本能力的分任务画像在多项独立评测中相互印证又彼此冲突。四模型零样本评测显示：细胞类型注释中传统基线在多数数据集最强，蛋白表达预测中基础模型更准（SCimilarity 误差最低、Transcriptformer 相关性最高），数据整合中基础模型中等而 scVI 更佳 [87]。低监督条件下比较七个模型与三种经典表示，**CellPLM** 在聚类、注释与批次校正领先，scMulan 在扰动预测领先，PCA 在重建领先；7 个基础模型中仅 1 个聚类、3 个批次校正、4 个注释、0 个重建、6 个扰动预测超过基线，且跨模型基因关系一致性未超过维度匹配随机投影零假设 [88]。**VCBench** 把四个虚拟细胞框架综合为七个能力维度，在五个可测维度上以预注册线性/最近邻基线对比五个模型，发现基线在 4 维追平或超越所有基础模型，仅 TranscriptFormer 在 RNA 到蛋白预测上超出最强基线 **53% Pearson**；多尺度整合与 in silico 实验两维在结构上无法端到端测试 [89]。这些排序差异本身说明排名高度依赖任务集与基线选择。

跨模态统一评测显示性能强烈条件化。对 Nicheformer、CellPLM、scGPT-spatial、GenePT、scELMo、Novae 六个模型的统一框架覆盖 scRNA-seq、空间转录组与 Perturb-seq，评估零样本与持续预训练的聚类、监督注释、标记基因一致性与扰动预测，结论是无模型全面领先：表达训练的细胞级 Transformer 擅长细胞身份，空间/图模型保留组织结构，语言嵌入在部分扰动指标有竞争力，排名随模态、预处理、token 化、生物先验、域偏移与指标而变化 [90]。生物学驱动评测在六个 scFM 的零样本嵌入上确认其确实捕捉生物学信息，但部分场景未超越 HVG、Seurat、Harmony、scVI 等简单基线，并提出 scGraph-OntoRWR 与 LCAD 本体指标 [91]。

可解释性方面出现了明确的否定性证据。两层评估框架在两种架构、四种细胞类型、两种扰动模态下做 **153 项**统计检验并辅以因果消融，发现注意力边分数相对基因级特征无增量价值，单变量基因级基线反而更优，TRRUST 头因果消融无行为效应 [92]。GRN 重建的统一基准则给出更细致的图景：严格零样本下 scGPT token 嵌入相似度在 STRING 与 ChIP-seq 参考上超越经典基线，动态转移探测中 scFoundation 整体最强 [93]。两者并不完全矛盾——前者检验的是注意力分数对扰动靶标的预测增益，后者检验的是嵌入相似度对参考网络的恢复——但共同指向「注意力即调控」这一常规解读缺乏支撑。

评测基础设施与可复现性是另一条主线。整合基准早在 2020 年就建立了规模参照：**68 种**方法与预处理组合、**85 个**批次、13 个图谱级任务、超过 **120 万**细胞，14 项指标下 Scanorama 与 scVI 在复杂任务表现好，有注释时 scGen 与 scANVI 最优，Harmony 与 LIGER 适合 scATAC [22]。此后出现的框架多针对接口异构与流程碎片化：BioLLM 以统一 API、决策树预处理与 BioTask 执行器支持零样本推理与微调，解决预处理不一致、接口异构与指标非标准化三大挑战 [94]；scArchon 基于 Snakemake 容器化运行 9 种工具并聚合评分排名，限于非遗传扰动 [95]；JUMP-lite 把 **115 TB** 的 JUMP Cell Painting 压到 **92.0 GB**（约缩小 1250 倍），配合开源框架 Nahual 对五种表征方法基准测试，发现中度压缩基本保留信号 [96]。

无监督评估提供了不依赖标注的新角度。基于「忠实表征应在模拟技术与采样扰动下保持邻域结构」的原则，对 5 个 scFM、PCA 基线与 **39 个**数据集测试发现：标准基准判定近乎等价的模型在丢弃 **5%** 计数时局部邻域保持差异近 **2 倍**，且该不稳定性具尺度依赖性并被视觉连贯的嵌入掩盖；重采样聚类稳定性与生物保守指标的 Spearman ρ=0.78 [97]。空间组学一侧则建立了跨站点标准化体系：ST 数据集覆盖六种组织类型、三站点，在 Xenium 与 CosMx 上评估重复性、灵敏度、动态范围、信噪比与假发现率，SpatialQM 开源、STP 门户支持约 **3300 万**细胞的实时评估 [98]。小分子活性基准的审计则提示另一类泄漏：许多 assay 直接关联细胞健康与毒性，逻辑回归细胞计数 AUC **0.70±0.22** 已接近 CLOOME 的 **0.71±0.19**，细胞计数加 MW 与 logP 达 **0.74±0.21**，但在 24 个蛋白靶标基准中 Cell Painting 确实优于细胞计数 [99]。

综合来看，争议的核心不在「基础模型是否有效」这一笼统命题，而在评测设计的三处薄弱环节：预训练与基准的重叠未被常规审计 [7]、随机划分掩盖 OOD 失效 [31]、以及指标校准不良可能同时误判模型与基线 [9]。与之对应，可复现性建设正沿两条路径推进：一是统一接口与容器化流程以消除工程差异 [94][95]，二是引入不依赖下游标注的无监督与本体驱动指标 [97][91]。现有证据尚不足以判定哪类模型架构更优——多项评测一致显示无模型全面领先、排名随任务与预处理变化 [90][88]，而单任务上的强排序结论 [100] 与多任务综合结论 [101] 之间的分歧，恰恰说明需要报告基线、划分方式与指标校准状态的标准化评测协议。

## 6 空白与趋势

在评测与可信度层面，**"没跑赢基线"已从个别反例积累为系统性证据**，且争议焦点正从"模型是否有效"转向"评测本身是否有效"。扰动预测方向上，Train Mean 基线在四个 Perturb-seq 数据集上全面优于 scGPT 与 scFoundation，结合 GO 特征的随机森林进一步领先 [8]；K562 CRISPRa 双扰动评测中五个基础模型均未超过加性基线 [83]；EL-PERTURB 用分层 OOD 划分压力测试 20 个模型，结论是随机划分掩盖了系统性失效 [31]。但指标校准研究在 14 个数据集、18 个指标上发现 MSE、Pearson Δ 常校准不良，良好校准下深度学习模型可优于无信息基线 [9]，说明**排序反转可能源于指标而非模型**。污染审计则给出另一重警告：两个高引用基准存在大量预训练重叠证据，截断后数据集为零重叠 [7]。三条线索共同指向同一空白：**该方向尚缺"污染审计 + 指标校准 + OOD 划分"三件套同时到位的评测协议**，现有基准各自只覆盖其中一环。

机制侧的证据同样指向一个未被填补的缺口。SAE 特征分解在 Geneformer 与 scGPT 上仅 **6.2% 转录因子**显示调控靶标特异性 [42]，因果电路追踪的 CRISPRi 验证方向准确率仅 **56.4%** [43]，注意力边对扰动预测无增量价值而基因级基线 AUROC 0.81–0.88 更优 [44]。与此同时，从 scGPT 提取的造血算法在伪时间排序上 |ρ|=0.439 优于次优 0.331 [72]，SAE 特征具备功能可干预性 [73]。这组结果合起来说明：**模型内化了有组织的生物学知识，但因果调控逻辑编码极少；读出端改造（CSSI 将 GRN 恢复提升至多 1.85×）[44] 与预训练目标改造（GRN 泛化基准与梯度轨迹蒸馏）[74] 是两条尚未汇合的补救路径**，而二者都还没有在统一基准上与"简单线性表征"正面对撞 [30]。

数据与模态侧的空白集中在三处。其一，**扰动数据的读出维度单一**：基因组规模 Perturb-seq 限于两个细胞系、CRISPRi 敲低、转录组读出 [32]，Perturb-FISH 虽把扰动搬进空间背景并加钙成像功能读出 [34]，但规模远小于测序路线；HiMAP-seq 提供 9,286 基因敲低的 bulk 图谱 [35]，与单细胞扰动数据之间尚无对齐框架。其二，**跨模态继续预训练的收益未被系统化**：70M 参数模型在 48,843 个蛋白质组样本上单 epoch 后匹配或超过 1B/3B RNA-only 模型 [63]，但这一"模态优于规模"的结论仅来自单一模型族与单一评测集。其三，**空间扰动与虚拟细胞的结合几乎空白**：Perturb-FISH 提供了空间扰动读出 [34]，CellWorld 把 ST 预训练目标改为潜在细胞表征 [6]，但尚无工作报告"在空间背景下预测扰动引起的邻域状态变化"。

综合来看，该方向正在出现四条可辨识的趋势，每条都伴随明确的未做方向：

1. **从"对照—处理"均值映射转向分布级状态转移**。SCALE 以非配对集合传输建模端点 [12]，Chreode 把演化折叠进训练时残差算子并将 DE20 MSE 从 0.2121 降至 0.1858 [60]，STRAND 以位点序列为条件把基因组覆盖从约 1.5% 扩至约 95% [29]。**空白在于：这些传输模型都未在统一 OOD 协议下与加性基线、Train Mean 基线同台比较**，而后者恰是负面证据的主要来源 [8]。

2. **扰动表征从"基因名"细化到"位点/序列/知识图谱"**。STRAND 依赖序列编码质量 [29]，AROMA 依赖知识图谱与检索质量并构建 >498k 样本的 PerturbReason [61]。**空白在于：两种粒度从未在同一数据集上被拆解比较**，因而无法判断性能增益来自扰动表征精细化还是来自额外先验。

3. **虚拟细胞从"预测"走向"可信"与"可验证"**。路线图主张四层经验框架并批评静态图谱与分布内基准 [21]，虚拟细胞挑战赛提供开放循环基准但未给模型结果 [20]，肝脏综述明确"尚无前瞻验证的肝脏模拟器" [10]。**空白在于：前瞻性湿实验验证的闭环尚未在任何组织上被完整走通一遍**，现有验证多为回顾性匹配或少量候选化合物确认 [64]。

4. **评测从"下游任务分数"转向"评测方法论审查"**。污染审计 [7]、指标校准 [9]、OOD 分层划分 [31]、模式崩溃与秩指标 [85] 四条线各自成立但互不引用。**空白在于：一个同时纳入污染检测、指标校准与生物学 OOD 划分的公开排行榜尚不存在**，而这正是把上述互相冲突的结论收敛为可比较判断的前提。

## 7 未归类新证据

在虚拟细胞方向，一篇论述性文章提出虚拟细胞需要**因果数据世界**才能有效探索 [102]。该文属于观点/论述类工作，无具体方法与定量结果，摘要缺失使具体论证与证据无法获知 [102]。

由于缺乏可核对的实验设计与数据，该证据只能作为方向性主张记录，尚不能与其他工作作方法或结果层面的比较 [102]。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 单细胞基础模型 | 成熟（方法收敛、增量为主） | scGPT [1] 与 Geneformer 系 [2] 已确立"大规模预训练 + 迁移"范式并被广泛复用；但 [103] 用 GPT 嵌入的极简 GenePT 就能匹敌，[24] 转向"相似细胞检索"这类工程化目标，说明架构创新空间收窄、进入增量改良期。 |
| 2.2 空间与多模态模型 | 朝阳（近两年爆发、方法未收敛） | 多模态整合仍多路线并行：MultiVI 的深度生成式整合 [17] 与 moscot 的时空最优传输映射 [38] 目标与假设不同；同时 [104] 展示多模态图谱已能产出疾病级生物学结论，[56] 显示 Cell Painting 形态模态刚被纳入整合视野，方法尚未收敛。 |
| 2.3 扰动响应与虚拟细胞 | 朝阳（近两年爆发、方法未收敛） | 数据侧 Perturb-seq 系列 [68]、[69] 奠定规模化扰动读出，[19] 提出虚拟细胞的优先级与路线图，说明目标已明确但实现路径开放；[83] 证明现有深度模型尚未跑赢简单基线，方法远未收敛。 |
| 2.4 机制可解释性与表征分析 | 萌芽（少量探索性工作） | 仅见稀疏自编码器探查单细胞基础模型特征的两项同期工作 [73]、[42]，后者已指出"有组织生物学知识但调控信息极少"；[44] 的系统评测进一步显示可解释性有限，均为小规模探索，尚无收敛方法。 |
| 2.5 形态与图像表型基础模型 | 萌芽（少量探索性工作） | Cell Painting CRISPR 筛选平台 [76] 与图像 profiling 综述 [78] 主要在做数据与挑战梳理；[77] 的检索式评测显示不同特征空间差异显著，说明表征标准未定，尚处早期。 |
| 3 数据与资源 | 成熟（方法收敛、增量为主） | 基因组规模 Perturb-seq 图谱 [32] 与遗传互作流形 [81] 已确立"大规模扰动图谱"产出范式；[23] 把 Human Cell Atlas 定位为走向统一基础模型的底座，资源建设进入规模化整合与增量扩充阶段。 |
| 4 应用与结果 | 证据不足 | 雷达样本中仅 1 篇 [10]，为领域展望性综述，无法据此判断阶段。 |
| 5 评测、可复现性与争议 | 朝阳（近两年爆发、方法未收敛） | 整合基准 [22] 建立了 atlas 级评测范式，但扰动预测侧 [83] 与 PerturBench [85] 给出"未跑赢基线"的批判性结论，[101] 质疑基础模型实际效用——评测口径本身仍在快速重构，争议活跃。 |

**整体判断**：这个方向整体处于**朝阳期偏后段**——单细胞基础模型（2.1）与数据资源（3）已进入**成熟增量期**，架构红利基本被 [103] 这类极简替代方案摊平；真正的窗口在**扰动响应/虚拟细胞（2.3）、空间多模态（2.2）与评测（5）**三处交汇带，那里方法未收敛且刚出现"未跑赢基线"的硬证据 [83]、[85]。窗口期估计 **12–24 个月**：一旦 PerturBench 类基准把评测口径固定、Tahoe 级数据被少数团队吃透，扰动预测会迅速从"朝阳"滑向"成熟"，届时入场只能做增量。**最大不确定性**是评测结论的方向性——若后续大规模验证持续显示深度模型不优于线性/均值基线，整个虚拟细胞的叙事会被迫从"生成式预测"退回到"表征 + 检索 + 数据规模化"，投入产出比随之重估；其次是多模态数据（蛋白/形态/空间）的配对规模能否支撑真正的跨模态预训练，目前 [56]、[77] 显示形态侧表征标准都还没定。

**接下来怎么做**：

1. **把"评测"当第一作者级切入点，而不是附属工作**。用 PerturBench [85] 与"未跑赢基线"结论 [83] 的设定为骨架，在公共 Perturb-seq 数据上做**分层评测**（按扰动基因功能类别、表达丰度、细胞类型分层），产出"模型在哪些子空间真的有效"的诊断性基准。现在做：评测口径尚未固定，先定义分层标准者占位；且这类工作不依赖自有数据，可直接用公共数据 demo 起量，与你博后的算法支持角色高度匹配。

2. **衰老 × 扰动响应的交叉子问题**。现有扰动预测几乎都在癌系/永生化细胞上做，**衰老相关状态（senescence、aging trajectory）下的扰动响应迁移**是空白。用公共衰老图谱 + Perturb-seq 做"年轻 vs 衰老"背景下的扰动效应可预测性对比，方法上以简单基线 + 一个生成模型对照，产出"衰老背景是否改变扰动可预测性"的实证结论。现在做：2.3 方法未收敛 [19]，细分背景的实证结论仍有发表价值，且直接对接你的衰老主课题。

3. **类器官多组学作为多模态整合的验证场景**。把 MultiVI 式生成整合 [17] 与 moscot 式时空映射 [38] 放到你的类器官 RNA + 蛋白/空间数据上做**跨模态一致性检验**，重点回答"整合后的潜空间是否保留扰动/分化信号"。现在做：2.2 多路线并行未收敛，类器官数据稀缺、正好是别人没有的验证集；产出可同时是方法评测与方法改进。

4. **形态模态低成本补位**。借 Cell Painting CRISPR 平台 [76] 与图像 profiling 挑战综述 [78] 的框架，用公开 Cell Painting 数据做**检索式表征评测**（沿用 [77] 的 retrieval 思路），检验形态特征空间与转录扰动效应的对应关系。现在做：2.5 处于萌芽、表征标准未定，小成本即可产出"哪种形态表征对扰动预测有用"的结论，风险低、可与主课题解耦。

5. **可解释性作为差异化标签，但只做轻量版**。用稀疏自编码器 [73] 探查你实际使用的模型表征，配合系统评测 [44] 的批判视角，产出"模型表征里到底有没有可用的调控/衰老信号"的负面或半负面结论。现在做：2.4 仅萌芽、样本极少，但**不要**把它当主线——[42] 已提示调控信息极少，主线押注风险高，适合作为主论文的机制补充章节。

## 参考文献

1. scGPT: toward building a foundation model for single-cell multi-omics using generative AI. Nature Methods 2024. https://doi.org/10.1038/s41592-024-02201-0
2. Transfer learning enables predictions in network biology. Nature 2023. https://doi.org/10.1038/s41586-023-06139-9
3. Evaluating the role of pretraining dataset size and diversity on single-cell foundation model performance.. Nature methods 2026. https://doi.org/10.1038/s41592-026-03120-y
4. Zero-shot evaluation reveals limitations of single-cell foundation models.. Genome biology 2025. https://doi.org/10.1186/s13059-025-03574-x
5. Intermediate Layers Encode Optimal Biological Representations in Single-Cell Foundation Models.  2026. https://arxiv.org/abs/2604.14838v1
6. CellWorld: From Gene-Level Reconstruction to Latent Cell Prediction in Spatial Transcriptomics Foundation Models.  2026. https://arxiv.org/abs/2608.06659v1
7. Auditing pretraining contamination in single-cell foundation model benchmarks.  2026. https://arxiv.org/abs/2607.20572v1
8. Benchmarking foundation cell models for post-perturbation RNA-seq prediction.. BMC genomics 2025. https://doi.org/10.1186/s12864-025-11600-2
9. Deep learning perturbation models can outperform baselines on calibrated metrics.. Nature biotechnology . https://doi.org/10.1038/s41587-026-03307-w
10. Toward AI Virtual Cells for Hepatology: Representation, Generation, Dynamics, and Intervention in Single-Cell Models.. Clinical and Molecular Hepatology 2026. https://doi.org/10.3350/cmh.2026.0820
11. CellFM: a large-scale foundation model pre-trained on transcriptomics of 100 million human cells.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59926-5
12. SCALE:Scalable Conditional Atlas-Level Endpoint transport for virtual cell perturbation prediction.  2026. https://arxiv.org/abs/2603.17380v3
13. Tahoe-x1: Scaling Perturbation-Trained Single-Cell Foundation Models to 3 Billion Parameters. bioRxiv 2025. https://doi.org/10.1101/2025.10.23.683759
14. Single-cell morpho-molecular foundation modeling from histopathology with PAST.. Cell systems . https://doi.org/10.1016/j.cels.2026.101786
15. A visual-omics foundation model to bridge histopathology with spatial transcriptomics.. Nature methods 2025. https://doi.org/10.1038/s41592-025-02707-1
16. A multimodal knowledge-enhanced whole-slide pathology foundation model.. Nature communications 2025. https://doi.org/10.1038/s41467-025-66220-x
17. MultiVI: deep generative model for the integration of multimodal data. Nature Methods 2023. https://doi.org/10.1038/s41592-023-01909-9
18. Single-cell foundation models: bringing artificial intelligence into cell biology.. Experimental & molecular medicine 2025. https://doi.org/10.1038/s12276-025-01547-5
19. How to build the virtual cell with artificial intelligence: Priorities and opportunities.. Cell 2024. https://doi.org/10.1016/j.cell.2024.11.015
20. Virtual Cell Challenge: Toward a Turing test for the virtual cell.. Cell 2025. https://doi.org/10.1016/j.cell.2025.06.008
21. Toward trustworthy virtual cells: a roadmap for perturbation-resolved, context-aware, and experimentally validated cell models. Frontiers in Cell and Developmental Biology 2026. https://doi.org/10.3389/fcell.2026.1900624
22. Benchmarking atlas-level data integration in single-cell genomics. Nature Methods 2020. https://doi.org/10.1038/s41592-021-01336-8
23. The Human Cell Atlas from a cell census to a unified foundation model.. Nature 2024. https://doi.org/10.1038/s41586-024-08338-4
24. A cell atlas foundation model for scalable search of similar human cells.. Nature 2024. https://doi.org/10.1038/s41586-024-08411-y
25. scPRINT-2: Towards the next-generation of cell foundation models and benchmarks.  2025. https://doi.org/10.64898/2025.12.11.693702
26. RegFormer: a single-cell foundation model powered by gene regulatory hierarchies.. Nature communications 2026. https://doi.org/10.1038/s41467-026-72198-x
27. scDifformer: diffusion-based post-training for virtual cell modeling across large-scale single-cell data. Nucleic Acids Research 2026. https://doi.org/10.1093/nar/gkag706
28. NexuST: A Hierarchical Foundation Model for Spatial Transcriptomics.  . https://doi.org/10.64898/2026.09.22.753590
29. STRAND: Sequence-Conditioned Transport for Single-Cell Perturbations.  2026. https://arxiv.org/abs/2602.10156v1
30. Parameter-free representations outperform single-cell foundation models on downstream benchmarks.  2026. https://arxiv.org/abs/2602.16696v1
31. Genetic Perturbation Prediction Models Fail Out-of-Distribution: A Rigorous Benchmark and Systematic Evaluation.  . https://doi.org/10.64898/2026.10.16.759604
32. Mapping information-rich genotype-phenotype landscapes with genome-scale Perturb-seq. bioRxiv 2021. https://doi.org/10.1016/j.cell.2022.05.013
33. Pooled CRISPR screening with single-cell transcriptome read-out. Nature Methods 2017. https://doi.org/10.1038/nmeth.4177
34. Simultaneous CRISPR screening and spatial transcriptomics reveal intracellular, intercellular, and functional transcriptional circuits.. Cell 2025. https://doi.org/10.1016/j.cell.2025.02.012
35. A genome-scale siRNA perturbation atlas mapped by HiMAP-seq.  . https://doi.org/10.64898/2026.12.07.771289
36. Abstract 491: A 100 million cell single cell atlas enabling mechanistic and genotype-specific drug response discovery.. Cancer Research 2026. https://doi.org/10.1158/1538-7445.am2026-491
37. A molecularly defined and spatially resolved cell atlas of the whole mouse brain. bioRxiv 2023. https://doi.org/10.1101/2023.03.06.531348
38. Mapping cells through time and space with moscot.. Nature 2025. https://doi.org/10.1038/s41586-024-08453-2
39. Systematic benchmarking of high-throughput subcellular spatial transcriptomics platforms across human tumors.. Nature communications 2025. https://doi.org/10.1038/s41467-025-64292-3
40. Benchmarking segmentation methods for spatial transcriptomics.. Nature methods . https://doi.org/10.1038/s41592-026-03272-x
41. Human interpretable grammar encodes multicellular systems biology models to democratize virtual cell laboratories.. Cell 2025. https://doi.org/10.1016/j.cell.2025.06.048
42. Sparse autoencoders reveal organized biological knowledge but minimal regulatory logic in single-cell foundation models: a comparative atlas of Geneformer and scGPT.  2026. https://arxiv.org/abs/2603.02952v1
43. Causal Circuit Tracing Reveals Distinct Computational Architectures in Single-Cell Foundation Models: Inhibitory Dominance, Biological Coherence, and Cross-Model Convergence.  2026. https://arxiv.org/abs/2603.01752v2
44. Systematic Evaluation of Single-Cell Foundation Model Interpretability Reveals Attention Captures Co-Expression Rather Than Unique Regulatory Signal.  2026. https://arxiv.org/abs/2602.17532v1
45. Exhaustive Circuit Mapping of a Single-Cell Foundation Model Reveals Massive Redundancy, Heavy-Tailed Hub Architecture, and Layer-Dependent Differentiation Control.  2026. https://arxiv.org/abs/2603.11940v1
46. LucaCell: a sequence-centric foundation model for cross-species single-cell analysis.  . https://doi.org/10.21203/rs.3.rs-11151765/v1
47. A Cross-Species Generative Cell Atlas Across 1.5 Billion Years of Evolution: The TranscriptFormer Single-cell Model. bioRxiv 2025. https://doi.org/10.1101/2025.04.25.650731
48. Speciesformer learns conserved cellular states for cross-species generative virtual cell modeling.  . https://doi.org/10.64898/2026.09.22.752128
49. EpiZoo: a DNA sequence-aware foundation model for cross-species single-cell epigenomics.  . https://doi.org/10.64898/2026.09.24.754017
50. Scalable querying of human cell atlases via a foundational model reveals commonalities across fibrosis-associated macrophages. bioRxiv 2023. https://doi.org/10.1101/2023.07.18.549537
51. Deep generative modeling of sample-level heterogeneity in single-cell genomics.. Nature methods 2025. https://doi.org/10.1038/s41592-025-02808-x
52. ProtCell: a foundation model for single-cell proteomics.  . https://doi.org/10.64898/2026.10.22.760932
53. Emerging frontiers for AI in single-cell genomics.. Molecular cell . https://doi.org/10.1016/j.molcel.2026.09.014
54. PAST: A multimodal single-cell foundation model for histopathology and spatial transcriptomics in cancer. arXiv.org 2025. https://arxiv.org/abs/2507.06418v1
55. A clinical benchmark of public self-supervised pathology foundation models.. Nature communications 2025. https://doi.org/10.1038/s41467-025-58796-1
56. Cell Painting: a decade of discovery and innovation in cellular imaging.. Nature methods 2024. https://doi.org/10.1038/s41592-024-02528-8
57. VINTER: a generative vision-language model for annotating and interrogating spatial tissues.  . https://doi.org/10.64898/2026.10.01.752251
58. CLM-X: A multimodal single-cell foundation model with flexible multi-way Transformer for unified scRNA-seq and scATAC-seq analysis. bioRxiv 2026. https://doi.org/10.64898/2026.02.17.704943
59. A foundation model integrates spatial proteomics datasets.. Nature cancer . https://doi.org/10.1038/s43018-026-01318-9
60. Chreode: A Cell World Model for One-Step Temporal Dynamics and Perturbation Prediction. arXiv.org 2026. https://doi.org/10.48550/arXiv.2605.28111
61. AROMA: Augmented Reasoning Over a Multimodal Architecture for Virtual Cell Genetic Perturbation Modeling.  2026. https://arxiv.org/abs/2604.20263v1
62. Efficient Fine-Tuning of Single-Cell Foundation Models Enables Zero-Shot Molecular Perturbation Prediction.  2024. https://arxiv.org/abs/2412.13478v2
63. Single-cell foundation models benefit from cross-modal training: adding proteomics data beats parameter scaling. bioRxiv 2026. https://doi.org/10.64898/2026.08.14.744845
64. Predicting transcriptional responses to novel chemical perturbations using deep generative model for drug discovery.. Nature communications 2024. https://doi.org/10.1038/s41467-024-53457-1
65. PerturbNet predicts single-cell responses to unseen chemical and genetic perturbations.. Molecular systems biology 2025. https://doi.org/10.1038/s44320-025-00131-3
66. A deep generative model for deciphering cellular dynamics and in silico drug discovery in complex diseases.. Nature biomedical engineering 2025. https://doi.org/10.1038/s41551-025-01423-7
67. Deep dynamical models of single-cell multiomic velocities predict loss-of-function and rescue perturbations in B cells.. Nature biotechnology . https://doi.org/10.1038/s41587-026-03348-1
68. Perturb-seq: Dissecting molecular circuits with scalable single cell RNA profiling of pooled genetic screens. Cell 2016. https://doi.org/10.1016/j.cell.2016.11.038
69. A multiplexed single-cell CRISPR screening platform enables systematic dissection of the unfolded protein response. Cell 2016. https://doi.org/10.1016/j.cell.2016.11.048
70. Genome-scale perturb-seq in primary human CD4+ T cells maps context-specific regulators of T cell programs and human immune traits.. Cell 2026. https://doi.org/10.1016/j.cell.2026.08.002
71. AI-driven virtual cell models in preclinical research: technical pathways, validation mechanisms, and clinical translation potential.. NPJ digital medicine 2025. https://doi.org/10.1038/s41746-025-02198-6
72. Discovery of a Hematopoietic Manifold in scGPT Yields a Method for Extracting Performant Algorithms from Biological Foundation Model Internals.  2026. https://arxiv.org/abs/2603.10261v1
73. Sparse Autoencoders Reveal Interpretable Features in Single-Cell Foundation Models. bioRxiv 2026. https://doi.org/10.1101/2025.10.22.681631
74. Towards Universal Gene Regulatory Network Inference: Unlocking Generalizable Regulatory Knowledge in Single-cell Foundation Models.  2026. https://arxiv.org/abs/2605.08128v1
75. CauTrigger: deciphering biological system state transitions by hierarchical causal decomposition.. Nature methods . https://doi.org/10.1038/s41592-026-03274-9
76. A pooled Cell Painting CRISPR screening platform enables de novo inference of gene function by self-supervised deep learning.. Nature communications 2025. https://doi.org/10.1038/s41467-025-66778-6
77. Retrieval-Based Evaluation of Cell Painting Feature Spaces Reveals Differences in the Preservation of Biologically Meaningful Phenotypic Similarity.. International journal of molecular sciences 2026. https://doi.org/10.3390/ijms27135727
78. Progress and new challenges in image-based profiling.. Molecular systems biology 2026. https://doi.org/10.1038/s44320-026-00197-7
79. PerturbBridge: Direct Phenotypic Supervision for Cellular Perturbation Generation.  . https://arxiv.org/abs/2610.17066
80. Advancing morphological profiling with self-supervised learning through comparative insights into representation learning of cellular perturbations.. Nature methods . https://doi.org/10.1038/s41592-026-03270-z
81. Exploring genetic interaction manifolds constructed from rich single-cell phenotypes. Science 2019. https://doi.org/10.1126/science.aax4438
82. Single-cell dissection of immune-state architecture across diverse human population cohorts.  . https://doi.org/10.64898/2026.11.17.26366584
83. Deep-learning-based gene perturbation effect prediction does not yet outperform simple linear baselines.. Nature methods 2025. https://doi.org/10.1038/s41592-025-02772-6
84. PertEval-scFM: Benchmarking Single-Cell Foundation Models for Perturbation Effect Prediction. bioRxiv 2025. https://doi.org/10.1101/2024.10.02.616248
85. PerturBench: Benchmarking Machine Learning Models for Cellular Perturbation Analysis. Neural Information Processing Systems 2024. https://doi.org/10.48550/arXiv.2408.10609
86. Benchmarking algorithms for generalizable single-cell perturbation response prediction.. Nature methods 2025. https://doi.org/10.1038/s41592-025-02980-0
87. Benchmarking single-cell foundation models in a zero-shot setting. bioRxiv 2026. https://doi.org/10.64898/2026.08.03.739553
88. Task-dependent Performance of Single-cell Foundation Models under Low Supervision. bioRxiv 2026. https://doi.org/10.64898/2026.04.01.714123
89. VCBench: A Multi-Dimensional Benchmark for Single-Cell Foundation Models. bioRxiv 2026. https://doi.org/10.64898/2026.06.18.733146
90. Harmonised benchmarking of foundation models for single-cell and spatial transcriptomics reveals context-dependent generalisation.  2026. https://arxiv.org/abs/2607.17227
91. Biology-driven insights into the power of single-cell foundation models. Genome Biology 2025. https://doi.org/10.1186/s13059-025-03781-6
92. Systematic evaluation of single-cell foundation model interpretability: attention-derived edge scores add no incremental value over gene-level features for perturbation-target prediction. BMC Genomics 2026. https://doi.org/10.1186/s12864-026-12965-8
93. Benchmarking Static Gene Regulatory Network Reconstruction and Dynamic Transition Probing in Single-Cell Foundation Models. bioRxiv 2026. https://doi.org/10.64898/2026.05.17.725083
94. BioLLM: A standardized framework for integrating and benchmarking single-cell foundation models. bioRxiv 2024. https://doi.org/10.1016/j.patter.2025.101326
95. scArchon: a scalable benchmarking framework for assessing single-cell perturbation models.. Genome biology 2026. https://doi.org/10.1186/s13059-026-04104-z
96. JUMP-lite: Compact, reproducible benchmarking of cell representations.  2026. https://arxiv.org/abs/2608.07632
97. Robustness to nuisance perturbations enables unsupervised evaluation of single-cell foundation models. bioRxiv 2026. https://doi.org/10.64898/2026.08.22.746357
98. Standardized metrics for assessment and reproducibility of imaging-based spatial transcriptomics datasets.. Nature biotechnology 2025. https://doi.org/10.1038/s41587-025-02811-9
99. Counting cells can accurately predict small-molecule bioactivity benchmarks.. Nature communications 2026. https://doi.org/10.1038/s41467-026-68725-5
100. A Systematic Evaluation of Single-Cell Foundation Models on Cell-Type Classification Task. Web Search and Data Mining 2025. https://doi.org/10.1145/3701551.3708811
101. Evaluating the Utilities of Foundation Models in Single‐Cell Data Analysis. bioRxiv 2024. https://doi.org/10.1101/2023.09.08.555192
102. Virtual cells need causal data worlds to explore.. Nature methods . https://doi.org/10.1038/s41592-026-03356-8
103. GenePT: A Simple But Effective Foundation Model for Genes and Cells Built From ChatGPT. bioRxiv 2023. https://doi.org/10.1101/2023.10.16.562533
104. Integrated multimodal cell atlas of Alzheimer's disease.. Nature neuroscience 2024. https://doi.org/10.1038/s41593-024-01774-5
105. PTM-Mamba: a PTM-aware protein language model with bidirectional gated Mamba blocks.. Nature methods 2025. https://doi.org/10.1038/s41592-025-02656-9
