# 类器官与模式生物虚拟响应建模 · 方向背景报告

证据 68 篇 · 覆盖度 0.50 · 第 13 轮 · 更新 2026-11-29 · 数字核验删句 2

## 本次变更

- 新增 [56] The molecular phenotypes of null alleles in cells (MorPhiC) data resource.

## 摘要（TL;DR）

- OSCAR在小鼠与人ICO类器官中建立单细胞CRISPR筛选，鉴定出c-Fos扰动加速肝细胞分化成熟、Ubr5缺失起相反作用，并指出转录因子表达低与dropout使低丰度转录本难以准确估计[1]。
- 宫颈癌方向在前瘤类器官中锁定NF1为恶性转化首要抑制因子，其缺失将5~10年癌变压缩至3~6个月，NF1恢复诱导凋亡[2]。
- Perturb-FISH将MERFISH与gRNA原位扩增结合，在THP1巨噬细胞LPS响应体系中验证敲除效应与Perturb-seq一致，并揭示细胞密度与邻居扰动对基因回路的影响[3]。
- Trellis用高多重质谱流式在>2500个CRC PDO与CAF中单细胞测量PTM信号、DNA损伤、细胞周期与凋亡，发现凋亡罕见且患者特异，CAF可促proCSC向revCSC转变以耐药[4]。
- 局部晚期直肠癌类器官活体生物库的化放疗反应与患者匹配，准确率84.43%、灵敏度78.01%、特异性91.97%[5]。
- 结直肠癌类器官在31360张明场图中被分为囊性与实性两亚型，深度生成模型预测凋亡强度与真值相关0.91[6]。
- 胃癌类器官用AFM纳米机械振动结合CNN分类药效，报告pM级紫杉醇即可检测振动变化、早于形态改变，分类准确率97%[7]。
- 争议在于扰动效应应当在哪里读：Perturb-FISH强调空间邻域与细胞密度本身改变扰动后果[3]，Trellis强调CAF通过状态转变保护癌细胞[4]，而STO阵列与单细胞来源策略则刻意把体系还原到单细胞克隆以剥离异质性[8]。
- 一项评估将TabICL和TabPFN与PRESAGE、scGPT、scLAMBDA、STACK、Prophet等专用架构在四个互补设置中比较，结果显示表格基础模型在伪bulk扰动预测上持续优于专用基线，但作者也指出专用模型在部分任务仍可能更优、且未覆盖所有生物尺度[9]。
- EL-PERTURB采用分层分布外（OOD）划分，在必需基因和全基因组Perturb-seq筛选数据上压力测试6类架构的20个扰动预测模型，结论是现有基准多依赖随机划分而掩盖了系统性失效模式，模型在真实OOD条件下泛化失败[10]。

## 1 背景与定义

类器官与模式生物虚拟响应建模的边界，首先由“扰动是否真实施加、读出是否落在组织尺度”划定。它与虚拟细胞方向的分野在于：纯细胞系扰动预测被排除在外，而类器官、器官芯片与模式生物上的扰动筛选只要带单细胞、空间或影像读出并有预测/建模成分，即属本方向。OSCAR在类器官中以调控网络为读出做scCRISPR筛选[1]、Perturb-FISH把gRNA原位扩增与MERFISH结合实现扰动与转录组的空间联合读取[3]，代表“扰动+高内涵读出”这一核心范式；而单纯类器官构建或培养方案优化、单一基因敲除的常规表型描述，则不构成该方向的建模贡献。**方向的独特张力在于：读出越接近体内组织架构（空间邻域、微环境、跨代克隆结构），建模可用的样本量与可重复性越受限；读出越还原到单细胞克隆以剥离异质性，就越可能丢失决定响应方向的微环境信号**[8][4]。

演化脉络上，该方向经历了三次重心转移。第一次是从批量活力终点转向**单细胞与空间分辨的扰动读出**：早期类器官药敏以AUC/IC50为终点，随后CRISPR筛选被搬进3D类器官并以转录组或调控网络为读出[1][11]，空间转录组则被用于检验类器官能否复现体内组织架构，并给出RNA捕获效率低于参考组织等可量化差距[12]。第二次是从“类器官像不像肿瘤”的保真度表征转向**与患者结局的直接对照**：胰腺癌、卵巢癌、胃癌PDO的组织学与基因组保真证据[13][14][15]之后，直肠癌类器官化放疗反应匹配准确率84.43%[5]、转移性胃肠癌与结直肠癌的前瞻性对照[16][17]把问题从“模型是否忠实”推进到“模型是否预测”。第三次是**跨物种表示与基础模型的介入**：SATURN用蛋白语言模型嵌入绕开固定基因ID[18]、LucaCell以mRNA序列嵌入替代基因词表[19]、GeneCompass注入调控先验做人鼠预训练[20]，使“小鼠→人”的响应迁移从同源映射问题部分转化为表示对齐问题。

核心问题可归为四组。其一是**扰动效应的因果与动态归因**：CINEMA-OT以独立成分分析分离混杂再做加权最优传输配对[21]，CellOT从非时间分辨的未配对数据学习控制态到扰动态的映射[22]，二者都把“响应”处理为分布间的变换而非单点差异，但其假设前提（独立性、线性、训练队列异质性覆盖）在类器官体系中是否成立仍缺系统检验。其二是**跨物种迁移的可迁移边界**：小脑皮层图谱显示区域选择性表达在灵长类主要位于颗粒层、在小鼠位于Purkinje层[23]，小胶质细胞图谱则识别出跨人鼠保守的LAM状态[24]，说明“哪些细胞状态可迁移”已有图谱层面的参照，但与生成式迁移模型的预测能力之间尚缺直接对照。其三是**类器官药敏与临床结局的对应强度**：系统综述与荟萃分析给出267 PDX、144 PDO共411对配对的总体一致率70%且PDX与PDO无显著差异[25]，但同一综述强调需更多前瞻性研究；卵巢癌数据显示原发来源类器官预测准确性高于转移灶与腹水来源[26]，提示“对应性”本身是取材部位的函数。其四是**评测基准的可靠性**：统一基准显示六个单细胞与空间基础模型无全面占优、排名随预处理与域偏移而变[27]，VCBench报告线性/KNN基线在四个可测维度匹配或超越所有基础模型[28]，EL-PERTURB则以分层OOD划分指出随机划分掩盖了系统性失效[10]。

