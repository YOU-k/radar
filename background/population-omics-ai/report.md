# 人群健康与多组学 AI · 方向背景报告

证据 132 篇 · 覆盖度 0.85 · 第 19 轮 · 更新 2026-12-14 · 数字核验删句 2

## 本次变更

- 新增 [8] Mapping relationships in cardiometabolic disease progression through directed networks: Insights from nationwide longitudinal health records
- 新增 [132] Unsupervised ECG-derived electrical phenotypes reveal distinct physiological states, genetic profiles and cardiovascular risk trajectories
- 新增 [78] PM1: A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale

## 摘要（TL;DR）

- Delphi-2M 改造GPT架构，在UK Biobank 40万参与者上训练，可同时预测1000多种疾病的未来发生率并模拟个体终身轨迹[1]。
- Foresight强调把占约80%的自由文本与结构化数据一并纳入，覆盖18类SNOMED概念，但作者指出其当前形式不宜直接用于临床决策支持[2]。
- Foresight-England是243百万参数的Transformer解码器，在约6100万人的去标识化纵向EHR上从头训练，但因NHS England暂停数据访问，定量结果无法导出[3]。
- ALADYNOULLI在三个生物库n>683,000、随访52年、348种疾病上识别出21个可复制特征，基于特征的GWAS发现151个全基因组显著位点[4]。
- 一项神经退行性疾病工作用Transformer生成患者嵌入后K-means聚类，在CPRD Aurum的10万余名患者中为AD和PD各识别出5个可重复亚型[5]。
- LifeLong Digital Twin在25个疾病终点、3类任务上评估4个语言模型，报告16个模型-读出比较全部提升，疾病识别F1从0.422升至0.504（Context）、0.515（Harness），但作者自陈未确立统计显著性[6]。
- 一项基于All of Us 297,861人、12项生物标志物三年轨迹特征的LightGBM研究取得AUROC 0.797 vs 静态0.755（P<0.001），说明梯度提升加轨迹特征在特定终点上仍是强基线，且缺乏外部队列验证[7]。
- 丹麦503,392名40–80岁人群的连续时间多变量Hawkes过程建模在841对疾病中得到695条有向边（密度82.6%），作者强调这是Granger因果而非机制因果[8]。
- UKB Pharma Proteomics Project在54,219人中检测2,923种蛋白，发现14,287个主要遗传关联，81%为既往未报道[9]。
- 48个CHD PRS在171,095人中群体水平表现相似却在个体层面一致性差（ICC与Light κ低），提示“群体AUC相近”不能推出“个体风险评估一致”[10]。

## 1 背景与定义

人群健康与多组学 AI 的边界，首先由数据底座划定：它要求生物样本库级别的前瞻性队列，而非单中心样本。**UK Biobank** 在 2006–2010 年招募 **50 万** 40–69 岁参与者，基线采集问卷、体格测量与生物样本并链接健康记录，据其预计 20 年随访可累积糖尿病约 68,000 例、心梗与冠心病死亡 47,000 例、卒中 20,000 例、阿尔茨海默病 30,000 例 [11]；此后扩展为深度表型与遗传平台，插补约 **9600 万** 变异并估计 11 个 HLA 基因经典等位变异 [12]，2025 年又完成 **490,640** 人全基因组测序、平均覆盖 **32.5×** [13]。与之互补的是以多样性和登记链接为设计重心的国家项目：**All of Us** 计划招募至少 **100 万** 名多样化参与者，截至 2019 年 7 月 >175,000 人贡献生物样本、其中 >80% 来自历史上研究不足群体 [14]；FinnGen 基于 **224,737** 人插补基因型和 **1,932** 个终点，利用隔离人群富集低频有害等位 [15]。**这一方向的方法学前提因此不是某个模型架构，而是"人群尺度 + 纵向链接 + 多组学层"三者同时具备**；缺其一，研究便退化为关联扫描或单病种预测。

从演化脉络看，该方向经历了三次重心转移。第一次是从**静态关联到纵向轨迹**：早期 EHR 建模把患者历史视为医学概念序列，BEHRT 用 Transformer 纳入就诊位置、年龄与事件顺序 [16]，Med-BERT 以大规模 ICD 序列预训练再微调、在标注样本有限时增益更明显 [17]；但两者仅依赖诊断编码、跨机构泛化未充分验证。随后生成式路线把目标从"预测下一个诊断"推进到"模拟整条疾病史"，Delphi-2M 在 UK Biobank 训练、丹麦登记验证，可同时预测 **1000 多种疾病** [1]；Foresight 把占约 **80%** 的自由文本纳入，覆盖 **18 类 SNOMED 概念** [2]；Foresight-England 则在约 **6100 万人** 的去标识化纵向 EHR 上训练 **243 百万参数** 解码器，但因数据访问暂停仅留下方法学模板 [3]。**规模化的瓶颈已从模型容量转向数据治理与可复现性**。

第二次转移是从**单一序列到潜结构与多模态**。ALADYNOULLI 以贝叶斯生成框架联合建模纵向诊断、年龄与多基因风险，在三个生物库 **n>683,000**、**348 种疾病** 上识别 **21 个可复制特征**、跨队列组成保留中位 **80%**，基于特征的 GWAS 发现 **151 个全基因组显著位点** [4]；VaDeSC-EHR 把变分自编码器与 Weibull 混合生存分布整合，直接识别兼具诊断轨迹与时间-事件特征的患者亚群 [18]；年龄依赖主题模型 ATM 在 UK Biobank **282,957** 样本中识别 **52 种** 共病异质性疾病，并在 All of Us **211,908** 样本中验证 [19]。多模态侧，NOAH 基于 MIMIC 家族 **559M 临床事件、299,000 患者** 原生处理图像、时序、分类与文本 [20]，MiGHT-EHR 用异质时序图与图 Transformer 在 MIMIC-III/IV 四任务上平均超越 SOTA [21]，PULSE 则从稀疏常规血检生成代谢组与蛋白组、生成蛋白组对 **6 种** 常见病 AUC 达 **0.72–0.83** [22]。**共病结构与疾病亚型由此从"聚类后解释"变为"生成模型中显式建模的潜变量"**，但各研究终点、队列与验证方式不同，性能数值不可跨研究比较。

第三次转移是从**风险预测到可干预与跨队列复现**。EHR-MPC 把脓毒症治疗重构为推理时控制问题，先训练生成式患者数字孪生再用模型预测控制规划治疗，在 **Mass General Brigham 8 家医院** ICU 队列上离线策略性能与强化学习相当 [23]；MSGene 以年龄为时间尺度整合 CAD-PRS 与 EHR 估计冠心病终身风险，提供动态、年龄特异的终身风险而非固定 10 年窗口 [24]。跨队列复现则成为硬约束：ATM 在 All of Us 复现 [19]，ALADYNOULLI 在 UK Biobank、Mass General Brigham 与 All of Us 三库验证 [4]，代谢组风险评分在 UK Biobank、爱沙尼亚生物库与芬兰 THL 生物库共 **700,217** 人中跨三库重复 [25]。**"能否在独立队列复现"已取代"内部 AUC 多高"成为该方向的核心评价标准**。

多组学层的整合逻辑可归纳为三条并行路径，其边界需明确区分。其一是**图谱构建**：UKB Pharma Proteomics Project 在 **54,219** 人中检测 **2,923** 种蛋白、发现 **14,287** 个主要遗传关联、**81%** 为既往未报道 [9]；**53,026** 人、**2,920** 种蛋白的图谱报告 **168,100** 个蛋白-疾病关联，**183** 种疾病判别 AUC>**0.80**，经 pQTL 确定 **474** 个因果蛋白 [26]。其二是**风险评分与预测**：MILTON 在 UKB **484,230** 基因组与 **3,213** 表型上利用生物标志物预测招募时未诊断的发病病例，**大幅优于现有 PRS** [27]；三国生物库用 NMR 代谢组训练 **12** 种高 DALY 疾病的 Cox 模型并跨库重复 [25]。其三是**机制与因果解析**：T2D 全基因组 PGS 关联 **648** 个蛋白、其中 **617** 个复制 [28]；蛋白遗传校正后 **39,871** 人中 **88%** 的显著蛋白-疾病关联更强、所需样本量中位减少 **30%** [29]。**三条路径的证据强度不可互换：图谱的关联数量不等于预测增益，预测 AUC 不等于因果机制**，而当前文献常将三者混述。

该方向的核心问题可归结为四组张力。第一，**群体平均与个体一致性的张力**：**48** 个 CHD PRS 在 **171,095** 人中群体水平表现相似却在个体层面一致性差（ICC 与 Light κ 低）[10]，提示"群体 AUC 相近"不能推出"个体风险评估一致"。第二，**遗传与环境的相对贡献张力**：UKB 暴露组全关联在 **492,567** 人中识别 **25** 个与死亡和蛋白组衰老时钟相关的独立暴露，报告暴露组对死亡与 **25** 种年龄相关病的解释度**常高于基因组** [30]；而 All of Us **10,043** 人、**5,416** 种蛋白的分析显示蛋白暴露特征跨人群基本一致、仅 **<1%** 蛋白存在显著异质性 [31]。两项研究人群与暴露定义不同，**"环境 vs 遗传"的贡献估计高度依赖暴露测量与结局选择**。第三，**祖源多样性与模型可迁移性的张力**：AoU **245,388** 全基因组序列联合 UKB 开发 **32** 个性状多血统 PRS，发现 PRS 精度随血统分歧线性下降、多血统训练可减缓 [32]；TPMI **463,447** 汉族人显示汉族特异 PRS 优于欧洲为主模型 [33]；而 UKB WGS 中 **93.5%** 为芬兰以外欧洲 ancestry [13]。第四，**表型定义与统计尺度的张力**：Phecodes 依赖 ICD 编码、存在编码误差与表型异质性 [34]；ICD-8 到 ICD-10 的单向映射可连接丹麦自 1965 年以来数据但无回映射 [35]；G×E 研究指出许多 biobank 交互信号实为另一表型尺度上的加性效应，幂变换可解释 **45%** 的多基因评分 G×E 信号 [36]。**这意味着整合分析中的部分"新信号"可能来自尺度或模型设定，而非新生物学**。

