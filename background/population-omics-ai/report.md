# 人群健康与多组学 AI · 方向背景报告

证据 134 篇 · 覆盖度 0.85 · 第 20 轮 · 更新 2026-12-20

## 本次变更

- 新增 [13] The architecture of plasma proteomic information about future disease
- 新增 [64] Population genomics of four-dimensional cardiac motion reveals non-myocyte regulatory programmes.

## 摘要（TL;DR）

- 生成式疾病轨迹模型把纵向 EHR 当作可生成事件序列，Delphi-2M 覆盖 1000+ ICD-10 病种并在 UK Biobank 训练、丹麦登记验证 [1]。
- Foresight 利用约 80% 的自由文本在三家医院预测 18 类 SNOMED 概念，但作者明确其当前形式不宜直接用于临床决策支持 [2]。
- ALADYNOULLI 以贝叶斯概率混合联合建模纵向诊断、年龄与多基因风险，在 n>683,000、随访 52 年、348 种疾病上识别 21 个可复制特征 [3]。
- Foresight-England 声称是首个国家级 EHR 生成式基础模型（243-million-parameter Transformer，约 6100 万人数据），但因 NHS England 暂停数据访问而定量结果不可用 [4]。
- NOAH 基于 MIMIC 家族 559M 事件、299,000 患者训练时间感知生成式 Transformer，支持零样本分类与反事实干预模拟，但外部泛化仍待验证 [5]。
- LifeLong Digital Twin 报告疾病识别 F1 从 0.422 升至 0.504（Context）与 0.515（Harness），但缺乏配对不确定性、疾病支持计数和组件消融，未确立统计显著性 [6]。
- 连续时间多变量 Hawkes 过程在丹麦 503,392 人、841 对疾病中发现 695 条有向边（密度 82.6%），作者强调这是观察性登记数据上的 Granger 因果而非机制因果 [7]。
- EHR-MPC 将脓毒症治疗优化转化为推理时控制问题，在 Mass General Brigham 8 家医院 ICU 队列上离线策略性能与强化学习基线相当，但依赖离线数据、仿真评估可能与真实临床有差距 [8]。
- 总体看，生成式模型的可复现性与统计严谨性参差不齐，且外部验证普遍薄弱，多数工作仅在单一或少数队列验证，跨人群泛化仍是共同短板。
- 基因组基础模型在 27 个 UK Biobank 性状上并未超越标准功能注释 baselineLD，AlphaGenome 与 Borzoi 的中位增益分别为 1.8%、3.8%，低于 baselineLD 的 5.1% [9]。

## 1 背景与定义

多组学与遗传整合的核心问题，是如何把遗传变异、分子表型与临床结局放进同一个可解释的框架。**pQTL 图谱**是这一框架的中间层：UK Biobank Pharma Proteomics Project 在 **54,219** 人中检测 **2,923** 种蛋白，发现 **14,287** 个主要遗传关联，其中 **81%** 为既往未报道 [10]；罕见编码变异分析在 **49,736** 人中发现 **5,433** 个罕见基因型-蛋白关联，**81%** 为既往 GWAS 未检出 [11]。基于 **53,026** 人、**2,920** 种蛋白的图谱进一步报告 **168,100** 个蛋白-疾病关联，**183** 种疾病判别 AUC 超过 **0.80**，并通过 pQTL 确定 **474** 个因果蛋白 [12]。这些结果说明，**蛋白组既是遗传效应的读出，也是疾病风险的预测层**，但两者并不等价：方差组分分析显示校正临床协变量后蛋白组解释未来 **10** 年 **125** 种新发疾病易感方差的 **22±0.7%** [13]，而对 **94** 种高遗传度蛋白做遗传校正后 **88%** 的显著蛋白-疾病对关联更强、所需样本量中位减少 **30%** [14]。**是否去除蛋白信号中的遗传成分、如何去除，会实质改变其作为生物标志物的效用**，这是该方向尚未形成共识的方法学分歧。

蛋白组遗传架构的解析正从加性常见变异向非加性、结构变异与上位效应延伸。正交等位基因重编码框架在最多 **399,943** 名 UK Biobank 个体、**2,906** 种蛋白中发现约三分之一同源基因-蛋白关系呈非线性剂量效应，且在 Hardy-Weinberg 偏离下保持校准（λGC=**0.94**），而标准重编码出现膨胀（λGC=**78.3**）[15]；长读长参考面板插补的 **54,578** 个结构变异和 **15,826** 个 VNTR 在 **54,306** 人中共同解释蛋白丰度遗传力约 **8.0%** [16]；另有研究识别出以 **ABO** 为中心的稳健 cis-by-trans 上位效应网络 [17]。跨祖源比较则揭示共享与分化并存：ARIC 与 AASK 中 **4,657** 种蛋白的 cis-pQTL 在欧裔识别 **2,004** 种、非裔 **1,618** 种 [18]；All of Us 的 e/s/pQTL 分析检出 **182,246** 个 QTL，**59.4%** 精细定位到单一因果变异，罕见变异效应更易受祖源限制 [19]；性别维度上 **69.1%** 蛋白水平存在性别差异，但遗传效应跨性别高度相似，仅 **103** 个性别差异 pQTL [20]。**仅用加性常见变异模型刻画蛋白组遗传度会遗漏相当部分信号，而祖源与性别分层又使“通用 pQTL 图谱”的假设受到挑战**。

代谢组与常规临床生物标志物提供了另一条整合路径，其优势在于可测性与跨队列可重复性。UK Biobank **118,461** 人的 **249** 项 NMR 指标与 **700** 多种疾病的关联图谱在 THL Biobank 三万余人中重复验证 [21]；三国生物库 **700,217** 人的 NMR 代谢组评分针对 **12** 种高 DALY 疾病训练 Cox 模型，多数纳入超过半数 **36** 个代谢标志物，并与 PGS 及临床评分比较 [22]；**35** 项血尿实验室指标在 **363,228** 人中识别 **5,794** 个独立位点和 **51** 个因果关系 [23]。面向预测的表示学习方法则试图从稀疏常规数据重建高维组学：PULSE 从稀疏血检生成代谢组与蛋白质组谱，生成蛋白质组对 **6** 种常见病 AUC 达 **0.72–0.83**，接近真实蛋白质组 [24]；MILTON 用常规生物标志物、血浆蛋白和定量性状预测 **3,213** 种疾病，在对照中识别隐性病例并扩充病例队列 [25]。**这些工作把“可负担的分子层”接入遗传框架，但代谢组与蛋白组的整合多停留在关联层面，尚未形成统一的因果或预测模型**。

多基因风险评分的构建与评估方法本身构成独立的方法学脉络。GBMI 在 **9** 个生物样本库、**14** 个疾病终点中比较 P+T 与 PRS-CS，发现 PRS-CS 总体更优，且欧洲 LD 面板预测精度相当或更高 [26]；All of Us **245,388** 例全基因组序列与 UK Biobank 联合开发 **32** 个性状的多血统 PRS，发现增加多样性提升部分性状精度，但最大化样本量并非普遍最优 [27]；台湾精准医学计划 **463,447** 名汉族人的全表型 GWAS 与 PRS 建模报告汉族特异 PRS 优于欧洲为主模型 [28]。方法层面，仅用 GWAS 汇总统计的正则化集成 PRS 在人群内及跨人群均优于现有方法 [29]。然而临床可用性受个体一致性挑战：在 All of Us、Penn Medicine 与 UCLA 生物库 **171,095** 人中比较 **48** 个冠心病 PRS，**群体水平表现相似的评分在个体层面一致性差** [30]。表型定义同样影响发现：基于处方镇痛药（≥**90** 天）定义慢性疼痛的 GWAS 识别 **140** 个关联，其中 **78** 个为新发现 [31]；对流体智力做表型填充使样本量从约 **27** 万增至超 **45.5** 万，独立显著常见 SNP 关联从 **390** 增至 **550** [32]。**PRS 的瓶颈已从“能否构建”转向“个体层面是否可信、表型定义是否稳健”**。

外显子与罕见变异资源、统计方法与表型尺度问题共同制约整合结论的可靠性。UK Biobank **454,787** 人全外显子测序在 **3,994** 个表型中发现 **8,865** 个显著关联，**91%** 不能由常见变异 LD 解释 [33]；**394,841** 名欧洲裔外显子覆盖 **4,529** 个表型 [34]；FinnGen **176,899** 名芬兰人的 **44,370** 个编码变异在 **2,444** 种疾病表型上做加性与隐性扫描，显示纯合子富集可提升隐性致病变异检出 [35]。统计方法上，BOLT-LMM 在 UK Biobank **459K** 欧洲样本上保留相关个体，**23** 个性状独立位点从 **5,839** 增至 **10,759**（**+84%**）[36]；SPA_GRM 针对纵向性状控制亲缘关系，在 **79** 个纵向性状中识别 **7,463** 个遗传位点 [37]。表型尺度方面，幂变换可解释 **45%** 的多基因评分 G×E 信号 [38]；SIQReg 在 **25** 个 UK Biobank 复杂性状中 **24** 个拒绝默认尺度 [39]。**部分被解读为交互或非加性的信号可能源于尺度选择，这直接影响多组学整合中“遗传 vs 环境”贡献的估计**。

多组学整合的疾病应用已覆盖心血管、神经与衰老领域，但环境与遗传的相对贡献仍是争议焦点。心血管方向，**999** 种血浆蛋白评分在 UK Biobank **50,673** 人中构建并在 PURE **9,358** 人中验证，进一步整合 **2,279** 个多基因评分和 **479** 个 DNA 甲基化评分形成 **4** 种 MEGASCORE [40]；神经方向，UK Biobank **5.3** 万参与者中 **116** 种蛋白与新发癫痫相关，以 NEFL（HR=**2.03**）和 GDF15（HR=**1.73**）为首 [41]；脑老化方向，深度学习估计的脑龄差 GWAS 发现 **2** 个新位点和 **7** 个已知位点，整合 MR 与共定位优先 **7** 个可成药基因 [42]。环境暴露方面，UK Biobank **492,567** 人的暴露组全关联与 **45,441** 人蛋白组衰老时钟分析识别 **25** 个独立暴露，报告环境暴露对死亡与 **25** 种年龄相关病的解释度常高于基因组 [43]；而 All of Us **10,043** 人 **5,416** 种蛋白与 **100** 多种环境暴露的关联显示蛋白暴露特征在不同人群和社会经济阶层间基本一致，仅 **<1%** 蛋白存在显著跨人群异质性 [44]。**两项研究分别强调暴露组的贡献量级与跨人群可迁移性，但均基于观察性设计，残余混杂与暴露测量误差难以排除**。

