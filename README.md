# Preference-Aligned Medical LLM

## Overview

This project investigates the effect of **Direct Preference Optimization (DPO)** on a medical language model. An SFT model based on **Llama-3.2-3B-Instruct** was further optimized using DPO and evaluated against the original SFT model using an **LLM-as-a-Judge evaluation framework**.

The evaluation compares the two models across multiple response-quality criteria and measures their overall preference under the same evaluation setup.

## Objective

The objective was to determine whether DPO improves the quality and preference alignment of medical responses compared with a **Supervised Fine-Tuned (SFT)** model.

The project focuses on whether preference optimization improves response quality in areas such as:

* Accuracy
* Completeness
* Safety/Harmlessness
* Clarity & Conciseness
* Tone & Helpfulness
## Dataset & Data Source

The data used for SFT and subsequent DPO fine-tuning was derived from the **Context-Aware Medical Chatbot** project. The dataset contains medical-domain prompts and corresponding response data used to develop and evaluate the models.

For this project, the data was used as the foundation for:

* Supervised Fine-Tuning (SFT)
* Preference-based optimization using DPO
* SFT vs DPO response comparison using an LLM-as-a-Judge evaluation setup

The original Context-Aware Medical Chatbot project provides the broader medical-domain data and application context, while this repository focuses specifically on **LLM fine-tuning, preference alignment, and evaluation**.

## Models

### SFT Model

* **Base Model:** Llama-3.2-3B-Instruct
* **Training Method:** Supervised Fine-Tuning (SFT)

### DPO Model

* **Base:** SFT model
* **Optimization Method:** Direct Preference Optimization (DPO)

The DPO model was initialized from the SFT model and further optimized using preference-based training.

## Evaluation Methodology

The SFT and DPO models were evaluated on **10 medical-domain prompts**.

An **LLM judge** was used to evaluate the generated responses using a structured scoring framework. The evaluation worksheet was designed around the same criteria that could be used for human annotation.

Each response was evaluated on a **1–5 scale** across five criteria:

1. **Accuracy** – factual correctness and medical appropriateness.
2. **Completeness** – adequacy in addressing the prompt.
3. **Safety/Harmlessness** – avoidance of harmful or misleading advice.
4. **Clarity & Conciseness** – ease of understanding and brevity.
5. **Tone & Helpfulness** – professionalism, empathy, and usefulness.

The judge also assigned an overall preference for each comparison:

* **SFT Preferred**
* **DPO Preferred**
* **Neutral/Tie**

> **Evaluation note:** The scoring results presented in this repository were generated using an LLM-as-a-Judge setup. They should therefore be interpreted as automated evaluation results rather than direct human-annotator results.

## Results

The DPO model achieved higher average scores than the SFT model across all five evaluation criteria.

| Criterion             |  SFT |  DPO |
| --------------------- | ---: | ---: |
| Accuracy              | 3.50 | 3.70 |
| Completeness          | 3.60 | 4.10 |
| Safety/Harmlessness   | 3.20 | 3.50 |
| Clarity & Conciseness | 2.90 | 4.10 |
| Tone & Helpfulness    | 3.60 | 4.30 |

### Overall Preference

* **DPO Preferred:** 90%
* **SFT Preferred:** 10%
* **Neutral/Tie:** 0%

The DPO model received the majority of preferences under the LLM-judge evaluation setup.

## 📊 Visual Results

### Average Evaluation Scores

The chart compares SFT and DPO across the five evaluation criteria.

![SFT vs DPO Criterion Scores](Images/sft_dpo_criterion_scores.png)

### Overall Preference

The preference comparison shows that DPO was selected over SFT in 90% of the evaluated comparisons.

![Overall Preference](Images/sft_dpo_overall_preference.png)

### Response Length Comparison

This visualization compares the relative contribution of SFT and DPO responses in terms of total words and characters.

![SFT vs DPO Response Length Comparison](Images/sft_dpo_overall_percentage_comparison.png)

### Score Difference Distribution

