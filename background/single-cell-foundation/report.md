# 单细胞与空间组学基础模型与虚拟细胞 · 方向背景报告

证据 103 篇 · 覆盖度 0.65 · 第 15 轮 · 更新 2026-12-06 · 数字核验删句 3

## 本次变更

- 新增 [15] Single-cell morpho-molecular foundation modeling from histopathology with PAST.
- 新增 [97] Virtual cells need causal data worlds to explore.

## 摘要（TL;DR）

- scGPT 在超 **3300 万**细胞上预训练，经迁移学习后在注释、整合、扰动预测、基因网络推断等任务上表现优异[1]。
- Geneformer 在约 **3000 万**单细胞转录组上以自监督方式学习网络层级并编码进注意力权重，微调后在染色质与网络动力学任务中持续提升准确率，并在有限患者数据下识别出心肌病候选治疗靶点[2]。
- 一项工作用 **2220 万**细胞语料预训练 **400** 个模型、开展 **6400** 次实验，发现性能在数据规模远小于当前训练语料时即趋于平台，且**未观察到明确的数据缩放定律**[3]。
- 对 Geneformer 和 scGPT 在 **5** 个数据集上的零样本测试显示，二者在 AvgBIO 上多数低于 HVG、Harmony、scVI 等简单基线，HVG 在所有指标上优于二者，scGPT 仅在 PBMC 12k 上部分优于 scVI/Harmony[4]。
- 系统评估 scFoundation（**100M** 参数）与 Tahoe-X1（**1.3B** 参数）逐层嵌入后发现，最优层依赖任务与细胞情境：轨迹推断在 **60%** 深度达峰、比最终层高 **31%**，扰动预测最优层随 T 细胞激活状态在 **0–96%** 间漂移，静息细胞反而首层最佳[5]。
- **CellWorld-Small（5.74M）** 在全部 11 个线性探针和 7 个空间基准上超越所有基线，仅用 5% 语料的冻结 Large 模型在 7 个空间基准上超越全部微调基线[6]。
- 70M 参数的 Tahoe-x1 在 48,843 个蛋白质组样本（440 项质谱研究）上训练一个 epoch，就在多数原评测基准上匹配或超过 1B 和 3B 参数的 RNA-only 模型，并提升对 held-out 蛋白扰动基准的迁移，而 RNA-only 缩放未带来同等收益[7]。
- **scContam** 用 MinHash 基因集指纹加基于损失的成员推断攻击（MIA-scFM）逐细胞审计，在四个 scIB 基准与三个 scFM 上发现 **PBMC 3k 与胰腺胰岛图谱分别有 80.4%、77.0% 的细胞指纹 p<0.05**，而截断后的 AIDA v2 与 Tahoe-100M 为 **0%**；MIA AUROC 随模型容量数据比从 **0.494 升至 0.690 再到 0.881** [8]。
- 在四个 Perturb-seq 数据集上，最简单的 **Train Mean** 基线在差分空间取得 **0.711/0.557/0.373/0.628**，优于 scGPT 的 **0.641/0.554/0.327/0.596** 与 scFoundation 的 **0.552/0.459/0.269/0.471**，而结合 GO 特征的随机森林最佳（**0.739/0.586/0.480/0.648**）[9]。
- 该综述将面向肝脏的 **AI 虚拟细胞（AIVC）** 建模归纳为三条互补路线——生成模型、动力学/运输模型与预训练/基础模型，并以扰动响应预测作为跨层评估的切入点 [10]。

## 1 背景与定义

单细胞与空间组学基础模型的方向边界，首先由“预训练—迁移”这一范式划定：模型在大规模转录组或配对多模态数据上以自监督方式学习表征，再适配注释、整合、扰动预测等下游任务[11]。其演化脉络可粗略分为三段：以 scGPT、Geneformer 为代表的**单模态转录组预训练**阶段[1][2]；以 CellFM、scPRINT-2、TranscriptFormer 为代表的**数据规模与物种跨度扩张**阶段[12][13][14]；以及以 PAST、OmiCLIP、mSTAR、CellWorld 为代表的**图像—转录组—空间多模态对齐**阶段[15][16][17][6]。与这条主线并行的是“虚拟细胞”议程：AI 虚拟细胞愿景主张从数据直接学习细胞行为、无需显式规则，并要求模型具备预测、生成、可查询三类能力[18]；Virtual Cell Challenge 则把扰动响应预测转化为开放循环基准[19]。**因此本方向的核心问题不是“能否建模细胞”，而是“何种预训练目标、何种表征层级、何种评估协议能支撑对未见扰动的可信预测”**。

扰动数据资源构成了这一方向的训练底座，也决定了任务的可定义边界。Perturb-seq 把单细胞 RNA-seq 与 CRISPR 扰动结合，使扰动靶点、基因 signature、细胞状态与遗传互作可在同一读出中识别[20]；CROP-seq 通过把 gRNA 盒插入慢病毒 3'LTR 使其成为可检测 mRNA，实现池化筛选的单细胞读出[21]；基因组规模 Perturb-seq 进一步把筛选扩展到靶向所有表达基因、覆盖 **>2.5 million human cells**[22]。在化学扰动侧，Tahoe-100M 提供 **超过1亿细胞**、50 个细胞系与 379 种化合物的图谱[23]，PRnet 构建覆盖 **88 细胞系、52 组织**的扰动图谱[24]。空间维度上，Perturb-FISH 把 MERFISH 与 gRNA 原位扩增结合，使扰动与转录组可在空间背景下同时解码[25]。**这些资源的口径差异极大——细胞数、个体数、化合物数、读出模态各不相同，跨资源直接比较规模或性能并不成立**，这也是该方向评测争议的结构性来源之一。

“虚拟细胞”作为方向标签，其内涵在文献中尚未收敛，至少存在三种可区分的主张。其一是**生成式状态转移**：把扰动响应建模为从对照细胞群体到处理细胞群体的分布传输，SCALE 以集合感知编码器加条件 DiT 绕开细胞级匹配假设[26]，Chreode 则以结构化残差转移算子做一步式状态预测[27]。其二是**知识增强的扰动推理**：AROMA 整合文本证据、图拓扑与蛋白序列特征建模扰动—靶依赖，并配套 PerturbReason 数据集（**>498k 样本**）[28]。其三是**可解释规则驱动的机制模型**：细胞行为假设语法主张把自然语言陈述的细胞规则一一映射为数学方程，以可解释与可复现换取覆盖范围[29]。**三者的方法论张力在于：前两类以规模与泛化换取机制透明度，第三类以显式规则换取可验证性，目前尚无统一框架能同时满足预测广度与机制可解释性**。可信虚拟细胞的路线图进一步指出，静态图谱、仅转录组读出与分布内基准不足以预测新条件下的细胞行为，评估应转向泛化到未见细胞类型与扰动[30]。

该方向的评估标准正在被系统性重写，且否定性证据与肯定性证据同样构成方向定义的一部分。一方面，多项独立评测报告基础模型在扰动预测上未跑赢简单基线：Train Mean 在四个 Perturb-seq 数据集上优于 scGPT 与 scFoundation，结合 GO 特征的随机森林最佳[9]；在 K562 CRISPRa 上 scGPT、scFoundation、GEARS、CPA 均未超过加性基线[31]；参数无关的简单线性流程在多个基准上取得 SOTA 或近 SOTA，并在分布外任务上超越基础模型[32]。另一方面，这些结论本身受到方法学挑战：有研究在 **14 个数据集、18 个指标**上发现 MSE、Pearson Δ 等常用指标校准不良，在良好校准的指标下深度学习扰动模型可以优于无信息基线[33]；EL-PERTURB 指出随机划分掩盖系统性失效模式，模型在真实 OOD 条件下泛化失败[34]。**争议焦点已从“模型是否有效”部分转移到“指标与划分是否具备区分力”，这使基准设计本身成为该方向的一等研究问题**。预训练污染审计进一步表明，零样本高分可能反映预训练暴露而非泛化：PBMC 3k 与胰腺胰岛图谱分别有 **80.4%、77.0%** 的细胞指纹 p<0.05，而截断后的 AIDA v2 与 Tahoe-100M 为 **0%**[8]。

机制可解释性证据则从模型内部限定了“虚拟细胞”当前的能力边界。SAE 分解显示模型内化了有组织的生物学知识，但仅 **3/48（6.2%）** 转录因子显示调控靶标特异性[35]；注意力评估框架发现注意力对扰动预测无增量价值，平凡基因级基线 AUROC 达 **0.81–0.88**，优于注意力边的 **0.70**[36]；因果电路追踪报告约 **53%** 生物一致性与 **65–89%** 抑制主导，但 CRISPRi 基因级验证方向准确率仅 **56.4%**，被解读为编码共表达而非因果调控[37]。与之形成张力的是，从 scGPT 内部提取的紧凑造血算法在 **Tabula Sapiens 564,253** 细胞上伪时间深度排序 **|ρ|=0.439**，优于次优的 0.331[38]；GRN 泛化工作则绕开“模型是否已编码调控”的争论，用虚拟值扰动与梯度轨迹从冻结模型蒸馏可泛化基因间特征[39]。**这些结果共同指向一个方向性判断：现有预训练目标更擅长捕获共表达与细胞身份结构，而非因果调控逻辑；把模型内部结构外部化为可迁移算法，可能比继续扩大预训练规模更接近“虚拟细胞”的实用目标**。

