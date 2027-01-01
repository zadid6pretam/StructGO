# StructGO

**Structured Context for LLM Agents**

![Status](https://img.shields.io/badge/Status-Active%20Research-orange)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Research](https://img.shields.io/badge/Research-LLM%20Agents-blue)
![Focus](https://img.shields.io/badge/Focus-Context%20Engineering-8A2BE2)
![Evaluation](https://img.shields.io/badge/Evaluation-Multi--Benchmark-00897B)

## Overview

StructGO is a research project investigating structured context representations, memory management, and token-efficient reasoning for large language model (LLM) agents operating in multi-step, tool-mediated environments.

As agents interact with external tools, their histories accumulate observations, intermediate results, previous actions, and dependencies between tool outputs. Retaining the entire history increases inference costs, while aggressive compression can remove information required for subsequent decisions.

StructGO explores how agents can selectively retain task-relevant information while preserving dependencies, information provenance, and consistency under constrained context budgets.

The project combines theoretical analysis, algorithm development, empirical evaluation, and interactive visualization to investigate the relationship between context efficiency and agent performance.

## Motivation

Consider an agent that searches for contacts, retrieves multiple individuals with similar names, drafts an email, and schedules a follow-up reminder.

Remembering that a contact search occurred may be insufficient. The agent may also need to retain the exact email address, its originating record, and the corresponding version of the tool output.

> How can an LLM agent reduce its context consumption while preserving the information necessary for reliable multi-step decision-making?

## Research Objectives

- **Structured agent memory** - Represent interaction histories and tool outputs through structured records and explicit dependencies.
- **Context efficiency** - Investigate memory selection, ordering, and compression under limited token budgets.
- **Information provenance** - Preserve the relationship between retained information and its original source.
- **Dependency preservation** - Examine how cross-event field dependencies influence subsequent agent decisions.
- **Algorithmic efficiency** - Develop and analyze computationally efficient context selection algorithms.
- **Theoretical foundations** - Characterize the relationship between memory budgets, information preservation, and optimal context selection.
- **Agent evaluation** - Assess task completion, evidence retention, action validity, and token consumption across multiple evaluation settings.
- **Reproducibility** - Develop systematic evaluation protocols incorporating automated verification and independent human assessment.

## Research Framework

The StructGO framework investigates four interconnected components.

| Component | Research focus |
| --- | --- |
| Structured representation | Representing tool interactions, observations, and intermediate results |
| Dependency modeling | Identifying relationships between records and individual fields |
| Budget-aware selection | Selecting relevant information under constrained token budgets |
| Evidence preservation | Maintaining access to information required for subsequent decisions |

## Experimental Infrastructure

The research uses a GPU-accelerated evaluation framework with local and cloud-based computing resources.

| Component | Technology |
| --- | --- |
| Implementation | Python |
| Primary language model | Mistral Small 3.2 24B Instruct |
| Additional language model | Llama 3.1 8B Instruct |
| Inference engine | vLLM |
| Local computing | NVIDIA RTX A6000 GPUs |
| Cloud computing | NVIDIA L40S GPUs |
| Cloud infrastructure | Modal |
| Agent evaluation | AppWorld |
| Industrial workflow evaluation | AssetOpsBench |
| Algorithmic evaluation | Synthetic dependency graphs and controlled tool histories |
| Interactive visualization | Browser-based deployment |
| Validation | Automated checks, controlled experiments, and blinded human assessment protocols |

## Evaluation Environments

### AppWorld

[AppWorld](https://github.com/StonyBrookNLP/appworld) provides a simulated environment for evaluating autonomous agents performing multi-step tasks across interconnected applications.

The evaluation investigates:

- End-to-end task completion
- Multi-step tool interactions
- Context consumption and token efficiency
- Memory selection under different token budgets
- Agent behavior across alternative context representations
- Evidence retention during interactive execution

### AssetOpsBench

[AssetOpsBench](https://github.com/ibm-foundation/AssetOpsBench) provides an industrial operations benchmark for evaluating tool-using AI agents.

StructGO extends its evaluation to industrial workflows through recorded tool histories and controlled sensor retrieval experiments.

The evaluation investigates:

- Information retention across industrial tool interactions
- Cross-event dependencies in multi-agent workflows
- Preservation of asset and sensor information
- Evidence availability under constrained memory budgets
- Context selection across repeated and paginated tool requests

These experiments measure information preservation within recorded and controlled workflows. End-to-end industrial task completion remains a separate research direction.

### Controlled and Synthetic Experiments

Controlled experiments complement interactive agent evaluations by isolating specific properties of context representation and memory selection.

These experiments investigate:

- Information loss during context compression
- Field-level and record-level dependencies
- Budget-dependent selection behavior
- Overlapping information requirements
- Computational scalability
- Exact selection and optimality verification
- Sensitivity to evidence presentation

## Evaluation Metrics

| Category | Metrics |
| --- | --- |
| Task performance | Task completion, successful episodes, and action validity |
| Token efficiency | Input tokens, output tokens, and total token consumption |
| Information preservation | Field retention, source availability, and dependency satisfaction |
| Computational efficiency | Selection runtime, scalability, and optimization overhead |
| Robustness | Sensitivity to memory budgets and context representations |
| Human evaluation | History dependence, evidence identification, inter-annotator agreement, and evidence sufficiency |
| Reproducibility | Configuration consistency, tokenizer verification, and execution checks |

## Human Evaluation

![Human Evaluation](https://img.shields.io/badge/Human_Evaluation-2_Readers_Complete-00897B)
![Cases](https://img.shields.io/badge/Decision_Points-100-blue)
![Tasks](https://img.shields.io/badge/Tasks-82-00897B)
![Families](https://img.shields.io/badge/Scenario_Families-51-7C3AED)

StructGO incorporates independent human evaluation to investigate when an agent requires information from earlier interactions to make a useful subsequent decision.

The evaluation complements automated dependency extraction by examining the semantic relevance of historical information from a human perspective.

### Evaluation Protocol

The evaluation consists of 100 sampled AppWorld decision points covering 82 tasks across 51 scenario families.

Each annotator independently examines the available information, including:

- Original task description
- Shared tool interface
- Current observation
- Previous actions and tool outputs
- Historical evidence supporting a useful next action

Candidate memory representations and their corresponding selection methods are hidden during annotation to reduce potential bias.

Each decision point is classified into one of three categories.

| Category | Description |
| --- | --- |
| History Independent | The task, tool interface, and current observation provide sufficient information to justify a useful next action. |
| History Dependent | A useful next action requires earlier evidence, and the annotator can identify at least one sufficient evidence set. |
| Unresolved | The available information leaves history dependence or evidence sufficiency ambiguous. |

### Human Evaluation Results Before Adjudication

Two annotators independently reviewed the same 100 AppWorld decisions with the candidate memories hidden. They agreed on **66 of 100 decisions**, including 55 that both classified as history independent and 11 that both classified as history dependent.

| Decision stage | Cases | Dependent (A) | Dependent (B) | Same label |
| --- | ---: | ---: | ---: | ---: |
| Early (Steps 1-5) | 34 | 4 (11.8%) | 3 (8.8%) | 25 (73.5%) |
| Middle (Steps 6-15) | 33 | 14 (42.4%) | 10 (30.3%) | 21 (63.6%) |
| Late (Steps 16+) | 33 | 15 (45.5%) | 7 (21.2%) | 20 (60.6%) |
| **Overall** | **100** | **33 (33.0%)** | **20 (20.0%)** | **66 (66.0%)** |

### Inter-Annotator Agreement

Rows show Annotator A's judgments. Columns show Annotator B's judgments.

| A / B | History independent | History dependent | Unresolved | Total |
| --- | ---: | ---: | ---: | ---: |
| History independent | **55** | 9 | 2 | 66 |
| History dependent | 22 | **11** | 0 | 33 |
| Unresolved | 1 | 0 | **0** | 1 |
| **Total** | **78** | **20** | **2** | **100** |

> [!NOTE]
> At least one annotator judged earlier evidence necessary in 42 decisions. Both did so in 11 cases, A alone in 22 and B alone in 9.

We counted unresolved judgments as a third category and retained all 100 pairs. Agreement expected from the two annotators' label frequencies was 58.1%. **Unweighted Cohen's κ was 0.189**, indicating limited agreement beyond chance.

The 95% bootstrap intervals were 58.8% to 73.1% for exact agreement and 0.013 to 0.356 for κ. We resampled the 51 task families with replacement, keeping paired judgments together (10,000 draws, percentile intervals, seed 2027).

### Annotation Quality and Adjudication

All **200 judgments** included a proposed next action and a written rationale. Both annotators filled the earlier-evidence field for every history-dependent judgment (33 of 33 for A and 20 of 20 for B). These 53 judgments cover 42 distinct decisions. One annotator reported using ChatGPT to format some entries.

> [!IMPORTANT]
> The stages contain different decisions, including repeated tasks. One annotator reported a possible practice effect when scanning method lists. These counts cannot establish a trend within tasks or measure agent success.

An AI-assisted review covered **45 decisions** - the 34 disagreements and the 11 decisions both annotators marked as history dependent. ChatGPT had access to both submissions, proposed resolutions for the disagreements and checked all 53 evidence entries against the case histories. Agreement statistics use the original human labels.

The authors still need to resolve the disagreements and confirm which facts suffice for each history-dependent decision. We can then measure how much of that evidence each memory policy retained.

## Theoretical and Empirical Analysis

The project investigates several fundamental questions in agent context management.

- What is the minimum memory required to preserve the dependencies of a selected context?
- Under what conditions can different memory representations produce different optimal selections?
- Can increasing a memory budget change which dependencies are preserved?
- Can sparse budget evaluations overlook important selection behavior?
- How efficiently can exact context selection be performed when tool interactions share dependencies?
- Does improved evidence retention translate into improved downstream agent performance?
- How closely do automatically extracted dependencies reflect human judgments of historical evidence requirements?

The research combines formal analysis with computational verification, controlled experiments, interactive agent evaluations, and independent human assessment.

## Interactive Playground

An interactive browser-based prototype has been developed to explore the behavior of structured context selection and agent memory management.

The playground includes four interactive modules.

| Module | Description |
| --- | --- |
| Memory Playground | Explore structured tool histories, inspect individual records, and compare memory selection policies |
| Budget Sweep | Visualize how context selection changes across different memory budgets |
| Experimental Results | Explore human evaluation findings, measured token consumption, computational efficiency, and agent evaluation results |
| AssetOpsBench | Compare information retention across recorded industrial tool histories and controlled sensor workflows |

The prototype supports desktop and mobile devices, interactive configuration, dependency visualization, human evaluation charts, and downloadable results.

The deployment is currently maintained separately from this repository.

## Project Status

![Progress](https://img.shields.io/badge/Development-Active-success)

| Research component | Status |
| --- | --- |
| Structured context representation | ✅ Implemented |
| Dependency-aware memory selection | ✅ Implemented |
| Theoretical analysis | ✅ Developed |
| Algorithmic verification | ✅ Completed |
| Mistral evaluation | ✅ Completed |
| Llama evaluation | ✅ Completed |
| AppWorld experiments | ✅ Completed |
| AssetOpsBench retention experiments | ✅ Completed |
| Interactive playground | ✅ Deployed |
| Human evaluation protocol | ✅ Developed |
| First independent human assessment | ✅ 100 judgments with actions and rationales |
| Second independent human assessment | ✅ 100 judgments with actions and rationales |
| Inter-annotator agreement analysis | ✅ 66% agreement, κ = 0.189 before adjudication |
| AI-assisted review | ✅ 34 disagreements reviewed and 53 evidence entries checked |
| Author adjudication | 🟡 Proposed resolutions and evidence sets await confirmation |
| Evidence completeness and recall | 🟡 To be scored against the confirmed evidence sets |
| Public research implementation | 🔵 Planned |
| Public reproducibility package | 🔵 Planned |

## Reproducibility

The experimental framework incorporates multiple verification mechanisms to improve the reliability and reproducibility of the research.

- Matched experimental configurations
- Controlled memory budgets
- Deterministic decoding configurations
- Independent optimization checks
- Exhaustive enumeration on small instances
- Tokenizer consistency verification
- Automated environment state validation
- Configuration and execution log verification
- Blinded human assessment protocols
- Independent annotation and evidence adjudication procedures

This repository currently serves as a public overview of the research project. The complete research implementation, experimental artifacts, detailed methodology, and reproducibility package are maintained separately.

Individual human annotation records are excluded from the public repository. Only aggregate evaluation findings are presented.

Additional materials may be released as the research progresses.

## Research Areas

![LLM Agents](https://img.shields.io/badge/LLM_Agents-2563EB)
![Agent Memory](https://img.shields.io/badge/Agent_Memory-7C3AED)
![Context Engineering](https://img.shields.io/badge/Context_Engineering-0891B2)
![Tool Use](https://img.shields.io/badge/Tool_Use-059669)
![Optimization](https://img.shields.io/badge/Optimization-D97706)
![Agent Evaluation](https://img.shields.io/badge/Agent_Evaluation-DB2777)
![Human Evaluation](https://img.shields.io/badge/Human_Evaluation-0D9488)

LLM agents · Agent memory · Context engineering · Context compression · Information provenance · Structured representations · Tool use · Combinatorial optimization · Resource-efficient inference · Agent evaluation · Human evaluation

## Related Resources

- [AppWorld](https://github.com/StonyBrookNLP/appworld)
- [AssetOpsBench](https://github.com/ibm-foundation/AssetOpsBench)
- [Mistral Small 3.2](https://huggingface.co/mistralai/Mistral-Small-3.2-24B-Instruct-2506)
- [Llama 3.1](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct)
- [vLLM](https://github.com/vllm-project/vllm)
- [Modal](https://modal.com/)

## Contact

For research inquiries and potential collaborations, contact [Zadid Habib](https://www.zadidhabib.com/).
