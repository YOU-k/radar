# 人群健康与多组学 AI · 方向背景报告

证据 129 篇 · 覆盖度 0.85 · 第 18 轮 · 更新 2026-12-06 · 数字核验删句 2

## 本次变更

- 新增 [80] A next-generation electronic frailty index leveraging deep learning on unstructured health records extends risk prediction across the full frailty spectrum: a population-based study in Finland.
- 新增 [8] Removing genetic effects on plasma proteins enhances their utility as predictive disease biomarkers.

## 摘要（TL;DR）

- Delphi-2M 改造GPT架构建模疾病进展与竞争风险，在UK Biobank 40万参与者上训练、在丹麦登记数据中验证，词汇覆盖1000多种ICD-10诊断并纳入性别、BMI、吸烟、饮酒和死亡，可同时预测千余种疾病的未来发生率并模拟终身轨迹[1]。
- Foresight 强调自由文本的价值，利用占约80%的非结构化记录，在结构化与文本混合输入上覆盖18类SNOMED概念，支持日/周/月多时间分辨率预测[2]。
- Foresight-England 的243M参数解码器在约6100万人纵向EHR上从头训练，但NHS England暂停数据访问导致定量结果无法导出，仅留下分词、训练与评估的方法学模板[3]。
- ALADYNOULLI 在三个生物库逾68.3万人、348种疾病上识别出21个可复制特征，跨队列组成保留中位80%，亚型Cohen's d达4.25，基于特征的GWAS发现151个全基因组显著位点[4]。
- EHR-MPC 训练生成式EHR患者数字孪生预测干预下的临床轨迹，再用模型预测控制在推理时规划脓毒症治疗，在Mass General Brigham 8家医院ICU队列上离线策略性能与强化学习基线相当、模拟性能更优[5]。
- 基于All of Us 297,861人、12项生物标志物3年轨迹特征的LightGBM模型，AUROC为0.797，优于静态汇总的0.755（P<0.001），匹配分析为0.727对0.680，并可提前3–12个月持续预测（AUROC 0.768–0.740），但缺乏外部队列验证[6]。
- UK Biobank Pharma Proteomics Project 在54,219名参与者、2,923种蛋白中报告14,287个主要遗传关联，81%为既往未报道，并精细映射出29,420个独立信号[7]。
- 对94种高遗传度血浆蛋白做遗传校正后，88%的显著蛋白-疾病对关联更强，相当于所需样本量中位减少30%，96对效应显著不同的配对中95对校正后更强[8]。
- 48个已发表及新建CHD PRS在AOU、PMBB、UCLA三个生物库171,095人中的评估显示，群体水平表现相似的PRS在个体层面一致性差（ICC与Light κ低）[9]。
- 在27个UKB性状上，AlphaGenome与Borzoi衍生注释增加位点发现但低于baselineLD（中位1.8%、3.8%对5.1%），GPN-Star甚至减少发现[10]。

## 1 背景与定义

人群健康与多组学 AI 的边界，首先由“人群尺度”与“多模态纵向”两个条件共同划定。它区别于单中心临床预测模型的地方在于，建模对象是生物样本库级别的队列——UK Biobank 约 50 万深度表型参与者[11]、All of Us 计划至少 100 万人[12]、FinnGen 基于 224,737 人插补基因型与 1,932 个终点[13]、丹麦国家登记自 1965 年以来的纵向医疗数据[14]——而非数百人的单病种队列。它区别于纯遗传关联研究的地方在于，EHR 诊断时间序列、血浆蛋白组/代谢组/甲基化与胚系遗传被放在同一建模框架内，目标从“发现关联”转向**疾病风险与轨迹的生成式预测、共病结构发现、亚型识别与跨队列复现**。综述亦指出，大型人群队列正从描述性关联转向机制发现、精细风险分层与遗传导向的治疗开发[15]。因此，纯影像 AI、无公开数据也无代码的预测模型、单病种临床评分改良，均落在本方向之外。

演化脉络可以沿三条相互交织的线索理解。第一条是**EHR 表示学习的序列化**：BEHRT 把患者历史视为医学概念序列，用 Transformer 学习个体表示预测未来诊断[16]；Med-BERT 将 BERT 迁移到 ICD 序列，先自监督预训练再微调，显示预训练在标注样本有限时收益更明显[17]；此后 Foresight 引入占约 80% 的自由文本并支持多时间分辨率[2]，Delphi-2M 以 GPT 式架构在 UK Biobank 训练、丹麦登记验证，覆盖 1000 多种 ICD-10 诊断并模拟终身轨迹[1]，Foresight-England 则把规模推到约 6100 万人纵向 EHR，但因数据访问暂停未能导出定量结果[3]。这条线索的核心问题始终是：**序列模型能否从登记编码中区分“预测能力”与“临床可用性”**，现有工作多自述不宜直接用于临床决策支持[1][2]。

第二条线索是**共病结构与亚型的潜变量建模**。年龄依赖主题模型 ATM 在 UK Biobank 282,957 样本上识别 52 种共病异质性疾病，并在 All of Us 211,908 样本中验证，发现 18 个亚型的 PRS 显著异于同病其他亚型[18]；ALADYNOULLI 以贝叶斯生成框架联合建模纵向诊断、年龄与多基因风险，在三个生物库逾 68.3 万人、348 种疾病上识别 21 个可复制特征，跨队列组成保留中位 80%，并由此发现 151 个全基因组显著位点[4]。这类工作把“共病”从计数式合并症指数推进为**可遗传、可复现的低维结构**，但聚类数预设、EHR 记录质量与生物学机制验证仍是共同短板[18]。与之并行的是任务无关表征与多任务学习，如 MiGHT-EHR 用异质时序图加多任务学习在 MIMIC-III/IV 四任务上平均超越 SOTA，但仅用两个 MIMIC 数据集、未提外部验证[19]。

第三条线索是**多组学与遗传的整合层级不断下移**：从 pQTL 图谱定位“变异—蛋白”关系，到蛋白组/代谢组评分对接疾病终点，再到把组学时钟用于人群健康结局验证。UKB-PPP 在 54,219 人、2,923 种蛋白中报告 14,287 个主要遗传关联、81% 为既往未报道[7]；血浆蛋白组图谱在 53,026 人中给出 168,100 个蛋白-疾病关联，183 种疾病判别 AUC>0.80，并通过 pQTL 确定 474 个因果蛋白[20]；三国生物库 700,217 人的 NMR 代谢组评分实现跨库重复[21]。这条线索的核心问题是**因果举证强度与预测增益并不等价**：pQTL 加 MR 支持靶点发现，而遗传校正后 88% 的显著蛋白-疾病关联反而更强、所需样本量中位减少 30%[8]，说明“剥离遗传成分”与“定位因果靶点”服务于不同目的，不能互相替代。

当前方向的核心问题可归纳为四组张力。其一是**规模与可验证性的张力**：模型参数量与训练队列从数万推到数千万人[3]，但跨队列外部验证仍集中在少数有登记链接的队列，且 Foresight-England 的定量结果因数据访问暂停而无法导出[3]。其二是**群体判别与个体一致性的张力**：48 个冠心病 PRS 在三个生物库 171,095 人中群体表现相似，个体层面一致性却很差[9]，提示多组学评分的群体 AUC 增益未必转化为个体风险判断的一致性。其四是**生成与仿真的评估缺口**：EHR-MPC 的离线策略性能与强化学习相当、模拟性能更优[5]，NOAH 支持反事实干预模拟但外部泛化待验证[22]，生成式数字孪生与真实临床之间仍缺公认的评测框架。

由此，本方向的边界可作如下界定：**纳入**以万人级以上队列为基础、整合 EHR 纵向序列与至少一类组学或遗传信息的建模工作，包括生成式轨迹预测、共病与亚型结构发现、pQTL 驱动的机制与靶点推断、组学衰老时钟的人群结局验证，以及支撑上述工作的公开数据资源、基准与评测框架[23][24]；**排除**单中心小样本关联、无公开数据与代码的纯预测模型、无方法学新意的单病种评分改良，以及未与组学/EHR 联合的纯影像 AI。需要强调的是，这一边界并非按模型复杂度划线，而是按**是否在人群尺度上可复现、是否把多模态纵向信息纳入同一推断链条**划线——这也正是该方向当前最实质的方法学争议所在。

## 2 方法学


### 2.1 生成式疾病轨迹模型

生成式疾病轨迹建模的主流路线是把纵向电子健康记录（EHR）当作序列，用自回归或Transformer架构学习疾病自然史。**Delphi-2M** 改造GPT架构建模疾病进展与竞争风险，在UK Biobank 40万参与者上训练、在丹麦登记数据中验证，词汇覆盖1000多种ICD-10诊断并纳入性别、BMI、吸烟、饮酒和死亡，可同时预测千余种疾病的未来发生率并模拟终身轨迹[1]。**Foresight** 则强调自由文本的价值，利用占约80%的非结构化记录，在结构化与文本混合输入上覆盖18类SNOMED概念，支持日/周/月多时间分辨率预测[2]。两者都声明当前形式不宜直接用于临床决策支持，且均依赖登记编码，存在记录与人群偏倚[1][2]。规模化的尝试是 **Foresight-England**：243M参数解码器在约6100万人纵向EHR上从头训练，但NHS England暂停数据访问导致定量结果无法导出，仅留下分词、训练与评估的方法学模板[3]，这与前述已报告验证结果的模型形成明显落差。

第二条路线把生成模型与潜变量结构结合，用于亚型发现和遗传发现。**ALADYNOULLI** 以贝叶斯生成框架联合建模纵向EHR诊断、年龄与多基因风险，用概率混合而非混合概率的形式容纳共病与慢性病，在三个生物库逾68.3万人、348种疾病上识别出21个可复制特征，跨队列组成保留中位80%，亚型Cohen's d达4.25，基于特征的GWAS发现151个全基因组显著位点，包括单性状分析遗漏的心血管关联[4]。与之互补的是VADeSC-EHR，将变分自编码器与Weibull混合生存分布直接整合，使聚类与风险建模同步进行，从而识别兼具不同诊断轨迹和时间-事件特征的患者亚群[25]；AD/PD研究则用Transformer嵌入加K-means，在CPRD Aurum逾10万患者中识别亚型并在UK Biobank外部验证，5年随访显示亚型间死亡与住院预后差异并与基因型关联[26]。这一组工作共享的局限是聚类数需预设或依赖EHR记录质量，生物学机制仍待验证[25][26]。

