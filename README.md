# AAI 590 Capstone Project

**Project title:** Security Incident Classification Using GUIDE  
**Program:** M.S. in Applied Artificial Intelligence, University of San Diego  
**Course:** AAI 590 Capstone Project  
**Contributor:** Andrew Blumhardt (individual project)

## Security Incident Classification Using GUIDE

More than a decade after finishing my MBA, I felt ready to go back to school. I'd spent years working in cybersecurity, so a graduate program in cyber felt like a natural choice. About a year into that program, OpenAI released ChatGPT. Seeing how quickly it changed the conversation around AI made me realize how much I had to learn. That curiosity led me to the University of San Diego, where I started the Master of Science in Applied Artificial Intelligence program in fall 2024.

I completed this individual capstone in December 2026, marking the final step toward my second master's degree. It felt fitting to close out my time at USD by bringing what I'd learned back to a problem I knew from cybersecurity. In spring 2027, I'll begin a three-year doctoral program at Penn State.

When an incident contains several alerts, which ones deserve a closer look? Using Microsoft's GUIDE dataset, I explored whether machine learning could use the evidence attached to an alert to help analysts decide where to spend their time. This repository documents how I approached that question, from exploring the data to training and evaluating the models, along with what I learned along the way.

## Project overview

This repository contains the full codebase and artifacts for the AAI 590 capstone.  
The project evaluates whether machine learning can help security operations analysts classify individual security alerts as:

1. True positive
2. False positive
3. Benign positive

The working dataset is the GUIDE corpus introduced in:

- Freitas, S., Kalajdjieski, J., Gharib, A., & McCann, R. (2024). *AI-driven guided response for security operation centers with Microsoft Copilot for Security*. arXiv. https://doi.org/10.48550/arXiv.2407.09017

## Capstone deliverables

This repository is structured to support all required code deliverables:

- Data cleaning
- Exploratory data analysis (EDA)
- Model and pipeline design
- Model training
- Model optimization
- Model and pipeline analysis/discussion

Final course outputs also include a final report PDF and presentation recording.

## Current notebook and recorded results

The primary working notebook is now included:

- `notebooks/GUIDE_Security_Incident_Classification.ipynb`

This notebook covers incident loading, alert-level feature construction, detector-history baseline, random forest, and a NumPy feedforward neural network, then evaluates fixed models on a held-out partition.

Recorded run summary from the notebook:

- Held-out alerts evaluated: **12,822**
- Test macro-F1: **Detector history 0.6675**, **Random forest 0.6507**, **Neural network 0.6274**
- In this run, evidence-based models did not beat the detector-only baseline on the held-out split.
- Neural network false-positive recall: **0.25** (539 / 2,184), with many false-positive alerts predicted as true positive.

These are run-specific results from one sampled split using inherited incident grades as alert-level proxy labels.

## Repository structure

```text
aai-590-capstone-project/
├── archive/                  # Archived drafts and retired artifacts
├── data/
│   ├── raw/                  # Original source files (do not modify in place)
│   ├── interim/              # Intermediate transformed data
│   └── processed/            # Modeling-ready datasets
├── final_submission/         # Final files submitted for Module 7
├── images/                   # Plots, diagrams, and exported visuals
├── notebooks/                # Jupyter notebooks by milestone/task
├── references/               # Notes and citation support material
├── reports/
│   └── figures/              # Figures used in report and slides
├── src/                      # Reusable Python source code
├── .gitignore
├── LICENSE
└── README.md
```

## Weekly execution plan (7 modules)

1. Module 1: project scope, topic selection, dataset confirmation
2. Module 2: project management plan and repository setup
3. Module 3: data audit, cleaning, and EDA
4. Module 4: background review and method selection
5. Module 5: model design and initial training (methodology draft)
6. Module 6: model refinement and results development
7. Module 7: final report, final codebase, and final presentation

## Notebook workflow

Current notebook:

1. `GUIDE_Security_Incident_Classification.ipynb`

Optional future notebook split:

1. `01_data_audit_and_quality_checks.ipynb`
2. `02_eda_and_label_analysis.ipynb`
3. `03_feature_engineering_and_splits.ipynb`
4. `04_baseline_detector_history_model.ipynb`
5. `05_tree_based_model.ipynb`
6. `06_feedforward_neural_network.ipynb`
7. `07_evaluation_error_analysis_and_calibration.ipynb`

## Getting started

1. **Recommended:** run in **Google Colab** for evaluation and testing (the current notebook was created and executed there).
2. Alternative local execution is supported (for example, VS Code with Jupyter).
3. Create and activate a Python environment (3.10+ recommended) if running locally.
4. Install project dependencies as they are added.
5. Place dataset files in `data/raw/`.
6. Run the notebook and export key visuals to `images/` or `reports/figures/`.

## Academic integrity and AI assistance

Use AI tools only within course policy and explicitly disclose assistance in submissions.  
Disclosures should specify what AI contributed (e.g., drafting support, formatting, source discovery) and what was independently validated by the author.

## License

This project is licensed under the MIT License. See `LICENSE`.