值得强调的是，**该方向当前的“虚拟响应”存在两种互不统摄的想象**。一种以AIVOs为代表，把类器官尺度数字孪生定义为计算空间中实例化的对象，以虚拟细胞乃至虚拟类器官为最小可执行单元，用受生物物理先验约束的虚拟仪器模拟检测，并与物理类器官和临床决策闭环耦合[29]；另一种以扰动预测基准为代表，把“虚拟响应”理解为在给定扰动与细胞状态下预测表达或表型分布，并以OOD泛化作为成败判据[10]。前者是系统级架构主张，后者是任务级可证伪评测，二者尚未在同一组数据上对接。**这意味着本方向的定义边界目前更多由数据与评测实践划定，而非由统一的形式化框架划定**；跨物种基础模型、类器官药敏与患者结局对应、以及大规模扰动数据资源，实际上是在三条并行的证据链上各自积累，尚未收敛为可横向比较的单一基准。

## 2 方法学


### 2.1 类器官与器官芯片扰动建模

类器官扰动建模的第一条主线是把**CRISPR筛选直接搬进3D类器官**，并用单细胞或空间读出替代传统的批量活力终点。OSCAR在**小鼠与人ICO类器官**中建立单细胞CRISPR筛选，以调控网络活性为读出，鉴定出**c-Fos扰动加速肝细胞分化成熟、Ubr5缺失起相反作用**，并按调控效应排序[1]。该工作同时指出分析层面的核心困难：转录因子表达低，单细胞噪声与dropout使低丰度转录本难以准确估计[1]。在胃癌中，切割、CRISPRi、CRISPRa与单细胞筛选被整合到**人胃肿瘤类器官（TP53/APC DKO）**中系统解析顺铂敏感性，发现DNA修复通路的转录组趋同以及蛋白岩藻糖化与顺铂敏感性的关联[11]；其局限被明确为单一工程化类器官模型与3D筛选的技术难度[11]。宫颈癌方向则把单细胞转录组、CRISPR-Cas9筛选与类器官建模串联，在前瘤类器官中锁定**NF1为恶性转化首要抑制因子**，其缺失将**5~10年癌变压缩至3~6个月**，NF1恢复诱导凋亡[2]。

筛选的读出方式正在从"序列"扩展到"空间"。**Perturb-FISH**将MERFISH与gRNA原位扩增结合，在THP1巨噬细胞LPS响应体系中验证敲除效应与Perturb-seq一致，并揭示细胞密度与邻居扰动对基因回路的影响，随后在肿瘤异种移植3D组织中展示适用性[3]；其技术限制在于gRNA仅20bp难以像mRNA一样tiling、需原位扩增、3D组织应用仍有限[3]。与之互补的是形态发生素扰动的多重单细胞筛选：人神经类器官中形态发生素的时序、浓度与组合强烈影响细胞类型与区域组成，且细胞系和神经诱导方法影响响应[30]。在群体尺度上，皮层脑类器官通过mosaic混合与建库前混合两种多重化策略结合**SCanSNP**去卷积，实现50/100/300天的纵向单细胞追踪，并可将遗传变异与发育轨迹表型关联[31]。

空间转录组本身也被用于检验类器官能否复现体内组织架构。一项工作用**Stereo-seq**系统分析脑、心肌、心瓣膜、肾、肺、软骨、造血等多类干细胞来源类器官，优化芯片上多类器官样本流程并提出分区区域分析策略[32]；其期刊版本进一步给出**8种人源类器官、10张芯片**、以E13.5小鼠头与21 PCW小鼠心脏为参考的基准，报告RNA捕获效率低于参考组织，并指出造血与悬浮肾类器官存在转录扩散、单细胞注释困难[12]。这类基准的价值在于把"类器官像不像体内"从印象判断变成可量化的捕获与分区比较。

药物扰动建模方面，证据分化为两条路径：一条追求通量与动态控制，另一条追求机制分辨。自动化微流控平台兼容Matrigel，可对数百个培养物施加组合与动态药物处理并实时监测，定位于克服2D培养与PDX的局限[33]。微流控单细胞来源类器官（STO）阵列则把粒度推到单细胞来源：在亲水涂层微孔阵列中捕获单细胞、藻酸-壳聚糖膜原位包裹培养数千STO，识别耐药亚群及差异表达基因，候选药再验证有效[8]。机制层面，**Trellis**用高多重质谱流式在**>2500个CRC PDO与CAF**中单细胞测量PTM信号、DNA损伤、细胞周期与凋亡，发现靶向细胞周期阻断和DNA损伤效应常见、凋亡罕见且患者特异，CAF可促proCSC向revCSC转变以耐药[4]；其预印本版本方法与结论一致但未提供定量规模[34]。急性切片培养结合microwell scRNA-seq的路线则绕开类器官扩增，在**7例GBM**标本的500μm切片上于**24小时内**完成多药扰动并去卷积细胞类型特异反应，保留肿瘤微环境与异质性[35]。

临床预测效力的证据以直肠癌最为直接：来自III期临床试验患者的局部晚期直肠癌类器官活体生物库，其化放疗反应与患者匹配，**准确率84.43%、灵敏度78.01%、特异性91.97%**[5]。头颈鳞癌方向建立HPV阴性HNSCC的PDO并开发**TransferNet-PDO**单细胞CNN分类器，结合H&E与全外显子测序，报告PDO保留原发肿瘤克隆结构含低频亚克隆，对顺铂、西妥昔单抗、仑伐替尼、放疗及放化疗显示临床相关敏感性[36]；其局限被具体列出：正常上皮或基质细胞过度生长、肿瘤异质性与克隆性难以跨传代保持、新鲜手术标本获取受限[36]。多组学嵌入路线整合**135个CRC/PDAC PDO**的WES、bulk RNA-seq与药敏数据，用基线分子特征在计算机上估计PDO药敏，并识别KRAS抑制剂敏感或耐药富集的分子邻域[37]。

纯影像与物理读出的扰动表型刻画构成了另一类"虚拟响应"入口。结直肠癌类器官在**31360张明场图**中被分为囊性与实性两亚型，囊性活性更高，深度生成模型预测凋亡强度与真值相关**0.91**[6]。视网膜类器官用**988个类器官、117249张明场延时图像**训练深度学习，在RPE与晶状体组织可见出现前预测其发生、大小及整体形态相似性，并明确组织结局决定时间窗[38]。心脏方向，微图案化构建**230个心脏类器官、7种几何设计**，基于收缩运动与钙瞬变的10项变量结合流形学习与集成学习，显示无监督细化可降低异质性并识别形状决定功能属性[39]；另一项工作用**LWD-Miniscope**在芯片上以**228 lp/mm@60帧/秒**的时空分辨率成像人心类器官钙瞬变，针对的是传统MEA与膜片钳劳动密集、低通量且不适于3D类器官的问题[40]。胃癌类器官则用AFM纳米机械振动结合CNN分类药效，报告**pM级紫杉醇**即可检测振动变化、早于形态改变，分类准确率**97%**[7]。PDO延时视频路线用SAM分割与DI-NOv2处理帧、注意力MIL融合时空特征预测ATP活力，结果优于非时间分辨方法[41]。

