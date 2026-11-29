# 人群健康与多组学 AI · 方向背景报告

证据 127 篇 · 覆盖度 0.85 · 第 17 轮 · 更新 2026-11-29 · 数字核验删句 1

## 本次变更

- 新增 [119] EHRMENEIA: A Benchmark for Foundation Models on Longitudinal Electronic Health Records

## 摘要（TL;DR）

- Delphi-2M 在 UK Biobank 约 40 万参与者上训练，可同时预测 1000 多种疾病的未来发生率并模拟终身轨迹 [1]。
- Foresight 强调自由文本约占 EHR 的 80%，作者明确其当前形式不宜直接用于临床决策支持 [2]。
- ALADYNOULLI 在三个生物库 n>683,000、348 种疾病上识别出 21 个可复制特征，基于特征的 GWAS 发现 151 个全基因组显著位点 [3]。
- EHR-MPC 在 8 家医院 ICU 队列上离线策略性能与强化学习基线相当、模拟性能更优 [4]。
- GenEHR 在五个大型 EHR 队列中完成 17 种癌症的风险分层验证 [5]。
- UK Biobank Pharma Proteomics Project 在 54,219 人中检测 2,923 种蛋白，发现 14,287 个主要遗传关联、81% 为既往未报道 [6]。
- 在 AOU、PMBB、UCLA 三个生物库的 171,095 人中比较 48 个冠心病 PRS，群体水平表现相似者在个体层面一致性差 [7]。
- 在 27 个 UKB 性状上，AlphaGenome 与 Borzoi 衍生注释的位点发现中位增益为 1.8%、3.8%，低于 baselineLD 的 5.1%，GPN-Star 甚至减少发现 [8]。
- 家族感知的 All of Us v9 基准将整个家族组分固定分配到发现、校准和测试集，以消除亲属数据泄漏 [9]。
- HELICS 使用 UKB 无定相基因型覆盖 chr15 的 18,784 SNP 及全基因组 600,336 SNP，其局限在于低 MAF 变异 R² 偏低且生成样本 NN IBS 相似度较高 [10]。

## 1 背景与定义

人群健康与多组学 AI 的边界，首先由“数据底座”划定：它讨论的不是单中心、单病种的临床模型，而是**在万人以上、带健康记录链接的前瞻性队列或全国登记上做建模**。UK Biobank 以 50 万 40–69 岁参与者、基线问卷与生物样本加健康记录链接起步，设计上就预期 20 年随访累积足够事件量以评估中老年复杂疾病的遗传与非遗传决定因素 [11]；All of Us 则以至少 100 万人的多样化招募为目标，截至 2019 年 7 月已有 >175,000 人贡献生物样本、>80% 来自历史上研究不足群体 [12]。FinnGen 走的是另一条路：整合 9 个芬兰生物库与全国健康登记、224,737 人插补基因型与 1,932 个终点 [13]。**这三类资源代表了“深度表型+遗传”“多样性招募”“隔离人群+登记链接”三种不同取向，也决定了后续方法学问题的形态**。队列综述把这一演化概括为从描述性关联转向机制发现、精细风险分层与遗传导向治疗开发，并日益全球化与多样化 [14]。

演化脉络上，基因组层率先完成规模化。UK Biobank 在约 50 万人上完成质控与约 9600 万变异插补 [15]，随后对 490,640 人做平均 32.5× 的全基因组测序，识别约 15 亿变异，较插补芯片增 18.8 倍、较全外显子测序增 >40 倍，但 93.5% 为非芬兰欧洲 ancestry [16]。关联方法随之升级：BOLT-LMM 在全部 459K 欧洲样本上保留相关个体，身高的统计功效等效于 650K 样本，23 个性状的独立位点从 5,839 增至 10,759（+84%）[17]；跨祖源的 Pan-UK Biobank 对 7,271 个表型做混合模型关联与荟萃，新发现 14,676 个仅欧洲祖源分析未检出的位点 [18]。**这一阶段的标志是“位点发现”而非“个体预测”，且祖源不均衡从一开始就是结构性约束**。

第二层演化是组学层的接入，血浆蛋白组整合最深。UK Biobank Pharma Proteomics Project 在 54,219 人中检测 2,923 种蛋白，报告 14,287 个主要遗传关联、81% 为既往未报道 [6]；罕见变异层面，49,736 人的 exome-wide 分析识别 5,433 个罕见基因型-蛋白关联，PTV 信号 99.4% 与蛋白降低相关 [19]。这些 pQTL 图谱把“遗传变异—分子表型—疾病”串成可检验的链条：53,026 人的蛋白组图谱关联 406 种现患与 660 种新发疾病，183 种疾病判别 AUC>0.80，并通过 pQTL 确定 474 个因果蛋白与 37 个药物重定位机会 [20]。代谢组侧，三国生物库 700,217 人的代谢组风险评分实现跨库重复 [21]。**组学整合的核心问题由此从“能否关联”转为“关联能否跨队列、跨祖源复现，以及能否支撑因果与靶点判断”**。

第三层演化是把纵向 EHR 本身当作可生成、可模拟的对象。BEHRT 与 Med-BERT 把诊断序列当作医学概念序列做 Transformer 预训练 [22][23]；Delphi-2M 在 UK Biobank 训练、丹麦登记验证，可同时预测 1000 多种疾病的未来发生率并模拟终身轨迹 [1]；Foresight 强调自由文本约占 EHR 的 80% [2]；Foresight-England 把规模推到约 6100 万人但因数据访问暂停无法导出定量结果 [24]。与之并行的是共病结构发现：ATM 在 UK Biobank 282,957 人与 All of Us 211,908 人中识别 52 种共病异质性疾病，18 个亚型的 PRS 显著异于同病其他亚型 [25]；ALADYNOULLI 以贝叶斯生成框架联合建模纵向诊断、年龄与多基因风险，在三个生物库 n>683,000 上识别 21 个可复制特征 [3]。**这一层把“疾病”从离散标签变成轨迹与亚型，但也把评估难题放大：仿真结果与真实临床的差距、跨编码系统与跨机构的稳健性，都还没有统一答案** [4][26]。

由此可以界定本方向的核心问题，它们彼此耦合而非并列。其一是**表型定义与尺度**：基于处方镇痛药定义的慢性疼痛 GWAS 在 UKB 与 FinnGen 各约 50 万人中识别 140 个关联、78 个为新发现 [27]，而幂变换可解释 45% 的多基因评分 G×E 信号、身高 G×性别效应随对数尺度消失 [28]，SIQReg 在 25 个性状中 24 个拒绝默认尺度 [29]——**同一批数据换一种表型或尺度，遗传图景就会改变**。其二是**个体层面可靠性**：在三个生物库 171,095 人中比较 48 个冠心病 PRS，群体水平表现相似者在个体层面一致性差 [7]；而 All of Us 与 UKB 联合开发的 32 个性状多血统 PRS 显示精度随血统分歧线性下降、多血统训练可减缓 [30]。其三是**评估泄漏与基准规范**：家族感知的 All of Us v9 基准把整个家族组分固定分配到发现、校准与测试集以消除亲属数据泄漏 [9]，这类设计目前仍是少数而非惯例。

最后需要标出方向的外部约束。EHR 数据通路本身不可简单互换：All of Us 中患者介导与提供者来源 EHR 在人群构成、WGS 覆盖（35.2% vs 83.2%）与关联复制上均存在差异 [31]；跨版本编码需要 ICD-8 到 ICD-10 的单向映射才能连接超半世纪登记数据，且未提供反向映射 [32]；Phecodes 依赖 ICD 编码、存在编码误差与表型异质性 [33]。**因此，本方向的“AI 建模”不能与数据治理、表型标准化和祖源代表性分开讨论——这三者共同决定了模型结论能走多远**。

## 2 方法学


### 2.1 生成式疾病轨迹模型

在纵向 EHR 上做生成式建模，最直接的一类工作是把患者病史当作序列来学。**Delphi-2M** 改造 GPT 架构，在 UK Biobank 约 40 万参与者上训练、在丹麦登记数据中验证，词汇覆盖 ICD-10 顶层诊断及性别、BMI、吸烟、饮酒和死亡，可同时预测 **1000 多种疾病**的未来发生率并模拟终身轨迹 [1]。**Foresight** 则强调自由文本约占 EHR 的 **80%**，用生成式预训练 Transformer 融合结构化与文本数据，覆盖 18 类 SNOMED 概念并支持日/周/月多时间分辨率预测，作者明确其当前形式不宜直接用于临床决策支持 [2]。同名的 Foresight-England 把规模推到约 **6100 万人**的全国纵向 EHR、243M 参数解码器，但因 NHS England 暂停数据访问，定量结果无法导出，只留下分词、训练与评估的方法学模板 [24]——这与前两项工作报告了完整预测结果形成明显落差，也提示国家级部署中的数据治理约束。

第二类工作把生成模型与遗传、亚型结构结合，追问“轨迹背后的异质性”。**ALADYNOULLI** 以贝叶斯生成框架联合建模纵向诊断、年龄和多基因风险，采用概率混合而非混合概率的形式处理共病与慢性病，在三个生物库 **n>683,000**、随访 52 年、348 种疾病上识别出 **21 个**可复制特征，跨队列组成保留中位 **80%**，基于特征的 GWAS 发现 **151 个**全基因组显著位点，包括单性状分析遗漏的心血管关联 [3]。与之呼应，AD/PD 研究把诊断前 EHR 按就诊、年龄和日历年标记化，用 Transformer 嵌入加 K-means 在 CPRD Aurum 与 UK Biobank 逾 10 万患者中为每种疾病找出 **5 个**可复制亚型，亚型间 5 年死亡与住院预后存在差异并与基因型关联 [34]。VaDeSC-EHR 走的是另一条路：用 Transformer 变分自编码器加 Weibull 混合生存分布，把风险建模与聚类直接整合，而非先聚类再分层 [35]。三者都指向“诊断类别内部仍有生物学亚型”，但 ALADYNOULLI 强调遗传证据的加入，后两者依赖聚类数预设与有限外部验证。