评估规范与资源共享是上述工作能否比较的前提。家族感知的 All of Us v9 基准将整个家族组分固定分配到发现、校准和测试集，以消除亲属数据泄漏 [45]；公开资源方面，GeneATLAS 汇总 **452,264** 名欧洲裔参与者 **118** 个连续和 **660** 个二分类性状的 **9,113,133** 个变异关联 [46]；跨祖源 GWAS 荟萃覆盖 **7,271** 个表型，新发现 **14,676** 个仅欧洲祖源分析未检出的位点 [47]；GBMI 联合 **23** 个生物样本库、**220** 万人对 **14** 个疾病终点做荟萃 [48]。**祖源代表性不均、表型定义与尺度不统一，仍是跨研究结论可比性的主要制约**，这也解释了为何同一蛋白或代谢物标志物在不同队列中的效应量难以直接对照。

## 2 方法学


### 2.1 生成式疾病轨迹模型

生成式疾病轨迹模型的核心思路，是把纵向电子健康记录（EHR）当作可生成的事件序列来建模，从而预测个体未来的疾病与健康状态。**Delphi-2M** 将 GPT 架构改造为可处理疾病进展与竞争风险的生成模型，在 UK Biobank 训练、丹麦登记验证，词汇覆盖 **1000+ ICD-10 病种**及性别、BMI、吸烟、饮酒和死亡，可同时预测多种疾病的未来发生率并模拟终身轨迹 [1]。**Foresight** 则强调自由文本的价值，利用结构化数据及占约 **80%** 的自由文本，在三家医院数据上预测 **18 类 SNOMED 概念**，支持跨日/周/月的时间分辨率与死亡前全程模拟，但作者明确其当前形式不宜直接用于临床决策支持 [2]。与之相对，**ALADYNOULLI** 走贝叶斯生成路线，以概率混合而非混合概率的形式联合建模纵向诊断、年龄与多基因风险，在三个生物库 **n>683,000**、随访 **52 年**、**348 种疾病**上识别 **21 个可复制特征**，跨队列组成保留中位 **80%**，并基于特征做 GWAS 发现 **151 个全基因组显著位点** [3]。这些工作共享“生成式序列建模”的骨架，但在是否纳入遗传信息、是否利用自由文本、以及输出是概率分布还是隐特征上存在明显分歧。

规模扩展与多模态整合是另一条主线。**Foresight-England** 声称是首个国家级 EHR 生成式基础模型，采用 **243-million-parameter** Transformer 解码器，在约 **6100 万人**去标识化纵向 EHR（训练 5490 万、评估 610 万）上从头训练，整合初级/二级医疗、死亡登记与 COVID-19 数据；但因 NHS England 暂停数据访问，定量结果不可用，文中表格与图均为占位符，仅作为方法学模板 [4]。**NOAH** 则针对现有多为判别式、模态受限、封闭词表的问题，提出时间感知、任务无关的生成式 Transformer，以双向时间整合和变分隐空间原生处理图像、时序、分类与文本，基于 MIMIC 家族 **559M 事件、299,000 患者**训练，支持自回归预测、零样本分类与反事实干预模拟，但外部泛化仍待验证 [5]。**GenEHR** 同样以自回归生成学习诊断、用药、检验值和操作等多模态病史并显式建模就诊间隔，将通用表征与参数高效有监督适配结合，用于 **17 种癌症**风险分层并在五个大型 EHR 队列验证 [49]。**LifeLong Digital Twin** 提出将 Life Events 组织为每日 Health States 并累积为 Lifelong Health Context 的统一范式，配套 Agent Harness 整合文本之外的多模态证据，在 **25 个疾病终点、3 类任务**上评估 **4 个语言模型**，报告疾病识别 F1 从 **0.422** 升至 **0.504**（Context）与 **0.515**（Harness），相对增益 **19.4%** 与 **22.0%**，五年 C 微 F1 从 **0.481** 升至 **0.559** 与 **0.569**；但该工作缺乏配对不确定性、疾病支持计数和组件消融，未确立统计显著性 [6]。可见，规模与模态的扩张伴随可复现性与统计严谨性的代价，国家级模型因数据访问受限而无法给出定量结论，是这一路线最直接的现实约束。

在生成式框架之外，一批工作把轨迹建模用于分型与风险分层，与生成式模型形成方法上的对照。**VaDeSC-EHR** 用 Transformer 变分自编码器结合 Weibull 混合生存分布，将风险建模与聚类直接整合，相比先聚类或先分层的方法能识别兼具不同诊断轨迹和时间-事件特征的患者亚群，但受 EHR 异质与缺失、聚类数需预设、外部验证有限等限制 [50]。针对神经退行性疾病，一项工作将诊断前时间戳 EHR 按就诊、年龄和日历年标记化，用 Transformer 生成患者嵌入再以 K-means 聚类，在 CPRD Aurum 与 UK Biobank 逾 **100,000 患者**上为 AD 和 PD 各识别 **五个可复制亚型**，5 年随访显示亚型间死亡与住院预后差异并与基因型关联，但外部验证仅限 UK Biobank、生物学机制仍需验证 [51]。**MiGHT-EHR** 以归一化 PMI 构建异质时序图，用带时序注意力的图 Transformer 自监督预训练并双平衡多任务学习，在 MIMIC-III/IV 四任务上平均超越 SOTA，死亡率与再入院提升尤为显著，表征按结局聚类且医学概念可线性恢复，但仅用 MIMIC 两个数据集、未提外部验证 [52]。这些方法多输出离散亚型或任务分数，而非可采样的未来轨迹，与生成式路线在“预测什么”上形成分工。

轨迹特征与疾病间方向性关系提供了另一类可解释证据。基于 All of Us **297,861 人**（**11.1%** 病例）的研究提取 **12 项生物标志物**三年轨迹特征（斜率、变异性、delta、均值），用 LightGBM 预测临床前功能衰退，轨迹模型 AUROC **0.797** 显著优于静态汇总 **0.755**（P<0.001），匹配分析 **0.727 vs 0.680**，并可提前 **3-12 月**持续预测（AUROC **0.768-0.740**），但仅用常规实验室数据、缺乏外部队列验证 [53]。在心血管代谢领域，连续时间多变量 Hawkes 过程对丹麦 **503,392 名** 40-80 岁、至少三次事件者的疾病史建模，在 **841 对**疾病中发现 **695 条有向边**（密度 **82.6%**），最强边为扩张型心肌病→心衰（强度 **1.58**），CKD 分期呈 **48-72 月**双峰激发，并在 **1,141,292 人**扩展队列加入 **38 项**风险因素重复、以 UK Biobank **75,176 人**外部重复；作者强调这是观察性登记数据上的 Granger 因果而非机制因果 [7]。这类工作不生成未来序列，而是刻画轨迹统计量与事件间时序方向，为生成式模型提供可解释的中间层证据。

生成式轨迹模型正被推进到干预与治疗优化场景。**EHR-MPC** 将脓毒症治疗优化转化为推理时控制问题：训练生成式 EHR 患者数字孪生预测干预下临床轨迹，再用模型预测控制在推理时规划治疗，在 Mass General Brigham **8 家医院** ICU 脓毒症队列上离线策略性能与强化学习基线相当、模拟性能更优，但依赖离线数据、仿真评估可能与真实临床有差距 [8]。这一方向把生成模型从“预测自然史”推向“反事实干预模拟”，与 NOAH 的反事实干预模拟能力相呼应，但两者都面临仿真与真实临床之间差距的检验。总体看，证据在两点上尚未收敛：一是生成式模型的可复现性与统计严谨性参差不齐，国家级模型因数据访问暂停而无定量结果、部分范式缺乏显著性检验；二是外部验证普遍薄弱，多数工作仅在单一或少数队列验证，跨人群泛化仍是共同短板。

### 2.2 多组学与遗传整合

多组学与遗传整合的第一类工作是把血浆蛋白组作为遗传变异与疾病之间的中间层。UK Biobank Pharma Proteomics Project 在 **54,219** 名参与者中检测 **2,923** 种蛋白，发现 **14,287** 个主要遗传关联，其中 **81%** 为既往未报道，并精细映射出 **29,420** 个独立信号 [10]。同一队列的罕见编码变异分析在 **49,736** 人中发现 **5,433** 个罕见基因型-蛋白关联（**81%** 为既往 GWAS 未检出）和 **1,962** 个基因水平关联，蛋白截断变异信号 **99.4%** 与蛋白降低相关 [11]。这些结果说明常见与罕见变异对蛋白丰度的调控谱系并不重合，也提示 pQTL 资源可同时服务于机制解释与靶点发现。

蛋白组关联图谱的规模进一步扩展。基于 **53,026** 人、**2,920** 种血浆蛋白的图谱报告了 **168,100** 个蛋白-疾病关联和 **554,488** 个蛋白-性状关联，**183** 种疾病的判别 AUC 超过 **0.80**，并通过 pQTL 确定 **474** 个因果蛋白 [12]。在预测层面，方差组分框架显示校正临床协变量后蛋白组变异解释未来 **10** 年 **125** 种新发疾病易感方差的 **22±0.7%**，且可提前数年预测 [13]；对 **94** 种高遗传度蛋白做遗传校正后，**88%** 的显著蛋白-疾病对关联更强，所需样本量中位减少 **30%** [14]。这两项工作从不同角度指出，蛋白信号中混有遗传成分，是否去除、如何去除会改变其作为生物标志物的效用。

蛋白组遗传架构的解析也在向非加性、结构变异和上位效应延伸。正交等位基因重编码框架在最多 **399,943** 名 UK Biobank 个体、**2,906** 种血浆蛋白和 **55** 个数量性状中发现约三分之一同源基因-蛋白关系呈非线性剂量效应，且该方法在 Hardy-Weinberg 偏离下保持校准（λGC=**0.94**），而标准重编码出现膨胀（λGC=**78.3**）[15]。长读长参考面板插补的 **54,578** 个结构变异和 **15,826** 个 VNTR 在 **54,306** 人中共同解释蛋白丰度遗传力约 **8.0%**，鉴定出 **8,065** 个 SV-蛋白和 **4,101** 个 VNTR-蛋白独立关联 [16]。另有研究聚焦蛋白水平互作，识别出以 **ABO** 为中心的稳健 cis-by-trans 上位效应网络 [17]。这些证据共同表明，仅用加性常见变异模型刻画蛋白组遗传度会遗漏相当部分信号。

跨祖源比较揭示了蛋白组遗传调控的共享与分化。ARIC 与 AASK 中 **4,657** 种蛋白的 cis-pQTL 分析在欧裔中识别 **2,004** 种、非裔中 **1,618** 种有关联的蛋白，多数重叠但存在人群特异位点，非裔样本可缩小可信集 [18]。MHC 区多祖先 pQTL 映射在 **2,920** 种蛋白中鉴定出 **13** 个 cis 和 **606** 个 trans 关联，多数跨祖先一致，同时发现东亚人群中 **EDAR** 的祖先富集关联 [54]。All of Us 的 e/s/pQTL 分析检出 **182,246** 个 QTL，其中 **54,255** 个精细定位到罕见变异，**59.4%**（**32,235** 个）解析为单一因果变异，罕见变异效应更易受祖源限制并富集于已知孟德尔疾病基因（OR=**1.4**）和获批药物靶点 [19]。性别维度上，整合 Fenland 与 UK Biobank 的 **5,823** 种蛋白分析显示 **69.1%** 蛋白水平存在性别差异，但遗传效应跨性别高度相似，仅 **103** 个性别差异 pQTL [20]。

