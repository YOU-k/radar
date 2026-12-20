# 类器官与模式生物虚拟响应建模 · 方向背景报告

证据 69 篇 · 覆盖度 0.53 · 第 16 轮 · 更新 2026-12-20 · 数字核验删句 1

## 本次变更

- 新增 [52] A pan-cancer harmonized multi-omic drug response dataset for cell lines, organoids, and xenografts

## 摘要（TL;DR）

- OSCAR在小鼠与人肝内胆管类器官中开展单细胞CRISPR筛选，以调控网络活性为读出，鉴定出c-Fos扰动加速肝细胞分化成熟、Ubr5缺失起相反作用，但单细胞噪声与dropout使低丰度转录因子难以准确估计 [1]。
- 人胃肿瘤类器官（TP53/APC双敲）中建立切割、CRISPRi、CRISPRa与单细胞筛选全套体系用于顺铂基因-药物互作，发现蛋白岩藻糖化与顺铂敏感性关联及TAF6L在DNA损伤恢复期增殖中的作用 [2]。
- 宫颈鳞癌方向串联单细胞转录组、类器官CRISPR-Cas9筛选与AI肽设计，在前瘤类器官中锁定NF1为恶性转化首要抑制因子，其缺失将5~10年癌变压缩至3~6个月 [3]。
- Perturb-FISH将MERFISH与gRNA原位扩增结合，在THP1巨噬细胞LPS响应体系中验证敲除效应与Perturb-seq一致，并揭示细胞密度和邻居扰动对基因回路的影响，但gRNA仅20bp难以像mRNA一样tiling、3D组织应用仍有限 [4]。
- 人神经类器官的多重单细胞转录组筛选显示，形态发生素的时序、浓度与组合强烈影响类器官细胞类型与区域组成，且细胞系和神经诱导方法影响响应 [5]。
- DiRL把分化建模为目标条件序列决策问题，在iPSC来源类器官数据上训练智能体导航基因表达潜空间，对随机扰动胜率69%，并恢复Wnt与Hedgehog通路调控因子的顺序调控，但真实生物验证仍有限 [6]。
- CINEMA-OT用独立成分分析与功能依赖统计分离混杂与处理相关因素，再以加权最优传输做因果细胞配对，在模拟与真实scRNA-seq上优于现有方法，但其假设依赖独立性与线性，潜在混杂因素可能影响估计 [7]。
- 局部晚期直肠癌类器官活体生物库在III期临床试验共临床设计中与患者新辅助化放疗反应高度匹配，预测准确率84.43%、灵敏度78.01%、特异性91.97%，但样本来源单一、需更多验证 [8]。
- SCOPE整合AI图像分析的类器官活力评估与类器官生长追踪及数学建模，提出GV评分与CCTR两个新指标，将药物反应分为细胞毒、细胞静止加细胞毒、延迟细胞毒、细胞静止四类 [9]。
- Trellis用高多重质谱流式在单细胞水平检测>2500个CRC PDO与CAF对临床治疗的PTM信号、DNA损伤、细胞周期与凋亡，结果显示凋亡罕见且患者特异，CAF可通过促进proCSC向revCSC转变保护癌细胞抵抗化疗，与以凋亡/活力为主要终点的药筛范式形成张力 [10][11]。
- 一项系统综述与荟萃分析纳入411对患者-模型配对（267 PDX、144 PDO），患者与匹配模型总体治疗反应一致率为70%，PDX与PDO无显著差异，提示两者在转化研究中互补，但需更多前瞻性研究才能给出确定性推荐 [12]。
- EL-PERTURB采用分层分布外（OOD）划分，在必需基因和全基因组Perturb-seq筛选数据上对6类架构的20个扰动预测模型做压力测试，指出现有基准多依赖随机划分而掩盖系统性失效模式，模型在真实OOD条件下泛化失败 [13]。

## 1 背景与定义

类器官与模式生物虚拟响应建模的边界，需要从「扰动—读出—预测」三要素同时界定。仅做类器官构建或培养方案优化、没有扰动与建模成分的工作不属此列；纯细胞系上的扰动预测归入虚拟细胞方向；单一基因敲除的常规表型描述亦不纳入。本方向的核心特征在于：扰动施加于三维类器官、器官芯片或完整模式生物（小鼠、斑马鱼、线虫、果蝇），读出覆盖单细胞、空间、影像与表型多个层次，并带有明确的预测或建模目标——无论是预测扰动后的转录状态、组织形态结局、药物敏感性，还是跨物种迁移到人的响应。**这一界定使本方向区别于以细胞系为载体的虚拟细胞预测，也区别于以描述为主的发育生物学图谱工作**：前者缺少组织尺度与微环境，后者缺少扰动与预测成分。综述性证据亦将类器官平台的瓶颈归结为批次差异、纵向读出稀疏与规模化障碍，并据此提出以虚拟细胞为最小可执行单元、向类器官尺度扩展的数字孪生框架 [14]，这一定位与本方向的组织尺度预测目标一致。

从演化脉络看，本方向经历了从「能否筛」到「读出什么」的迁移。早期工作以类器官存活率或终点活力作为扰动读出，随后CRISPR筛选被直接搬入三维类器官并以单细胞或调控网络读出替代存活率，人胃肿瘤类器官中建立的切割、CRISPRi、CRISPRa与单细胞全套筛选体系即属此列 [2]；空间维度上，Perturb-FISH将扰动与转录组的空间联合读取推进到3D组织层面 [4]，而Stereo-seq类器官空间全转录组基准则提供了跨多类器官的参照数据 [15]。与此同时，读出手段从终点活力扩展到延时成像、纳米机械振动、PTM信号与钙瞬变等多模态动态表征 [16][17]，扰动效应的统计归因也从相关性描述转向因果配对与最优传输推断 [7]。**读出的多模态化与归因的因果化，是本方向近年的两条主要演化轴线**，二者共同把问题从「筛出命中」推向「解释响应并外推」。

跨物种迁移构成第三条演化轴线，其技术路线从同源基因对齐逐步扩展到序列表征、知识注入与生成式建模。CellOT以神经最优传输从非时间分辨的未配对单细胞数据学习扰动响应映射，并在跨物种LPS响应任务上验证 [18]；SATURN耦合基因表达与蛋白语言模型嵌入，以宏基因概念绕开一对一同源映射，在哺乳动物图谱与蛙、斑马鱼胚胎数据上实现跨物种注释迁移 [19]；LucaCell进一步以预训练mRNA序列嵌入替代静态基因注释，支持无手动映射的跨物种注释 [20]；GeneCompass则在人鼠单细胞上注入启动子、GRN、基因家族与共表达四类先验知识，微调后覆盖扰动预测与剂量响应任务 [21]。空间维度上，Nicheformer与BrainBeacon分别把预训练扩展到空间转录组与跨物种全脑空间数据 [22][23]。**这些路线共同指向一个判断：跨物种迁移的瓶颈正从「基因标识如何对齐」转向「保守状态能否支撑扰动响应的定量外推」**，而各工作报告的物种范围、任务类型与基准集合不同，尚无法据此判断优劣。