第三条路线把生成模型用作可干预的仿真器，服务于治疗决策与风险分层。**EHR-MPC** 训练生成式EHR患者数字孪生预测干预下的临床轨迹，再用模型预测控制在推理时规划脓毒症治疗，在Mass General Brigham 8家医院ICU队列上离线策略性能与强化学习基线相当、模拟性能更优[5]。GenEHR以自回归生成模型学习诊断、用药、检验值和操作等多模态病史并显式建模就诊间隔，将通用患者表征与参数高效的有监督适配结合，在五个大型EHR队列中完成17种癌症风险分层验证[27]。NOAH进一步主张时间感知与多模态原生处理，基于MIMIC家族559M事件、299,000患者训练，支持自回归预测、零样本分类与反事实干预模拟，但外部泛化尚待验证[22]。这类工作的共同争议在于评估依赖离线数据与仿真，与真实临床之间仍有距离[5]。

还有一类工作把轨迹特征或统一表征范式作为建模对象，而非直接生成事件序列。基于All of Us 297,861人、12项生物标志物3年轨迹特征的LightGBM模型，AUROC为**0.797**，优于静态汇总的0.755（P<0.001），匹配分析为0.727对0.680，并可提前3–12个月持续预测（AUROC 0.768–0.740），但缺乏外部队列验证[6]。**LifeLong Digital Twin** 将Life Events组织为每日Health States并累积为Lifelong Health Context，配套Agent Harness整合多模态证据，在25个疾病终点、3类任务上评估4个语言模型，16个模型-读出比较全部优于基线，疾病识别F1从0.422升至0.504（Context）和0.515（Harness），相对增益19.4%和22.0%，但作者自述缺乏配对不确定性与消融，未确立统计显著性[28]。MiGHT-EHR则以异质时序图加多任务学习处理EHR的异质实体与共享依赖，在MIMIC-III/IV四任务上平均超越SOTA，局限是仅用两个MIMIC数据集、未提外部验证[19]。这些结果说明轨迹信息的增益在多个队列中可复现，但证据强度受制于验证范围与统计严谨性，尚不足以与前述大规模生成模型直接比较优劣。

### 2.2 多组学与遗传整合

多组学与遗传整合的第一条主线是把血浆蛋白组当作基因型与疾病之间的中介层，用 pQTL 定位建立“变异—蛋白—疾病”的可追溯链条。UK Biobank Pharma Proteomics Project 在 **54,219 名参与者、2,923 种蛋白**中报告 **14,287 个主要遗传关联，81% 为既往未报道**，并精细映射出 **29,420 个独立信号** [7]；同一队列的罕见变异分析在 49,736 人中检出 **5,433 个罕见基因型-蛋白关联，81% 为既往 GWAS 未检出**，基因水平 1,962 个关联，STAB1/STAB2 分别对应 77 和 41 个蛋白关联 [29]。这两项工作共同说明常见与罕见变异对蛋白丰度的影响都远超早期 pQTL 研究的覆盖范围，且 **PTV 信号 99.4% 与蛋白降低相关**，为后续因果推断提供了方向性约束 [29]。

在 pQTL 之上，多项研究尝试把蛋白关联推进到疾病机制与靶点。UKB-PPP 框架下，全基因组 2 型糖尿病 PGS 关联 **648 个蛋白，其中 617 个复制**，分区 PGS 则指向不同生物过程的蛋白集 [30]。更大规模的血浆蛋白组图谱在 53,026 人中给出 **168,100 个蛋白-疾病关联和 554,488 个蛋白-性状关联**，**183 种疾病判别 AUC>0.80**，并通过 pQTL 确定 **474 个因果蛋白**与 37 个药物重定位机会 [20]。脑老化方向则用 MRI 脑龄差 GWAS 结合 eQTL/pQTL 的 MR 与共定位，优先 **7 个可成药基因**并重发现 13 种有临床试验证据的潜在药物 [31]。这些结果的方法差异值得注意：蛋白组图谱类工作以关联广度与判别力为目标，而 PGS-蛋白与脑龄研究更依赖 MR 假设，二者对“因果”的举证强度并不等同。

蛋白比值与结构变异两类“非标准”遗传信号补充了单蛋白 pQTL 的盲区。基于 UKB Olink **1,463 种蛋白、54,000 余样本**的比值 GWAS 复制 **4,248 个 rQTL**，覆盖 2,821 个蛋白对，显著 p-gain 蛋白对富集已知互作 **7.6 倍**，比值 GWAS 较单蛋白 GWAS 新增 **24.7%** 遗传信号 [32]。长读长参考面板插补的结构变异与 VNTR 在 54,306 人中合计解释蛋白丰度遗传力约 **8.0%**，**123 种蛋白主要由 SV 驱动**，并鉴定 8,065 个 SV-蛋白与 4,101 个 VNTR-蛋白独立关联 [33]。此外，蛋白水平的 cis-by-trans 上位效应映射识别出以 **ABO 为中心**的稳健互作网络 [34]，提示加性 pQTL 模型之外仍有系统性交互结构。

跨祖源比较是这一领域争议最集中的地方。ARIC 中欧裔与非裔的 cis-pQTL 多数重叠（欧裔 2,004、非裔 1,618 种蛋白有 cis 关联），但非裔样本缩小了可信集并发现人群特异位点 [35]；MHC 区多祖先映射在 2,920 种蛋白中检出 13 个 cis、606 个 trans 关联，多数跨祖源一致，同时发现东亚人群 EDAR 的祖先富集关联 [36]。性别分层分析则显示 **69.1% 蛋白存在性别差异**，而遗传效应对蛋白的影响跨性别高度相似，仅 103 个 sd-pQTL [37]。这些结果共同指向一个判断：蛋白组的遗传架构在人群间大体共享，但效应量、可信集与低频变异可及性存在祖源与性别依赖的差异，简单把欧洲队列的 pQTL 外推并不可靠。

将蛋白组与疾病终点直接对接的预测研究，普遍以多基因评分为对照基线。三国生物库 **700,217 人**的 NMR 代谢组研究训练 12 种疾病 Cox 模型，多数纳入超过半数 **36 个代谢标志物**，并实现跨三库重复 [21]；UKB 血浆 NMR 图谱覆盖 **118,461 人、249 个指标**与 700 多种疾病的患病、发病、死亡关联，并在 THL Biobank 3 万余人重复验证 [38]。蛋白端，中国 4,000 名成人联合 Olink 与 SomaScan 测逾 9,500 种蛋白，识别 **23 个心肌梗死蛋白标志物**，在 **37,187 名欧洲人**中外部验证并提升区分度与重分类 [39]；癫痫方向在 5.3 万人中定量 2,923 种蛋白、随访最长 15 年，识别 **116 种相关蛋白**，以 NEFL（**HR=2.03**）和 GDF15（**HR=1.73**）为首 [40]。这些数字均来自各自研究内部的对照，不宜跨队列直接比较高低。

一个反直觉但方法学意义明确的发现是：去除蛋白的遗传成分反而增强其作为疾病标志物的效用。对 94 种高遗传度血浆蛋白做遗传校正后，**88% 的显著蛋白-疾病对关联更强**，相当于所需样本量中位减少 **30%**，96 对效应显著不同的配对中 95 对校正后更强 [8]。这与 pQTL 用于因果靶点发现的方向并不矛盾：遗传校正剥离的是稳定遗传决定的部分，保留的是更接近疾病进程的动态成分，二者服务于不同目的。类似地，PULSE 用纵向自监督从稀疏常规血检生成代谢组与蛋白组，生成代谢组优于所有基准方法，生成蛋白组对 **6 种常见病 AUC 达 0.72–0.83**，接近真实蛋白组数据 [41]，说明多组学整合的价值也可能体现在“补全”而非“测量”上。

代谢组与暴露组的整合进一步扩展了“遗传之外”的解释份额。UKB 暴露组全关联在 **492,567 人**中识别 25 个与死亡和蛋白组衰老时钟相关的独立暴露，并发现环境暴露对死亡与 25 种年龄相关病的解释度常高于基因组 [42]。All of Us 中 10,043 人的 5,416 种血浆蛋白与 100 多种环境暴露的关联显示，蛋白暴露特征在不同人群和社会经济阶层间基本一致，**仅 <1% 蛋白存在显著跨人群异质性**，BMI 为例外且瘦素关联异质性最高 [43]。这些工作把“多组学与遗传整合”从变异-分子-疾病的单向链条，扩展为遗传、暴露、代谢物与疾病的多向通路解析。

APOE 与痴呆方向提供了多模态中介分析的范例：整合神经影像 **58,876 人**、血浆蛋白组 **51,623 人**、代谢组 **267,627 人**，用多变量 logistic 估计 APOE4 剂量反应风险并结合反事实因果中介分析，区分全因痴呆、阿尔茨海默病与血管性痴呆的共享及特异中介通路 [44]。跨祖源的 APOE 全表型分析在 All of Us **367,757 人、六个遗传祖源群体**中测试 2,632 个表型，识别 **27 个 APOE 相关表型**，集中于神经与脂质性状，其中 5 个脂质性状女性效应更大、9 个关联具祖源特异性 [45]。这两项研究共同说明，同一遗传因子的多组学下游在不同疾病亚型与不同祖源中并不一致，中介路径需要分病种、分人群估计。

QTL 图谱的规模与精细度在 All of Us 多组学队列中达到新量级：蛋白组 10,043 人、转录组 9,043 人的 e/s/pQTL 分析共检出 **182,246 个 QTL**，**54,255 个精细定位到罕见变异**，其中 **59.4%（32,235 个）解析为单一因果变异**，罕见变异效应更易受祖源限制、跨分子层重复，并富集于已知孟德尔疾病基因（**OR=1.4**）和获批药物靶点 [46]。这一结果与 UKB 罕见变异 pQTL 的“81% 为新”形成呼应，但两者在祖源构成与分子层覆盖上不同，不能直接比较发现数量。值得注意的是，非加性效应在蛋白组中同样普遍：正交等位基因重编码框架在最多 **399,943 名 UKB 个体、2,906 种血浆蛋白**中发现约三分之一同源基因-蛋白关系呈非线性剂量效应，且该方法在 HWE 偏离下保持校准（**λGC=0.94**），而标准重编码出现膨胀（**λGC=78.3**）[47]。这提示以加性模型为主的 pQTL 目录可能系统性遗漏一部分真实遗传结构。