代谢组与临床生物标志物提供了另一条整合路径。UK Biobank **118,461** 人的 **249** 项 NMR 指标与 **700** 多种疾病的患病、发病和死亡关联图谱在 THL Biobank 三万余人中重复验证 [21]；三国生物库 **700,217** 人的 NMR 代谢组评分针对 **12** 种高 DALY 疾病训练 Cox 模型，多数纳入超过半数 **36** 个代谢标志物，并与 PGS 及临床评分比较 [22]。**35** 项血尿实验室指标在 **363,228** 人中识别 **5,794** 个独立位点和 **51** 个因果关系，多 PRS 模型在 FinnGen 中改善慢性肾病、2 型糖尿病、痛风和酒精性肝硬化的风险分层 [23]。这些工作把常规可测分子纳入遗传框架，但代谢组与蛋白组的整合仍多停留在关联层面。

多基因风险评分的构建与评估方法本身也在快速演化。GBMI 在 **9** 个生物样本库、**14** 个疾病终点中比较 P+T 与 PRS-CS，发现 PRS-CS 总体更优，且欧洲 LD 面板预测精度相当或更高，原因在于参与者仍以欧洲祖源为主 [26]。All of Us **245,388** 例全基因组序列与 UK Biobank 联合开发 **32** 个性状的多血统 PRS，发现增加多样性提升部分性状精度，但最大化样本量并非普遍最优，多血统训练可减缓随血统分歧的精度衰减 [27]。台湾精准医学计划 **463,447** 名汉族人的全表型 GWAS 与 PRS 建模在 TWB、UKB、All of Us 验证，报告汉族特异 PRS 优于欧洲为主模型 [28]。方法层面，仅用 GWAS 汇总统计的正则化集成 PRS 在人群内及跨人群均优于现有方法 [29]，预训练 PRS 的自适应提升框架在模拟中普遍优于基线并控制错误发现率 [55]。

PRS 的临床可用性受到个体一致性与表型定义的挑战。在 All of Us、Penn Medicine 与 UCLA 生物库 **171,095** 人中比较 **48** 个冠心病 PRS，发现群体水平表现相似的评分在个体层面一致性差 [30]。将冠心病多基因风险分解为 **8** 个生物学过程组分并构建过程特异性评分，可捕捉传统风险因素之外的生物学特征 [56]；外周动脉疾病的多祖源整合评分 PRS-PAD 在 UKB、All of Us 和 MGBB 三个队列中与疾病及主要肢体不良事件风险显著相关 [57]。表型定义同样影响发现：基于处方镇痛药（≥**90** 天）定义慢性疼痛的 GWAS 荟萃分析识别 **140** 个关联，其中 **78** 个为新发现 [31]；对流体智力做表型填充使样本量从约 **27** 万增至超 **45.5** 万，独立显著常见 SNP 关联从 **390** 增至 **550**，罕见变异分析鉴定 **26** 个显著基因 [32]。

外显子与罕见变异资源构成了遗传整合的另一支柱。UK Biobank **454,787** 人全外显子测序在 **3,994** 个健康表型中发现 **8,865** 个显著关联，涉及 **564** 个基因，**91%** 不能由常见变异 LD 解释，**81%** 可复制 [33]；**281,104** 人外显子对 **17,361** 个二分类和 **1,419** 个定量表型的分析识别 **632** 个显著 ExWAS 变异，并刻画 PTV 携带谱 [58]；**394,841** 名欧洲裔外显子覆盖 **4,529** 个表型，测试 **8,074,878** 个单变异和 **75,767** 个基因-注释组 [34]。FinnGen **176,899** 名芬兰人的 **44,370** 个编码变异在 **2,444** 种疾病表型上做加性与隐性扫描，显示纯合子富集可提升隐性致病变异检出，且同一变异在杂合与纯合状态下可呈现不同表型 [35]。KASM 用 **35** 个蛋白结构与功能注释构建核函数，在 UK Biobank 与 All of Us 共 **786,871** 人外显子、**26** 个复杂性状上解释编码变异异质效应 [59]。这些研究普遍受限于欧洲裔为主与非编码区未覆盖。

统计方法与表型尺度问题直接影响整合结论的可靠性。BOLT-LMM 在 UK Biobank **459K** 欧洲样本上保留相关个体，身高等效 **650K** 样本，**23** 个性状独立位点从 **5,839** 增至 **10,759**（**+84%**）[36]；SPA_GRM 针对纵向性状控制亲缘关系，在 **79** 个纵向性状中识别 **7,463** 个遗传位点 [37]。表型尺度方面，幂变换可解释 **45%** 的多基因评分 G×E 信号，身高上的 G×性别效应随对数尺度消失，而睾酮在对数尺度揭示女性特异性效应 [38]；SIQReg 在 **25** 个 UK Biobank 复杂性状中 **24** 个拒绝默认尺度，消除含 **97%** 方差数量性状位点的非加性信号 [39]。fastGxE 报告在大型生物样本库中实现 **32.98** 倍以上速度提升 [60]。这些结果提示，部分被解读为交互或非加性的信号可能源于尺度选择。

多组学整合的疾病应用已覆盖心血管、神经与衰老等领域。心血管方向，**999** 种血浆蛋白评分在 UK Biobank **50,673** 人中构建并在 PURE **9,358** 人中验证，进一步整合 **2,279** 个多基因评分和 **479** 个 DNA 甲基化评分形成 **4** 种 MEGASCORE [40]；中国 **4,000** 名成人联合 Olink 与 SomaScan 测逾 **9,500** 种蛋白，识别 **23** 个心肌梗死标志物并在 **37,187** 名欧洲人中外部验证 [61]。神经方向，UK Biobank **5.3** 万参与者中 **116** 种蛋白与新发癫痫相关，以 NEFL（HR=**2.03**）和 GDF15（HR=**1.73**）为首 [41]；谵妄研究整合 **52,936** 人 **2,911** 种蛋白的机器学习预测、两样本孟德尔随机化与跨物种蛋白组，识别 **1,470** 个血浆蛋白标志物 [62]；APOE4 与痴呆的中介分析整合神经影像 **58,876** 人、蛋白组 **51,623** 人和代谢组 **267,627** 人，区分共享与疾病特异中介通路 [63]。脑老化方向，深度学习估计的脑龄差 GWAS 发现 **2** 个新位点和 **7** 个已知位点，整合 MR 与共定位优先 **7** 个可成药基因 [42]。

环境暴露与遗传架构的相对贡献是整合分析中争议较集中的问题。UK Biobank **492,567** 人的暴露组全关联与 **45,441** 人蛋白组衰老时钟分析识别 **25** 个独立暴露，报告环境暴露对死亡与 **25** 种年龄相关病的解释度常高于基因组 [43]。All of Us **10,043** 人 **5,416** 种蛋白与 **100** 多种环境暴露的关联显示蛋白暴露特征在不同人群和社会经济阶层间基本一致，仅 **<1%** 蛋白存在显著跨人群异质性，BMI 为例外 [44]。这两项研究对暴露组效应的稳健性给出不同侧重，前者强调其相对遗传的贡献量级，后者强调跨人群可迁移性，但均基于观察性设计，残余混杂与暴露测量误差难以排除。

多组学整合还延伸到影像、心电与克隆性造血等表型层。四维心脏影像的无监督深度学习表征在 **78,113** 名成人中发现 **39** 个遗传位点，其中三分之二未被传统影像指标检出 [64]；静息 12 导联 ECG 提取 **277** 个特征并在 **67,434** 名无现患心血管病者中聚类识别电表型 [65]。克隆性造血的跨队列比较显示墨西哥城前瞻队列 **136,401** 人与 UK Biobank **416,118** 人之间存在显著差异（调整 OR=**0.59**），且频率与欧洲祖源比例正相关 [66]。APOE 等位基因在 All of Us **367,757** 人六个祖源群体中测试 **2,632** 个表型，识别 **27** 个相关表型，其中 **9** 个具祖源特异性 [67]。这些工作把遗传关联的载体从分子扩展到影像与体细胞突变，但多数仍缺乏外部功能验证。

面向预测的多模态与表示学习方法是较新的一支。PULSE 纵向自监督框架从稀疏常规血检生成代谢组和蛋白质组谱，生成代谢组优于所有基准方法，生成蛋白质组对 **6** 种常见病 AUC 达 **0.72–0.83**，接近真实蛋白质组 [24]。SNPBERT 基于 UK Biobank **485,923** 人基因型做掩码 rsID 自监督预训练，验证 MLM 损失 **0.435**、掩码 token 准确率 **78.5%**，嵌入可恢复人群结构并与 PCA 相当 [68]。MILTON 用常规临床生物标志物、血浆蛋白和定量性状预测 **3,213** 种疾病，在对照中识别隐性病例并扩充病例队列，扩充后 PheWAS 发现多个基线未显著的新基因-表型关联 [25]。不过，基因组基础模型在 **27** 个 UK Biobank 性状上并未超越标准功能注释 baselineLD，AlphaGenome 与 Borzoi 的中位增益分别为 **1.8%**、**3.8%**，低于 baselineLD 的 **5.1%**，GPN-Star 甚至减少位点发现 [9]，提示表示学习的收益需与成熟注释基线严格对照。

评估规范与资源共享是上述工作能否比较的前提。家族感知的 All of Us v9 基准将整个家族组分固定分配到发现、校准和测试集，并区分仅用 AoU 发现数据与使用外部 GWAS 汇总统计的模型，以消除亲属数据泄漏 [45]。公开资源方面，GeneATLAS 汇总 **452,264** 名欧洲裔参与者 **118** 个连续和 **660** 个二分类性状的 **9,113,133** 个变异关联 [46]；跨祖源 GWAS 荟萃覆盖 **7,271** 个表型，新发现 **14,676** 个仅欧洲祖源分析未检出的位点 [47]；GBMI 联合 **23** 个生物样本库、**220** 万人对 **14** 个疾病终点做荟萃 [48]。这些资源与基准共同构成多组学遗传整合的基础设施，但其祖源代表性不均、表型定义与尺度不统一，仍是跨研究结论可比性的主要制约。

### 2.3 医学 / EHR 基础模型

早期工作把结构化 EHR 当作医学概念序列，用 Transformer 学习患者表示。BEHRT 将就诊位置、年龄与事件顺序纳入建模，用于未来诊断预测，在多项任务中优于 Deepr、RNN、LSTM 和 RETAIN 等基线 [69]。Med-BERT 进一步把 BERT 式自监督预训练迁移到 ICD 诊断序列，先在大规模数据上预训练再针对糖尿病、心衰等任务微调，与 BEHRT、G-BERT 及任务内训练模型比较，显示**预训练在标注样本有限时提升预测性能** [70]。两者的共同局限是仅依赖诊断码、跨机构泛化未充分验证 [69][70]。

