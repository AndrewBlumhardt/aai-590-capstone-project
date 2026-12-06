# Capstone notebook

[**Open the executed GUIDE notebook**](GUIDE_Security_Incident_Classification.ipynb) · [Notebook PDF export](GUIDE_Security_Incident_Classification.pdf) · [Project overview](../README.md)

**Andrew Blumhardt · University of San Diego · AAI 590 Individual Capstone · December 2026**

This notebook demonstrates one way to use machine learning for alert triage. It scores individual alerts and shows which ones would receive a recommended disposition, which would remain inconclusive, and how that choice changes with confidence. The saved cells show the December 2026 Colab run, so you can review the charts, results, and replay directly on GitHub.

## How the alert recommendation fits into an incident

**An alert records evidence. An incident is the investigation context.** In a break-in, investigators may set aside fingerprints that can be explained and give unexplained prints a closer look. The original evidence stays available. The notebook applies this idea to alerts. Each alert records evidence that can be triaged on its own, while the incident evolves as the analyst finds new evidence. The output is an alert recommendation for analyst review. Incident closure is a separate workflow that can use explicit rules and human review.

[**Final white paper (PDF)**](../whitepaper/AAI590_Final_Project_Whitepaper_GUIDE_Alert_Triage.pdf) contains the closing report narrative.

## Run in Google Colab