核心问题可归纳为三组相互纠缠的张力。其一是读出层次的可比性：调控网络、通路趋同、空间表达、PTM信号与机械振动各自捕捉不同时间尺度与分子层次的响应，彼此之间缺少统一基准，同一「类器官+筛选」框架下的读出层次差异使结果难以横向比较 [1][2]。其二是归因的可靠性：单细胞噪声与dropout使低丰度转录本估计困难，因果配对方法依赖独立性与线性假设，微环境（如CAF）对扰动响应的调节又可能使以凋亡或活力为终点的判读产生系统性偏差 [7][10]。其三是外推的可验证性：PDO药敏与临床反应的对应已在多癌种中检验，但证据多来自观察性研究、样本量有限，建立率与周转时间仍影响临床落地 [24]；而基础模型路线的评测显示，**无模型在统一框架下全面占优，排名随模态、预处理与指标选择而变** [25]，扰动预测在分层分布外划分下亦暴露泛化失效 [13]。**评测设计本身会决定模型是否显得有效，这是当前方向最需要正视的方法学问题**。

由此，本方向的边界可进一步明确为：它不追求单一模态的最优预测，而要求在组织或个体尺度上把扰动、读出与预测三者闭合；它不排斥细胞系层面的方法借鉴，但要求最终验证落在类器官、器官芯片或模式生物体系；它既包含实验端的筛选与平台工程 [26]，也包含计算端的迁移、归因与基准建设 [27]。**在这一界定下，跨物种迁移到人、类器官药敏与患者结局对应、以及支撑上述任务的数据资源与评测，构成该方向不可分割的三个组成部分**，而非彼此独立的分支。

## 2 方法学


### 2.1 类器官与器官芯片扰动建模

类器官扰动建模的第一条主线是把CRISPR筛选直接搬进三维类器官，并以单细胞或调控网络读出替代传统的存活率读出。OSCAR在小鼠与人肝内胆管类器官中开展单细胞CRISPR筛选，以调控网络活性为读出，鉴定出**c-Fos扰动加速肝细胞分化成熟**、Ubr5缺失起相反作用，并按调控效应排序；其局限在于单细胞噪声与dropout使低丰度转录因子难以准确估计 [1]。人胃肿瘤类器官（TP53/APC双敲）中则建立了切割、CRISPRi、CRISPRa与单细胞筛选的全套体系，用于顺铂基因-药物互作，鉴定出DNA修复通路的转录组趋同，并发现**蛋白岩藻糖化与顺铂敏感性关联**及TAF6L在DNA损伤恢复期增殖中的作用 [2]。宫颈鳞癌方向把单细胞转录组、类器官CRISPR-Cas9筛选与AI肽设计串联，在前瘤类器官中锁定**NF1为恶性转化首要抑制因子**，其缺失将5~10年癌变压缩至3~6个月，NF1恢复诱导凋亡，AI设计的NF1模拟肽可降低肿瘤负荷 [3]。这三项工作共享「类器官+筛选」框架，但读出层次不同：调控网络、通路趋同与表型转化，彼此尚无可比性。

空间维度上的扰动读出由Perturb-FISH推进：该方法将MERFISH与gRNA原位扩增结合，在THP1巨噬细胞LPS响应体系中验证敲除效应与Perturb-seq一致，并揭示**细胞密度和邻居扰动对基因回路的影响**，进一步在ASD风险基因CRISPRi筛选中同步记录钙活动与表达，并在肿瘤异种移植3D组织中展示适用性；其限制是gRNA仅20bp难以像mRNA一样tiling、需原位扩增，3D组织应用仍有限 [4]。与之互补的是类器官空间转录组基准工作：Stereo-seq被系统用于多种干细胞来源类器官（脑、心肌、心瓣膜、肾、肺、软骨、造血），优化了poly-L-赖氨酸包被与通透条件，评估UMI/基因捕获，保留5种类器官分析、4种用于区域分析，并与E13.5小鼠头与21 PCW小鼠心脏参考组织比较；造血与悬浮肾类器官存在转录扩散、单细胞注释困难 [15][28]。空间读出与扰动读出的结合目前仍主要在细胞系与异种移植层面完成，类器官内的原位扰动-空间联合分析尚缺。

形态发生素与发育轨迹的扰动则更多依赖多重化与纵向设计。人神经类器官的多重单细胞转录组筛选显示，**形态发生素的时序、浓度与组合强烈影响类器官细胞类型与区域组成**，且细胞系和神经诱导方法影响响应；研究对比了微流控浓度梯度与多孔板静态浓度两种施加方式 [5]。皮层脑类器官方面，作者比较了在类器官生成时混合细胞系的mosaic策略与单细胞建库前混合的下游策略，并开发SCanSNP去卷积进行基因型识别，两种范式均可重建神经发育轨迹并把遗传变异与发育轨迹表型关联，覆盖50/100/300天；局限是成本与工作量大、批次间变异，且尚未系统应用于类器官 [29]。在扰动策略优化上，DiRL把分化建模为目标条件序列决策问题，在iPSC来源类器官数据上训练智能体导航基因表达潜空间，**对随机扰动胜率69%**，并恢复Wnt与Hedgehog通路调控因子的顺序调控，价值函数重现伪时间排序；其真实生物验证仍有限 [6]。DynaVelo则从单细胞多组学学习基因表达与转录因子motif活性的联合动态，以生成式神经常微分方程对向量场做计算机扰动，重现野生型小鼠生发中心B细胞的体内分叉动态，揭示Arid1a和Ctcf杂合缺失下的动态变化并恢复已知TF-基因边 [30]；该工作基于B细胞而非类器官，提示动力学建模的可迁移性尚待验证。

扰动效应的统计推断本身构成一个独立子问题。CINEMA-OT用独立成分分析与功能依赖统计分离混杂与处理相关因素，再以加权最优传输做因果细胞配对，在模拟与真实scRNA-seq上优于现有方法，并用于气道类器官病毒感染/烟雾及PBMC细胞因子组合刺激分析；其假设依赖独立性与线性，潜在混杂因素可能影响估计 [7]。这与OSCAR所指出的低丰度转录本估计困难形成呼应：两者都受单细胞噪声与dropout制约，但一个从实验设计端（调控网络读出）缓解，一个从统计端（因果配对）缓解。综述性证据亦指出，早期scRNA-seq嵌入模型与基础模型在实验生物学家中应用有限，而大规模单细胞图谱的积累使AI在庞大数据背景下解读新数据集的需求变得明确，单细胞表观/多组学检测与Perturb-seq带来新的建模机会 [31]。

药效与药物反应的表征是类器官扰动建模中证据最密集的方向，且呈现从终点活力测定向动态、多模态读出的迁移。临床预测方面，局部晚期直肠癌类器官活体生物库在III期临床试验共临床设计中与患者新辅助化放疗反应高度匹配，**预测准确率84.43%、灵敏度78.01%、特异性91.97%**，但样本来源单一、需更多验证 [8]。头颈鳞癌方向建立HPV阴性HNSCC的PDO，开发基于Hover-Net架构与ResNet50骨干的单细胞CNN分类器TransferNet-PDO，结合H&E与全外显子测序，可区分肿瘤与正常PDO、保留原发肿瘤克隆结构含低频亚克隆，并对顺铂、西妥昔单抗、仑伐替尼、放疗及放化疗显示临床相关敏感性；局限是PDO模型仍相对不成熟、正常上皮或基质细胞过度生长、肿瘤异质性与克隆性难以跨传代保持 [32]。多组学嵌入路线整合135个结直肠癌与胰腺癌PDO的WES、bulk RNA-seq与药敏数据，训练机器学习模型预测药物AUC，并在嵌入空间中识别**KRAS抑制剂敏感或耐药富集的分子邻域** [33]。