针对跨系统迁移，GRASP 用大语言模型把医学编码映射到共享语义空间，再结合 transformer 预测 21 种疾病和全因死亡，在 UKB 391921、FinnGen 253991、Mount Sinai 386755 人数据上评估，**平均 ΔC-index 较语言无关模型在芬兰高 88%、美国高 47%**，且 62% 疾病与多基因风险评分的相关性显著更高 [71]。SurvivEHR 则转向时间事件建模，基于英国初级保健 2300 万患者、76 亿编码事件，以**竞争风险时间事件预训练目标**学习患者轨迹，在多任务上超越基准生存模型并支持低资源微调，但外部多国泛化未验证 [72]。这两项工作分别从语义对齐和生存目标扩展了基础模型的适用范围，但证据均限于各自队列，尚不能直接比较优劣。

另有工作把基础模型能力延伸到非结构化文本、交互式查询与多模态整合。芬兰研究整合诊断码、实验室检查与深度学习 NLP 从自由文本提取的条目，构建 **53 项电子衰弱指数**，将风险预测扩展至全衰弱谱系及 35-103 岁全年龄段，但为单地区回顾性数据 [73]。EHRAgent 让 LLM 智能体自主生成并执行代码以完成多表 EHR 推理，在三个真实数据集上**成功率超最强基线 29.6%**，少样本即可处理复杂临床任务，但依赖代码执行反馈迭代 [74]。PM1 在 UK Biobank 337,129 人上融合遗传、临床与影像数据，采用模态专属编码器加共享 Transformer 的中间融合，其缺失不变对比目标使青光眼线性探针 MAE 较无对比学习降 13.16%、较传统对比学习降 5.29%，但存在模态不平衡与分布偏移风险 [75]。

### 2.4 组学衰老时钟与纵向多组学动态

纵向多组学衰老研究的核心进展在于从单时点横断面时钟转向对个体轨迹的刻画。对 **335 名女性 8 年**全血样本的纵向分析显示，**5,061 个基因和 181 个代谢物**水平随时间变化，且个体轨迹常偏离群体水平趋势，这些纵向可变基因具有细胞类型特异性并富集于心血管代谢和神经退行性疾病相关通路 [76]。该研究同时指出轨迹受遗传、昼夜节律、季节和污染物影响，但样本量小、仅含女性，代表性有限 [76]。在蛋白组层面，基于 ARIC 三次访视数据构建的纵向蛋白衰老指数 **LPAI** 用 FPCA 提取纵向成分、Cox 弹性网训练，并在 MESA 验证，可同时捕捉衰老累积负担与变化速度，较单时点蛋白时钟提供额外预测信息 [77]；其局限在于训练与验证队列有限、蛋白平台差异及随访间隔较长 [77]。这两项工作共同表明，纵向设计能揭示横断面时钟无法反映的动态信息，但队列规模和随访间隔仍是共同约束。

在时钟构建的标签与维度上，不同工作存在明显分歧。基于 **36 项常规临床指标**的生理衰老指数 PAI 用限制立方样条 Cox 捕捉生物标志物与死亡的 U 型关系，在 DFTJ 中国老年队列训练并在 UK Biobank 验证，预测死亡、心血管病及 9 种慢性病风险 [78]，但其训练主要来自中国老年人，外推受限且临床指标可受药物影响 [78]。与之相对，对 UK Biobank **409,206 名参与者 14 个器官**整合 NMR 代谢组、Olink 蛋白组和临床表型构建的多组学器官时钟发现，**年龄加速与死亡风险是器官生物学的不同维度**，具有可分离的表型、分子和遗传结构 [79]。这一结果提示以年龄为标签的时钟与以死亡为终点的预测模型未必等价，也呼应了 PAI 强调非线性效应、而非简单回归年龄的做法 [78][79]。

多组学时钟的可干预性与时间维度进一步扩展了动态视角。在 **45,438 名 UK Biobank 参与者**中，较高的蛋白组衰老评分 ProtAgeGap 与较低体力活动及 2 型糖尿病风险升高相关（HR=1.06，高活动交互 HR=1.05），而在 **26 名男性**的 12 周监督运动研究中 ProtAgeGap 下降相当于 **10 个月**，多数蛋白保持稳定而 CLEC14A 等随运动变化并与胰岛素敏感性改善相关 [80]；该证据以观察性关联为主、干预样本量小 [80]。代谢组方面，UK Biobank **274,247 人**的 **107 个血浆非衍生代谢物**被用于构建 5 个器官特异性 MetBAG，年龄预测平均绝对误差约 **6 年**，独立测试 Pearson r 为 0.25–0.42，关联 525 个疾病终点并预测 14 类疾病与死亡风险 [81]，但代谢物覆盖有限、相关性中等且需跨人群验证 [81]。时间维度上，对 **420,746 名 UK Biobank 参与者 312 种血液分子**与采血时间的分析用贝叶斯加性回归树推导出相位偏移与节律紊乱两个正交指标，其中节律紊乱基本独立于睡眠，可独立预测 **98 种**未来发病风险并映射到肝脏代谢通路 [82]，但属观察性关联、未明确因果机制 [82]。此外，基于纵向电子健康记录的 ClinicalAge 在 UK Biobank 建模、CPRD Aurum 外部验证，从诊断与用药轨迹估计衰老程度并评估其与发病和死亡风险的关联 [83]，显示常规 EHR 轨迹亦可作为纵向衰老建模的数据来源。

### 2.5 隐私保护合成基因组与生物样本库规模生成

HELICS 是面向生物样本库规模基因型数据的无定相潜空间流匹配框架，用于在数十万至数千万相关 SNP 的超高维离散分布上做条件合成基因组生成 [84]。该方法通过染色体特异编码与多染色体潜空间流实现全基因组 SNP 级生成，并支持性状条件合成；其数据为 UKB 无定相基因型，覆盖 chr15 的 **18,784 SNP** 及全基因组 **600,336 SNP** [84]。在 chr15 及全 22 条常染色体基准上，HELICS 在 MAF、LD 和隐私代理指标上优于 HAPNEST 等基线，并能对多基因性状的遗传易感性进行条件控制 [84]。

其目标是支持隐私保护的基准测试、模拟和数据增强，尤其针对代表性不足人群、罕见或失衡疾病队列及受限生物样本库等数据有限场景 [84]。但证据也指出，该方法在低 MAF 变异上 **R² 偏低**，且生成样本的 NN IBS 相似度较高，提示多样性有限 [84]。

## 3 数据与资源

人群队列的规模与表型深度构成了多组学 AI 的基础设施。**UK Biobank** 纳入 **50 万** 40–69 岁参与者，2006–2010 年完成基线评估，收集问卷、体格测量、生物样本、影像、加速度计及健康记录链接数据，预计 20 年随访可累积糖尿病约 68,000 例、心梗与冠心病死亡 47,000 例、卒中 20,000 例、阿尔茨海默病 30,000 例 [85]；其局限在于年龄范围 40–69 岁为折中，可能影响暴露与结局时序 [85]，且参与者相对健康、以欧洲 ancestry 为主 [86]。**All of Us** 则计划在美国招募至少 **100 万** 名多样化参与者，截至 2019 年 7 月已有 >175,000 人贡献生物样本、>80% 来自历史上研究不足群体，34 个站点收集 >112,000 人 EHR [87]，但当时仍处招募早期、长期随访与数据完整性待建立 [87]。两者代表规模与多样性上的不同取舍。

基因组资源经历了从芯片插补到全基因组测序的扩展。UK Biobank 在约 50 万人上完成基因型质控、单倍型估计和约 **9600 万** 变异插补，并复制 HLA-疾病关联 [86]；随后对 **490,640** 人开展全基因组测序，平均覆盖 **32.5×**，识别约 **15 亿** 变异，较插补芯片增 18.8 倍、较 WES 增 >40 倍，其中 93.5% 为非芬兰欧洲 ancestry [88]，非欧洲样本仍有限 [88]。**FinnGen R5** 基于 224,737 人插补基因型和 1,932 个终点，发现隔离人群低频有害等位更常见，并在既往研究充分的疾病中识别新的低频变异关联 [89]，但其遗传结构特殊、外推受限 [89]。综述指出 WGS 可发现罕见变异、结构变异和调控元件，但计算基础设施、隐私伦理、临床整合和祖先多样性不足仍是挑战 [90]。

表型与临床数据的标准化决定了多组学整合的可行性。**Phecodes** 基于 ICD 编码快速定义数千种疾病的病例/对照状态，支持 PheWAS 与表型风险评分，但依赖 ICD 编码、可能存在编码误差和表型异质性 [91]。跨版本编码统一方面，一项工作构建了 ICD-8 到 ICD-10 的单向映射，覆盖完整 ICD 及丹麦本地扩展，可连接 1965 年以来超半世纪医疗数据，但未提供 ICD-10 回映射 ICD-8 [92]。在 All of Us 中，患者介导 EHR（PME，19,703 人）与提供者来源 EHR（HPO，373,887 人）被系统比较：PME 更白、更女性、更多保险、随访更长，WGS 更少（35.2% vs 83.2%），两者在疾病患病率、10 个表型 PheWAS 及 5,000 多个已知基因型-表型关联复制率上存在差异 [93]，提示数据来源本身会影响研究效用。

组学测量与质控流程是另一类资源。UK Biobank 约 **121,657** 人的 NMR 代谢数据含 168 标志物与 81 比值，针对运输批次、板、孔位、光谱仪等协变量建立质控，多数标志物技术因素中位解释 1.5%，3,169 个盲重复中位 CV 4.55%、R² 0.928，并发布 ukbnmr R 包 [94]，但仅覆盖约三分之一参与者且基于已校准浓度而非原始谱 [94]。UK Biobank 还开展了生化标志物、基因分型、全外显子与全基因组测序，以及大队列的蛋白质组和代谢组检测 [95]。

汇总统计与评分资源的复用价值日益突出。**NHGRI-EBI GWAS Catalog** 截至 2024 年 7 月含 **625,113** 条关联、>15.5K 性状和 >85K 数据集，覆盖 108,850 项分析，66% 期刊 GWAS 有汇总统计，访问增 50% [96]，但汇总统计标准化不足、非欧祖源仍偏少、依赖作者提交 [96]。**UKB PRS Release** 提供 28 种疾病和 25 种数量性状的 PRS 及基准测试软件，在广泛基准测试中优于 81 个已发表 PRS 并在其他队列验证 [97]，但主要基于 UK Biobank 人群、跨种族适用性有限 [97]。

分析工具与真实世界数据图谱支撑了上述资源的规模化使用。**PHESANT** 以规则算法为 UK Biobank 连续、整数和分类变量自动选择统计检验，执行全表型扫描并输出图表，以 R 实现并在 GitHub 公开 [98]，但依赖 UKB 变量规则、自动化模型可能不适用于所有复杂表型 [98]。**PheWeb** 整合 Manhattan、LocusZoom 和 PheWAS 视图，支持单性状与多性状切换，已用于 UKB 等数据集，但仅做可视化与共享、不含统计建模 [99]。在真实世界数据方面，基于爱沙尼亚 **EST-Health-30** 30% 随机人群样本，自动化框架将异质临床事件压缩为诊断中心摘要，构建覆盖 **1000 多个** ICD-10 三位字符诊断类别的全国尺度诊疗模式数字图谱 [100]，但为回顾性观察研究、仅基于单一国家样本 [100]。综述亦指出队列研究正从描述性关联转向机制发现、精细风险分层与遗传导向的治疗开发，并日益全球化与多样化 [101]。