据此，该方向的边界可作如下界定：纳入的是**万人以上队列上、以纵向健康记录或多组学为输入、以疾病风险/轨迹/亚型/共病结构为输出、并在独立队列或公开基准上验证**的工作；排除的是单中心小样本关联、无公开数据亦无代码的纯预测模型、无方法学新意的单病种评分改良，以及不与组学或 EHR 联合的纯影像 AI。基准与资源层同样属于该方向：GWAS Catalog 截至 2024 年 7 月收录 **625,113** 条关联、>15.5K 性状、>85K 汇总统计数据集 [37]，UK Biobank 发布覆盖 **28** 种疾病与 **25** 种数量性状的 PRS 基准及测试软件 [38]，Phecodes 提供高通量表型工具 [34]。**没有可复现的基准与公开汇总统计，生成式轨迹模型的"跨队列可复现"主张便无法被独立检验**，这也是 Foresight-England 因数据访问暂停而只能留下方法学模板所暴露的结构性问题 [3]。

## 2 方法学


### 2.1 生成式疾病轨迹模型

生成式疾病轨迹模型的主流路线是把纵向电子健康记录（EHR）当作序列来建模，用自回归或Transformer架构学习疾病事件的时间依赖。**Delphi-2M** 改造GPT架构，在 **UK Biobank 40万参与者**上训练、在丹麦登记数据中验证，词表覆盖ICD-10顶层诊断、性别、BMI、吸烟、饮酒和死亡，可同时预测 **1000多种疾病**的未来发生率并模拟个体终身轨迹[1]。**Foresight** 则强调把占约 **80%** 的自由文本与结构化数据一并纳入，覆盖 **18类SNOMED概念**，支持日/周/月不同时间分辨率，并在三家医院的躯体与精神健康数据上测试[2]。两者都明确限定用途：Foresight作者指出其基于历史实践，当前形式不宜直接用于临床决策支持[2]。规模化的尝试见于 **Foresight-England**，一个 **243百万参数**的Transformer解码器，在约 **6100万人**的去标识化纵向EHR上从头训练，整合基层/二级诊疗、死亡登记与COVID-19数据，但因NHS England暂停数据访问，定量结果无法导出，仅留下分词、架构、训练与评估的方法学模板[3]。

与纯序列预测并行的是对"潜结构"的显式建模。**ALADYNOULLI** 以贝叶斯生成框架联合建模纵向EHR诊断、年龄与多基因风险，采用概率混合而非混合概率的形式以容纳同时与慢性病症，在三个生物库 **n>683,000**、随访 **52年**、**348种疾病**上识别出 **21个可复制特征**，跨队列组成保留中位 **80%**，亚型Cohen's d达 **4.25**，基于特征的GWAS发现 **151个全基因组显著位点**，包括单性状分析遗漏的心血管关联[4]。**VaDeSC-EHR** 走的是变分自编码器加Weibull混合生存分布的路线，把风险建模与聚类直接整合，以识别兼具不同诊断轨迹和时间-事件特征的患者亚群，而非先聚类再分层[18]。在神经退行性疾病上，一项工作将诊断前时间戳EHR按就诊、年龄和日历年标记化，用Transformer生成患者嵌入后K-means聚类，在 **CPRD Aurum** 的 **10万余名**患者中为AD和PD各识别出 **5个可重复亚型**，并在UK Biobank外部验证，亚型间在5年死亡与住院预后、共病、症状轨迹及遗传背景上存在差异[5]。这些工作共同显示，生成式表征既能用于预测，也能作为分型的中间层，但对EHR编码质量与记录偏倚的依赖是共同的软肋[4][5]。

多模态与任务通用性是另一条分化线。**NOAH** 采用双向时间整合与变分隐空间，基于MIMIC家族 **559M临床事件、299,000患者**训练，原生处理图像、时序、分类及文本记录，支持自回归预测、零样本分类与反事实干预模拟，但外部泛化仍待验证[20]。**MiGHT-EHR** 用归一化PMI构建异质时序图，以带时序注意力的图Transformer自监督预训练、双平衡多任务学习训练，在MIMIC-III/IV四任务上平均超越SOTA，死亡率与再入院提升尤为显著，且表征按结局聚类、医学概念可线性恢复、概率校准良好；其局限是仅用MIMIC两个数据集[21]。**GenEHR** 则以数百万患者EHR训练自回归生成模型，学习诊断、用药、检验值和操作等多模态病史并显式建模就诊间隔，将通用患者表征与参数高效的有监督适配结合，用于 **17种癌症**的风险分层并在 **五个大型EHR队列**中验证[39]。**LifeLong Digital Twin** 提出把Life Events组织为每日Health States并累积为Lifelong Health Context的统一范式，配套Agent Harness整合语言模型文本之外的多模态证据，在 **25个疾病终点、3类任务**上评估 **4个语言模型**，报告 **16个模型-读出比较全部提升**，疾病识别F1从 **0.422** 升至 **0.504**（Context）、**0.515**（Harness），相对增益 **19.4%**、**22.0%**；但作者自陈缺乏配对不确定性、疾病支持计数与组件消融，未确立统计显著性[6]。

生成式轨迹模型向"可干预"延伸的代表是数字孪生加控制。**EHR-MPC** 将脓毒症治疗优化重构为推理时控制问题：先训练生成式EHR患者数字孪生预测干预下的临床轨迹，再用模型预测控制在推理时规划治疗，在 **Mass General Brigham 8家医院**ICU脓毒症队列上，离线策略性能与强化学习基线相当、模拟性能更优；其限制在于依赖离线数据，仿真评估可能与真实临床存在差距[23]。这与前述预测型模型形成方法学对照：后者输出风险或轨迹，前者把生成模型嵌入决策回路，但两者对离线数据偏倚的敏感性同源。

值得注意的是，并非所有轨迹建模都依赖深度生成架构，也并非所有证据都支持"生成式优于传统"。一项基于 **All of Us 297,861人**、**12项生物标志物**三年轨迹特征（斜率、变异性、delta、均值）的LightGBM研究，在临床前功能衰退预警上取得 **AUROC 0.797 vs 静态0.755（P<0.001）**，匹配分析 **0.727 vs 0.680**，并可提前 **3–12个月**持续预测（AUROC **0.768–0.740**），说明梯度提升加轨迹特征在特定终点上仍是强基线，且该研究缺乏外部队列验证[7]。在共病结构刻画上，一项工作用连续时间多变量Hawkes过程对丹麦 **503,392名**40–80岁、至少三次心血管代谢事件者建模，在 **841对**疾病中得到 **695条有向边（密度82.6%）**，最强边为扩张型心肌病→心衰（强度 **1.58**），CKD分期呈 **48–72月**双峰激发，并在 **1,141,292人**扩展队列与 **UK Biobank 75,176人**中重复；作者强调这是Granger因果而非机制因果[8]。这类有向网络给出的是疾病间时序关联的方向性，与生成式模型输出的个体轨迹在推断层级上不同，二者不宜直接比较性能高低。

### 2.2 多组学与遗传整合

在生物样本库尺度上，多组学与遗传数据的整合首先体现为大规模关联资源的构建。另一项基于 **281,104** 人外显子的分析覆盖 **17,361** 个二分类与 **1,419** 个定量表型，识别 **632** 个全基因组显著变异，并刻画了 PTV 携带谱 [40]；对 **394,841** 名欧洲裔外显子的系统分析则测试了 **8,074,878** 个单变异和 **75,767** 个基因-注释组×**4,529** 表型 [41]。这些工作共同把罕见编码变异的关联发现从候选基因推进到全外显子组规模，但均以欧洲裔为主，非欧洲人群分辨率有限 [42][41]。

常见变异的关联图谱同样在扩大。GeneATLAS 汇总了 **452,264** 名欧洲裔 UKB 参与者的 **118** 个连续与 **660** 个二分类性状，公开 **9,113,133** 个变异关联结果 [43]；Pan-UKB 则将分析扩展到多祖源，覆盖 **7,271** 个表型，跨祖源荟萃新发现 **14,676** 个仅欧洲祖源分析未检出的位点 [44]。方法层面，BOLT-LMM 在 **459K** 欧洲样本上保留相关个体，身高等效 **650K** 样本，23 个性状的独立位点由 **5,839** 增至 **10,759** [45]；GBMI 联合 **23** 个生物样本库、逾 **220 万**人，覆盖六大祖源（欧洲 **1.4M**、东亚 **415K** 等），统一表型与质控后对 **14** 个疾病终点做荟萃 [46]。这些资源说明统计功效的提升既来自样本量，也来自对亲缘结构和祖源结构的建模方式。

血浆蛋白质组是整合最密集的组学层。UKB Pharma Proteomics Project 在 **54,219** 人中检测 **2,923** 种蛋白，发现 **14,287** 个主要遗传关联，**81%** 为既往未报道，精细映射出 **29,420** 个独立信号，并揭示 ABO 与 FUT2 对胃肠道表达蛋白的远距离上位效应 [9]。罕见变异层面，**49,736** 人的 exome-wide 分析识别 **5,433** 个罕见基因型-蛋白关联（**81%** 既往 GWAS 未检出）和 **1,962** 个基因水平关联，STAB1/STAB2 分别关联 **77** 和 **41** 个蛋白，PTV 信号 **99.4%** 与蛋白降低相关 [47]。跨祖源方面，ARIC 中欧裔 **2,004**、非裔 **1,618** 种蛋白有 cis 关联，多数重叠但存在人群特异位点 [48]；MHC 区在 **2,920** 种蛋白中鉴定 **13** 个 cis、**606** 个 trans 关联，多数跨祖先一致，东亚人群出现 EDAR 祖先富集关联 [49]。这些结果一致指向一个判断：**cis 效应高度共享，trans 与罕见变异效应更易受祖源限制**。

蛋白组关联的解析粒度还在细化。蛋白比值 GWAS 复制 **4,248** 个 rQTL、覆盖 **2,821** 个蛋白对，显著 p-gain 蛋白对富集已知互作 **7.6** 倍，比值分析较单蛋白 GWAS 新增 **24.7%** 遗传信号 [50]；cis-by-trans 上位效应分析识别出以 **ABO** 为中心的稳健互作网络 [51]。非加性效应方面，正交等位基因重编码框架在最多 **399,943** 人中分析 **2,906** 种蛋白和 **55** 个数量性状，约**三分之一**同源基因-蛋白关系呈非线性剂量效应，且该方法在 HWE 偏离下保持校准（λGC=**0.94**），标准重编码则膨胀至 **78.3** [52]。这些工作把"遗传调控蛋白"从单一加性 cis 信号扩展到位点互作、结构变异和非线性剂量效应。