第三类把生成模型当作可干预的模拟器。**EHR-MPC** 训练生成式 EHR 患者数字孪生预测干预下轨迹，再用模型预测控制在推理时规划脓毒症治疗，在 8 家医院 ICU 队列上离线策略性能与强化学习基线相当、模拟性能更优 [4]。NOAH 以时间感知、任务无关的生成式 Transformer 原生处理图像、时序、分类与文本，基于 MIMIC 家族 **559M** 事件、**299,000** 患者训练，支持自回归预测、零样本分类和反事实干预模拟 [36]。LifeLong Digital Twin 则把事件组织为每日健康状态并累积为终身上下文，在 25 个疾病终点、3 类任务、4 个语言模型上，疾病识别 F1 从 **0.422** 升至 0.504（Context）和 0.515（Harness），但作者自陈缺乏配对不确定性与消融、未确立统计显著性 [37]。这类工作的共同弱点是仿真评估与真实临床的差距，以及对外部泛化的验证不足。

还有一类把生成式表征用于风险分层与早期预警，而非轨迹模拟本身。**GenEHR** 用自回归生成模型学习诊断、用药、检验值和操作等多模态病史并显式建模就诊间隔，把通用患者表征与参数高效的有监督适配结合，在五个大型 EHR 队列中完成 **17 种**癌症的风险分层验证 [5]。All of Us 的 **297,861** 人研究则用 12 项生物标志物 3 年轨迹特征训练 LightGBM，AUROC **0.797** 优于静态汇总的 **0.755**（P<0.001），匹配分析为 0.727 对 0.680，并可提前 3–12 个月持续预测，但缺乏外部队列验证 [38]。MiGHT-EHR 以异构图 Transformer 加双平衡多任务学习，在 MIMIC-III/IV 四任务上平均超越 SOTA，死亡率与再入院提升尤为显著，局限是仅用 MIMIC 两个数据集 [39]。这些结果说明轨迹信息的增量价值在多个队列中可复现，但各研究人群与终点不同，数值不宜横向比较。

### 2.2 多组学与遗传整合

在生物样本库尺度上，多组学与遗传数据的整合首先体现为大规模关联资源的构建。另一项针对 281,104 人的外显子 PheWAS 覆盖 17,361 个二分类和 1,419 个定量表型，识别 632 个全基因组显著 ExWAS 变异，并刻画 PTV 携带谱：96% 的基因有杂合 PTV 携带者、20% 有纯合或半合 PTV [40]。在 394,841 名欧洲裔中，单变异与基因负荷/SKAT-O 检验覆盖 4,529 个表型，测试了 8,074,878 个单变异和 75,767 个基因-注释组 [41]。这些工作共同把罕见编码变异的表型谱从少数性状推向全表型组，但均以欧洲裔为主，非欧洲祖源分辨率有限 [42] [40]。

常见变异的关联图谱则更早实现规模化。452,264 名欧洲裔参与者的 118 个连续与 660 个二分类性状被汇总为 GeneATLAS，包含 9,113,133 个变异关联结果和超 3000 万插补变异汇总统计 [43]。方法学上，BOLT-LMM 在全部 459K 欧洲样本上保留相关个体运行，身高的统计功效等效于 **650K 样本**，23 个性状的独立位点从 5,839 增至 **10,759（+84%）** [17]；BASIL 则用 screen-solve-check 迭代 Lasso 处理约 50 万人、>80 万 SNP 的超大规模稀疏回归，保证完整 Lasso 解的精确性 [44]。跨祖源方向上，Pan-UK Biobank 对 7,271 个表型做混合模型关联与跨祖源荟萃，新发现 **14,676 个**仅欧洲祖源分析未检出的位点 [18]；GBMI 汇集 23 个生物样本库、220 万人、14 个疾病终点，覆盖六大祖源（欧洲 1.4M、东亚 415K 等）[45]。这些结果说明增加祖源多样性可带来新位点，但各库祖源构成仍不均衡。

血浆蛋白组是整合最深的一层。UK Biobank Pharma Proteomics Project 在 54,219 人中检测 2,923 种蛋白，发现 **14,287 个主要遗传关联、81% 为既往未报道**，精细映射出 29,420 个独立信号，并在 17,806 人复制中 95.6% 的 cis 与 64.1% 的 trans 关联显著 [6]。罕见变异层面，49,736 人的 exome-wide 分析识别 5,433 个罕见基因型-蛋白关联（81% 为既往 GWAS 未检出）和 1,962 个基因水平关联，STAB1/STAB2 分别关联 77 和 41 个蛋白，PTV 信号 **99.4% 与蛋白降低相关** [19]。非欧洲祖源的 pQTL 研究在 ARIC 的 7,213 名欧裔与 1,871 名非裔中分别找到 2,004 和 1,618 个有 cis 关联的蛋白，多数重叠但存在人群特异位点 [46]；MHC 区多祖源映射在 2,920 个蛋白中鉴定 13 个 cis、606 个 trans 关联，多数跨祖源一致，并发现东亚人群 EDAR 的祖先富集关联 [47]。All of Us 的多样本队列则检出 182,246 个 QTL，其中 54,255 个精细定位到罕见变异、59.4%（32,235 个）解析为单一因果变异，罕见变异效应更易受祖源限制并富集于孟德尔疾病基因（OR=1.4）[48]。

蛋白组关联的解析方式也在分化。蛋白比值 GWAS 利用 UKB Olink 1,463 种蛋白、54,000 余样本复制 4,248 个 rQTL，显著 p-gain 蛋白对富集已知互作 **7.6 倍**，比值分析较单蛋白 GWAS 新增 **24.7%** 遗传信号 [49]。cis-by-trans 上位效应映射则聚焦蛋白水平互作，用三明治方差估计控制假阳性，识别出以 **ABO 为中心**的互作网络 [50]。结构变异层面，长读长参考面板在 54,306 人中插补 54,578 个 SV 和 15,826 个 VNTR，二者共同解释蛋白丰度遗传力约 **8.0%**，123 种蛋白主要由 SV 驱动，并鉴定 8,065 个 SV-蛋白与 4,101 个 VNTR-蛋白独立关联 [51]。非加性效应方面，正交等位基因重编码框架在最多 399,943 人中分析 2,906 个蛋白和 55 个数量性状，发现约三分之一同源基因-蛋白关系呈非线性剂量效应，且该方法在 HWE 偏离下保持校准（λGC=0.94），而标准重编码膨胀至 λGC=78.3 [52]。这些工作表明，同一蛋白位点的遗传效应可因建模方式（比值、互作、SV、非加性）而呈现不同图景。

蛋白组与疾病的连接既有图谱式扫描也有预测式建模。53,026 人的血浆蛋白组图谱关联 406 种现患和 660 种新发疾病及 986 种健康性状，报告 168,100 个蛋白-疾病关联和 554,488 个蛋白-性状关联，183 种疾病判别 AUC>0.80，并通过 pQTL 确定 **474 个因果蛋白**和 37 个药物重定位机会 [20]。NMR 代谢组图谱则在 118,461 人中覆盖 249 个指标与 700 多种疾病的患病、发病和死亡关联，并在 THL Biobank 3 万余人重复验证 [53]。代谢组评分研究在三国生物库 700,217 人中训练 12 种疾病的 Cox 模型，多数纳入超过半数 36 个代谢标志物，并实现跨库重复 [21]。这些图谱多基于欧洲裔、以横断面或有限随访为主，外部验证程度不一 [20] [53]。

多基因评分与组学整合的接口是本节争议最集中的地方。T2D 全基因组 PGS 在 UKB-PPP 中关联 **648 个蛋白、617 个复制**，分区 PGS 则指向不同生物过程的蛋白 [54]。35 项血尿标志物的遗传分析识别 5,794 个独立位点和 51 个因果关系，多 PRS 模型在 FinnGen 中改善慢性肾病、2 型糖尿病、痛风和酒精性肝硬化的风险分层 [55]。但 PRS 的个体层面可靠性存疑：在 AOU、PMBB、UCLA 三个生物库的 171,095 人中比较 48 个冠心病 PRS，群体水平表现相似者在个体层面一致性差（ICC 与 Light κ 低）[7]。跨祖源构建方法上，GBMI 的 9 个生物库 14 个终点显示 PRS-CS 总体优于 P+T，且欧洲 LD 面板预测精度相当或更高 [56]；All of Us 的 245,388 全基因组序列与 UKB 联合开发的 32 个性状多血统 PRS 显示，增加多样性提升部分性状精度，但最大化样本量并非普遍最优，PRS 精度随血统分歧线性下降、多血统训练可减缓 [30]。汉族人群的 TPMI 463,447 人研究则证明人群特异 PRS 优于欧洲为主模型 [57]。这些结果并不一致：方法学比较支持贝叶斯收缩与多祖源训练，而个体一致性研究提示群体指标不能替代个体评估。

为提升 PRS 与遗传发现，若干工作转向表示学习与集成。仅用 GWAS 汇总统计的正则化集成 PRS 框架在人群内及跨人群均持续优于现有最先进方法，且无需个体基因型 [58]；AB-PRS 以 PRS-CS、LDpred、MegaPRS 等为基线做自适应提升，模拟中各场景 R² 普遍优于基线，噪声选择比例 <28% [59]。SNPBERT 在 485,923 人基因型上用掩码 rsID 自监督预训练，掩码 token 准确率 78.5%，嵌入聚类在 UKB 子集 ARI 0.93（PCA 0.92）、1KGP 0.99，微调后风险评分与 PRS 互补 [60]。基因组基础模型的增益则受到质疑：在 27 个 UKB 性状上，AlphaGenome 与 Borzoi 衍生注释的位点发现中位增益为 1.8%、3.8%，低于 baselineLD 的 5.1%，GPN-Star 甚至减少发现 [8]。这一负面结果与上述正向报告形成对照，提示表示学习的价值高度依赖任务与评估框架。

