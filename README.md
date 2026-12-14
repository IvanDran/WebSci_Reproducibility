# Towards the Quantification of Machine Learning Methods Reproducibility in CSS

Supplementary materials for the short paper "Towards the quantification of machine learning methods reproducibility in CSS" (WebSci 2027, blind review).

## Abstract

Computational social science (CSS) increasingly relies on machine learning, yet the platforms and models it builds on can disappear, as the end of Twitter's academic API and of the Perspective API shows. Whether a study can still be reproduced then depends on what its authors report and share. We audit this reporting in 110 ACM WebSci papers (2022–2026) that use machine learning, coding 32 variables across five dimensions: human annotation, code, data, models, and third-party tools. Only 38 papers link a code repository, and 9 of these repositories are empty or inaccessible; 60% of data sources are not shared in any form. Of the 29 papers that prompt language models, 21 share their prompts, but only 6 describe how they developed them. With these findings, we aim to inform a discussion within the WebSci community about which reporting practices matter most for reproducible CSS research and what can reasonably be expected of authors.

## Repository structure

- `scripts/` contains the Jupyter notebooks for the agreement calculation and the descriptive analysis.
- `plots/` contains the figures generated in the analysis scripts.
- `tables/` contains the supplementary LaTeX tables in `.pdf` format.
- `data/` contains the main dataset, `GOLDSTANDARD.csv`, as well as `abstract_screening.csv` with the abstract screening decisions.
- `annotation_guidelines_nad_rules/` contain annotation guidelines as well as rules for the post-hoc variable coding.

## Review of the WebSci papers

We screened all WebSci papers from 2022 to 2026 and developed annotation guidelines for the review of the 150 papers. The full review process is shown in the following figure:

<!-- Figure: review process (to be added) -->

![Screening pipeline](plots/screening_pipeline.svg "Screening pipeline")

## Dataset

Our dataset includes 110 human-annotated observations across 32 reproducibility variables. The variables, their operationalization, and the results of our study are summarized in the following table.

Operationalization of reproducibility and research reporting indicators, with results (N papers analyzed = 110).

| Variable | Operationalization | Results (n, % of base) |
|---|---|---|
| **Human annotation** | | |
| Annotation study | Use of human data labeling | 52 / 110 (47%) |
| Corpus size | Size of the annotated corpus | 53 annotation corpora; |
| Evaluation size reported | Sample size for agreement assessment | 40 / 53 corpora (75%) |
| Agreement reported | Reporting of inter-rater agreement | 36 / 52 (69%) |
| Agreement metric | Metric used to quantify agreement | example: Cohen's Kappa |
| Demographics reported | Reporting of annotator demographics | 6 / 52 (11%) |
| Instructions reported | Reporting of annotation instructions | 9 / 52 (17%) |
| **Code reproducibility** | | |
| Repository provided | Provision of a code repository | 38 / 110 (34.5%) |
| Language reported | Exact versions of programming languages | 3 / 38 (7.9%) |
| OS reported | Documentation of the operating system | 1 / 38 (2.6%) |
| Dependencies reported | Documentation of code dependencies | Software dependencies: 23 / 38 (60.5%); library versions: 8 / 38 (21%) |
| Repository accessible\* | Accessible and non-empty repository | 29 / 38 (76.3%) |
| README meaningful\* | Provision of a meaningful README | 24 / 38 (63%) |
| **Data availability** | | |
| Data source | Origin of the research data | 154 datasets in total |
| Data availability | Full access, re-hydration, or on request | Shared fully + rehydration required: 50 / 154 (32.5%); shared fully: 30 / 154 (19.5%); shared upon request: 11 / 154 (7%) |
| Access method | Data access method | official/unofficial API, existing dataset, scraping, NR, other |
| Data type | The type of data | text, metadata, audio, video, mixed |
| **Machine learning and LLMs** | | |
| ML approach | Classical ML, fine-tuning, using pretrained models, unsupervised learning/embeddings, other | 172 subtasks: classical ML 32 (18.6%); fine-tuning 39 (22.7%); pretrained LM/LLM 64 (37.2%); unsupervised/embeddings 36 (20.9%); other 1 (0.6%) |
| Corpus size | Size of the ML corpus | n/a |
| Test size | Size of the evaluation dataset | n/a |
| Model version reported\* | Reporting of exact model versions | 105 / 180 models (58.3%) |
| Hyperparameters | Reporting of relevant hyperparameters | Values reported: 46 / 110 (42%) |
| Hyperparameter tuning | Reporting of hyperparameter tuning | 21 / 110 (19%) |
| Performance metrics | Reporting of performance metrics | 44 / 110 (40%) |
| Prompting used | Use of instruct versions of LLMs | 29 / 110 (26.4%) |
| Prompt tuning | Reporting of prompt tuning procedure | 6 / 29 (20.7%) |
| Prompting literature cited | Prompting grounded in literature | 8 / 29 (27.6%) |
| Prompts reported | Sharing of the prompt texts | 21 / 29 (72.4%) |
| Hardware | Hardware used for ML experiments | 10 / 110 (9.1%) |
| **Third-party tools** | | |
| Tools used | Off-the-shelf tools used in the study | 77 tools in total |
| Tools available\* | Continued accessibility of tools | 44 / 77 (53.7%) |
| Tools open source\* | Availability of tool source code | 42 / 77 (51.2%) |

\* Post-hoc variables excluded from the inter-rater agreement assessment.
n/a: the result in non-binary/not interval. Refer to the table corpus sizes for the description of metric variables.

## Requirements
To install the dependencies needed to run the notebooks:

  ```bash
  pip install -r requirements.txt
  ```
Os version used for the analysis is Linux 7.3.6-3-cachyos, Python version = 3.14.10.