代谢组与蛋白组的疾病关联图谱提供了另一条整合路径。UKB 血浆 NMR 覆盖 **118,461** 人的 **249** 个脂质/代谢指标，系统关联 **700** 多种疾病的患病、发病与死亡，并在 THL Biobank **3 万余人**中重复验证 [53]；三国生物库 **700,217** 人用 NMR 代谢组训练 **12** 种高 DALY 疾病的 Cox 模型，多数纳入超过半数 **36** 个代谢标志物，并跨三库重复 [25]。蛋白组图谱方面，**53,026** 人、**2,920** 种蛋白的图谱报告 **168,100** 个蛋白-疾病关联和 **554,488** 个蛋白-性状关联，**183** 种疾病判别 AUC>**0.80**，并通过 pQTL 确定 **474** 个因果蛋白 [26]。这些图谱的共同特点是关联数量巨大，但外部验证和因果解释仍受限 [26][53]。

将组学信号用于风险预测时，多组学评分与多基因评分的比较成为核心问题。MILTON 在 UKB **484,230** 基因组与 **3,213** 表型上利用生物标志物预测疾病，预测招募时未诊断的发病病例，**大幅优于现有 PRS**，扩充病例后 PheWAS 发现多个基线未显著的新基因-表型关联 [27]。心血管方向，**50,673** 人基于 **999** 种血浆蛋白构建疾病特异评分并在 PURE **9,358** 人验证，进一步整合 **2,279** 个多基因评分和 **479** 个 DNA 甲基化评分构建 4 种 MEGASCORE [54]；中国 **4,000** 名成人用 Olink 与 SomaScan 测逾 **9,500** 种蛋白，识别 **23** 个心肌梗死标志物，并在 **37,187** 名欧洲人中外部验证 [55]。PULSE 则从稀疏常规血检生成代谢组与蛋白组，生成蛋白组对 **6** 种常见病 AUC 达 **0.72–0.83**，接近真实蛋白组数据 [22]。这些结果支持多组学评分可补充 PRS，但各研究的疾病终点、人群与验证方式不同，不能直接比较数值高低。

蛋白组与遗传信号的结合还被用于机制解析而非仅预测。T2D 全基因组 PGS 关联 **648** 个蛋白、其中 **617** 个复制，分区 PGS 关联不同生物过程的蛋白 [28]；**35** 项血尿标志物的遗传分析识别 **5,794** 个独立位点和 **51** 个因果关系，多 PRS 模型在 FinnGen **135,500** 人中改善慢性肾病、T2D、痛风与酒精性肝硬化的风险分层 [56]。蛋白遗传校正则提供了反向思路：对 **94** 种高遗传度蛋白校正后，**39,871** 人中 **88%** 的显著蛋白-疾病关联更强，所需样本量中位减少 **30%** [29]。这说明遗传成分既可能是预测信号，也可能是掩盖环境相关生物学信号的噪声，处理方向取决于研究目标。

暴露组与遗传的相对贡献是整合分析中的另一争议点。UKB 暴露组全关联在 **492,567** 人中识别 **25** 个与死亡和蛋白组衰老时钟相关的独立暴露，并报告暴露组对死亡与 **25** 种年龄相关病的解释度**常高于基因组** [30]。All of Us **10,043** 人、**5,416** 种蛋白的分析则显示蛋白暴露特征在不同人群和社会经济阶层间基本一致，仅 **<1%** 蛋白存在显著跨人群异质性，BMI 为例外、瘦素异质性最高 [31]。两项研究人群与暴露定义不同，前者强调环境解释度，后者强调蛋白暴露特征的跨人群稳定性，二者并不直接冲突，但提示"环境 vs 遗传"的贡献估计高度依赖暴露测量与结局选择。

多组学中介与跨模态整合开始用于拆解具体通路。APOE4 与痴呆的研究整合神经影像 **58,876**、蛋白组 **51,623**、代谢组 **267,627**，用反事实因果中介分析区分全因痴呆、阿尔茨海默病与血管性痴呆的共享及特异中介通路 [57]；MetabHub 整合 **251** 项 NMR 代谢物、**129** 项临床指标、**54** 项环境暴露、全基因组变异和 **57** 种新发疾病，支持性别合并及性别特异关联与中介分析 [58]。谵妄研究则把 UKB 蛋白组 **52,936** 人、**2,911** 蛋白的机器学习预测与两样本孟德尔随机化（蛋白 QTL N=**35,559**；谵妄 GWAS **4,381** 例 vs **469,981** 对照）及人鼠跨物种蛋白组结合，识别 **1,470** 个标志物并验证候选靶点 [59]。这些设计的共同限制是中介分析依赖观察性假设，因果解释需谨慎 [57]。

多基因评分的跨祖源表现与个体层面一致性构成整合应用的主要争议。AoU **245,388** 全基因组序列联合 UKB 开发 **32** 个性状的多血统 PRS，发现增加多样性提升部分性状精度，但最大化样本量并非普遍最优，PRS 精度随血统分歧线性下降、多血统训练可减缓 [32]；TPMI **463,447** 汉族人的全表型 GWAS 与 PRS 建模显示汉族特异 PRS 优于欧洲为主模型 [33]。方法上，PRS-CS 总体优于 P+T，且欧洲 LD 面板预测精度相当或更高，原因在于 GBMI 参与者仍以欧洲祖源为主 [60]；仅用汇总统计的正则化集成 PRS 在人群内及跨人群均优于现有方法 [61]。与之相对，**48** 个 CHD PRS 在 **171,095** 人中群体水平表现相似却在个体层面一致性差（ICC 与 Light κ 低）[10]，提示"群体 AUC 相近"不能推出"个体风险评估一致"。

遗传关联的稳健性还受表型尺度与统计建模选择影响。G×E 研究指出许多 biobank GWAS 检出的交互信号实为另一表型尺度上的加性效应，在 UKB **32** 个表型中幂变换可解释 **45%** 的多基因评分 G×E 信号 [36]；SIQReg 在 **25** 个 UKB 复杂性状中 **24** 个拒绝默认尺度，学到的尺度介于默认与对数之间，消除含 **97%** 方差数量性状位点的非加性信号 [62]。纵向性状方面，SPA_GRM 在 UKB **79** 个纵向性状中控制 I 型错误并识别 **7,463** 个遗传位点 [63]；fastGxE 控制多基因效应、多基因交互与噪声异质性，速度提升 **32.98** 倍以上 [64]。这些方法学结果说明，整合分析中的"新信号"有一部分可能来自尺度或模型设定，而非新的生物学。

非欧洲人群与特殊变异类型的整合仍显不足，但已有针对性工作。FinnGen **176,899** 人、**2,444** 疾病表型的隐性关联扫描显示芬兰人群瓶颈效应导致的纯合子富集可提升隐性致病变异检出，并揭示同一变异在杂合与纯合状态下表型不同 [65]；UKB **472,228** 人芯片基因型的 CNV 全表型分析覆盖 **>3,000** 性状，报告 16p11.2、22q11.2、9p23 等位点关联 [66]。克隆性造血方面，MCPS **136,401** 人与 UKB **416,118** 人的比较显示 CH 在 MCPS 显著更少（调整 OR=**0.59**，95% CI **0.57–0.61**），且 MCPS 内部 CH 频率与欧洲祖源比例正相关（调整 beta=**0.84**，95% CI **0.66–1.03**）[67]。这些结果把祖源特异效应从常见变异扩展到隐性、结构变异与体细胞突变层面。

组学整合的预测价值还取决于平台与性别等分层因素。Fenland **8,348** 人与 UKB **48,017** 人、**5,823** 个蛋白靶点的分析显示 **69.1%** 蛋白存在性别差异，男性偏高占 **62.1%/63.8%**，而激素和 BMI 等仅解释 **15.3%/20.5%**，遗传效应对蛋白靶点则**跨性别高度相似**，仅 **103** 个 sd-pQTL [68]。APOE 在 AoU **367,757** 人、六个祖源群体中测试 **2,632** 个表型，识别 **27** 个相关表型，**5** 个脂质性状女性效应更大、**9** 个关联具祖源特异性 [69]。这些分层结果提示，整合模型若忽略性别与祖源，可能在群体平均层面表现良好而掩盖个体层面的异质。

最后，整合分析的工具生态正在向"预训练—微调"和"注释增强"方向扩展，但增益并非无条件。SNPBERT 基于 UKB **485,923** 人基因型、**13,615** 个 SNP 词表做掩码预训练，验证 MLM 损失 **0.435**、掩码 token 准确率 **78.5%**，UKB 子集 ARI **0.93**（PCA **0.92**），1KGP ARI **0.99**、HGDP **0.93**、HapMap3 **0.81**，微调后风险评分与 PRS 互补 [70]；AB-PRS 在模拟中各场景 R² 普遍优于基线预训练 PRS，噪声选择比例 **<28%**、重要预测因子选择 **>50%** [71]。相反，在 **27** 个 UKB 性状上，AlphaGenome、Borzoi、GPN-Star 衍生注释均未超越 baselineLD，中位增益分别为 **1.8%、3.8%** 对 **5.1%**，GPN-Star 甚至减少位点发现 [72]。KASM 则用 **35** 个蛋白结构与功能注释在 **786,871** 人外显子组、**26** 个复杂性状上刻画等位基因效应协变结构 [73]。这些对比表明，整合的收益取决于注释或预训练表示是否携带标准方法未覆盖的信息，而非模型规模本身。

### 2.3 医学 / EHR 基础模型

早期工作把结构化 EHR 当作“医学概念序列”来做自监督预训练。BEHRT 用 Transformer 建模诊断序列，并纳入就诊位置、年龄和事件顺序，在多种未来诊断预测任务中优于 Deepr、RNN、LSTM、RETAIN 等基线 [16]。Med-BERT 沿用 BERT 思路，先在大规模 ICD 诊断序列上预训练再微调，在糖尿病、心衰等任务上相较 BEHRT、G-BERT 和任务内训练模型有提升，且**标注样本有限时增益更明显** [17]。两者的共同局限也一致：仅依赖诊断编码、跨机构泛化未充分验证 [16][17]。

跨机构、跨编码体系的迁移是后续工作的重点分歧所在。GRASP 用大语言模型把医学编码映射到共享语义空间，再结合 transformer 预测 21 种疾病和全因死亡，在 UKB 391921、FinnGen 253991、Mount Sinai 386755 人上评估；其平均 ΔC-index 较语言无关模型在芬兰高 **88%**、美国高 **47%**，且 62% 的疾病与多基因风险评分的相关性显著更高 [74]。与之不同，SurvivEHR 把问题转向竞争风险的时间事件建模，基于英国初级保健 **2300 万患者、76 亿编码事件**做生成式预训练，在多任务上超越基准生存模型并支持低资源微调，但仅限英国初级保健数据、外部多国泛化未验证 [75]。二者一个强调跨系统语义对齐、一个强调时间事件目标，尚未在同一队列上直接比较。

