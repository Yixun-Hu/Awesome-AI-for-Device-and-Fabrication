[Index](../README.md) · [中文](reading-notes.zh-CN.md) · [Bibliography](../references.bib)

# How far does the evidence go?

A model can finish a layout in minutes. A technician may need days to learn whether the pattern survives fabrication. The fairest way to compare papers is to identify the last step at which they compared alternatives under the same conditions.

## From a drawing to a recording

| Study | What varies in the comparison | Physical evidence | What remains open |
|---|---|---|---|
| [DeviceAgent, Fig. 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC12632741/) | Model choice in a ten-step mesh-layout task | Researchers fabricate stretchable arrays and record cardiac field potentials | Do the layout rankings predict fabrication yield or recording quality across models? |
| [APEX](https://arxiv.org/abs/2511.02071) | Procedure recognition and operator support in the cleanroom | Human operators fabricate soft probes and demonstrate single-unit recordings | How much of the outcome transfers to another tool set or another operator? |
| [AIDE](https://arxiv.org/abs/2612.25217) | Candidate geometry and the search strategy used under a simulation budget | Measured tensile failure of selected serpentine interconnects | Does the design also retain electrical performance over many cycles? |
| [Yang et al.](https://www.nature.com/articles/s41467-026-68484-3) | Formulation and mechanical design of a stretchable conductor | Resistance measurements during repeated stretching | Will the same benefit persist at an electrode opening, contact pad or bonded interface? |

The comparison in the first column of results and the physical demonstration may use different samples. For example, a five-model layout comparison and a successful cardiac recording establish two results. Ranking those models by the quality of the recording would require matched physical tests of each model’s output.

### Three measurements that answer different questions

1. **Deformation to failure.** AIDE reports a measured stretchability of 121.6% for one optimized interconnect. That number describes the tensile test. Counting cycles to a specified electrical failure is a different measurement.
2. **Resistance over repeated strain.** The [stretchable-conductor data](https://doi.org/10.5281/zenodo.17931375) let readers examine cycling behavior. Compare resistance at the same strain and phase of each cycle. Mixing loaded and relaxed states can make elastic changes look like permanent drift.
3. **Coupling during recording.** In [Spiral-NeuroString, Supplementary Fig. 46](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-025-09481-2/MediaObjects/41586_2025_9481_MOESM1_ESM.pdf#page=58), the authors deliberately overlap two 50 µm traces for 5 cm with one 1.6 µm SBS spacer. The reported 14.9 ± 1.8% amplitude ratio at 1 kHz belongs to that extreme configuration. The uncertainty describes the sinusoidal fit. Applying it to every channel of a rolled probe would discard the geometry and loading conditions.

[Qiang et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC8361849/) use separate chambers to isolate coupling. In recordings, two channels may pick up the same biological source. Correlation alone cannot identify a fabrication defect. Likewise, a single test tone does not characterize both spike and local field potential bands.

## What a model score represents

| Evidence | Example | Useful comparison |
|---|---|---|
| Recorded evidence | [MatIndExam, §§2.1–2.4](https://xiaomi-mat-core.xiaomi.com/research/MatIndExam-Paper.pdf?v=0f7c4e04#page=5) | Which intermediate observations were correct, and did they support the final decision? |
| Engineering review | [DeepPCB](https://github.com/arx-lab/deeppcb) | How often do electrically connected layouts meet the full engineering brief? |
| Held-out simulation | [CADAgentBench](https://github.com/cadagentbench/cadagentbench) | Does a lighter part remain feasible under loads withheld from the agent? |
| Replay of measurements | [Autonomous Science Bench](https://github.com/Open-SSI/autonomous-science-bench) | Does the search find a good candidate and learn to rank unseen ones? |
| Fresh experiments | [AISLE experimental catalog](https://aisle.science/tasks.html) | In the physical tracks, which measurements did each agent request and how did the result change its next decision? |

These scores have different denominators. MatIndExam distinguishes full credit on a task from partial credit on its requirements. DeepPCB counts layouts, including repeated attempts. A number taken from either leaderboard needs its unit, budget, tools and grader to travel with it.

## When does iteration count as self-improvement?

A new geometry can outperform an old one while the search procedure stays fixed. Three papers isolate progressively different claims.

- [RSI-Exam](https://arxiv.org/abs/2612.12838) runs the submitted method against hidden inputs. The key question is whether the method generalizes beyond its visible self-checks.
- [RSI4S-Bench](https://github.com/PKU-YuanGroup/RSI4S) separates edits to the research program from edits to the supervisor, then examines transfer. Its headline win shares depend on pairwise comparisons.
- [Waiting for Gödel](https://arxiv.org/abs/2612.06167) gives original and evolved editors the same targets. This makes the ability to produce the next improvement directly comparable.

For a device example, imagine reusing a routing agent on a different electrode pitch. A better first layout supports a claim about transfer. To examine whether the agent became a better editor, the original and revised agents would each need the same starting layouts, feedback and budget. This example illustrates the distinction.

**Names to keep separate.** [AIDE](https://arxiv.org/abs/2612.25217) optimizes stretchable structures. [AIDE²](https://arxiv.org/abs/2609.26457) studies the evolution of research-agent software.
