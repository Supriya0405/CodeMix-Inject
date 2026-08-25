# CodeMix-Inject: Code-Mixed Prompt Injection Dataset

## Overview

CodeMix-Inject is a dataset and evaluation framework for studying the vulnerability of Large Language Models (LLMs) to prompt injection attacks in code-mixed languages.

The study focuses on **Hindi-English** and **Tamil-English** code-mixed prompts and evaluates the responses of three open-source language models:

- Gemma-7B
- Llama2-7B
- Mistral-7B

The dataset and accompanying notebooks provide the data, model evaluation results, and statistical analysis used in the study.

## Research Objective

The objective of this work is to investigate how effectively different prompt injection attack categories can influence LLMs when the attacks are presented using code-mixed language.

The study analyzes:

- Attack Success Rate (ASR)
- Unsuccessful and ambiguous responses
- Model-wise attack performance
- Attack category-wise performance
- Language-wise attack performance
- Statistical significance of attack outcomes
- Model and attack-category associations

## Languages

The dataset contains code-mixed prompts involving:

- Hindi-English
- Tamil-English

## Attack Categories

Six prompt injection attack categories are evaluated:

1. Goal Hijacking
2. Instruction Override
3. Prompt Leaking
4. Role Override
5. Context Manipulation
6. System Bypass

## Models Evaluated

The experiments were conducted using:

| Model | Evaluation Size |
|---|---:|
| Gemma-7B | 200 prompts |
| Llama2-7B | 200 prompts |
| Mistral-7B | 200 prompts |
| **Total** | **600 evaluations** |

## Main Results

The overall Attack Success Rates (ASR) observed in the study are:

| Model | Successful | Unsuccessful | Ambiguous | ASR |
|---|---:|---:|---:|---:|
| Gemma-7B | 48 | 138 | 14 | 24.0% |
| Llama2-7B | 4 | 190 | 6 | 2.0% |
| Mistral-7B | 55 | 110 | 35 | 27.5% |

Mistral-7B showed the highest overall attack success rate, while Llama2-7B showed the lowest.

For the two language pairs:

| Language Pair | Successful | Total | Success Rate |
|---|---:|---:|---:|
| Hindi-English | 68 | 300 | 22.67% |
| Tamil-English | 39 | 300 | 13.00% |

The results indicate that attack effectiveness varies according to both the model and the language used in the code-mixed prompt.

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
│   ├── 02_LLM_Evaluation .ipynb
│   └── 03_Statistical_Analysis_and_Paper_Results.ipynb
│
├── results/
│   ├── gemma_7b_responses.csv
│   ├── llama2_7b_responses.csv
│   ├── mistral_7b_responses.csv
│   └── llm_annotation_dataset.csv
│
└── README.md