动态读出方面，SCOPE整合AI图像分析的类器官活力评估与类器官生长追踪及数学建模，提出**GV评分与CCTR两个新指标**，将药物反应分为细胞毒、细胞静止加细胞毒、延迟细胞毒、细胞静止四类，用以捕捉时间与剂量依赖的表型动态 [9]。结直肠癌类器官的明场图像profiling在31360张图像上识别出囊性与实性两个形态亚型，囊性活性更高，深度生成模型预测凋亡强度与真值的相关达**0.91**，并以scRNA-seq验证细胞异质性；样本来源与泛化性未充分验证 [34]。视网膜类器官的深度学习预测则采集988个类器官、117249张明场延时图像，在RPE与晶状体组织可见出现前很早期预测其发生与大小及整体形态相似性，明确组织结局决定时间窗；监督深度学习需大量标注高质量数据集是其限制 [35]。PDO延时显微视频路线用SAM分割与DI-NOv2处理帧、注意力机制融合时空特征预测ATP，结果优于非时间分辨方法，可实时评估单PDO药物反应，但未提及临床验证且依赖ATP金标准 [36]。胃癌方向的AFM纳米机械振动检测结合CNN分类，**pM级紫杉醇即可检测振动变化且早于形态改变，CNN分类准确率97%**，但依赖AFM设备、通量有限、临床样本验证规模有限 [16]。

微环境与异质性对扰动响应的调节是另一条争议线索。Trellis用高多重质谱流式在单细胞水平检测**>2500个CRC PDO与CAF**对临床治疗的PTM信号、DNA损伤、细胞周期与凋亡，提出树基治疗效应分析方法；结果显示靶向细胞周期阻断和DNA损伤效应常见，而**凋亡罕见且患者特异**，CAF可通过促进proCSC向revCSC转变保护癌细胞抵抗化疗 [10][11]。这与以凋亡/活力为主要终点的药筛范式形成张力：若凋亡在类器官中本就罕见且患者特异，则单纯活力终点可能低估或错判药物效应。异质性耐药方面，微流控STO阵列从单细胞来源构建数千STO并同焦面培养，与多细胞来源类器官MTO比较，识别耐药STO及差异表达基因，候选药再验证有效；通量与标准化仍受限，单细胞来源代表性需更多临床验证 [37]。人肿瘤组织层面，急性切片培养结合microwell scRNA-seq在7例GBM手术标本的500μm切片上于24小时内完成多药扰动，去卷积细胞类型特异药物反应并保留肿瘤微环境与异质性，但样本量小、短期培养可能无法反映长期治疗反应 [38]。

工程化平台决定了上述扰动实验的可扩展性。自动化微流控系统兼容Matrigel，支持数百个培养的动态组合药物处理、长期培养与实时监测，降低试剂与人工消耗，但系统复杂性与通量仍受凝胶和微流控限制 [26]。心脏类器官方向，微图案化生成230个类器官、7种几何设计，采集收缩运动与钙瞬变10项变量，结合流形学习、无监督聚类与集成学习，发现AI流程可无偏降低异质性并识别形状决定生理属性；仅分化第20天、样本量与几何设计有限、未验证长期功能 [17]。电生理读出方面，LWD-Miniscope以长工作距离微型荧光显微镜整合heart-on-a-chip，实现芯片上人心脏类器官钙瞬变的高时空分辨率成像与刺激，分辨率达**228 lp/mm@60帧/秒**，用以替代劳动密集、低通量且不适用于3D类器官的传统MEA与膜片钳 [39]。成熟度是心脏类器官建模的前置约束：短暂激活AMPK与ERR可诱导转录组、蛋白质组、收缩功能与代谢能力的稳健成熟，MK8722+DY131使cTnI显著升高、**TNNI3比例达18%（约20周胎儿心脏）**，DM-hCOs可建模复杂疾病并用于药物测试，但成年心脏特性仍未完全实现、长期电起搏有毒性 [40]。

疾病建模与候选基因优先级排序展示了扰动模型的下游用途。Leigh综合征方向基于脑类器官scRNAseq建立细胞类型特异性深度学习药物重定位算法，并在ΔSHY酵母中筛选2250种FDA药物，两条路线独立收敛于唑类化合物，其中sertaconazole和talarozole促进神经定向并挽救Leigh中脑类器官异常生长率与乳酸释放；局限是依赖已有scRNAseq数据、酵母与人类差异、需进一步临床验证 [41]。这两项工作共同点在于把类器官扰动模型作为基因组学候选的过滤层，差异在于一个以药物重定位为出口、一个以基因优先级为出口，且前者跨物种交叉验证、后者依赖大规模家系遗传证据。

综合来看，类器官扰动建模已从「能否筛」转向「读出什么、如何归因、能否外推」三个相互纠缠的问题：读出层面，调控网络、空间转录组、PTM信号、纳米机械振动与延时成像各自捕捉不同时间尺度与分子层次的响应，尚无统一基准；归因层面，CINEMA-OT的因果配对与Trellis的树基分析分别针对混杂与微环境效应，但都受限于假设或体内验证不足；外推层面，PDO临床预测的准确率数字来自特定试验队列，多组学嵌入与基础模型路线则受队列规模与系统验证不足制约，而空间转录组在类器官中的RNA捕获效率低于参考组织、悬浮类器官注释困难等技术瓶颈，直接限制了扰动-空间联合建模的可行性。

### 2.2 模式生物扰动响应模型

在模式生物扰动响应建模中，通用表格基础模型与专用架构的对比提供了跨尺度评估的参照。TabICL 与 TabPFN 在四个互补评估设置中与 PRESAGE、scGPT、scLAMBDA、STACK、Prophet 等专用模型比较，覆盖五个 Perturb-seq 数据集、CD4+ T 全基因组 CRISPR 与斑马鱼图谱；结果显示表格基础模型在细胞水平跨类型预测持平或更优，在伪 bulk 扰动预测持续优于专用基线，在胚胎组成预测具竞争力 [27]。该工作同时指出未覆盖所有生物尺度，专用模型在部分任务仍可能更优 [27]。

跨物种单细胞框架则把扰动与疾病轨迹重建结合。一项研究整合人晚期稳定与不稳定斑块单细胞数据及多时间点小鼠模型，鉴定富集于不稳定病变的 **PIM 单核细胞群**，并从其转录组衍生 **362 基因血液特征**，再用可解释深度学习筛选 **20 基因 panel** 区分不稳定与稳定病例 [42]；但该摘要中 AUC 数值不完整、临床验证规模未明 [42]。另一项工作构建猕猴、狨猴与小鼠小脑皮层的单细胞空间转录组图谱，发现灵长类特异 Purkinje 细胞和分子层中间神经元亚型及 GRID2 表达差异，区域选择性基因表达在灵长类主要位于颗粒层、小鼠位于 Purkinje 层，且基因表达梯度与清醒 fMRI 功能连接梯度匹配 [43]。这两项研究分别侧重疾病轨迹预测与进化功能比较，均未明确数据公开性与功能验证深度 [42][43]。

### 2.3 跨物种迁移

跨物种迁移在单细胞扰动响应建模中首先面临数据配对与物种基因标识不统一的问题。CellOT 用神经最优传输从非时间分辨的未配对单细胞数据学习控制态与扰动态之间的映射，并在黑色素瘤药物响应、狼疮与胶质瘤患者活检、**跨物种 LPS 响应**及造血命运演化任务上优于线性潜空间位移类方法，但其局限在于依赖未配对数据假设，且需捕获训练队列异质性才能泛化到新患者 [18]。与之相对，CAME 将参考与查询物种的表达矩阵及同源基因映射编码为异质细胞-基因图，支持一对多/多对多同源关系并提取基因模块，在 **649 对跨物种数据集**的系统评估中优于六种基准方法，但依赖同源基因映射质量，跨物种转录组差异与测序深度不一致仍影响整合 [44]。这两条路线分别从扰动分布映射和细胞类型标签转移切入，前者关注响应预测、后者关注注释对齐，尚未在同一任务上直接比较。