表型定义与统计建模本身也被证明能改变遗传发现。ATM 对 UKB 282,957 人和 All of Us 211,908 人的纵向 EHR 做低秩表示，识别 52 种共病异质性疾病，18 个亚型的 PRS 显著异于同病其他亚型 [25]。基于处方镇痛药定义的慢性疼痛 GWAS 在 UKB 与 FinnGen 各约 50 万人中识别 **140 个关联、78 个为新发现** [27]。表型尺度问题同样关键：在 32 个 UKB 表型中，幂变换可解释 **45%** 的多基因评分 G×E 信号，身高 G×性别效应随对数尺度消失 [28]；SIQReg 在 25 个性状中 24 个拒绝默认尺度，消除含 97% 方差数量性状位点的非加性信号 [29]。纵向性状的关联检验也有进展，SPA_GRM 在 UKB 79 个纵向性状中控制 I 型错误并识别 7,463 个位点 [61]；fastGxE 声称控制多基因效应与噪声异质性并实现 32.98 倍以上加速，但摘要未给出数据规模 [62] [63]。这些方法学证据共同指向一个结论：G×E 与非加性信号中有相当部分可能是尺度或建模假象。

组学整合在具体疾病机制上的应用已出现若干可比较的案例。脑龄差 GWAS 发现 2 个新位点和 7 个已知位点，整合 eQTL/pQTL 的 MR 与共定位优先 7 个可成药基因并重发现 13 种有临床试验证据的潜在药物 [64]。APOE4 致痴呆的中介分析整合神经影像 58,876 人、蛋白组 51,623 人和代谢组 267,627 人，用反事实中介区分全因痴呆、阿尔茨海默病与血管性痴呆的共享及特异通路 [65]；All of Us 的 APOE 全表型研究在 367,757 人、六个祖源群体中识别 27 个相关表型，5 个脂质性状女性效应更大、9 个关联具祖源特异性 [66]。癫痫的蛋白组 Cox 分析在 5.3 万人中识别 116 种相关蛋白，NEFL（HR=2.03）与 GDF15（HR=1.73）居首 [67]；谵妄研究整合 52,936 人蛋白组、MR 与跨物种验证，识别 1,470 个标志物 [68]。这些研究的共同点是蛋白组提供中介或预测层，但因果推断均依赖 MR 或中介假设。

预测建模方面，MILTON 用 UKB 484,230 基因组与 3,213 表型预测新发疾病，声称大幅优于现有 PRS，并通过识别对照中的隐性病例扩充 PheWAS 发现新基因-表型关联 [69]。PULSE 从稀疏常规血检生成代谢组与蛋白组，生成代谢组优于所有基准，生成蛋白组对 6 种常见病 AUC 达 **0.72–0.83**，接近真实蛋白组 [70]。心血管方向，MEGASCORE 在 UKB 50,673 人中基于 999 种蛋白构建评分并在 PURE 9,358 人验证，整合 2,279 个多基因评分和 479 个甲基化评分 [71]；中国 4,000 人联合 Olink 与 SomaScan 测逾 9,500 种蛋白，识别 23 个心梗标志物并在 37,187 名欧洲人中外部验证 [72]。这些模型的报告指标多为内部或有限外部验证，跨祖源判别能力仍待系统评估。

暴露组与遗传的相对贡献也被纳入整合框架。UKB 492,567 人的暴露组全关联结合 45,441 人蛋白组衰老时钟，识别 25 个独立暴露，并报告暴露组对死亡和 25 种年龄相关病的解释度常高于基因组 [73]。All of Us 10,043 人、5,416 种蛋白的暴露特征分析显示，蛋白暴露特征在不同人群和社会经济阶层间基本一致，仅 **<1% 蛋白**存在显著跨人群异质性，BMI 为例外、瘦素异质性最高 [74]。代谢组平台 MetabHub 整合 251 项 NMR 代谢物、129 项临床指标、54 项环境暴露、全基因组变异和 57 种新发疾病，支持性别合并与性别特异关联及中介分析 [75]。性别差异在蛋白组层面同样显著：Fenland 8,348 人与 UKB 48,017 人、5,823 个蛋白的分析中，**69.1% 蛋白**存在性别差异，男性偏高占 62.1%/63.8%，激素和 BMI 仅解释 15.3%/20.5% [76]。

药物靶点与临床转化的证据链仍以观察性关联为主。19 个 GWAS 支持的候选靶点在四个队列最多 697,815 人中做 PheWAS，并在 UKB 扩展队列 337,199 人验证，显示可识别多效性并提示疗效或安全性信号 [77]。162 个 PRS 与 551 个 UKB 表型的 89,262 次检验构建了 PRS 图谱，但作者明确指出 PRS 受水平多效性影响、关联不等于因果，需 MR 敏感性分析辅助判别 [78]。拷贝数变异层面，472,228 人的全表型分析发现 16p11.2、22q11.2、9p23 等位点关联 [79]；FinnGen 176,899 人的隐性关联扫描则显示芬兰瓶颈效应带来的纯合子富集可提升隐性致病变异检出，且同一变异在杂合与纯合状态可呈不同表型 [80]。这些结果提示，组学整合要转化为靶点或临床工具，仍需在因果推断与外部验证上补足证据。

评估基础设施本身也在成为独立问题。家族感知的 All of Us v9 基准将整个家族组分固定分配到发现、校准和测试集，保留一级亲属用于家族内评估，并区分仅用 AoU 发现数据与使用外部 GWAS 汇总统计的模型，以消除亲属数据泄漏 [9]。KASM 用 35 个蛋白结构与功能注释构建核函数，在 UKB 与 All of Us 共 786,871 人外显子组、26 个复杂性状上刻画基因内等位基因效应的协变结构 [81]。DeGAs 对 2,138 个 UKB 表型的汇总统计做截断 SVD，100 个成分在全变异、编码变异、PTV 三组中分别解释 41.9%、62.8%、75.5% 方差，PTV 富集肥胖性状并突出脂肪细胞生物学 [82]。这些工作共同表明，多组学与遗传整合的下一步瓶颈可能不在数据量，而在表型尺度、祖源代表性、个体层面一致性与评估泄漏等设计问题。

### 2.3 医学 / EHR 基础模型

早期工作把结构化 EHR 当作“医学概念序列”来做生成式建模：BEHRT 用 Transformer 建模诊断序列，纳入就诊位置、年龄与事件顺序，在多项未来诊断预测任务上优于 Deepr、RNN、LSTM、RETAIN 等基线 [22]；Med-BERT 进一步把 BERT 式自监督预训练搬到 ICD 诊断序列上，先在大规模数据预训练再针对糖尿病、心衰等任务微调，与 BEHRT、G-BERT 及任务内训练模型比较，显示预训练在标注样本有限时带来提升 [23]。两者的共同局限也相近：均主要依赖诊断编码，跨机构泛化未充分验证 [22][23]。

近期工作转向两个方向。其一是跨系统迁移：GRASP 用大语言模型把医学编码映射到共享语义空间，再结合 transformer 预测 21 种疾病和全因死亡，在 UKB 391921、FinnGen 253991、Mount Sinai 386755 人的数据上，**平均 ΔC-index 较语言无关模型在芬兰高 88%、美国高 47%**，且 62% 疾病与多基因风险评分的相关性显著更高 [26]。其二是时间事件与交互式推理：SurvivEHR 基于英国初级保健 **2300 万患者、76 亿编码事件**，以竞争风险时间事件目标预训练生成式 Transformer，面向多长期病症，风险分层超越基准生存模型并支持低资源微调，但外部多国泛化未验证 [83]；EHRAgent 则让 LLM 智能体自主生成并执行代码，把多表 EHR 推理形式化为工具使用规划，在三个真实 EHR 数据集上**成功率最高超最强基线 29.6%**，少样本即可处理复杂临床任务 [84]。这些路线在目标上并不冲突，但证据各自局限于特定数据与任务，跨机构、跨编码系统的稳健性仍是共同待解问题 [26][83]。

### 2.4 组学衰老时钟与纵向多组学动态

纵向多组学证据首先揭示了一个方法学要点：群体水平的衰老趋势不能替代个体轨迹。对 **335 名女性、8 年随访**的全血基因表达与代谢组分析发现，**5,061 个基因和 181 个代谢物**随时间变化，而个体轨迹常偏离群体趋势，且纵向可变基因具有细胞类型特异性并富集于心血管代谢与神经退行性疾病通路 [85]。这一结果提示，仅用单时点横断面时钟会丢失动态信息；相应地，ARIC 研究用三次访视的 4,684 个血浆蛋白构建纵向蛋白衰老指数 **LPAI**，在 MESA 中验证，主张其同时捕捉衰老累积负担与变化速度，较单时点蛋白时钟提供额外预测信息 [86]。两条工作路径的差异在于：前者刻画分子轨迹本身及其偏离，后者把纵向成分压缩为预测死亡、多病共存和衰弱的指数。

