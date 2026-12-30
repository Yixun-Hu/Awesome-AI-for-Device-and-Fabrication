**English** · [简体中文](README.zh-CN.md) · [Reading notes](docs/reading-notes.md) · [BibTeX](references.bib) · [Contribute](CONTRIBUTING.md)

# Awesome AI for Device and Fabrication

**A review of LLM benchmarks and recursive self-improvement (RSI) in device engineering, with a focus on bioelectronics fabrication.** These 48 studies and projects span soft electrodes, process optimization, design verification, experimental feedback and transfer.

![Four questions about device layout, fabrication, measurement and transfer](assets/device-map.svg)

## Start here

- **Flexible electrodes.** Follow a mesh layout in [DeviceAgent](https://doi.org/10.1101/2025.10.10.681748), a cleanroom operator in [APEX](https://arxiv.org/abs/2511.02071) and a physical stretch test in [AIDE](https://arxiv.org/abs/2612.25217).
- **Benchmark evidence.** Compare industrial records in [MatIndExam](https://xiaomi-mat-core.xiaomi.com/research/materials-industry-exam), engineering review in [DeepPCB](https://github.com/arx-lab/deeppcb) and experimental feedback in [AISLE](https://arxiv.org/abs/2612.09490). What does each score establish?
- **Self-improvement.** Read [RSI4S-Bench](https://arxiv.org/abs/2612.10785) with [Waiting for Gödel](https://arxiv.org/abs/2612.06167) to distinguish improving a solution, transferring a method and becoming better at making the next improvement.

> **A distinction worth checking**　A paper can compare several models and show a working device. A comparison of fabrication performance also needs evidence that designs from each model went through comparable builds and tests. [Read the evidence matrix →](docs/reading-notes.md)

## Contents

- [Bioelectronics fabrication](#bioelectronics) · 3
- [Soft devices and process optimization](#soft-devices) · 9
- [LLM benchmarks for design and fabrication](#benchmarks) · 11
- [Experimental feedback and hardware validation](#experiments) · 10
- [Recursive self-improvement](#rsi) · 8
- [Neural device measurements](#measurements) · 3
- [Scientific data analysis](#further-reading) · 4

Titles link to the primary paper or project. Source labels describe the linked version. arXiv and bioRxiv denote preprints. Repository links may provide only data or selected code.

<a id="bioelectronics"></a>

## Bioelectronics fabrication

Read these three papers together. They put the model at different points in the same workflow, from drawing an electrode to assisting a cleanroom operator and testing a finished interconnect.

| Work and source | Evidence or target | What the study establishes |
|---|---|---|
| **[DeviceAgent](https://doi.org/10.1101/2025.10.10.681748)**<br>bioRxiv 2025 · [Full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC12632741/) | LLM · mesh electrodes | Fig. 2f compares six models on layout completion. Only five had fully successful runs, which are the basis for the token and time comparisons in Fig. 2g–h. Researchers fabricate stretchable arrays and record cardiac field potentials. |
| **[APEX](https://arxiv.org/abs/2511.02071)**<br>arXiv 2025 | Human + AI · cleanroom | The system identifies tools and process steps and flags mistakes during fabrication. Human operators make soft SEBS neural probes and demonstrate single-unit recording. |
| **[AIDE](https://arxiv.org/abs/2612.25217)**<br>arXiv 2026 | LLM · serpentine traces | Agents optimize a serpentine interconnect using finite elements and active learning. The authors measure 121.6% stretchability on the final design. Fatigue life needs separate evidence. |

<a id="soft-devices"></a>

## Soft devices and process optimization

These experimental studies use other forms of machine learning. They show which physical measurements can guide a design decision, and which claims require another experiment.

| Work and source | Evidence or target | What the study establishes |
|---|---|---|
| **[Strain-insensitive electrodes](https://doi.org/10.1038/s41467-026-68484-3)**<br>Nat. Commun. 2026 · [Repo](https://github.com/yhcbloom14/stretchable_conductor) | Active learning · cyclic resistance | Robotic experiments inform an interlayer design. The team tracks a gold conductor through 50,000 stretch cycles. [Training and cycling data](https://doi.org/10.5281/zenodo.17931375) make the durability claim inspectable. |
| **[Adaptive OECT experiments](https://doi.org/10.1038/s44286-025-00318-3)**<br>Nat. Chem. Eng. 2025 · [Repo](https://github.com/polybot-nexus/robo_advisor_dashboard) | Adaptive search · transistor | An advisor incorporates optional human input across 64 experiments on organic electrochemical transistors. The reported mobility–capacitance product measures a device-relevant materials property. |
| **[Laser-induced graphene](https://doi.org/10.1016/j.snb.2025.137466)**<br>Sens. Actuators B 2025 | Bayesian search · laser writing | The search tunes laser processing on polyimide against sheet resistance. The authors then evaluate glucose sensing by Raman spectroscopy, a distinct optical readout. |
| **[Polybot electronic films](https://doi.org/10.1038/s41467-024-55655-3)**<br>Nat. Commun. 2025 · [Repo](https://github.com/polybot-nexus/PEDOT_PSS_supporting_data) | Bayesian search · coating | An automated platform adjusts solution processing for PEDOT:PSS. Conductivity, film defects and scale-up tests document what survives a larger coating area. |
| **[Iontronic pressure sensors](https://doi.org/10.1073/pnas.2320222121)**<br>PNAS 2024 · [Repo](https://github.com/hsd1503/data-driven-inverse-design-of-flexible-pressure-sensors) | Inverse design · capacitance | A surrogate and mechanical constraints select microstructures. Molded sensors provide dynamic and cyclic measurements of the capacitance response. |
| **[PANDA](https://doi.org/10.1039/D4MH00797B)**<br>Mater. Horiz. 2024 · [Repo](https://github.com/BU-KABlab/PANDA-SDL) | Bayesian search · deposition | The platform changes polymer electrodeposition conditions and observes optical switching. Its experimental feedback concerns film performance. |
| **[Printed hydrogel traces](https://doi.org/10.1002/aisy.202300152)**<br>Adv. Intell. Syst. 2023 | Bayesian search · geometry | A printer deposits conductive hydrogel traces on a glove. Responses to hand poses guide the geometry selected for the next print. |
| **[Automatic strain sensor design](https://doi.org/10.1038/s42256-021-00434-8)**<br>Nat. Mach. Intell. 2022 · [Repo](https://github.com/jiali1025/Automatic_Strain_Sensor_Design) | Active learning · recipe | The authors fabricate 125 strain sensors over 12 rounds. A soft gripper tests whether the recommended recipes work in use. |
| **[Imprinted cortisol sensors](https://doi.org/10.1021/acsami.2c02474)**<br>ACS AMI 2022 | Gaussian process · sensitivity | Electrochemical measurements across 72 synthesis conditions guide polymer synthesis. The study validates the selected condition by measuring cortisol sensitivity. |

<a id="benchmarks"></a>

## LLM benchmarks for design and fabrication

Start with the evidence column. A benchmark can test a manufacturing decision from archived evidence, inspect a layout, or run a simulator. Each gives a different kind of assurance.

| Work and source | Evidence or target | What the study establishes |
|---|---|---|
| **[MatIndExam](https://xiaomi-mat-core.xiaomi.com/research/MatIndExam-Paper.pdf?v=0f7c4e04)**<br>Xiaomi 2026 · [Site](https://xiaomi-mat-core.xiaomi.com/research/materials-industry-exam) | R&D decisions | Many tasks score supporting evidence separately from the final decision. The authors describe 80 tasks and withhold the full suite to limit contamination (p. 19). |
| **[DeepPCB](https://github.com/arx-lab/deeppcb/blob/main/DeepPCB.pdf)**<br>Report 2026 · [Repo](https://github.com/arx-lab/deeppcb) | PCB layout review | Of 672 layouts, 652 met connectivity and design-rule checks. Only 206 met all engineering criteria. The [Kelvin sensing review](https://github.com/arx-lab/deeppcb/blob/main/verifier/kelvin-sense/instructions.md) shows the difference. |
| **[AnalogLayoutWorld](https://arxiv.org/abs/2611.16991)**<br>arXiv 2026 · [Repo](https://github.com/Nova-Silicon/AnalogLayoutWorld) | Post-layout simulation | Agents turn transistor netlists into GDS layouts. Separate checks cover physical rules, electrical behavior after extraction and layout quality. |
| **[PostEDA-Bench](https://arxiv.org/abs/2605.06936)**<br>arXiv 2026 · [Repo](https://github.com/pengjas/posteda-bench) | Design closure | One task family repairs layout violations. Another asks agents to balance power, performance and area. Fixing a violation need not improve the other objectives. |
| **[CADAgentBench](https://arxiv.org/abs/2612.06015)**<br>arXiv 2026 · [Repo](https://github.com/cadagentbench/cadagentbench) | Held-out loads | Design tasks test structural feasibility with visible and held-out loads before rewarding lower mass. Reconstruction tasks check geometry separately. |
| **[PhysDesignBench](https://arxiv.org/abs/2611.40007)**<br>arXiv 2026 · [Site](https://physdesignbench.com/) | Simulation budget | Time and simulator calls constrain design revisions. An independent evaluation checks physical feasibility and performance. |
| **[MUSE](https://arxiv.org/abs/2605.28579)**<br>arXiv 2026 | Assembly geometry | The updated paper compares assembly graphs and inspects geometry for connectivity, interface type and clearance. Code execution is only the first check. |
| **[FAB-Bench](https://arxiv.org/abs/2605.26476)**<br>arXiv 2026 · [Repo](https://github.com/futurefab-cn/fab-bench) | Semiconductor records | Separates finding the right semiconductor process documents from answering with evidence. It does not measure wafer yield. |
| **[MatToolBench](https://arxiv.org/abs/2609.37053)**<br>arXiv 2026 · [Site](https://mattoolbench.github.io/) | Software operation | Tests GUI actions, scripting and database access in materials software. A correct output can still be lost in a handoff between tools. |
| **[PolyReal](https://arxiv.org/abs/2604.02934)**<br>arXiv 2026 · [Site](https://polyreal-benchmark.github.io/) | Polymer experiments | Places raw measurements and laboratory scenes alongside mechanism questions. Read the extraction and reasoning scores separately. |
| **[FDM-Bench](https://arxiv.org/abs/2412.09819)**<br>arXiv 2024 · [Repo](https://github.com/AhmadrezaNia/FDM-Bench) | Print diagnostics | Tests whether a model can spot anomalies in labeled G-code and troubleshoot fused deposition modeling. Compare with live intervention in LLM-3D Print. |

<a id="experiments"></a>

## Experimental feedback and hardware validation

The first group asks how agents act on evidence. The second follows a proposed device through fabrication. A prototype can validate a design even when the study never ranks competing models.

| Work and source | Evidence or target | What the study establishes |
|---|---|---|
| **[AI Scientists’ Last Exam](https://arxiv.org/abs/2612.09490)**<br>arXiv 2026 · [Repo](https://github.com/MasterAI-EAM/ai-scientists-last-exam) | Benchmark · lab and simulation | Agents choose experiments under limited budgets. [Individual tasks](https://aisle.science/tasks.html) identify where the feedback comes from. Check the environment before comparing outcomes. |
| **[Autonomous Science Bench](https://arxiv.org/abs/2610.18449)**<br>arXiv 2026 · [Repo](https://github.com/Open-SSI/autonomous-science-bench) | Benchmark · replay or simulation | Agents seek good candidates and rank unseen alternatives. Materials campaigns replay prior measurements, so repeated runs do not require new specimens. |
| **[MADE](https://proceedings.mlr.press/v306/malik26a.html)**<br>ICML 2026 · [Repo](https://github.com/diffractivelabs/MADE) | Benchmark · oracle | A limited query budget makes exploration costly. The feedback evaluates candidate materials computationally, before any physical synthesis. |
| **[IoT-SkillsBench](https://arxiv.org/abs/2603.19583)**<br>arXiv 2026 · [Repo](https://github.com/iot-agent/iot-skillsbench) | Benchmark · hardware | Tests generated firmware on existing boards and peripherals. Physical execution checks the code, while fabrication of the boards lies outside the task. |
| **[OpticsLab](https://arxiv.org/abs/2612.13082)**<br>arXiv 2026 | Benchmark · simulation | A simulated optics bench includes drift, alignment errors and detector noise. It isolates the effect of nonideal equipment on experimental reasoning. |
| **[JARVIS](https://arxiv.org/abs/2611.26503)**<br>arXiv 2026 | System · circuit boards | A robotic system rehearses fabrication in a digital twin, builds circuits and checks them with an oscilloscope and a real-time simulator. |
| **[VortexChat](https://arxiv.org/abs/2608.20688)**<br>arXiv 2026 | System · photonics | Full-wave simulation guides integrated photonic design. A fabricated terahertz multiplexer provides measurements of efficiency, mode purity and crosstalk. |
| **[Recipe Language Model](https://doi.org/10.1016/j.eng.2026.04.002)**<br>Engineering 2026 | System · photovoltaics | A domain model recommends recipes for robotic perovskite solar-cell fabrication. Photovoltaic measurements inform further proposals. |
| **[Microfluidic prototyping](https://doi.org/10.1108/RPJ-03-2026-0148)**<br>Rapid Prototyp. J. 2026 | System · microfluidics | Python turns language-model output into printable geometry. Microscopy checks dimensions and pressure testing examines channel integrity. |
| **[LLM-3D Print](https://arxiv.org/abs/2408.14307)**<br>arXiv 2024 | System · process control | Agents monitor deposition and adjust printing parameters when defects appear. The relevant outcome is recovery during a print. |

<a id="rsi"></a>

## Recursive self-improvement

What survives the next run? A better electrode, a reusable search procedure and an agent that learns to improve its own procedure are three distinct results. These papers examine that distinction outside bioelectronics.

| Work and source | Evidence or target | What the study establishes |
|---|---|---|
| **[RSI4S-Bench](https://arxiv.org/abs/2612.10785)**<br>arXiv 2026 · [Repo](https://github.com/PKU-YuanGroup/RSI4S) | Benchmark · transfer | Separates changing the research program, editing its supervisor and transferring the evolved agent to another project. The paper reports inconsistent transfer gains. |
| **[RSI-Exam 1.0](https://arxiv.org/abs/2612.12838)**<br>arXiv 2026 · [Repo](https://github.com/aiming-lab/RSI-Exam) | Benchmark · research method | Agents improve an existing method using visible checks. A separate verifier runs the final submission once on hidden inputs. The method is the object tested. |
| **[Waiting for Gödel](https://arxiv.org/abs/2612.06167)**<br>arXiv 2026 | Study · editor quality | Original and evolved editors work on matched targets. Higher validation scores did not reliably predict which editor would make better edits. |
| **[ScienceBuddy](https://arxiv.org/abs/2609.17523)**<br>arXiv 2026 · [Repo](https://github.com/Gen-Verse/ScienceBuddy) | System · code and weights | Changes the agent’s surrounding software and then updates the policy. Separate evaluation tasks help distinguish workflow changes from model adaptation. |
| **[AIDE²](https://arxiv.org/abs/2609.26457)**<br>arXiv 2026 | Study · research agent | A fixed outer editor revises search and memory code. Transfer to held-out benchmarks and the ability to edit better are assessed separately. |
| **[Darwin Gödel Machine](https://arxiv.org/abs/2505.22954)**<br>arXiv 2025 · [Repo](https://github.com/jennyzzt/dgm) | System · agent code | Maintains an archive of modified coding agents. Cross-benchmark transfer provides a different test from performance on the tasks used for selection. |
| **[GEPA](https://arxiv.org/abs/2507.19457)**<br>arXiv 2025 · [Repo](https://github.com/gepa-ai/gepa) | Control · prompts | A fixed optimizer uses execution traces to revise prompts. It illustrates how a system can improve without modifying the optimizer itself. |
| **[Gödel Agent](https://arxiv.org/abs/2410.04444)**<br>arXiv 2024 · [Repo](https://github.com/Arvid-pku/Godel_Agent) | System · update logic | The running agent can modify its policy and update logic. Final task accuracy captures problem-solving performance, one part of the recursive claim. |

<a id="measurements"></a>

## Neural device measurements

These are experimental reference papers. They establish what the device measurements mean and make no claim about LLM performance.

| Work and source | Evidence or target | What the study establishes |
|---|---|---|
| **[Spiral-NeuroString](https://doi.org/10.1038/s41586-025-09481-2)**<br>Nature 2025 · [Supplement](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-025-09481-2/MediaObjects/41586_2025_9481_MOESM1_ESM.pdf) | Rolled interconnects | Supplementary Notes 3–4 describe the winding geometry. Figures 20 and 46 address cyclic resistance and coupling under different test conditions. |
| **[NeuroString](https://doi.org/10.1038/s41586-022-04615-2)**<br>Nature 2022 | Neurochemical sensing | A graphene–elastomer sensor measures neurotransmitters. Its current readout requires a different noise definition from extracellular voltage recordings. |
| **[Crosstalk in Polymer Microelectrode Arrays](https://pmc.ncbi.nlm.nih.gov/articles/PMC8361849/)**<br>Nano Res. 2021 | Electrical coupling | An equivalent circuit and separated test chambers show why loading and surrounding media matter when interpreting interchannel coupling. |

<a id="further-reading"></a>

## Scientific data analysis

These benchmarks test the interpretation of measurements after acquisition. They help separate signal analysis from claims about a new device.

| Work and source | Evidence or target | What the study establishes |
|---|---|---|
| **[AI4Sci-Bench](https://arxiv.org/abs/2612.13502)**<br>arXiv 2026 · [Repo](https://github.com/scaleapi/ai4sci-benchmark-public) | Independent checks | A verifier reruns submitted work against expert checks. Public task files let readers inspect the questions, while the grading files require separate access. |
| **[NeuroSignalBench](https://benchmarks.bio/neurosignal)**<br>Project 2026 | Signal analysis | Agents infer answers from neural recordings, including spike trains. The [study notes](https://blog.latch.bio/p/investigating-agentic-ais-ability) describe the analysis setting. Probe performance is outside this score. |
| **[NeuroscienceBench](https://latch.bio/neurobench)**<br>Project 2026 | Study interpretation | Pairs research data with study-specific questions. Spike sorting is one example where the choice of an accuracy measure affects the conclusion. |
| **[ScienceAgentBench](https://arxiv.org/abs/2410.05080)**<br>arXiv 2024 · [Repo](https://github.com/OSU-NLP-Group/ScienceAgentBench) | Executable analysis | Agents write Python for tasks drawn from published studies. Execution and output checks reveal failures that a plausible explanation can hide. |

## Scope and contributions

Priority goes to work that reports fabricated devices and measurements, compares models on engineering decisions, or tests whether an improvement transfers. A small selection of non-LLM process studies and neural-device measurements provides context. Notes summarize the cited sources. We have not independently replicated their experiments.

This is a literature review. See [how to contribute](CONTRIBUTING.md) for corrections and additions. The organization draws inspiration from [Awesome World Models](https://github.com/knightnemo/Awesome-World-Models). For broader coverage of scientific agents, see [Awesome Agents for Science](https://github.com/OSU-NLP-Group/awesome-agents4science).