为绕开固定基因标识与同源映射的限制，一批工作转向蛋白或 mRNA 序列表征。SATURN 耦合基因表达与蛋白语言模型嵌入，引入宏基因概念，在**哺乳动物 335,000 细胞 9 组织**图谱及蛙与斑马鱼胚胎数据上实现跨物种注释迁移，优于基于序列相似性/一对一同源的方法，但依赖蛋白语言模型嵌入质量，宏基因可解释性受初始注释影响 [19]。LucaCell 则以预训练 mRNA 序列嵌入替代静态基因注释，将表达离散分箱并用 Transformer 编码，在 **8500 万人/鼠单细胞**上预训练，支持无手动映射的跨物种注释、无对齐微生物嵌入，并预测流感病毒载量，其局限是依赖预训练序列嵌入且未覆盖所有物种与数据模态 [20]。UCE 走自监督路线，在无标注细胞图谱上训练，构建含 **3600 万细胞、1000+ 细胞类型、8 物种**的 Integrated Mega-scale Atlas，新细胞无需再训练或微调即可映射，但全文未获取、局限未明确 [45]。序列中心与自监督路线都声称减少对同源映射的依赖，但各自依赖的表征来源不同，证据中缺少它们之间的直接对照。

知识注入与物种覆盖范围构成另一条分歧线。GeneCompass 在 scCompass-126M 的 **1.017 亿人/鼠单细胞**上预训练，整合启动子、GRN、基因家族和共表达四类先验知识，微调后在细胞注释、扰动预测、剂量响应与 GRN 推断等任务达到或接近 SOTA，但主要限于人和鼠，且知识注入依赖先验质量 [21]。mouse-Geneformer 基于 **1089 个数据集、过滤前 1.19 亿细胞**构建 mouse-Genecorpus-20M，评估细胞类型分类与 in silico 扰动并探索跨物种应用，但仅用健康野生型小鼠数据，跨物种应用需进一步验证 [46]。Nicheformer 在超 **1.1 亿细胞、5383 万空间细胞、73 组织**的 SpatialCorpus-110M 上预训练，在空间依赖下游任务上系统性优于 Geneformer、scGPT、UCE、CellPLM 等，并可将空间背景迁移至解离 scRNA-seq 数据，其指出的问题是现有单细胞基础模型未考虑空间关系 [22]。BrainBeacon 进一步聚焦脑空间转录组，基于 **1.33 亿空间分辨细胞**、人/猕猴/狨猴/小鼠四物种五平台数据，实现跨物种脑细胞类型与解剖区域对齐并揭示衰老相关空间调控机制，但全文未获取、局限未明确 [23]。这些模型在物种数、组织与模态覆盖上差异明显，且基准集合各不相同，难以据此判断优劣。

面向虚拟细胞生成与跨物种比较图谱的工作则提供了另一类证据。Speciesformer 将进化表征学习与虚拟细胞状态生成结合，在含 **1.31 亿细胞**的 SpeciesCorpus 上预训练，目标是学习可迁移的细胞状态与状态转变，并区分保守生物学原理与物种、组织及细胞环境特异变异，其针对的是现有单细胞基础模型多局限于单物种、判别任务或特定生成形式的问题 [47]。在比较图谱层面，Microwell-seq 整合小鼠、斑马鱼、果蝇等多生命阶段超 **260 万单细胞**并联合公开数据覆盖 15 物种，发现结构炎症与线粒体功能障碍为衰老常见标志，激活线粒体代谢可缓解小鼠衰老表型，但部分物种与组织覆盖有限、跨物种注释依赖参考数据 [48]；人鼠小胶质细胞图谱整合 **>20 万小胶质细胞**的 scRNA-seq 与空间转录组，识别稳态、干扰素响应、吞噬/激活等保守亚型及高表达 APOE、TREM2、GPNMB 的保守 LAM 状态，并基准比较 anchor-based 与 deep manifold alignment 整合方法，但属已有数据二次分析，可能受批次和模态整合限制 [49]。总体而言，跨物种迁移已从同源基因对齐扩展到序列嵌入、知识注入与生成式建模，但各工作报告的物种范围、任务类型与基准不同，保守状态能否支撑跨物种扰动响应的定量外推，现有证据尚未给出统一答案。

### 2.4 虚拟组织与数字孪生建模

类器官平台虽已重塑体外人类生物学研究，但仍受批次差异、纵向读出稀疏和规模化障碍的制约 [14]。为此，该综述提出**人工智能虚拟类器官（AIVOs）**框架，亦称硅基类器官，即在计算空间中实例化的类器官尺度数字孪生，以虚拟细胞（并在适当时以虚拟类器官）作为最小可执行单元 [14]。AIVOs 将多模态与纵向测量融合为通用状态表征，并利用受生物物理先验约束的虚拟仪器来模拟检测 [14]。

在架构上，该框架以**数据层—模型层—交互层**为主线，整合多模态数据与计算模型，并与物理类器官及临床决策形成闭环耦合 [14]。其中，**虚拟干细胞、功能细胞和肿瘤细胞**被提出可作为可复用基元，用于连接单细胞表征与类器官乃至患者尺度的模拟 [14]。该工作同时指出，类器官对 Matrigel 的依赖、批次差异大、手动操作、终点测量以及伦理成本与可扩展性限制，构成了现有平台的瓶颈 [14]。

## 3 数据资源与基准

在发育与疾病建模方向，基准资源主要围绕单细胞参照图谱与扰动表型门户展开。针对iPSC来源脑类器官存在区域身份、成熟状态和细胞组成异质性的问题，有研究构建了覆盖人海马发育过程的**单细胞图谱**，并以此作为连续发育参照来校准家族性阿尔茨海默病（fAD）脑类器官中的神经发育相关扰动，强调fAD突变对早期海马发育的影响需在统一发育参照下解读 [50]。另一类资源侧重基因扰动的多组学表型整合：**MorPhiC数据门户**汇集bulk与单细胞RNA-seq、Perturb-seq、SLAM-seq、染色质可及性和代谢组学等多类数据，第4版扩展至人iPSC及胚状体、类器官和分化模型中**300余个基因**的扰动，采用靶向DNA、RNA和蛋白的互补策略，并以基因中心导航整合相关数据 [51]。

面向药物响应预测，**CODERData**整合**18个**经协调的多组学与药物响应数据集，覆盖细胞系、患者来源异种移植和离体类器官三类癌症模型系统，以联邦方式更新，旨在为预测算法提供可溯源的训练与验证资源 [52]。与前述以发育参照或基因扰动为中心的基准不同，该资源聚焦跨模型系统的药敏数据协调；但其摘要未说明模型系统间异质性校正与批次效应处理细节，跨系统可比性仍有待明确 [52]。

## 4 与临床响应的对应