在时钟构建的组学层次上，证据覆盖代谢组、蛋白组与临床指标，且各自强调不同的验证维度。UK Biobank **274,247 人、107 个血浆非衍生代谢物**被用于构建 5 个器官特异性代谢组生物年龄 **MetBAG**，独立测试 Pearson r 为 **0.25–0.42**，关联 525 个疾病终点并预测 14 类疾病与死亡风险 [87]。蛋白组方面，UK Biobank **45,438 人**中较高的 **ProtAgeGap** 与较低体力活动及 2 型糖尿病风险相关（T2D HR=**1.06**，高活动交互 HR=**1.05**），12 周监督运动研究（MyoGlu，26 名男性）中 ProtAgeGap 下降相当于 **10 个月** [88]；但该证据以观察性关联为主、干预样本量小，不能据此推断运动普遍逆转蛋白组衰老。临床指标路线则用 DFTJ 中国老年人 36 项常规指标构建生理衰老指数 **PAI/ΔPAI**，并在 UK Biobank 中验证其与死亡、心血管病及 9 种慢性病风险的关联，强调捕捉 U 型关系 [89]。这些数字来自不同队列与不同组学平台，不宜直接比较高低，只能在同一研究内部对照其基准模型。

更进一步的争议在于“年龄加速”是否等同于“死亡风险”。UK Biobank **409,206 名参与者、14 个器官**的多组学器官特异性时钟（整合 NMR 代谢组、Olink 蛋白组与临床表型）显示，年龄加速与死亡风险是器官生物学的不同维度，具有可分离的表型、分子和遗传结构 [90]。这与把时钟差值直接视为健康风险的简化做法形成张力。时间维度上，血液分子本身受昼夜节律影响：UK Biobank **420,746 人、312 种血液学、生化与代谢分子**的分析推导出相位偏移与节律紊乱两个正交指标，其中节律紊乱基本独立于睡眠，可独立预测 **98 种**未来发病风险并映射到肝脏代谢通路 [91]；该证据为观察性关联，未明确因果机制。此外，基于纵向电子健康记录的 **ClinicalAge** 在 UK Biobank 建模、CPRD Aurum 外部验证，从诊断与用药轨迹估计衰老程度并评估其与发病和死亡风险的关联 [92]，代表不依赖分子组学的补充路线。总体而言，纵向动态的价值已被多类数据支持，但“动态指标是否比单时点指标多提供独立预测信息”“年龄加速与死亡风险是否应合并为一个终点”仍是需要跨队列验证的核心分歧。

### 2.5 隐私保护合成基因组与生物样本库规模生成

HELICS 是面向生物样本库规模基因型数据的**无定相潜空间流匹配**框架，用于在数十万至数千万相关 SNP 的超高维离散分布上做条件合成基因组生成，目标场景包括隐私保护基准测试、模拟与数据增强，尤其针对代表性不足人群、罕见或失衡疾病队列及受限生物样本库等数据有限情形 [10]。方法上通过染色体特异编码与多染色体潜空间流实现全基因组 SNP 级生成，并支持性状条件合成；数据上使用 UKB 无定相基因型，覆盖 chr15 的 **18,784 SNP** 及全基因组 **600,336 SNP** [10]。

在与 HAPNEST、Sim1000G、HAPGEN2、GAN、RBM、HCLT 等基线的对比中，HELICS 在 chr15 及全 22 条常染色体基准上于 MAF、LD 和隐私代理指标上优于 HAPNEST 等基线，并能对多基因性状的遗传易感性进行条件控制 [10]。其局限在于低 MAF 变异 **R²** 偏低，且生成样本的 NN IBS 相似度较高，提示多样性有限 [10]。

## 3 数据与资源

大型前瞻性队列是人群健康多组学研究的底座。UK Biobank 在 2006–2010 年招募 **50 万** 40–69 岁参与者，收集基线问卷、体格测量、生物样本、影像、加速度计与健康记录链接数据，并预计 20 年随访可累积糖尿病约 68,000 例、心梗与冠心病死亡 47,000 例、卒中 20,000 例、阿尔茨海默病 30,000 例，以支撑中老年复杂疾病遗传与非遗传决定因素的研究 [11]。其局限在于 40–69 岁的年龄范围为折中设计，可能影响暴露与结局的时序判断 [11]；参与者相对健康且以欧洲 ancestry 为主 [15]。All of Us 则走多样化路线，计划在美国招募 **至少 100 万人**，截至 2019 年 7 月已有 >175,000 人贡献生物样本、其中 >80% 来自历史上研究不足群体，34 个站点收集 >112,000 人 EHR 数据 [12]；但当时仍处招募早期，长期随访与数据完整性有待建立 [12]。

基因组资源经历了从芯片到全基因组测序的扩展。UK Biobank 在约 50 万人上完成基因型质控、单倍型估计与 **约 9600 万变异插补**，并通过身高 GWAS 和 HLA-疾病关联复制验证数据质量 [15]。随后对 **490,640 人** 进行全基因组测序，平均覆盖 32.5×，识别约 15 亿变异，较插补芯片增 18.8 倍、较全外显子测序增 >40 倍，其中 93.5% 为非芬兰欧洲 ancestry [16]。测序虽改善非编码与罕见变异检测，但非欧洲样本仍有限 [16]。FinnGen 代表另一种路径：整合 9 个芬兰生物库与全国健康登记，基于 **224,737 人** 插补基因型和 1,932 个终点做 GWAS 与精细定位，发现隔离人群富集低频有害等位，可在既往研究充分的疾病中识别新的低频变异关联和可能因果编码变异 [13]；其遗传结构特殊，结果外推受限 [13]。国家生物样本库综述比较 UK Biobank、All of Us、PRECISE、Biobank Japan、NPBBD-Korea 等，指出 WGS 可发现罕见变异、结构变异和调控元件，但计算基础设施、隐私伦理、临床整合与祖先多样性不足仍是共同挑战 [93]。

表型与数据复用工具决定了这些资源能否被系统利用。GWAS Catalog 截至 2024 年 7 月收录 **625,113 条关联**、>15.5K 性状和 >85K 全基因组汇总统计数据集，通过 EFO 性状映射、祖源框架和与 PGS Catalog 互链提升可复用性 [94]；其不足是汇总统计标准化不足、非欧祖源偏少、依赖作者提交 [94]。EHR 侧，Phecodes 基于 ICD 编码快速定义数千种临床有意义疾病的病例/对照状态，支撑 PheWAS 与表型风险评分，但依赖 ICD 编码、存在编码误差和表型异质性 [33]。跨版本编码统一方面，有工作构建 ICD-8 到 ICD-10 的单向映射，覆盖完整 ICD 及丹麦本地扩展，可连接 1965 年以来超半世纪医疗数据，但未提供反向映射 [32]。工具层面，PHESANT 用规则算法为 UK Biobank 各类变量自动选择统计检验以执行全表型扫描 [95]，PheWeb 则以 Manhattan、LocusZoom 和 PheWAS 视图可视化与共享大规模关联结果，本身不含统计建模 [96]。

多组学与风险评分的发布使同一批个体可被多维度刻画。UK Biobank 发布覆盖 **28 种疾病和 25 种数量性状** 的 PRS Release 及基准测试软件，广泛基准测试显示其优于 81 个已发表 PRS，并在其他队列验证 [97]；其主要基于 UK Biobank 人群，跨种族适用性有限 [97]。代谢组方面，针对约 **121,657 人** 的 NMR 数据（168 个标志物加 81 个比值、3,169 个盲重复）建立额外质控流程，识别样本制备时间、运输板孔位、光谱仪批次与漂移等变异来源，多数标志物技术因素中位解释 1.5%，盲重复中位 CV 4.55%、R² 0.928，并发布 ukbnmr R 包 [98]；该流程仅覆盖约三分之一 UKB 参与者，且基于已校准浓度而非原始谱 [98]。

EHR 数据来源的差异本身构成一个方法学问题。在 All of Us 中，对 **393,590 名** 参与者（患者介导 EHR 19,703 人、提供者来源 EHR 373,887 人）比较疾病患病率、10 个表型 PheWAS 及 5,000 多个已知基因型-表型关联复制率，发现患者介导来源人群更白、更女性、更多保险、随访更长，WGS 覆盖更少（35.2% vs 83.2%），两种来源在关联复制上存在差异 [31]；但患者介导样本量小且人群构成差异大，可能影响泛化与比较 [31]。这说明同一队列内不同数据通路不可简单互换，需按来源分别评估。

真实世界诊疗数据的规模化摘要也在推进。基于爱沙尼亚 **30% 随机人群样本** EST-Health-30，有研究将异质临床事件压缩为以诊断为中心的标准化摘要，构建覆盖 **1000 多个 ICD-10 三位字符诊断类别** 的全国尺度诊疗模式数字图谱 [99]；该工作为回顾性观察研究且仅基于单一国家样本 [99]。与之呼应，队列综述指出组学技术、EHR 普及与 AI 正推动大型队列从描述性关联转向机制发现、精细风险分层与遗传导向治疗开发，并日益全球化与多样化 [14]；UK Biobank 神经疾病综述则称其已被 **超 8000 机构** 使用、产出 8000 余篇论文，并强调人类遗传证据可提高药物研发成功率 [100]，同时提示健康志愿者偏倚与部分神经疾病病例仍有限 [100]。

## 4 应用与结果

在跨祖源遗传关联发现方面，对 UK Biobank 多遗传祖源人群的混合模型关联与跨祖源荟萃分析覆盖了比以往更大比例的样本，产出 **7,266 个性状**的公开汇总统计，并报告了 **14,676 个**仅欧洲祖源分析未发现的显著位点，如 CAMK2D 与甘油三酯、G6PD 多效错义变异；但多数关联仍主要见于欧洲祖源，解释需注意人群结构等 caveats [101]。多基因评分方面，基于 GIANT 与 23andMe 最多 **510 万人**数据构建的祖源特异与多祖源 BMI 评分，在欧洲裔 UK Biobank 参与者中解释 **17.6%** 的 BMI 变异，其他人群从东亚裔美国人 16% 到农村乌干达 2.2% 不等，显示非欧洲裔预测效能显著较低；儿童期加入评分使 8 岁时解释方差从 11% 升至 21%，5 岁时预测 18 岁 BMI 从 22% 升至 35% [102]。