另一些工作把基础模型能力延伸到非结构化文本、交互式推理与多模态。芬兰中部研究基于 193636 人 2010–2023 年纵向记录，用深度学习 NLP 从自由文本抽取条目，构建 **53 项电子衰弱指数**，将风险预测扩展至全衰弱谱系和 35–103 岁全年龄段，局限是单地区、回顾性数据 [76]。EHRAgent 则不让模型直接输出答案，而是让 LLM 智能体自主生成并执行代码、通过执行反馈迭代，在三个真实 EHR 数据集上成功率最高超最强基线 **29.6%**，少样本即可处理复杂多表推理 [77]。PM1 进一步融合 UK Biobank **337,129 人**的遗传、临床与影像数据，采用模态专属编码器加共享 Transformer 的中间融合；其缺失不变对比目标使青光眼线性探针 MAE 较无对比学习降低 **13.16%**、较传统对比学习降低 5.29% [78]。这些路线各自解决了编码语义、时间风险、文本信息与多模态整合中的不同环节，但证据多来自单一或少数队列，跨体系可迁移性仍是共同待解问题。

### 2.4 组学衰老时钟与纵向多组学动态

纵向多组学证据的核心进展，是把衰老时钟从单时点横断面估计推进到对轨迹、速度和波动的建模。全血基因表达与代谢组的 8 年随访显示，**5,061 个基因和 181 个代谢物**随时间变化，且个体轨迹常偏离群体水平趋势，提示群体平均斜率不能替代个体动态 [79]。蛋白组方面，ARIC 三次访视数据经 FPCA 加 Cox 弹性网构建的 **LPAI** 同时捕捉衰老累积负担与变化速度，作者称其较单时点蛋白时钟提供额外预测信息 [80]；这与前述“个体轨迹偏离群体趋势”的发现方向一致，但两者组学层、队列和建模目标不同，不能直接比较效应大小。方法上出现明显分化：LPAI 用纵向成分提取加惩罚回归 [80]，而 UK Biobank 的 5 个器官特异性代谢组年龄 **MetBAG** 用 Lasso 与神经网络，基于 **107 个血浆非衍生代谢物**、**274,247 人**，年龄预测平均绝对误差约 **6 年**，独立测试 Pearson r 为 **0.25–0.42** [81]；后者相关性中等，作者也把代谢物覆盖有限列为主要局限。

“年龄加速”与“死亡风险”是否同一维度存在可检验的分歧。UK Biobank **409,206 名**参与者、**14 个器官**的多组学器官时钟研究，整合 NMR 代谢组、Olink 蛋白组和临床表型，结论是年龄加速与死亡风险构成器官生物学的**不同维度**，具有可分离的表型、分子和遗传结构 [82]。这一结论对“时钟偏差越大风险越高”的单维解读构成挑战；但该证据为预印本，且与 MetBAG 的疾病终点关联分析 [81] 属不同设计，后者报告关联并不等于证明二者同维。临床指标路线则提供另一对照：基于 **36 项常规临床生物标志物**、用限制立方样条 Cox 捕捉 U 型关系构建的 **PAI/ΔPAI**，在 DFTJ 中国老年人中训练、UK Biobank 中验证，作者称其优于仅以年龄为标签的模型，并关联死亡、心血管病及 **9 种慢性病** [83]；其训练人群以中国老年人为主，外推受限。

干预与暴露维度补充了动态性的可塑性证据，但强度不一。UK Biobank **45,438 人**中，较高体力活动与较低 **ProtAgeGap** 相关，ProtAgeGap 与 2 型糖尿病风险 **HR=1.06**、高活动交互 **HR=1.05** [84]；同一研究内，**26 名男性**的 12 周监督运动使 ProtAgeGap 下降相当于 **10 个月**，但干预样本量小、以观察性关联为主 [84]。节律层面，UK Biobank **420,746 人**、**312 种**血液学、生化与代谢分子分析用贝叶斯加性回归树分离出相位偏移与节律紊乱，其中节律紊乱基本独立于睡眠，可独立预测 **98 种**未来发病风险并映射到肝脏代谢通路 [85]；这提示纵向采样时间本身是混杂或信号来源，而该证据为观察性关联、未明确因果机制。此外，基于纵向电子健康记录的 **ClinicalAge** 在 UK Biobank 建模、CPRD Aurum 外部验证，从诊断与用药轨迹估计衰老程度并评估发病与死亡风险关联 [86]；其摘要未给出具体效应数值，故只能作为“非组学轨迹亦可构建衰老标志物”的方法学参照，不宜与上述分子时钟作强弱比较。

### 2.5 隐私保护合成基因组与生物样本库规模生成

HELICS 是面向生物样本库规模基因型数据的**无定相潜空间流匹配**框架，用于在数十万至数千万相关 SNP 的超高维离散分布上做条件合成基因组生成，目标场景包括隐私保护的基准测试、模拟与数据增强，尤其针对代表性不足人群、罕见或失衡疾病队列及受限生物样本库等数据有限情形 [87]。方法上，它通过染色体特异编码与多染色体潜空间流实现全基因组 SNP 级生成，并支持性状条件合成；证据中使用的数据为 UKB 无定相基因型，涉及 **chr15 18,784 SNP** 及全基因组 **600,336 SNP** [87]。

在与 HAPNEST、Sim1000G、HAPGEN2、GAN、RBM、HCLT 等基线的对比中，HELICS 在 chr15 及全 22 条常染色体基准上于 MAF、LD 和隐私代理指标上优于 HAPNEST 等基线，并能对多基因性状的遗传易感性进行条件控制 [87]。其局限在于低 MAF 变异 R² 偏低，且生成数据的 NN IBS 相似度较高，提示多样性有限 [87]。

## 3 数据与资源

人群规模的前瞻性队列仍是多组学 AI 的核心数据底座。**UK Biobank** 在 2006–2010 年招募 **50 万** 40–69 岁参与者，基线采集问卷、体格测量与生物样本，并通过健康记录链接随访；据其预计，20 年随访可累积糖尿病约 68,000 例、心梗与冠心病死亡 47,000 例、卒中 20,000 例、阿尔茨海默病 30,000 例 [11]。该资源随后扩展为深度表型与遗传数据平台，对全部参与者完成基因型质控、群体结构与亲缘关系分析，并插补约 **9600 万** 变异、估计 11 个 HLA 基因经典等位变异，以身高 GWAS 和 HLA-疾病关联复制验证数据质量 [12]。2025 年进一步报告 **490,640** 人全基因组测序，平均覆盖 **32.5×**，识别约 15 亿变异，较芯片插补增 18.8 倍、较全外显子测序增 >40 倍，其中 93.5% 为芬兰以外欧洲 ancestry [13]。需注意该队列以 40–69 岁为折中、参与者相对健康且以欧洲 ancestry 为主，外推受限 [11][12]。

与之互补的是以多样性和登记链接为设计重心的国家项目。**All of Us** 计划在美国招募至少 **100 万** 名多样化参与者，截至 2019 年 7 月已有 >175,000 人贡献生物样本、其中 >80% 来自历史上研究不足群体，34 个站点收集 >112,000 人 EHR 数据 [14]。FinnGen 则走"隔离人群+全国登记"路线，基于 **224,737** 人插补基因型和 **1,932** 个终点做 GWAS 与精细定位，发现芬兰隔离人群富集低频有害等位，可在既往研究充分的疾病中识别新的低频变异关联和可能因果编码变异 [15]。跨国综述将 UK Biobank、All of Us、新加坡 PRECISE、Biobank Japan 与韩国 NPBBD-Korea 并列比较，指出 WGS 可发现罕见变异、结构变异和调控元件，但计算基础设施、隐私伦理、临床整合与祖先多样性不足仍是共同挑战 [88]；另一篇趋势综述同样强调队列正从描述性关联转向机制发现、精细风险分层与遗传导向治疗开发，并日益全球化与多样化 [89]。

表型侧的关键问题是把异质临床记录转成可计算表型。**Phecodes** 基于 ICD 编码快速定义数千种临床有意义疾病的病例/对照状态，最初服务于 PheWAS，后扩展至表型风险评分等方法，其主要局限是依赖 ICD 编码、存在编码误差与表型异质性 [34]。跨版本编码是纵向研究的另一障碍：有工作构建 ICD-8 到 ICD-10 的单向映射，覆盖完整 ICD 及丹麦本地扩展，可连接丹麦自 1965 年以来超半世纪的医疗数据，但未提供 ICD-10 回映射 ICD-8 [35]。在数据来源层面，All of Us 内部对 **393,590** 名参与者比较患者介导 EHR（PME，19,703 人）与提供者来源 EHR（HPO，373,887 人），发现 PME 人群更白、更女性、更多保险、随访更长，WGS 覆盖更少（35.2% vs 83.2%），两种来源在患病率、表型关联与已知基因型-表型关联复制率上存在差异 [90]。全国尺度图谱方面，基于爱沙尼亚 30% 随机人群样本 EST-Health-30 的自动化框架将异质临床事件压缩为诊断中心摘要，覆盖 **1000 多个** ICD-10 三位字符诊断类别，但属回顾性、单一国家样本 [91]。

组学层面，UK Biobank 约 **121,657** 人的 NMR 代谢数据包含 168 个标志物与 81 个比值，质控研究发现多数标志物技术因素中位解释 1.5% 方差，3,169 个盲重复中位 CV 4.55%、R² 0.928，并发布 ukbnmr R 包；其覆盖仅约三分之一参与者，且基于已校准浓度而非原始谱 [92]。遗传关联结果的复用依赖集中式数据库：**NHGRI-EBI GWAS Catalog** 截至 2024 年 7 月收录 625,113 条关联、>15.5K 性状、>85K 全基因组汇总统计数据集，但汇总统计标准化不足、非欧祖源偏少、依赖作者提交 [37]。UK Biobank 还发布了覆盖 28 种疾病和 25 种数量性状的 **PRS Release** 及基准测试软件，广泛基准测试显示其优于 81 个已发表 PRS 并在其他队列验证，但主要基于 UK Biobank 人群、跨种族适用性有限 [38]。

工具生态决定了这些资源能否被系统扫描与浏览。**PHESANT** 以规则算法为 UK Biobank 中连续、整数和分类变量自动选择统计检验，执行全表型关联并输出图表与汇总表，以 R 实现并在 GitHub 公开（v0.5），局限在于依赖 UKB 变量规则、自动化模型未必适配所有复杂表型 [93]。**PheWeb** 则聚焦结果的可视化与共享，整合 Manhattan、LocusZoom 与 PheWAS 视图并支持单性状与多性状切换，已用于 UKB 等数据集，但不含统计建模功能 [94]。二者形成"扫描—浏览"的分工，也提示当前工具链在自动化建模与结果呈现之间仍相对割裂。