患者来源类器官（PDO）与临床治疗反应的对应关系，已在多癌种中通过回顾性与前瞻性研究得到检验。在转移性胃肠癌中，来自I/II期临床试验患者的PDO活体生物库显示，类器官分子谱与原肿瘤高度相似，可用于定义癌症治疗反应[53]。在转移性结直肠癌的前瞻性研究中，PDO测试对伊立替康为基础治疗的活检病灶反应预测准确率**>80%**，且未误分类不应治疗的患者[54]。针对结直肠癌肝转移的前瞻性观察队列则纳入**30例患者、39个类器官**，评估PDTO药敏与指南推荐治疗客观反应的一致性[55]。系统综述指出，PDO作为预测生物标志物需满足分析效度、临床效度和临床效用，建立率与周转时间仍影响临床落地[24]。

在妇科肿瘤中，卵巢癌PDO的临床对应证据较为集中。23例卵巢癌患者的**36个**全基因组特征PDO保留了原肿瘤基因组特征，并重现患者对新辅助卡铂/紫杉醇的反应，**88%**患者对至少一种药物高响应[56]。在初治晚期上皮性卵巢癌中，**21例**患者来源类器官重现原发肿瘤组织病理与分子特征、维持肿瘤异质性且突变谱一致，用于预测化疗与PARP抑制剂反应[57]。一项纳入**191个卵巢癌类器官**（来自123例患者）的研究进一步显示，原发肿瘤来源类器官预测准确性最高，转移灶次之，腹水来源较低[58]。高级别浆液性卵巢癌的长期培养平台则聚焦药敏纵向稳定性与耐药测试，但长期药敏稳定性仍需验证[59]。

在消化道与乳腺肿瘤中，类器官的预测价值与生物标志物策略相互交织。胰腺癌**30例**PDO经WGS、RNA-seq和组织学表征并测试**76种**药物，重现肿瘤特征并揭示临床未利用的敏感性，如PRMT5抑制剂EZP015556对MTAP阴性及部分阳性肿瘤有效[60]。胃癌研究从**73例**患者建成**57个**类器官（成功率**78%**），结合RNA-seq、药敏、PDOX模型及患者实际治疗反应验证其预测化疗反应的能力[61]。乳腺癌方面，研究利用I-SPY2临床试验患者数据构建仅以类器官可检测生物标志物为输入的预测模型，对**26个**乳腺癌类器官进行**386化合物10剂量**筛选，耐药模型筛选出的方案在亚型匹配患者中显示生存获益[62]。

中枢神经系统肿瘤的对应研究强调类器官优于传统分子标志物。胶质母细胞瘤研究从**55例**患者建立**59份**GBO，GBO药物敏感性检测与无进展生存强相关，且比MGMT启动子甲基化状态更准确预测替莫唑胺个体反应，并鉴定lazertinib为有效候选药物[63]。基于iPSC脑类器官共培养的IPTO系统覆盖成人、儿童和转移性脑肿瘤，在前瞻性队列中预测患者特异药物响应及耐药机制[64]。骨肉瘤**23份**样本的PDO研究则显示类器官可预测新辅助化疗反应与长期生存，但化疗后残留肿瘤增殖能力低、缺乏验证的功能性指标[65]。

在预测方法学上，传统药敏指标与多参数、计算模型之间存在争议。肺癌研究针对AUC/IC50准确性有限的问题开发多参数CODRP方法，整合AUC、类器官生长率与癌症分期，在PFS预后分析中优于传统AUC方法[66]。计算模型方面，PharmaFormer基于自定义Transformer架构与迁移学习，用类器官药物反应数据微调后在TCGA肿瘤队列预测临床反应，显著优于SVR、MLP、RF、KNN和Ridge等经典方法，但类器官药物基因组数据有限[67]。

跨模型比较为类器官的定位提供了参照。一项系统综述与荟萃分析纳入**411对**患者-模型配对（**267 PDX、144 PDO**），患者与匹配模型总体治疗反应一致率为**70%**，PDX与PDO无显著差异，敏感性、特异性及预测值相当；PDO应答者无进展生存延长，而PDX仅在低偏倚风险配对中成立，提示两者在转化研究中互补，但需更多前瞻性研究才能给出确定性推荐[12]。总体而言，现有证据多来自观察性研究、样本量有限，体外药敏与临床相关性的验证程度在不同癌种间差异明显[60][24]。

## 5 评测、可复现性与争议

单细胞与空间基础模型的评测正从单一任务走向统一框架，但结论高度依赖评测条件。统一框架对 **Nicheformer、CellPLM、scGPT-spatial、GenePT、scELMo、Novae** 六个模型在 scRNA-seq、空间转录组和 Perturb-seq 上评估零样本与持续预训练聚类、监督注释、标记基因一致性和扰动预测，发现**无模型全面占优**，排名随模态、预处理、token 化、生物先验、域偏移和指标选择而变，模型对域偏移脆弱且可解释性有限 [25]。VCBench 则把四个虚拟细胞框架整合为七个能力维度，用五个基础模型与预注册线性/KNN 基线在五个可测维度上对比，发现**基线在 5 个可测维度中的 4 个匹配或超越所有基础模型**，仅 TranscriptFormer 在跨模态 RNA-蛋白预测上以 Pearson 提升 **53%** 领先，同时多尺度整合与 in silico 实验无法端到端测试，跨模态结果存在污染警告 [68]。

扰动预测的泛化性争议更为直接。EL-PERTURB 采用分层分布外（OOD）划分，在必需基因和全基因组 Perturb-seq 筛选数据上对 **6 类架构的 20 个扰动预测模型**做压力测试，指出**现有基准多依赖随机划分而掩盖系统性失效模式**，模型在真实 OOD 条件下泛化失败 [13]。这与前述统一框架中扰动预测表现随条件波动的观察方向一致，但两者划分策略与评测范围不同，不能直接比较数值；共同指向的是评测设计本身会决定模型是否显得有效。

## 6 空白与趋势

综合现有证据，类器官与模式生物虚拟响应建模正处在从「单点预测」向「可迁移、可评测、可闭环」演进的阶段，但各子方向的发展并不均衡，空白集中在跨尺度整合与评测标准化两处。以下按趋势与空白分条陈述。

1. **从终点活力读出转向动态、多模态与机制性读出，但读出之间缺乏统一基准。** 证据显示，药效表征已从ATP/活力终点扩展到延时成像预测凋亡（相关0.91）[34]、纳米机械振动在pM级药物下早于形态改变检出（CNN准确率97%）[16]、GV评分与CCTR指标区分细胞毒与细胞静止[9]，以及PTM信号与DNA损伤的多重质谱流式读出[10]。但Trellis同时指出**凋亡在CRC PDO中罕见且患者特异**，提示以凋亡/活力为终点的范式可能系统性错判药物效应；而调控网络[1]、空间转录组[15]、机械振动与延时成像各自捕捉不同时间尺度与分子层次，**尚无跨读出的统一基准或可比指标**，这是明显的空白。

2. **扰动-空间联合读出仍停留在细胞系与异种移植层面，类器官内原位联合分析缺位。** Perturb-FISH实现了扰动与转录组的空间联合读取并揭示邻居扰动效应，但其3D组织应用有限、gRNA仅20bp难以tiling[4]；类器官空间转录组基准虽已用Stereo-seq系统分析多种类器官并优化包被与通透条件，却指出**造血与悬浮肾类器官存在转录扩散、单细胞注释困难**[15][28]。两者尚未在类器官内合流，**类器官内的原位扰动-空间联合建模是明确空白**。