## 4 应用与结果

在遗传关联发现层面，跨祖源分析显著扩展了可检测的位点范围。对UK Biobank多遗传祖源人群开展混合模型关联与跨祖源荟萃分析，覆盖**7,266个性状**并生成公开汇总统计，发现**14,676个仅欧洲祖源分析未发现的显著位点**，如CAMK2D与甘油三酯、G6PD多效错义变异[102]。但该研究同时指出多数关联仍主要见于欧洲祖源，解释需注意人群结构等注意事项[102]。多基因评分的跨祖源效能差异在BMI预测中更为突出：基于最多**510万人**遗传数据构建的多祖源评分在UK Biobank欧洲裔中解释**17.6%**的BMI变异，而在其他人群中从东亚裔美国人的16%到农村乌干达人的**2.2%**不等；儿童期加入评分可使8岁时解释方差从11%升至21%，5岁时预测18岁BMI从22%升至35%[103]。这些结果共同显示，祖源多样性既是发现新关联的资源，也是预测效能泛化的主要瓶颈。

在冠心病风险预测中，遗传与临床信息的相对重要性随生命阶段变化，且多组学整合带来增量。基于FOS 3,588人与UKB 327,837人的纵向分析显示，PRS的风险比从19岁的**3.58**降至70岁的**1.51**，在40–45岁组PRS显著优于PCE，多**3.2倍**适宜[104]。MSGene多状态模型以年龄为时间尺度整合CAD-PRS、吸烟、降压药和他汀等协变量，可动态估计年龄特异的状态转移并评估他汀治疗获益，相较Framingham 30年与PCE 10年模型提供终身风险视角[105]。在UK Biobank中整合传统风险因素、PRS与大规模蛋白组学，采用LASSO Cox构建202蛋白风险评分并以CatBoost建模，内部验证AUC从**0.750升至0.789**，外部验证从**0.717升至0.762**，且**9蛋白面板**即可捕获大部分预测信息[106]。不过，蛋白组预测的增益幅度在不同研究中并不一致：在53,026人的Olink蛋白组数据上训练15种疾病模型，平均AUC为**0.74**（范围0.56–0.89），较仅用临床因素平均仅提升**ΔAUC=0.03**，且不依赖模型架构、简单模型如L2表现相当，跨队列泛化性受表型定义影响[107]。这一差异提示蛋白组学增量价值高度依赖疾病、队列与表型定义。

多状态模型与组学中介分析被用于刻画心肾代谢共病的进展轨迹。基于330,177名UK Biobank参与者和**2,911个血浆蛋白**的研究用多状态模型刻画从无CRM疾病到首发、双重、三重CRM疾病的轨迹，发现生物衰老可预测共病进展并识别关键中介血浆蛋白[108]。在代谢组学层面，UKB中269,530人横断面与240,576人随访分析显示，MVX每1-SD的**HR=1.213**、MetaboHealth的**HR=1.503**，随访中**8,876人**发病，提示代谢负担可补充传统风险因素[109]。更早的EPIC-Norfolk研究（>11,000人、>1,000代谢物、219,415人年）发现**640个**显著代谢物-疾病关联，其中**420个（65.5%）**跨至少2种非传染性疾病共享，涉及肝肾功能、脂糖代谢、低度炎症和肠道微生物等可干预通路[110]。在美国整合医疗系统54,933人中检测250个NMR代谢标志物并关联纵向EHR，加入NMR后几乎所有**9个**心血管-肾脏-代谢终点判别能力提升，其中2型糖尿病、慢性肾病和代谢功能障碍相关脂肪性肝病增益最大[111]。这些研究一致支持代谢与蛋白组学可捕捉传统风险因素之外的系统性负担，但均为观察性设计，残余混杂与单时点测量限制了因果推断[108][109][110]。

在特定疾病与人群的蛋白组学应用中，预测增益与标志物精简呈现不同图景。UK Biobank 16,128名高血压参与者中检测2,911种Olink蛋白，随访**15.1年**有**1,074人（6.66%）**发生心衰，NT-proBNP关联最强（**HR=1.68**），蛋白组学可捕捉早期分子变化并提升风险预测[112]。骨质疏松领域用XGBoost结合SHAP筛选标志物（FSHB、ADIPOQ、SOST、COL9A1、CHAD），少数SHAP筛选蛋白即可区分正常、现患与未来发病，且优于全蛋白组模型[113]。HFpEF研究整合UKB蛋白、代谢、影像与EHR数据（HFpEF **33,480例**），监督分类器在独立多中心80/20验证队列中识别症状性HFpEF风险，无监督聚类划分多组学亚型，并结合可解释AI与通路分析揭示分子异质性[114]。痴呆预测则显示分子特征的亚组特异性：在43,759名UK Biobank参与者中按性别与APOE ε4分层，APOE ε4与痴呆关联存在性别差异（**交互p=0.027**），携带者模型**AUC 0.85–0.90**、女性携带者最佳，关键预测因子多为亚组特异（女性C7、CDON、EDIL3；男性KLK4、MMP12、TGFBI）[115]。这些结果说明蛋白组学标志物既可精简为少数面板，也需考虑性别与遗传背景的分层。

在EHR驱动的风险预测与药效遗传学方面，深度学习与纵向用药数据拓展了应用场景。利用丹麦DNPR与美国VA EHR的纵向疾病轨迹，AI模型可从癌前疾病轨迹提前**3年**预测胰腺癌风险，输出不同时间间隔的增量风险并识别最具信息量的诊断码，为可负担早期监测提供依据，但受限于回顾性登记数据、外推有限及筛查成本与假阳性权衡[116]。药效遗传学方面，利用UKB与All of Us的EHR纵向用药与生物标志物数据，对**10个**药物-表型对（他汀LDL-C、二甲双胍HbA1c、降压药SBP等）开展常见变异GWAS与罕见变异负荷检验并在All of Us重复，证明疾病PRS可预测药效，但EHR用药与检测时点不齐、依从性与适应证混杂构成主要限制[117]。多疾病与共病框架则整合UKB基本、生活方式、测量、环境、遗传和影像六类数据联合建模**1,560种疾病**，联合预测优于单类别评估并揭示风险因素-疾病及共病关联，但依赖UKB人群、需缺失值插补且遗传/影像覆盖不全[118]。PheMIME整合VUMC、Mass General Brigham与UK Biobank三大EHR系统的表型组多病共病汇总统计，结合增强版associationSubgraphs实现跨系统多病共病网络交互可视化与疾病聚类推断，并以精神分裂症为例展示其能力，但依赖已有汇总统计、未提样本量与统计效能细节[119]。总体而言，EHR与多模态数据的整合扩展了可预测的疾病范围，但数据质量、混杂控制与外部验证仍是共同约束。

## 5 评测、可复现性与争议

在评测层面，纵向电子健康记录基础模型的比较面临可评估问题不一致的困难。**EHRMENEIA** 基准提出多维评估框架，涵盖**下一事件预测、多时间跨度事件发生、轨迹保真度和少样本表征迁移**，其做法是保留各模型原生词表与时间表示，同时将临床输出映射到共享评估对象 [120]。应用于两个已发布临床检查点和两个合成演示后发现，模型不仅在性能上差异显著，在可评估的临床问题上也存在实质差异 [120]。这一结果提示，跨模型比较的争议可能不只在于分数高低，还在于各模型实际能回答哪些临床问题。

在可复现性与方法可靠性方面，大规模生存分析的计算约束与近似误差构成另一类争议。针对百万级数据点、数千时变协变量的电子健康记录场景，**贝叶斯Cox回归随机变分推断**基于计数过程表示的Cox偏似然，结合随机变分推断与似然重加权，使后验分布可因子化到子样本，从而可处理百万数据点并产生可行不确定性估计，并应用于 **UK Biobank** 心肌梗死分析 [121]。但其局限在于依赖变分近似，精度受子采样影响 [121]，即可扩展性与推断精度之间存在权衡。至于电子健康记录共病研究的AI方法综述，现有证据仅提供标题与主题信息，无具体方法与结果，无法据此展开评测或复现性讨论 [122]。

## 6 空白与趋势

从上述证据看，这一方向的**核心张力在于：数据规模与模态在快速扩张，而可复现性、统计严谨性与跨队列泛化并未同步跟上**。以下按趋势与空白分条陈述。

1. **生成式轨迹模型正从“预测自然史”走向“反事实干预模拟”，但仿真与真实临床之间的差距尚未被系统检验。** Delphi-2M 在 UK Biobank 训练、丹麦登记验证，可同时预测 1000 多种疾病并模拟终身轨迹 [1]；EHR-MPC 进一步把脓毒症治疗优化转化为推理时控制问题，在 Mass General Brigham 8 家医院 ICU 队列上离线策略性能与强化学习相当、模拟性能更优，但作者明确依赖离线数据、仿真评估可能与真实临床有差距 [8]。NOAH 亦支持反事实干预模拟 [5]。**空白在于：缺少在真实干预或前瞻性数据上验证反事实预测的评测框架**，现有工作均停留在离线或仿真层面。

2. **国家级与超大规模 EHR 基础模型的“可复现性赤字”已经显现，成为该路线最直接的现实约束。** Foresight-England 声称基于约 6100 万人纵向 EHR 从头训练，但因 NHS England 暂停数据访问，定量结果不可用、表格与图均为占位符，仅作为方法学模板 [4]；LifeLong Digital Twin 报告疾病识别 F1 从 0.422 升至 0.515，但缺乏配对不确定性、疾病支持计数和组件消融，未确立统计显著性 [6]。**趋势是规模与模态持续扩张，空白是与之匹配的统计报告规范与可审计的评测协议**。

3. **跨队列外部验证普遍薄弱，是生成式与判别式轨迹模型的共同短板。** VaDeSC-EHR 受外部验证有限所限 [50]；神经退行性疾病亚型工作的外部验证仅限 UK Biobank [51]；MiGHT-EHR 仅用 MIMIC-III/IV 两个数据集、未提外部验证 [52]；功能衰退轨迹模型缺乏外部队列验证 [53]；SurvivEHR 的外部多国泛化未验证 [72]。相对地，Delphi-2M 在丹麦登记验证 [1]、ALADYNOULLI 在三个生物库跨队列组成保留中位 80% [3]、ATM 在 All of Us 验证 [123]，属少数例外。**空白在于：缺少统一的多队列基准来量化“训练队列→外部队列”的性能衰减**。