多组学评分的临床转化尝试集中在心血管领域。UKB **50,673 人**基于 999 种血浆蛋白构建疾病特异蛋白组评分并在 PURE **9,358 人**中验证，进一步整合 **2,279 个多基因评分和 479 个 DNA 甲基化评分**，构建针对心梗、房颤、心衰和心血管死亡的 4 种 MEGASCORE [48]。冠心病方向则把 526 个全基因组显著变异与 78 个 CAD 相关表型的关联做潜在因子分解，识别 **8 个遗传组分**并构建过程特异性 pPRS，在 UKB **458,905 人**中验证其能捕捉传统风险因素之外的生物学特征 [49]。与之对照，48 个已发表及新建 CHD PRS 在 AOU、PMBB、UCLA 三个生物库 **171,095 人**中的评估显示，群体水平表现相似的 PRS 在个体层面一致性差（ICC 与 Light κ 低）[9]。这一冲突值得强调：多组学评分在群体判别上的增益，未必转化为个体层面的一致风险判断。

多基因评分本身的方法学进展与局限，构成多组学整合不可回避的背景。BOLT-LMM 在 UKB 全部 **459K 欧洲样本**上保留相关个体运行，身高等效 **650K 样本**（有效样本 +93%），23 个性状独立位点由 5,839 增至 **10,759（+84%）** [50]；跨祖源荟萃在 7,271 个表型上新发现 **14,676 个**仅欧洲祖源分析未检出的位点 [51]。GBMI 覆盖 23 个生物库、**220 万人**、14 个疾病终点，统一表型与质控后提升发现能力 [52]，但其 PRS 评估显示 PRS-CS 总体优于 P+T，且欧洲 LD 面板预测精度相当或更高，原因在于参与者仍以欧洲祖源为主 [53]。All of Us **245,388 条全基因组序列**联合 UKB 开发 32 个性状的多血统 PRS，发现增加多样性提升部分性状精度，但最大化样本量并非普遍最优，PRS 精度随血统分歧线性下降、多血统训练可减缓 [54]。汉族人群的 TPMI **463,447 人**全表型 GWAS 与 PRS 建模在 TWB、UKB、All of Us 验证，证明汉族特异 PRS 优于欧洲为主模型 [55]。这些结果一致表明，跨祖源整合的收益是条件性的，取决于性状遗传结构、训练策略与目标人群，而非单纯样本量叠加。

在关联发现之外，一批方法学工作直接针对生物库规模数据的统计与计算瓶颈。SPA_GRM 用回顾性 SPA 控制样本亲缘关系，在 UKB **79 个纵向性状**中识别 **7,463 个遗传位点**，并与 TrajGWAS、REGENIE、ROADTRIP 等方法对比 [56]；fastGxE 控制多基因效应、多基因交互与噪声异质性，在大型生物库中实现 **32.98 倍以上**速度提升 [57]，但其另一版本摘要信息有限，未给出建模策略与定量结果 [58]。表型尺度问题则被两项工作从不同角度提出：一项在 UKB 32 个表型中发现幂变换可解释 **45%** 的多基因评分 G×E 信号，身高 G×性别效应随对数尺度消失 [59]；另一项 SIQReg 在 25 个性状中 **24 个拒绝默认尺度**，学到的尺度介于默认与对数之间，消除含 **97% 方差**数量性状位点的非加性信号 [60]。二者共同说明，许多被报告为交互或非加性的信号可能只是尺度选择的产物，这对多组学整合中“遗传效应”的解读构成直接约束。

外显子与罕见变异资源为上述整合提供了编码区基础。UKB 首批 **49,960 人**外显子释放约 400 万编码变异，**98.6% 频率低于 1%**，198,269 个预测 LOF，测序人群总体代表 UKB 但富集哮喘（**16.5% vs 13.5%**）[61]；UKB-ESC 首批 **200,643 人**约 1,000 万变异中 **84.5% 为编码**，LOF 453,733 个 [62]。更大规模分析在 **454,787 人**中发现 **8,865 个显著关联**，涉及 564 个基因、492 个表型、2,283 个基因-表型对，**91% 不能由常见变异 LD 解释**，81% 可复制 [63]；另一项在 281,104 人中识别 **632 个**全基因组显著 ExWAS 变异，并刻画 PTV 携带谱（96% 基因有杂合 PTV，20% 有纯合/半合 PTV）[64]；394,841 名欧洲裔的 4,529 个表型分析测试了 8,074,878 个单变异和 75,767 个基因-注释组 [65]。KASM 进一步在 UKB 与 All of Us 共 **786,871 人**外显子组、26 个复杂性状上整合 **35 个**蛋白结构与功能注释，以核函数刻画基因内等位基因效应的协变结构 [66]。这些资源与方法共同把罕见编码变异从“难以检出”推进到“可系统负荷检验”，但其欧洲裔主导（约 95%）的限制在多组学整合中同样存在。

非欧洲人群与特殊遗传结构的证据补充了欧洲中心视角的缺口。FinnGen **176,899 人**、2,444 个疾病表型的加性 GWAS 加隐性扫描显示，芬兰人群瓶颈效应导致的纯合子富集可提升隐性致病变异检出，并揭示同一变异在杂合与纯合状态下可呈不同疾病表型 [67]。UKB **472,228 人**芯片基因型的 CNV 全表型分析刻画了致病及未表征 CNV 位点效应，包括 16p11.2、22q11.2、9p23 及冠心病、高 BMI 相关基因关联 [68]。墨西哥城前瞻队列与 UKB 的克隆性造血比较在 **136,401 对 416,118 人**中发现 CH 在 MCPS 显著更少（**调整 OR=0.59**），且 MCPS 内部 CH 频率与欧洲祖源比例正相关（**调整 beta=0.84**），并识别祖先特异风险变异 [69]。这些结果说明，人群历史塑造的等位基因频率与纯合性结构会改变罕见变异和体细胞突变的检出与解释，跨祖源整合不能只做统计合并。

最后，一批工作把遗传关联压缩为可解释的低维结构或可迁移表示。DeGAs 对 UKB **2,138 个表型、235,907 个变异**的汇总统计做截断 SVD，得到 100 个成分，分别解释 **41.9%/62.8%/75.5%** 方差（全变异/编码/PTV），PTV 成分富集肥胖性状并突出脂肪细胞生物学 [70]；GeneATLAS 汇总 **452,264 名**欧洲裔、118 连续与 660 二分类性状、**9,113,133 个**变异关联 [71]；PRS 图谱在最多 **334,398 人**中完成 **89,262 次** PRS-表型检验，并用 MR 敏感性分析区分因果与多效性 [72]。表示学习方向，SNPBERT 基于 **485,923 名**UKB 参与者基因型做掩码 rsID 预训练，掩码 token 准确率 **78.5%**，嵌入聚类与 PCA 相当（UKB 子集 ARI **0.93** 对 0.92），微调后风险评分与 PRS 互补 [73]。这些方法的价值在于把高维关联转为可复用的结构，但其解释仍依赖下游与具体疾病的对接。

预测模型的改进与评估规范同样在快速演化。AB-PRS 通过自适应变量选择对预训练 PRS 微调，模拟中各场景 R² 普遍优于基线，噪声选择比例 **<28%**、重要预测因子选择 **>50%** [74]；仅用 GWAS 汇总统计的正则化集成 PRS 在人群内及跨人群均持续优于现有最先进方法 [75]；家族感知的 All of Us 基准把整个家族组分固定分配到发现、校准与测试集，以消除亲属数据泄漏并区分仅 AoU 训练与外部 GWAS 汇总统计两类策略 [76]。与此同时，基因组基础模型的表现给出了谨慎信号：在 27 个 UKB 性状上，AlphaGenome 与 Borzoi 衍生注释增加位点发现但低于 baselineLD（中位 **1.8%、3.8% 对 5.1%**），GPN-Star 甚至减少发现 [10]。这一结果与多组学整合的乐观叙事形成张力，提示新表示未必自动优于成熟功能注释。

### 2.3 医学 / EHR 基础模型

在结构化 EHR 上，早期工作主要把患者历史视为医学概念序列，用 Transformer 做自监督或序列建模。**BEHRT** 将 Transformer 用于结构化 EHR，利用就诊位置、年龄和事件顺序学习个体表示以预测未来诊断，在多种未来诊断预测任务中优于 Deepr、RNN、LSTM、RETAIN 等基线 [16]。**Med-BERT** 则先在大规模 ICD 诊断序列上自监督预训练，再针对糖尿病、心衰等任务微调，与 BEHRT、G-BERT 及任务内训练模型比较，显示预训练可提升预测性能，尤其在标注样本有限时 [17]。两者的共同局限是仅依赖诊断码、跨机构泛化未充分验证 [16][17]。针对跨编码系统迁移，**GRASP** 用大语言模型将医学编码映射到共享语义空间并结合 transformer 预测，在 UKB 391921、FinnGen 253991、Mount Sinai 386755 人数据上，平均 ΔC-index 较语言无关模型在芬兰高 **88%**、美国高 **47%**，且 62% 疾病与 PRS 相关性显著更高 [77]。

在预训练目标与交互方式上，工作出现分化。**SurvivEHR** 面向多长期病症共病，基于英国初级保健 2300 万患者、**76 亿**编码事件，采用竞争风险时间事件预训练目标学习患者轨迹，风险分层强并超越基准生存模型，可迁移至低资源预后任务，但仅限英国初级保健数据、外部多国泛化未验证 [78]。**EHRAgent** 不走预训练路线，而将多表 EHR 推理形式化为工具使用规划，让 LLM 智能体自主生成并执行代码，在三个真实 EHR 数据集上成功率超最强基线 **29.6%**，少样本即可处理复杂临床任务，但依赖代码执行反馈迭代、仅三数据集验证 [79]。另有研究基于芬兰中部 193636 人 2010–2023 年纵向 EHR，整合诊断码、实验室检查与深度学习 NLP 从自由文本提取的条目构建 **53 项**电子衰弱指数，用 Cox 模型将风险预测扩展至全衰弱谱系及 35–103 岁全年龄段，局限为单地区人群与回顾性数据 [80]。可见争议集中在：仅用诊断码是否足够、跨机构跨国家迁移如何保证，以及预训练基础模型与智能体式推理各自适用的任务边界。

### 2.4 组学衰老时钟与纵向多组学动态

纵向多组学衰老研究的核心进展，是把时钟从单时点横断面估计推进到对个体轨迹的刻画。在 **335 名女性、8 年随访**的全血队列中，**5,061 个基因和 181 个代谢物**水平随时间变化，且个体轨迹常偏离群体趋势，变化受遗传、昼夜节律、季节和污染物影响 [81]。这一结果提示横断面时钟可能掩盖个体内部的动态异质性。与之呼应，ARIC 研究基于三次访视的 **4,684 个血浆蛋白**（SomaScan 5K）构建纵向蛋白衰老指数 **LPAI**，用 FPCA 提取纵向成分、Cox 弹性网训练死亡模型，并在 MESA 验证；作者明确指出既往蛋白时钟基于横断面数据、只能反映单时点累积负担，而 LPAI 同时捕捉衰老累积负担与变化速度 [82]。两者都强调纵向信息带来额外价值，但前者聚焦基因表达与代谢组的轨迹描述，后者聚焦蛋白组对死亡、多病共存和衰弱的预测，尚未在同一队列内直接比较。

