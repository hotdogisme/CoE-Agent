<h1 align="center">CoE-Agent</h1>

<p align="center">
  <strong>Co-Evolving Patient-Doctor Agents via Interactive Policy Graph Optimization for Clinical Decision Making</strong>
</p>

<p align="center">
  <a href="https://neurips.cc/virtual/2026/poster/155085">NeurIPS 2026</a> ·
  <a href="https://openreview.net/forum?id=8YLhu314Jr">Paper</a> ·
  <a href="#code-structure">Code Structure</a>
</p>

## Overview

CoE-Agent learns how to plan across clinical tasks while interacting with a patient simulator whose responses can change as a case progresses. The doctor agent represents its policy as a directed acyclic graph of patient interactions, tool calls, and reasoning steps.

1. **Co-evolve the patient and doctor agents.** The patient agent updates its state across interactions. Interactive Policy Graph Optimization (IPGO) rewards valid graph structure and task-aligned decisions.
2. **Consolidate policies across tasks.** The framework prunes low-value nodes and merges useful, nonredundant nodes to train a unified policy planner and task-specific decision models.

<details>
<summary>Figure 1 · Full CoE-Agent architecture from the paper</summary>

<p align="center">
  <img src="Figure1.png" alt="CoE-Agent architecture showing patient–doctor co-evolution and cross-task policy graph consolidation" width="1000">
</p>

</details>

The paper reports average-score gains of **11.13% on MedChain** and **23.63% on ClinicalBench** over the baselines, with **up to 19.5× faster inference**.

## Code Structure

| Path | Contents |
| --- | --- |
| [inference_code/](inference_code/) | Task-specific inference code fragments for specialty referral, history taking and exam selection, report interpretation, diagnosis, and treatment. |
| [train_code/](train_code/) | GRPO and LoRA training scripts for the policy planners and referral critics. |
| [reward_fun/](reward_fun/) | Policy and critic reward functions used during optimization. |
| [tools/](tools/) | Policy graph executors, patient interaction helpers, case retrieval, and training-log visualization. |
| [prompt/](prompt/) | Prompt templates for graph planning, node execution, patient simulation, and reward estimation. |
| [util/](util/) | Shared model clients, embedding helpers, and data utilities. |

## Citation

If you use CoE-Agent in your research, please cite the paper.

```bibtex
@inproceedings{huang2026coeagent,
  author    = {Guolin Huang and Wenting Chen and Linlin Shen},
  title     = {{CoE-Agent}: Co-Evolving Patient-Doctor Agents via Interactive Policy Graph Optimization for Clinical Decision Making},
  booktitle = {The Fortieth Annual Conference on Neural Information Processing Systems (NeurIPS)},
  year      = {2026},
  url       = {https://openreview.net/forum?id=8YLhu314Jr}
}
```