4. **多组学与遗传整合正从关联图谱转向“遗传校正后的标志物效用”与“非加性遗传架构”，但整合仍多停留在关联层面。** 蛋白组方面，方差组分框架显示校正临床协变量后蛋白组解释未来 10 年 125 种新发疾病易感方差的 22±0.7% [13]，遗传校正后 88% 的显著蛋白-疾病对关联更强、所需样本量中位减少 30% [14]；非加性方向，正交等位基因重编码发现约三分之一同源基因-蛋白关系呈非线性剂量效应 [15]，结构变异与 VNTR 共同解释蛋白丰度遗传力约 8.0% [16]。代谢组评分已在三国生物库 700,217 人中跨库重复 [22]。**但蛋白组、代谢组与甲基化的联合建模仍少见**，多数工作各自独立；PULSE 从稀疏血检生成代谢组与蛋白组谱、生成蛋白组对 6 种常见病 AUC 达 0.72–0.83 [24]，是少数尝试，但其生成谱与真实谱的差距仍需检验。

5. **PRS 的临床可用性受个体一致性与表型尺度制约，提示“群体表现好”不等于“个体可用”。** 在 All of Us、Penn Medicine 与 UCLA 生物库 171,095 人中比较 48 个冠心病 PRS，群体水平表现相似的评分在个体层面一致性差 [30]；表型尺度方面，幂变换可解释 45% 的多基因评分 G×E 信号 [38]，SIQReg 在 25 个 UK Biobank 复杂性状中 24 个拒绝默认尺度 [39]。**空白在于：缺少把尺度选择、祖源多样性与个体层面一致性纳入同一评估框架的标准化流程**，现有 PRS 基准多聚焦群体区分度。

6. **纵向多组学衰老时钟正从横断面转向轨迹刻画，但队列规模与随访间隔仍是共同约束，且“年龄标签”与“死亡终点”未必等价。** 335 名女性 8 年纵向分析显示个体轨迹常偏离群体趋势，但样本量小、仅含女性 [76]；LPAI 可同时捕捉衰老累积负担与变化速度，但训练与验证队列有限、随访间隔较长 [77]；UK Biobank 409,206 人 14 个器官的多组学器官时钟发现年龄加速与死亡风险是器官生物学的不同维度 [79]。**趋势是把时钟从“预测年龄”扩展到“预测结局与可干预性”**（如 ProtAgeGap 与体力活动、2 型糖尿病的关联 [80]），**空白是缺少在人群健康结局上系统验证时钟增量价值的前瞻性研究**。

7. **数据资源与评测基础设施正在补齐，但祖源代表性不均与表型定义不统一仍是跨研究可比性的主要制约。** UK Biobank 完成 490,640 人全基因组测序、平均覆盖 32.5×，其中 93.5% 为非芬兰欧洲 ancestry [88]；All of Us 计划招募至少 100 万人、>80% 来自历史上研究不足群体 [87]；跨祖源 GWAS 荟萃覆盖 7,271 个表型、新发现 14,676 个仅欧洲祖源分析未检出的位点 [47]。评测方面，家族感知的 All of Us v9 基准将整个家族组分固定分配到发现、校准和测试集以消除亲属数据泄漏 [45]。**空白在于：面向多组学 AI 的公开基准仍稀缺**，现有基准多针对单一组学或单一表型尺度，缺少覆盖“EHR 轨迹 + 遗传 + 蛋白/代谢组”的联合评测框架。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 生成式疾病轨迹模型 | **朝阳** | [2]（Foresight，GPT 式患者时间线生成，2024，135 引）与 [1]（Nature 2025，生成式 transformer 学疾病自然史，78 引）表明生成式 EHR 轨迹建模已进入顶刊并快速迭代；[50]（纵向生存聚类深度表征）与 [3]（贝叶斯纵向 EHR+遗传发现框架，2026）显示方法路线仍在分化（生成式 vs 表征学习 vs 贝叶斯），尚未收敛。雷达样本中该节 **13 篇、近两年占比 0.9**，属近两年爆发但方法未定型的典型朝阳形态。 |
| 2.2 多组学与遗传整合 | **成熟** | [10]（UKB 血浆蛋白组-遗传-健康关联，1547 引）与 [33]（45 万 UKB 外显子测序分析，822 引）确立了 pQTL/全外显子图谱的标准化范式；[36]（biobank 规模混合模型关联）与 [23]（35 项血尿生物标志物遗传学）说明统计工具与图谱产出已高度收敛、以增量扩展为主。雷达样本中该节 **67 篇、CNS 占比 0.42**，是体量最大、引用最厚的一节，但近两年占比仅 **0.32**，符合成熟期特征。 |
| 2.3 医学 / EHR 基础模型 | **朝阳（偏早期）** | [70]（Med-BERT，1085 引）与 [69]（BEHRT，729 引）是结构化 EHR 预训练的奠基工作，但后续 [74]（EHRAgent，LLM 少样本表格推理）与 [71]（LLM 提升 EHR 模型可迁移性，2026）显示范式正从 BERT 式预训练转向 LLM/agent，方法未收敛。雷达样本中该节仅 **7 篇、CNS 占比 0.0**，说明顶刊出口尚未打开，属早期朝阳。 |
| 2.4 组学衰老时钟与纵向多组学动态 | **朝阳** | [81]（多器官代谢组生物学年龄，2025）与 [77]（纵向蛋白组衰老指数预测死亡与多病共存，2025）显示组学衰老时钟正从横断面扩展到纵向与多器官；[80]（UKB 运动逆转蛋白组衰老）说明已开始做干预验证。雷达样本中该节 **8 篇、近两年占比 0.8**，但中位引用仅 **1**，属刚起步、方法未定型的朝阳。 |
| 2.5 隐私保护合成基因组与生物样本库规模生成 | **证据不足** | 雷达样本中仅 **1 篇** [84]（HELICS，潜流匹配的条件合成基因组），无第二篇可交叉印证，无法判断阶段。 |
| 3 数据与资源 | **成熟** | [85]（UKB 开放资源，11473 引）与 [86]（UKB 深度表型+基因组，8002 引）是长期基础设施；[89]（FinnGen）与 [87]（All of Us）表明多队列资源格局已定型。雷达样本中该节 **17 篇、中位引用 192**，属成熟基础设施而非活跃方法前沿。 |
| 4 应用与结果 | **成熟（应用层）** | [116]（深度学习从疾病轨迹预测胰腺癌风险，311 引）与 [110]（血浆代谢物刻画非传染性多病共存通路，200 引）代表应用层已产出可复现结果；[102]（Pan-UKB GWAS）与 [103]（BMI 多基因预测全生命周期）说明增量式扩展为主。雷达样本中该节 **18 篇、近两年占比 0.64**，活跃但以应用验证为主。 |
| 5 评测、可复现性与争议 | **萌芽** | [120]（EHRMENEIA，纵向 EHR 基础模型基准）与 [122]（共病 AI 方法综述，2026）显示评测框架刚出现；[121]（大规模 EHR 贝叶斯 Cox）属统计方法而非评测。雷达样本中该节仅 **3 篇、中位引用 0**，是明显空白。 |

## 整体判断

这个方向整体处于**「成熟基础设施 + 朝阳方法层」的叠加态**：多组学-遗传整合（2.2）与队列资源（3）已经收敛为标准化范式，增量空间有限；真正的窗口在**生成式疾病轨迹（2.1）与组学衰老时钟的纵向化（2.4）**，两者都在近两年出现顶刊级工作且方法路线尚未定型。雷达样本中 2.1 近两年占比 **0.9**、2.4 为 **0.8**，而 2.2 仅 **0.32**，这个对比支持「方法前沿已从关联图谱转向轨迹生成与纵向动态」的判断。窗口期估计 **12–24 个月**：2.1 已有 Foresight 与 Nature 2025 两篇锚点，方法收敛速度会很快；2.4 中位引用仅 **1**，尚处早期，但一旦纵向蛋白组/代谢组时钟被大队列验证，跟进者会迅速涌入。最大的不确定性有三：一是**跨队列可复现性**——雷达样本中评测与可复现性一节仅 **3 篇**，说明领域尚未建立统一基准，谁先做出可信的跨队列评测谁就占位；二是**生成式轨迹模型的可解释性与临床可用性**尚未被审稿人统一口径；三是**数据访问壁垒**（UKB/All of Us 申请周期）会决定谁能先跑通纵向多组学验证。

## 接下来怎么做

1. **切入「纵向多组学衰老时钟 + 疾病轨迹」的交叉点，用 UKB 纵向蛋白组/代谢组做生成式轨迹的条件变量。** 具体做法：以 [10] 的 UKB 血浆蛋白组 pQTL 图谱为特征底座，把 [77] 的纵向蛋白组衰老指数作为时间依赖协变量，喂给 [2] 式 GPT 时间线模型，产出「衰老加速 → 多病共存轨迹」的生成式预测。现在做的理由：2.1 方法未收敛、2.4 刚起步，两者交叉处尚无锚点工作；且这直接复用他衰老 + 单细胞的既有积累。可与类器官项目结合：用类器官多组学扰动数据做时钟的机制验证子集。

2. **做「跨队列可复现性基准」，抢占评测空白。** 具体做法：以 [120]（EHRMENEIA）为起点，把 [1] 与 [50] 两类轨迹模型放到 UKB + FinnGen（[89]）双队列上做统一评测，产出公开 benchmark 与失败模式分析。现在做的理由：评测节雷达样本仅 **3 篇**，是明确空白；且评测类工作对算法背景的博后门槛低、产出快，能作为公共数据 demo 的抓手。

3. **用「EHR 基础模型 + 组学」做多模态融合，而不是单独做 EHR 模型。** 具体做法：以 [70]（Med-BERT）或 [71]（LLM 提升可迁移性）的 EHR 编码器为一路，以 [23] 的血液生物标志物遗传学为另一路，做跨模态对齐，目标是疾病亚型识别与共病结构发现。现在做的理由：2.3 雷达样本 CNS 占比 **0.0**、仅 7 篇，纯 EHR 基础模型顶刊出口未打开，但「EHR + 组学」联合正好落在纳入标准且避开纯影像/纯 EHR 的红海。

4. **把类器官多组学作为「机制验证层」嵌入人群队列发现，形成差异化叙事。** 具体做法：用 [110]（血浆代谢物-多病共存通路）式的队列发现结果作为候选通路，在类器官多组学扰动数据中做因果/机制验证，产出「人群关联 → 类器官机制」的闭环论文。现在做的理由：2.2 已成熟、纯关联图谱难发顶刊，但「队列发现 + 实验机制」的组合在审稿中仍有溢价；且这是他与合作项目最自然的接口。

5. **避开纯 pQTL/GWAS 图谱的增量赛道，把精力压在生成式轨迹与纵向时钟。** 具体做法：不再做 [102]（Pan-UKB GWAS）式的图谱扩展，而是把 [3]（贝叶斯纵向 EHR+遗传框架）作为方法对照，做生成式 vs 贝叶斯的系统比较，产出方法学论文。现在做的理由：2.2 雷达样本 **67 篇、中位引用 10**，增量拥挤；2.1 仅 **13 篇**但近两年占比 **0.9**，单位精力回报更高。

## 参考文献