时间维度的建模开始被显式纳入。**SCOPE**整合AI图像分析的类器官活力与生长追踪数学建模，提出**GV评分与CCTR**两个指标，把药物反应分为细胞毒、细胞静止加细胞毒、延迟细胞毒、细胞静止四类[42]。在分化与扰动策略优化上，**DiRL**把分化表述为目标条件序列决策问题，在iPSC来源类器官数据上训练智能体，对随机扰动**胜率69%**并随规划步长提升，恢复Wnt与Hedgehog通路调控因子[43]。Leigh综合征则用脑类器官scRNA-seq驱动的细胞类型特异深度学习药物重定位，与ΔSHY酵母中**2250种FDA药物**的生存筛选独立收敛于唑类，sertaconazole与talarozole可挽救中脑类器官异常生长率与乳酸释放[44]。

扰动效应的因果与动态推断方法为上述筛选提供分析底座，但其验证场景与类器官的贴合度不一。**CINEMA-OT**以独立成分分析分离混杂、再用加权最优传输做因果细胞配对，在模拟与真实数据上优于现有方法，并应用于气道类器官病毒感染/烟雾及PBMC细胞因子组合刺激[21]；其假设前提是独立性与线性，潜在混杂可能影响估计[21]。**DynaVelo**以生成式神经常微分方程从单细胞多组学学习表达与TF motif活性的联合动态，重现野生型小鼠生发中心B细胞体内分叉动态，揭示Arid1a与Ctcf杂合缺失下的动态变化，并在计算机扰动中恢复已知TF-基因边[45]——注意其验证体系是B细胞而非类器官。综述层面则给出一个偏冷的判断：早期scRNA-seq嵌入模型与基础模型在实验生物学家中应用有限，而大规模图谱积累使AI在庞大数据背景下解读新数据集的需求变得明确，单细胞表观/多组学与Perturb-seq带来新建模机会[46]。

一个尚未被证据消解的争议是"扰动效应应当在哪里读"。Perturb-FISH强调空间邻域与细胞密度本身改变扰动后果[3]，Trellis强调CAF通过状态转变保护癌细胞[4]，而STO阵列与单细胞来源策略则刻意把体系还原到单细胞克隆以剥离异质性[8]；前者提示微环境不可省略，后者提示异质性会淹没信号。与之相关的是模型成熟度问题：hCO通过短暂激活AMPK与ERR实现转录组、蛋白质组、收缩功能与代谢能力的成熟，**MK8722+DY131使cTnI显著升高、TNNI3比例达18%（约20周胎儿心脏）**，但成年心脏特性仍未完全实现、长期电起搏有毒性[47]。这些差异意味着，跨研究比较预测精度（如84.43%与0.91、97%）并不成立，只能在各自研究内部的对照中理解其含义[5][6][7]。

### 2.2 模式生物扰动响应模型

在跨尺度扰动响应预测上，通用表格基础模型与专用单细胞模型的相对优势仍存争议。一项评估将 **TabICL** 和 **TabPFN** 与 PRESAGE、scGPT、scLAMBDA、STACK、Prophet 等专用架构在四个互补设置中比较，覆盖五个 Perturb-seq 数据集、CD4+ T 全基因组 CRISPR 与斑马鱼图谱；结果显示表格基础模型在细胞水平跨类型预测持平或更优，在伪 bulk 扰动预测上持续优于专用基线，在胚胎组成预测上具竞争力，但作者也指出专用模型在部分任务仍可能更优、且未覆盖所有生物尺度 [9]。这表明模式生物扰动建模中，领域无关的表格预训练模型可作为有竞争力的基线，而非专用架构的普遍替代。

模式生物数据也被用于跨物种轨迹重建与临床相关细胞状态的识别。另一项工作构建猕猴、狨猴与小鼠小脑皮层单细胞空间转录组图谱，发现灵长类特异 Purkinje 细胞和分子层中间神经元亚型及 GRID2 表达差异，区域选择性表达在灵长类主要位于颗粒层、在小鼠位于 Purkinje 层 [23]。两者分别体现扰动/疾病状态建模与跨物种图谱比较两条路径，但前者 AUC 数值不完整、临床验证规模未明，后者功能验证深度未明确，跨物种结论向扰动响应模型的迁移仍需谨慎。

### 2.3 跨物种迁移

跨物种迁移的第一类做法是把基因身份从“固定ID”换成可跨物种对齐的表示。SATURN用蛋白语言模型嵌入编码基因生物学性质，将功能相关基因归为宏基因后映射到联合低维空间，在人、小鼠、狐猴等图谱上实现远缘物种的注释迁移，并优于基于序列相似性/一对一同源关系的整合方法[18]。LucaCell进一步把基因表示为预训练mRNA序列嵌入、表达离散分箱后用Transformer编码，从而摆脱固定基因ID词表，在**8500万人/鼠单细胞**上预训练后支持无手动映射的跨物种注释，并扩展到染色质、50+原核与5株流感数据[19]。CAME走的是另一条路：以同源基因映射构建异质细胞-基因图，半监督学习对齐嵌入，其系统评估覆盖**649对跨物种数据集**，并支持一对多/多对多同源关系，但整合仍受同源映射质量与测序深度不一致影响[48]。三条路线对“同源”的依赖程度不同——蛋白/序列嵌入弱化显式同源映射，图方法则显式依赖它——这构成方法选择上的主要分歧。

第二类做法是跨物种预训练基础模型，差异集中在语料规模与先验注入方式。UCE完全自监督训练于人及多物种细胞图谱，构建含**3600万细胞、1000+细胞类型、8物种**的Integrated Mega-scale Atlas，新细胞无需微调即可映射[49]。GeneCompass在1.017亿人/鼠单细胞上预训练并注入启动子、GRN、基因家族、共表达四类先验知识，在细胞注释、扰动预测、剂量响应、GRN推断等任务达到或接近SOTA，但作者指出其范围主要限于人和鼠[20]。Nicheformer则把空间信息纳入预训练，SpatialCorpus-110M涵盖超1.1亿细胞、**5383万空间细胞**、73种组织，在空间依赖任务上系统性优于Geneformer、scGPT、UCE、CellPLM等，并能把空间背景迁移到解离scRNA-seq数据[50]。与之相对，mouse-Geneformer是针对小鼠的专门版本，基于1089个数据集、过滤前1.19亿细胞构建mouse-Genecorpus-20M，仅用健康野生型小鼠数据，其跨物种应用被作者列为需进一步验证[51]。可见“通用跨物种”与“单物种专用再迁移”是并存的两种策略，后者在跨物种泛化上的证据明显更弱。

