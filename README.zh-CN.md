[English](README.md) · **简体中文** · [专题导读](docs/reading-notes.zh-CN.md) · [BibTeX](references.bib) · [参与整理](CONTRIBUTING.md)

# Awesome AI for Device and Fabrication

**生物电子器件制造领域的 LLM 评测与递归自我改进（RSI）文献综述。** 收录 48 项研究与项目，覆盖柔性电极、工艺优化、器件设计、实验反馈和跨任务迁移。

![四个阅读问题，分别涉及器件布局、实物制造、性能测量和方法迁移](assets/device-map.svg)

## 从哪里读起

- **关心柔性电极。** 先看 [DeviceAgent](https://doi.org/10.1101/2025.10.10.681748) 如何比较版图生成，再看 [APEX](https://arxiv.org/abs/2511.02071) 如何在洁净室协助操作人员，最后看 [AIDE](https://arxiv.org/abs/2612.25217) 如何验证实物拉伸性能。
- **关心评测是否可信。** 对照 [MatIndExam](https://xiaomi-mat-core.xiaomi.com/research/materials-industry-exam) 的工业数据、[DeepPCB](https://github.com/arx-lab/deeppcb) 的工程评审与 [AISLE](https://arxiv.org/abs/2612.09490) 的实验反馈，查清每项分数对应什么证据。
- **关心自我改进。** 对读 [RSI4S-Bench](https://arxiv.org/abs/2612.10785) 和 [Waiting for Gödel](https://arxiv.org/abs/2612.06167)，区分改进当前设计、迁移研究方法和提高后续改进能力。

> **关键区别**　一个团队可以在同一篇论文中比较多个模型，并展示一件成功的器件。要据此比较各模型的制造表现，还需确认每个模型的设计是否都经历了可比的制样和测试。[查看证据对照表 →](docs/reading-notes.zh-CN.md)

## 目录

- [生物电子器件制造](#bioelectronics) · 3
- [柔性器件与工艺优化](#soft-devices) · 9
- [器件设计与制造的 LLM 评测](#benchmarks) · 11
- [实验反馈与硬件验证](#experiments) · 10
- [递归自我改进](#rsi) · 8
- [神经器件测量](#measurements) · 3
- [科研数据分析](#further-reading) · 4

题名链接指向论文或项目原页，刊物与年份对应所链接版本。arXiv 和 bioRxiv 标注的是预印本。仓库链接指向作者公开的材料，可能只含数据或部分代码。

<a id="bioelectronics"></a>

## 生物电子器件制造

这三篇工作把模型放在制造流程的不同位置。先读电极版图，再看洁净室操作，最后看互连结构能否通过实物测试。

| 工作与来源 | 证据或改进对象 | 研究内容与局限 |
|---|---|---|
| **[DeviceAgent](https://doi.org/10.1101/2025.10.10.681748)**<br>bioRxiv 2025 · [全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC12632741/) | LLM · 网状电极 | 图 2f 比较 6 个模型的版图完成度。其中 5 个模型有完整跑通的记录，图 2g–h 仅对这些成功试次统计 token 用量和耗时。研究人员另行制备可拉伸阵列并记录心脏场电位。 |
| **[APEX](https://arxiv.org/abs/2511.02071)**<br>arXiv 2025 | 人机协作 · 洁净室 | 系统识别仪器、工序和操作错误。研究人员在辅助下制备软质 SEBS 神经探针，展示单神经元记录。 |
| **[AIDE](https://arxiv.org/abs/2612.25217)**<br>arXiv 2026 | LLM · 蛇形互连 | 智能体利用有限元和主动学习优化蛇形互连，最终方案实测拉伸率达 121.6%。循环疲劳寿命需要单独验证。 |

<a id="soft-devices"></a>

## 柔性器件与工艺优化

以下实验以非大语言模型的机器学习方法为主。重点看测量结果如何改变下一次设计，以及哪些结论仍需要额外实验。

| 工作与来源 | 证据或改进对象 | 研究内容与局限 |
|---|---|---|
| **[Strain-insensitive electrodes](https://doi.org/10.1038/s41467-026-68484-3)**<br>Nat. Commun. 2026 · [仓库](https://github.com/yhcbloom14/stretchable_conductor) | 主动学习 · 循环电阻 | 机器人实验辅助选择中间层，研究人员对金导体做 5 万次拉伸循环。可查阅[训练与循环数据](https://doi.org/10.5281/zenodo.17931375)核对耐久性结论。 |
| **[Adaptive OECT experiments](https://doi.org/10.1038/s44286-025-00318-3)**<br>Nat. Chem. Eng. 2025 · [仓库](https://github.com/polybot-nexus/robo_advisor_dashboard) | 自适应搜索 · 晶体管 | 决策系统允许研究人员介入 64 次有机电化学晶体管实验，输出迁移率与体积电容的乘积，反映材料在器件中的表现。 |
| **[Laser-induced graphene](https://doi.org/10.1016/j.snb.2025.137466)**<br>Sens. Actuators B 2025 | 贝叶斯优化 · 激光刻写 | 按方阻优化聚酰亚胺上的激光加工参数，随后用拉曼光谱评估葡萄糖检测。加工优化和传感验证采用不同指标。 |
| **[Polybot electronic films](https://doi.org/10.1038/s41467-024-55655-3)**<br>Nat. Commun. 2025 · [仓库](https://github.com/polybot-nexus/PEDOT_PSS_supporting_data) | 贝叶斯优化 · 涂布 | 自动平台优化 PEDOT:PSS 溶液加工，测量电导率与薄膜缺陷，再检验放大涂布面积后能否保持性能。 |
| **[Iontronic pressure sensors](https://doi.org/10.1073/pnas.2320222121)**<br>PNAS 2024 · [仓库](https://github.com/hsd1503/data-driven-inverse-design-of-flexible-pressure-sensors) | 逆向设计 · 电容 | 以代理模型和力学约束筛选微结构，用成型后的传感器测量动态与循环载荷下的电容响应。 |
| **[PANDA](https://doi.org/10.1039/D4MH00797B)**<br>Mater. Horiz. 2024 · [仓库](https://github.com/BU-KABlab/PANDA-SDL) | 贝叶斯优化 · 电沉积 | 平台调整聚合物电沉积条件并测量光学开关响应，实验反馈针对薄膜性能。 |
| **[Printed hydrogel traces](https://doi.org/10.1002/aisy.202300152)**<br>Adv. Intell. Syst. 2023 | 贝叶斯优化 · 走线 | 在手套上打印导电水凝胶引线，依据实测手势响应选择下一轮走线形状。 |
| **[Automatic strain sensor design](https://doi.org/10.1038/s42256-021-00434-8)**<br>Nat. Mach. Intell. 2022 · [仓库](https://github.com/jiali1025/Automatic_Strain_Sensor_Design) | 主动学习 · 制备配方 | 研究人员在 12 轮实验中制备 125 个应变传感器，再用软体夹爪检验推荐配方的实际表现。 |
| **[Imprinted cortisol sensors](https://doi.org/10.1021/acsami.2c02474)**<br>ACS AMI 2022 | 高斯过程 · 灵敏度 | 用 72 种合成条件下的电化学测量指导聚合物制备，再以皮质醇检测灵敏度验证推荐条件。 |

<a id="benchmarks"></a>

## 器件设计与制造的 LLM 评测

先看证据一栏。题目可能要求模型根据存档数据做制造决策、检查版图，或运行仿真。三种结果支持的结论不同。

| 工作与来源 | 证据或改进对象 | 研究内容与局限 |
|---|---|---|
| **[MatIndExam](https://xiaomi-mat-core.xiaomi.com/research/MatIndExam-Paper.pdf?v=0f7c4e04)**<br>Xiaomi 2026 · [项目](https://xiaomi-mat-core.xiaomi.com/research/materials-industry-exam) | 研发决策 | 多道题分别评价分析依据和最终决策。论文介绍了 80 道题，第 19 页说明为减少题库污染，暂不公开整套评测。 |
| **[DeepPCB](https://github.com/arx-lab/deeppcb/blob/main/DeepPCB.pdf)**<br>Report 2026 · [仓库](https://github.com/arx-lab/deeppcb) | PCB 版图评审 | 672 份版图中，652 份通过连通性与设计规则检查，206 份满足全部工程要求。[开尔文采样评审](https://github.com/arx-lab/deeppcb/blob/main/verifier/kelvin-sense/instructions.md)展示了两者的差别。 |
| **[AnalogLayoutWorld](https://arxiv.org/abs/2611.16991)**<br>arXiv 2026 · [仓库](https://github.com/Nova-Silicon/AnalogLayoutWorld) | 版图后仿真 | 将晶体管网表转成 GDS 版图，分别检查物理规则、寄生参数提取后的电学行为和布局质量。 |
| **[PostEDA-Bench](https://arxiv.org/abs/2605.06936)**<br>arXiv 2026 · [仓库](https://github.com/pengjas/posteda-bench) | 设计收敛 | 一类任务修复版图违规，另一类权衡功耗、性能与面积。修正规则错误未必改善其他指标。 |
| **[CADAgentBench](https://arxiv.org/abs/2612.06015)**<br>arXiv 2026 · [仓库](https://github.com/cadagentbench/cadagentbench) | 留出载荷 | 设计题先用已知载荷和留出载荷检验结构可行性，再奖励减重。重建题单独检查几何形状。 |
| **[PhysDesignBench](https://arxiv.org/abs/2611.40007)**<br>arXiv 2026 · [项目](https://physdesignbench.com/) | 仿真预算 | 限时并限制仿真次数，让智能体迭代设计，再独立检验物理可行性与性能。 |
| **[MUSE](https://arxiv.org/abs/2605.28579)**<br>arXiv 2026 | 装配几何 | 更新版论文比较装配图并检查几何体的连接关系、接口类型和间隙。代码能够运行只是第一项检查。 |
| **[FAB-Bench](https://arxiv.org/abs/2605.26476)**<br>arXiv 2026 · [仓库](https://github.com/futurefab-cn/fab-bench) | 半导体制造文档 | 分别考查能否找到相关工艺文档、能否依据文档回答问题。该评测未测量晶圆良率。 |
| **[MatToolBench](https://arxiv.org/abs/2609.37053)**<br>arXiv 2026 · [项目](https://mattoolbench.github.io/) | 软件操作 | 覆盖材料软件的图形界面、脚本和数据库查询。即使单步操作正确，跨软件传递结果也可能失败。 |
| **[PolyReal](https://arxiv.org/abs/2604.02934)**<br>arXiv 2026 · [项目](https://polyreal-benchmark.github.io/) | 聚合物实验记录 | 同时考察原始实验数据、实验室场景和聚合物机理。建议分开看数据提取和机理推断表现。 |
| **[FDM-Bench](https://arxiv.org/abs/2412.09819)**<br>arXiv 2024 · [仓库](https://github.com/AhmadrezaNia/FDM-Bench) | 打印诊断 | 从标注的 G-code 识别异常并诊断熔融沉积打印问题。可与 LLM-3D Print 的现场干预对照。 |

<a id="experiments"></a>

## 实验反馈与硬件验证

前一组考察智能体如何使用实验反馈，后一组追踪设计到实物的过程。即使没有多模型排名，样机仍能提供有用的设计证据。

| 工作与来源 | 证据或改进对象 | 研究内容与局限 |
|---|---|---|
| **[AI Scientists’ Last Exam](https://arxiv.org/abs/2612.09490)**<br>arXiv 2026 · [仓库](https://github.com/MasterAI-EAM/ai-scientists-last-exam) | 评测 · 实验与仿真 | 智能体在有限预算内选择实验。比较结果前，先核对[各任务](https://aisle.science/tasks.html)的反馈究竟来自实验室还是模拟环境。 |
| **[Autonomous Science Bench](https://arxiv.org/abs/2610.18449)**<br>arXiv 2026 · [仓库](https://github.com/Open-SSI/autonomous-science-bench) | 评测 · 回放或模拟 | 要求既能发现高性能候选，又能对未见样品排序。材料任务回放已有测量，重复评测无需重新制样。 |
| **[MADE](https://proceedings.mlr.press/v306/malik26a.html)**<br>ICML 2026 · [仓库](https://github.com/diffractivelabs/MADE) | 评测 · 计算反馈 | 限定查询次数，使探索产生代价。候选材料通过计算反馈判断，尚未进入实物合成。 |
| **[IoT-SkillsBench](https://arxiv.org/abs/2603.19583)**<br>arXiv 2026 · [仓库](https://github.com/iot-agent/iot-skillsbench) | 评测 · 实机 | 在已有开发板和外设上运行生成的固件。实机验证的是代码，开发板制造不在任务范围内。 |
| **[OpticsLab](https://arxiv.org/abs/2612.13082)**<br>arXiv 2026 | 评测 · 仿真 | 在模拟光学平台引入漂移、对准误差和探测器噪声，观察设备非理想性如何影响实验推理。 |
| **[JARVIS](https://arxiv.org/abs/2611.26503)**<br>arXiv 2026 | 系统 · 电路板 | 机器人系统先在数字孪生中预演，再制备电路，用示波器和实时模拟器测试。 |
| **[VortexChat](https://arxiv.org/abs/2608.20688)**<br>arXiv 2026 | 系统 · 光子器件 | 用全波仿真指导集成光子设计，再制作太赫兹复用器，实测效率、模式纯度与串扰。 |
| **[Recipe Language Model](https://doi.org/10.1016/j.eng.2026.04.002)**<br>Engineering 2026 | 系统 · 光伏器件 | 专用模型为机器人制备钙钛矿太阳能电池推荐配方，光伏实测结果反馈到下一轮。 |
| **[Microfluidic prototyping](https://doi.org/10.1108/RPJ-03-2026-0148)**<br>Rapid Prototyp. J. 2026 | 系统 · 微流控 | 通过 Python 将模型输出转为可打印几何，用显微测量检查尺寸，用压力测试检查通道完整性。 |
| **[LLM-3D Print](https://arxiv.org/abs/2408.14307)**<br>arXiv 2024 | 系统 · 过程控制 | 智能体监测沉积过程，发现缺陷后调整打印参数。关键在于能否在打印过程中纠正异常。 |

<a id="rsi"></a>

## 递归自我改进

下一轮能保留什么？更好的电极、可以迁移的搜索方法，以及更善于改写自身方法的智能体，是三种不同的成果。下列论文从生物电子以外的领域提供比较依据。

| 工作与来源 | 证据或改进对象 | 研究内容与局限 |
|---|---|---|
| **[RSI4S-Bench](https://arxiv.org/abs/2612.10785)**<br>arXiv 2026 · [仓库](https://github.com/PKU-YuanGroup/RSI4S) | 评测 · 迁移 | 分开评估修改研究程序、改写上层智能体，以及把改进后的智能体迁移到另一项目。论文报告的迁移收益并不稳定。 |
| **[RSI-Exam 1.0](https://arxiv.org/abs/2612.12838)**<br>arXiv 2026 · [仓库](https://github.com/aiming-lab/RSI-Exam) | 评测 · 研究方法 | 利用可见测试改进已有方法，再由独立程序在隐藏输入上运行一次最终提交。直接受检的是研究方法。 |
| **[Waiting for Gödel](https://arxiv.org/abs/2612.06167)**<br>arXiv 2026 | 研究 · 改写能力 | 让原始与演化后的改写器处理相同目标。验证分数上升未能可靠预示下一次修改会更好。 |
| **[ScienceBuddy](https://arxiv.org/abs/2609.17523)**<br>arXiv 2026 · [仓库](https://github.com/Gen-Verse/ScienceBuddy) | 系统 · 代码与权重 | 先改智能体运行程序，再更新策略权重。独立测试任务有助于区分工作流改动和模型适应带来的影响。 |
| **[AIDE²](https://arxiv.org/abs/2609.26457)**<br>arXiv 2026 | 研究 · 科研智能体 | 固定外层改写器，修改搜索与记忆代码。论文分开讨论向未见任务迁移的效果与改写能力本身。 |
| **[Darwin Gödel Machine](https://arxiv.org/abs/2505.22954)**<br>arXiv 2025 · [仓库](https://github.com/jennyzzt/dgm) | 系统 · 智能体代码 | 保存多个修改后的编程智能体。跨基准迁移提供了独立于候选筛选任务的另一种检验。 |
| **[GEPA](https://arxiv.org/abs/2507.19457)**<br>arXiv 2025 · [仓库](https://github.com/gepa-ai/gepa) | 对照 · 提示词 | 固定优化器读取执行轨迹并修订提示词，可用来观察优化器本身保持不变时系统能获得多少提升。 |
| **[Gödel Agent](https://arxiv.org/abs/2410.04444)**<br>arXiv 2024 · [仓库](https://github.com/Arvid-pku/Godel_Agent) | 系统 · 更新逻辑 | 运行中的智能体可修改策略与更新逻辑。最终答题准确率反映解题表现，只覆盖递归改进主张的一部分。 |

<a id="measurements"></a>

## 神经器件测量

以下为实物测量的参考论文，用来界定器件指标的含义，不涉及模型排名。

| 工作与来源 | 证据或改进对象 | 研究内容与局限 |
|---|---|---|
| **[Spiral-NeuroString](https://doi.org/10.1038/s41586-025-09481-2)**<br>Nature 2025 · [补充材料](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-025-09481-2/MediaObjects/41586_2025_9481_MOESM1_ESM.pdf) | 卷绕互连 | 补充说明 3–4 介绍卷绕几何。补图 20 和 46 分别在不同测试条件下讨论循环电阻与通道耦合。 |
| **[NeuroString](https://doi.org/10.1038/s41586-022-04615-2)**<br>Nature 2022 | 神经化学传感 | 石墨烯与弹性体复合传感器用于检测神经递质。电流读出的噪声定义与细胞外电压记录不同。 |
| **[Crosstalk in Polymer Microelectrode Arrays](https://pmc.ncbi.nlm.nih.gov/articles/PMC8361849/)**<br>Nano Res. 2021 | 电学耦合 | 等效电路与分隔的测试槽说明了负载和周围介质怎样影响通道耦合的解读。 |

<a id="further-reading"></a>

## 科研数据分析

这些评测关注采集之后的数据处理，帮助区分信号分析能力与器件本身的性能。

| 工作与来源 | 证据或改进对象 | 研究内容与局限 |
|---|---|---|
| **[AI4Sci-Bench](https://arxiv.org/abs/2612.13502)**<br>arXiv 2026 · [仓库](https://github.com/scaleapi/ai4sci-benchmark-public) | 独立验证 | 独立程序重跑提交内容，并核对专家设计的检查项。可阅读公开题面，评分文件需要另行申请。 |
| **[NeuroSignalBench](https://benchmarks.bio/neurosignal)**<br>Project 2026 | 信号分析 | 从神经记录（包括脉冲序列）中提取答案。[项目说明](https://blog.latch.bio/p/investigating-agentic-ais-ability)介绍分析场景。得分不能反映探针本身的性能。 |
| **[NeuroscienceBench](https://latch.bio/neurobench)**<br>Project 2026 | 研究解读 | 将研究数据与具体科学问题配对。例如解读 spike sorting 的结果时，准确性指标的选择会影响结论。 |
| **[ScienceAgentBench](https://arxiv.org/abs/2410.05080)**<br>arXiv 2024 · [仓库](https://github.com/OSU-NLP-Group/ScienceAgentBench) | 可执行分析 | 把已发表研究中的分析工作交给模型编程完成。运行程序并检查产物，可以发现文字解释掩盖的错误。 |

## 收录与维护

优先收录制造了器件并给出实测结果的工作，以及明确比较模型或检验改进能否迁移的研究。保留一组非 LLM 工艺优化和神经器件测量论文作为对照。所有评述均基于论文或作者提供的项目资料，尚未独立复现实验。

这是文献综述仓库。欢迎按[贡献指南](CONTRIBUTING.md)补充论文或纠错。整理方式参考 [Awesome World Models](https://github.com/knightnemo/Awesome-World-Models)。更广泛的科研智能体文献可见 [Awesome Agents for Science](https://github.com/OSU-NLP-Group/awesome-agents4science)。