从转化角度看，UK Biobank 已被超 8000 家机构使用、产出 8000 余篇论文，且有观点认为遗传证据可使药物获批概率提高 2 倍以上；但该队列以 40–69 岁为主、存在健康志愿者偏倚，部分神经疾病病例仍有限 [95]。这与前述各队列的共同短板一致：欧洲 ancestry 与非欧洲样本不足、EHR 来源异质性、编码版本不统一，构成多组学 AI 在人群健康应用中需要优先处理的数据治理问题 [13][90][35]。

## 4 应用与结果

在跨祖源遗传关联发现方面，Pan-UK Biobank 对 UK Biobank 多遗传祖源人群开展混合模型关联与跨祖源荟萃分析，覆盖比以往更大比例的样本，生成 **7,266 个性状**的公开汇总统计，并报告 **14,676 个仅欧洲祖源分析未发现的显著位点**，同时强调多数关联仍主要见于欧洲祖源、解释需注意人群结构等 caveats [96]。多基因评分的跨祖源效能差异同样明显：基于 GIANT 与 23andMe 最多 510 万人构建的多祖源 BMI 评分在 UK Biobank 欧洲裔中解释 **17.6%** 的 BMI 变异，其他人群从东亚裔美国人 16% 到农村乌干达 2.2% 不等；儿童期加入评分使 8 岁时解释方差从 11% 升至 21%，5 岁时对 18 岁 BMI 的预测从 22% 升至 35% [97]。这两项工作共同显示，扩大祖源覆盖能带来新发现，但非欧洲裔人群的预测效能仍显著偏低。

在风险预测的时间维度上，不同研究对遗传与非遗传因素的相对重要性给出了互补证据。基于 FOS 3,588 人与 UK Biobank 327,837 人的纵向分析显示，冠心病 PRS 的风险比从 19 岁 **3.58** 降至 70 岁 **1.51**，且在 40–45 岁组 PRS 显著优于 PCE、多 3.2 倍适宜 [98]；MSGene 则以年龄为时间尺度构建多状态模型，整合 CAD-PRS、吸烟、降压药与他汀等时间依赖协变量，相比 Framingham 30 年与 PCE 10 年模型可给出动态、年龄特异的终身风险并用于指导他汀启动 [24]。两者都指向同一方法学要点：单一时间窗的 10 年框架在较早年龄识别高风险个体上存在局限。

多组学整合在特定疾病与共病场景中的增益被多项 UK Biobank 研究量化。冠心病方面，整合传统风险因素、PRS 与 202 蛋白风险评分的模型使内部验证 AUC 从 **0.750 升至 0.789**、外部验证从 **0.717 升至 0.762**，且 9 蛋白面板即可捕获大部分预测信息 [99]；在 16,128 名高血压参与者中，2,911 种 Olink 蛋白经 Cox 筛选与 LASSO 构建评分后提升心衰预测，随访 15.1 年 1,074 人（6.66%）发生心衰、NT-proBNP 关联最强（HR=1.68）[100]。跨 15 种疾病的 Olink 蛋白组模型平均 AUC 为 **0.74**（范围 0.56–0.89），较仅用临床因素平均提升 ΔAUC=0.03 且不依赖模型架构，但跨队列泛化性受表型定义影响 [101]；骨质疏松的可解释框架用 SHAP 筛选出 FSHB、ADIPOQ、SOST、COL9A1、CHAD 等少数标志物，表现优于全蛋白组模型 [102]。这些结果一致表明蛋白组增益存在但幅度有限，且对表型定义与模型选择敏感。

代谢组学与共病轨迹研究进一步把视角从单病扩展到多病共存。EPIC-Norfolk 中 >11,000 人、219,415 人年的非靶向代谢组学发现 640 个显著代谢物-疾病关联，其中 **420 个（65.5%）跨至少 2 种 NCD 共享**，涉及肝肾功能、脂糖代谢、低度炎症与肠道微生物等可干预通路 [103]；UK Biobank 中 MetaboHealth 与 MVX 评分与心肾代谢多病共存发病相关，MVX 每 1-SD **HR=1.213**、MetaboHealth **HR=1.503**，随访 8,876 人发病 [104]；在 330,177 名基线无 CRM 疾病的参与者与 2,911 个血浆蛋白中，生物衰老经多状态模型与蛋白组中介分析被关联到 CRM 共病进展 [105]。美国整合医疗系统 54,933 人、250 个 NMR 标志物的研究则显示加入 NMR 后几乎所有 9 个心血管-肾脏-代谢终点判别能力提升，2 型糖尿病、慢性肾病与代谢功能障碍相关脂肪性肝病增益最大 [106]。不同队列的效应量不可直接比较，但方向一致：代谢负担可补充传统风险因素。

电子健康记录与多模态框架把预测对象从单一疾病推向疾病轨迹与共病网络。丹麦 DNPR 与美国 VA EHR 的深度学习模型基于癌症前疾病轨迹提前最多 3 年预测胰腺癌风险，并输出分时间间隔的增量风险以支持监测项目设计，但受限于回顾性登记数据、外推有限及筛查成本与假阳性权衡 [107]。UKB-MDRMF 整合基本、生活方式、测量、环境、遗传与影像六类数据联合建模 **1,560 种疾病**，联合预测优于单类别评估并揭示风险因素-疾病及共病关联 [108]；PheMIME 则整合 VUMC、Mass General Brigham 与 UK Biobank 三大 EHR 系统的表型组共病汇总统计，实现跨系统多病共病网络交互可视化与疾病聚类推断 [109]。药效遗传学方面，UKB 与 All of Us 的 EHR 纵向用药与生物标志物数据对 10 个药物-表型对开展 GWAS 与罕见变异负荷检验，并证明疾病 PRS 可预测药效，但用药与检测时点不齐、依从性与适应证混杂构成主要限制 [110]。

分层与异质性分析揭示了“平均增益”之下被掩盖的结构差异。UK Biobank 43,759 人中按性别与 APOE ε4 分层，APOE ε4 与痴呆关联存在性别差异（交互 **p=0.027**），携带者模型 AUC 达 **0.85–0.90**、女性携带者最佳，且多数关键分子预测因子为亚组特异（女性 C7、CDON、EDIL3；男性 KLK4、MMP12、TGFBI）[111]；HFpEF 的多组学监督分类与无监督聚类结合可解释 AI、去混杂与通路分析，揭示分子异质性，但其定义依赖多阶段规则、影像/NT-proBNP 缺失者用替代标准且以欧洲人群为主 [112]。这与前述跨祖源 PGS 效能落差、蛋白组模型对表型定义的依赖相互呼应，提示亚组特异建模与表型标准化是当前结果能否落地的关键争议点。

## 5 评测、可复现性与争议

在评测框架层面，**EHRMENEIA** 针对纵向电子健康记录基础模型提出多维评估基准，涵盖下一事件预测、多时间跨度事件发生、轨迹保真度和少样本表征迁移，方法上保留各模型原生词表与时间表示、同时将临床输出映射到共享评估对象 [113]。其应用于两个已发布临床检查点和两个合成演示后发现，模型不仅在性能上差异显著，在可评估的临床问题上也存在实质差异 [113]。这一结果提示，仅比较单一性能指标可能掩盖模型间可评估临床问题的差异，评测维度本身会影响结论。

在可复现性与推断可靠性方面，大规模生存分析方法以**贝叶斯Cox回归**结合随机变分推断和似然重加权，使后验分布可因子化到子样本，可处理**百万级数据点**并给出可行不确定性估计，已应用于 UK Biobank 心肌梗死数据 [114]。但其局限在于依赖变分近似、精度受子采样影响 [114]，这与评测基准所揭示的模型间实质差异共同构成当前证据中的主要不确定性来源；而电子健康记录共病研究的 AI 方法综述仅有标题级信息，具体方法与结果不详，无法就评测或可复现性提供可比较的证据 [115]。

## 6 空白与趋势

在人群队列与多组学 AI 的交叉处，**真正稀缺的不是模型，而是能支撑"可复现"判断的评测基础设施**。现有工作多在单一队列内报告性能，跨队列验证往往只是"换一个数据集再跑一遍"，而非系统刻画模型在编码体系、人群构成、随访长度变化下的失效模式。Delphi-2M 在 UK Biobank 训练、丹麦登记验证[1]，ALADYNOULLI 在三个生物库上报告跨队列组成保留中位 80%[4]，ATM 在 UK Biobank 与 All of Us 间验证亚型[19]，这些已是当前较高标准，但**没有任何一项工作给出"何种队列差异会导致何种性能衰减"的定量规律**。ICD-8 到 ICD-10 的单向映射[35]、Phecodes 的编码依赖局限[34]、All of Us 中患者介导与提供者来源 EHR 在患病率与关联复制率上的差异[90]，都指向同一空白：**缺少把编码版本、数据来源、招募方式作为显式变量纳入的基准框架**。

**生成式轨迹模型与因果/机制推断之间尚未建立可检验的桥接**。Delphi-2M 能模拟个体终身轨迹[1]，Foresight 支持患者旅程模拟与因果推断[2]，EHR-MPC 把生成模型嵌入治疗决策回路[23]，但三者对"生成模型学到的转移结构是否对应真实干预效应"均无系统检验。与之对照，Hawkes 过程给出的有向疾病网络明确自陈是 Granger 因果而非机制因果[8]，MSGene 用多状态模型整合遗传风险与 EHR 估计终身风险[24]，这些传统框架的可解释性更强却缺乏生成能力。**把生成式模型的隐空间转移与多状态模型、工具变量或阴性对照设计对齐，是明显没人做的方向**。

**多组学评分的"增量价值"缺乏统一口径的比较**。MILTON 报告生物标志物预测大幅优于现有 PRS[27]，三国生物库的代谢组评分可跨库重复[25]，PULSE 从稀疏血检生成蛋白组对 6 种常见病 AUC 达 0.72–0.83[22]，蛋白组图谱报告 183 种疾病判别 AUC>0.80[26]。但这些数字来自不同终点、不同人群、不同验证方式，**没有任何研究在同一批个体、同一组终点上并列比较基因组、蛋白组、代谢组、甲基化与临床变量的边际贡献**。UK Biobank PRS Release 提供了 53 个性状的统一基准[38]，但未与组学评分对接；这是可操作却未被填补的空白。