面向虚拟细胞与扰动响应这一子问题，跨物种迁移开始与生成式建模结合。CellOT用神经最优传输从非时间分辨的未配对单细胞数据学习控制态到扰动态的映射，在黑色素瘤药物响应、狼疮与胶质瘤患者活检、跨物种LPS响应及造血命运演化任务上优于线性潜空间位移类方法，但其泛化依赖捕获训练队列异质性[22]。Speciesformer明确以“跨物种生成式”为定位，在含**1.31亿细胞**的SpeciesCorpus上预训练，目标是把进化表征学习与虚拟细胞状态生成结合，学习可迁移的细胞状态与状态转变，并区分保守生物学原理与物种、组织及细胞环境特异变异[52]。两者都指向“预测未观测状态”，但CellOT以最优传输给出分布间映射、证据落在具体扰动任务上，Speciesformer则以大规模预训练语料支撑状态生成，目前公开信息中尚缺可比的定量评测结果。

在脑与小胶质细胞等具体系统上，跨物种证据更多体现为“保守与分歧并存”的描述性图谱。BrainBeacon基于**1.33亿空间分辨细胞**、四物种五平台数据，通过两阶段训练整合基因表达排序、空间组织与保守遗传关系，实现跨物种脑细胞类型与解剖区域对齐，并揭示衰老相关空间调控机制[53]。小胶质细胞图谱整合超20万细胞的人鼠多区域、性别、年龄数据，识别出稳态、干扰素响应、吞噬/激活等保守亚型，并发现高表达APOE、TREM2、GPNMB的保守LAM状态[24]。更宏观的Microwell-seq跨物种细胞景观覆盖小鼠、斑马鱼、果蝇等15物种、超260万单细胞，提出结构炎症与线粒体功能障碍为衰老常见标志，并在线公开Cell Landscape门户[54]。这些工作为迁移模型提供了“哪些状态可迁移”的参照，但其结论多为图谱层面的保守性观察，与前述生成模型的预测能力之间尚缺直接对照。

### 2.4 虚拟组织与数字孪生建模

类器官平台受批次差异、纵向读数稀疏和规模化障碍限制，数字孪生被视为突破这些约束的路径之一。有综述提出 **Artificial Intelligence Virtual Organoids（AIVOs）**，亦称硅基类器官，将其定义为计算空间中实例化的类器官尺度数字孪生，以虚拟细胞、并在适当处以虚拟类器官作为最小可执行单元 [29]。该框架将多模态与纵向测量融合为通用状态表征，并使用受生物物理先验约束的虚拟仪器来模拟检测 [29]。

在架构上，该工作以**数据层—模型层—交互层**为主线，整合多模态数据与计算模型，并与物理类器官和临床决策形成闭环耦合 [29]。其提出的可复用基元包括虚拟干细胞、功能细胞和肿瘤细胞，用于连接单细胞表征与类器官乃至患者尺度模拟 [29]。证据同时指出，类器官仍依赖 Matrigel、批次差异大、以手动操作和终点测量为主，并受伦理成本与可扩展性限制 [29]。

## 3 数据资源与基准

在基准资源层面，现有工作沿两条路径展开。其一是以发育参照校准类器官：有研究构建了覆盖人海马发育过程的**单细胞图谱**，并以此作为基准评估家族性阿尔茨海默病（fAD）脑类器官，用连续发育海马图谱校准fAD类器官中神经发育相关扰动[55]。该工作明确指出iPSC来源脑类器官存在区域身份、成熟状态和细胞组成异质性，因而强调fAD突变对早期海马发育过程的影响需要在统一发育参照下解读[55]。这一思路的要点不在单一模型本身，而在于为跨类器官的比较提供连续的发育坐标。

其二是多组学扰动表型资源的整合：**MorPhiC数据门户**汇集bulk与单细胞RNA-seq、Perturb-seq、SLAM-seq、染色质可及性和代谢组学等多类扰动表型数据，第4版扩展至人iPSC及胚状体、类器官和分化模型中**300余个基因**的扰动，并采用靶向DNA、RNA和蛋白的互补策略，以基因中心导航、基因页面整合相关数据为核心进展[56]。两项证据的侧重不同：前者以发育图谱作为类器官的校准基准，后者以多组学扰动数据的门户化整合支撑基因功能查询；二者均未报告可直接横向比较的定量基准指标，故其差异主要体现在参照体系与数据组织方式上。

## 4 与临床响应的对应

在组织学与分子层面，患者来源类器官（PDO）能否忠实保留原肿瘤特征，是判断其临床对应性的前提。胰腺癌PDO重现肿瘤组织学与遗传改变[13]；卵巢癌PDO保留原肿瘤基因组特征[14]；胃癌类器官保留对应原发组织的组织学特征[15]；上皮性卵巢癌类器官维持肿瘤异质性且突变谱与亲本肿瘤一致[57]。脑肿瘤方面，**IPTO**通过将患者肿瘤外植体培养于iPSC来源脑类器官中，经组织病理、基因组、表观基因组和scRNA-seq证明其重现原肿瘤细胞异质性和分子特征[58]。这些表征多属模型保真度证据，尚不等同于临床预测效度。

将PDO药敏与患者实际反应直接对照的研究，结论总体偏向支持预测能力，但设计与癌种差异明显。转移性胃肠癌PDO生物库与患者临床试验反应对比，发现类器官与原肿瘤高度相似并可预测临床反应[16]；卵巢癌36个PDO重现患者对新辅助卡铂/紫杉醇的反应[14]；转移性结直肠癌前瞻性研究中，PDO测试对伊立替康为基础治疗的活检病灶反应预测准确率**>80%**，且未误分类不应治疗的患者[17]。胶质母细胞瘤中，**GBO-DST**与无进展生存强相关，且比MGMT启动子甲基化状态更准确预测TMZ个体反应[59]。骨肉瘤PDO可预测新辅助化疗反应与长期生存[60]。上述多为单癌种、样本量有限的研究，前瞻性验证仍是共同短板。

预测准确性的量化比较主要来自一项系统综述与荟萃分析：411对患者-模型配对（**267 PDX、144 PDO**）中，患者与匹配模型的总体治疗反应一致率为**70%**，PDX与PDO无显著差异，敏感性、特异性、阳性与阴性预测值相当；PDO应答者无进展生存延长，而PDX的这一关联仅在低偏倚风险配对中成立[25]。该分析同时指出需更多前瞻性研究才能给出确定性推荐。另一项系统综述纳入17项肿瘤学研究，认为PDO有潜力预测治疗反应，但需满足分析效度、临床效度和临床效用，建立率与周转时间影响临床落地[61]。可见争议不在方向，而在证据等级与可行性。