3. **跨物种迁移已从同源基因对齐扩展到序列嵌入、知识注入与生成式建模，但保守状态能否支撑扰动响应的定量外推尚无统一答案。** CellOT用神经最优传输做跨物种LPS响应映射[18]，SATURN以蛋白语言模型嵌入实现跨物种注释迁移[19]，LucaCell以mRNA序列嵌入绕开固定基因ID[20]，GeneCompass注入四类先验知识覆盖1.017亿人鼠细胞[21]，Speciesformer进一步以生成式建模学习可迁移细胞状态[47]。但这些工作报告的物种范围、任务类型与基准各不相同，**缺少在同一扰动预测任务上的直接对照**；跨物种迁移目前多用于注释对齐与状态比较，**用于扰动响应定量外推的证据薄弱**。

4. **基础模型评测揭示「无模型全面占优」与OOD泛化失败，评测设计本身成为关键变量。** 统一框架评估六个单细胞/空间模型发现排名随模态、预处理、token化与指标选择而变，模型对域偏移脆弱[25]；VCBench发现基线在5个可测维度中的4个匹配或超越所有基础模型[68]；EL-PERTURB以分层OOD划分压力测试20个扰动预测模型，指出**现有基准多依赖随机划分而掩盖系统性失效模式**[13]。三者划分策略与范围不同、数值不可直接比较，但共同指向**评测设计决定模型是否显得有效**，而面向类器官与模式生物扰动响应的**专用OOD基准仍缺位**。

5. **类器官药敏与临床对应的证据密集但异质性大，计算模型与类器官数据的闭环尚不完整。** 多癌种PDO预测准确率数字（直肠癌84.43%[8]、卵巢癌88%患者可找到有效药物[56]、PDX/PDO总体一致率70%[12]）来自不同队列与终点，系统综述强调需满足分析效度、临床效度与临床效用，建立率与周转时间仍影响落地[24]。方法学上，PharmaFormer用类器官数据微调后迁移至TCGA[67]，多组学嵌入识别KRAS抑制剂敏感/耐药分子邻域[33]，但**类器官药物基因组数据有限**、CODERData的跨模型系统异质性校正细节未明[52]，**从类器官扰动数据到患者结局的端到端可溯源闭环仍是空白**。

6. **虚拟类器官框架已提出，但可复用基元与物理类器官的闭环耦合尚属概念。** AIVOs框架以数据层—模型层—交互层为主线，提出虚拟干细胞、功能细胞与肿瘤细胞作为可复用基元连接单细胞表征与类器官乃至患者尺度模拟，并与物理类器官和临床决策闭环耦合[14]。但该框架同时指出类器官对Matrigel的依赖、批次差异、终点测量与可扩展性限制构成瓶颈[14]；现有证据中**尚无工作真正实现「虚拟基元—物理类器官—临床决策」的闭环验证**，心脏类器官的成熟度约束（TNNI3比例达18%，约20周胎儿心脏，成年特性未完全实现）[40]进一步限制了高保真虚拟器官的构建。

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 类器官与器官芯片扰动建模 | 朝阳 | 近两年占比 **54%**、CNS 占比 **27%**，但方法未收敛：既有临床预测验证（[8]，630 引，患者来源类器官预测放化疗响应），也有微流控自动化组合药筛平台（[26]，367 引），以及 2025 年才出现的 CRISPR 筛选 + 空间转录组联合读出（[4]）；读出模态从药敏表型扩展到空间组学，说明建模对象仍在扩张而非收敛。 |
| 2.2 模式生物扰动响应模型 | 证据不足 | 雷达样本仅 **3** 篇、中位引用 **1**，且内容分散：跨物种小脑皮层单细胞空间图谱（[43]）与表格基础模型做跨体系扰动预测（[27]）分属不同问题，无法据此判断方法是否收敛；[42] 为会议摘要，证据强度低。 |
| 2.3 跨物种迁移 | 成熟（方法层）/ 朝阳（应用层） | 方法层已收敛为通用工具：神经最优传输做单细胞扰动响应预测（[18]，364 引）与单细胞/空间基础模型（[22]，180 引；[45]，188 引）构成可复用底座；但跨物种细胞图谱资源仍在建设（[48]），且近两年占比仅 **36%**，说明「迁移到人」的具体任务尚未被大规模验证。 |
| 2.4 虚拟组织与数字孪生建模 | 证据不足 | 雷达样本仅 **1** 篇（[14]，AI 虚拟类器官，16 引），无第二篇独立证据支撑阶段判断；概念提出早于系统验证。（引用少于 2 篇证据，不下阶段结论） |
| 3 数据资源与基准 | 证据不足 | 3 篇均无年份/引用信息（[50]、[51]、[52]），其中泛癌多组学药敏数据集（细胞系+类器官）与 MorPhiC 资源显示资源层正在补齐，但样本不足以判断阶段。 |
| 4 与临床响应的对应 | 成熟 | 方法范式已固定为「患者来源类器官药敏 → 临床结局对应」，且被多癌种重复验证：胃肠转移癌（[53]，1852 引）、结直肠化疗（[54]，694 引）、胰腺癌个体化药筛（[60]，403 引）、系统综述式生物标志物评估（[24]）；增量为主，新意需靠心脏/血管类器官或建模成分。 |
| 5 评测、可复现性与争议 | 萌芽 | 全部为 2026 年新出、引用 **1** 或 0：单细胞/空间基础模型统一基准（[25]）、VCBench 多维基准（[68]）、以及明确指出遗传扰动预测模型在分布外失效的严格基准（[13]）；争议刚被形式化，尚无共识结论。 |

## 整体判断

这个方向整体处于**朝阳期偏后段、局部已成熟**：类器官药敏→临床对应（2.1/4）方法范式已收敛、以增量验证为主；跨物种迁移的**算法底座**（最优传输、单细胞基础模型）已成熟可复用，但「跨物种响应迁移到人」这一具体任务仍缺大规模验证；虚拟组织/数字孪生（2.4）与评测争议（5）刚萌芽。雷达样本中近两年占比 **55%**、CNS 占比 **23%**，但样本 n=69 且受检索词影响，只能说明该方向近期活跃、高影响力出口存在，不能推出领域规模。

**窗口期判断：约 12–18 个月。** 依据是 2026 年已出现针对扰动预测模型分布外失效的严格基准（[13]）和基础模型统一基准（[25]），意味着「随便训个模型报高 AUROC」的窗口正在关闭；同时泛癌多组学药敏数据集（[52]）与类器官+空间 CRISPR 读出（[4]）刚把「数据+评测」的地基铺好，先占位者能定义任务。

**最大不确定性有三条**：① 类器官药敏与患者结局的对应在 2.1/4 中已被反复验证但多为回顾性、样本量有限，前瞻性临床效用是否成立决定该方向能否从「预测」走到「决策」；② 跨物种迁移的评测标准尚未统一，分布外泛化失败（[13]）可能使现有基础模型在真实扰动上大幅掉点；③ 模式生物扰动模型（2.2）在雷达样本中证据极少（n=3），无法判断是真实空白还是检索覆盖不足——若是前者则是机会，若是后者则是陷阱。

## 接下来怎么做

1. **切入「类器官 + 空间/单细胞扰动响应」的建模与评测，而不是再做药敏相关性。** 用公开的患者来源类器官药敏数据（[8]、[54]）叠加泛癌多组学药敏数据集（[52]），以 CRISPR 筛选 + 空间转录组联合读出（[4]）为任务模板，产出「扰动→空间响应」的预测模型与可复现评测脚本。现在做的理由：临床对应层已成熟（[60]），增量空间在**读出模态升级**，且该联合读出 2025 年才出现，方法未收敛。

