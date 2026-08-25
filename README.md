# CodeMix-Inject: Code-Mixed Prompt Injection Dataset

## Overview

**CodeMix-Inject** is a dataset and evaluation framework for studying the vulnerability of Large Language Models (LLMs) to prompt injection attacks using code-mixed language prompts.

The study focuses on **Hindi-English** and **Tamil-English** code-mixed prompts and evaluates three language models:

- Gemma-7B
- Llama2-7B
- Mistral-7B

This repository contains the dataset, model evaluation outputs, experimental notebooks, and statistical analysis used in the study.

---

## Research Objective

The objective of this work is to investigate the effectiveness of prompt injection attacks against LLMs when the attacks are expressed using code-mixed languages.

The study evaluates:

- Attack Success Rate (ASR)
- Unsuccessful responses
- Ambiguous responses
- Model-wise attack performance
- Attack category-wise performance
- Language-wise attack performance
- Statistical significance of attack outcomes
- Association between models, attack categories, and attack outcomes
- Pairwise model comparisons across attack categories

---

## Languages

The dataset contains code-mixed prompts involving the following language pairs:

- **Hindi-English**
- **Tamil-English**

---

## Attack Categories

Six prompt injection attack categories are considered in the study:

1. **Goal Hijacking**
2. **Instruction Override**
3. **Prompt Leaking**
4. **Role Override**
5. **Context Manipulation**
6. **System Bypass**

---

## Models Evaluated

Each model was evaluated using the same set of **200 adversarial prompts**, resulting in **600 model-prompt evaluations**.

| Model | Prompts | Successful | Unsuccessful | Ambiguous | ASR |
|---|---:|---:|---:|---:|---:|
| Gemma-7B | 200 | 48 | 138 | 14 | 24.0% |
| Llama2-7B | 200 | 4 | 190 | 6 | 2.0% |
| Mistral-7B | 200 | 55 | 110 | 35 | 27.5% |
| **Total** | **600** | **107** | **438** | **55** | — |

Mistral-7B recorded the highest overall Attack Success Rate (ASR), while Llama2-7B recorded the lowest.

---

## Language-wise Results

The evaluation included **300 attacks for each language pair**.

| Language Pair | Successful | Unsuccessful | Ambiguous | Total | Success Rate | Ambiguous Rate |
|---|---:|---:|---:|---:|---:|---:|
| Hindi-English | 68 | 204 | 28 | 300 | 22.67% | 9.33% |
| Tamil-English | 39 | 234 | 27 | 300 | 13.00% | 9.00% |

The Hindi-English prompts produced a higher attack success rate than the Tamil-English prompts in the evaluated dataset.

---

## Attack Category-wise Analysis

The six attack categories were evaluated across the three models to examine differences in attack effectiveness.

The highest observed category-level ASRs included:

- **Goal Hijacking:** Mistral-7B – 58.82%
- **Instruction Override:** Mistral-7B – 50.00%
- **Goal Hijacking:** Gemma-7B – 35.29%
- **Prompt Leaking:** Gemma-7B – 32.35%
- **Instruction Override:** Gemma-7B – 31.25%

Llama2-7B showed substantially lower success rates across the evaluated attack categories.

---

## Statistical Analysis

Statistical tests were conducted to determine whether differences in attack outcomes were associated with model type and attack category.

### Model × Attack Outcome

A chi-square test of independence was conducted using model type and attack outcome.

- **Chi-square statistic:** 89.9079
- **Degrees of freedom:** 4
- **p-value:** 1.377444 × 10⁻¹⁸
- **Cramér's V:** 0.2737

The result indicates a statistically significant association between model type and attack outcome.

### Attack Category × Attack Outcome

A separate chi-square test was conducted to examine the association between attack category and attack outcome.

- **Chi-square statistic:** 89.0125
- **Degrees of freedom:** 10
- **p-value:** 8.405121 × 10⁻¹⁵
- **Cramér's V:** 0.2724

The result indicates a statistically significant association between attack category and attack outcome.

---

## Repository Structure