类器官来源部位与预测能力的关系存在内部差异。卵巢癌191个类器官（来自123例患者）的研究显示，原发肿瘤来源类器官预测准确性最高，转移灶次之，腹水来源较低[26]。这提示"类器官可预测临床反应"不能一概而论，取材部位是影响对应性的变量。胃癌研究报道类器官建成成功率**78%（57/73）**，可传至17代，高增殖类器官富集REG4、KLF4、ERBB3、HRAS、NOTCH1、MYC[15]；这类建库可行性数据与预测效度属不同层面的证据，不宜混同。

药敏读出方式本身也在被重新审视。肺癌研究指出传统AUC/IC50区分敏感与耐药存在准确性局限，据此开发整合AUC、类器官生长率与癌症分期的多参数方法**CODRP**，在PFS预后分析中优于传统AUC方法[62]。乳腺癌研究利用I-SPY2临床试验（NCT01042379）患者数据，仅以类器官可检测生物标志物为输入构建预测模型，并对26个类器官、386种化合物10个剂量进行筛选，耐药模型筛出的方案在亚型匹配患者中显示生存获益[63]。这些工作把"对应"从单一药敏表型扩展到多参数与生物标志物引导的预测框架。

计算模型开始被用于弥合类器官数据与临床响应之间的缺口。**PharmaFormer**基于自定义Transformer架构与迁移学习，先用类器官药物反应数据微调，再在TCGA肿瘤队列上预测临床反应，显著优于SVR、MLP、RF、KNN和Ridge等经典方法[64]；其局限在于类器官药物基因组数据有限。与此同时，前瞻性证据仍在积累：结直肠癌肝转移研究以30例患者、39个类器官对比指南推荐治疗，主要终点为体外药敏与体内客观反应的一致性[65]；高级别浆液性卵巢癌类器官平台则关注长期培养后药敏稳定性，该问题研究仍不足[66]。总体而言，类器官与临床响应的对应已在多个癌种获得支持性证据，但受样本量、研究异质性与前瞻性验证不足制约，尚未形成确定性推荐。

## 5 评测、可复现性与争议

评测方法本身正在成为争议焦点。统一框架对 **Nicheformer、CellPLM、scGPT-spatial、GenePT、scELMo、Novae** 六个单细胞与空间基础模型的基准测试显示，没有模型全面占优，排名随模态、预处理、token化、生物先验、域偏移和指标选择而变，模型对域偏移脆弱且可解释性有限[27]。VCBench 则把四个虚拟细胞框架整合为七个能力维度，在五个可测维度上评测 **Geneformer、scGPT、UCE、TranscriptFormer、Arc State** 及预注册线性/KNN基线，发现基线在其中 **4 个**维度匹配或超越所有基础模型，仅 TranscriptFormer 在跨模态 RNA-蛋白预测上以 **Pearson 提升 53%** 领先，同时多尺度整合与 in silico 实验无法端到端测试、跨模态结果存在污染警告[28]。两项工作对基础模型能力的判断并不一致：前者强调性能高度条件依赖，后者则直接指出简单基线在多数维度上不落下风。

泛化失败是另一条争议主线。EL-PERTURB 采用分层分布外（OOD）划分，在必需基因和全基因组 Perturb-seq 筛选数据上压力测试 **6 类架构的 20 个**扰动预测模型，结论是现有基准多依赖随机划分而掩盖了系统性失效模式，模型在真实 OOD 条件下泛化失败[10]。这与前述基准中排名随域偏移波动的观察相互呼应，也提示随机划分下的高分与 OOD 条件下的实际表现之间存在系统性落差；但三项研究使用的模型集合、数据模态与评测维度各不相同，其数字不宜跨研究直接比较。

## 6 空白与趋势

在跨物种迁移与虚拟组织建模之间，仍存在明显的证据断层。现有跨物种工作大多以**细胞类型注释迁移**或**图谱保守性比较**为终点：SATURN、LucaCell、CAME 解决的是"同一细胞类型在另一物种中如何被识别"[18][19][48]，BrainBeacon 与小脑皮层图谱解决的是"哪些区域与亚型可对齐"[53][23]，而 GeneCompass 虽在扰动预测与剂量响应任务上报告达到或接近 SOTA，其范围主要限于人与鼠[20]。**真正以"扰动响应"为迁移对象、并在类器官或模式生物上做外部验证的工作仍然稀少**：CellOT 的跨物种证据落在 LPS 响应任务上[22]，Speciesformer 以大规模语料支撑状态生成但公开信息中尚缺可比定量评测[52]。换言之，**"能对齐细胞"与"能预测扰动后的组织响应"之间尚未被同一套基准连接起来**。

从证据分布看，本方向存在若干可辨识的空白，按可操作性排序如下：

1. **类器官药敏预测缺乏跨癌种、跨研究可比的外部评测基准。** 现有临床对应性证据分散在直肠癌（准确率 84.43%）[5]、胃癌[15]、卵巢癌[14]、胰腺癌[13]、胶质母细胞瘤[59]等单癌种小样本研究中，唯一的量化汇总来自 411 对配对的荟萃分析（总体一致率 70%，PDX 与 PDO 无显著差异）[25]，且该分析明确指向前瞻性研究不足。**尚无公开的、固定划分的 PDO-临床结局配对基准数据集**，使 PharmaFormer 这类迁移模型[64]的增益无法被独立复现。取材部位影响准确性（原发>转移>腹水）[26]这一变量，也尚未被任何预测模型显式建模。

2. **心脏与血管类器官的扰动响应建模显著落后于肿瘤类器官。** 现有心脏类器官工作集中在成熟化与设计优化：几何设计库用 230 个类器官、10 项功能变量做无监督与集成学习[39]，AMPK/ERR 激活实现转录组、蛋白质组与收缩功能成熟[47]，LWD-Miniscope 提供 228 lp/mm@60 帧/秒 的高时空分辨钙成像[40]。**但这些都不是"扰动—响应预测"模型**：没有心脏类器官上的 CRISPR 筛选建模，也没有药敏与患者结局的对应研究。血管方向在本清单中仅有动脉粥样硬化跨物种单细胞轨迹重建与 20 基因 panel[67]，属描述性识别而非类器官扰动预测。这与肿瘤方向已出现切割/CRISPRi/CRISPRa/单细胞四类筛选体系[11]形成明显落差。

3. **空间读出与扰动建模的结合仍停留在方法演示，未进入规模化筛选。** Perturb-FISH 已在 3D 异种移植组织中展示适用性，但作者自陈 gRNA 仅 20bp 难以 tiling、需原位扩增、3D 应用有限[3]；类器官空间转录组基准则报告 RNA 捕获效率低于参考组织、造血与悬浮肾类器官存在转录扩散与单细胞注释困难[12]。**两侧的技术瓶颈叠加，意味着"空间分辨的类器官扰动筛选"目前没有可用的规模化数据资源**，也就无从训练空间扰动响应模型。