2. **把跨物种迁移做成「响应迁移」而非「细胞嵌入迁移」。** 以神经最优传输（[18]）和单细胞/空间基础模型（[22]、[45]）为底座，用跨物种细胞图谱（[48]）与跨物种小脑空间图谱（[43]）做小鼠/斑马鱼→人的扰动响应对齐，产出「同源映射 + 响应迁移」的基准任务。现在做的理由：底座成熟可直接复用，但迁移任务本身未被大规模验证，且表格基础模型已被证明在跨体系扰动预测上有竞争力（[27]），说明门槛在数据与任务设计而非算力。

3. **抢占评测与可复现性这一节，作为博后的低成本高杠杆产出。** 直接针对 [13] 指出的分布外失效，在类器官/模式生物扰动数据上构建 OOD 划分（按药物类别、按物种、按时间点），并与 [25]、[68] 的通用基准对齐口径，产出「领域专用 benchmark + 失效模式分析」。现在做的理由：该节全部为 2026 年新出、引用 **1** 或 0，尚无共识，先定义划分方式者获得话语权；且这类工作可直接复用你现有的单细胞多模态建模管线。

4. **优先做心脏/血管类器官方向，避开肿瘤类器官的红海。** 纳入标准明确心脏/血管类器官优先，而雷达样本中 2.1/4 的高引证据几乎全为肿瘤（[53]、[60]），心血管侧仅有会议摘要级证据（[42]）。用公共心血管单细胞/空间数据 + 类器官药敏数据做剂量/时间响应建模，产出心血管类器官扰动响应预测。现在做的理由：肿瘤侧已成熟（增量为主），心血管侧证据稀薄意味着竞争少，且与「类器官 + 多组学」合作项目天然契合。

5. **把虚拟组织/数字孪生当作 6–12 个月的探索性副线，不押主注。** 目前仅 [14] 一篇概念性工作（16 引），可用它作为框架引用，结合 [22] 的空间基础模型做「类器官空间响应 → 虚拟组织切片」的小规模 demo，产出方法论文或公共数据 demo。现在做的理由：萌芽期进入成本低、易形成差异化叙事；但证据不足（n=1），不宜作为主攻方向，等 2.2/2.4 出现第二、三篇独立验证后再决定是否加注。

## 参考文献