1. Download the executed `.ipynb` from the link above and upload it to [Google Colab](https://colab.research.google.com/).
2. Start at the top and run the cells in order. The setup cell checks for `GUIDE_Train.csv` or `GUIDE_train.csv` under the runtime's `data/raw/` directory. If you already have the extracted CSV elsewhere, set `CSV_OVERRIDE` to its full path. Otherwise, the cell attempts to download GUIDE v2 through KaggleHub.
3. If the download fails, retrieve and extract the training CSV from [the GUIDE dataset page](https://www.kaggle.com/datasets/microsoft/microsoft-security-incident-prediction), make it available in your runtime, and set `CSV_OVERRIDE`. The saved run used a **2.43 GB** training CSV. The notebook scans the file and retains about **5% of incidents** by default.

Colab is the environment used to build and test the notebook. For local Jupyter or VS Code, use a Python environment with Jupyter, NumPy, pandas, matplotlib, scikit-learn, and threadpoolctl. KaggleHub is used if the notebook needs to retrieve the dataset.

```sh
python -m pip install notebook numpy pandas matplotlib 'scikit-learn>=1.2' threadpoolctl kagglehub
```

Open the notebook from the repository root or the `notebooks/` directory, or use `CSV_OVERRIDE` to point to the data directly. Keep the raw CSV out of Git.

## What the notebook does

| Stage | What to look for |
| --- | --- |
| Data quality and exploration | Counts incidents, alerts, and evidence records. Charts show missing information, how the grade mix changes when counting alerts, and how much evidence is recorded per alert. |
| Features and partitions | Groups evidence into one row per alert and keeps alerts from the same incident together. About 70% of sampled incidents are used for training, 15% are divided between calibration and model selection, and 15% are used for testing. |
| Model comparisons | Starts with detector history. Random forests compare detector identity, category, and evidence inputs. A weighted forest, logistic regression, histogram gradient boosting, and a two-hidden-layer neural network provide additional comparisons. |
| Calibration and triage | Adjusts probability scores on a separate calibration partition. Picks an overall classifier by macro-F1 and a triage candidate by coverage subject to the selection group's precision and minimum-count requirements. |
| Holdout and replay | Checks agreement with GUIDE, shows recommendation precision and coverage, and rebuilds six alerts from one incident to confirm that scoring the original evidence reproduces the batch results. |

![Exploratory data analysis sample output](../images/eda.png)

*Figure 1. Exploratory data analysis view highlighting missingness and distribution signals used in feature design.*

## Models, methods, and tools

The notebook runs in Python and was executed in Google Colab. **pandas** reads GUIDE in chunks and groups evidence into one row per alert. **NumPy** supports numerical scoring, **scikit-learn** handles preprocessing, model training, calibration, and evaluation, and **Matplotlib** produces the exploratory and reliability plots. **KaggleHub** retrieves the dataset when a local CSV is unavailable.

| Method | Role in the experiment |
| --- | --- |
| Detector-history baseline | Estimates grade probabilities from the training history of each detector and uses the overall training prior for unseen detectors. |
| Random forests | Compare detector-only, detector-and-category, and all-feature inputs under the same tree settings. A separate class-weighted forest tests whether giving less common grades more weight changes the result. |
| Logistic regression and histogram gradient boosting | Compare a linear classifier with a nonlinear boosted-tree ensemble on the same features. |
| Multilayer perceptron | Trains a feedforward neural network using scikit-learn's `MLPClassifier`, with hidden layers of 128 and 64 units. It reached its 20-iteration limit without converging in the saved run. |
| Probability calibration and threshold evaluation | Fit a logistic calibration model on a separate incident group. Compare candidates on a selection group using macro-F1 and, separately, coverage subject to precision and call-count requirements. Evaluate the fixed 85% cutoff on the holdout. |

## Assignment 7.2 code map

The completed workflow is in the [executed notebook](GUIDE_Security_Incident_Classification.ipynb). The headings below locate each required component.

| Required code element | Notebook sections and evidence |
| --- | --- |
| Data Cleaning | **Data ingestion and sampling**, **Data quality audit**, and **Feature engineering** read the selected columns, check missingness, and build alert rows from usable incident grades. |
| Exploratory Data Analysis | **Exploratory data analysis (EDA)** plots missing values, grade mix, and evidence volume, then interprets all three charts. |
| Model/Pipeline Design and Building | **Feature engineering**, **Data splitting**, and **Model training and feature comparisons** define the inputs, maintain incident-disjoint groups, and fit the feature transformations using training data. |
| Model Training | **Model training and feature comparisons** fits the tree, linear, and neural models alongside detector history. |
| Model Optimization | **Model training and feature comparisons** tests feature sets and class weighting. **Probability calibration and model selection** calibrates scores, compares cutoffs on the selection group, and locks candidates before the holdout comparison. |
| Model/Pipeline Analysis and Discussion | **Holdout evaluation**, **Evaluation summary**, **Case replay**, and **Conclusion** compare models, explain the proxy-label limitation, and reproduce scores from raw evidence. |

## What an alert score means

The models score three inherited GUIDE grades: true positive, false positive, and benign positive. The workflow turns only a sufficiently strong true-positive or false-positive score into a recommendation. **Inconclusive** means the workflow deferred a recommendation. A benign-positive lead can therefore appear as inconclusive under this policy.

The detector-history baseline estimates a grade using a detector's past outcomes. Testing the same decision-tree method with additional alert features helps show whether category and evidence add information. Calibration uses separate incidents to adjust confidence scores. Model selection then checks both overall classification and how many alerts receive a recommendation at the fixed cutoff.

## Read the saved results

| Exploratory holdout metric | Detector history | Full-feature random forest |
| --- | ---: | ---: |
| Calibrated macro-F1 | 0.663 | **0.710** |
| Alerts receiving a recommendation at the 85% cutoff | 19.8% | **24.2%** |
| Precision among true-positive recommendations | **98.6%** | 97.2% |
| Precision among false-positive recommendations | **100.0%** | 99.3% |

![Model comparison and triage tradeoff view](../images/comparison.png)

*Figure 2. Model-selection and threshold-tradeoff view used to choose the recommendation workflow policy.*

Macro-F1 averages performance across the three grades equally. The calibrated forest led on that measure. Detector history was the candidate selected for the 85% workflow, based on the separate selection group's criteria. The holdout tables show the tradeoff: the forest made more recommendations, with slightly lower precision. It also routed one alert with an inherited true-positive grade to the false-positive queue.

A recommendation requires a true-positive or false-positive score **strictly above 85%**. An exact 85%, a lower score, or a benign-positive lead stays inconclusive. In the case replay, all six alerts stayed inconclusive because none passed the cutoff.

GUIDE labels the parent incident. The experiment carries that grade down to its individual alerts for training and evaluation. The results demonstrate the pipeline and its agreement with that proxy. Independent alert verdicts and evidence available at scoring time are needed to establish live triage accuracy.

## Did the project achieve its goal?

**Yes, as a proof of concept.** The notebook turned source evidence into alert scores, demonstrated how a confidence threshold can produce a recommendation or defer judgment, and reproduced its batch scores in a six-alert case replay. The results also show why model choice depends on the job. The calibrated forest led on overall classification, while detector history was selected for the fixed 85% workflow based on the selection group's precision and coverage criteria.

**The next step is validation with alert-level labels.** GUIDE provides incident grades, so the reported precision measures agreement with the inherited grade. An enterprise version could train on a broad, independently reviewed alert dataset and adapt to organization-specific data that analysts reevaluate regularly. A fresh test set of local alerts would show whether the workflow reliably prioritizes genuine threats and how often it sends them to the false-positive queue. That evidence would guide the choice of model and confidence thresholds before integrating the workflow into a detection, alerting, or incident management tool.

## AI assistance

[OpenAI ChatGPT](https://chatgpt.com/) assisted with drafting and revising notebook code and Markdown, interpreting saved evaluation outputs, and checking the workflow with synthetic data. The reported metrics and replay come from the saved GUIDE execution.

## References

- **GUIDE dataset and labeling.** Freitas, S., Kalajdjieski, J., Gharib, A., & McCann, R. (2024). arXiv preprint 2407.09017. This paper introduces GUIDE and describes the analyst-assigned incident grades used in this project. [Read the GUIDE research paper](https://arxiv.org/abs/2407.09017)