4. **模式生物扰动模型与类器官模型之间缺少共享的响应表征。** 小鼠侧有 mouse-Geneformer（1.19 亿细胞预训练，但仅用健康野生型数据，跨物种应用待验证）[51]；斑马鱼侧仅见表格基础模型在胚胎组成预测上的竞争力评估[9]；线虫与果蝇侧在本清单中只有 Microwell-seq 图谱层面的覆盖[54]。**没有任何工作把斑马鱼胚胎表型、小鼠多器官扰动与类器官药敏放进同一预测框架并做迁移验证**，跨物种迁移到人的链条在模式生物一端实际是断开的。

5. **评测层面已出现对"高分"的系统性质疑，但尚无面向类器官/模式生物的专用 OOD 基准。** 统一基准显示六个单细胞与空间基础模型无全面占优、排名随域偏移与指标选择变化[27]；VCBench 发现线性/KNN 基线在 4 个维度匹配或超越所有基础模型[28]；EL-PERTURB 用分层 OOD 划分证明 20 个扰动预测模型在真实 OOD 下泛化失败[10]。**这三项评测的对象都是细胞系或通用单细胞数据，没有一项以类器官批次效应、模式生物品系差异或跨物种同源缺失作为 OOD 维度**——而这恰恰是本方向最现实的失效来源。

6. **虚拟类器官框架已提出分层架构，但缺少可执行的最小验证闭环。** AIVO 综述给出数据层—模型层—交互层主线与虚拟干细胞/功能细胞/肿瘤细胞三类可复用基元[29]，并指出类器官仍依赖 Matrigel、批次差异大、以手动操作和终点测量为主。**目前没有工作按该架构报告"预测—湿实验验证—反馈修正"的完整闭环结果**；MorPhiC 门户虽整合 300 余个基因的多组学扰动表型[56]，但未报告可横向比较的定量基准指标。这构成从"框架提案"到"可评测系统"之间最直接的空缺。

综合看，**本方向的趋势是从"能否建成类器官/能否筛出命中"转向"预测能否在外部数据上成立"**：临床对应性研究开始引入多参数读出（CODRP 优于传统 AUC）[62]与生物标志物引导的预测框架[63]，扰动建模开始显式处理时间维度（SCOPE 的四类反应划分[42]、DiRL 的序列决策[43]），评测则开始用 OOD 划分压力测试泛化[10]。**但三条线尚未交汇**：临床对应性研究不使用扰动预测模型，扰动模型不在临床配对数据上评测，OOD 基准不覆盖类器官与跨物种场景。这一未交汇处，是本方向最值得投入的空白。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 类器官与器官芯片扰动建模 | 朝阳 | 已有大规模患者来源类器官药敏与临床结局对应的强证据（[5] 630 引、[33] 367 引），说明读出与扰动体系已可用；但 2025 年才出现 CRISPR 筛选 + 空间转录组同步读出（[3]），方法学仍在快速换代，尚未收敛为统一建模范式 |
| 2.2 模式生物扰动响应模型 | 证据不足 | 雷达样本仅 3 篇，且以图谱/摘要为主（[23] 跨物种小脑空间图谱、[67] 跨物种动脉粥样硬化重建），缺少剂量/时间响应预测的建模实证；[9] 提示表格基础模型可跨体系做扰动预测，但仅 1 引，不足以判定阶段 |
| 2.3 跨物种迁移 | 朝阳 | 方法层已出现神经最优传输做扰动响应预测（[22] 364 引）与通用细胞嵌入/空间基础模型（[49]、[50]），说明「表征 + 迁移」路线活跃；但跨物种细胞景观资源（[54]）与迁移方法尚未对接成统一评测，方法未收敛 |
| 2.4 虚拟组织与数字孪生建模 | 证据不足 | 雷达样本仅 1 篇概念性工作（[29] AI 虚拟类器官），无第二篇独立证据支撑方法或验证，属少量探索（引用少于 2 篇证据，不下阶段结论） |
| 3 数据资源与基准 | 证据不足 | 仅 2 篇且均无引用数据（[55] 发育海马图谱基准、[56] MorPhiC 资源），不足以判断该细分方向阶段 |
| 4 与临床响应的对应 | 成熟 | 患者来源类器官预测放化疗/化疗响应已在多癌种重复验证（[16] 1852 引、[17] 694 引、[13] 403 引），结论方向一致、以增量与临床转化为主；但注意心脏/血管类器官的临床对应证据在雷达样本中缺失 |
| 5 评测、可复现性与争议 | 萌芽 | 2026 年集中出现单细胞/空间基础模型统一基准（[27]、[28]）与「扰动预测模型分布外失效」的严格基准（[10]），均为新出、低引用，属刚起步的批判性工作 |

**整体判断**：这个方向整体处于**朝阳期偏早**——类器官扰动读出与临床对应已成熟（2.1、4），但**建模层（跨物种迁移、虚拟组织）方法未收敛**，且 2026 年才刚出现针对扰动预测的严格分布外基准（[10]），意味着「现有模型是否真的可迁移」尚未被验证。窗口期估计 **12–24 个月**：跨物种基础模型与空间读出正在快速铺开（雷达样本近两年占比 **0.55**、CNS 占比 **0.24**，仅作样本线索），一旦基准确立、评测口径统一，纯方法增量空间会迅速收窄。最大不确定性是**跨物种/跨体系迁移的泛化性**：若分布外失效被反复证实，则「小鼠/斑马鱼→人」的预测叙事需要重写为「同源映射 + 不确定性量化」，这会改变切入点的价值排序。

**接下来怎么做**：
1. **做「跨物种扰动响应迁移」的严格基准 + 失效诊断**：用公开跨物种单细胞图谱（[54]）与神经最优传输类方法（[22]）复现，再叠加分布外切分（[10]）。现在做是因为基准刚出现、尚无公认结论，先做者定义评测口径；产出是可复现 benchmark + 失效模式分类，直接对接他的公共数据 demo 能力。
2. **把类器官 CRISPR + 空间读出当作建模主战场**：以 [3] 的「CRISPR 筛选 + 空间转录组同步读出」为范式，用 [33] 的微流控组合药筛设计扰动矩阵，建「扰动→空间邻域响应」预测模型。现在做是因为这类数据 2025 才出现、方法空白最大，且与他类器官 + 多组学合作项目直接同构。
3. **用基础模型表征做迁移骨架，而非从零训练**：以通用细胞嵌入（[49]）与空间基础模型（[50]）为冻结表征，只训轻量迁移头，并用统一基准校验（[27]、[28]）。现在做是因为基础模型已可用但缺体系内验证，轻量方案算力可控、易出可复现结果。
4. **优先切心脏/血管类器官药敏与患者结局对应**：临床对应方向已成熟（[16]、[17]），但雷达样本中**心脏/血管类器官的临床对应证据缺失**，是明确的低竞争缺口；用患者来源类器官药敏 + 多组学读出，做「药敏→结局」的预测校准与不确定性估计。现在做是因为结直肠/胰腺已拥挤，心血管侧仍空白。
5. **把「虚拟组织」作为叙事出口而非当前主攻**：以 [29] 为概念锚点，把 1–3 的产出组装成「扰动→组织级响应」的轻量数字孪生 demo（空间邻域 + 细胞类型反卷积，参考 [35]）。现在做是因为该细分仅萌芽、单篇概念工作，适合用已有模型拼装占位，成本低且能作为合作项目的交付物。

