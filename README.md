# Security Alert Triage Using GUIDE

**Andrew Blumhardt · AAI 590 Individual Capstone · University of San Diego**  
**M.S. in Applied Artificial Intelligence · Fall 2024–December 2026**

This individual capstone concludes the two-year Master of Science in Applied Artificial Intelligence program at the University of San Diego. It applies that work to a question security analysts face whenever an incident contains dozens of alerts: which ones deserve a closer look first?

As part of my capstone assignment, I was required to deliver a short presentation describing the project. If you are interested, the related video is linked below.

<p align="center">
  <a href="https://youtu.be/9G0Q8_HlxVk" target="_blank" rel="noopener noreferrer">
    <img src="images/presentation-cover.png" alt="Capstone presentation title slide" width="50%" />
  </a>
</p>
<p align="center">
  <a href="https://youtu.be/9G0Q8_HlxVk" target="_blank" rel="noopener noreferrer">Watch the capstone presentation video on YouTube</a>
</p>

![Project workflow and experiment framing](images/main.png)

*Figure 2. End-to-end alert triage workflow from evidence aggregation to confidence-based recommendation output.*

## Why focus on alerts?

**An alert records evidence. An incident is the investigation context.** Consider a break-in where police investigators find 50 fingerprints. A triage process could set aside prints that can be explained, such as those belonging to residents, and focus attention on prints that warrant a closer look. The prints stay in the record and can be revisited if new information changes their significance.

A security alert records evidence tied to a particular detection and may recur. An incident evolves as new alerts and other evidence come to light. At this stage, the project applies machine learning to triage individual alerts so the analyst can decide where to focus as the investigation develops.

Automated incident closure would be a separate workflow. An enterprise might define explicit closure rules, such as requiring each alert to be reviewed and resolved as a false positive and checking that no other evidence remains unresolved. Human review may still be appropriate before closing an incident, especially when evidence is incomplete or the consequences of missing a threat are significant.

## What the experiment tests

The project uses GUIDE, a publicly available labeled dataset for security research, to build a proof of concept that scores individual alerts. If the leading true-positive or false-positive score is above 85%, the notebook recommends a disposition. Otherwise the alert stays inconclusive, with its evidence available to the analyst. GUIDE supplies grades for whole incidents, so each alert in this experiment uses its parent's grade as a stand-in. A confirmed incident can include benign alerts. A live system would need evaluation on independently reviewed alert labels.

## Start here

- [**Final executed notebook**](notebooks/GUIDE_Security_Incident_Classification.ipynb) has the code, charts, evaluation tables, and incident walkthrough.
- [**Notebook PDF export**](notebooks/GUIDE_Security_Incident_Classification.pdf) is included for assignment submission packaging.
- [**Notebook guide**](notebooks/README.md) explains how to reproduce the run, what each stage does, and how to read the results.
- [**Final white paper (PDF)**](whitepaper/AAI590_Final_Project_Whitepaper_GUIDE_Alert_Triage.pdf) contains the closing report narrative.

The notebook was built and tested in [Google Colab](https://colab.research.google.com/), the recommended environment for running or demonstrating it. Download the `.ipynb`, upload it to Colab, and run the cells from top to bottom. The setup cell can retrieve the GUIDE v2 training CSV or use a local copy. The notebook guide also covers local Jupyter and VS Code setup.

## What the capstone demonstrates

The notebook covers data ingestion and quality checks, exploratory data analysis, alert-level feature engineering, incident-grouped data splitting, baseline and model training, feature and class-weight comparisons, score calibration, threshold evaluation, and a replay from original evidence. The comparison includes detector history, random forests, logistic regression, histogram gradient boosting, and a two-hidden-layer neural network.

On **12,822 held-out alerts**, the calibrated forest with detector, category, and evidence features achieved **0.710 macro-F1**, compared with **0.663** for calibrated detector history. Detector history was selected for the 85% triage workflow because it covered the most alerts among candidates that met the selection group's precision and minimum-count requirements. That distinction matters when the goal is deciding which alerts can be deferred safely. The project previously examined this holdout, so the results are exploratory.

![Holdout recommendation and precision summary](images/results.png)

*Figure 2. Holdout recommendation outcomes at the fixed 85% threshold and associated precision/coverage summary.*

## Models, methods, and tools

The notebook runs in Python and was executed in Google Colab. **pandas** reads GUIDE in chunks and groups evidence into one row per alert. **NumPy** supports numerical scoring, **scikit-learn** handles preprocessing, model training, calibration, and evaluation, and **Matplotlib** produces the exploratory and reliability plots. **KaggleHub** retrieves the dataset when a local CSV is unavailable.

| Method | Role in the experiment |
| --- | --- |
| Detector-history baseline | Estimates grade probabilities from the training history of each detector and uses the overall training prior for unseen detectors. |
| Random forests | Compare detector-only, detector-and-category, and all-feature inputs under the same tree settings. A separate class-weighted forest tests whether giving less common grades more weight changes the result. |
| Logistic regression and histogram gradient boosting | Compare a linear classifier with a nonlinear boosted-tree ensemble on the same features. |
| Multilayer perceptron | Trains a feedforward neural network using scikit-learn's `MLPClassifier`, with hidden layers of 128 and 64 units. It reached its 20-iteration limit without converging in the saved run. |
| Probability calibration and threshold evaluation | Fit a logistic calibration model on a separate incident group. Compare candidates on a selection group using macro-F1 and, separately, coverage subject to precision and call-count requirements. Evaluate the fixed 85% cutoff on the holdout. |

## Repository outline

- `notebooks/`: executed notebook (`.ipynb`), notebook PDF export, and notebook guide.
- `whitepaper/`: final capstone white paper PDF and folder notes.
- `images/`: workflow, EDA, model-comparison, and results figures used in the documentation.
- `data/raw/`: local GUIDE CSV staging location (not committed).

## References

- **GUIDE dataset and labeling.** Freitas, S., Kalajdjieski, J., Gharib, A., & McCann, R. (2024). arXiv preprint 2407.09017. This paper introduces GUIDE and describes the analyst-assigned incident grades used in this project. [Read the GUIDE research paper](https://arxiv.org/abs/2407.09017)

## AI assistance

[OpenAI ChatGPT](https://chatgpt.com/) assisted with drafting and revising notebook code and Markdown, interpreting saved evaluation outputs, and checking the workflow with synthetic data. The reported metrics and replay come from the saved GUIDE execution.

## Practical use and the next implementation

The capstone demonstrates how a confidence-based triage capability could fit into an existing detection, alerting, or incident management product. It could also be the basis for a standalone triage service. In either setting, the recommendation and its confidence would accompany the alert so analysts could prioritize review while retaining access to the original evidence.

An enterprise implementation would start with a broad dataset of independently reviewed alerts with high-confidence true-positive and false-positive labels. GUIDE supplies incident-level labels, so it serves as a starting point for demonstrating the workflow. A separately reviewed collection of the organization's own alerts could then help adapt the model and its thresholds to local detectors, assets, and patterns of normal activity. Periodic reevaluation on recent local alerts would show how often recommendations are correct, how much of the queue they cover, and how often a real threat would be set aside. Those findings would guide recalibration and retraining.