在时钟构建的组学层次与器官维度上，工作呈现明显分化。UK Biobank **274,247 人、107 个血浆非衍生代谢物**被用于构建 5 个器官特异性代谢组生物年龄 **MetBAG**，独立测试 Pearson r 为 **0.25–0.42**，关联 **525 个疾病终点**并预测 14 类疾病与死亡风险，模型与结果公开于 MEDICINE 门户 [83]。另一项工作为 UK Biobank **409,206 名参与者**的 **14 个器官**构建整合 NMR 代谢组、Olink 蛋白组和临床表型的多组学器官时钟，发现年龄加速与死亡风险是器官生物学的不同维度，具有可分离的表型、分子和遗传结构 [84]。二者都用 UK Biobank 多器官框架，但前者以代谢物单一组学定义器官年龄并强调疾病预测广度，后者以多组学整合区分"加速"与"死亡风险"两个维度，对时钟输出应代表什么提出了不同答案。此外，基于常规临床指标的 **PAI** 用 36 项指标、以限制立方样条 Cox 捕捉 U 型关系，在 DFTJ 与 UK Biobank 中预测死亡、心血管病及 9 种慢性病风险 [85]；ClinicalAge 则从 UK Biobank 与 CPRD Aurum 的纵向电子健康记录轨迹估计衰老程度 [86]，把"组学"边界扩展到常规诊疗数据。

干预与节律因素进一步复杂化了对纵向动态的解读。UK Biobank **45,438 名**参与者的蛋白组衰老评分 **ProtAgeGap** 与体力活动呈负相关，与 2 型糖尿病风险相关（**HR=1.06**），高活动交互 **HR=1.05**；在 **26 名男性**的 12 周监督运动研究中，ProtAgeGap 下降相当于 **10 个月**，204 个评分蛋白多数稳定、部分如 CLEC14A 随运动变化并与胰岛素敏感性改善相关 [87]。这为"时钟可被行为干预短期改变"提供了证据，但干预样本量小、以观察性关联为主。另一项 UK Biobank **420,746 人、312 种血液分子**的分析用贝叶斯加性回归树分离出相位偏移与节律紊乱两个正交指标，节律紊乱基本独立于睡眠，可独立预测 **98 种**未来发病风险并映射到肝脏代谢通路 [88]。这与前述全血队列中昼夜节律影响分子水平的发现一致 [81]，共同提示采血时间与节律状态是纵向组学时钟不可忽视的混杂与信号来源；但各研究对节律是作为校正因素还是独立预测维度处理不同，尚无统一方案。

### 2.5 隐私保护合成基因组与生物样本库规模生成

HELICS 是面向生物样本库规模基因型数据的**无定相潜空间流匹配**框架，用于在数十万至数千万相关 SNP 的超高维离散分布上做条件合成基因组生成，目标场景包括隐私保护基准测试、模拟与数据增强，尤其针对代表性不足人群、罕见或失衡疾病队列及受限生物样本库等数据有限情形 [89]。方法上通过染色体特异编码与多染色体潜空间流实现全基因组 SNP 级生成，并支持性状条件合成；实验数据为 UKB 无定相基因型，涉及 chr15 的 **18,784 SNP** 及全基因组 **600,336 SNP** [89]。

在 chr15 及全 22 条常染色体基准上，HELICS 在 MAF、LD 和隐私代理指标上优于 HAPNEST 等基线，并能对多基因性状的遗传易感性进行条件控制；对比基线包括 HAPNEST、Sim1000G、HAPGEN2、GAN、RBM、HCLT [89]。其局限在于低 MAF 变异 R² 偏低，且生成样本的 NN IBS 相似度较高，提示多样性有限 [89]。

## 3 数据与资源

大型前瞻性队列仍是人群健康多组学研究的骨干资源。**UK Biobank** 在2006–2010年招募**50万**名40–69岁参与者，收集体检、生物样本、影像、加速度计与健康记录链接数据，预计20年随访可累积糖尿病约68,000例、心梗与冠心病死亡47,000例、卒中20,000例、阿尔茨海默病30,000例[90]。其深度表型与基因型资源覆盖约50万人，完成基因型质控、单倍型估计和**约9600万变异插补**，并通过身高GWAS与HLA-疾病关联复制验证数据质量[11]。2025年进一步完成**490,640人**全基因组测序，平均覆盖32.5×，识别约15亿变异，较芯片插补增18.8倍、较全外显子测序增>40倍[91]。该队列已超8000机构使用、8000余篇论文，但参与者以40–69岁为主、相对健康且欧洲 ancestry 占优，构成外推限制[92][11]。

面向多样性与全国尺度，**All of Us** 计划在美国招募至少100万人；截至2019年7月，>175,000人贡献生物样本，其中>80%来自历史上研究不足群体，34个站点收集>112,000人EHR数据[12]。该项目的EHR存在两条互补来源：患者介导EHR（PME）与提供者组织来源EHR（HPO）。基于19,703名PME与373,887名HPO参与者的比较显示，PME人群更白、更女性、更多保险、随访更长，而WGS覆盖更少（35.2% vs 83.2%），两种来源在患病率、表型关联与已知基因型-表型关联复制率上存在差异[93]。这提示同一队列内部数据来源的选择本身就会影响研究结论，PME样本量小且构成差异大，比较与泛化需谨慎。

隔离人群队列提供了另一类资源逻辑。**FinnGen R5** 整合9个芬兰生物库与全国健康登记，基于**224,737人**插补基因型和**1,932个终点**开展GWAS与精细定位，发现芬兰隔离人群富集低频有害等位，并能在既往研究充分的疾病中识别新的低频变异关联和可能因果编码变异[13]。其优势来自群体遗传结构，但同一结构也限制结果向其他人群外推。多国生物库综述将UK Biobank、All of Us、新加坡PRECISE、Biobank Japan与韩国NPBBD-Korea并列比较，指出WGS可发现罕见变异、结构变异和调控元件，而计算基础设施、隐私伦理、临床整合与祖先多样性不足仍是共同挑战[94]。

在关联结果的汇聚与复用层面，**NHGRI-EBI GWAS Catalog** 截至2024年7月收录**625,113**条关联、>15.5K性状和>85K全基因组汇总统计数据集，通过EFO性状映射、祖源框架及与PGS Catalog互链提升可复用性；其限制在于汇总统计标准化不足、非欧祖源偏少且依赖作者提交[23]。UK Biobank则直接发布覆盖28种疾病和25种数量性状的**PRS Release**，基准测试显示其优于**81个**已发表PRS并在其他队列验证，但主要基于UK Biobank人群，跨种族适用性有限[24]。二者代表两种资源路线：前者是跨研究的公开汇总库，后者是单队列内统一评分与配套基准工具。

EHR表型与组学数据的可计算化依赖一系列工具与质控流程。**Phecodes** 基于ICD编码快速定义数千种临床有意义疾病的病例/对照状态，支撑PheWAS与表型风险评分，但依赖ICD编码，存在编码误差与表型异质性[95]。跨版本编码问题通过ICD-8到ICD-10单向映射部分解决，该映射覆盖完整ICD及丹麦本地扩展，可连接1965年以来超半世纪医疗数据，但未提供反向映射[14]。UK Biobank侧的**PHESANT** 以规则算法为异质表型自动选择统计检验并输出图表[96]，**PheWeb** 则以Manhattan、LocusZoom和PheWAS视图支持大规模结果浏览与共享，本身不含统计建模[97]。这些工具的共同前提是表型定义与数据清洗的透明化。

组学数据的质量控制直接决定下游关联的可信度。针对UK Biobank约**121,657人**的NMR代谢标志物数据（168个标志物加81个比值，3,169个盲重复），研究发现多数标志物技术因素中位解释1.5%，盲重复中位CV为4.55%、R²为0.928，并发布ukbnmr R包以去除样本制备时间、运输板孔位、光谱仪批次与漂移等技术变异[98]。该流程仅覆盖约三分之一UK Biobank参与者，且基于已校准浓度而非原始谱。与之呼应，全国尺度真实世界数据也被压缩为标准化摘要：基于爱沙尼亚30%随机人群样本EST-Health-30，按ICD-10三位字符构建诊断队列并汇总索引前后窗口事件，形成覆盖**1000多个**诊断类别的记录诊疗模式数字图谱，但属回顾性观察且仅基于单一国家样本[99]。

从资源演进看，大型人群队列正整合深度分子 profiling 与纵向真实世界数据，研究重心从描述性关联转向机制发现、精细风险分层与遗传导向的治疗开发，并趋向全球化与多样化[15]。这一趋势与前述证据的张力一致：UK Biobank、FinnGen提供深度与规模，但人群构成受限；All of Us以多样性为目标，却面临招募早期与EHR来源异质性；GWAS Catalog与PRS Release提升复用性，却受标准化与祖源覆盖制约。资源建设的关键争议不在于规模本身，而在于表型定义、技术变异控制与人群代表性能否同步跟上。

## 4 应用与结果

在跨祖源遗传关联发现方面，Pan-UK Biobank 对 UK Biobank 多遗传祖源人群开展混合模型关联与跨祖源荟萃分析，覆盖比以往更大比例的样本，生成 **7,266 个性状**的公开汇总统计，并报告 **14,676 个**仅欧洲祖源分析未发现的显著位点，同时强调多数关联仍主要见于欧洲祖源、解释需注意人群结构等问题 [100]。多基因评分的跨祖源效能差异在 BMI 上更为直观：基于 GIANT 与 23andMe 最多 510 万人构建的多祖源评分在 UK Biobank 欧洲裔中解释 **17.6%** 的 BMI 变异，其他人群从东亚裔美国人 16% 到农村乌干达 2.2% 不等；儿童期加入评分使 8 岁时解释方差从 11% 升至 21%，5 岁时对 18 岁 BMI 的预测从 22% 升至 35% [101]。这两项工作共同显示，扩大祖源覆盖能提升发现与公平性，但非欧洲裔的预测效能仍显著偏低。