1. In-organoid single-cell CRISPR screening reveals determinants of hepatocyte differentiation and maturation.. Genome biology 2023. https://doi.org/10.1186/s13059-023-03084-8
2. Large-scale CRISPR screening in primary human 3D gastric organoids enables comprehensive dissection of gene-drug interactions.. Nature communications 2025. https://doi.org/10.1038/s41467-025-62818-3
3. Single-Cell Analysis Guides Organoid CRISPR Screening to Reveal NF1 as a Gatekeeper of Cervical Squamous Malignant Transformation.. Cancer Research 2026. https://doi.org/10.1158/0008-5472.CAN-25-5315
4. Simultaneous CRISPR screening and spatial transcriptomics reveal intracellular, intercellular, and functional transcriptional circuits.. Cell 2025. https://doi.org/10.1016/j.cell.2025.02.012
5. Decoding morphogen patterning of human neural organoids with a multiplexed single-cell transcriptomic screen. bioRxiv 2024. https://doi.org/10.1101/2024.02.08.579413
6. Reinforcement learning enables single-cell foundation models to learn cellular differentiation. bioRxiv 2025. https://doi.org/10.64898/2025.12.09.693267
7. Causal identification of single-cell experimental perturbation effects with CINEMA-OT.. Nature methods 2023. https://doi.org/10.1038/s41592-023-02040-5
8. Patient-Derived Organoids Predict Chemoradiation Responses of Locally Advanced Rectal Cancer.. Cell Stem Cell 2019. https://doi.org/10.1016/j.stem.2019.10.010
9. Systematic modeling of phenotypic drug response profiles in patient-derived organoids. bioRxiv 2026. https://doi.org/10.64898/2026.07.29.741618
10. Trellis tree-based analysis reveals stromal regulation of patient-derived organoid drug responses.. Cell 2023. https://doi.org/10.1016/j.cell.2023.11.005
11. Trellis Single-Cell Screening Reveals Stromal Regulation of Patient-Derived Organoid Drug Responses. bioRxiv 2023. https://doi.org/10.1101/2022.10.19.512668
12. Comparative analysis of patient-derived organoids and patient-derived xenografts as avatar models for predicting response to anti-cancer therapy.. Cancer Treatment Reviews 2026. https://doi.org/10.1016/j.ctrv.2026.103190
13. Genetic Perturbation Prediction Models Fail Out-of-Distribution: A Rigorous Benchmark and Systematic Evaluation.  . https://doi.org/10.64898/2026.10.16.759604
14. Artificial Intelligence Virtual Organoids (AIVOs).. Bioactive materials 2025. https://doi.org/10.1016/j.bioactmat.2025.12.030
15. Application of spatial transcriptomics across organoids for a high-resolution, spatial whole-transcriptome benchmarking dataset. iScience 2026. https://doi.org/10.1016/j.isci.2026.115827
16. Deciphering Anti‐Cancer Drug Efficacy Through Nanomechanical Vibrations in Living Gastric Cancer Organoids. Advancement of science 2026. https://doi.org/10.1002/advs.76878
17. Design optimization of geometrically confined cardiac organoids enabled by machine learning techniques.. Cell reports methods 2024. https://doi.org/10.1016/j.crmeth.2024.100798
18. Learning single-cell perturbation responses using neural optimal transport. bioRxiv 2021. https://doi.org/10.1038/s41592-023-01969-x
19. Toward universal cell embeddings: integrating single-cell RNA-seq datasets across species with SATURN. Nature Methods 2024. https://doi.org/10.1038/s41592-024-02191-z
20. LucaCell: a sequence-centric foundation model for cross-species single-cell analysis. bioRxiv 2026. https://doi.org/10.64898/2026.09.08.750024
21. GeneCompass: deciphering universal gene regulatory mechanisms with a knowledge-informed cross-species foundation model.. Cell research 2024. https://doi.org/10.1038/s41422-024-01034-y
22. Nicheformer: a foundation model for single-cell and spatial omics. bioRxiv 2024. https://doi.org/10.1038/s41592-025-02814-z
23. BrainBeacon: A Cross-Species Foundation Model for Single-cell Resolved Brain Spatial Transcriptomics. bioRxiv 2025. https://doi.org/10.1101/2025.07.08.663729
24. Patient-derived organoids as a predictive biomarker for treatment response in cancer patients. npj Precision Oncology 2021. https://doi.org/10.1038/s41698-021-00168-1
25. Harmonised benchmarking of foundation models for single-cell and spatial transcriptomics reveals context-dependent generalisation.  2026. https://arxiv.org/abs/2607.17227
26. Automated microfluidic platform for dynamic and combinatorial drug screening of tumor organoids. Nature Communications 2020. https://doi.org/10.1038/s41467-020-19058-4
27. Tabular Foundation Models Are Competitive Cellular Perturbation Predictors Across Biological Scales. bioRxiv 2026. https://doi.org/10.64898/2026.06.28.735106
28. Application of spatial transcriptomics across organoids: a high-resolution spatial whole-transcriptome benchmarking dataset. bioRxiv 2026. https://doi.org/10.1101/2025.05.04.651803
29. Multiplexing cortical brain organoids for the longitudinal dissection of developmental traits at single-cell resolution.. Nature methods 2024. https://doi.org/10.1038/s41592-024-02555-5
30. Deep dynamical models of single-cell multiomic velocities predict loss-of-function and rescue perturbations in B cells.. Nature biotechnology . https://doi.org/10.1038/s41587-026-03348-1
31. Emerging frontiers for AI in single-cell genomics.. Molecular cell . https://doi.org/10.1016/j.molcel.2026.09.014
32. Integrating artificial intelligence-driven digital pathology and genomics to establish patient-derived organoids as new approach methodologies for drug response in head and neck cancer.. Oral oncology 2025. https://doi.org/10.1016/j.oraloncology.2025.107742
33. Abstract 494: Multi-omics patient-derived organoid embeddings predict targeted therapy response and KRAS inhibitor sensitivity.. Cancer Research 2026. https://doi.org/10.1158/1538-7445.am2026-494
34. Image-based profiling and deep learning reveal morphological heterogeneity of colorectal cancer organoids. Comput. Biol. Medicine 2024. https://doi.org/10.1016/j.compbiomed.2024.108322
35. A deep learning-based computational pipeline predicts developmental outcome in retinal organoids.. PLoS biology 2026. https://doi.org/10.1371/journal.pbio.3003597
36. Spatio-Temporal Analysis of Patient-Derived Organoid Videos Using Deep Learning for the Prediction of Drug Efficacy. 2023 IEEE/CVF International Conference on Computer Vision Workshops (ICCVW) 2023. https://doi.org/10.1109/ICCVW60793.2023.00425
37. Single-Cell-Derived Tumor Organoid (STO) arrays on a microfluidic chip for personalized drug screening to address heterogeneity-induced drug resistance in colorectal cancer. Microsystems & Nanoengineering 2025. https://doi.org/10.1038/s41378-025-01068-1
38. Deconvolution of cell type-specific drug responses in human tumor tissue with single-cell RNA-seq. Genome Medicine 2020. https://doi.org/10.1186/s13073-021-00894-y
39. Heart‐on‐a‐Miniscope: A Miniaturized Solution for Electrophysiological Drug Screening in Cardiac Organoids. Small 2024. https://doi.org/10.1002/smll.202409571
40. Maturation of human cardiac organoids enables complex disease modeling and drug discovery.. Nature cardiovascular research 2025. https://doi.org/10.1038/s44161-025-00669-3
41. Accelerating Leigh syndrome drug discovery through deep learning screening in brain organoids.. Nature communications 2026. https://doi.org/10.1038/s41467-026-71391-2
42. Abstract 4372183: Cross-species single-cell reconstruction of atherosclerosis reveals predictive monocytes for acute coronary events. Circulation 2025. https://doi.org/10.1161/circ.152.suppl_3.4372183
43. Cross-species single-cell spatial transcriptomic atlases of the cerebellar cortex. Science 2024. https://doi.org/10.1126/science.ado3927
44. Cross-species cell-type assignment from single-cell RNA-seq data by a heterogeneous graph neural network. bioRxiv 2021. https://doi.org/10.1101/gr.276868.122
45. Universal Cell Embeddings: A Foundation Model for Cell Biology. bioRxiv 2026. https://doi.org/10.1101/2023.11.28.568918
46. Mouse-Geneformer: A deep learning model for mouse single-cell transcriptome and its cross-species utility. bioRxiv 2024. https://doi.org/10.1371/journal.pgen.1011420
47. Speciesformer learns conserved cellular states for cross-species generative virtual cell modeling.  . https://doi.org/10.64898/2026.09.22.752128
48. Construction of a cross-species cell landscape at single-cell level. Nucleic Acids Research 2022. https://doi.org/10.1093/nar/gkac633
49. Single-Cell Atlas of Microglia Reveals Conserved and Divergent Cell Populations in Mouse and Human Brain 2255696. Journal of Immunology 2026. https://doi.org/10.1093/jimmun/vkag141.278
50. A lifespan single-cell atlas of the human developing hippocampus benchmarks familial Alzheimer's disease brain organoids..  . https://doi.org/10.64898/2026.09.18.752796
51. The molecular phenotypes of null alleles in cells (MorPhiC) data resource.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1238
52. A pan-cancer harmonized multi-omic drug response dataset for cell lines, organoids, and xenografts.  . https://doi.org/10.64898/2026.12.16.773118
53. Patient-derived organoids model treatment response of metastatic gastrointestinal cancers. Science 2018. https://doi.org/10.1126/science.aao2774
54. Patient-derived organoids can predict response to chemotherapy in metastatic colorectal cancer patients. Science Translational Medicine 2019. https://doi.org/10.1126/scitranslmed.aay2574
55. Prospective comparison of patient-derived organoid drug screening with standard guideline recommendations for colorectal cancer liver metastasis.. Journal of Clinical Oncology 2026. https://doi.org/10.1200/jco.2026.44.16_suppl.e15609
56. Patient-Derived Ovarian Cancer Organoids Mimic Clinical Response and Exhibit Heterogeneous Inter- and Intrapatient Drug Responses.. Cell Reports 2019. https://doi.org/10.1101/2019.12.12.19014712
57. Patient-derived organoids predict responses to chemotherapy and PARP inhibitors in advanced ovarian cancer. Journal of Translational Medicine 2026. https://doi.org/10.1186/s12967-025-07112-y
58. Patient-derived ovarian cancer organoids as platforms for predicting platinum resistance and screening tumor stem cell inhibitors.. Drug resistance updates 2026. https://doi.org/10.1016/j.drup.2026.101411
59. Longitudinal prediction of drug response in high-grade serous ovarian cancer organoid cultures aligning with clinical responses. bioRxiv 2024. https://doi.org/10.1016/j.jare.2025.08.009
60. Pancreatic cancer organoids recapitulate disease and allow personalized drug screening. Proceedings of the National Academy of Sciences of the United States of America 2019. https://doi.org/10.1073/pnas.1911273116
61. Personalized drug screening using patient-derived organoid and its clinical relevance in gastric cancer.. Cell reports. Medicine 2024. https://doi.org/10.1016/j.xcrm.2024.101627
62. Biomarker-guided responses in patient-derived organoids predict effective therapies in breast cancer. Cell Reports Medicine 2026. https://doi.org/10.1016/j.xcrm.2026.102973
63. Patient-derived organoids predict personalized drug response and reveal alternative therapeutic options in glioblastoma. Cell Reports Medicine 2026. https://doi.org/10.1016/j.xcrm.2026.102850
64. Individualized patient tumor organoids faithfully preserve human brain tumor ecosystems and predict patient response to therapy.. Cell stem cell 2025. https://doi.org/10.1016/j.stem.2025.01.002
65. Personalized prediction of chemotherapy efficacy in osteosarcoma through patient-derived organoids: correlation with survival and tumor proliferation potential. Journal of experimental & clinical cancer research : CR 2025. https://doi.org/10.1186/s13046-025-03541-1
66. Abstract 2503: Lung cancer organoid-based diagnostic response prediction (CODRP) for predicting anticancer drug response and progression-free survival. Cancer Research 2026. https://doi.org/10.1158/1538-7445.am2026-2503
67. PharmaFormer predicts clinical drug responses through transfer learning guided by patient derived organoid. npj Precision Oncology 2025. https://doi.org/10.1038/s41698-025-01082-6
68. VCBench: A Multi-Dimensional Benchmark for Single-Cell Foundation Models. bioRxiv 2026. https://doi.org/10.64898/2026.06.18.733146
69. AI-driven framework modeling perturbation in brain organoids reveals candidate genes for autism. bioRxiv 2026. https://doi.org/10.64898/2026.08.22.746387