在冠心病风险预测上，不同工作从时间维度切入并得出互补但需区分的结论。MSGene 以年龄为时间尺度的多状态模型整合遗传风险与 EHR，跨 10 个心脏代谢状态动态估计终身风险，并用于指导他汀治疗启动，其对照为 Framingham 30 年风险与 PCE 10 年风险 [103]。另一项纵向分析在 FOS 3,588 人与 UKB 327,837 人中显示 PRS 风险比随年龄下降（**19 岁 3.58 降至 70 岁 1.51**），在 40–45 岁组 PRS 显著优于 PCE、多 3.2 倍适宜，提示遗传风险的重要性具有年龄依赖性，而该研究也指出两队列年龄范围有限、未涵盖全生命周期 [104]。蛋白组学路线则在 UKB 中整合传统风险因素、PRS 与 202 蛋白风险评分，内部验证 AUC 从 **0.750 升至 0.789**、外部验证从 0.717 升至 0.762，且 9 蛋白面板即可捕获大部分预测信息 [105]。

多组学与多模态框架被用于共病与多疾病风险。UKB-MDRMF 整合基本、生活方式、测量、环境、遗传和影像六类数据联合建模 **1,560 种疾病**，报告联合预测优于单类别评估，并揭示风险因素-疾病及共病关联，但依赖 UKB 人群、存在缺失值插补与遗传/影像覆盖不全 [106]。在心肾代谢共病方向，基于 330,177 名 UKB 参与者与 **2,911 个血浆蛋白**的多状态模型结合蛋白组中介分析，发现生物衰老可预测 CRM 共病进展并识别关键中介血浆蛋白，作者注明观察性设计下残余混杂与中介因果推断有限 [107]；另一项 UKB 代谢组研究在 269,530 人横断面与 240,576 人随访中报告 MVX 每 1-SD **HR=1.213**、MetaboHealth **HR=1.503**，随访 8,876 人发病，同样受限于观察性设计与单时点测量 [108]。更早的 EPIC-Norfolk 研究以 >11,000 人、>1,000 代谢物和 219,415 人年刻画 27 种新发 NCD，发现 640 个显著代谢物-疾病关联中 **420 个（65.5%）跨≥2 种 NCD 共享**，涉及肝肾功能、脂糖代谢、低度炎症和肠道微生物等通路 [109]。

在特定疾病与特殊人群的分子分层上，证据显示增益具有异质性。HFpEF 研究用 UKB 多组学（蛋白/代谢/影像/EHR，33,480 例）训练监督分类器并在独立多中心 80/20 验证，结合无监督聚类、可解释 AI 与通路分析揭示分子异质性，其局限包括 HFpEF 定义依赖多阶段规则、影像/NT-proBNP 缺失者用替代标准、以欧洲人群为主 [110]。高血压人群心衰预测中，16,128 名参与者检测 2,911 种 Olink 蛋白，随访 **15.1 年**有 1,074 人（6.66%）发生心衰，NT-proBNP 关联最强（HR=1.68），蛋白组学提升风险预测，但仅限高血压人群且需外部验证 [111]。骨质疏松方面，基于 UKB 血浆蛋白组学的 XGBoost+SHAP 框架报告少数 SHAP 筛选标志物（FSHB、ADIPOQ、SOST、COL9A1、CHAD）模型优于全蛋白组，但全文未获取、外部验证与样本规模细节不明 [112]。痴呆预测按性别与 APOE ε4 分层分析 43,759 名 UKB 参与者，发现 APOE ε4 与痴呆关联存在性别差异（交互 **p=0.027**），携带者模型 **AUC 0.85–0.90**、女性携带者最佳，关键预测因子呈亚组特异（女性 C7、CDON、EDIL3；男性 KLK4、MMP12、TGFBI）[113]。

蛋白组与代谢组风险预测的跨队列表现与增益幅度是另一组可比信息。UKB 53,026 人 Olink 蛋白组训练的 15 种疾病模型平均 **AUC 0.74**（范围 0.56–0.89），较仅用临床因素平均提升 **ΔAUC=0.03**，且不依赖模型架构、简单模型如 L2 表现相当，作者强调跨队列泛化性受表型定义影响 [114]。美国整合医疗系统 54,933 人、250 个 NMR 代谢标志物的研究中，将 NMR 加入标准诊疗预测因子后几乎所有 9 个心血管-肾脏-代谢终点判别能力提升，2 型糖尿病、慢性肾病和代谢功能障碍相关脂肪性肝病增益最大 [115]。药效遗传学则把 EHR 纵向用药与生物标志物用于 UKB 与 All of Us 的 10 个药物-表型对 GWAS 与罕见变异负荷检验，证明疾病 PRS 可预测药效，但作者指出用药与检测时点不齐、依从性/适应证混杂及纵向表型分析陷阱 [116]。

工具与知识库层面，PheMIME 整合 VUMC、Mass General Brigham、UK Biobank 三大 EHR 系统的表型组多病共病汇总统计，结合增强版 associationSubgraphs 实现跨系统多病共病网络交互可视化与疾病聚类动态推断，并以精神分裂症为例展示，其局限是依赖已有汇总统计、未提样本量与统计效能细节 [117]。基于疾病轨迹的深度学习在丹麦 DNPR 与美国 VA EHR 上预测胰腺癌风险，可输出不同时间间隔的增量风险并识别中等数量高风险患者，但属回顾性登记数据、外推有限，筛查成本与假阳性需权衡 [118]。

## 5 评测、可复现性与争议

在评测层面，**EHRMENEIA** 基准为纵向电子健康记录基础模型提供了多维评估框架，涵盖**下一事件预测、多时间跨度事件发生、轨迹保真度和少样本表征迁移**四项任务；其方法保留各模型原生词表与时间表示，同时将临床输出映射到共享评估对象，从而在统一口径下比较异构模型 [119]。该基准应用于两个已发布临床检查点和两个合成演示后发现，模型不仅在性能上差异显著，在可评估的临床问题上也存在实质差异 [119]。这一结果提示，仅凭单一性能指标难以刻画模型能力边界，评测维度的选择本身会改变对模型的判断。

在可复现性与方法可靠性方面，大规模生存分析的方法工作面临计算与近似的双重约束：贝叶斯Cox回归结合随机变分推断与似然重加权，使后验分布可因子化到子样本，可处理**百万级数据点**并给出可行不确定性估计，并应用于 UK Biobank 心肌梗死数据 [120]。但其局限性在于依赖变分近似，精度受子采样影响 [120]，这与评测基准所强调的多维、可比的评估取向形成对照——前者关注推断在规模压力下的可行性，后者关注模型间比较的口径统一。至于电子健康记录共病研究中的 AI 方法，现有证据仅为综述性梳理，缺乏具体方法与结果细节，尚不足以支撑关于评测或可复现性的实质结论 [121]。

## 6 空白与趋势

**趋势一：生成式 EHR 模型正从“单库预测”走向“跨系统、跨国家可迁移”，但可迁移性的证据仍集中在少数编码体系。** Delphi-2M 在 UK Biobank 训练、丹麦登记验证 [1]，GRASP 在 UKB、FinnGen、Mount Sinai 三套系统上报告平均 ΔC-index 较语言无关模型在芬兰高 88%、美国高 47% [26]，SurvivEHR 基于英国初级保健 2300 万患者、76 亿编码事件预训练 [83]。**但没有任何一项工作报告了跨编码体系（ICD-10 与 SNOMED、初级保健与住院）的系统性外部验证**；Foresight-England 因数据访问暂停连定量结果都无法导出 [24]，说明国家级部署的可复现性本身受治理约束。这是明确的空白：**缺少一个把“跨队列可复现”当作一等评估目标、而非事后补充的 EHR 生成模型基准**。

**趋势二：共病结构与疾病亚型的建模正在从“先聚类再分层”转向“生成式联合建模”，但亚型的外部可复制性验证仍薄弱。** ALADYNOULLI 以贝叶斯生成框架联合建模纵向诊断、年龄与多基因风险，在三个生物库 n>683,000 上识别 21 个可复制特征、跨队列组成保留中位 80% [3]；ATM 在 UKB 282,957 与 All of Us 211,908 中识别 52 种共病异质性疾病、18 个亚型 PRS 显著异于同病其他亚型 [25]。**但亚型定义对聚类数、随访长度与编码版本的敏感性几乎没有被系统报告**，且现有验证多在同一批生物库内部完成。**没人做的是：把亚型发现流程放到 ICD-8→ICD-10 这类跨版本映射之上做前瞻性复现**——丹麦自 1965 年数据的映射已可用 [32]，却尚未被用于检验生成式亚型模型的跨代稳定性。

**趋势三：多组学与遗传的整合已从“关联图谱”推进到“预测与机制”，但组学层面的增量价值缺乏统一评测。** 血浆蛋白组图谱在 53,026 人中报告 183 种疾病判别 AUC>0.80、474 个因果蛋白 [20]；代谢组评分在三国生物库 700,217 人中实现跨库重复 [21]；PULSE 从稀疏血检生成蛋白组，对 6 种常见病 AUC 达 0.72–0.83 [70]。**这些数字来自不同队列、不同平台、不同终点，无法横向比较**，而目前**没有一个公开基准能在同一批个体上同时评测蛋白组、代谢组、甲基化与 PRS 的相对贡献**。这是本方向最值得投入的空白之一：现有资源（UKB-PPP 的 54,219 人 [6]、NMR 代谢组的 121,657 人质控流程 [98]）已足以支撑这样的对照，但尚无人系统搭建。

