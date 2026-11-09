# GWT-datasets

**Independent, containerized, and executable BDD snapshots for reproducible research.**

GWT-datasets brings together **GWT-Verified** and **GWT-Light**, two datasets containing independent, containerized, and executable BDD snapshots extracted from real-world open-source projects. Derived from **GivenWhenThen (GWT)**, they connect Gherkin scenarios with step definitions, related application code, and execution environments.

In their current versions, **GWT-Verified contains 713 snapshots** and **GWT-Light contains 171 snapshots**.

To the best of our knowledge, these are the first datasets to provide reproducible container-based environments for executing and evaluating Cucumber BDD scenarios, together with ready-to-use execution commands.

## Origin: the GivenWhenThen dataset

The original **GivenWhenThen (GWT)** dataset was introduced at **MSR 2026**. It associates BDD scenarios mined from open-source projects with their feature files, step definitions, and related system code. See the [original publication](https://2026.msrconf.org/details/msr-2026-data-and-tool-showcase-track/5/GivenWhenThen-A-Dataset-of-BDD-Test-Scenarios-Mined-from-Open-Source-Projects).

The original research project and its repositories are available in the **[given-when-then-research organization](https://github.com/given-when-then-research)**. The original dataset package is available on [Zenodo](https://doi.org/10.5281/zenodo.17517696).

GWT-datasets builds on that work through repository curation, preparation and validation of scenario snapshots, and selection of a smaller dataset for experiments.

## Dataset family

```mermaid
flowchart LR
    GWT["GWT<br/>Original dataset"] -->|Curation and execution validation| Verified["GWT-Verified<br/>Scenario snapshots"]
    Verified -->|Diversity-oriented selection| Light["GWT-Light<br/>Reduced dataset"]
```

| Dataset | Current snapshot count | Purpose and characteristics |
| --- | ---: | --- |
| **GWT** | — | Original collection of BDD scenarios linked to feature files, step definitions, and related application code. Maintained by the original research project. |
| **GWT-Verified** | **713** | Independent, containerized, and executable scenario snapshots with associated BDD artifacts, validation records, and ready-to-use execution commands. |
| **GWT-Light** | **171** | A reduced subset of GWT-Verified with the same snapshot properties, selected to retain diversity across repositories, languages, and BDD scenario structures. |

Validation refers to the project versions, environments, commands, and results recorded during dataset construction. Reproducing an execution requires the corresponding snapshots and dependencies.

## Scenario artifacts

The derived datasets organize information around scenario snapshots. Depending on the artifact and dataset version, this includes:

- Repository identity and language.
- Gherkin feature content and scenario identification.
- Associated step-definition files.
- Related application-code files.
- Container configuration, snapshot references, and ready-to-use execution commands.
- Validation results and selection metadata.

The datasets cover Java, Node.js (JavaScript/TypeScript), and Ruby projects. Dataset sizes and language distributions should be reported together with the version and selection used in each study.

## Relationship to LLM baselines

The companion **[llm-baselines](https://github.com/brin-ai/llm-baselines)** repository contains the prompts, model execution pipeline, evaluation code, and results for experiments using GWT-Light.

The dataset supplies the scenario inputs and reference artifacts. A baseline execution produces its own outputs:

| Baseline artifact | Role |
| --- | --- |
| `out/all.json` | Detailed generation and evaluation results for each attempted snapshot, model, and prompt combination. |
| `out/all_summary.json` | Aggregate statistics derived from those results. |
| `out/baseline.csv` | Tabular export generated from `out/all.json`. |

The reference baseline uses all **171 snapshots** in the current GWT-Light version. For reproducibility, identify the dataset version and exact snapshot selection alongside the baseline results.

## Research uses

- Generating Cucumber step definitions from Gherkin scenarios and project context.
- Evaluating generated test code through execution in its project snapshot.
- Studying the relationship between natural-language specifications and test implementations.
- Comparing BDD practices across repositories and programming languages.
- Investigating dataset selection and diversity in software engineering experiments.

## Attribution and citation

When using these datasets, cite the original GWT publication and identify the derived dataset, version, and selection used in your study:

**Luciano Belo de Alcântara Júnior and João Eduardo Montandon.** 2026. *[GivenWhenThen: A Dataset of BDD Test Scenarios Mined from Open Source Projects](https://doi.org/10.1145/3793302.3793308).* MSR 2026.

We acknowledge the original GWT research project and the open-source projects whose BDD artifacts underpin this dataset family.