**祖源与性别分层目前是"事后报告"而非"设计变量"**。Pan-UKB 发现 14,676 个仅欧洲祖源分析未检出的位点[96]，AoU 与 UKB 联合的 32 性状多血统 PRS 显示精度随血统分歧线性下降[32]，TPMI 显示汉族特异 PRS 优于欧洲为主模型[33]，48 个 CHD PRS 在群体水平相似却在个体层面一致性差[10]。蛋白组侧，cis 效应高度共享而 trans 与罕见变异效应更易受祖源限制[48][49]，Fenland 与 UKB 分析显示 69.1% 蛋白存在性别差异而遗传效应跨性别高度相似[68]。**这些结果共同指向一个尚未被系统处理的问题：分层不应只在结果表中出现，而应进入模型设计与训练目标**。

**组学衰老时钟与疾病轨迹模型的整合几乎空白**。器官时钟研究提出年龄加速与死亡风险是不同维度[82]，LPAI 捕捉衰老累积负担与变化速度[80]，MetBAG 报告年龄预测 MAE 约 6 年、独立测试 r 为 0.25–0.42[81]，ClinicalAge 从诊断与用药轨迹估计衰老程度[86]。但**没有工作把分子时钟作为状态变量嵌入生成式疾病轨迹模型**，去检验"时钟加速是否改变疾病转移概率"这一可证伪命题。同样，节律紊乱可独立预测 98 种未来发病风险[85]，提示采样时间本身是信号来源，而现有轨迹模型几乎不建模这一维度。

**数据资源侧的空白在于"可生成、可共享、可评测"的合成队列**。HELICS 用无定相潜空间流匹配在 UKB 基因型上做条件合成，chr15 18,784 SNP 与全基因组 600,336 SNP 规模上于 MAF、LD 与隐私代理指标优于 HAPNEST 等基线，但低 MAF 变异 R² 偏低、生成数据 NN IBS 相似度较高提示多样性有限[87]。这是目前少见的、明确以"隐私保护基准测试与数据增强"为目标的生成式工作，但**它只覆盖基因型，未涉及 EHR 轨迹、蛋白组或代谢组的联合合成**。Foresight-England 因数据访问暂停而无法导出定量结果[3]，恰恰说明**缺少可替代真实数据的合成评测集，会让整个方向在数据治理冲击下失去可比性**。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 生成式疾病轨迹模型 | **朝阳** | Foresight 用生成式预训练 Transformer 建模患者时间线 [2]，2025 年 Nature 用生成式 Transformer 学习疾病自然史 [1]，两篇均为近两年高影响力工作，说明范式已从「预测单病」转向「生成式轨迹建模」；但同节还有纵向生存聚类 [18] 与贝叶斯纵向 EHR+遗传框架 [4]，方法路线（生成式 vs 贝叶斯 vs 表征聚类）明显未收敛，且雷达样本中该节 **n=13、近两年占比 0.9、中位引用 0**，属典型「刚爆发、共识未形成」。 |
| 2.2 多组学与遗传整合 | **成熟** | UK Biobank 血浆蛋白组-遗传-健康关联图谱 [9]（引用 1547）与外显子测序 45 万人分析 [42]（引用 822）确立了「大队列 + 组学 + 遗传关联」的标准范式；BOLT-LMM 类混合模型 [45] 与 35 项血尿标志物遗传学 [56] 表明统计方法已收敛、以增量和图谱扩展为主。雷达样本中该节 **n=65、中位引用 16、CNS 占比 0.43**，是证据最厚的一节，但近两年占比仅 0.32，符合成熟期特征。 |
| 2.3 医学 / EHR 基础模型 | **朝阳（偏早）** | Med-BERT [17] 与 BEHRT [16] 奠定结构化 EHR 预训练范式并被大量引用，但 2024–2026 的新工作转向 LLM/Agent 路线 [77] 与跨机构迁移 [74]，说明「BERT 式预训练」正在被 LLM 范式替代、方法未定；雷达样本中该节 **n=7、CNS 占比 0.0、中位引用 6**，热度高但顶刊出口尚未打开，属早期朝阳。 |
| 2.4 组学衰老时钟与纵向多组学动态 | **萌芽→朝阳过渡** | 多器官代谢组生物学年龄与心血管代谢结局 [81]、纵向蛋白组衰老指数预测死亡与多病 [80] 表明「组学时钟 → 人群健康结局验证」这条链路刚被走通；运动逆转蛋白组衰老（UK Biobank + 12 周干预）[84] 显示干预验证开始出现。但雷达样本中该节 **n=8、近两年占比 0.8、中位引用仅 1**，工作新且未被广泛引用，方法（器官特异性、纵向动态、干预响应）尚未收敛。 |
| 2.5 隐私保护合成基因组与生物样本库规模生成 | **证据不足** | 雷达样本中仅 1 篇 [87]（HELICS，生物样本库规模条件合成基因组），无第二篇独立证据可交叉印证，无法判断阶段。 |
| 3 数据与资源 | **成熟** | UK Biobank 资源描述 [11]（引用 11473）与深度表型+基因组数据 [12]（引用 8002）是领域基础设施；FinnGen [15] 与 All of Us [14] 补齐隔离人群与多样性队列。雷达样本中该节 **n=17、中位引用 192**，属已被确立、以扩展与更新为主的成熟资源层。 |
| 4 应用与结果 | **朝阳** | 从疾病轨迹深度学习预测胰腺癌风险 [107] 与血浆代谢物刻画非传染性多病通路 [103] 显示「EHR/组学 → 临床可用结果」的转化路径已打通；Pan-UK Biobank GWAS [96] 与 BMI 多基因预测贯穿生命历程 [97] 说明跨 ancestry、纵向应用正在扩张。雷达样本中该节 **n=18、近两年占比 0.64**，应用面在快速铺开但尚未形成标准评测。 |
| 5 评测、可复现性与争议 | **萌芽** | EHRMENEIA 纵向 EHR 基础模型基准 [113] 与共病 AI 方法综述 [115] 表明「基准与评测」刚开始被当作独立问题提出；大规模 EHR 贝叶斯 Cox [114] 属方法侧可复现性工作。雷达样本中该节 **n=3、中位引用 0**，是整条链上最薄弱环节，也意味着标准化评测尚未定型。 |

**整体判断**：这个方向整体处于**「成熟的数据与关联层 + 朝阳的建模层 + 萌芽的评测层」三段并存**的状态——UK Biobank/FinnGen/All of Us 等资源层已成熟（[11]、[15]），多组学-遗传关联范式已收敛（[9]、[45]），但生成式轨迹建模（[1]）与 EHR 基础模型（[17]）的方法路线仍在快速换代，评测基准刚起步（[113]）。**窗口期估计 12–24 个月**：生成式轨迹与 LLM-EHR 两条线正在争夺范式主导权，一旦评测基准（如 EHRMENEIA 类）定型、跨队列复现成为硬门槛，纯「刷预测指标」的增量工作会迅速贬值。**最大不确定性**是：(1) 生成式轨迹模型能否在独立队列上复现并给出可干预的机制解释，而非仅拟合疾病共现；(2) 组学衰老时钟（[81]、[80]）能否通过干预验证（[84]）从「关联标志物」升级为「因果/可干预靶点」；(3) 隐私与数据访问约束下，合成数据路线（[87]）是否成为跨队列复现的可行替代。

**接下来怎么做**：

1. **把「生成式轨迹 + 多组学条件化」作为主攻切口**：用 UK Biobank 的 EHR 时间序列 + 血浆蛋白组/代谢组作为条件输入，做「给定组学状态下的疾病轨迹生成」，而非纯 EHR 生成。理由：纯 EHR 生成已被 Foresight [2] 与 Nature 生成式自然史 [1] 占据，但**组学条件化的轨迹生成仍是空白**，且能直接复用你单细胞/多模态建模的表征能力。产出：条件生成模型 + 轨迹级不确定性校准。

2. **把衰老时钟接到「轨迹终点」而非「横断面年龄」**：用纵向蛋白组衰老指数 [80] 与多器官代谢组年龄 [81] 作为轨迹模型的中间状态变量，预测多病累积与死亡，并做干预响应验证（参照运动逆转蛋白组衰老 [84]）。为什么现在做：该链路刚被走通、**中位引用仅 1**，先发优势明显，且与你衰老方向直接对口。

3. **主动做「跨队列复现 + 评测」这一薄弱层**：在 UK Biobank 训练、在 FinnGen [15] 或 All of Us [14] 上复现，并接入/扩展 EHRMENEIA 类纵向基准 [113]。理由：评测节 **n=3、中位引用 0**，是整条链最空的位置；博后做「方法 + 基准」组合比纯方法更容易被记住，也契合你公共数据 demo 的合作模式。

4. **用 pQTL/蛋白组图谱做机制锚点，避免纯黑箱**：以 UK Biobank 血浆蛋白组-遗传图谱 [9] 为参照，把模型学到的轨迹驱动因子映射到 pQTL/顺式调控，做「生成式预测 → 遗传工具变量 → 机制」的闭环。为什么现在做：关联层已成熟（[56]），缺的是把生成模型输出接到因果/机制层的桥，这正是算法博后的差异化。

5. **与类器官/多组学合作项目对接，做「人群先验 → 实验验证」的小闭环**：用人群队列学到的多病共病模块（参照代谢物-多病通路 [103]）挑选候选通路，在类器官多组学中做扰动验证，形成「人群统计 → 类器官机制」的双向证据。为什么现在做：应用层正在快速扩张（雷达样本中该节近两年占比 **0.64**），但**人群信号与实验验证之间的桥极少**，这是你合作项目最自然的落点，也能让方法学工作有生物学出口。

## 参考文献