**趋势四：PRS 的“群体表现”与“个体一致性”之间的张力正在成为独立问题，并倒逼评估框架改革。** 48 个冠心病 PRS 在三个生物库 171,095 人中群体表现相似、个体层面一致性差 [7]；All of Us 的 245,388 全基因组序列研究显示 PRS 精度随血统分歧线性下降、多血统训练可减缓 [30]；家族感知的 All of Us v9 基准则把整个家族组分固定分配到发现/校准/测试集以消除亲属泄漏 [9]。**趋势是评估从“单一 AUC”转向“校准、个体一致性、泄漏控制、祖源分层”的多维框架**。**空白在于：这套新评估框架尚未被移植到生成式轨迹模型上**——Delphi-2M、ALADYNOULLI 等报告的仍是群体级判别指标，没有个体层面的预测一致性或家族泄漏检验。

**趋势五：组学衰老时钟正从“单时点差值”转向“纵向动态”，但“动态是否提供独立信息”仍无定论。** 335 名女性 8 年随访显示个体轨迹常偏离群体趋势 [85]；ARIC 的纵向蛋白衰老指数 LPAI 主张同时捕捉累积负担与变化速度 [86]；而 UKB 409,206 人、14 个器官的多组学时钟显示年龄加速与死亡风险是可分离的维度 [90]。**核心分歧未被解决：纵向指标相对单时点指标的增量预测信息有多大、在什么终点上成立**。**没人做的是：在同一队列内，把纵向时钟、单时点时钟与临床指标时钟（如 ClinicalAge [92]）放进同一个生存模型做头对头比较**，并报告跨队列（UKB→CPRD、AoU）的校准漂移。

**趋势六：数据资源与表型工具已足够丰富，但“同一队列内不同数据通路不可互换”这一发现尚未被转化为建模规范。** All of Us 中患者介导与提供者来源 EHR 在 WGS 覆盖（35.2% vs 83.2%）与关联复制率上存在差异 [31]；UKB 全基因组测序 490,640 人中 93.5% 为非芬兰欧洲 ancestry [16]；FinnGen 的隔离人群富集低频有害等位使其结果外推受限 [13]。**趋势是把数据来源、祖源构成与测序平台作为模型协变量而非背景描述**。**空白在于：生成式多组学模型几乎都没有显式建模“数据通路”这一层**——即没有模型在训练时区分患者介导与提供者来源、芯片与 WGS、不同蛋白平台的批次，导致跨库迁移时的性能下降无法归因。这是方法学上可直接着手、且与现有资源匹配的方向。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 生成式疾病轨迹模型 | **朝阳** | Foresight 用 GPT 式生成模型建模患者时间线，[2] 已被引 135 次，证明范式可行；[1] 把生成式 transformer 用于疾病自然史，登上 Nature 且被引 78 次，说明近两年 CNS 开始接收此类工作；但 [35] 仍在探索纵向生存数据的深度表征聚类、[3] 才刚提出纵向 EHR+遗传的贝叶斯框架（被引 4），方法明显未收敛，属近两年爆发、CNS 频出但路线未定的朝阳期。 |
| 2.2 多组学与遗传整合 | **成熟** | [6] 的 UKB 血浆蛋白组遗传关联（被引 1547）与 [17] 的 biobank 尺度混合模型关联（被引 761）已把 pQTL/GWAS 整合做成标准管线；[42]（外显子测序 45 万人）与 [55]（35 项血液尿液生物标志物遗传学）进一步说明资源与关联图谱已高度铺满，新工作多为增量扩展而非方法突破。 |
| 2.3 医学 / EHR 基础模型 | **萌芽（偏早，方法未定）** | [23]（Med-BERT，被引 1085）与 [22]（BEHRT，被引 729）确立了 EHR 预训练范式，但雷达样本仅 5 篇、CNS 占比 0；[84]（EHRAgent，被引 15）与 [26]（LLM 提升 EHR 模型迁移性，被引 6）显示新方向刚起步、尚未形成大规模验证。 |
| 2.4 组学衰老时钟与纵向多组学动态 | **萌芽** | [87] 提出多器官代谢组生物学年龄并关联心血管代谢结局（被引 17），[89] 用常规临床标志物做前瞻性生理衰老估计（被引 11），均为近两年单点探索；[86] 的纵向蛋白组衰老指数（被引 3）与 [88] 的运动逆转蛋白组衰老（被引 3）说明纵向动态与干预验证刚开始，样本量小、引用低。 |
| 2.5 隐私保护合成基因组与生物样本库规模生成 | **证据不足** | 雷达样本仅 1 篇 [10]（HELICS，生物样本库尺度条件合成基因组），无第二篇独立证据可交叉验证，无法判断阶段。 |
| 3 数据与资源 | **成熟** | [11]（UKB 开放资源，被引 11473）与 [15]（UKB 深度表型与基因组数据，被引 8002）已是被反复引用的基础设施；[13]（FinnGen，被引 3781）与 [12]（All of Us，被引 1857）说明多队列资源格局稳定，新工作主要是使用而非新建。 |
| 4 应用与结果 | **朝阳** | [118] 用疾病轨迹深度学习预测胰腺癌风险（被引 311）与 [109] 用血浆代谢物刻画非传染性疾病共病通路（被引 200）显示应用层已出高影响力结果；[101]（Pan-UKB GWAS，被引 135）与 [102]（BMI 多基因预测贯穿生命历程，被引 44）说明 2025 年后应用仍在快速扩展、尚未饱和。 |
| 5 评测、可复现性与争议 | **萌芽** | [120] 处理大规模 EHR 的贝叶斯 Cox 推断（被引 5）与 [121] 综述共病 AI 方法（被引 0）显示评测/方法学讨论零散；[119] 的 EHRMENEIA 纵向 EHR 基础模型基准尚新、引用缺失，说明基准与可复现性建设刚起步。 |

**整体判断**：这个方向整体处于**朝阳期偏中段**——生成式疾病轨迹（2.1）与应用层（4）近两年 CNS 频出、方法未收敛，是最活跃的窗口；多组学遗传整合（2.2）与数据资源（3）已成熟，进入增量与基础设施阶段；EHR 基础模型（2.3）、衰老时钟（2.4）、评测（5）仍是萌芽，方法路线与基准都未定。窗口期估计**还有 2–3 年**：一旦纵向 EHR+遗传的贝叶斯/生成框架（如 [3]）与跨队列基准（[119]）收敛，2.1 会快速转向增量。最大不确定性是**跨队列可复现性与外部验证**——雷达样本中评测类仅 3 篇、CNS 占比 0，若 UKB 上训练的轨迹/基础模型在 All of Us、FinnGen 上无法复现，整个应用层的价值会被重估；其次是隐私合成数据（2.5）能否成为合规替代，目前仅 1 篇证据、无法判断。

**接下来怎么做**：
1. **把衰老时钟接到生成式轨迹上做纵向多组学动态**：用 UKB 血浆蛋白组/代谢组 + 重复测量，把 [87] 的多器官代谢组年龄与 [86] 的纵向蛋白组衰老指数扩展为「衰老轨迹生成模型」，预测多病共病发生顺序。现在做是因为 2.4 仅萌芽、2.1 方法未收敛，交叉点几乎空白；且能直接复用你衰老+单细胞的建模经验。
2. **以类器官多组学为外部验证锚点切入 2.2 的 pQTL/机制发现**：用 UKB pQTL 图谱 [6] 筛出候选蛋白，在类器官多组学中做功能验证，产出「人群遗传关联→类器官机制」的闭环。2.2 已成熟、单做关联是增量，但加类器官验证有方法学新意，且贴合你的合作项目。
3. **做跨队列可复现性基准，抢占 5 的空白**：以 [119] 的 EHRMENEIA 为起点，在 UKB/FinnGen/All of Us 上复现 [1] 与 [2] 的轨迹模型，产出公开基准与失败模式分析。现在做是因为评测仅 3 篇、CNS 占比 0，先发者定义标准；公共数据 demo 即可起步。
4. **用公共数据做 EHR 基础模型的轻量迁移实验**：基于 [23] 与 [22] 的开源范式，结合 [26] 的 LLM 迁移思路，在 UKB 纵向 EHR 上做小规模可复现 demo，验证跨队列迁移。2.3 仅 5 篇、方法未定，低成本试错性价比高。
5. **谨慎观望 2.5 合成基因组，不作为主攻**：仅 [10] 一篇证据，方向未验证；可作为副线，用其条件合成能力为类器官/小样本场景做数据增广，但不投入主要精力。

## 参考文献