在风险预测的时间维度上，多项工作比较了遗传与临床因素的时变价值。利用 FOS 3,588 人与 UK Biobank 327,837 人，研究发现冠心病 PRS 的风险比从 19 岁 **3.58** 降至 70 岁 **1.51**，在 40–45 岁组 PRS 显著优于 Pooled Cohort Equations，多 3.2 倍适宜 [102]。MSGene 则以年龄为时间尺度的多状态模型整合 CAD-PRS 与电子健康记录，跨 10 个心脏代谢状态估计年龄特异转移，相比 Framingham 30 年与 PCE 10 年模型可提供动态终身风险并用于他汀治疗决策 [103]。二者一致指向早发年龄段遗传信息的增量价值，但前者为观察性时变关联分析、后者为建模框架，证据性质不同。

蛋白质组学在冠心病与心衰预测中显示出稳定但幅度有限的增量。UK Biobank 中整合传统风险因素、PRS 与血浆蛋白的模型，内部验证 AUC 从 **0.750 升至 0.789**、外部验证从 0.717 升至 0.762，且 **9 蛋白面板**即可捕获大部分预测信息 [104]。在 16,128 名高血压参与者中，2,911 种 Olink 蛋白经 Cox 筛选与 LASSO 构建风险评分，随访 15.1 年 1,074 人（6.66%）发生心衰，NT-proBNP 关联最强（HR=1.68），蛋白组学提升风险预测 [105]。跨 15 种疾病的 Olink 模型在 53,026 人中平均 AUC 为 **0.74**（范围 0.56–0.89），较仅用临床因素平均提升 ΔAUC=0.03，且不依赖模型架构、简单模型如 L2 表现相当，但跨队列泛化性受表型定义影响 [106]。这些结果共同提示蛋白组的增益真实但温和，且高度依赖表型与队列定义。

代谢组学与多组学被用于心肾代谢共病及痴呆的分层。在 54,933 名美国整合医疗系统参与者中检测 250 个 NMR 代谢标志物并关联纵向 EHR，加入标准诊疗预测因子后几乎所有 9 个心血管-肾脏-代谢终点判别能力提升，2 型糖尿病、慢性肾病和代谢功能障碍相关脂肪性肝病增益最大 [107]。UK Biobank 中 MVX 每 1-SD 的 HR=**1.213**、MetaboHealth HR=**1.503**，随访 8,876 人发病，提示代谢负担可补充传统风险因素 [108]。EPIC-Norfolk 逾 11,000 人、219,415 人年的非靶向代谢组学发现 640 个显著代谢物-疾病关联，其中 **420 个（65.5%）**跨至少 2 种非传染性疾病共享，涉及肝肾功能、脂糖代谢、低度炎症与肠道微生物等通路 [109]。在痴呆方面，43,759 名 UK Biobank 参与者按性别与 APOE ε4 分层后，APOE ε4 与痴呆关联存在性别差异（交互 p=0.027），携带者模型 AUC 达 **0.85–0.90**、女性携带者最佳，关键预测因子呈亚组特异（女性 C7、CDON、EDIL3；男性 KLK4、MMP12、TGFBI）[110]。

多模态与多病共病框架试图把上述维度整合到个体层面。UKB-MDRMF 整合基本、生活方式、测量、环境、遗传与影像六类数据，联合建模 **1,560 种疾病**，其联合预测优于单类别评估，并揭示风险因素-疾病及共病关联，提供交互平台 [111]。PheMIME 则整合 VUMC、Mass General Brigham 与 UK Biobank 三大 EHR 系统的表型组多病共病汇总统计，实现跨系统共病网络交互可视化与疾病聚类推断，并以精神分裂症为例展示跨系统网络生成能力 [112]。在单病种深度表型上，UKB 多组学（蛋白/代谢/影像/EHR，HFpEF 33,480 例）结合监督分类、无监督聚类与可解释 AI，在独立多中心 80/20 验证中识别症状性 HFpEF 风险并划分多组学亚型 [113]；骨质疏松方面，XGBoost+SHAP 筛选的少数蛋白标志物（FSHB、ADIPOQ、SOST、COL9A1、CHAD）模型优于全蛋白组模型，但外部验证细节不明 [114]。此外，基于 UK Biobank 330,177 人与 2,911 个血浆蛋白的多状态模型显示生物衰老可预测心肾代谢共病进展，并识别关键中介血浆蛋白 [115]。

电子健康记录还被直接用于早期筛查与药效遗传学。基于丹麦 DNPR 与美国 VA EHR 的纵向疾病轨迹，深度学习模型可提前最多 3 年预测胰腺癌风险，输出分时间间隔的增量风险并识别最具信息量的诊断码，为可负担早期监测提供依据，但属回顾性登记数据验证、筛查成本与假阳性需权衡 [116]。在药效方面，利用 UK Biobank 与 All of Us 的 EHR 纵向用药与生物标志物数据，对 10 个药物-表型对（他汀 LDL-C、二甲双胍 HbA1c、降压药 SBP 等）开展常见变异 GWAS 与罕见变异负荷检验并在 All of Us 重复，证明疾病 PRS 可预测药效，但用药与检测时点不齐、依从性与适应证混杂构成主要限制 [117]。

## 5 评测、可复现性与争议

在评测框架层面，**EHRMENEIA** 基准针对纵向电子健康记录基础模型提出多维评估，涵盖**下一事件预测、多时间跨度事件发生、轨迹保真度和少样本表征迁移**四项任务，方法上保留各模型原生词表与时间表示、同时将临床输出映射到共享评估对象；应用于两个已发布临床检查点和两个合成演示后发现，模型不仅在性能上差异显著，在可评估的临床问题上也存在实质差异 [118]。这一结果提示，单一性能指标难以刻画模型能力边界，评测维度的选择本身会改变模型间的比较结论。

在可复现性与推断可靠性方面，大规模生存分析方法面临计算与近似的双重约束：贝叶斯Cox回归结合随机变分推断与似然重加权，使后验分布可因子化到子样本，可处理**百万级数据点**并给出可行不确定性估计，应用于 UK Biobank 心肌梗死数据，但其精度受子采样影响、依赖变分近似 [119]。与之相对，关于电子健康记录共病研究的 AI 方法综述仅有标题层面信息，具体方法与结果不详，无法就评测或复现性提供可核对的证据 [120]。两篇可展开证据分属方法推断与基准评测两个子问题，前者关注近似推断的精度代价，后者关注评估维度的覆盖，尚未形成可直接对照的结论。

## 6 空白与趋势

综合上述证据，本方向的空白与趋势可归纳为以下六条。每条均标注支撑依据，并尽量指出证据本身的边界。

1. **生成式轨迹模型已跨过“能否预测”阶段，但跨国家、跨数据源的外部验证仍是稀缺品。** Delphi-2M 在 UK Biobank 训练、丹麦登记验证[1]，ALADYNOULLI 在 UKB、MGB、All of Us 三库复制出 21 个特征、跨队列组成保留中位 80%[4]，说明“训练于一个生物库、验证于另一个”的范式已经可行。但 Foresight-England 在约 6100 万人 NHS 数据上训练却因数据访问暂停无法导出定量结果[3]，NOAH 的外部泛化尚待验证[22]，EHR-MPC 的评估依赖离线与仿真[5]。**没人做的方向**：在非欧洲、非登记型 EHR（如中国、拉美、非洲的医院信息系统）上复现这些生成式模型，并系统报告编码体系、就诊密度与记录缺失对轨迹预测的影响。现有跨版本编码工作只解决了 ICD-8 到 ICD-10 的单向映射[14]，跨国家编码语义对齐仍无公开基准。

2. **共病亚型发现与遗传发现的闭环已经打通，但“亚型是否可干预、是否有独立生物学”尚未被检验。** ATM 在 UKB 282,957 样本识别 52 种共病异质性疾病、在 All of Us 211,908 样本验证，18 个亚型 PRS 显著异于同病其他亚型[18]；ALADYNOULLI 进一步把亚型特征接到 GWAS，发现 151 个全基因组显著位点，包括单性状分析遗漏的心血管关联[4]。但聚类数需预设或依赖记录质量、机制待验证的局限被作者自己点明[25][26]。**空白**：把亚型特征与血浆蛋白组、代谢组对接，检验亚型间差异是否落在可测量的分子通路上；以及用孟德尔随机化或临床试验数据检验亚型特异的治疗反应差异。目前 pQTL 因果蛋白目录[20]与共病亚型目录尚未在同一框架内合并分析。

3. **pQTL 图谱的规模扩张极快，但“加性、欧洲中心、单蛋白”三个默认假设正在被逐条动摇，而动摇后的整合方法尚未建立。** 常见变异 pQTL 中 81% 为既往未报道[7]，罕见变异 pQTL 同样 81% 为新[29]；蛋白比值 GWAS 较单蛋白新增 24.7% 信号[32]；结构变异与 VNTR 解释蛋白丰度遗传力约 8.0%、123 种蛋白主要由 SV 驱动[33]；cis-by-trans 上位效应以 ABO 为中心形成稳健互作网络[34]；约三分之一同源基因-蛋白关系呈非线性剂量效应，标准重编码在 HWE 偏离下 λGC 膨胀至 78.3 而正交框架保持 0.94[47]。跨祖源方面，ARIC 欧裔与非裔 cis-pQTL 多数重叠但非裔缩小可信集[35]，MHC 区多祖先映射发现东亚 EDAR 祖先富集关联[36]；性别分层显示 69.1% 蛋白存在性别差异而遗传效应跨性别高度相似[37]。**没人做的方向**：构建同时容纳加性与非加性、单蛋白与蛋白比值、SNV 与 SV/VNTR、跨祖源与跨性别的统一 pQTL 参考模型，并给出可复用的不确定性度量。现有 QTL 目录各自为政，All of Us 的 182,246 个 QTL 中 59.4% 精细定位到单一因果变异[46]，但与 UKB 罕见变异 pQTL 在祖源构成与分子层覆盖上不同，无法直接合并。

4. **多组学评分的群体判别增益与个体层面一致性之间存在系统性张力，这一张力尚未被正面处理。** 蛋白组图谱在 183 种疾病上 AUC>0.80[20]，代谢组评分跨三国生物库 700,217 人重复[21]，MEGASCORE 整合蛋白组、2,279 个 PGS 与 479 个甲基化评分[48]；但 48 个 CHD PRS 在三个生物库 171,095 人中群体表现相似而个体一致性差（ICC 与 Light κ 低）[9]。更反直觉的是，去除蛋白遗传成分后 88% 的显著蛋白-疾病关联更强、所需样本量中位减少 30%[8]，PULSE 用生成方式补全的蛋白组对 6 种常见病 AUC 达 0.72–0.83、接近真实数据[41]。**空白**：目前几乎没有工作报告多组学评分在个体层面的校准与一致性，也没有工作检验“遗传校正后的蛋白标志物”与“生成补全的组学”在同一队列中的互补性或冗余性。这两条路线各自成立，但从未被放在同一评估框架下比较。