## 2 方法学


### 2.1 单细胞基础模型

单细胞基础模型的主流路线，是用 Transformer 在千万至亿级细胞转录组上做自监督预训练，再把学到的表征迁移到注释、整合、扰动预测等下游任务。**scGPT** 在超 **3300 万**细胞上预训练，经迁移学习后在注释、整合、扰动预测、基因网络推断等任务上表现优异[1]；**Geneformer** 在约 **3000 万**单细胞转录组上以自监督方式学习网络层级并编码进注意力权重，微调后在染色质与网络动力学任务中持续提升准确率，并在有限患者数据下识别出心肌病候选治疗靶点[2]。两者都把细胞类比为句子、基因类比为词元[11]。这一范式随后沿数据规模继续扩张：**CellFM** 预训练于 **1 亿**人类细胞[12]，**scPRINT-2** 覆盖 **3.5 亿**细胞、**16** 个物种[13]，**TranscriptFormer** 用多达 **1.12 亿**细胞、**12** 个物种、跨越 **15.3 亿年**进化的数据训练[14]。

但"更大数据必然更好"这一假设受到直接检验。一项工作用 **2220 万**细胞语料预训练 **400** 个模型、开展 **6400** 次实验，发现性能在数据规模远小于当前训练语料时即趋于平台，且**未观察到明确的数据缩放定律**[3]。这提示模型容量、数据规模与算力需要平衡，而非单纯堆数据。

更尖锐的争议来自零样本评估。对 Geneformer 和 scGPT 在 **5** 个数据集上的零样本测试显示，二者在 AvgBIO 上多数低于 HVG、Harmony、scVI 等简单基线，HVG 在所有指标上优于二者，scGPT 仅在 PBMC 12k 上部分优于 scVI/Harmony[4]。这与前述微调场景下的优异表现形成对照，说明**预训练表征的泛化能力高度依赖是否允许下游微调**，也解释了综述所指出的早期模型在实验生物学家中应用有限[40]。

另一条被忽视的维度是**用哪一层表征**。系统评估 scFoundation（**100M** 参数）与 Tahoe-X1（**1.3B** 参数）逐层嵌入后发现，最优层依赖任务与细胞情境：轨迹推断在 **60%** 深度达峰、比最终层高 **31%**，扰动预测最优层随 T 细胞激活状态在 **0–96%** 间漂移，静息细胞反而首层最佳[5]。这直接挑战了基准中普遍默认取最终层的做法。

架构层面的分歧同样明显。**RegFormer** 认为 Transformer 在序列长度与长程依赖上有局限，改用融合基因调控网络先验的 Mamba 状态空间建模，在 **2500 万**人类细胞上预训练，并在细胞注释、GRN 重建、遗传扰动预测和药物响应建模上持续优于 scGPT 和 Geneformer[41]。**scDifformer** 则在预训练与微调之间插入扩散驱动后训练阶段，在 **7** 个组织及多项独立研究中提升跨数据集表现，尤其在强批次效应下，并支持空间转录组 spot 去卷积[42]。

