# 资源登记（数据集 / 模型 / 基准）

从 691 处证据引用中挖出资源，并入人工种子与日报新发现，共 542 项；主表 145 项（种子/置顶，或被 ≥2 篇工作使用、或跨方向、或开放且链接核验通过且规模明确），日报新发现 28 项（未核验），其余 361 项单篇提及的列在末尾。开放：yes 公开 / partial 部分 / registration 注册 / controlled 受控 / commercial 商业 / unknown 未确认。核验：ok 内容匹配 / mismatch 页面不是该资源 / blocked 站点拒绝探测 / dead 失效 / n/a 非链接。规模带 * 的取自单篇引用文献。更新 2026-12-27


## P0 优先上手（18）

| 名称 | 类型 | 主题 | 规模 | 获取 | 开放 | 证据 | 为什么 / 用途 |
|---|---|---|---|---|---|---|---|
| **UK Biobank** | 数据集 | #衰老 #人群队列 | 约 50 万人（40–69 岁入组，2006–10） | [链接](https://www.ukbiobank.ac.uk/) | controlled | 105 | 多组学衰老与CVD方法迁移主数据源，ChinaHEART参照基准 |
| **Tahoe-100M** | 数据集 | #单细胞 #虚拟细胞 | 1亿转录组/50细胞系/1100药物条件* | [链接](https://huggingface.co/datasets/tahoebio/Tahoe-100M) | yes | 4 | 亿级药物扰动图谱，虚拟扰动预训练与类器官demo核心数据 |
| **Norman 2019 Perturb-seq** | 数据集 | #单细胞 #虚拟细胞 | Perturb-seq扰动数据集* | GEO GSE133344 | unknown | 3 | 组合扰动基准数据，虚拟扰动响应建模必用基线 |
| **UK Biobank Pharma Proteomics Project** | 数据集 | #人群队列 #衰老 | 约 5.4 万人 · 约 2,900 蛋白 | [链接](https://www.ukbiobank.ac.uk/) | controlled | 3 | UKB蛋白组，ChinaHEART蛋白组CVD风险迁移参照 |
| **China Kadoorie Biobank** | 数据集 | #衰老 #人群队列 | 约 51 万成人（10 个地区，2004–08 入组） | [链接](https://www.ckbiobank.org/) | controlled | 2 | 中国人群参照队列，ChinaHEART 迁移时的对照 |
| **Replogle 2022 Perturb-seq** | 数据集 | #虚拟细胞 | >250万人类细胞，全基因组靶向* | doi:10.1016/j.cell.2022.05.013 | unknown | 2 | 基因组规模Perturb-seq，扰动预测建模与基准评估核心数据 |
| **ChinaHEART** | 数据集 | #人群队列 | 中国大规模心血管病筛查/早筛队列 |  | controlled | 0 | 目标队列：UKB 等公共队列方法迁移的落点 |
| **scGPT** | 模型 | #单细胞 #虚拟细胞 | 单细胞基础模型（预训练权重）* | [链接](https://github.com/bowang-lab/scGPT) | yes | 12 | 单细胞基础模型基线，类器官衰老demo与虚拟扰动对标 |
| **Geneformer** | 模型 | #衰老 #单细胞 #虚拟细胞 | 单细胞基础模型（预训练权重）* | [链接](https://huggingface.co/ctheodoris/Geneformer) | yes | 9 | 单细胞基础模型基线，类器官衰老demo与虚拟扰动建模直接对标 |
| **scFoundation** | 模型 | #单细胞 #虚拟细胞 | 单细胞基础模型（隐藏表示）* | [链接](https://github.com/biomap-research/scFoundation) | yes | 4 | 扰动预测基准模型，类器官扰动demo可直接部署对比 |
| **Tahoe-X1** | 模型 | #单细胞 #虚拟细胞 | 1.3B 参数* | 公开预训练权重、训练代码和评估流程 | unknown | 3 | 扰动训练单细胞基础模型，虚拟扰动响应建模首选基线 |
| **ALADYNOULLI** | 模型 | #人群队列 | >68.3万人，348种疾病* |  | unknown | 1 | 生成式疾病轨迹的对标基线（可解释） |
| **Delphi-2M** | 模型 | #人群队列 | UKB 约 40 万人训练 + 丹麦 190 万人验证 · 1000+ 病种 |  | unknown | 1 | 生成式疾病轨迹的对标基线 |
| **China-PAR** | 模型 |  |  | [链接](https://doi.org/10.1161/CIRCULATIONAHA.116.022367) | yes | 0 | 中国人群传统评分基线，ChinaHEART 模型必须对标 |
| **Pooled Cohort Equations** | 模型 |  |  |  | yes | 0 | 心血管风险预测的传统评分基线 |
| **LongevityBench** | 基准 | #衰老 | 17项任务/5个数据域* | [链接](https://doi.org/10.1016/j.cell.2026.08.026) | unknown | 2 | 衰老 AI 基准（Cell 2026），模型评测对标 |
| **Virtual Cell Challenge** | 基准 | #单细胞 #虚拟细胞 | 专用扰动数据集* | doi:10.1016/j.cell.2025.06.008 | unknown | 1 | 虚拟扰动响应基准，类器官/细胞虚拟扰动建模直接对标 |
| **CELLxGENE** | 数据库 | #衰老 #单细胞 | 超7000万细胞* | [链接](https://cellxgene.cziscience.com/) | yes | 1 | 单细胞图谱，训练类器官/单细胞衰老时钟的公开数据 |

## P1 值得登记（48）

| 名称 | 类型 | 主题 | 规模 | 获取 | 开放 | 证据 | 为什么 / 用途 |
|---|---|---|---|---|---|---|---|
| **All of Us Research Program** | 数据集 | #人群队列 | 目标 100 万人（美国，多族裔） | [链接](https://www.researchallofus.org/) | controlled | 15 | 多血统EHR+基因组，PRS与EHR关联复制方法参照 |
| **NMR Metabolomics** | 数据集 | #人群队列 | 250个代谢标志物* | [链接](https://www.nightingalehealth.com) | unknown | 3 | 心血管代谢风险分层与器官衰老时钟的参照特征集 |
| **ARIC** | 数据集 | #人群队列 | 约 1.6 万人（1987–89 入组） | [链接](https://aric.cscc.unc.edu) | controlled | 2 | 蛋白组心衰/衰弱队列，ChinaHEART蛋白组参照 |
| **Global Biobank Meta-analysis Initiative (GBMI)** | 数据集 | #人群队列 | 23个生物样本库，220万人，14个疾病终点* | 汇总统计可申请获取（GBMI门户） | unknown | 2 | 跨库荟萃资源，跨祖源PRS评估方法参照 |
| **THL Biobank** | 数据集 | #人群队列 | 三国生物库合计700,217人* | [链接](https://thl.fi/en/web/thl-biobank) | unknown | 2 | NMR代谢组重复验证队列，ChinaHEART代谢标志物外部参照 |
| **SpeciesCorpus** | 数据集 | #类器官 #单细胞 #虚拟细胞 | 1.31亿细胞* |  | unknown | 1 | 跨物种单细胞语料，可预训练虚拟细胞模型支撑类器官与扰动。 |
| **BBBC021** | 数据集 | #单细胞 #虚拟细胞 | 63,781训练/5,120测试图像* | BBBC021 | unknown | 1 | 扰动图像基准，虚拟扰动建模评测参照 |
| **HiGPA** | 数据集 | #单细胞 #虚拟细胞 | 9,286基因，29,449个转录组* |  | unknown | 1 | 基因组规模扰动图谱，虚拟扰动建模参照 |
| **JUMP** | 数据集 | #单细胞 #虚拟细胞 | 未明确* | JUMP | unknown | 1 | 细胞形态扰动基准，类器官成像扰动评测 |
| **NHANES** | 数据集 | #衰老 #人群队列 | 每两年约 1 万人（美国代表性样本） | [链接](https://www.cdc.gov/nchs/nhanes/) | yes | 1 | 外部验证衰老时钟对死亡风险捕捉，可作ChinaHEART迁移参照 |
| **Pan-UK Biobank** | 数据集 | #人群队列 | 7,266性状，多祖源* | [链接](https://pan.ukbb.broadinstitute.org/) | yes | 1 | 多祖源 GWAS 汇总，ChinaHEART 遗传整合与跨队列校正参照 |
| **pansci-mouse-aging-snrna** | 数据集 | #衰老 | 2031万细胞核/93鼠* | [链接](https://huggingface.co/datasets/transhumanist-already-exists/pansci-mouse-aging-snrna) | yes | 1 | 跨器官小鼠衰老单核图谱，可作衰老模型与虚拟扰动参照 |
| **Tabula Sapiens** | 数据集 | #单细胞 | 564,253 细胞* | CZ CELLxGENE / Tabula Sapiens 门户 | unknown | 1 | 多供体单细胞图谱，可作类器官与虚拟细胞表征基准。 |
| **Horvath clock** | 模型 | #衰老 | 353 CpG | doi:10.1214/26-aoas2136 | yes | 4 | 开放甲基化年龄时钟，类器官demo直接可用基线 |
| **DINOv2** | 模型 | #类器官 #世界模型 | 未明确（预训练视觉特征）* | [链接](https://github.com/facebookresearch/dinov2) | yes | 3 | 类器官视频自监督特征+药效预测，可直接用于类器官demo |
| **GEARS** | 模型 | #单细胞 #虚拟细胞 | 扰动响应预测模型* | [链接](https://github.com/snap-stanford/GEARS) | yes | 3 | 扰动预测可迁移基线，虚拟扰动建模对比方法 |
| **TranscriptFormer** | 模型 | #类器官 #单细胞 | 1.12亿细胞、12物种* |  | unknown | 3 | 跨物种虚拟细胞图谱，虚拟扰动与跨物种迁移参照 |
| **SCimilarity** | 模型 | #单细胞 | 2340万细胞/412项研究* | doi:10.1038/s41586-024-08411-y | unknown | 3 | 细胞表示基础模型，跨队列细胞注释与状态查询可用 |
| **LucaCell** | 模型 | #类器官 #单细胞 | 8500万人鼠单细胞预训练* |  | unknown | 2 | 跨物种单细胞基础模型，类器官注释与虚拟扰动可用 |
| **UCE** | 模型 | #类器官 #单细胞 | 3600万细胞预训练* | [链接](https://github.com/snap-stanford/UCE) | yes | 2 | 免微调细胞嵌入，类器官衰老demo可作基线表征 |
| **Longevity-LLM** | 模型 | #衰老 | 5个模型，0.6B–9B参数* | 公开模型（论文公开） | unknown | 2 | 衰老组学基础模型，可微调做表观年龄与多模态衰老表征 |
| **PAST** | 模型 | #单细胞 | 约2000万配对细胞实例* |  | unknown | 2 | 病理-单细胞多模态对齐思路可迁移到类器官多模态 |
| **Qwen3-8B** | 模型 | #Agent | 8B参数* |  | unknown | 2 | RLVR/GEAR实验基座，方法储备可微调 |
| **DynaVelo** | 模型 | #类器官 #单细胞 #虚拟细胞 | 生成式神经常微分方程模型* |  | unknown | 1 | 多组学速度+扰动预测，可借鉴到虚拟扰动建模与类器官动态 |
| **Speciesformer** | 模型 | #类器官 #单细胞 #虚拟细胞 | 跨物种生成式基础模型* |  | unknown | 1 | 跨物种虚拟细胞基础模型，直接对标虚拟扰动响应建模基线。 |
| **CauTrigger** | 模型 | #单细胞 #虚拟细胞 | 未明确* |  | unknown | 1 | 跨层扰动预测思路，可用于虚拟扰动与类器官状态转变 |
| **PerturbBridge** | 模型 | #单细胞 #虚拟细胞 | 未明确* |  | unknown | 1 | 扰动图像生成思路，可迁移到类器官扰动响应建模 |
| **RegFormer** | 模型 | #单细胞 #世界模型 | 2500万人类细胞预训练* | doi:10.1038/s41467-026-72198-x | unknown | 1 | 融合GRN先验的扰动预测模型，虚拟扰动建模可迁移 |
| **DNAm PhenoAge** | 模型 | #衰老 | 两步CpG筛选模型* |  | yes | 1 | 甲基化时钟基线 |
| **ESM-2** | 模型 | #Agent |  | [链接](https://github.com/facebookresearch/esm) | yes | 1 | 蛋白语言模型，可微调用于多组学蛋白模态表征与虚拟扰动 |
| **I-JEPA** | 模型 | #世界模型 | ViT-Huge/14* | [链接](https://github.com/facebookresearch/ijepa) | yes | 1 | I-JEPA 是自监督表征范式基线，可迁移到类器官图像与组学 |
| **GrimAge** | 模型 | #衰老 |  |  | unknown | 0 | 死亡率导向的甲基化时钟基线 |
| **PhenoAge** | 模型 | #衰老 |  |  | yes | 0 | 血检生物年龄基线，NHANES 可复现 |
| **EL-PERTURB** | 基准 | #类器官 #单细胞 #虚拟细胞 | 必需基因与全基因组筛选，20个模型* |  | unknown | 1 | 扰动预测OOD基准，虚拟扰动建模选型与评测参照 |
| **VCBench** | 基准 | #类器官 #单细胞 #虚拟细胞 | 5个基础模型、5个可测维度* | 污染报告模式与共同标签集协议 | unknown | 1 | 单细胞基础模型评测基准，选型与对标时参照 |
| **scArchon** | 基准 | #单细胞 #虚拟细胞 | 9种工具、标准化数据集* | 容器化可复现流程 | unknown | 1 | 扰动预测标准化基准，虚拟扰动建模评测直接可用 |
| **AssayBench** | 基准 | #虚拟细胞 | 1920个筛选，每筛选约13826基因* | [链接](https://github.com/Genentech/AssayBench) | yes | 1 | CRISPR表型预测基准，评估智能体虚拟细胞能力 |
| **GenoTEX** | 基准 | #Agent | 未明确（含专家标注代码与结果）* | [链接](https://github.com/Liu-Hy/GenoTEX) | yes | 1 | 基因表达分析智能体基准，LLM科研工作流直接对标 |
| **TruthInsightBench** | 基准 | #Agent | 40个盲任务/10领域* | [链接](https://github.com/TruthInsight-stack/TruthInsightBench) | yes | 1 | 科学发现智能体评测，科研智能体工作流可参照 |
| **ARCHS4** | 数据库 | #衰老 | 约5.7万样本，28组织，1-114岁* | [链接](https://maayanlab.cloud/archs4/) | yes | 2 | 跨年龄RNA-seq，转录组衰老时钟训练验证数据 |
| **Human Cell Atlas** | 数据库 | #单细胞 | 全球细胞图谱计划* | [链接](https://data.humancellatlas.org/) | yes | 2 | 细胞图谱资源，类器官衰老demo参照与跨组织整合 |
| **NHGRI-EBI GWAS Catalog** | 数据库 | #人群队列 | 625,113关联，>85K数据集* | [链接](https://www.ebi.ac.uk/gwas/) | yes | 1 | GWAS汇总统计标准库，ChinaHEART遗传关联查询 |
| **Olink** | 工具 | #人群队列 | 逾9500种蛋白（联合SomaScan）* | [链接](https://www.olink.com/) | commercial | 5 | 蛋白组检测平台，ChinaHEART蛋白组方案参照 |
| **Biomni** | 工具 | #Agent | 25领域工具数据库协议* |  | unknown | 2 | 通用生物医学智能体，科研工作流与基因优先排序可试 |
| **Perturb-seq** | 工具 | #单细胞 #虚拟细胞 | 约20万细胞* | doi:10.1016/j.cell.2016.11.038 | unknown | 2 | CRISPR扰动数据，虚拟扰动建模训练与基准 |
| **scvi-tools** | 工具 | #单细胞 | 多模态与单模态整合* | [链接](https://github.com/scverse/scvi-tools) | yes | 2 | 单细胞嵌入经典基线，类器官与虚拟细胞建模对照。 |
| **Perturb-FISH** | 工具 | #类器官 #单细胞 | MERFISH与gRNA原位扩增联合* | doi:10.1016/j.cell.2025.02.012 | unknown | 1 | 空间扰动读取思路，可用于类器官虚拟扰动建模设计 |
| **SomaScan** | 工具 | #人群队列 | 逾9500种蛋白（联合Olink）* | [链接](https://somalogic.com/) | commercial | 1 | 蛋白组平台，ChinaHEART多组学蛋白检测方案参照 |

## P2 了解即可（79）

| 名称 | 类型 | 主题 | 规模 | 获取 | 开放 | 证据 | 为什么 / 用途 |
|---|---|---|---|---|---|---|---|
| **ImageNet-1K** | 数据集 | #世界模型 | 1000类约128万图像* | [链接](https://image-net.org/) | unknown | 8 | 用于LeJEPA线性评估、Bootleg冻结探针分类及LeVJEPA视频预训练评估。 |
| **FinnGen** | 数据集 | #衰老 #人群队列 | 176,899芬兰人，2,444疾病表型* | [链接](https://www.finngen.fi/) | unknown | 6 | 芬兰隔离人群生物库资源，用于GWAS与低频有害变异关联发现。 |
| **ModelNet40** | 数据集 | #世界模型 | 40 类 3D 模型* | modelnet.cs.princeton.edu | unknown | 4 | 用于CrossJEPA的3D线性探测评估，达94.2%。 |
| **UK Biobank Exome Sequencing Dataset** | 数据集 | #人群队列 | 45.5万人 / 1230万变异* | UK Biobank | unknown | 3 | 用于罕见蛋白编码变异与数千表型的exome-wide及基因负荷关联分析。 |
| **UK Biobank Olink Plasma Proteomics** | 数据集 | #人群队列 | 5.4万人 / 2923蛋白* | UK Biobank | unknown | 3 | 用于pQTL定位、蛋白比值rQTL分析及罕见变异-蛋白丰度关联研究。 |
| **Genecorpus-30M** | 数据集 | #单细胞 | 约3000万单细胞* | Genecorpus-30M | unknown | 2 | 作为Geneformer预训练语料，并用于scFM基准污染审计。 |
| **JetClass** | 数据集 | #世界模型 | 未明确（喷注数据集）* | 项目网站公开 | unknown | 2 | 用于HEP-JEPA自监督预训练及top tagging、轻夸克-胶子喷注区分等下游评估。 |
| **Mass General Brigham Biobank** | 数据集 | #人群队列 | 未明确（三库合计>68.3万）* |  | unknown | 2 | 作为ALADYNOULLI框架的三个生物库之一，提供纵向EHR与遗传数据。 |
| **MIMIC-IV** | 数据集 | #人群队列 | 299,000患者；559M事件* | [链接](https://physionet.org/content/mimiciv/) | controlled | 2 | 用于MiGHT-EHR多任务图Transformer的预训练与四任务评估。 |
| **MS COCO** | 数据集 | #世界模型 | 约33万图像* | [链接](https://cocodataset.org/) | unknown | 2 | 用于检测/分割下游迁移评估自监督视觉表征。 |
| **ScanObjectNN** | 数据集 | #世界模型 | 15类约2902对象* | hkust-vgd.github.io/scanobjectnn | unknown | 2 | 用于评估点云掩码自编码器在真实扫描数据上的下游分类性能。 |
| **AllenCell** | 数据集 | #单细胞 #虚拟细胞 | 未明确* | AllenCell | unknown | 1 | 用于评估扰动图像生成模型的表型与检索性能。 |
| **BioBank Japan** | 数据集 | #人群队列 | 第一期约 20 万患者（47 种疾病） | [链接](https://biobankjp.org/) | controlled | 1 | 作为国家生物样本库WGS项目案例，用于比较人群基因组学经验。 |
| **PRM800K** | 数据集 | #Agent | 80万步级标签* | [链接](https://github.com/openai/prm800k) | yes | 1 | 用于训练过程奖励模型PURE。 |
| **ADVANCE** | 数据集 |  |  |  | unknown | 0 |  |
| **Cardiovascular Health Study** | 数据集 | #衰老 | 5,888 人（65 岁以上） | [链接](https://chs-nhlbi.org/) | controlled | 0 |  |
| **Cell Painting Gallery** | 数据集 | #类器官 |  | [链接](https://github.com/broadinstitute/cellpainting-gallery) | yes | 0 |  |
| **CHARLS** | 数据集 | #人群队列 #衰老 |  | [链接](https://charls.pku.edu.cn/) | registration | 0 |  |
| **CODE-15%** | 数据集 |  | 约 34.6 万份心电 / 23.4 万患者 | [链接](https://zenodo.org/records/4916206) | yes | 0 |  |
| **Framingham Heart Study** | 数据集 |  |  | [链接](https://www.framinghamheartstudy.org/) | controlled | 0 |  |
| **GTEx** | 数据集 | #衰老 | 约 950 名供体 · 54 个组织（v8） | [链接](https://gtexportal.org/) | partial | 0 |  |
| **LINCS L1000** | 数据集 | #虚拟细胞 |  | [链接](https://clue.io/) | registration | 0 |  |
| **MESA** | 数据集 |  | 6,814 人（45–84 岁，四个族裔） | [链接](https://www.mesa-nhlbi.org/) | controlled | 0 |  |
| **PTB-XL** | 数据集 |  | 21,799 份心电 / 18,869 人 | [链接](https://physionet.org/content/ptb-xl/) | yes | 0 |  |
| **TCGA** | 数据集 |  |  | [链接](https://portal.gdc.cancer.gov/) | partial | 0 |  |
| **Qwen3-4B** | 模型 | #Agent | 4B参数* |  | unknown | 3 | 作为TEMPO/GRPO信用分配实验的基座模型。 |
| **Qwen2.5-Math-7B** | 模型 | #Agent | 7B参数* | HuggingFace: Qwen/Qwen2.5-Math-7B | unknown | 2 | PURE 与 ScalePRM 实验的基座模型。 |
| **Qwen3-1.7B** | 模型 | #Agent | 1.7B参数* |  | unknown | 2 | 作为TEMPO/GRPO信用分配实验的基座模型。 |
| **MetBAG** | 模型 | #衰老 #人群队列 | 5个器官特异性模型* | MEDICINE门户 | unknown | 1 | 基于107种血浆代谢物的多器官生物年龄时钟，用于预测心脏代谢状况与死亡风险。 |
| **Graph-JEPA** | 模型 | #世界模型 | 图级自监督模型* | [链接](https://github.com/geriskenderi/graph-jepa) | yes | 1 | 图级联合嵌入预测架构自监督模型，代码公开可复用。 |
| **MAE** | 模型 | #世界模型 | ViT-Huge等* | [链接](https://github.com/facebookresearch/mae) | yes | 1 | 掩码自编码器视觉自监督预训练模型。 |
| **MoCo** | 模型 | #世界模型 | ResNet-50等骨干* | [链接](https://github.com/facebookresearch/moco) | yes | 1 | 基于队列与动量编码器的对比自监督视觉表征模型。 |
| **Point-JEPA** | 模型 | #世界模型 | 点云自监督模型* | [链接](https://github.com/Ayumu-J-S/Point-JEPA) | yes | 1 | 面向点云的联合嵌入预测架构自监督模型，代码公开可复用。 |
| **AlphaFold** | 模型 |  |  | [链接](https://github.com/google-deepmind/alphafold) | yes | 0 |  |
| **DNABERT-2** | 模型 |  |  | [链接](https://github.com/MAGICS-LAB/DNABERT_2) | yes | 0 |  |
| **DunedinPACE** | 模型 | #衰老 |  | [链接](https://github.com/danbelsky/DunedinPACE) | yes | 0 |  |
| **Enformer** | 模型 |  |  |  | yes | 0 |  |
| **Nucleotide Transformer** | 模型 |  |  | [链接](https://github.com/instadeepai/nucleotide-transformer) | yes | 0 |  |
| **ALFWorld** | 基准 | #Agent | 未披露具体规模* | [链接](https://alfworld.github.io/) | unknown | 5 | ReAct 与 AgentPRM 用于交互决策/智能体轨迹评测与训练。 |
| **MATH** | 基准 | #Agent | 未在文中明确* | [链接](https://github.com/hendrycks/math) | yes | 3 | 用于评估数学推理准确率（分布内基准）。 |
| **WebShop** | 基准 | #Agent | 未披露具体规模* | [链接](https://webshop-pnlp.github.io/) | unknown | 3 | 长程LLM智能体RL实验环境，用于验证GACA信用分配方法。 |
| **GSM8K** | 基准 | #Agent #世界模型 | 约8.5千道题* | [链接](https://github.com/openai/grade-school-math) | yes | 2 | 用于评估DLLM-JEPA在数学推理任务上的性能提升（+1.8pp）。 |
| **MMLU** | 基准 | #Agent #世界模型 | 约1.4万道选择题* | [链接](https://github.com/hendrycks/test) | unknown | 2 | 用于评估DLLM-JEPA在多学科知识任务上的性能。 |
| **AMC23** | 基准 | #Agent | 未在文中明确* | HuggingFace: AI-MO/aimo-validation-amc | unknown | 2 | PURE 用于数学推理性能评测。 |
| **ProcessBench** | 基准 | #Agent | 未在文中明确* | HuggingFace: Qwen/ProcessBench | unknown | 2 | BiPRM 与 ScalePRM 用于步级错误检测评测。 |
| **PushT** | 基准 | #世界模型 | 2D推块控制任务* |  | unknown | 2 | 用于评估D-JEPA在隐控制与操作任务上的动作选择，达87.89%成功率。 |
| **scIB** | 基准 | #单细胞 | 13任务/23批次/100万细胞* | doi:10.1038/s41592-021-01336-8 | unknown | 2 | 用于评测单细胞数据整合工具及审计scFM基准的预训练污染。 |
| **LOGIQA** | 基准 | #Agent | 未在文中明确* | [链接](https://github.com/csitfun/LogiQA2.0) | yes | 1 | MASPRM 用于多智能体推理评测。 |
| **MemCalib** | 基准 | #Agent | 15000例（13500训练+1500测试）* | [链接](https://github.com/Quark-Medical/memcalib) | yes | 1 | 智能体记忆评测，方法储备了解即可 |
| **NKIBench** | 基准 | #Agent | 来自真实LLM工作负载的AWS Trainium内核，复杂度不一* | [链接](https://github.com/zhang677/AccelOpt) | yes | 1 | 用于评测LLM智能体自主优化AI加速器内核的效果。 |
| **PaperBench** | 基准 | #Agent | 20篇论文，8,316个可评分任务* | [链接](https://github.com/openai/preparedness) | yes | 1 | 评测AI智能体从零复现前沿AI研究的能力。 |
| **R-Judge** | 基准 | #Agent | 569条交互记录，27类风险场景* | [链接](https://github.com/Lordog/R-Judge) | yes | 1 | 用于评估LLM智能体在交互环境中的安全风险意识与风险识别能力。 |
| **SKILLMISEVO-BENCH** | 基准 | #Agent | 未明确（冻结基准）* | [链接](https://github.com/henrymao2004/misevolve) | yes | 1 | 冻结基准，用于评估技能误演化与SAFEEVOLVE修复效果。 |
| **SKILLMISEVO-GYM** | 基准 | #Agent | 25种配置×525任务×25回合* | [链接](https://github.com/henrymao2004/misevolve) | yes | 1 | 生命周期感知测试台，用于研究自改进智能体的技能误演化。 |
| **Socratic-PRMBench** | 基准 | #Agent | 2995条路径，平均8.7步* | [链接](https://github.com/Xiang-Li-oss/Socratic-PRMBench) | yes | 1 | 系统评测PRM在六种推理模式下的过程错误检测能力。 |
| **CPRD Aurum** | 数据库 | #人群队列 | 英国初级保健EHR* | [链接](https://www.cprd.com/) | unknown | 2 | 用于基于Transformer患者嵌入和聚类对阿尔茨海默病与帕金森病进行数据驱动亚型划分。 |
| **ENCODE** | 数据库 | #Agent | 132个转录因子* | [链接](https://www.encodeproject.org/) | yes | 1 | 转录因子结合数据，仅用于基序发现评测。 |
| **Aging Atlas** | 数据库 | #衰老 |  | [链接](https://ngdc.cncb.ac.cn/aging/) | yes | 0 |  |
| **ArrayExpress** | 数据库 |  |  | [链接](https://www.ebi.ac.uk/biostudies/arrayexpress) | yes | 0 |  |
| **CellAge** | 数据库 | #衰老 |  | [链接](https://genomics.senescence.info/cells/) | yes | 0 |  |
| **CELLxGENE Census** | 数据库 | #单细胞 |  | [链接](https://chanzuckerberg.github.io/cellxgene-census/) | yes | 0 |  |
| **ClockBase** | 数据库 | #衰老 |  |  | unknown | 0 |  |
| **dbGaP** | 数据库 | #人群队列 |  | [链接](https://www.ncbi.nlm.nih.gov/gap/) | controlled | 0 |  |
| **DepMap** | 数据库 | #虚拟细胞 |  | [链接](https://depmap.org/portal/) | yes | 0 |  |
| **EGA** | 数据库 | #人群队列 |  | [链接](https://ega-archive.org/) | controlled | 0 |  |
| **EWAS Atlas** | 数据库 | #衰老 |  | [链接](https://ngdc.cncb.ac.cn/ewas/atlas) | yes | 0 |  |
| **GenAge** | 数据库 | #衰老 |  | [链接](https://genomics.senescence.info/genes/) | yes | 0 |  |
| **Gene Expression Omnibus** | 数据库 |  |  | [链接](https://www.ncbi.nlm.nih.gov/geo/) | yes | 0 |  |
| **HuBMAP** | 数据库 | #单细胞 |  | [链接](https://portal.hubmapconsortium.org/) | yes | 0 |  |
| **Human Protein Atlas** | 数据库 |  |  | [链接](https://www.proteinatlas.org/) | yes | 0 |  |
| **MassIVE** | 数据库 |  |  | [链接](https://massive.ucsd.edu/) | yes | 0 |  |
| **Open Genes** | 数据库 | #衰老 |  | [链接](https://open-genes.com/) | yes | 0 |  |
| **Open Targets** | 数据库 |  |  | [链接](https://platform.opentargets.org/) | yes | 0 |  |
| **PRIDE** | 数据库 |  |  | [链接](https://www.ebi.ac.uk/pride/) | yes | 0 |  |
| **recount3** | 数据库 |  |  | [链接](https://rna.recount.bio/) | yes | 0 |  |
| **scPerturb** | 数据库 | #虚拟细胞 |  |  | yes | 0 |  |
| **Single Cell Portal** | 数据库 | #单细胞 |  | [链接](https://singlecell.broadinstitute.org/) | yes | 0 |  |
| **SRA** | 数据库 |  |  | [链接](https://www.ncbi.nlm.nih.gov/sra) | yes | 0 |  |
| **fastGxE** | 工具 | #人群队列 | 32.98倍加速* |  | unknown | 2 | 基因环境交互工具，人群队列可选分析 |

## 日报新发现（28，未核验）

- Analysis of next-generation phenotyping performance for rare diseases across global populations in the GestaltMatcher Database.（数据集，2026-12-20）https://doi.org/10.1038/s41588-026-02868-5
- LongBench: a bulk and single-cell reference dataset for benchmarking long-read RNA sequencing.（数据集，2026-12-20）https://doi.org/10.1038/s41592-026-03353-x
- A pan-cancer harmonized multi-omic drug response dataset for cell lines, organoids, and xenografts（数据集，2026-12-18）https://doi.org/10.64898/2026.12.16.773118
- GWAS summary statistics（数据集，2026-12-14）
- single-cell RNA-seq（数据集，2026-12-14）
- spatial transcriptomics（数据集，2026-12-14）
- UKB-PPP plasma proteomics（数据集，2026-12-14）
- A genome-scale siRNA perturbation atlas mapped by HiMAP-seq（数据集，2026-12-09）https://doi.org/10.64898/2026.12.07.771289
- PM1: A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale（模型，2026-12-09）https://arxiv.org/abs/2612.12226
- Pan-cancer single-cell atlas defines cellular modules and exhausted CD8⁺ T-cell coupling in tumour microenvironments（数据集，2026-12-07）https://doi.org/10.64898/2026.12.01.769934
- BRAIN Initiative Cell Atlas Network (BICAN)（数据集，2026-12-06）
- Precious3GPT: multimodal multi-species multi-omics multi-tissue transformer for aging research and drug discovery.（模型，2026-12-04）https://doi.org/10.18632/aging.206447
- The molecular phenotypes of null alleles in cells (MorPhiC) data resource.（数据集，2026-11-27）https://doi.org/10.1093/nar/gkag1238
- OneK1K（数据集，2026-11-22）
- LACA: a cross-species single-cell resource for exploring longevity and aging-associated cellular and molecular programs.（数据集，2026-11-21）https://doi.org/10.1093/nar/gkag1129
- [dataset] transhumanist-already-exists/pansci-mouse-aging-snrna（数据集，2026-11-08）https://huggingface.co/datasets/transhumanist-already-exists/pansci-mouse-aging-snrna
- Multi-omics in the All Of Us Research Program expands mapping genetic mechanisms in health and disease（数据集，2026-11-04）https://doi.org/10.64898/2026.10.29.26366507
- A haplotype reference panel constructed from 490,319 UK Biobank genomes improves genotype imputation for global populations.（数据集，2026-11-01）https://doi.org/10.1038/s41588-026-02819-0
- ProtCell: a foundation model for single-cell proteomics（模型，2026-10-28）https://doi.org/10.64898/2026.10.22.760932
- CauTrigger: deciphering biological system state transitions by hierarchical causal decomposition.（模型，2026-10-25）https://doi.org/10.1038/s41592-026-03274-9
- An open vision-language model for diverse medical applications.（模型，2026-10-17）https://doi.org/10.1038/s41591-026-04626-w
- scRNA-seq（数据集，2026-10-11）
- VINTER: a generative vision-language model for annotating and interrogating spatial tissues（模型，2026-10-09）https://doi.org/10.64898/2026.10.01.752251
- Urban Genomics in a Rapidly Urbanizing Megacity Reveals Layered Cardiometabolic Genetic Architecture（数据集，2026-10-06）https://doi.org/10.21203/rs.3.rs-10933833/v1
- A pre-train and fine-tune framework for adaptive boosting of pre-trained polygenic risk scores.（模型，2026-10-02）https://doi.org/10.1038/s41467-026-77128-5
- EpiZoo: a DNA sequence-aware foundation model for cross-species single-cell epigenomics（模型，2026-10-02）https://doi.org/10.64898/2026.09.24.754017
- SingPro 2.0: a proteomics-centric knowledge base for single-cell multimodal profiling.（数据集，2026-10-02）https://doi.org/10.1093/nar/gkag933
- NexuST: A Hierarchical Foundation Model for Spatial Transcriptomics（模型，2026-09-29）https://doi.org/10.64898/2026.09.22.753590

## 单篇提及（361，未进主表）

- 数据集：23andMe、AASK、ADE20K、AIDA v2、ALSPAC、Adamson、Adamson Perturb-seq dataset、AudioSet、AudioSet-20K、CARDINAL、COCO-Stuff、CODERData、CTRP、CeNGEN、Cell Painting、Cityscapes、DFTJ Cohort、Danish National Patient Register (DNPR)、Droid、EPIC-Norfolk、ESC-50、EST-Health-30、Estonian Biobank、FEVER、FSD50K、Fenland Study、Framingham Offspring Study (FOS)、GIANT Consortium、GSE67752、Generation Scotland、HAECA (Human Aging Endothelial Cell Atlas)、HM3D v0.2、HotpotQA、HumanST-46M、ImageOmicsNet-300M、Integrated Mega-scale Atlas、Israel 10K Project、JUMP-CP、JUMP-MOA、JUMP-Target2、JUMP-lite、KORA cohort、LVIS、Libri-light、LibriSpeech、Lorenz attractor trajectories、Lothian Birth Cohort 1936、MERFISH whole mouse brain atlas、MESA Study、MGB Biobank、MIMIC-III、MNIST、MODIS、McFarland、Mexico City Prospective Study (MCPS)、Mount Sinai Health System EHR、Mouse and Human Brain Microglia Single-Cell Atlas、Norman、Norman Perturb-seq dataset、PURE、Pan-UK Biobank GWAS、Penn Medicine BioBank (PMBB)、PerturbReason、Replogle、Replogle Perturb-seq dataset、Retinal Organoid Brightfield Time-Lapse Dataset、Robomimic、SCIPRM70K、SEA-AD、ST-bank、SciPlex3、SenSkin、Sentinel-1、Sentinel-2、SpatialCorpus-110M、Taiwan Precision Medicine Initiative (TPMI)、UCLA Biobank、UK Biobank Exome Sequencing Consortium (UKB-ESC) data、UK Biobank NMR Metabolomics、UK Biobank Polygenic Risk Score Release
- 模型：AB-PRS、AROMA、ATM (Age-dependent Topic Model)、AURORA、AlphaEarth、AlphaFold-Multimer、AlphaGenome、BEHRT、BYOL、Borzoi、BrainBeacon、CAME、CLM-X、CLOOME、CMAE、CPA、CTBA、CTransPath、Cell-o1、CellFM、CellFlux、CellOT、CellPLM、CellPaintSSL、CellWorld、Chreode、ClinicalAge、D-SPIN、DINO-WM、DeepSeek-R1、DeepSeekMath 7B、DiRL、ECM Aging Clock、EHR-MPC、EPOCH、EpiZoo、Foresight、Foresight-England、GOLD BioAge、GPN-Star、GRASP、GenEHR、GenVinci、GeneCompass、GenePT、GraphCL、HELICS、Healthspan Proteomic Score (HPS)、JEPA-Anything、JEPA-DNA、LaMamba-Diff、Leigh brain organoid scRNA-seq deep learning drug repositioning model、LifeLong Digital Twin、LinAge2、Longitudinal Proteomic Aging Index (LPAI)、MEGASCORE、MILTON、MSGene、MSKAge / MSKAgeMort、Med-BERT、MetaboHealth、Metabolic Vulnerability Index (MVX)、MiGHT-EHR、Mouse-Geneformer、MrVI、NOAH、NexuST、Nicheformer、OMICmAge、OmiCLIP、OpenPhenom、PM1、PRS-PAD、PRnet、PTM-Mamba、PULSE、Pasta、PathwayAge、PedBE、PerturbGen
- 基准：ABC-Bench、AI4AI-Bench、AdaJEPA、BAISBench、BIRD、BLADE、BioDataLab、BioKGBench、BioML-bench、BiomniBench、BixBench、CORE-Bench、CellBench、CellPuzzles、ComputAgeBench、D4RL、DiscoverPhysics、EHRMENEIA、GSM-HARD、GSM-Plus、Gaia2、HAPNEST、HLE、Hofmarcher、HumanEval、LAB-Bench、LABBench2、LMR-BENCH、MATH500、MLAgentBench、MMLU-Medical、MedMCQA、MedPRMBench、MedQA、Moshkov、OGBench-Cube、OfficeQA、PASCAL VOC、PertEval-scFM、PerturBench、PerturbQA、ProteinGym、RSIBench-Data、RoboTwin、SEAGym、SciIntegrity-Bench、ScienceAgentBench、SealQA、SoundnessBench、StreamBench、Systema、Terminal-Bench 2.0、ToolMaker Benchmark、TwoRoom、VTAB、Virtual Cell Challenge 2026、X-ARES、baselineLD、scEval、stable-worldmodel
- 数据库：Allen Brain Atlas、CMAP、Cell Landscape、ChIP-Atlas、CollecTRI、DISCO (single-cell database)、GeneATLAS、Immunosenescence Inventory、LACA、MCATS、MorPhiC、Proteome-Phenome Atlas、STP
- 工具：AIDE、AgentPRM、BASIL、BOLT-LMM、BioLLM、Biolearn、CINEMA-OT、CODRP、CROP-seq、Cell-Eval、CellOracle、CellPaint-POSH、CellProfiler、ClockBase Agent、DeGAs、EHRAgent、ERA、EvoScientist、FaithRL、GEPA、Harmony、ICD-8 to ICD-10 unidirectional mapping、Intuitor、K-Dense、KASM、LWD-Miniscope、LivAge、Loki、Longevity Claw、MEDICINE portal、MatClaw、MetabHub、Nahual、OSCAR、PHESANT、PRS-PheWAS atlas web application、PheMIME、PheWeb、Phecodes、ROSE、ReAct、Robin、Rosetta、SAFEEVOLVE、SARDINE、SCOPE、SCanSNP、SIQReg、SPAC-seq、SPA_GRM、STELLA、SenePy、SpatialQM、Superb-seq、TARDIS、TEAPEE、TFActProfiler、The AI Scientist、TranslAGE、TreeRL、Trellis、UK Biobank PRS Benchmarking Software、UKB-MDRMF、Virtual Biotech、[18F]FPyGal、copairs、leakcheck、moscot、qRIBOmap、scContam、ukbnmr