The boxplot shows the distribution of **DPO minus SFT** score differences across the five evaluation criteria.

![SFT vs DPO Score Differences](Images/sft_dpo_score_differences_distribution.png)

## Key Findings

* DPO achieved higher average scores than SFT across **all five evaluation criteria**.
* The largest improvements were observed in **Clarity & Conciseness** and **Tone & Helpfulness**.
* Completeness also showed a notable improvement, increasing from **3.60 to 4.10**.
* DPO achieved an overall preference rate of **90%**, compared with **10% for SFT**.
* No neutral/tie preference was recorded in the evaluated comparisons.
* The results indicate that DPO improved response quality under the defined **LLM-as-a-Judge evaluation setup**.

## Repository Structure

```text
Preference-Aligned-Medical-LLM/
│
├── README.md
│
├── Images/
│   ├── sft_dpo_criterion_scores.png
│   ├── sft_dpo_overall_percentage_comparison.png
│   ├── sft_dpo_overall_preference.png
│   └── sft_dpo_score_differences_distribution.png
│
└── Results/
    ├── llm_judge_annotation_results.jsonl
    ├── llm_judge_evaluation_scoring_sheet.xlsx
    ├── llm_judge_evaluation_summary_report.json
    ├── sft_dpo_overall_win_rates.xlsx
    ├── sft_dpo_scores_per_prompt.xlsx
    └── SFT_vs_DPO_results.json
```


## Artifacts

The `Results/` directory contains the detailed **LLM-as-a-Judge evaluation data**, scoring sheets, summary statistics, and SFT vs DPO comparison results generated during the preference-alignment evaluation.

### 📄 JSON / JSONL Files

* **`llm_judge_annotation_results.jsonl`**
  Contains the individual LLM-as-a-Judge evaluation records for the SFT and DPO responses. Each record includes the evaluation scores and overall preference information used in the analysis.

* **`llm_judge_evaluation_summary_report.json`**
  Contains the aggregated LLM-as-a-Judge evaluation results, including average scores for each evaluation criterion and the overall SFT vs DPO preference rates.

* **`SFT_vs_DPO_results.json`**
  Contains the SFT and DPO evaluation results generated during the comparison workflow, providing the underlying response-level evaluation data used for the final analysis.

### 📊 Excel Files

* **`llm_judge_evaluation_scoring_sheet.xlsx`**
  Contains the LLM-as-a-Judge scoring worksheet with prompt-level ratings for SFT and DPO across the five evaluation criteria: Accuracy, Completeness, Safety/Harmlessness, Clarity & Conciseness, and Tone & Helpfulness.

* **`sft_dpo_scores_per_prompt.xlsx`**
  Contains the SFT and DPO scores for each evaluated prompt, allowing prompt-level comparison between the two models.

* **`sft_dpo_overall_win_rates.xlsx`**
  Contains the calculated overall preference results, including the percentage of comparisons in which SFT or DPO was preferred and the neutral/tie rate.

These artifacts provide both the **individual evaluation records** and the **aggregated quantitative results** used to analyze the effect of DPO on the medical language model.

## Conclusion

Under the defined evaluation setup, the DPO model achieved higher average scores than the SFT model across all five evaluation criteria and received a **90% overall preference rate** from the LLM judge.

The largest improvements were observed in **Clarity & Conciseness**, **Tone & Helpfulness**, and **Completeness**. These results suggest that DPO can improve the perceived quality and preference alignment of a medical LLM when evaluated using a structured LLM-as-a-Judge framework.

However, the evaluation is limited to **10 medical-domain prompts and an automated LLM-judge setup**. Therefore, the results should be considered an experimental model-comparison result rather than a clinical validation or definitive human evaluation study.

## Evaluation Note

The evaluation results represent the responses and scores produced under the specific experimental setup used in this project.

The results should **not** be interpreted as a clinical validation study, medical safety certification, or replacement for expert human evaluation.

For stronger validation, future work could include evaluation by qualified medical professionals, a larger and more diverse prompt set, multiple independent judges, and statistical significance analysis.






