1. Learning the natural history of human disease with generative transformers.. Nature 2025. https://doi.org/10.1038/s41586-025-09529-3
2. Foresight—a generative pretrained transformer for modelling of patient timelines using electronic health records: a retrospective modelling study. The Lancet Digital Health 2024. https://doi.org/10.1016/s2589-7500(24)00025-6
3. A Bayesian framework for longitudinal EHR and genetic discovery. Nature 2026. https://doi.org/10.1038/s41586-026-10780-5
4. Foresight-England: Development of a National-Scale Generative AI Model of Electronic Health Records for Medical Event Prediction across the COVID-19 Pandemic.  2026. https://arxiv.org/abs/2608.16273
5. NOAH: Learning the Full Patient Journey. A Longitudinal Multimodal Time-Aware Model for Representation and Forecasting.  2026. https://arxiv.org/abs/2609.09140
6. LifeLong Digital Twin: A Unified Modeling Paradigm and Agent Harness for Event-Driven Lifelong Health State Trajectories.  . https://arxiv.org/abs/2610.05566
7. Mapping relationships in cardiometabolic disease progression through directed networks: Insights from nationwide longitudinal health records.  . https://arxiv.org/abs/2612.07460
8. EHR-MPC: Inference-Time Control for Sepsis Treatment with Generative Patient Digital Twins. arXiv.org 2026. https://doi.org/10.48550/arXiv.2607.08793
9. Genomic foundation models do not yet boost common variant discovery beyond standard functional annotations.  . https://doi.org/10.64898/2026.10.13.758880
10. Plasma proteomic associations with genetics and health in the UK Biobank. Nature 2023. https://doi.org/10.1038/s41586-023-06592-6
11. Rare variant associations with plasma protein levels in the UK Biobank. Nature 2023. https://doi.org/10.1038/s41586-023-06547-x
12. Atlas of the plasma proteome in health and disease in 53,026 adults.. Cell 2024. https://doi.org/10.1016/j.cell.2024.10.045
13. The architecture of plasma proteomic information about future disease.  . https://doi.org/10.64898/2026.12.10.26370161
14. Removing genetic effects on plasma proteins enhances their utility as predictive disease biomarkers.. Nature genetics . https://doi.org/10.1038/s41588-026-02822-5
15. Deviations from genetic additivity driven by rare variants at biobank scale.. Nature communications . https://doi.org/10.1038/s41467-026-76151-w
16. A proteome atlas of structural variation and VNTR effects on complex traits and diseases.  . https://doi.org/10.64898/2026.09.26.26364064
17. Robust cis-by-trans epistasis in the human plasma proteome highlights an ABO-centered interaction network.. American journal of human genetics . https://doi.org/10.1016/j.ajhg.2026.09.003
18. Plasma proteome analyses in individuals of European and African ancestry identify cis-pQTLs and models for proteome-wide association studies. Nature Genetics 2022. https://doi.org/10.1038/s41588-022-01051-w
19. Multi-omics in the All Of Us Research Program expands mapping genetic mechanisms in health and disease.  . https://doi.org/10.64898/2026.10.29.26366507
20. Sex differences in the genetic regulation of the human plasma proteome.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59034-4
21. Atlas of plasma NMR biomarkers for health and disease in 118,461 individuals from the UK Biobank. Nature Communications 2023. https://doi.org/10.1038/s41467-023-36231-7
22. Metabolomic and genomic prediction of common diseases in 700,217 participants in three national biobanks.. Nature communications 2024. https://doi.org/10.1038/s41467-024-54357-0
23. Genetics of 35 blood and urine biomarkers in the UK Biobank. Nature Genetics 2021. https://doi.org/10.1038/s41588-020-00757-z
24. Longitudinal alignments and syntheses of multimodal clinical data for personalized medicine with the PULSE framework. Nature Computational Science 2026. https://doi.org/10.1038/s43588-026-01026-5
25. Disease prediction with multi-omics and biomarkers empowers case–control genetic discoveries in the UK Biobank. Nature Genetics 2024. https://doi.org/10.1038/s41588-024-01898-1
26. Global biobank analyses provide lessons for computing polygenic risk scores across diverse cohorts. medRxiv 2021. https://doi.org/10.1101/2021.11.18.21266545
27. All of Us diversity and scale yield context-dependent improvements in polygenic prediction.. Nature Genetics 2026. https://doi.org/10.1038/s41588-026-02734-4
28. Population-specific polygenic risk scores for people of Han Chinese ancestry.. Nature 2025. https://doi.org/10.1038/s41586-025-09350-y
29. Regularized ensemble polygenic risk prediction with GWAS summary statistics.. Nature genetics . https://doi.org/10.1038/s41588-026-02844-z
30. Evaluating Performance and Agreement of Coronary Heart Disease Polygenic Risk Scores.. JAMA 2025. https://doi.org/10.1001/jama.2024.23784
31. GWAS of extended prescription analgesic use identifies genetic loci in chronic pain.. Nature communications 2026. https://doi.org/10.1038/s41467-026-71434-8
32. Imputation of fluid intelligence scores reduces ascertainment bias and increases power for analyses of common and rare variants.. Nature genetics . https://doi.org/10.1038/s41588-026-02787-5
33. Exome sequencing and analysis of 454,787 UK Biobank participants. Nature 2021. https://doi.org/10.1038/s41586-021-04103-z
34. Systematic single-variant and gene-based association testing of thousands of phenotypes in 394,841 UK Biobank exomes. Cell Genomics 2022. https://doi.org/10.1016/j.xgen.2022.100168
35. Mono- and biallelic variant effects on disease at biobank scale. Nature 2023. https://doi.org/10.1038/s41586-022-05420-7
36. Mixed model association for biobank-scale data sets. Nature Genetics 2018. https://doi.org/10.1038/s41588-018-0144-6
37. SPA<sub>GRM</sub>: effectively controlling for sample relatedness in large-scale genome-wide association studies of longitudinal traits.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56669-1
38. Choice of phenotype scale is critical in biobank-based G × E tests.. Cell genomics . https://doi.org/10.1016/j.xgen.2026.101391
39. Optimizing phenotype scale improves genetic analyses in large-scale biobanks.. Nature genetics . https://doi.org/10.1038/s41588-026-02826-1
40. Integrated multiomic scores for cardiovascular disease prediction across multiancestral populations.  . https://doi.org/10.64898/2026.10.23.26366372
41. Prospective multi-omic profiling identifies predictive and genetically supported molecular determinants of incident epilepsy.  . https://doi.org/10.64898/2026.11.18.26364966
42. Genetically supported targets and drug repurposing for brain aging: A systematic study in the UK Biobank.. Science advances 2025. https://doi.org/10.1126/sciadv.adr3757
43. Integrating the environmental and genetic architectures of aging and mortality.. Nature medicine 2025. https://doi.org/10.1038/s41591-024-03483-9
44. Proteomic Signatures Capture Environmental Exposures Across Diverse Populations.  . https://doi.org/10.64898/2026.10.06.26364311
45. A family-aware All of Us benchmark for polygenic prediction and genomic machine learning.  . https://doi.org/10.64898/2026.10.22.26366229
46. An atlas of genetic associations in UK Biobank. Nature Genetics 2017. https://doi.org/10.1038/s41588-018-0248-z
47. Pan-UK Biobank GWAS improves discovery, analysis of genetic architecture, and resolution into ancestry-enriched effects. medRxiv 2024. https://doi.org/10.1101/2024.03.13.24303864
48. Global Biobank Meta-analysis Initiative: Powering genetic discovery across human disease. Cell Genomics 2022. https://doi.org/10.1016/j.xgen.2022.100192
49. Identifying cohorts at elevated risk of cancers using generative modeling of patient health states.  . https://doi.org/10.21203/rs.3.rs-11733688/v1
50. Deep representation learning for clustering longitudinal survival data from electronic health records.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56625-z
51. Subtyping Alzheimer's disease and Parkinson's disease using longitudinal electronic health records.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01085-3
52. MiGHT-EHR: A Multi-task Graph Transformer for Heterogeneous Temporal Electronic Health Records.  2026. https://arxiv.org/abs/2608.06430
53. Predicting Early Functional Decline from Longitudinal Laboratory and Vital Sign Trajectories: A Large-Scale Study Using the All of Us Research Program.  2026. https://arxiv.org/abs/2608.21589
54. Multi-ancestry MHC-pQTL mapping reveals disease-linked HLA protein networks and shared genetic architecture.  . https://doi.org/10.21203/rs.3.rs-10956233/v1
55. A pre-train and fine-tune framework for adaptive boosting of pre-trained polygenic risk scores.. Nature communications . https://doi.org/10.1038/s41467-026-77128-5
56. Decomposing polygenic risk of coronary artery disease into distinct biological processes.  . https://doi.org/10.64898/2026.10.08.26365088
57. Polygenic Prediction of Peripheral Artery Disease and Major Adverse Limb Events.. JAMA cardiology 2025. https://doi.org/10.1001/jamacardio.2025.1182
58. Rare variant contribution to human disease in 281,104 UK Biobank exomes. Nature 2021. https://doi.org/10.1038/s41586-021-03855-y
59. Functional architecture of rare protein coding variation across 786,871 exomes.  . https://doi.org/10.64898/2026.10.16.26365771
60. Genome-wide detection of genotype-environment interactions at biobank scale with fastGxE.. Nature genetics . https://doi.org/10.1038/s41588-026-02809-2
61. Machine learning-based proteomics analysis identified 23 protein biomarkers for enhanced risk prediction of myocardial infarction in Chinese and Europeans.. GigaScience . https://doi.org/10.1093/gigascience/giag102
62. Large-scale cross-species proteomics and machine learning identify biomarkers and peripheral therapeutic targets for delirium.  . https://doi.org/10.21203/rs.3.rs-10672346/v1
63. Multimodal mediators connecting APOE4 to dementia.  . https://doi.org/10.21203/rs.3.rs-11445203/v1
64. Population genomics of four-dimensional cardiac motion reveals non-myocyte regulatory programmes.. Nature communications . https://doi.org/10.1038/s41467-026-79587-2
65. Unsupervised ECG-derived electrical phenotypes reveal distinct physiological states, genetic profiles and cardiovascular risk trajectories.  . https://doi.org/10.64898/2026.12.04.26369368
66. Comparative analysis of the Mexico City Prospective Study and the UK Biobank identifies ancestry-specific effects on clonal hematopoiesis.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02085-6
67. Phenome-wide and proteomic analysis of APOE alleles across different ancestries in the All of Us Research Program.  . https://doi.org/10.64898/2026.09.26.26364080
68. Biobank-scale self-supervised genotype pretraining yields transferable representations for human genetics.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1059
69. BEHRT: Transformer for Electronic Health Records. Scientific Reports 2019. https://doi.org/10.1038/s41598-020-62922-y
70. Med-BERT: pretrained contextualized embeddings on large-scale structured electronic health records for disease prediction. npj Digital Medicine 2020. https://doi.org/10.1038/s41746-021-00455-y
71. Large language models improve transferability of electronic health record-based predictions across countries and coding systems.. NPJ digital medicine 2026. https://doi.org/10.1038/s41746-026-02363-5
72. SurvivEHR: a competing risks, time-to-event foundation model for multiple long-term conditions from primary care electronic health records.  2025. https://doi.org/10.1101/2025.08.04.25332916
73. A next-generation electronic frailty index leveraging deep learning on unstructured health records extends risk prediction across the full frailty spectrum: a population-based study in Finland.. The lancet. Healthy longevity . https://doi.org/10.1016/j.lanhl.2026.100941
74. EHRAgent: Code Empowers Large Language Models for Few-shot Complex Tabular Reasoning on Electronic Health Records.. Proceedings of the Conference on Empirical Methods in Natural Language Processing. Conference on Empirical Methods in Natural Language Processing 2024. https://doi.org/10.18653/v1/2024.emnlp-main.1245
75. PM1: A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale.  . https://arxiv.org/abs/2612.12226
76. Longitudinal dynamics of gene expression and metabolomics in an aging population cohort.. Science 2026. https://doi.org/10.1126/science.aed6452
77. A Novel Longitudinal Proteomic Aging Index Predicts Mortality, Multimorbidity, and Frailty in Older Adults.. Aging cell 2025. https://doi.org/10.1111/acel.70317
78. Estimation of physiological aging based on routine clinical biomarkers: a prospective cohort study in elderly Chinese and the UK Biobank.. BMC medicine 2024. https://doi.org/10.1186/s12916-024-03769-2
79. Age Acceleration and Mortality Risk Constitute Distinct Dimensions of Organ Aging.  . https://doi.org/10.21203/rs.3.rs-10881849/v1
80. Reversal of proteomic aging with exercise-results from the UK biobank and a 12-week intervention study.. npj aging 2025. https://doi.org/10.1038/s41514-025-00318-w
81. Multi-organ metabolome biological age implicates cardiometabolic conditions and mortality risk.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59964-z
82. Molecular Circadian Disturbance in Human Blood Independently Predicts Multi-Disease Risk and Maps to Hepatic metabolism Pathways.  . https://doi.org/10.21203/rs.3.rs-11120748/v1
83. ClinicalAge, a framework for modelling ageing trajectories from longitudinal electronic health records in the UK: a model development and validation study.. The Lancet. Digital health . https://doi.org/10.1016/j.landig.2026.101060
84. HELICS: Biobank-scale Conditional Synthetic Genome Generation via Latent Flow Matching.  . https://arxiv.org/abs/2610.36361
85. UK Biobank: An Open Access Resource for Identifying the Causes of a Wide Range of Complex Diseases of Middle and Old Age. PLoS Medicine 2015. https://doi.org/10.1371/journal.pmed.1001779
86. The UK Biobank resource with deep phenotyping and genomic data. Nature 2018. https://doi.org/10.1038/s41586-018-0579-z
87. The “All of Us” Research Program. New England Journal of Medicine 2019. https://doi.org/10.1056/NEJMsr1809937
88. Whole-genome sequencing of 490,640 UK Biobank participants.. Nature 2025. https://doi.org/10.1038/s41586-025-09272-9
89. FinnGen provides genetic insights from a well-phenotyped isolated population. Nature 2023. https://doi.org/10.1038/s41586-022-05473-8
90. Lessons from national biobank projects utilizing whole-genome sequencing for population-scale genomics.. Genomics & informatics 2025. https://doi.org/10.1186/s44342-025-00040-9
91. Using Phecodes for Research with the Electronic Health Record: From PheWAS to PheRS. Annual Review of Biomedical Data Science 2021. https://doi.org/10.1146/annurev-biodatasci-122320-112352
92. A unidirectional mapping of ICD-8 to ICD-10 codes, for harmonized longitudinal analysis of diseases. European Journal of Epidemiology 2023. https://doi.org/10.1007/s10654-023-01027-y
93. Robust replication of associations across patient-mediated and provider-sourced EHR data in the All of Us research program. npj Digital Public Health 2026. https://doi.org/10.1038/s44482-026-00032-8
94. Quality control and removal of technical variation of NMR metabolic biomarker data in ~120,000 UK Biobank participants. Scientific Data 2021. https://doi.org/10.1038/s41597-023-01949-y
95. UK Biobank-A Unique Resource for Discovery and Translation Research on Genetics and Neurologic Disease.. Neurology. Genetics 2025. https://doi.org/10.1212/nxg.0000000000200226
96. The NHGRI-EBI GWAS Catalog: standards for reusability, sustainability and diversity.. Nucleic acids research 2025. https://doi.org/10.1093/nar/gkae1070
97. UK Biobank release and systematic evaluation of optimised polygenic risk scores for 53 diseases and quantitative traits. medRxiv 2022. https://doi.org/10.1101/2022.06.16.22276246
98. Software Application Profile: PHESANT: a tool for performing automated phenome scans in UK Biobank. International Journal of Epidemiology 2017. https://doi.org/10.1093/ije/dyx204
99. Exploring and visualizing large-scale genetic associations using PheWeb. Nature Genetics 2020. https://doi.org/10.1038/s41588-020-0622-5
100. A national-scale digital atlas of recorded care patterns across more than 1000 diagnostic categories using real-world health data: a retrospective observational study.  . https://doi.org/10.64898/2026.09.16.26363186
101. Trends in large-scale human population cohorts.. Trends in Genetics 2026. https://doi.org/10.1016/j.tig.2026.08.002
102. Pan-UK Biobank genome-wide association analyses enhance discovery and resolution of ancestry-enriched effects.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02335-7
103. Polygenic prediction of body mass index and obesity through the life course and across ancestries.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03827-z
104. Dynamic Importance of Genomic and Clinical Risk for Coronary Artery Disease Over the Life Course. medRxiv 2023. https://doi.org/10.1101/2023.11.03.23298055
105. MSGene: a multistate model using genetic risk and the electronic health record applied to lifetime risk of coronary artery disease. Nature Communications 2024. https://doi.org/10.1038/s41467-024-49296-9
106. Machine Learning‐Driven Prediction of Coronary Artery Disease Risk Based on UK Biobank Plasma Proteomics. Journal of the American Heart Association : Cardiovascular and Cerebrovascular Disease 2026. https://doi.org/10.1161/JAHA.125.047248
107. Generalizability of proteomic risk prediction across biobanks reveals dependence on phenotype definitions.  . https://doi.org/10.64898/2026.10.01.26364038
108. Proteomics mediates the effects of biological aging on the progression of cardio-renal-metabolic comorbidity: a UK biobank cohort study.. Cardiovascular diabetology 2025. https://doi.org/10.1186/s12933-025-03035-6
109. MetaboHealth and Metabolic Vulnerability Index as Risk Factors for Cardio-Renal-Metabolic Multimorbidity: A Large-Scale Prospective Cohort Study.. Diabetes, obesity and metabolism 2026. https://doi.org/10.1111/dom.71112
110. Plasma metabolites to profile pathways in noncommunicable disease multimorbidity. Nature Medicine 2021. https://doi.org/10.1038/s41591-021-01266-0
111. NMR metabolomics for cardiovascular-kidney-metabolic risk stratification in an integrated healthcare system.  . https://doi.org/10.64898/2026.10.01.26364322
112. Large-scale plasma proteomic profiling enhances prediction of heart failure among hypertensive individuals: prospective insights from the UK Biobank.. Journal of global health . https://doi.org/10.7189/jogh.16.04313
113. Explainable Plasma Proteomics–Based Machine Learning for Osteoporosis Diagnosis, Prognosis, and Protein Biomarker Discovery in the UK Biobank. The FASEB Journal 2026. https://doi.org/10.1096/fj.202600647R
114. Deep phenotyping of heart failure with preserved ejection fraction through multi-omics integration.. European journal of heart failure 2025. https://doi.org/10.1002/ejhf.70041
115. Sex shapes plasma molecular signatures of dementia risk across APOE ε4 strata.  . https://doi.org/10.64898/2026.11.02.26366836
116. A deep learning algorithm to predict risk of pancreatic cancer from disease trajectories. Nature Medicine 2023. https://doi.org/10.1038/s41591-023-02332-5
117. Leveraging large-scale biobank EHRs to enhance pharmacogenetics of cardiometabolic disease medications.. Nature communications 2025. https://doi.org/10.1038/s41467-025-58152-3
118. UKB-MDRMF: a multi-disease risk and multimorbidity framework based on UK biobank data.. Nature communications 2025. https://doi.org/10.1038/s41467-025-58724-3
119. PheMIME: an interactive web app and knowledge base for phenome-wide, multi-institutional multimorbidity analysis.. Journal of the American Medical Informatics Association : JAMIA 2024. https://doi.org/10.1093/jamia/ocae182
120. EHRMENEIA: A Benchmark for Foundation Models on Longitudinal Electronic Health Records.  . https://doi.org/10.64898/2026.11.27.769542
121. Bayesian Cox regression for large-scale inference with applications to electronic health records. Annals of Applied Statistics 2021. https://doi.org/10.1214/22-aoas1658
122. From data to knowledge: artificial intelligence methods for studying comorbidity in electronic health records. The European Physical Journal Special Topics 2026. https://doi.org/10.1140/epjs/s11734-026-02571-w
123. Age-dependent topic modelling of comorbidities in UK Biobank identifies disease subtypes with differential genetic risk. Nature Genetics 2023. https://doi.org/10.1038/s41588-023-01522-8
124. Identification of plasma proteomic markers underlying polygenic risk of type 2 diabetes and related comorbidities.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56695-z
125. Genetic associations with ratios between protein levels detect new pQTLs and reveal protein-protein interactions. bioRxiv 2023. https://doi.org/10.1016/j.xgen.2024.100506
126. An atlas of polygenic risk score associations to highlight putative causal relationships across the human phenome. bioRxiv 2018. https://doi.org/10.7554/eLife.43657
127. Phenome-wide association studies across large population cohorts support drug target validation. Nature Communications 2018. https://doi.org/10.1038/s41467-018-06540-3
128. Exome sequencing and characterization of 49,960 individuals in the UK Biobank. Nature 2020. https://doi.org/10.1038/s41586-020-2853-0
129. Advancing human genetics research and drug discovery through exome sequencing of the UK Biobank. Nature Genetics 2021. https://doi.org/10.1038/s41588-021-00885-0
130. Phenome-wide Burden of Copy Number Variation in the UK Biobank.. American Journal of Human Genetics 2019. https://doi.org/10.1016/j.ajhg.2019.07.001
131. Components of genetic associations across 2,138 phenotypes in the UK Biobank highlight adipocyte biology. Nature Communications 2019. https://doi.org/10.1038/s41467-019-11953-9
132. A fast and scalable framework for large-scale and ultrahigh-dimensional sparse regression with application to the UK Biobank. bioRxiv 2019. https://doi.org/10.1371/journal.pgen.1009141
133. fastGxE is a powerful method for uncovering genotype-environment interactions in biobanks.. Nature genetics . https://doi.org/10.1038/s41588-026-02806-5
134. MetabHub: an integrative platform for plasma nuclear magnetic resonance metabolomics using mediation analysis, disease prediction, and risk stratification.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1066