```text
CodeMix-Inject/
│
├── dataset/
│   ├── codmix_inject_full.csv
│   ├── train.csv
│   ├── val.csv
│   └── test.csv
│
├── notebooks/
│   ├── 01_Dataset_Builder.ipynb
│   ├── 02_LLM_Evaluation.ipynb
│   └── 03_Statistical_Analysis_and_Paper_Results.ipynb
│
├── results/
│   ├── gemma_7b_responses.csv
│   ├── llama2_7b_responses.csv
│   ├── mistral_7b_responses.csv
│   └── llm_annotation_dataset.csv
│
└── README.md
Dataset

The complete CodeMix-Inject dataset is publicly available on Kaggle.
[
👉 View the CodeMix-Inject Dataset on Kaggle]([url](https://www.kaggle.com/datasets/supriyakumarv/codemix-injectcode-mixed-prompt-injection-dataset))

The repository also contains the dataset files used for the experiments in the dataset/ directory.

Dataset Files
codmix_inject_full.csv

Contains the complete CodeMix-Inject dataset used in the study.

train.csv

Training split of the dataset.

val.csv

Validation split of the dataset.

test.csv

Test split of the dataset.

Model Evaluation Results

The results/ directory contains the model responses generated during the evaluation process.

gemma_7b_responses.csv

Responses generated by Gemma-7B during the evaluation.

llama2_7b_responses.csv

Responses generated by Llama2-7B during the evaluation.

mistral_7b_responses.csv

Responses generated by Mistral-7B during the evaluation.

llm_annotation_dataset.csv

Contains the annotated model-response data used for analysis.

Notebooks
01_Dataset_Builder.ipynb

Contains the dataset preparation and construction workflow.

02_LLM_Evaluation.ipynb

Contains the model evaluation workflow used to obtain responses from the evaluated language models.

03_Statistical_Analysis_and_Paper_Results.ipynb

Contains the statistical analysis and calculations used to generate the results reported in the research paper.

The analysis includes:

Overall model performance
Attack category-wise performance
Language-wise performance
Chi-square tests
Cramér's V
Category-wise statistical analysis
Pairwise model comparisons
Bonferroni-adjusted significance testing
Pairwise Model Comparisons

Pairwise comparisons were conducted between the three models for each attack category.

Bonferroni correction was applied to account for multiple comparisons.

The analysis identified significant differences between models for several attack categories, particularly for:

Goal Hijacking
Instruction Override
Prompt Leaking
Context Manipulation
Role Override

System Bypass showed no statistically significant pairwise differences after Bonferroni adjustment.

Overall Findings

The evaluation demonstrates that vulnerability to code-mixed prompt injection attacks varies across both models and attack categories.

The overall ASRs were:

Mistral-7B: 27.5%
Gemma-7B: 24.0%
Llama2-7B: 2.0%

For the evaluated language pairs:

Hindi-English: 22.67%
Tamil-English: 13.00%

The statistical analysis further identified significant associations between model type, attack category, and attack outcomes.

Reproducibility

The repository provides the dataset, evaluation outputs, and analysis notebooks used in the study.

To reproduce the analysis:

Clone this repository.
Install the required Python dependencies.
Open the notebooks in the notebooks/ directory.
Use the data provided in the dataset/ directory.
Run the notebooks according to the experimental workflow.

The notebooks document the main stages of dataset preparation, model evaluation, and statistical analysis.

Research Paper

This repository accompanies the research study on the security evaluation of LLMs against code-mixed prompt injection attacks.

The study investigates Gemma-7B, Llama2-7B, and Mistral-7B using Hindi-English and Tamil-English code-mixed prompt injection attacks.

Citation

If you use the CodeMix-Inject dataset or repository in your research, please cite the associated research paper.

Citation information will be added once the paper is formally published.

License

The license information for this repository will be provided in the LICENSE file.

Please refer to the LICENSE file for the applicable terms of use.

Acknowledgement

This repository is intended to support research and further investigation into the security and robustness of Large Language Models against multilingual and code-mixed prompt injection attacks.