5. **遗传效应的“尺度依赖”与“祖先依赖”正在被量化，但多组学整合研究普遍未做相应校正。** 幂变换可解释 UKB 32 个表型中 45% 的多基因评分 G×E 信号，身高 G×性别效应随对数尺度消失[59]；SIQReg 在 25 个性状中 24 个拒绝默认尺度，消除含 97% 方差数量性状位点的非加性信号[60]。祖源方面，GBMI 的 PRS 评估显示欧洲 LD 面板预测精度相当或更高，原因在于参与者仍以欧洲祖源为主[53]；All of Us 245,388 条全基因组序列显示 PRS 精度随血统分歧线性下降、多血统训练可减缓但最大化样本量并非普遍最优[54]；汉族 TPMI 463,447 人证明汉族特异 PRS 优于欧洲为主模型[55]。**趋势判断**：**多组学整合若继续在未校正的表型尺度与欧洲为主的 LD 面板上做“遗传+组学”联合建模，其报告的遗传贡献份额可能被系统性高估或误读。** 目前尚无工作把尺度不变估计与跨祖源 PRS 策略同时纳入蛋白组/代谢组预测模型。

6. **数据资源与评测框架正在从“单队列发布”走向“多队列基准”，但隐私保护合成数据与家族感知评估这两类基础设施仍处早期。** UK Biobank 已完成 490,640 人 WGS、平均覆盖 32.5×[91]，All of Us 的 PME 与 HPO 两种 EHR 来源在患病率、表型关联与已知基因型-表型关联复制率上存在差异、WGS 覆盖 35.2% 对 83.2%[93]，FinnGen R5 基于 224,737 人插补基因型与 1,932 个终点[13]；GWAS Catalog 收录 625,113 条关联[23]，UKB PRS Release 覆盖 28 种疾病与 25 种数量性状、优于 81 个已发表 PRS[24]。评估侧，家族感知的 All of Us 基准把整个家族组分固定分配到发现、校准与测试集以消除亲属泄漏[76]；HELICS 用无定相潜空间流匹配在 UKB 全基因组 600,336 SNP 上做条件合成基因型生成，在 MAF、LD 与隐私代理指标上优于 HAPNEST 等基线，但低 MAF 变异 R² 偏低、生成样本 NN IBS 相似度较高提示多样性有限[89]。**没人做的方向**：把合成基因型/合成 EHR 生成器接入多组学预测的端到端基准，检验“在合成数据上训练的模型迁移到真实队列”是否成立；以及把家族感知划分推广到多组学场景（同一家族的蛋白组、代谢组与 EHR 必须同侧分配）。目前这两类基础设施与多组学建模之间几乎没有交集。

补充一条方法学层面的趋势判断：基因组基础模型的表现给出了谨慎信号——在 27 个 UKB 性状上，AlphaGenome 与 Borzoi 衍生注释增加位点发现但低于 baselineLD（中位 1.8%、3.8% 对 5.1%），GPN-Star 甚至减少发现[10]；SNPBERT 掩码 token 准确率 78.5%、嵌入聚类与 PCA 相当（ARI 0.93 对 0.92）[73]。**这意味着“更大表示”未必自动优于成熟功能注释或线性 PRS，多组学 AI 的下一步增益更可能来自评估规范与数据基础设施，而非单纯扩大模型。**

## 阶段判断与行动建议

| 细分方向 | 阶段 | 依据 |
|---|---|---|
| 2.1 生成式疾病轨迹模型 | **朝阳** | [2] 把 GPT 式预训练用于患者时间线建模（Foresight），[1] 用生成式 transformer 学疾病自然史，两篇都是近两年、方法路线不同（自回归 token 化 vs. 生成式自然史），说明**方法尚未收敛**；[25] 与 [4] 分别从纵向生存聚类和贝叶斯纵向 EHR+遗传切入，进一步显示**同一问题多路线并行**、CNS 频出但基准缺失 |
| 2.2 多组学与遗传整合 | **成熟** | [7]（UKB 血浆蛋白组 pQTL 图谱，1547 引）与 [50]（BOLT-LMM 类混合模型）已构成**方法收敛的基线管线**；[121]、[63] 是同一范式下的规模化增量（外显子组、血液尿液生物标志物遗传学），新意主要在**规模与表型覆盖**而非方法 |
| 2.3 医学 / EHR 基础模型 | **朝阳（偏早期）** | [17]（Med-BERT）与 [16]（BEHRT）确立了结构化 EHR 预训练范式，但 [79]（EHRAgent，LLM+代码做表格推理）与 [77]（LLM 提升 EHR 模型可迁移性）显示**范式正在被 LLM 重写**，方法未定；雷达样本中该节 n=6、CNS 占比 0，说明**大规模多队列验证仍稀缺** |
| 2.4 组学衰老时钟与纵向多组学动态 | **朝阳** | [83]（多器官代谢组生物学年龄）与 [82]（纵向蛋白组衰老指数预测死亡/多病）都是 2025 年新工作、指标构造各异；[87] 进一步做运动干预下的蛋白组衰老可逆性，说明**从关联走向干预与纵向动态**，但尚无统一评测 |
| 2.5 隐私保护合成基因组与生物样本库规模生成 | **证据不足** | 仅 [89]（HELICS，生物样本库规模条件合成基因组）一篇，无法判断阶段 |
| 3 数据与资源 | **成熟** | [90]（UKB 资源描述，11473 引）与 [11]（UKB 深度表型+基因组）已是**被反复引用的基础设施**；[13]（FinnGen）与 [12]（All of Us）是同一层级的队列资源，增量在于**覆盖人群与表型**，不是方法突破 |
| 4 应用与结果 | **朝阳→成熟过渡** | [116]（EHR 疾病轨迹深度学习预测胰腺癌）与 [109]（血浆代谢组刻画多病通路）证明**应用层已产出高影响力结果**；[100]（Pan-UKB GWAS）与 [101]（BMI 多基因预测全生命周期）显示**规模化复现与人群泛化**成为主流增量 |
| 5 评测、可复现性与争议 | **萌芽** | [118]（EHRMENEIA，纵向 EHR 基础模型基准）与 [120]（共病 AI 方法综述）都是 2026 年新出、尚未形成社区共识；[119]（大规模贝叶斯 Cox）提供统计推断侧的可复现工具，但**整体评测生态刚起步** |

**整体判断**：这个方向整体处于**「数据基础设施成熟、建模层朝阳、评测层萌芽」的三层错位阶段**。雷达样本中 2025–2026 年证据占 **48%**、CNS 占比 **31%**，但增量集中在生成式轨迹（2.1）与衰老时钟（2.4）两条新线上，而多组学整合（2.2）与队列资源（3）已高度收敛、以规模增量为主。**窗口期估计 12–24 个月**：生成式疾病轨迹与 EHR 基础模型正被 LLM 范式重写（[79]、[77]），一旦纵向 EHR 基准（[118]）定型，先发优势会迅速转为基准刷分。**最大不确定性**是**跨队列可复现性**：现有高影响力结果多基于 UKB 单队列（[7]、[116]），All of Us / FinnGen 上的外部验证与人群泛化证据仍薄（雷达样本 5 节仅 n=3），这既是风险也是切入缝隙。

**接下来怎么做**：

1. **把「衰老时钟」做成纵向多组学轨迹的生成式建模问题，而非再做一个新时钟**。切入点：UKB 重复测量血浆蛋白组 + 代谢组（[7] 的 pQTL 图谱作为先验），用 2.1 的生成式 transformer 思路（[1]）建模个体组学年龄轨迹并预测多病结局；产出是可复现的「组学衰老轨迹 → 多病发生」生成模型 + 外部验证。现在做：2.4 现有工作（[83]、[82]）都还是**横断面指数**，纵向生成式建模是空白，且正好接他的衰老+单细胞背景。

2. **用公共数据 demo 抢占「跨队列可复现性」这个评测缝隙**。切入点：UKB 训练、FinnGen/All of Us 做外部验证（[13]、[12]），复现 [116] 的疾病轨迹预测并报告人群泛化衰减；产出是一个小型开源基准 + 复现报告。现在做：5 节评测生态刚萌芽（[118]），**先发者定义指标**的成本最低。

3. **把类器官多组学作为「机制锚点」嵌入人群模型，做 pQTL/蛋白组信号的体外验证**。切入点：用 [7] 的 pQTL 与 [121] 的生物标志物遗传学挑出候选蛋白，在类器官多组学中做扰动验证；产出是「人群遗传信号 → 类器官表型」的闭环。现在做：2.2 已成熟到**只做关联没有新意**，但把人群信号落到可干预的体外系统仍是稀缺环节，且直接复用他的合作项目。

4. **在多模态建模上做「EHR 轨迹 + 组学」的融合，而不是单做 EHR 基础模型**。切入点：以 [4] 的贝叶斯纵向 EHR+遗传框架为统计骨架，叠加蛋白组/代谢组模态，用 [25] 的纵向生存聚类做共病结构发现；产出是共病亚型 + 可复现的融合模型。现在做：2.3 正被 LLM 重写、方法未收敛（[77]），**组学侧融合**是 LLM 纯文本路线覆盖不到的位置。

5. **避开纯方法刷分，选「干预/可逆性」作为差异化结局**。切入点：复现并扩展 [87] 的运动干预下蛋白组衰老可逆性，用 UKB + 干预队列做纵向多组学动态建模；产出是「组学衰老可逆性」的预测模型与验证。现在做：2.4 刚从关联走向干预（[83]、[82]），**干预结局的建模方法几乎空白**，且与衰老方向高度契合。

## 参考文献