1. Learning the natural history of human disease with generative transformers.. Nature 2025. https://doi.org/10.1038/s41586-025-09529-3
2. Foresight—a generative pretrained transformer for modelling of patient timelines using electronic health records: a retrospective modelling study. The Lancet Digital Health 2024. https://doi.org/10.1016/s2589-7500(24)00025-6
3. A Bayesian framework for longitudinal EHR and genetic discovery. Nature 2026. https://doi.org/10.1038/s41586-026-10780-5
4. EHR-MPC: Inference-Time Control for Sepsis Treatment with Generative Patient Digital Twins. arXiv.org 2026. https://doi.org/10.48550/arXiv.2607.08793
5. Identifying cohorts at elevated risk of cancers using generative modeling of patient health states.  . https://doi.org/10.21203/rs.3.rs-11733688/v1
6. Plasma proteomic associations with genetics and health in the UK Biobank. Nature 2023. https://doi.org/10.1038/s41586-023-06592-6
7. Evaluating Performance and Agreement of Coronary Heart Disease Polygenic Risk Scores.. JAMA 2025. https://doi.org/10.1001/jama.2024.23784
8. Genomic foundation models do not yet boost common variant discovery beyond standard functional annotations.  . https://doi.org/10.64898/2026.10.13.758880
9. A family-aware All of Us benchmark for polygenic prediction and genomic machine learning.  . https://doi.org/10.64898/2026.10.22.26366229
10. HELICS: Biobank-scale Conditional Synthetic Genome Generation via Latent Flow Matching.  . https://arxiv.org/abs/2610.36361
11. UK Biobank: An Open Access Resource for Identifying the Causes of a Wide Range of Complex Diseases of Middle and Old Age. PLoS Medicine 2015. https://doi.org/10.1371/journal.pmed.1001779
12. The “All of Us” Research Program. New England Journal of Medicine 2019. https://doi.org/10.1056/NEJMsr1809937
13. FinnGen provides genetic insights from a well-phenotyped isolated population. Nature 2023. https://doi.org/10.1038/s41586-022-05473-8
14. Trends in large-scale human population cohorts.. Trends in Genetics 2026. https://doi.org/10.1016/j.tig.2026.08.002
15. The UK Biobank resource with deep phenotyping and genomic data. Nature 2018. https://doi.org/10.1038/s41586-018-0579-z
16. Whole-genome sequencing of 490,640 UK Biobank participants.. Nature 2025. https://doi.org/10.1038/s41586-025-09272-9
17. Mixed model association for biobank-scale data sets. Nature Genetics 2018. https://doi.org/10.1038/s41588-018-0144-6
18. Pan-UK Biobank GWAS improves discovery, analysis of genetic architecture, and resolution into ancestry-enriched effects. medRxiv 2024. https://doi.org/10.1101/2024.03.13.24303864
19. Rare variant associations with plasma protein levels in the UK Biobank. Nature 2023. https://doi.org/10.1038/s41586-023-06547-x
20. Atlas of the plasma proteome in health and disease in 53,026 adults.. Cell 2024. https://doi.org/10.1016/j.cell.2024.10.045
21. Metabolomic and genomic prediction of common diseases in 700,217 participants in three national biobanks.. Nature communications 2024. https://doi.org/10.1038/s41467-024-54357-0
22. BEHRT: Transformer for Electronic Health Records. Scientific Reports 2019. https://doi.org/10.1038/s41598-020-62922-y
23. Med-BERT: pretrained contextualized embeddings on large-scale structured electronic health records for disease prediction. npj Digital Medicine 2020. https://doi.org/10.1038/s41746-021-00455-y
24. Foresight-England: Development of a National-Scale Generative AI Model of Electronic Health Records for Medical Event Prediction across the COVID-19 Pandemic.  2026. https://arxiv.org/abs/2608.16273
25. Age-dependent topic modelling of comorbidities in UK Biobank identifies disease subtypes with differential genetic risk. Nature Genetics 2023. https://doi.org/10.1038/s41588-023-01522-8
26. Large language models improve transferability of electronic health record-based predictions across countries and coding systems.. NPJ digital medicine 2026. https://doi.org/10.1038/s41746-026-02363-5
27. GWAS of extended prescription analgesic use identifies genetic loci in chronic pain.. Nature communications 2026. https://doi.org/10.1038/s41467-026-71434-8
28. Choice of phenotype scale is critical in biobank-based G × E tests.. Cell genomics . https://doi.org/10.1016/j.xgen.2026.101391
29. Optimizing phenotype scale improves genetic analyses in large-scale biobanks.. Nature genetics . https://doi.org/10.1038/s41588-026-02826-1
30. All of Us diversity and scale yield context-dependent improvements in polygenic prediction.. Nature Genetics 2026. https://doi.org/10.1038/s41588-026-02734-4
31. Robust replication of associations across patient-mediated and provider-sourced EHR data in the All of Us research program. npj Digital Public Health 2026. https://doi.org/10.1038/s44482-026-00032-8
32. A unidirectional mapping of ICD-8 to ICD-10 codes, for harmonized longitudinal analysis of diseases. European Journal of Epidemiology 2023. https://doi.org/10.1007/s10654-023-01027-y
33. Using Phecodes for Research with the Electronic Health Record: From PheWAS to PheRS. Annual Review of Biomedical Data Science 2021. https://doi.org/10.1146/annurev-biodatasci-122320-112352
34. Subtyping Alzheimer's disease and Parkinson's disease using longitudinal electronic health records.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01085-3
35. Deep representation learning for clustering longitudinal survival data from electronic health records.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56625-z
36. NOAH: Learning the Full Patient Journey. A Longitudinal Multimodal Time-Aware Model for Representation and Forecasting.  2026. https://arxiv.org/abs/2609.09140
37. LifeLong Digital Twin: A Unified Modeling Paradigm and Agent Harness for Event-Driven Lifelong Health State Trajectories.  . https://arxiv.org/abs/2610.05566
38. Predicting Early Functional Decline from Longitudinal Laboratory and Vital Sign Trajectories: A Large-Scale Study Using the All of Us Research Program.  2026. https://arxiv.org/abs/2608.21589
39. MiGHT-EHR: A Multi-task Graph Transformer for Heterogeneous Temporal Electronic Health Records.  2026. https://arxiv.org/abs/2608.06430
40. Rare variant contribution to human disease in 281,104 UK Biobank exomes. Nature 2021. https://doi.org/10.1038/s41586-021-03855-y
41. Systematic single-variant and gene-based association testing of thousands of phenotypes in 394,841 UK Biobank exomes. Cell Genomics 2022. https://doi.org/10.1016/j.xgen.2022.100168
42. Exome sequencing and analysis of 454,787 UK Biobank participants. Nature 2021. https://doi.org/10.1038/s41586-021-04103-z
43. An atlas of genetic associations in UK Biobank. Nature Genetics 2017. https://doi.org/10.1038/s41588-018-0248-z
44. A fast and scalable framework for large-scale and ultrahigh-dimensional sparse regression with application to the UK Biobank. bioRxiv 2019. https://doi.org/10.1371/journal.pgen.1009141
45. Global Biobank Meta-analysis Initiative: Powering genetic discovery across human disease. Cell Genomics 2022. https://doi.org/10.1016/j.xgen.2022.100192
46. Plasma proteome analyses in individuals of European and African ancestry identify cis-pQTLs and models for proteome-wide association studies. Nature Genetics 2022. https://doi.org/10.1038/s41588-022-01051-w
47. Multi-ancestry MHC-pQTL mapping reveals disease-linked HLA protein networks and shared genetic architecture.  . https://doi.org/10.21203/rs.3.rs-10956233/v1
48. Multi-omics in the All Of Us Research Program expands mapping genetic mechanisms in health and disease.  . https://doi.org/10.64898/2026.10.29.26366507
49. Genetic associations with ratios between protein levels detect new pQTLs and reveal protein-protein interactions. bioRxiv 2023. https://doi.org/10.1016/j.xgen.2024.100506
50. Robust cis-by-trans epistasis in the human plasma proteome highlights an ABO-centered interaction network.. American journal of human genetics . https://doi.org/10.1016/j.ajhg.2026.09.003
51. A proteome atlas of structural variation and VNTR effects on complex traits and diseases.  . https://doi.org/10.64898/2026.09.26.26364064
52. Deviations from genetic additivity driven by rare variants at biobank scale.. Nature communications . https://doi.org/10.1038/s41467-026-76151-w
53. Atlas of plasma NMR biomarkers for health and disease in 118,461 individuals from the UK Biobank. Nature Communications 2023. https://doi.org/10.1038/s41467-023-36231-7
54. Identification of plasma proteomic markers underlying polygenic risk of type 2 diabetes and related comorbidities.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56695-z
55. Genetics of 35 blood and urine biomarkers in the UK Biobank. Nature Genetics 2021. https://doi.org/10.1038/s41588-020-00757-z
56. Global biobank analyses provide lessons for computing polygenic risk scores across diverse cohorts. medRxiv 2021. https://doi.org/10.1101/2021.11.18.21266545
57. Population-specific polygenic risk scores for people of Han Chinese ancestry.. Nature 2025. https://doi.org/10.1038/s41586-025-09350-y
58. Regularized ensemble polygenic risk prediction with GWAS summary statistics.. Nature genetics . https://doi.org/10.1038/s41588-026-02844-z
59. A pre-train and fine-tune framework for adaptive boosting of pre-trained polygenic risk scores.. Nature communications . https://doi.org/10.1038/s41467-026-77128-5
60. Biobank-scale self-supervised genotype pretraining yields transferable representations for human genetics.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1059
61. SPA<sub>GRM</sub>: effectively controlling for sample relatedness in large-scale genome-wide association studies of longitudinal traits.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56669-1
62. Genome-wide detection of genotype-environment interactions at biobank scale with fastGxE.. Nature genetics . https://doi.org/10.1038/s41588-026-02809-2
63. fastGxE is a powerful method for uncovering genotype-environment interactions in biobanks.. Nature genetics . https://doi.org/10.1038/s41588-026-02806-5
64. Genetically supported targets and drug repurposing for brain aging: A systematic study in the UK Biobank.. Science advances 2025. https://doi.org/10.1126/sciadv.adr3757
65. Multimodal mediators connecting APOE4 to dementia.  . https://doi.org/10.21203/rs.3.rs-11445203/v1
66. Phenome-wide and proteomic analysis of APOE alleles across different ancestries in the All of Us Research Program.  . https://doi.org/10.64898/2026.09.26.26364080
67. Prospective multi-omic profiling identifies predictive and genetically supported molecular determinants of incident epilepsy.  . https://doi.org/10.64898/2026.11.18.26364966
68. Large-scale cross-species proteomics and machine learning identify biomarkers and peripheral therapeutic targets for delirium.  . https://doi.org/10.21203/rs.3.rs-10672346/v1
69. Disease prediction with multi-omics and biomarkers empowers case–control genetic discoveries in the UK Biobank. Nature Genetics 2024. https://doi.org/10.1038/s41588-024-01898-1
70. Longitudinal alignments and syntheses of multimodal clinical data for personalized medicine with the PULSE framework. Nature Computational Science 2026. https://doi.org/10.1038/s43588-026-01026-5
71. Integrated multiomic scores for cardiovascular disease prediction across multiancestral populations.  . https://doi.org/10.64898/2026.10.23.26366372
72. Machine learning-based proteomics analysis identified 23 protein biomarkers for enhanced risk prediction of myocardial infarction in Chinese and Europeans.. GigaScience . https://doi.org/10.1093/gigascience/giag102
73. Integrating the environmental and genetic architectures of aging and mortality.. Nature medicine 2025. https://doi.org/10.1038/s41591-024-03483-9
74. Proteomic Signatures Capture Environmental Exposures Across Diverse Populations.  . https://doi.org/10.64898/2026.10.06.26364311
75. MetabHub: an integrative platform for plasma nuclear magnetic resonance metabolomics using mediation analysis, disease prediction, and risk stratification.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1066
76. Sex differences in the genetic regulation of the human plasma proteome.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59034-4
77. Phenome-wide association studies across large population cohorts support drug target validation. Nature Communications 2018. https://doi.org/10.1038/s41467-018-06540-3
78. An atlas of polygenic risk score associations to highlight putative causal relationships across the human phenome. bioRxiv 2018. https://doi.org/10.7554/eLife.43657
79. Phenome-wide Burden of Copy Number Variation in the UK Biobank.. American Journal of Human Genetics 2019. https://doi.org/10.1016/j.ajhg.2019.07.001
80. Mono- and biallelic variant effects on disease at biobank scale. Nature 2023. https://doi.org/10.1038/s41586-022-05420-7
81. Functional architecture of rare protein coding variation across 786,871 exomes.  . https://doi.org/10.64898/2026.10.16.26365771
82. Components of genetic associations across 2,138 phenotypes in the UK Biobank highlight adipocyte biology. Nature Communications 2019. https://doi.org/10.1038/s41467-019-11953-9
83. SurvivEHR: a competing risks, time-to-event foundation model for multiple long-term conditions from primary care electronic health records.  2025. https://doi.org/10.1101/2025.08.04.25332916
84. EHRAgent: Code Empowers Large Language Models for Few-shot Complex Tabular Reasoning on Electronic Health Records.. Proceedings of the Conference on Empirical Methods in Natural Language Processing. Conference on Empirical Methods in Natural Language Processing 2024. https://doi.org/10.18653/v1/2024.emnlp-main.1245
85. Longitudinal dynamics of gene expression and metabolomics in an aging population cohort.. Science 2026. https://doi.org/10.1126/science.aed6452
86. A Novel Longitudinal Proteomic Aging Index Predicts Mortality, Multimorbidity, and Frailty in Older Adults.. Aging cell 2025. https://doi.org/10.1111/acel.70317
87. Multi-organ metabolome biological age implicates cardiometabolic conditions and mortality risk.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59964-z
88. Reversal of proteomic aging with exercise-results from the UK biobank and a 12-week intervention study.. npj aging 2025. https://doi.org/10.1038/s41514-025-00318-w
89. Estimation of physiological aging based on routine clinical biomarkers: a prospective cohort study in elderly Chinese and the UK Biobank.. BMC medicine 2024. https://doi.org/10.1186/s12916-024-03769-2
90. Age Acceleration and Mortality Risk Constitute Distinct Dimensions of Organ Aging.  . https://doi.org/10.21203/rs.3.rs-10881849/v1
91. Molecular Circadian Disturbance in Human Blood Independently Predicts Multi-Disease Risk and Maps to Hepatic metabolism Pathways.  . https://doi.org/10.21203/rs.3.rs-11120748/v1
92. ClinicalAge, a framework for modelling ageing trajectories from longitudinal electronic health records in the UK: a model development and validation study.. The Lancet. Digital health . https://doi.org/10.1016/j.landig.2026.101060
93. Lessons from national biobank projects utilizing whole-genome sequencing for population-scale genomics.. Genomics & informatics 2025. https://doi.org/10.1186/s44342-025-00040-9
94. The NHGRI-EBI GWAS Catalog: standards for reusability, sustainability and diversity.. Nucleic acids research 2025. https://doi.org/10.1093/nar/gkae1070
95. Software Application Profile: PHESANT: a tool for performing automated phenome scans in UK Biobank. International Journal of Epidemiology 2017. https://doi.org/10.1093/ije/dyx204
96. Exploring and visualizing large-scale genetic associations using PheWeb. Nature Genetics 2020. https://doi.org/10.1038/s41588-020-0622-5
97. UK Biobank release and systematic evaluation of optimised polygenic risk scores for 53 diseases and quantitative traits. medRxiv 2022. https://doi.org/10.1101/2022.06.16.22276246
98. Quality control and removal of technical variation of NMR metabolic biomarker data in ~120,000 UK Biobank participants. Scientific Data 2021. https://doi.org/10.1038/s41597-023-01949-y
99. A national-scale digital atlas of recorded care patterns across more than 1000 diagnostic categories using real-world health data: a retrospective observational study.  . https://doi.org/10.64898/2026.09.16.26363186
100. UK Biobank-A Unique Resource for Discovery and Translation Research on Genetics and Neurologic Disease.. Neurology. Genetics 2025. https://doi.org/10.1212/nxg.0000000000200226
101. Pan-UK Biobank genome-wide association analyses enhance discovery and resolution of ancestry-enriched effects.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02335-7
102. Polygenic prediction of body mass index and obesity through the life course and across ancestries.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03827-z
103. MSGene: a multistate model using genetic risk and the electronic health record applied to lifetime risk of coronary artery disease. Nature Communications 2024. https://doi.org/10.1038/s41467-024-49296-9
104. Dynamic Importance of Genomic and Clinical Risk for Coronary Artery Disease Over the Life Course. medRxiv 2023. https://doi.org/10.1101/2023.11.03.23298055
105. Machine Learning‐Driven Prediction of Coronary Artery Disease Risk Based on UK Biobank Plasma Proteomics. Journal of the American Heart Association : Cardiovascular and Cerebrovascular Disease 2026. https://doi.org/10.1161/JAHA.125.047248
106. UKB-MDRMF: a multi-disease risk and multimorbidity framework based on UK biobank data.. Nature communications 2025. https://doi.org/10.1038/s41467-025-58724-3
107. Proteomics mediates the effects of biological aging on the progression of cardio-renal-metabolic comorbidity: a UK biobank cohort study.. Cardiovascular diabetology 2025. https://doi.org/10.1186/s12933-025-03035-6
108. MetaboHealth and Metabolic Vulnerability Index as Risk Factors for Cardio-Renal-Metabolic Multimorbidity: A Large-Scale Prospective Cohort Study.. Diabetes, obesity and metabolism 2026. https://doi.org/10.1111/dom.71112
109. Plasma metabolites to profile pathways in noncommunicable disease multimorbidity. Nature Medicine 2021. https://doi.org/10.1038/s41591-021-01266-0
110. Deep phenotyping of heart failure with preserved ejection fraction through multi-omics integration.. European journal of heart failure 2025. https://doi.org/10.1002/ejhf.70041
111. Large-scale plasma proteomic profiling enhances prediction of heart failure among hypertensive individuals: prospective insights from the UK Biobank.. Journal of global health . https://doi.org/10.7189/jogh.16.04313
112. Explainable Plasma Proteomics–Based Machine Learning for Osteoporosis Diagnosis, Prognosis, and Protein Biomarker Discovery in the UK Biobank. The FASEB Journal 2026. https://doi.org/10.1096/fj.202600647R
113. Sex shapes plasma molecular signatures of dementia risk across APOE ε4 strata.  . https://doi.org/10.64898/2026.11.02.26366836
114. Generalizability of proteomic risk prediction across biobanks reveals dependence on phenotype definitions.  . https://doi.org/10.64898/2026.10.01.26364038
115. NMR metabolomics for cardiovascular-kidney-metabolic risk stratification in an integrated healthcare system.  . https://doi.org/10.64898/2026.10.01.26364322
116. Leveraging large-scale biobank EHRs to enhance pharmacogenetics of cardiometabolic disease medications.. Nature communications 2025. https://doi.org/10.1038/s41467-025-58152-3
117. PheMIME: an interactive web app and knowledge base for phenome-wide, multi-institutional multimorbidity analysis.. Journal of the American Medical Informatics Association : JAMIA 2024. https://doi.org/10.1093/jamia/ocae182
118. A deep learning algorithm to predict risk of pancreatic cancer from disease trajectories. Nature Medicine 2023. https://doi.org/10.1038/s41591-023-02332-5
119. EHRMENEIA: A Benchmark for Foundation Models on Longitudinal Electronic Health Records.  . https://doi.org/10.64898/2026.11.27.769542
120. Bayesian Cox regression for large-scale inference with applications to electronic health records. Annals of Applied Statistics 2021. https://doi.org/10.1214/22-aoas1658
121. From data to knowledge: artificial intelligence methods for studying comorbidity in electronic health records. The European Physical Journal Special Topics 2026. https://doi.org/10.1140/epjs/s11734-026-02571-w
122. Polygenic Prediction of Peripheral Artery Disease and Major Adverse Limb Events.. JAMA cardiology 2025. https://doi.org/10.1001/jamacardio.2025.1182
123. Exome sequencing and characterization of 49,960 individuals in the UK Biobank. Nature 2020. https://doi.org/10.1038/s41586-020-2853-0
124. Advancing human genetics research and drug discovery through exome sequencing of the UK Biobank. Nature Genetics 2021. https://doi.org/10.1038/s41588-021-00885-0
125. Comparative analysis of the Mexico City Prospective Study and the UK Biobank identifies ancestry-specific effects on clonal hematopoiesis.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02085-6
126. Imputation of fluid intelligence scores reduces ascertainment bias and increases power for analyses of common and rare variants.. Nature genetics . https://doi.org/10.1038/s41588-026-02787-5
127. Decomposing polygenic risk of coronary artery disease into distinct biological processes.  . https://doi.org/10.64898/2026.10.08.26365088