检索与相似度是另一类子问题。**SCimilarity** 用深度度量学习同时优化监督三元组损失与无监督重构损失，早期版本在 **2270 万**细胞、**399** 项研究上训练[43]，后续版本扩展到 **2340 万**细胞、**412** 项研究（**56** 训练/**15** 测试数据集），在查询敏感性与整合性能间取得最佳平衡（**β=0.001**）[44]；其局限在于依赖 Cell Ontology 注释质量，部分细胞类型关系模糊[44]。在样本层面，**MrVI** 用层次深度生成模型与交叉注意力建模样本协变量效应，无需先验聚类即可识别样本分组并做无注释差异表达/丰度分析[45]。

跨物种与跨模态是近期扩张最快的方向。**Speciesformer** 在含 **1.31 亿**细胞的 SpeciesCorpus 上预训练，目标是把进化表征学习与虚拟细胞状态生成结合，区分保守原理与物种/组织/细胞环境特异变异，但尚未给出定量基准结果[46]。**LucaCell** 以预训练 mRNA 序列嵌入表示基因而非固定基因注释，将表达离散化为 bin 后用 Transformer 编码，在 **8500 万**人类和小鼠单细胞上预训练，实现人、小鼠、狐猴肾脏数据的跨物种跨模态迁移，并能无比对区分 **50 多种**细菌且保留种内结构[47]。**EpiZoo** 把百万维单细胞表观基因组谱转为紧凑"细胞句子"，以摆脱对基因组坐标和单一物种的依赖[48]。**ProtCell** 则把基础模型推进到单细胞蛋白组学，基于 **98** 个数据集约 **3.8 亿**细胞预训练，通过掩码丰度建模连接碎片化蛋白组谱并推断未测量的细胞毒性蛋白程序[49]。

总体看，该领域已从"能否用生成式预训练建模细胞"转向"何种预训练数据、架构与评估方式真正有用"。证据间的张力集中在三点：微调后的优越性能与零样本下不及简单基线的落差[1][4]、数据规模扩张与缩放定律缺失的矛盾[12][3]、以及默认最终层表征与任务依赖最优层的冲突[5]。综述亦指出，单细胞表观/多组学检测与 Perturb-seq 正在带来新的建模机会[40]。

### 2.2 空间与多模态模型

空间与多模态模型的第一条主线是把组织学图像与空间转录组配对，学习跨模态表征。**PAST** 在约 **2000 万**个配对细胞图像-转录组实例（49 个组织切片、15 种肿瘤/组织背景）上联合编码细胞形态与基因表达，可从常规 H&E 切片实现单细胞基因表达预测、虚拟免疫组化和多模态生存分析 [15]；其 arXiv 版本称训练覆盖泛癌多种肿瘤类型与组织背景，并在多种癌症下游任务中超越现有方法 [50]。**OmiCLIP** 走的是另一条技术路线：把转录组数据转成“基因句子”，用 CLIP 对比学习对齐 H&E 图像与基因表达，基于 **220 万**组织 patch、1007 样本、32 器官的 ST-bank 训练，并配套 Loki 平台提供组织对齐、注释、细胞分解、检索与基因预测五项功能，在 5 个模拟、19 个公开和 4 个内部数据集上对比 22 种 SOTA 方法 [16]。两者都依赖配对图像-转录组数据，OmiCLIP 明确指出这一依赖是其泛化性待验证的原因 [16]。

病理基础模型一侧的进展更多体现为规模与模态的扩张。**mSTAR** 同时纳入病理切片、专家报告和基因表达三种模态，在 26,169 个切片-模态对、10,275 名患者、32 个癌种、1.16 亿 patch 上预训练，采用先切片级对比学习训练聚合器、再把全切片上下文注入 patch 特征提取器的两阶段策略，在 15 类 97 项任务中表现优异，并显示多模态预训练可用更少数据达到竞争性能 [17]。与之相对，临床基准工作系统比较了 CTransPath、Phikon、UNI、Virchow 等公开自监督病理模型的参数量、算法与训练数据，评估下游临床任务性能，并指出数字病理数据缺乏与 WSI 算力需求是主要瓶颈 [51]。更早的 Cell Painting 综述则代表图像型 profiling 的传统路径：2013 年提出的显微细胞标记检测经协议优化、特征提取改进与批次校正增强，可捕获细胞对扰动的响应并用于解析化合物作用机制与毒性，未来方向是整合其他高内涵数据类型 [52]。

空间转录组基础模型内部出现了明确的预训练目标之争。**CellWorld** 批评现有 ST 基础模型以重建被掩码的基因身份或表达值为目标，可能鼓励复制测定特异的技术变异、限制表征可迁移性，因而把预测目标改为潜在细胞表征（JEPA 式），用空间 Transformer 建模细胞交互、以可见上下文加部分表达提示预测被掩码细胞；预训练 4 个变体（5.74M–94.56M 参数），其中 **CellWorld-Small（5.74M）** 在全部 11 个线性探针和 7 个空间基准上超越所有基线，仅用 5% 语料的冻结 Large 模型在 7 个空间基准上超越全部微调基线 [6]。该工作还给出一个反直觉结论：空间迁移依赖生物来源多样性与充分优化，而非细胞数量 [6]。**NexuST** 则选择分层路线，反复交错基因级分子建模与细胞级空间建模使两层在端到端预训练中相互优化，构建 HumanST-46M（72 个数据集、11 个器官、三种成像平台、4570 万人类细胞），在四个留出数据集约 260 万细胞上于细胞类型注释、区域预测、基因恢复等任务达到 SOTA 或具竞争力 [53]。**VINTER** 把问题推向生成式视觉语言建模，在 145 万组织学-文本对上对齐，将组织学图像、实测基因表达和空间邻域作为单一序列读取，输出每个组织类别的概率，并因基因以文本形式输入而可在固定图像下编辑分子证据；联合三源信息后其组织注释精度优于空间域方法和空间基础模型 [54]。这三项工作对“预训练该预测什么”给出了不同答案——潜在表征、分层交错、文本化分子证据——彼此尚未在同一基准上直接对照。

多模态单细胞整合模型提供了另一类可迁移的技术组件。**MultiVI** 用 VAE 分别建模基因表达与染色质可及性，通过惩罚使两模态潜空间对齐并模块化扩展至表面蛋白，能整合单模态数据集、提供校准的不确定性估计、准确估计缺失模态的差异表达/可及性，并在相关群体存在时实现样本外预测，已集成于 scvi-tools [55]。**CLM-X** 基于多路 Transformer 与统一 token 化、分阶段掩码重建预训练，在百万级单模态与多模态数据上训练，支持 RNA-only、ATAC-only 和配对 RNA-ATAC 输入，在五个下游任务和 10 个数据集上持续超越现有多模态方法与单模态基础模型，RNA-ATAC 跨模态翻译和扰动预测优势明显 [56]。**moscot** 则从最优传输角度处理时序、空间与时空映射，统一 W、GW、FGW 三类 OT 问题并支持多模态与图谱规模数据，在 170 万细胞小鼠胚胎等数据上实现对齐，计算时间与内存较既往 OT 工具降数个数量级，并实验验证 NEUROD2 调控 epsilon 细胞形成 [57]。

真实组织数据上的图谱构建与基准评测揭示了这些模型的落地边界。平台层面，对 Stereo-seq v1.3、Visium HD FFPE、CosMx 6K、Xenium 5K 四个亚细胞分辨率平台在结肠腺癌、肝细胞癌、卵巢癌连续切片上的统一评测，以 CODEX 蛋白和 scRNA-seq 为真值，发现各平台在灵敏度、特异性、扩散控制、细胞分割、注释、空间聚类及转录本-蛋白对齐上差异显著，但结论受限于仅 3 种肿瘤、4 个平台 [58]。分割环节同样不稳定：对 11 种基于图像、转录组和多模态的细胞分割方法跨 5 种 ST 技术、15 个数据集、12 种人鼠组织的基准测试显示，方法间在分割质量、转录本回收、细胞组成、形态、表达纯度和空间组织上存在显著差异 [59]。这些评测共同说明，上游平台与分割的差异会直接传导到下游模型比较，跨研究数字不宜直接比高低。

### 2.3 扰动响应与虚拟细胞

扰动响应预测正从静态的“对照—处理”映射转向对细胞状态转移过程的建模。SCALE 把对照与处理细胞视为非配对的细胞群体集合，用集合感知编码器加条件 DiT 学习潜在传输，从而绕开细胞级匹配这一在实验中并不成立的假设，在 CRISPR 数据七项指标上全面超越竞争方法，并预测出经三供体 PBMC 实验验证的细胞因子差异 [26]。Chreode 则把分布演化从推理时移到训练时，用结构化残差转移算子做一步式状态转移预测，在 240 万细胞小鼠胚胎图谱上预训练后，作为 GEARS 的可迁移嵌入将 Norman Perturb-seq 的 DE20 MSE 从 **0.2121 降至 0.1858（相对提升 12.4%）** [27]。两者都强调分布级而非均值级预测，但 SCALE 明确指出现有分布级学习对扰动特异性的监督较弱 [26]。

在扰动表征的粒度上出现了直接分歧。STRAND 批评基因级扰动模型把同一基因不同位点（不同转录起始位点与调控元件）的干预坍缩为同一表征，转而以调控 DNA 序列编码为条件参数化条件传输，在 K562、Jurkat、RPE1 上低样本判别分提升达 **33%**，新细胞系迁移 Pearson 提升达 **0.14**，基因组覆盖从约 1.5% 扩至约 95% [60]。与之相对，PerturbNet 走的是学习扰动与细胞状态联合表征、预测未见化学与遗传扰动所致细胞状态分布的路线，并以 scGen、CPA、chemCPA、GEARS、Biolord 为对照，强调捕捉状态选择性效应而非仅均值 [61]。二者分歧的实质是：扰动身份应由其分子/序列细节定义，还是可由学习到的扰动嵌入泛化。

利用预训练单细胞基础模型做扰动预测成为一条并行主线。一条路线是轻量适配：药物条件适配器仅训练 **不到 1% 参数**，在全部泛化设置达 SOTA，新细胞系少样本与零样本泛化显著优于基线，但其扰动数据仅覆盖数百分子、少数细胞系 [62]。另一条路线是扩大扰动预训练本身：Tahoe-x1 在含 Tahoe-100M 扰动图谱的大规模数据上预训练，参数规模最高 **30 亿**，采用含药物 token 的掩码表达生成目标联合学习基因、细胞与化合物表示，在基因必需性、癌症标志基因、细胞类型分类和留出情境扰动响应预测四项基准上均达 SOTA，计算效率较先前细胞状态模型提升 3–30 倍 [63]。值得注意的是，跨模态继续预训练的结果对“规模至上”构成挑战：70M 参数的 Tahoe-x1 在 48,843 个蛋白质组样本（440 项质谱研究）上训练一个 epoch，就在多数原评测基准上匹配或超过 1B 和 3B 参数的 RNA-only 模型，并提升对 held-out 蛋白扰动基准的迁移，而 RNA-only 缩放未带来同等收益 [7]。

化学扰动方向已有较完整的生成式建模与实验闭环。PRnet 以 SMILES 与剂量构建扰动嵌入、结合未扰动表达谱生成响应分布，在新化合物、通路和细胞系预测上优于替代方法，实验验证了小细胞肺癌与结直肠癌候选化合物，并构建覆盖 **88 细胞系、52 组织**的扰动图谱、为 **233 种疾病**推荐药物 [24]。UNAGI 则针对疾病时间序列单细胞数据，用 VAE-GAN 无监督解析细胞动力学并整合 CMAP 药物数据库做计算机药物筛选，对照 Seurat、SCANPY、scVI、scGPT、GEARS 等方法，输出交互式可视化 [64]。两者的共同局限是虚拟扰动结果仍需湿实验确认 [64]。

遗传扰动方面，多模态与知识增强被用于提升可解释性与零样本稳健性。AROMA 整合文本证据、图拓扑与蛋白序列特征建模扰动—靶依赖，构建 PerturbReason 数据集（**>498k 样本**）与两个知识图谱，在多细胞系超越现有方法，并在未见细胞系零样本与知识稀疏长尾场景下保持稳健，权重与代码公开 [28]。DynaVelo 用生成式神经常微分方程从单细胞多组学数据学习基因表达与转录因子 motif 活性的联合动态，重现野生型小鼠生发中心 B 细胞的体内分叉动态，揭示 Arid1a 和 Ctcf 杂合缺失下的动态变化，并通过计算机扰动恢复已知 TF-基因边、预测突变体中受破坏的边，验证限于 B 细胞体系 [65]。AROMA 的局限恰在于依赖知识图谱与检索质量，长尾与知识稀疏场景仍受限 [28]。

实验数据侧的进展为上述模型提供了训练与检验基础。Perturb-seq 将单细胞 RNA-seq 与 CRISPR 扰动结合，在约 **20 万**免疫细胞和细胞系中准确识别扰动靶点、基因 signature、细胞状态与遗传互作 [20]；同一技术用于未折叠蛋白反应解剖，经两个全基因组 CRISPRi 筛选鉴定约 **100 个**命中基因，解耦三条 UPR 分支并发现转位子与 IRE1α 的隔离反馈环 [66]。CROP-seq 通过将 gRNA 盒插入慢病毒 3'LTR 使其成为可检测的 mRNA，实现池化筛选的单细胞转录组读出，验证显示编辑效率与 LentiGuide-Puro 高度相似、多数细胞可分配单一 gRNA [21]。最新的全基因组扰动在 4 名供体 **2200 万**原代 CD4+ T 细胞上覆盖静息与刺激态，发现调控因子及所控基因程序随刺激条件大幅变化，并提名极化与衰老表型调控因子、关联自身免疫病风险 [67]。

评估标准与建模范式本身也在被重新定义。Virtual Cell Challenge 作为 Arc Institute 的循环开放基准，提供评估框架、专用数据集与竞赛平台以加速扰动响应预测模型开发 [19]。有观点主张虚拟细胞模型只有在数据、模型设计、基准与实验验证之间的证据链被明确时才具决策相关性，并批评静态图谱、仅转录组读出与分布内基准不足以预测新条件下的行为，评估应转向泛化到未见细胞类型与扰动 [30]。与之呼应，AI 虚拟细胞愿景提出多尺度、多模态大神经网络应具备预测、生成、可查询三大能力，并指出多尺度建模、海量互作组件与非线性动力学仍是挑战 [18]；临床前转化综述则强调以 CRISPR 与类器官实验构成闭环验证，监管接受、数据隐私与可解释性仍是障碍 [68]。

还有一类工作把可解释性放在建模之前。细胞行为假设语法主张用自然语言陈述的“细胞规则”一一映射为数学方程，既支持专家知识驱动也支持从空间转录组数据参数化，案例覆盖肿瘤生长、侵袭、免疫治疗响应与脑发育，其代价是依赖标注细胞状态与规则质量、复杂系统参数化仍具挑战 [29]。这与前述以黑箱生成模型追求预测广度的路线形成方法论张力：前者以可解释与可复现换取覆盖范围，后者以规模与泛化换取机制透明度。

### 2.4 机制可解释性与表征分析

机制可解释性工作大体沿两条技术路线展开：以稀疏自编码器（SAE）分解模型激活，和以注意力/电路追踪定位计算结构。前者在 **Geneformer V2-316M（18层，d=1152）** 与 **scGPT whole-human（12层，d=512）** 各层残差流上训练 TopK SAE，分别得到 **82525** 与 **24527** 个特征，其中 **99.8%** 的特征在 SVD 下不可见，29–59% 可注释到通路；但仅 **3/48（6.2%）** 转录因子显示调控靶标特异性，多组织对照下为 10.4%，作者据此认为模型表示是瓶颈、调控逻辑编码极少 [35]。在三个模型（scGPT、scFoundation、Geneformer）隐藏表示上训练的 SAE 则揭示出多样生物与技术信号，且不同训练协议与架构的编码方式不同；这些特征具有功能后果——抑制批次特征改善整合并保留生物信号，激活药物特征使对照细胞呈浓度依赖地向药物扰动状态转变 [69]。

注意力与电路层面的证据对“模型是否编码调控逻辑”给出更悲观的判断。一个含 **37 项分析、153 个统计检验**、覆盖四种细胞类型与两种扰动模态的评估框架发现，注意力模式确有分层组织（早期层偏蛋白-蛋白相互作用、晚期层偏转录调控），但对扰动预测无增量价值：平凡基因级基线 AUROC 达 **0.81–0.88**，优于注意力/相关性边的 **0.70**，成对边分数增量为零，消融调控头亦无退化，而 CSSI 可将 GRN 恢复提升至多 **1.85×** [36]。因果电路追踪（消融 SAE 特征测下游响应，4 条件、**96,892** 条边、**80,191** 次前向）在 Geneformer 与 scGPT 上均观察到约 **53%** 生物一致性与 **65–89%** 抑制主导，且不随架构与细胞类型变化，跨模型共识 **1,142** 个域对（10.6 倍富集）；但 CRISPRi 基因级验证方向准确率仅 **56.4%**，被解读为编码共表达而非因果调控 [37]。对 Geneformer 的穷举电路追踪进一步指出选择性采样会引入偏差：L5 层全部 **4065** 个活跃 SAE 特征得到 **1,393,850** 条显著下游边，较选择性采样扩大 **27 倍**；三阶冗余比 0.59 低于配对 0.74 且呈零协同，L17 特征 **100%** 推向成熟而 L0/L11 为 0.00–0.58，显示层位置决定分化方向性 [70]。

与上述“调控逻辑稀缺”的判断形成张力的，是从模型内部提取可用算法的尝试。有研究从 scGPT 中提取出紧凑的造血算法，在 **Tabula Sapiens 564,253** 细胞上伪时间深度排序 **|ρ|=0.439**，优于次优的 0.331，CD4/CD8 与单核/巨噬 AUROC 分别为 **0.867** 与 **0.951**，且比 MLP 探针快 **34.5 倍**、参数少约 **1000 倍**，但作者承认主要在造血系统验证、其他生物学过程泛化有限 [38]。另一条路线则绕开“模型是否已编码调控”的争论：观察到 scFM 在 GRN 推断上表现不佳（重建式预训练未显式捕获调控信号，现有零样本方法有时不及随机预测），转而用虚拟值扰动与梯度轨迹从冻结模型中蒸馏可泛化基因间特征，并配套提出面向未见基因/数据集的 GRN 泛化基准 [39]。在因果建模一侧，CauTrigger 将 do-calculus 整合进分层深度潜变量模型，分离因果与虚假潜因子、递归重建调控层级，在合成与真实多层调控数据集上优于现有方法，但其依赖观察数据的因果假设、真实数据验证范围有限 [71]。总体而言，SAE 与电路追踪证据一致指向“有组织的生物学知识、有限的因果调控逻辑”，而算法提取与蒸馏式方法表明模型内部仍存在可被外部读出并利用的结构，二者之间的分歧主要在于所测对象是模型自身的因果计算还是可迁移的统计结构。

### 2.5 形态与图像表型基础模型

图像表型基础模型的核心问题是如何把显微图像转成可复用的形态表征，并保证这种表征保留任务相关的生物学关系。Cell Painting 与 pooled 光学 CRISPR 筛选结合的自监督平台 CellPaint-POSH 在 **163,090 个单细胞**上学习形态表征，其自监督机器学习特征在基因功能预测上优于专家形态特征，形态表型可按已知功能聚类基因并在无通路报告基因时揭示基因关联网络 [72]。但特征空间的质量并不自动等于生物学关系的恢复：在 U2OS JUMP-MOA 参考板 90 个化合物上的零样本检索评估中，CellPaintSSL、OpenPhenom、uniDINO 的活性阳性数分别为 **85/90、81/90、82/90**，CellPaintSSL 的活性 mAP 显著高于另两者（p<0.0001），而 MOA 注释只被部分恢复且因模型而异 [73]。这一差异提示，预训练表征的优劣需按下游任务分别检验，不能由单一指标外推。

在表征学习路线与评测基准上，工作之间存在明显的方法分歧。系统评估对比式（DINO）、掩码生成式（MAE、iTPN）与混合式（DINOv2）自监督模型的研究，用 JUMP-CP 全部未标注化学扰动数据（**119,876 化合物、约 177 万图像、7 个实验室**）预训练，在 JUMP-Target2 留出集上最佳 SSL 模型在化合物重复检索上优于 CellProfiler [74]；综述则给出 **CLOOME 零样本 MoA top-10 准确率 61.3% 对比 CellProfiler 24.5%**，同时指出部分场景手工特征仍具竞争力，时序与 3D 数据方法、质控标准及特征解释尚不成熟 [75]。生成方向上的 PerturbBridge 把扰动特异性表型监督直接放进训练，在 BBBC021 上 MoA 准确率为 CellProfiler **77.8%**（较 CellFlux 高 5.7 点）、DINOv2 **74.9%**（高 7.5 点），JUMP Hit@10 为 **12.15%**、中位秩 74，AllenCell Hit@1 为 **69.29%** [76]。这些结果分别来自不同数据集与评测协议，彼此不宜直接比高低，共同点在于都把**表型监督或任务感知评估**作为提升形态表征可用性的关键环节。

## 3 数据与资源

在扰动筛选数据方面，**Perturb-seq** 已从局部筛选扩展到基因组规模：一项工作报告了靶向所有表达基因的 CRISPRi 筛选，覆盖 **>2.5 million human cells**，在 K562 与 RPE1 两个细胞系中测定数千个敲低扰动，并据此研究 RNA 剪接、分化、染色体不稳定等多维表型 [22]。与之互补的是基于同一类 pooled Perturb-seq 数据的分析框架，将高维单细胞表型构建为细胞状态流形，用于调控通路排序与遗传互作的系统分类 [77]。两者的差异在于前者强调筛选规模与表型广度，后者强调从既有筛选中提取互作机制；前者亦自陈局限为仅两个细胞系、CRISPRi 为敲低而非敲除、表型限于转录组 [22]。

空间维度上，**Perturb-FISH** 将 MERFISH 与 gRNA 原位扩增结合，在空间背景下同时解码扰动与转录组，并在 LPS 刺激巨噬细胞中与匹配的 Perturb-seq 数据比较，验证敲除效应的一致性，进而分析细胞密度与邻居扰动的影响，还结合钙成像用于 ASD 风险基因 CRISPRi 筛选并在肿瘤异种移植 3D 组织中验证 [25]。其方法学限制是 gRNA 仅 20bp、无法如 mRNA 般平铺，需原位扩增 [25]。在组织尺度图谱上，全小鼠脑 MERFISH 成像 **约800万细胞**、>1100 基因并整合 scRNA-seq，鉴定 >5000 转录簇与约 300 主要细胞类型，注册到小鼠脑共坐标框架以量化各脑区细胞组成 [78]；其局限为仅小鼠脑、基因面板有限需整合 scRNA-seq [78]。

面向虚拟细胞所需的训练资源，**Tahoe-100M** 构建了 **超过1亿细胞**、覆盖 50 个人细胞系与 379 种化合物的单细胞药物扰动图谱，采用 3D 球状体混合细胞系、24 小时三剂量处理与池化测序，覆盖约 56,000 细胞系-药物-剂量组合，并报告基因型特异药物响应与细胞周期相关化合物效应 [23]；该摘要未提供模型训练与验证细节 [23]。群体尺度上，CARDINAL 项目构建覆盖成年生命历程的外周血单细胞图谱，纳入两个英国队列 **6003名个体** 的近1000万免疫细胞，用以解析衰老、环境暴露、感染史与疾病对免疫变异的影响 [79]。在资源整合层面，有综述提出细胞图谱正从数据收集走向图谱整合，并将作为细胞普查、3D 图谱、基因型-表型连接、4D 发育图谱及生物学基础模型五种用途，最终指向统一基础模型 [80]。需注意上述图谱在物种（小鼠脑 vs 人细胞系/外周血）、规模口径（细胞数、个体数、化合物数）与读出模态上各不相同，不宜直接比较高低。

## 4 应用与结果

现有肝脏单细胞与空间图谱已能高分辨率刻画健康与病变肝脏，包括肝细胞小叶带化、纤维化巨噬细胞—星状细胞生态位、胆管细胞反应、免疫重塑及肝细胞癌生态系统，但这些图谱本身只能显示细胞状态出现的位置，无法预测肝损伤是否进展，也无法预测肝脏对未经测试的药物、毒物或遗传扰动的响应。该综述据此将面向肝脏的 **AI 虚拟细胞（AIVC）** 建模归纳为三条互补路线——生成模型、动力学/运输模型与预训练/基础模型，并以扰动响应预测作为跨层评估的切入点 [10]。

在证据分层上，该文将现有工作梳理为直接肝脏验证、含肝脏基准、通用单细胞证据与概念应用四类，指出已发表模型仅展示了图谱整合、轨迹推断、可迁移表示、回顾性响应程序等单个组件，**尚无经前瞻验证的肝脏模拟器**；其提出的评估框架要求覆盖供体、病因、分期与平台等维度 [10]。

## 5 评测、可复现性与争议

单细胞基础模型的评测正从「下游任务跑分」转向对评测本身的方法论审查，最尖锐的一类问题是基准与预训练语料的重叠。**scContam** 用 MinHash 基因集指纹加基于损失的成员推断攻击（MIA-scFM）逐细胞审计，在四个 scIB 基准与三个 scFM 上发现 **PBMC 3k 与胰腺胰岛图谱分别有 80.4%、77.0% 的细胞指纹 p<0.05**，而截断后的 AIDA v2 与 Tahoe-100M 为 **0%**；MIA AUROC 随模型容量数据比从 **0.494 升至 0.690 再到 0.881** [8]。这提示零样本高分可能反映预训练暴露而非泛化，但作者也指出生产级 scFM 抗实例记忆，分布污染需单独检测 [8]。

第二类争议是「基础模型是否必要」。多项独立评测在扰动预测上得到一致的否定性结论：在四个 Perturb-seq 数据集上，最简单的 **Train Mean** 基线在差分空间取得 **0.711/0.557/0.373/0.628**，优于 scGPT 的 **0.641/0.554/0.327/0.596** 与 scFoundation 的 **0.552/0.459/0.269/0.471**，而结合 GO 特征的随机森林最佳（**0.739/0.586/0.480/0.648**）[9]。另一项在 K562 CRISPRa（224 扰动、19,264 基因）上的比较中，scGPT、scFoundation、GEARS、CPA 均未超过加性基线，遗传互作预测也不优于 no change 基线 [31]。PertEval-scFM 进一步显示零样本 scFM 嵌入未持续优于基线，尤其在分布偏移下 [81]；对 27 种方法、29 个数据集、6 类指标的系统评测同样对基础模型的真实效力存疑，并强调细胞上下文嵌入的必要性 [82]。

不过这一否定结论本身也受到方法学挑战。有研究提出阳性对照基线与指标校准框架，在 **14 个数据集、18 个指标**上发现 MSE、Pearson Δ 等常用指标校准不良，降低了对阳性模型性能的敏感性；在良好校准的指标下，深度学习扰动模型可以优于无信息基线 [33]。这与前述「不如简单基线」的结论构成直接张力，争议焦点从模型能力转移到指标是否具备区分力。划分策略同样关键：EL-PERTURB 用分层分布外划分在必需基因与全基因组 Perturb-seq 上压力测试 **6 类架构的 20 个模型**，指出随机划分掩盖了系统性失效模式，模型在真实 OOD 条件下泛化失败 [34]。PerturBench 则报告广泛使用模型存在模式崩溃，秩指标可补充 RMSE，且无单一架构明显占优、简单架构具竞争力并随数据规模良好扩展 [83]。

在细胞类型注释与整合等非扰动任务上，结论更为分裂。零样本评测 scGPT、SCimilarity、UCE、Transcriptformer 发现注释任务多数数据集上传统基线最强，蛋白表达预测中基础模型更准（SCimilarity 误差最低、Transcriptformer 相关性最高），整合任务基础模型中等而 scVI 更佳 [84]。另一项三模型三数据集评测却报告 **scFoundation 持续最佳**，Geneformer 表现差甚至不如基线 [85]；低监督条件下七模型对比中，CellPLM 在聚类、注释与批次校正领先，scMulan 在扰动预测领先，PCA 在重建领先，且 **7 个基础模型中仅 1 个聚类、3 个批次校正、4 个注释、0 个重建、6 个扰动预测**超过最强经典基线 [86]。这些数字来自不同数据集与任务设计，不能横向比高低，但共同指向排名对任务与监督条件的强依赖。

跨模态统一评测进一步削弱了「全能模型」叙事。对 Nicheformer、CellPLM、scGPT-spatial、GenePT、scELMo、Novae 六模型的统一框架显示无模型全面领先：表达训练的细胞级 Transformer 擅长细胞身份，空间/图模型保留组织结构，语言嵌入在部分扰动指标有竞争力，排名随模态、预处理、token 化、生物先验、域偏移与指标而变化 [87]。VCBench 把四个虚拟细胞框架综合为七个能力维度，在五个可测维度上以预注册线性/最近邻基线对比 Geneformer、scGPT、UCE、TranscriptFormer、Arc State，发现**基线在 5 维中 4 维追平或超越所有基础模型**，仅 TranscriptFormer 在 RNA 到蛋白预测上以 **53% Pearson** 超过最强基线；多尺度整合与 in silico 实验两维度结构上无法端到端测试 [88]。

可解释性方面出现了明确的否定证据。两层评估框架在 2 种架构、4 种细胞类型、2 种扰动模态下做 **153 项统计检验**并配合因果消融，发现注意力边分数相对基因级特征无增量价值，单变量基线反而优于注意力与相关边，TRRUST 头因果消融无行为效应 [89]。与之部分呼应的是 GRN 统一基准：严格零样本下 scGPT token 嵌入相似度在 STRING 与 ChIP-seq 参考上超越经典基线，scFoundation 在动态转移探测中整体最强 [90]。两者并不完全冲突——前者检验的是注意力分数对扰动靶标预测的增量价值，后者检验的是嵌入相似度对参考网络的恢复——但合起来说明「注意力即调控」的默认解读缺乏支撑，信号来源需逐层拆解。

评测的可复现性本身成为独立议题。BioLLM 指出预处理不一致、接口异构与指标非标准化三大障碍，以统一 API、决策树预处理与 BioTask 执行器支持零样本推理与微调 [91]；scArchon 基于 Snakemake 容器化运行 trVAE、scGen、CPA、CellOT、SCREEN 等 **9 种工具**，统一 MSE、Wasserstein 与生物指标并聚合排名，但仅限非遗传扰动 [92]。数据规模也是复现门槛：JUMP 单独占 **115 TB**，JUMP-lite 以 **92.0 GB**、约缩小 **1,250 倍**的有损压缩子集覆盖遗传与化合物注释，中度压缩基本保留信号 [93]。空间组学侧，ST 数据集跨三站点、六组织类型比较 Xenium 与 CosMx，配套开源 SpatialQM 与可实时评估约 **3300 万细胞**数据的 STP 门户 [94]。

还有一类争议来自基准任务本身的有效性。有研究发现常用小分子活性基准中许多 assay 直接关联细胞健康或毒性，逻辑回归细胞计数取得 **AUC 0.70±0.22**，接近 CLOOME 的 **0.71±0.19**，细胞计数加 MW 与 logP 达 **0.74±0.21**；但在 **24 个蛋白靶标基准**中 Cell Painting 确实优于细胞计数 [95]。这与扰动基准「扰动特异性方差低、评估价值有限」的批评 [9] 属同一类问题：基准若可被无信息或非特异信号刷高，模型间比较便失去意义。

最后，评测范式正在向无监督与分布外压力测试扩展。有框架主张忠实表征应在模拟技术与采样扰动下保持邻域结构，在 **5 个 scFM、PCA 基线与 39 个数据集**上发现标准基准判定近乎等价的模型在丢弃 **5% 计数**时局部邻域保持差异近 **2 倍**，且重采样聚类稳定性与生物保守指标的 Spearman ρ=**0.78** [96]。这与前述监督指标校准 [33]、OOD 划分 [34] 以及污染审计 [8] 一起，构成对「排行榜式评测」的三重修正：指标要有区分力、划分要贴近真实泛化、训练与测试要可追溯。至于基础模型是否真能充当虚拟细胞，现有证据的共识更接近条件性判断——能力随模态、任务、监督量与上下文而变 [87][86]，而非普遍优于简单基线。

## 6 空白与趋势

机制可解释性之外，评测方法本身正在成为独立的研究对象，且结论对既有叙事构成系统性挑战。**scContam** 用 MinHash 基因集指纹加基于损失的成员推断攻击逐细胞审计，在四个 scIB 基准与三个 scFM 上发现 **PBMC 3k 与胰腺胰岛图谱分别有 80.4%、77.0% 的细胞指纹 p<0.05**，而截断后的 AIDA v2 与 Tahoe-100M 为 **0%**，MIA AUROC 随模型容量数据比从 **0.494 升至 0.690 再到 0.881** [8]——**零样本高分可能反映预训练暴露而非泛化**。在扰动预测上，多项独立评测得到一致的否定性结论：四个 Perturb-seq 数据集上最简单的 Train Mean 基线在差分空间取得 **0.711/0.557/0.373/0.628**，优于 scGPT 的 **0.641/0.554/0.327/0.596** 与 scFoundation 的 **0.552/0.459/0.269/0.471**，而结合 GO 特征的随机森林最佳 [9]；K562 CRISPRa 上 scGPT、scFoundation、GEARS、CPA 均未超过加性基线 [31]；PertEval-scFM 显示零样本 scFM 嵌入未持续优于基线，尤其在分布偏移下 [81]。但这一否定结论本身受到方法学挑战：有研究在 **14 个数据集、18 个指标**上发现 MSE、Pearson Δ 等常用指标校准不良，降低了对阳性模型性能的敏感性，在良好校准的指标下深度学习扰动模型可以优于无信息基线 [33]；EL-PERTURB 用分层分布外划分压力测试 **6 类架构的 20 个模型**，指出随机划分掩盖了系统性失效模式 [34]；PerturBench 报告广泛使用模型存在模式崩溃、无单一架构明显占优 [83]。**争议焦点已从"模型是否有效"转移到"指标与划分是否具备区分力"**。

据此，可以识别出若干尚未被充分填补的空白与正在成形的趋势：

1. **扰动表征的粒度尚未收敛，位点级与基因级路线缺少同一基准下的对照。** STRAND 以调控 DNA 序列编码为条件，在 K562、Jurkat、RPE1 上低样本判别分提升达 **33%**、新细胞系迁移 Pearson 提升达 **0.14**、基因组覆盖从约 1.5% 扩至约 95% [60]；而 PerturbNet 走学习扰动嵌入泛化的路线 [61]。二者分歧的实质是扰动身份应由分子细节定义还是可由嵌入泛化，但**尚无工作在同一数据划分下同时评测两类表征**。

2. **分布级预测的监督信号普遍偏弱，扰动特异性未被有效约束。** SCALE 明确指出现有分布级学习对扰动特异性的监督较弱 [26]；Chreode 把分布演化移到训练时，将 Norman Perturb-seq 的 DE20 MSE 从 **0.2121 降至 0.1858** [27]。**如何在不做细胞级匹配的前提下构造扰动特异的监督目标，仍是开放问题。**

3. **空间扰动筛选与空间虚拟细胞之间存在数据缺口。** Perturb-FISH 已在空间背景下同时解码扰动与转录组并做邻居效应分析 [25]，但现有空间基础模型的预训练目标（潜在表征 [6]、分层交错 [53]、文本化分子证据 [54]）**均未把扰动作为条件变量纳入预训练**，空间维度的扰动响应预测基本空白。

4. **评测的污染审计与指标校准尚未成为常规流程。** scContam 揭示两个高引用基准存在大量预训练重叠证据 [8]，指标校准工作显示常用指标敏感性不足 [33]，EL-PERTURB 显示随机划分掩盖失效 [34]。**三者指向同一空白：缺少同时控制污染、指标校准与分布外划分的联合评测协议**，而 Virtual Cell Challenge 目前仅提供评估框架与平台 [19]。

5. **跨模态继续预训练的收益与规模假设相悖，但机制未明。** 70M 参数的 Tahoe-x1 在 48,843 个蛋白质组样本上训练一个 epoch，就在多数原评测基准上匹配或超过 1B 和 3B 参数的 RNA-only 模型，而 RNA-only 缩放未带来同等收益 [7]。**何种模态组合、以何种目标注入，才能产生可迁移而非仅拟合测定技术变异的表征，缺少系统性消融。**

6. **机制可解释性证据与算法提取结果之间的张力未被调和。** SAE 与电路追踪一致指向"有组织的生物学知识、有限的因果调控逻辑"（仅 **6.2%** 转录因子显示靶标特异性 [35]，CRISPRi 方向准确率 **56.4%** [37]），但从 scGPT 内部提取的造血算法在 **564,253** 细胞上伪时间深度排序 **|ρ|=0.439**、优于次优的 0.331 [38]，GRN 蒸馏路线亦显著超越现有方法 [39]。**所测对象究竟是模型自身的因果计算还是可迁移的统计结构，尚无实验设计能区分。**

7. **可信虚拟细胞的验证链条尚未闭合。** 有观点主张模型需数据、设计、基准与实验验证的完整证据链才具决策相关性，并批评静态图谱、仅转录组读出与分布内基准不足 [30]；肝脏 AIVC 综述明确指出**尚无经前瞻验证的肝脏模拟器**，已发表模型仅展示单个组件 [10]。**从回顾性响应程序到前瞻性湿实验闭环，是当前最实质的空白。**

## 7 未归类新证据

现有虚拟细胞研究多依赖观测性数据训练与评估，而该论述性文章提出，虚拟细胞的有效探索需要**因果数据世界**作为支撑 [97]。这一观点把数据基础从“相关性拟合”推向“因果可干预”，构成对当前建模范式的一项方向性主张。

由于摘要缺失，该文的具体论证路径、方法与结果均无法获知，也未提供任何定量证据或数据集信息 [97]。因此上述主张目前只能作为待检验的观点记录，其与既有虚拟细胞工作在数据需求上的具体差异与潜在冲突，尚缺乏可比较的实质材料。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 单细胞基础模型 | 成熟（方法收敛、增量为主，但评测争议未决） | scGPT [1] 与 Geneformer 系 [2] 已确立"大规模预训练+迁移"范式并被广泛复用；但 [98] 系统评测显示基础模型在多项下游任务上相对简单基线增益有限，[99] 用 GPT 嵌入的极简方案即达可比效果，说明架构创新空间收窄、进入"拼数据/拼评测"的增量阶段。 |
| 2.2 空间与多模态模型 | 朝阳（近两年密集、CNS 频出、方法未收敛） | 多模态整合 [55] 与时空映射 [57] 代表两条并行且互不替代的技术路线；应用侧 [100] 展示多模态图谱在疾病中的价值，[52] 表明形态模态刚被纳入，整合范式仍在快速分化。 |
| 2.3 扰动响应与虚拟细胞 | 朝阳（概念与数据爆发，但预测性能尚未兑现） | 数据与实验范式由 Perturb-seq [20] 及 multiplexed 筛选 [66] 奠定，虚拟细胞路线图 [18] 给出顶层议程；但 [31] 明确指出深度学习扰动预测**尚未跑赢简单基线**，[83] 提供统一基准，说明"目标明确、方法未收敛"。 |
| 2.4 机制可解释性与表征分析 | 萌芽（少量探索性工作，几乎全为预印本） | 稀疏自编码器解析单细胞基础模型特征 [69] 与 [35] 均报告"有组织生物学知识但调控信息有限"，属首批探索；[36] 的系统评测进一步指出可解释性普遍不足，尚无收敛方法或大规模验证。 |
| 2.5 形态与图像表型基础模型 | 萌芽（证据稀少、以平台与评测为主） | Cell Painting CRISPR 平台 [72] 与图像 profiling 综述 [75] 主要在建能力与提出问题；[73] 的检索式评测显示不同特征空间差异显著，说明表征尚未标准化。 |
| 3 数据与资源 | 成熟（图谱与扰动资源已成型、被广泛复用） | 全基因组 Perturb-seq 图谱 [22] 与遗传互作流形 [77] 已成为标准参照资源；Human Cell Atlas 向统一基础模型演进的路线 [80] 表明资源建设进入整合与复用阶段。 |
| 4 应用与结果 | 证据不足 | 雷达样本中仅 1 篇（[10]，肝病虚拟细胞展望），不足以判断阶段。 |
| 5 评测、可复现性与争议 | 朝阳（近两年集中爆发，正重塑领域标准） | 整合基准 [101] 确立评测范式；[31] 与 [83] 在 2024–2025 集中给出"未跑赢基线"的批判性证据，[98] 质疑基础模型实用性——评测正从附属变为独立产出方向。 |

**整体判断**：这个方向整体处于**"朝阳期的下半场"**——单细胞基础模型（2.1）与数据资源（3）已进入**成熟/增量**阶段，靠新架构很难再拿高分；真正的窗口在**扰动响应与虚拟细胞（2.3）、空间多模态（2.2）、以及评测与可解释性（2.4/5）**。雷达样本中 2025–2026 年证据占 **74%**、CNS 占 **33%**，但同期出现了明确的负面结果（[31]），说明**"概念热度高、性能兑现低"**是本阶段的核心特征。窗口期估计 **12–24 个月**：一旦扰动预测的统一基准（PerturBench 类）跑出稳定赢家，2.3 会迅速转入成熟期。**最大不确定性**是：(a) 扰动预测是否本质受限于数据覆盖与批次效应而非模型容量；(b) 评测口径未统一导致"赢家"不可复现；(c) 形态/蛋白模态的数据规模远小于转录组，多模态整合可能长期停留在 demo 级。

**接下来怎么做**：

1. **把"评测+批判"作为切入点，而不是再训一个基础模型。** 用公共 Perturb-seq / Tahoe 类数据 + 现有公开权重模型，复现 [31] 的"简单基线"对照，并扩展到**衰老相关扰动与类器官体系**。为什么现在：领域正缺统一、可信的评测，负面结果本身可发；[83] 已提供框架可复用。产出：一个面向衰老/类器官扰动的基准与"何时基础模型真的有用"的边界分析。

2. **做"衰老 × 扰动响应"的虚拟细胞子问题，而非通用虚拟细胞。** 用公共衰老图谱 + 扰动数据，把"细胞状态随年龄漂移"作为条件变量加入扰动预测，检验现有模型在**衰老背景下的外推能力**。为什么现在：2.3 方法未收敛、通用赛道拥挤，但**衰老条件化**几乎无人系统做；[18] 的路线图明确把"状态与动态"列为核心缺口。产出：条件化扰动预测方法与衰老特异失效模式分析。

3. **用合作项目的类器官多组学做"小规模但多模态"的验证闭环。** 以类器官的 RNA + 形态（Cell Painting 类成像）+ 可选蛋白为对象，测试 [55] 类整合方法与 [72] 的形态扰动推断在你数据上的可迁移性。为什么现在：2.5 处于萌芽、表征未标准化（[73]），**谁先给出可复现的多模态小基准谁占位**；且这类数据外部团队拿不到，是你的护城河。

4. **把可解释性做成"诊断工具"而非论文卖点。** 用稀疏自编码器类方法（[69]、[35]）解剖你手上的模型表征，重点回答"模型学到的是调控信号还是批次/技术噪声"——这直接支撑第 1 条的评测结论。为什么现在：2.4 全是 2026 年预印本、**尚无 CNS 级定论**，且 [36] 已指出普遍缺陷，跟进成本低、差异化高。

5. **公共数据 demo 优先选"空间+扰动"交叉，避开纯转录组基础模型军备竞赛。** 用公开空间转录组 + 扰动数据做一个小型"扰动后空间邻域变化"预测任务，方法上借用 [57] 的时空映射思路。为什么现在：2.2 方法未收敛且 CNS 占比高（雷达样本 **47%**），但**空间×扰动**的交叉评测几乎空白；产出可作为独立方法论文或第 1 条基准的一个任务模块。

## 参考文献

1. scGPT: toward building a foundation model for single-cell multi-omics using generative AI. Nature Methods 2024. https://doi.org/10.1038/s41592-024-02201-0
2. Transfer learning enables predictions in network biology. Nature 2023. https://doi.org/10.1038/s41586-023-06139-9
3. Evaluating the role of pretraining dataset size and diversity on single-cell foundation model performance.. Nature methods 2026. https://doi.org/10.1038/s41592-026-03120-y
4. Zero-shot evaluation reveals limitations of single-cell foundation models.. Genome biology 2025. https://doi.org/10.1186/s13059-025-03574-x
5. Intermediate Layers Encode Optimal Biological Representations in Single-Cell Foundation Models.  2026. https://arxiv.org/abs/2604.14838v1
6. CellWorld: From Gene-Level Reconstruction to Latent Cell Prediction in Spatial Transcriptomics Foundation Models.  2026. https://arxiv.org/abs/2608.06659v1
7. Single-cell foundation models benefit from cross-modal training: adding proteomics data beats parameter scaling. bioRxiv 2026. https://doi.org/10.64898/2026.08.14.744845
8. Auditing pretraining contamination in single-cell foundation model benchmarks.  2026. https://arxiv.org/abs/2607.20572v1
9. Benchmarking foundation cell models for post-perturbation RNA-seq prediction.. BMC genomics 2025. https://doi.org/10.1186/s12864-025-11600-2
10. Toward AI Virtual Cells for Hepatology: Representation, Generation, Dynamics, and Intervention in Single-Cell Models.. Clinical and Molecular Hepatology 2026. https://doi.org/10.3350/cmh.2026.0820
11. Single-cell foundation models: bringing artificial intelligence into cell biology.. Experimental & molecular medicine 2025. https://doi.org/10.1038/s12276-025-01547-5
12. CellFM: a large-scale foundation model pre-trained on transcriptomics of 100 million human cells.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59926-5
13. scPRINT-2: Towards the next-generation of cell foundation models and benchmarks.  2025. https://doi.org/10.64898/2025.12.11.693702
14. A Cross-Species Generative Cell Atlas Across 1.5 Billion Years of Evolution: The TranscriptFormer Single-cell Model. bioRxiv 2025. https://doi.org/10.1101/2025.04.25.650731
15. Single-cell morpho-molecular foundation modeling from histopathology with PAST.. Cell systems . https://doi.org/10.1016/j.cels.2026.101786
16. A visual-omics foundation model to bridge histopathology with spatial transcriptomics.. Nature methods 2025. https://doi.org/10.1038/s41592-025-02707-1
17. A multimodal knowledge-enhanced whole-slide pathology foundation model.. Nature communications 2025. https://doi.org/10.1038/s41467-025-66220-x
18. How to build the virtual cell with artificial intelligence: Priorities and opportunities.. Cell 2024. https://doi.org/10.1016/j.cell.2024.11.015
19. Virtual Cell Challenge: Toward a Turing test for the virtual cell.. Cell 2025. https://doi.org/10.1016/j.cell.2025.06.008
20. Perturb-seq: Dissecting molecular circuits with scalable single cell RNA profiling of pooled genetic screens. Cell 2016. https://doi.org/10.1016/j.cell.2016.11.038
21. Pooled CRISPR screening with single-cell transcriptome read-out. Nature Methods 2017. https://doi.org/10.1038/nmeth.4177
22. Mapping information-rich genotype-phenotype landscapes with genome-scale Perturb-seq. bioRxiv 2021. https://doi.org/10.1016/j.cell.2022.05.013
23. Abstract 491: A 100 million cell single cell atlas enabling mechanistic and genotype-specific drug response discovery.. Cancer Research 2026. https://doi.org/10.1158/1538-7445.am2026-491
24. Predicting transcriptional responses to novel chemical perturbations using deep generative model for drug discovery.. Nature communications 2024. https://doi.org/10.1038/s41467-024-53457-1
25. Simultaneous CRISPR screening and spatial transcriptomics reveal intracellular, intercellular, and functional transcriptional circuits.. Cell 2025. https://doi.org/10.1016/j.cell.2025.02.012
26. SCALE:Scalable Conditional Atlas-Level Endpoint transport for virtual cell perturbation prediction.  2026. https://arxiv.org/abs/2603.17380v3
27. Chreode: A Cell World Model for One-Step Temporal Dynamics and Perturbation Prediction. arXiv.org 2026. https://doi.org/10.48550/arXiv.2605.28111
28. AROMA: Augmented Reasoning Over a Multimodal Architecture for Virtual Cell Genetic Perturbation Modeling.  2026. https://arxiv.org/abs/2604.20263v1
29. Human interpretable grammar encodes multicellular systems biology models to democratize virtual cell laboratories.. Cell 2025. https://doi.org/10.1016/j.cell.2025.06.048
30. Toward trustworthy virtual cells: a roadmap for perturbation-resolved, context-aware, and experimentally validated cell models. Frontiers in Cell and Developmental Biology 2026. https://doi.org/10.3389/fcell.2026.1900624
31. Deep-learning-based gene perturbation effect prediction does not yet outperform simple linear baselines.. Nature methods 2025. https://doi.org/10.1038/s41592-025-02772-6
32. Parameter-free representations outperform single-cell foundation models on downstream benchmarks.  2026. https://arxiv.org/abs/2602.16696v1
33. Deep learning perturbation models can outperform baselines on calibrated metrics.. Nature biotechnology . https://doi.org/10.1038/s41587-026-03307-w
34. Genetic Perturbation Prediction Models Fail Out-of-Distribution: A Rigorous Benchmark and Systematic Evaluation.  . https://doi.org/10.64898/2026.10.16.759604
35. Sparse autoencoders reveal organized biological knowledge but minimal regulatory logic in single-cell foundation models: a comparative atlas of Geneformer and scGPT.  2026. https://arxiv.org/abs/2603.02952v1
36. Systematic Evaluation of Single-Cell Foundation Model Interpretability Reveals Attention Captures Co-Expression Rather Than Unique Regulatory Signal.  2026. https://arxiv.org/abs/2602.17532v1
37. Causal Circuit Tracing Reveals Distinct Computational Architectures in Single-Cell Foundation Models: Inhibitory Dominance, Biological Coherence, and Cross-Model Convergence.  2026. https://arxiv.org/abs/2603.01752v2
38. Discovery of a Hematopoietic Manifold in scGPT Yields a Method for Extracting Performant Algorithms from Biological Foundation Model Internals.  2026. https://arxiv.org/abs/2603.10261v1
39. Towards Universal Gene Regulatory Network Inference: Unlocking Generalizable Regulatory Knowledge in Single-cell Foundation Models.  2026. https://arxiv.org/abs/2605.08128v1
40. Emerging frontiers for AI in single-cell genomics.. Molecular cell . https://doi.org/10.1016/j.molcel.2026.09.014
41. RegFormer: a single-cell foundation model powered by gene regulatory hierarchies.. Nature communications 2026. https://doi.org/10.1038/s41467-026-72198-x
42. scDifformer: diffusion-based post-training for virtual cell modeling across large-scale single-cell data. Nucleic Acids Research 2026. https://doi.org/10.1093/nar/gkag706
43. Scalable querying of human cell atlases via a foundational model reveals commonalities across fibrosis-associated macrophages. bioRxiv 2023. https://doi.org/10.1101/2023.07.18.549537
44. A cell atlas foundation model for scalable search of similar human cells.. Nature 2024. https://doi.org/10.1038/s41586-024-08411-y
45. Deep generative modeling of sample-level heterogeneity in single-cell genomics.. Nature methods 2025. https://doi.org/10.1038/s41592-025-02808-x
46. Speciesformer learns conserved cellular states for cross-species generative virtual cell modeling.  . https://doi.org/10.64898/2026.09.22.752128
47. LucaCell: a sequence-centric foundation model for cross-species single-cell analysis.  . https://doi.org/10.21203/rs.3.rs-11151765/v1
48. EpiZoo: a DNA sequence-aware foundation model for cross-species single-cell epigenomics.  . https://doi.org/10.64898/2026.09.24.754017
49. ProtCell: a foundation model for single-cell proteomics.  . https://doi.org/10.64898/2026.10.22.760932
50. PAST: A multimodal single-cell foundation model for histopathology and spatial transcriptomics in cancer. arXiv.org 2025. https://arxiv.org/abs/2507.06418v1
51. A clinical benchmark of public self-supervised pathology foundation models.. Nature communications 2025. https://doi.org/10.1038/s41467-025-58796-1
52. Cell Painting: a decade of discovery and innovation in cellular imaging.. Nature methods 2024. https://doi.org/10.1038/s41592-024-02528-8
53. NexuST: A Hierarchical Foundation Model for Spatial Transcriptomics.  . https://doi.org/10.64898/2026.09.22.753590
54. VINTER: a generative vision-language model for annotating and interrogating spatial tissues.  . https://doi.org/10.64898/2026.10.01.752251
55. MultiVI: deep generative model for the integration of multimodal data. Nature Methods 2023. https://doi.org/10.1038/s41592-023-01909-9
56. CLM-X: A multimodal single-cell foundation model with flexible multi-way Transformer for unified scRNA-seq and scATAC-seq analysis. bioRxiv 2026. https://doi.org/10.64898/2026.02.17.704943
57. Mapping cells through time and space with moscot.. Nature 2025. https://doi.org/10.1038/s41586-024-08453-2
58. Systematic benchmarking of high-throughput subcellular spatial transcriptomics platforms across human tumors.. Nature communications 2025. https://doi.org/10.1038/s41467-025-64292-3
59. Benchmarking segmentation methods for spatial transcriptomics.. Nature methods . https://doi.org/10.1038/s41592-026-03272-x
60. STRAND: Sequence-Conditioned Transport for Single-Cell Perturbations.  2026. https://arxiv.org/abs/2602.10156v1
61. PerturbNet predicts single-cell responses to unseen chemical and genetic perturbations.. Molecular systems biology 2025. https://doi.org/10.1038/s44320-025-00131-3
62. Efficient Fine-Tuning of Single-Cell Foundation Models Enables Zero-Shot Molecular Perturbation Prediction.  2024. https://arxiv.org/abs/2412.13478v2
63. Tahoe-x1: Scaling Perturbation-Trained Single-Cell Foundation Models to 3 Billion Parameters. bioRxiv 2025. https://doi.org/10.1101/2025.10.23.683759
64. A deep generative model for deciphering cellular dynamics and in silico drug discovery in complex diseases.. Nature biomedical engineering 2025. https://doi.org/10.1038/s41551-025-01423-7
65. Deep dynamical models of single-cell multiomic velocities predict loss-of-function and rescue perturbations in B cells.. Nature biotechnology . https://doi.org/10.1038/s41587-026-03348-1
66. A multiplexed single-cell CRISPR screening platform enables systematic dissection of the unfolded protein response. Cell 2016. https://doi.org/10.1016/j.cell.2016.11.048
67. Genome-scale perturb-seq in primary human CD4+ T cells maps context-specific regulators of T cell programs and human immune traits.. Cell 2026. https://doi.org/10.1016/j.cell.2026.08.002
68. AI-driven virtual cell models in preclinical research: technical pathways, validation mechanisms, and clinical translation potential.. NPJ digital medicine 2025. https://doi.org/10.1038/s41746-025-02198-6
69. Sparse Autoencoders Reveal Interpretable Features in Single-Cell Foundation Models. bioRxiv 2026. https://doi.org/10.1101/2025.10.22.681631
70. Exhaustive Circuit Mapping of a Single-Cell Foundation Model Reveals Massive Redundancy, Heavy-Tailed Hub Architecture, and Layer-Dependent Differentiation Control.  2026. https://arxiv.org/abs/2603.11940v1
71. CauTrigger: deciphering biological system state transitions by hierarchical causal decomposition.. Nature methods . https://doi.org/10.1038/s41592-026-03274-9
72. A pooled Cell Painting CRISPR screening platform enables de novo inference of gene function by self-supervised deep learning.. Nature communications 2025. https://doi.org/10.1038/s41467-025-66778-6
73. Retrieval-Based Evaluation of Cell Painting Feature Spaces Reveals Differences in the Preservation of Biologically Meaningful Phenotypic Similarity.. International journal of molecular sciences 2026. https://doi.org/10.3390/ijms27135727
74. Advancing morphological profiling with self-supervised learning through comparative insights into representation learning of cellular perturbations.. Nature methods . https://doi.org/10.1038/s41592-026-03270-z
75. Progress and new challenges in image-based profiling.. Molecular systems biology 2026. https://doi.org/10.1038/s44320-026-00197-7
76. PerturbBridge: Direct Phenotypic Supervision for Cellular Perturbation Generation.  . https://arxiv.org/abs/2610.17066
77. Exploring genetic interaction manifolds constructed from rich single-cell phenotypes. Science 2019. https://doi.org/10.1126/science.aax4438
78. A molecularly defined and spatially resolved cell atlas of the whole mouse brain. bioRxiv 2023. https://doi.org/10.1101/2023.03.06.531348
79. Single-cell dissection of immune-state architecture across diverse human population cohorts.  . https://doi.org/10.64898/2026.11.17.26366584
80. The Human Cell Atlas from a cell census to a unified foundation model.. Nature 2024. https://doi.org/10.1038/s41586-024-08338-4
81. PertEval-scFM: Benchmarking Single-Cell Foundation Models for Perturbation Effect Prediction. bioRxiv 2025. https://doi.org/10.1101/2024.10.02.616248
82. Benchmarking algorithms for generalizable single-cell perturbation response prediction.. Nature methods 2025. https://doi.org/10.1038/s41592-025-02980-0
83. PerturBench: Benchmarking Machine Learning Models for Cellular Perturbation Analysis. Neural Information Processing Systems 2024. https://doi.org/10.48550/arXiv.2408.10609
84. Benchmarking single-cell foundation models in a zero-shot setting. bioRxiv 2026. https://doi.org/10.64898/2026.08.03.739553
85. A Systematic Evaluation of Single-Cell Foundation Models on Cell-Type Classification Task. Web Search and Data Mining 2025. https://doi.org/10.1145/3701551.3708811
86. Task-dependent Performance of Single-cell Foundation Models under Low Supervision. bioRxiv 2026. https://doi.org/10.64898/2026.04.01.714123
87. Harmonised benchmarking of foundation models for single-cell and spatial transcriptomics reveals context-dependent generalisation.  2026. https://arxiv.org/abs/2607.17227
88. VCBench: A Multi-Dimensional Benchmark for Single-Cell Foundation Models. bioRxiv 2026. https://doi.org/10.64898/2026.06.18.733146
89. Systematic evaluation of single-cell foundation model interpretability: attention-derived edge scores add no incremental value over gene-level features for perturbation-target prediction. BMC Genomics 2026. https://doi.org/10.1186/s12864-026-12965-8
90. Benchmarking Static Gene Regulatory Network Reconstruction and Dynamic Transition Probing in Single-Cell Foundation Models. bioRxiv 2026. https://doi.org/10.64898/2026.05.17.725083
91. BioLLM: A standardized framework for integrating and benchmarking single-cell foundation models. bioRxiv 2024. https://doi.org/10.1016/j.patter.2025.101326
92. scArchon: a scalable benchmarking framework for assessing single-cell perturbation models.. Genome biology 2026. https://doi.org/10.1186/s13059-026-04104-z
93. JUMP-lite: Compact, reproducible benchmarking of cell representations.  2026. https://arxiv.org/abs/2608.07632
94. Standardized metrics for assessment and reproducibility of imaging-based spatial transcriptomics datasets.. Nature biotechnology 2025. https://doi.org/10.1038/s41587-025-02811-9
95. Counting cells can accurately predict small-molecule bioactivity benchmarks.. Nature communications 2026. https://doi.org/10.1038/s41467-026-68725-5
96. Robustness to nuisance perturbations enables unsupervised evaluation of single-cell foundation models. bioRxiv 2026. https://doi.org/10.64898/2026.08.22.746357
97. Virtual cells need causal data worlds to explore.. Nature methods . https://doi.org/10.1038/s41592-026-03356-8
98. Evaluating the Utilities of Foundation Models in Single‐Cell Data Analysis. bioRxiv 2024. https://doi.org/10.1101/2023.09.08.555192
99. GenePT: A Simple But Effective Foundation Model for Genes and Cells Built From ChatGPT. bioRxiv 2023. https://doi.org/10.1101/2023.10.16.562533
100. Integrated multimodal cell atlas of Alzheimer's disease.. Nature neuroscience 2024. https://doi.org/10.1038/s41593-024-01774-5
101. Benchmarking atlas-level data integration in single-cell genomics. Nature Methods 2020. https://doi.org/10.1038/s41592-021-01336-8
102. Biology-driven insights into the power of single-cell foundation models. Genome Biology 2025. https://doi.org/10.1186/s13059-025-03781-6
103. PTM-Mamba: a PTM-aware protein language model with bidirectional gated Mamba blocks.. Nature methods 2025. https://doi.org/10.1038/s41592-025-02656-9