1. Learning the natural history of human disease with generative transformers.. Nature 2025. https://doi.org/10.1038/s41586-025-09529-3
2. Foresight—a generative pretrained transformer for modelling of patient timelines using electronic health records: a retrospective modelling study. The Lancet Digital Health 2024. https://doi.org/10.1016/s2589-7500(24)00025-6
3. Foresight-England: Development of a National-Scale Generative AI Model of Electronic Health Records for Medical Event Prediction across the COVID-19 Pandemic.  2026. https://arxiv.org/abs/2608.16273
4. A Bayesian framework for longitudinal EHR and genetic discovery. Nature 2026. https://doi.org/10.1038/s41586-026-10780-5
5. EHR-MPC: Inference-Time Control for Sepsis Treatment with Generative Patient Digital Twins. arXiv.org 2026. https://doi.org/10.48550/arXiv.2607.08793
6. Predicting Early Functional Decline from Longitudinal Laboratory and Vital Sign Trajectories: A Large-Scale Study Using the All of Us Research Program.  2026. https://arxiv.org/abs/2608.21589
7. Plasma proteomic associations with genetics and health in the UK Biobank. Nature 2023. https://doi.org/10.1038/s41586-023-06592-6
8. Removing genetic effects on plasma proteins enhances their utility as predictive disease biomarkers.. Nature genetics . https://doi.org/10.1038/s41588-026-02822-5
9. Evaluating Performance and Agreement of Coronary Heart Disease Polygenic Risk Scores.. JAMA 2025. https://doi.org/10.1001/jama.2024.23784
10. Genomic foundation models do not yet boost common variant discovery beyond standard functional annotations.  . https://doi.org/10.64898/2026.10.13.758880
11. The UK Biobank resource with deep phenotyping and genomic data. Nature 2018. https://doi.org/10.1038/s41586-018-0579-z
12. The “All of Us” Research Program. New England Journal of Medicine 2019. https://doi.org/10.1056/NEJMsr1809937
13. FinnGen provides genetic insights from a well-phenotyped isolated population. Nature 2023. https://doi.org/10.1038/s41586-022-05473-8
14. A unidirectional mapping of ICD-8 to ICD-10 codes, for harmonized longitudinal analysis of diseases. European Journal of Epidemiology 2023. https://doi.org/10.1007/s10654-023-01027-y
15. Trends in large-scale human population cohorts.. Trends in Genetics 2026. https://doi.org/10.1016/j.tig.2026.08.002
16. BEHRT: Transformer for Electronic Health Records. Scientific Reports 2019. https://doi.org/10.1038/s41598-020-62922-y
17. Med-BERT: pretrained contextualized embeddings on large-scale structured electronic health records for disease prediction. npj Digital Medicine 2020. https://doi.org/10.1038/s41746-021-00455-y
18. Age-dependent topic modelling of comorbidities in UK Biobank identifies disease subtypes with differential genetic risk. Nature Genetics 2023. https://doi.org/10.1038/s41588-023-01522-8
19. MiGHT-EHR: A Multi-task Graph Transformer for Heterogeneous Temporal Electronic Health Records.  2026. https://arxiv.org/abs/2608.06430
20. Atlas of the plasma proteome in health and disease in 53,026 adults.. Cell 2024. https://doi.org/10.1016/j.cell.2024.10.045
21. Metabolomic and genomic prediction of common diseases in 700,217 participants in three national biobanks.. Nature communications 2024. https://doi.org/10.1038/s41467-024-54357-0
22. NOAH: Learning the Full Patient Journey. A Longitudinal Multimodal Time-Aware Model for Representation and Forecasting.  2026. https://arxiv.org/abs/2609.09140
23. The NHGRI-EBI GWAS Catalog: standards for reusability, sustainability and diversity.. Nucleic acids research 2025. https://doi.org/10.1093/nar/gkae1070
24. UK Biobank release and systematic evaluation of optimised polygenic risk scores for 53 diseases and quantitative traits. medRxiv 2022. https://doi.org/10.1101/2022.06.16.22276246
25. Deep representation learning for clustering longitudinal survival data from electronic health records.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56625-z
26. Subtyping Alzheimer's disease and Parkinson's disease using longitudinal electronic health records.. Nature aging 2026. https://doi.org/10.1038/s43587-026-01085-3
27. Identifying cohorts at elevated risk of cancers using generative modeling of patient health states.  . https://doi.org/10.21203/rs.3.rs-11733688/v1
28. LifeLong Digital Twin: A Unified Modeling Paradigm and Agent Harness for Event-Driven Lifelong Health State Trajectories.  . https://arxiv.org/abs/2610.05566
29. Rare variant associations with plasma protein levels in the UK Biobank. Nature 2023. https://doi.org/10.1038/s41586-023-06547-x
30. Identification of plasma proteomic markers underlying polygenic risk of type 2 diabetes and related comorbidities.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56695-z
31. Genetically supported targets and drug repurposing for brain aging: A systematic study in the UK Biobank.. Science advances 2025. https://doi.org/10.1126/sciadv.adr3757
32. Genetic associations with ratios between protein levels detect new pQTLs and reveal protein-protein interactions. bioRxiv 2023. https://doi.org/10.1016/j.xgen.2024.100506
33. A proteome atlas of structural variation and VNTR effects on complex traits and diseases.  . https://doi.org/10.64898/2026.09.26.26364064
34. Robust cis-by-trans epistasis in the human plasma proteome highlights an ABO-centered interaction network.. American journal of human genetics . https://doi.org/10.1016/j.ajhg.2026.09.003
35. Plasma proteome analyses in individuals of European and African ancestry identify cis-pQTLs and models for proteome-wide association studies. Nature Genetics 2022. https://doi.org/10.1038/s41588-022-01051-w
36. Multi-ancestry MHC-pQTL mapping reveals disease-linked HLA protein networks and shared genetic architecture.  . https://doi.org/10.21203/rs.3.rs-10956233/v1
37. Sex differences in the genetic regulation of the human plasma proteome.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59034-4
38. Atlas of plasma NMR biomarkers for health and disease in 118,461 individuals from the UK Biobank. Nature Communications 2023. https://doi.org/10.1038/s41467-023-36231-7
39. Machine learning-based proteomics analysis identified 23 protein biomarkers for enhanced risk prediction of myocardial infarction in Chinese and Europeans.. GigaScience . https://doi.org/10.1093/gigascience/giag102
40. Prospective multi-omic profiling identifies predictive and genetically supported molecular determinants of incident epilepsy.  . https://doi.org/10.64898/2026.11.18.26364966
41. Longitudinal alignments and syntheses of multimodal clinical data for personalized medicine with the PULSE framework. Nature Computational Science 2026. https://doi.org/10.1038/s43588-026-01026-5
42. Integrating the environmental and genetic architectures of aging and mortality.. Nature medicine 2025. https://doi.org/10.1038/s41591-024-03483-9
43. Proteomic Signatures Capture Environmental Exposures Across Diverse Populations.  . https://doi.org/10.64898/2026.10.06.26364311
44. Multimodal mediators connecting APOE4 to dementia.  . https://doi.org/10.21203/rs.3.rs-11445203/v1
45. Phenome-wide and proteomic analysis of APOE alleles across different ancestries in the All of Us Research Program.  . https://doi.org/10.64898/2026.09.26.26364080
46. Multi-omics in the All Of Us Research Program expands mapping genetic mechanisms in health and disease.  . https://doi.org/10.64898/2026.10.29.26366507
47. Deviations from genetic additivity driven by rare variants at biobank scale.. Nature communications . https://doi.org/10.1038/s41467-026-76151-w
48. Integrated multiomic scores for cardiovascular disease prediction across multiancestral populations.  . https://doi.org/10.64898/2026.10.23.26366372
49. Decomposing polygenic risk of coronary artery disease into distinct biological processes.  . https://doi.org/10.64898/2026.10.08.26365088
50. Mixed model association for biobank-scale data sets. Nature Genetics 2018. https://doi.org/10.1038/s41588-018-0144-6
51. Pan-UK Biobank GWAS improves discovery, analysis of genetic architecture, and resolution into ancestry-enriched effects. medRxiv 2024. https://doi.org/10.1101/2024.03.13.24303864
52. Global Biobank Meta-analysis Initiative: Powering genetic discovery across human disease. Cell Genomics 2022. https://doi.org/10.1016/j.xgen.2022.100192
53. Global biobank analyses provide lessons for computing polygenic risk scores across diverse cohorts. medRxiv 2021. https://doi.org/10.1101/2021.11.18.21266545
54. All of Us diversity and scale yield context-dependent improvements in polygenic prediction.. Nature Genetics 2026. https://doi.org/10.1038/s41588-026-02734-4
55. Population-specific polygenic risk scores for people of Han Chinese ancestry.. Nature 2025. https://doi.org/10.1038/s41586-025-09350-y
56. SPA<sub>GRM</sub>: effectively controlling for sample relatedness in large-scale genome-wide association studies of longitudinal traits.. Nature communications 2025. https://doi.org/10.1038/s41467-025-56669-1
57. Genome-wide detection of genotype-environment interactions at biobank scale with fastGxE.. Nature genetics . https://doi.org/10.1038/s41588-026-02809-2
58. fastGxE is a powerful method for uncovering genotype-environment interactions in biobanks.. Nature genetics . https://doi.org/10.1038/s41588-026-02806-5
59. Choice of phenotype scale is critical in biobank-based G × E tests.. Cell genomics . https://doi.org/10.1016/j.xgen.2026.101391
60. Optimizing phenotype scale improves genetic analyses in large-scale biobanks.. Nature genetics . https://doi.org/10.1038/s41588-026-02826-1
61. Exome sequencing and characterization of 49,960 individuals in the UK Biobank. Nature 2020. https://doi.org/10.1038/s41586-020-2853-0
62. Advancing human genetics research and drug discovery through exome sequencing of the UK Biobank. Nature Genetics 2021. https://doi.org/10.1038/s41588-021-00885-0
63. Exome sequencing and analysis of 454,787 UK Biobank participants. Nature 2021. https://doi.org/10.1038/s41586-021-04103-z
64. Rare variant contribution to human disease in 281,104 UK Biobank exomes. Nature 2021. https://doi.org/10.1038/s41586-021-03855-y
65. Systematic single-variant and gene-based association testing of thousands of phenotypes in 394,841 UK Biobank exomes. Cell Genomics 2022. https://doi.org/10.1016/j.xgen.2022.100168
66. Functional architecture of rare protein coding variation across 786,871 exomes.  . https://doi.org/10.64898/2026.10.16.26365771
67. Mono- and biallelic variant effects on disease at biobank scale. Nature 2023. https://doi.org/10.1038/s41586-022-05420-7
68. Phenome-wide Burden of Copy Number Variation in the UK Biobank.. American Journal of Human Genetics 2019. https://doi.org/10.1016/j.ajhg.2019.07.001
69. Comparative analysis of the Mexico City Prospective Study and the UK Biobank identifies ancestry-specific effects on clonal hematopoiesis.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02085-6
70. Components of genetic associations across 2,138 phenotypes in the UK Biobank highlight adipocyte biology. Nature Communications 2019. https://doi.org/10.1038/s41467-019-11953-9
71. An atlas of genetic associations in UK Biobank. Nature Genetics 2017. https://doi.org/10.1038/s41588-018-0248-z
72. An atlas of polygenic risk score associations to highlight putative causal relationships across the human phenome. bioRxiv 2018. https://doi.org/10.7554/eLife.43657
73. Biobank-scale self-supervised genotype pretraining yields transferable representations for human genetics.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1059
74. A pre-train and fine-tune framework for adaptive boosting of pre-trained polygenic risk scores.. Nature communications . https://doi.org/10.1038/s41467-026-77128-5
75. Regularized ensemble polygenic risk prediction with GWAS summary statistics.. Nature genetics . https://doi.org/10.1038/s41588-026-02844-z
76. A family-aware All of Us benchmark for polygenic prediction and genomic machine learning.  . https://doi.org/10.64898/2026.10.22.26366229
77. Large language models improve transferability of electronic health record-based predictions across countries and coding systems.. NPJ digital medicine 2026. https://doi.org/10.1038/s41746-026-02363-5
78. SurvivEHR: a competing risks, time-to-event foundation model for multiple long-term conditions from primary care electronic health records.  2025. https://doi.org/10.1101/2025.08.04.25332916
79. EHRAgent: Code Empowers Large Language Models for Few-shot Complex Tabular Reasoning on Electronic Health Records.. Proceedings of the Conference on Empirical Methods in Natural Language Processing. Conference on Empirical Methods in Natural Language Processing 2024. https://doi.org/10.18653/v1/2024.emnlp-main.1245
80. A next-generation electronic frailty index leveraging deep learning on unstructured health records extends risk prediction across the full frailty spectrum: a population-based study in Finland.. The lancet. Healthy longevity . https://doi.org/10.1016/j.lanhl.2026.100941
81. Longitudinal dynamics of gene expression and metabolomics in an aging population cohort.. Science 2026. https://doi.org/10.1126/science.aed6452
82. A Novel Longitudinal Proteomic Aging Index Predicts Mortality, Multimorbidity, and Frailty in Older Adults.. Aging cell 2025. https://doi.org/10.1111/acel.70317
83. Multi-organ metabolome biological age implicates cardiometabolic conditions and mortality risk.. Nature communications 2025. https://doi.org/10.1038/s41467-025-59964-z
84. Age Acceleration and Mortality Risk Constitute Distinct Dimensions of Organ Aging.  . https://doi.org/10.21203/rs.3.rs-10881849/v1
85. Estimation of physiological aging based on routine clinical biomarkers: a prospective cohort study in elderly Chinese and the UK Biobank.. BMC medicine 2024. https://doi.org/10.1186/s12916-024-03769-2
86. ClinicalAge, a framework for modelling ageing trajectories from longitudinal electronic health records in the UK: a model development and validation study.. The Lancet. Digital health . https://doi.org/10.1016/j.landig.2026.101060
87. Reversal of proteomic aging with exercise-results from the UK biobank and a 12-week intervention study.. npj aging 2025. https://doi.org/10.1038/s41514-025-00318-w
88. Molecular Circadian Disturbance in Human Blood Independently Predicts Multi-Disease Risk and Maps to Hepatic metabolism Pathways.  . https://doi.org/10.21203/rs.3.rs-11120748/v1
89. HELICS: Biobank-scale Conditional Synthetic Genome Generation via Latent Flow Matching.  . https://arxiv.org/abs/2610.36361
90. UK Biobank: An Open Access Resource for Identifying the Causes of a Wide Range of Complex Diseases of Middle and Old Age. PLoS Medicine 2015. https://doi.org/10.1371/journal.pmed.1001779
91. Whole-genome sequencing of 490,640 UK Biobank participants.. Nature 2025. https://doi.org/10.1038/s41586-025-09272-9
92. UK Biobank-A Unique Resource for Discovery and Translation Research on Genetics and Neurologic Disease.. Neurology. Genetics 2025. https://doi.org/10.1212/nxg.0000000000200226
93. Robust replication of associations across patient-mediated and provider-sourced EHR data in the All of Us research program. npj Digital Public Health 2026. https://doi.org/10.1038/s44482-026-00032-8
94. Lessons from national biobank projects utilizing whole-genome sequencing for population-scale genomics.. Genomics & informatics 2025. https://doi.org/10.1186/s44342-025-00040-9
95. Using Phecodes for Research with the Electronic Health Record: From PheWAS to PheRS. Annual Review of Biomedical Data Science 2021. https://doi.org/10.1146/annurev-biodatasci-122320-112352
96. Software Application Profile: PHESANT: a tool for performing automated phenome scans in UK Biobank. International Journal of Epidemiology 2017. https://doi.org/10.1093/ije/dyx204
97. Exploring and visualizing large-scale genetic associations using PheWeb. Nature Genetics 2020. https://doi.org/10.1038/s41588-020-0622-5
98. Quality control and removal of technical variation of NMR metabolic biomarker data in ~120,000 UK Biobank participants. Scientific Data 2021. https://doi.org/10.1038/s41597-023-01949-y
99. A national-scale digital atlas of recorded care patterns across more than 1000 diagnostic categories using real-world health data: a retrospective observational study.  . https://doi.org/10.64898/2026.09.16.26363186
100. Pan-UK Biobank genome-wide association analyses enhance discovery and resolution of ancestry-enriched effects.. Nature genetics 2025. https://doi.org/10.1038/s41588-025-02335-7
101. Polygenic prediction of body mass index and obesity through the life course and across ancestries.. Nature medicine 2025. https://doi.org/10.1038/s41591-025-03827-z
102. Dynamic Importance of Genomic and Clinical Risk for Coronary Artery Disease Over the Life Course. medRxiv 2023. https://doi.org/10.1101/2023.11.03.23298055
103. MSGene: a multistate model using genetic risk and the electronic health record applied to lifetime risk of coronary artery disease. Nature Communications 2024. https://doi.org/10.1038/s41467-024-49296-9
104. Machine Learning‐Driven Prediction of Coronary Artery Disease Risk Based on UK Biobank Plasma Proteomics. Journal of the American Heart Association : Cardiovascular and Cerebrovascular Disease 2026. https://doi.org/10.1161/JAHA.125.047248
105. Large-scale plasma proteomic profiling enhances prediction of heart failure among hypertensive individuals: prospective insights from the UK Biobank.. Journal of global health . https://doi.org/10.7189/jogh.16.04313
106. Generalizability of proteomic risk prediction across biobanks reveals dependence on phenotype definitions.  . https://doi.org/10.64898/2026.10.01.26364038
107. NMR metabolomics for cardiovascular-kidney-metabolic risk stratification in an integrated healthcare system.  . https://doi.org/10.64898/2026.10.01.26364322
108. MetaboHealth and Metabolic Vulnerability Index as Risk Factors for Cardio-Renal-Metabolic Multimorbidity: A Large-Scale Prospective Cohort Study.. Diabetes, obesity and metabolism 2026. https://doi.org/10.1111/dom.71112
109. Plasma metabolites to profile pathways in noncommunicable disease multimorbidity. Nature Medicine 2021. https://doi.org/10.1038/s41591-021-01266-0
110. Sex shapes plasma molecular signatures of dementia risk across APOE ε4 strata.  . https://doi.org/10.64898/2026.11.02.26366836
111. UKB-MDRMF: a multi-disease risk and multimorbidity framework based on UK biobank data.. Nature communications 2025. https://doi.org/10.1038/s41467-025-58724-3
112. PheMIME: an interactive web app and knowledge base for phenome-wide, multi-institutional multimorbidity analysis.. Journal of the American Medical Informatics Association : JAMIA 2024. https://doi.org/10.1093/jamia/ocae182
113. Deep phenotyping of heart failure with preserved ejection fraction through multi-omics integration.. European journal of heart failure 2025. https://doi.org/10.1002/ejhf.70041
114. Explainable Plasma Proteomics–Based Machine Learning for Osteoporosis Diagnosis, Prognosis, and Protein Biomarker Discovery in the UK Biobank. The FASEB Journal 2026. https://doi.org/10.1096/fj.202600647R
115. Proteomics mediates the effects of biological aging on the progression of cardio-renal-metabolic comorbidity: a UK biobank cohort study.. Cardiovascular diabetology 2025. https://doi.org/10.1186/s12933-025-03035-6
116. A deep learning algorithm to predict risk of pancreatic cancer from disease trajectories. Nature Medicine 2023. https://doi.org/10.1038/s41591-023-02332-5
117. Leveraging large-scale biobank EHRs to enhance pharmacogenetics of cardiometabolic disease medications.. Nature communications 2025. https://doi.org/10.1038/s41467-025-58152-3
118. EHRMENEIA: A Benchmark for Foundation Models on Longitudinal Electronic Health Records.  . https://doi.org/10.64898/2026.11.27.769542
119. Bayesian Cox regression for large-scale inference with applications to electronic health records. Annals of Applied Statistics 2021. https://doi.org/10.1214/22-aoas1658
120. From data to knowledge: artificial intelligence methods for studying comorbidity in electronic health records. The European Physical Journal Special Topics 2026. https://doi.org/10.1140/epjs/s11734-026-02571-w
121. Genetics of 35 blood and urine biomarkers in the UK Biobank. Nature Genetics 2021. https://doi.org/10.1038/s41588-020-00757-z
122. Disease prediction with multi-omics and biomarkers empowers case–control genetic discoveries in the UK Biobank. Nature Genetics 2024. https://doi.org/10.1038/s41588-024-01898-1
123. Polygenic Prediction of Peripheral Artery Disease and Major Adverse Limb Events.. JAMA cardiology 2025. https://doi.org/10.1001/jamacardio.2025.1182
124. Phenome-wide association studies across large population cohorts support drug target validation. Nature Communications 2018. https://doi.org/10.1038/s41467-018-06540-3
125. A fast and scalable framework for large-scale and ultrahigh-dimensional sparse regression with application to the UK Biobank. bioRxiv 2019. https://doi.org/10.1371/journal.pgen.1009141
126. GWAS of extended prescription analgesic use identifies genetic loci in chronic pain.. Nature communications 2026. https://doi.org/10.1038/s41467-026-71434-8
127. Imputation of fluid intelligence scores reduces ascertainment bias and increases power for analyses of common and rare variants.. Nature genetics . https://doi.org/10.1038/s41588-026-02787-5
128. MetabHub: an integrative platform for plasma nuclear magnetic resonance metabolomics using mediation analysis, disease prediction, and risk stratification.. Nucleic acids research . https://doi.org/10.1093/nar/gkag1066
129. Large-scale cross-species proteomics and machine learning identify biomarkers and peripheral therapeutic targets for delirium.  . https://doi.org/10.21203/rs.3.rs-10672346/v1