## 参考文献

1. In-organoid single-cell CRISPR screening reveals determinants of hepatocyte differentiation and maturation.. Genome biology 2023. https://doi.org/10.1186/s13059-023-03084-8
2. Single-Cell Analysis Guides Organoid CRISPR Screening to Reveal NF1 as a Gatekeeper of Cervical Squamous Malignant Transformation.. Cancer Research 2026. https://doi.org/10.1158/0008-5472.CAN-25-5315
3. Simultaneous CRISPR screening and spatial transcriptomics reveal intracellular, intercellular, and functional transcriptional circuits.. Cell 2025. https://doi.org/10.1016/j.cell.2025.02.012
4. Trellis tree-based analysis reveals stromal regulation of patient-derived organoid drug responses.. Cell 2023. https://doi.org/10.1016/j.cell.2023.11.005
5. Patient-Derived Organoids Predict Chemoradiation Responses of Locally Advanced Rectal Cancer.. Cell Stem Cell 2019. https://doi.org/10.1016/j.stem.2019.10.010
6. Image-based profiling and deep learning reveal morphological heterogeneity of colorectal cancer organoids. Comput. Biol. Medicine 2024. https://doi.org/10.1016/j.compbiomed.2024.108322
7. Deciphering Anti‐Cancer Drug Efficacy Through Nanomechanical Vibrations in Living Gastric Cancer Organoids. Advancement of science 2026. https://doi.org/10.1002/advs.76878
8. Single-Cell-Derived Tumor Organoid (STO) arrays on a microfluidic chip for personalized drug screening to address heterogeneity-induced drug resistance in colorectal cancer. Microsystems & Nanoengineering 2025. https://doi.org/10.1038/s41378-025-01068-1
9. Tabular Foundation Models Are Competitive Cellular Perturbation Predictors Across Biological Scales. bioRxiv 2026. https://doi.org/10.64898/2026.06.28.735106
10. Genetic Perturbation Prediction Models Fail Out-of-Distribution: A Rigorous Benchmark and Systematic Evaluation.  . https://doi.org/10.64898/2026.10.16.759604
11. Large-scale CRISPR screening in primary human 3D gastric organoids enables comprehensive dissection of gene-drug interactions.. Nature communications 2025. https://doi.org/10.1038/s41467-025-62818-3
12. Application of spatial transcriptomics across organoids for a high-resolution, spatial whole-transcriptome benchmarking dataset. iScience 2026. https://doi.org/10.1016/j.isci.2026.115827
13. Pancreatic cancer organoids recapitulate disease and allow personalized drug screening. Proceedings of the National Academy of Sciences of the United States of America 2019. https://doi.org/10.1073/pnas.1911273116
14. Patient-Derived Ovarian Cancer Organoids Mimic Clinical Response and Exhibit Heterogeneous Inter- and Intrapatient Drug Responses.. Cell Reports 2019. https://doi.org/10.1101/2019.12.12.19014712
15. Personalized drug screening using patient-derived organoid and its clinical relevance in gastric cancer.. Cell reports. Medicine 2024. https://doi.org/10.1016/j.xcrm.2024.101627
16. Patient-derived organoids model treatment response of metastatic gastrointestinal cancers. Science 2018. https://doi.org/10.1126/science.aao2774
17. Patient-derived organoids can predict response to chemotherapy in metastatic colorectal cancer patients. Science Translational Medicine 2019. https://doi.org/10.1126/scitranslmed.aay2574
18. Toward universal cell embeddings: integrating single-cell RNA-seq datasets across species with SATURN. Nature Methods 2024. https://doi.org/10.1038/s41592-024-02191-z
19. LucaCell: a sequence-centric foundation model for cross-species single-cell analysis. bioRxiv 2026. https://doi.org/10.64898/2026.09.08.750024
20. GeneCompass: deciphering universal gene regulatory mechanisms with a knowledge-informed cross-species foundation model.. Cell research 2024. https://doi.org/10.1038/s41422-024-01034-y
21. Causal identification of single-cell experimental perturbation effects with CINEMA-OT.. Nature methods 2023. https://doi.org/10.1038/s41592-023-02040-5
22. Learning single-cell perturbation responses using neural optimal transport. bioRxiv 2021. https://doi.org/10.1038/s41592-023-01969-x
23. Cross-species single-cell spatial transcriptomic atlases of the cerebellar cortex. Science 2024. https://doi.org/10.1126/science.ado3927
24. Single-Cell Atlas of Microglia Reveals Conserved and Divergent Cell Populations in Mouse and Human Brain 2255696. Journal of Immunology 2026. https://doi.org/10.1093/jimmun/vkag141.278
25. Comparative analysis of patient-derived organoids and patient-derived xenografts as avatar models for predicting response to anti-cancer therapy.. Cancer Treatment Reviews 2026. https://doi.org/10.1016/j.ctrv.2026.103190
26. Patient-derived ovarian cancer organoids as platforms for predicting platinum resistance and screening tumor stem cell inhibitors.. Drug resistance updates 2026. https://doi.org/10.1016/j.drup.2026.101411
27. Harmonised benchmarking of foundation models for single-cell and spatial transcriptomics reveals context-dependent generalisation.  2026. https://arxiv.org/abs/2607.17227
28. VCBench: A Multi-Dimensional Benchmark for Single-Cell Foundation Models. bioRxiv 2026. https://doi.org/10.64898/2026.06.18.733146
29. Artificial Intelligence Virtual Organoids (AIVOs).. Bioactive materials 2025. https://doi.org/10.1016/j.bioactmat.2025.12.030
30. Decoding morphogen patterning of human neural organoids with a multiplexed single-cell transcriptomic screen. bioRxiv 2024. https://doi.org/10.1101/2024.02.08.579413
31. Multiplexing cortical brain organoids for the longitudinal dissection of developmental traits at single-cell resolution.. Nature methods 2024. https://doi.org/10.1038/s41592-024-02555-5
32. Application of spatial transcriptomics across organoids: a high-resolution spatial whole-transcriptome benchmarking dataset. bioRxiv 2026. https://doi.org/10.1101/2025.05.04.651803
33. Automated microfluidic platform for dynamic and combinatorial drug screening of tumor organoids. Nature Communications 2020. https://doi.org/10.1038/s41467-020-19058-4
34. Trellis Single-Cell Screening Reveals Stromal Regulation of Patient-Derived Organoid Drug Responses. bioRxiv 2023. https://doi.org/10.1101/2022.10.19.512668
35. Deconvolution of cell type-specific drug responses in human tumor tissue with single-cell RNA-seq. Genome Medicine 2020. https://doi.org/10.1186/s13073-021-00894-y
36. Integrating artificial intelligence-driven digital pathology and genomics to establish patient-derived organoids as new approach methodologies for drug response in head and neck cancer.. Oral oncology 2025. https://doi.org/10.1016/j.oraloncology.2025.107742
37. Abstract 494: Multi-omics patient-derived organoid embeddings predict targeted therapy response and KRAS inhibitor sensitivity.. Cancer Research 2026. https://doi.org/10.1158/1538-7445.am2026-494
38. A deep learning-based computational pipeline predicts developmental outcome in retinal organoids.. PLoS biology 2026. https://doi.org/10.1371/journal.pbio.3003597
39. Design optimization of geometrically confined cardiac organoids enabled by machine learning techniques.. Cell reports methods 2024. https://doi.org/10.1016/j.crmeth.2024.100798
40. Heart‐on‐a‐Miniscope: A Miniaturized Solution for Electrophysiological Drug Screening in Cardiac Organoids. Small 2024. https://doi.org/10.1002/smll.202409571
41. Spatio-Temporal Analysis of Patient-Derived Organoid Videos Using Deep Learning for the Prediction of Drug Efficacy. 2023 IEEE/CVF International Conference on Computer Vision Workshops (ICCVW) 2023. https://doi.org/10.1109/ICCVW60793.2023.00425
42. Systematic modeling of phenotypic drug response profiles in patient-derived organoids. bioRxiv 2026. https://doi.org/10.64898/2026.07.29.741618
43. Reinforcement learning enables single-cell foundation models to learn cellular differentiation. bioRxiv 2025. https://doi.org/10.64898/2025.12.09.693267
44. Accelerating Leigh syndrome drug discovery through deep learning screening in brain organoids.. Nature communications 2026. https://doi.org/10.1038/s41467-026-71391-2
45. Deep dynamical models of single-cell multiomic velocities predict loss-of-function and rescue perturbations in B cells.. Nature biotechnology . https://doi.org/10.1038/s41587-026-03348-1
46. Emerging frontiers for AI in single-cell genomics.. Molecular cell . https://doi.org/10.1016/j.molcel.2026.09.014
47. Maturation of human cardiac organoids enables complex disease modeling and drug discovery.. Nature cardiovascular research 2025. https://doi.org/10.1038/s44161-025-00669-3
48. Cross-species cell-type assignment from single-cell RNA-seq data by a heterogeneous graph neural network. bioRxiv 2021. https://doi.org/10.1101/gr.276868.122
49. Universal Cell Embeddings: A Foundation Model for Cell Biology. bioRxiv 2026. https://doi.org/10.1101/2023.11.28.568918
50. Nicheformer: a foundation model for single-cell and spatial omics. bioRxiv 2024. https://doi.org/10.1038/s41592-025-02814-z
51. Mouse-Geneformer: A deep learning model for mouse single-cell transcriptome and its cross-species utility. bioRxiv 2024. https://doi.org/10.1371/journal.pgen.1011420
52. Speciesformer learns conserved cellular states for cross-species generative virtual cell modeling.  . https://doi.org/10.64898/2026.09.22.752128
53. BrainBeacon: A Cross-Species Foundation Model for Single-cell Resolved Brain Spatial Transcriptomics. bioRxiv 2025. https://doi.org/10.1101/2025.07.08.663729
54. Construction of a cross-species cell landscape at single-cell level. Nucleic Acids Research 2022. https://doi.org/10.1093/nar/gkac633
55. A lifespan single-cell atlas of the human developing hippocampus benchmarks familial Alzheimer's disease brain organoids..  . https://doi.org/10.64898/2026.09.18.752796
56. The molecular phenotypes of null alleles in cells (MorPhiC) data resource.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1238
57. Patient-derived organoids predict responses to chemotherapy and PARP inhibitors in advanced ovarian cancer. Journal of Translational Medicine 2026. https://doi.org/10.1186/s12967-025-07112-y
58. Individualized patient tumor organoids faithfully preserve human brain tumor ecosystems and predict patient response to therapy.. Cell stem cell 2025. https://doi.org/10.1016/j.stem.2025.01.002
59. Patient-derived organoids predict personalized drug response and reveal alternative therapeutic options in glioblastoma. Cell Reports Medicine 2026. https://doi.org/10.1016/j.xcrm.2026.102850
60. Personalized prediction of chemotherapy efficacy in osteosarcoma through patient-derived organoids: correlation with survival and tumor proliferation potential. Journal of experimental & clinical cancer research : CR 2025. https://doi.org/10.1186/s13046-025-03541-1
61. Patient-derived organoids as a predictive biomarker for treatment response in cancer patients. npj Precision Oncology 2021. https://doi.org/10.1038/s41698-021-00168-1
62. Abstract 2503: Lung cancer organoid-based diagnostic response prediction (CODRP) for predicting anticancer drug response and progression-free survival. Cancer Research 2026. https://doi.org/10.1158/1538-7445.am2026-2503
63. Biomarker-guided responses in patient-derived organoids predict effective therapies in breast cancer. Cell Reports Medicine 2026. https://doi.org/10.1016/j.xcrm.2026.102973
64. PharmaFormer predicts clinical drug responses through transfer learning guided by patient derived organoid. npj Precision Oncology 2025. https://doi.org/10.1038/s41698-025-01082-6
65. Prospective comparison of patient-derived organoid drug screening with standard guideline recommendations for colorectal cancer liver metastasis.. Journal of Clinical Oncology 2026. https://doi.org/10.1200/jco.2026.44.16_suppl.e15609
66. Longitudinal prediction of drug response in high-grade serous ovarian cancer organoid cultures aligning with clinical responses. bioRxiv 2024. https://doi.org/10.1016/j.jare.2025.08.009
67. Abstract 4372183: Cross-species single-cell reconstruction of atherosclerosis reveals predictive monocytes for acute coronary events. Circulation 2025. https://doi.org/10.1161/circ.152.suppl_3.4372183
68. AI-driven framework modeling perturbation in brain organoids reveals candidate genes for autism. bioRxiv 2026. https://doi.org/10.64898/2026.08.22.746387
