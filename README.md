# StructGO

**Structured Context for LLM Agents**

![Status](https://img.shields.io/badge/Status-Active%20Research-orange)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Research](https://img.shields.io/badge/Research-LLM%20Agents-blue)

## Overview

StructGO studies how an agent can fit its tool history into a limited token budget while preserving the information it needs for its next action.

Consider an agent that finds two contacts named Lee and drafts an email to the second one. When the agent schedules a reminder, a reference to the earlier search identifies the event. To contact the right person, the agent may still need the email address from a particular row of that search result.

StructGO tracks the **source, version and value** of fields used across tool calls. It compares ways to select and display evidence, then measures what the agent can recover, how many tokens it uses and whether it completes the task.

## Research questions

- Which earlier observations justify a useful next action?
- How much memory is needed to support the field references in a selected history?
- When do field-level and event-level constraints lead to different selections?
- Which effects of changing the memory budget can a sparse evaluation miss?
- When does retaining more evidence improve task completion?

## Human review

One blinded annotator reviewed **100 sampled AppWorld decision points** from 82 tasks across 51 scenario families. The annotator could see the task, tool interface, current observation and earlier public history. The candidate memories produced by each method were hidden.

The question was whether the task, interface and current observation alone were enough to justify a useful next action. The annotator marked **66 cases as history independent, 33 as history dependent and 1 as unresolved**.

| Decision stage | Cases | History independent | History dependent | Unresolved |
| --- | ---: | ---: | ---: | ---: |
| Early (steps 1-5) | 34 | 29 | 4 | 1 |
| Middle (steps 6-15) | 33 | 19 | 14 | 0 |
| Late (step 16 onward) | 33 | 18 | 15 | 0 |
| **Total** | **100** | **66** | **33** | **1** |

All 33 history-dependent judgments included a proposed next action and at least one set of earlier facts the annotator considered sufficient to justify it. The unresolved case remains in the total.

These preliminary counts describe one reader's judgments about sampled decisions. Some decisions came from the same task, and the mix of tasks differs across stages. The counts do not estimate how often agents need history across AppWorld or how well any memory policy performs. A second independent review is pending. Agreement and evidence scores will follow review and adjudication.

## Evaluation

| Setting | What we measure |
| --- | --- |
| [AppWorld](https://github.com/StonyBrookNLP/appworld) | Task completion, token use and evidence retention during multi-step tool use |
| Fixed AppWorld histories | How memory policies represent the same decision under a common budget |
| [AssetOpsBench](https://github.com/ibm-foundation/AssetOpsBench) | Source retention in recorded tool calls and a separate controlled sensor retrieval workflow |
| Synthetic histories | Exact selection, runtime and the effect of changing the memory budget |

The AssetOpsBench evaluations hold tool calls fixed. They measure whether a required field remains available. Evaluating an agent's ability to solve industrial tasks would require a separate end-to-end study.

## Experimental infrastructure

| Component | Technology |
| --- | --- |
| Implementation | Python |
| Models | Mistral Small 3.2 24B Instruct and Llama 3.1 8B Instruct |
| Inference | [vLLM](https://github.com/vllm-project/vllm) |
| Local compute | NVIDIA RTX A6000 GPUs |
| Cloud compute | NVIDIA L40S GPUs on [Modal](https://modal.com/) |
| Verification | Exhaustive enumeration, independent optimization checks, token counts and AppWorld state tests |

## Interactive playground

The browser-based playground works on desktop and mobile. Each page includes a short guide.

| Page | What to try |
| --- | --- |
| Playground | Inspect a contact lookup and compare the fields each policy keeps. |
| Budget sweep | Check what happens between sampled budgets. |
| Results | Explore the human review counts by decision stage, then compare token use and selection time. |
| AssetOpsBench | Compare recorded reads with controlled sensor retrieval at different budgets. |

## Project status

StructGO is under active development. This repository provides a public overview and aggregate findings. The research implementation, reproducibility materials and interactive deployment are maintained separately. Individual annotation records are excluded from this overview.

## Contact

For research inquiries and potential collaborations, contact [Zadid Habib](https://www.zadidhabib.com/).