1. Learning the natural history of human disease with generative transformers.. Nature 2025. https://doi.org/10.1038/s41586-025-09529-3
2. Foresight—a generative pretrained transformer for modelling of patient timelines using electronic health records: a retrospective modelling study. The Lancet Digital Health 2024. https://doi.org/10.1016/s2589-7500(24)00025-6
3. Foresight-England: Development of a National-Scale Generative AI Model of Electronic Health Records for Medical Event Prediction across the COVID-19 Pandemic.  2026. https://arxiv.org/abs/2608.16273
4. A Bayesian framework for longitudinal EHR and genetic discovery. Nature 2026. https://doi.org/10.1038/s41586-026-10780-5
5. Subtyping Alzheimer's disease and Parkinson's disease using longitudinal electronic health records.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01085-3
6. LifeLong Digital Twin: A Unified Modeling Paradigm and Agent Harness for Event-Driven Lifelong Health State Trajectories.  . https://arxiv.org/abs/2610.05566
7. Predicting Early Functional Decline from Longitudinal Laboratory and Vital Sign Trajectories: A Large-Scale Study Using the All of Us Research Program.  2026. https://arxiv.org/abs/2608.21589
8. Mapping relationships in cardiometabolic disease progression through directed networks: Insights from nationwide longitudinal health records.  . https://arxiv.org/abs/2612.07460
9. Plasma proteomic associations with genetics and health in the UK Biobank. Nature 2023. https://doi.org/10.1038/s41586-023-06592-6
10. Evaluating Performance and Agreement of Coronary Heart Disease Polygenic Risk Scores.. JAMA 2025. https://doi.org/10.1001/jama.2024.23784
11. UK Biobank: An Open Access Resource for Identifying the Causes of a Wide Range of Complex Diseases of Middle and Old Age. PLoS Medicine 2015. https://doi.org/10.1371/journal.pmed.1001779
12. The UK Biobank resource with deep phenotyping and genomic data. Nature 2018. https://doi.org/10.1038/s41586-018-0579-z
13. Whole-genome sequencing of 490,640 UK Biobank participants.. Nature 2025. https://doi.org/10.1038/s41586-025-09272-9
14. The “All of Us” Research Program. New England Journal of Medicine 2019. https://doi.org/10.1056/NEJMsr1809937
15. FinnGen provides genetic insights from a well-phenotyped isolated population. Nature 2023. https://doi.org/10.1038/s41586-022-05473-8
16. BEHRT: Transformer for Electronic Health Records. Scientific Reports 2019. https://doi.org/10.1038/s41598-020-62922-y
17. Med-BERT: pretrained contextualized embeddings on large-scale structured electronic health records for disease prediction. npj Digital Medicine 2020. https://doi.org/10.1038/s41746-021-00455-y
18. Deep representation learning for clustering longitudinal survival data from electronic health records.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56625-z
19. Age-dependent topic modelling of comorbidities in UK Biobank identifies disease subtypes with differential genetic risk. Nature Genetics 2023. https://doi.org/10.1038/s41588-023-01522-8
20. NOAH: Learning the Full Patient Journey. A Longitudinal Multimodal Time-Aware Model for Representation and Forecasting.  2026. https://arxiv.org/abs/2609.09140
21. MiGHT-EHR: A Multi-task Graph Transformer for Heterogeneous Temporal Electronic Health Records.  2026. https://arxiv.org/abs/2608.06430
22. Longitudinal alignments and syntheses of multimodal clinical data for personalized medicine with the PULSE framework. Nature Computational Science 2026. https://doi.org/10.1038/s43588-026-01026-5
23. EHR-MPC: Inference-Time Control for Sepsis Treatment with Generative Patient Digital Twins. arXiv.org 2026. https://doi.org/10.48550/arXiv.2607.08793
24. MSGene: a multistate model using genetic risk and the electronic health record applied to lifetime risk of coronary artery disease. Nature Communications 2024. https://doi.org/10.1038/s41467-024-49296-9
25. Metabolomic and genomic prediction of common diseases in 700,217 participants in three national biobanks.. Nature communications 2024. https://doi.org/10.1038/s41467-024-54357-0
26. Atlas of the plasma proteome in health and disease in 53,026 adults.. Cell 2024. https://doi.org/10.1016/j.cell.2024.10.045
27. Disease prediction with multi-omics and biomarkers empowers case–control genetic discoveries in the UK Biobank. Nature Genetics 2024. https://doi.org/10.1038/s41588-024-01898-1
28. Identification of plasma proteomic markers underlying polygenic risk of type 2 diabetes and related comorbidities.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56695-z
29. Removing genetic effects on plasma proteins enhances their utility as predictive disease biomarkers.. Nature genetics . https://doi.org/10.1038/s41588-026-02822-5
30. Integrating the environmental and genetic architectures of aging and mortality.. Nature medicine 2025. https://doi.org/10.1038/s41591-024-03483-9
31. Proteomic Signatures Capture Environmental Exposures Across Diverse Populations.  . https://doi.org/10.64898/2026.10.06.26364311
32. All of Us diversity and scale yield context-dependent improvements in polygenic prediction.. Nature Genetics 2026. https://doi.org/10.1038/s41588-026-02734-4
33. Population-specific polygenic risk scores for people of Han Chinese ancestry.. Nature 2025. https://doi.org/10.1038/s41586-025-09350-y
34. Using Phecodes for Research with the Electronic Health Record: From PheWAS to PheRS. Annual Review of Biomedical Data Science 2021. https://doi.org/10.1146/annurev-biodatasci-122320-112352
35. A unidirectional mapping of ICD-8 to ICD-10 codes, for harmonized longitudinal analysis of diseases. European Journal of Epidemiology 2023. https://doi.org/10.1007/s10654-023-01027-y
36. Choice of phenotype scale is critical in biobank-based G × E tests.. Cell genomics . https://doi.org/10.1016/j.xgen.2026.101391
37. The NHGRI-EBI GWAS Catalog: standards for reusability, sustainability and diversity.. Nucleic acids research 2025. https://doi.org/10.1093/nar/gkae1070
38. UK Biobank release and systematic evaluation of optimised polygenic risk scores for 53 diseases and quantitative traits. medRxiv 2022. https://doi.org/10.1101/2022.06.16.22276246
39. Identifying cohorts at elevated risk of cancers using generative modeling of patient health states.  . https://doi.org/10.21203/rs.3.rs-11733688/v1
40. Rare variant contribution to human disease in 281,104 UK Biobank exomes. Nature 2021. https://doi.org/10.1038/s41586-021-03855-y
41. Systematic single-variant and gene-based association testing of thousands of phenotypes in 394,841 UK Biobank exomes. Cell Genomics 2022. https://doi.org/10.1016/j.xgen.2022.100168
42. Exome sequencing and analysis of 454,787 UK Biobank participants. Nature 2021. https://doi.org/10.1038/s41586-021-04103-z
43. An atlas of genetic associations in UK Biobank. Nature Genetics 2017. https://doi.org/10.1038/s41588-018-0248-z
44. Pan-UK Biobank GWAS improves discovery, analysis of genetic architecture, and resolution into ancestry-enriched effects. medRxiv 2024. https://doi.org/10.1101/2024.03.13.24303864
45. Mixed model association for biobank-scale data sets. Nature Genetics 2018. https://doi.org/10.1038/s41588-018-0144-6
46. Global Biobank Meta-analysis Initiative: Powering genetic discovery across human disease. Cell Genomics 2022. https://doi.org/10.1016/j.xgen.2022.100192
47. Rare variant associations with plasma protein levels in the UK Biobank. Nature 2023. https://doi.org/10.1038/s41586-023-06547-x
48. Plasma proteome analyses in individuals of European and African ancestry identify cis-pQTLs and models for proteome-wide association studies. Nature Genetics 2022. https://doi.org/10.1038/s41588-022-01051-w
49. Multi-ancestry MHC-pQTL mapping reveals disease-linked HLA protein networks and shared genetic architecture.  . https://doi.org/10.21203/rs.3.rs-10956233/v1
50. Genetic associations with ratios between protein levels detect new pQTLs and reveal protein-protein interactions. bioRxiv 2023. https://doi.org/10.1016/j.xgen.2024.100506
51. Robust cis-by-trans epistasis in the human plasma proteome highlights an ABO-centered interaction network.. American journal of human genetics . https://doi.org/10.1016/j.ajhg.2026.09.003
52. Deviations from genetic additivity driven by rare variants at biobank scale.. Nature communications . https://doi.org/10.1038/s41467-026-76151-w
53. Atlas of plasma NMR biomarkers for health and disease in 118,461 individuals from the UK Biobank. Nature Communications 2023. https://doi.org/10.1038/s41467-023-36231-7
54. Integrated multiomic scores for cardiovascular disease prediction across multiancestral populations.  . https://doi.org/10.64898/2026.10.23.26366372
55. Machine learning-based proteomics analysis identified 23 protein biomarkers for enhanced risk prediction of myocardial infarction in Chinese and Europeans.. GigaScience . https://doi.org/10.1093/gigascience/giag102
56. Genetics of 35 blood and urine biomarkers in the UK Biobank. Nature Genetics 2021. https://doi.org/10.1038/s41588-020-00757-z
57. Multimodal mediators connecting APOE4 to dementia.  . https://doi.org/10.21203/rs.3.rs-11445203/v1
58. MetabHub: an integrative platform for plasma nuclear magnetic resonance metabolomics using mediation analysis, disease prediction, and risk stratification.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1066
59. Large-scale cross-species proteomics and machine learning identify biomarkers and peripheral therapeutic targets for delirium.  . https://doi.org/10.21203/rs.3.rs-10672346/v1
60. Global biobank analyses provide lessons for computing polygenic risk scores across diverse cohorts. medRxiv 2021. https://doi.org/10.1101/2021.11.18.21266545
61. Regularized ensemble polygenic risk prediction with GWAS summary statistics.. Nature genetics . https://doi.org/10.1038/s41588-026-02844-z
62. Optimizing phenotype scale improves genetic analyses in large-scale biobanks.. Nature genetics . https://doi.org/10.1038/s41588-026-02826-1
63. SPA<sub>GRM</sub>: effectively controlling for sample relatedness in large-scale genome-wide association studies of longitudinal traits.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56669-1
64. Genome-wide detection of genotype-environment interactions at biobank scale with fastGxE.. Nature genetics . https://doi.org/10.1038/s41588-026-02809-2
65. Mono- and biallelic variant effects on disease at biobank scale. Nature 2023. https://doi.org/10.1038/s41586-022-05420-7
66. Phenome-wide Burden of Copy Number Variation in the UK Biobank.. American Journal of Human Genetics 2019. https://doi.org/10.1016/j.ajhg.2019.07.001
67. Comparative analysis of the Mexico City Prospective Study and the UK Biobank identifies ancestry-specific effects on clonal hematopoiesis.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02085-6
68. Sex differences in the genetic regulation of the human plasma proteome.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59034-4
69. Phenome-wide and proteomic analysis of APOE alleles across different ancestries in the All of Us Research Program.  . https://doi.org/10.64898/2026.09.26.26364080
70. Biobank-scale self-supervised genotype pretraining yields transferable representations for human genetics.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1059
71. A pre-train and fine-tune framework for adaptive boosting of pre-trained polygenic risk scores.. Nature communications . https://doi.org/10.1038/s41467-026-77128-5
72. Genomic foundation models do not yet boost common variant discovery beyond standard functional annotations.  . https://doi.org/10.64898/2026.10.13.758880
73. Functional architecture of rare protein coding variation across 786,871 exomes.  . https://doi.org/10.64898/2026.10.16.26365771
74. Large language models improve transferability of electronic health record-based predictions across countries and coding systems.. NPJ digital medicine 2026. https://doi.org/10.1038/s41746-026-02363-5
75. SurvivEHR: a competing risks, time-to-event foundation model for multiple long-term conditions from primary care electronic health records.  2025. https://doi.org/10.1101/2025.08.04.25332916
76. A next-generation electronic frailty index leveraging deep learning on unstructured health records extends risk prediction across the full frailty spectrum: a population-based study in Finland.. The lancet. Healthy longevity . https://doi.org/10.1016/j.lanhl.2026.100941
77. EHRAgent: Code Empowers Large Language Models for Few-shot Complex Tabular Reasoning on Electronic Health Records.. Proceedings of the Conference on Empirical Methods in Natural Language Processing. Conference on Empirical Methods in Natural Language Processing 2024. https://doi.org/10.18653/v1/2024.emnlp-main.1245
78. PM1: A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale.  . https://arxiv.org/abs/2612.12226
79. Longitudinal dynamics of gene expression and metabolomics in an aging population cohort.. Science 2026. https://doi.org/10.1126/science.aed6452
80. A Novel Longitudinal Proteomic Aging Index Predicts Mortality, Multimorbidity, and Frailty in Older Adults.. Aging cell 2025. https://doi.org/10.1111/acel.70317
81. Multi-organ metabolome biological age implicates cardiometabolic conditions and mortality risk.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59964-z
82. Age Acceleration and Mortality Risk Constitute Distinct Dimensions of Organ Aging.  . https://doi.org/10.21203/rs.3.rs-10881849/v1
83. Estimation of physiological aging based on routine clinical biomarkers: a prospective cohort study in elderly Chinese and the UK Biobank.. BMC medicine 2024. https://doi.org/10.1186/s12916-024-03769-2
84. Reversal of proteomic aging with exercise-results from the UK biobank and a 12-week intervention study.. npj aging 2025. https://doi.org/10.1038/s41514-025-00318-w
85. Molecular Circadian Disturbance in Human Blood Independently Predicts Multi-Disease Risk and Maps to Hepatic metabolism Pathways.  . https://doi.org/10.21203/rs.3.rs-11120748/v1
86. ClinicalAge, a framework for modelling ageing trajectories from longitudinal electronic health records in the UK: a model development and validation study.. The Lancet. Digital health . https://doi.org/10.1016/j.landig.2026.101060
87. HELICS: Biobank-scale Conditional Synthetic Genome Generation via Latent Flow Matching.  . https://arxiv.org/abs/2610.36361
88. Lessons from national biobank projects utilizing whole-genome sequencing for population-scale genomics.. Genomics & informatics 2025. https://doi.org/10.1186/s44342-025-00040-9
89. Trends in large-scale human population cohorts.. Trends in Genetics 2026. https://doi.org/10.1016/j.tig.2026.08.002
90. Robust replication of associations across patient-mediated and provider-sourced EHR data in the All of Us research program. npj Digital Public Health 2026. https://doi.org/10.1038/s44482-026-00032-8
91. A national-scale digital atlas of recorded care patterns across more than 1000 diagnostic categories using real-world health data: a retrospective observational study.  . https://doi.org/10.64898/2026.09.16.26363186
92. Quality control and removal of technical variation of NMR metabolic biomarker data in ~120,000 UK Biobank participants. Scientific Data 2021. https://doi.org/10.1038/s41597-023-01949-y
93. Software Application Profile: PHESANT: a tool for performing automated phenome scans in UK Biobank. International Journal of Epidemiology 2017. https://doi.org/10.1093/ije/dyx204
94. Exploring and visualizing large-scale genetic associations using PheWeb. Nature Genetics 2020. https://doi.org/10.1038/s41588-020-0622-5
95. UK Biobank-A Unique Resource for Discovery and Translation Research on Genetics and Neurologic Disease.. Neurology. Genetics 2025. https://doi.org/10.1212/nxg.0000000000200226
96. Pan-UK Biobank genome-wide association analyses enhance discovery and resolution of ancestry-enriched effects.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02335-7
97. Polygenic prediction of body mass index and obesity through the life course and across ancestries.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03827-z
98. Dynamic Importance of Genomic and Clinical Risk for Coronary Artery Disease Over the Life Course. medRxiv 2023. https://doi.org/10.1101/2023.11.03.23298055
99. Machine Learning‐Driven Prediction of Coronary Artery Disease Risk Based on UK Biobank Plasma Proteomics. Journal of the American Heart Association : Cardiovascular and Cerebrovascular Disease 2026. https://doi.org/10.1161/JAHA.125.047248
100. Large-scale plasma proteomic profiling enhances prediction of heart failure among hypertensive individuals: prospective insights from the UK Biobank.. Journal of global health . https://doi.org/10.7189/jogh.16.04313
101. Generalizability of proteomic risk prediction across biobanks reveals dependence on phenotype definitions.  . https://doi.org/10.64898/2026.10.01.26364038
102. Explainable Plasma Proteomics–Based Machine Learning for Osteoporosis Diagnosis, Prognosis, and Protein Biomarker Discovery in the UK Biobank. The FASEB Journal 2026. https://doi.org/10.1096/fj.202600647R
103. Plasma metabolites to profile pathways in noncommunicable disease multimorbidity. Nature Medicine 2021. https://doi.org/10.1038/s41591-021-01266-0
104. MetaboHealth and Metabolic Vulnerability Index as Risk Factors for Cardio-Renal-Metabolic Multimorbidity: A Large-Scale Prospective Cohort Study.. Diabetes, obesity and metabolism 2026. https://doi.org/10.1111/dom.71112
105. Proteomics mediates the effects of biological aging on the progression of cardio-renal-metabolic comorbidity: a UK biobank cohort study.. Cardiovascular diabetology 2025. https://doi.org/10.1186/s12933-025-03035-6
106. NMR metabolomics for cardiovascular-kidney-metabolic risk stratification in an integrated healthcare system.  . https://doi.org/10.64898/2026.10.01.26364322
107. A deep learning algorithm to predict risk of pancreatic cancer from disease trajectories. Nature Medicine 2023. https://doi.org/10.1038/s41591-023-02332-5
108. UKB-MDRMF: a multi-disease risk and multimorbidity framework based on UK biobank data.. Nature communications 2025. https://doi.org/10.1038/s41467-025-58724-3
109. PheMIME: an interactive web app and knowledge base for phenome-wide, multi-institutional multimorbidity analysis.. Journal of the American Medical Informatics Association : JAMIA 2024. https://doi.org/10.1093/jamia/ocae182
110. Leveraging large-scale biobank EHRs to enhance pharmacogenetics of cardiometabolic disease medications.. Nature communications 2025. https://doi.org/10.1038/s41467-025-58152-3
111. Sex shapes plasma molecular signatures of dementia risk across APOE ε4 strata.  . https://doi.org/10.64898/2026.11.02.26366836
112. Deep phenotyping of heart failure with preserved ejection fraction through multi-omics integration.. European journal of heart failure 2025. https://doi.org/10.1002/ejhf.70041
113. EHRMENEIA: A Benchmark for Foundation Models on Longitudinal Electronic Health Records.  . https://doi.org/10.64898/2026.11.27.769542
114. Bayesian Cox regression for large-scale inference with applications to electronic health records. Annals of Applied Statistics 2021. https://doi.org/10.1214/22-aoas1658
115. From data to knowledge: artificial intelligence methods for studying comorbidity in electronic health records. The European Physical Journal Special Topics 2026. https://doi.org/10.1140/epjs/s11734-026-02571-w
116. Genetically supported targets and drug repurposing for brain aging: A systematic study in the UK Biobank.. Science advances 2025. https://doi.org/10.1126/sciadv.adr3757
117. Polygenic Prediction of Peripheral Artery Disease and Major Adverse Limb Events.. JAMA cardiology 2025. https://doi.org/10.1001/jamacardio.2025.1182
118. An atlas of polygenic risk score associations to highlight putative causal relationships across the human phenome. bioRxiv 2018. https://doi.org/10.7554/eLife.43657
119. Phenome-wide association studies across large population cohorts support drug target validation. Nature Communications 2018. https://doi.org/10.1038/s41467-018-06540-3
120. Exome sequencing and characterization of 49,960 individuals in the UK Biobank. Nature 2020. https://doi.org/10.1038/s41586-020-2853-0
121. Advancing human genetics research and drug discovery through exome sequencing of the UK Biobank. Nature Genetics 2021. https://doi.org/10.1038/s41588-021-00885-0
122. Components of genetic associations across 2,138 phenotypes in the UK Biobank highlight adipocyte biology. Nature Communications 2019. https://doi.org/10.1038/s41467-019-11953-9
123. A fast and scalable framework for large-scale and ultrahigh-dimensional sparse regression with application to the UK Biobank. bioRxiv 2019. https://doi.org/10.1371/journal.pgen.1009141
124. GWAS of extended prescription analgesic use identifies genetic loci in chronic pain.. Nature communications 2026. https://doi.org/10.1038/s41467-026-71434-8
125. A proteome atlas of structural variation and VNTR effects on complex traits and diseases.  . https://doi.org/10.64898/2026.09.26.26364064
126. Imputation of fluid intelligence scores reduces ascertainment bias and increases power for analyses of common and rare variants.. Nature genetics . https://doi.org/10.1038/s41588-026-02787-5
127. Decomposing polygenic risk of coronary artery disease into distinct biological processes.  . https://doi.org/10.64898/2026.10.08.26365088
128. fastGxE is a powerful method for uncovering genotype-environment interactions in biobanks.. Nature genetics . https://doi.org/10.1038/s41588-026-02806-5
129. A family-aware All of Us benchmark for polygenic prediction and genomic machine learning.  . https://doi.org/10.64898/2026.10.22.26366229
130. Multi-omics in the All Of Us Research Program expands mapping genetic mechanisms in health and disease.  . https://doi.org/10.64898/2026.10.29.26366507
131. Prospective multi-omic profiling identifies predictive and genetically supported molecular determinants of incident epilepsy.  . https://doi.org/10.64898/2026.11.18.26364966
132. Unsupervised ECG-derived electrical phenotypes reveal distinct physiological states, genetic profiles and cardiovascular risk trajectories.  . https://doi.org/10.64898/2026.12.04.26369368
