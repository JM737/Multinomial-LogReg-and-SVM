# Fine-Tuning Multinomial Logistic Regression and Support Vector Machine

> **Academic learning activity — not a full research study.** The professor provided the notebook, experiment log workbook, and activity data/workflow for this assignment. The objective was to learn model fine-tuning, cross-validation, and multiclass classification by following the supplied workflow. The supplied code is not presented as independently authored.

## Project snapshot

| | |
|---|---|
| **Task** | Compare multiclass wine classification performance using Multinomial Logistic Regression and Support Vector Machine models. |
| **Algorithm(s)** | Multinomial Logistic Regression (MLR) and Support Vector Machine (SVM); the paper describes Linear SVM, while the experiment log reports linear, RBF, polynomial, and sigmoid SVM configurations. |
| **Data** | scikit-learn Wine dataset, loaded from `sklearn.datasets`; 178 wine samples, 13 chemical measurements, and 3 wine classes. |
| **Target** | Wine class / cultivar (`target` in the scikit-learn Wine dataset). |
| **Workflow** | Stratified 80/20 train-test split; feature scaling; 10-fold GridSearchCV; model comparison using test accuracy, Cohen's kappa, and F1-score; feature importance visualization. |
| **Reported results** | At C = 0.1, both models report 99.29% test accuracy, 0.985 Cohen's kappa, and 0.993 F1-score. At C = 100, MLR reports 97.90% accuracy while SVM reports 99.29%. |
| **Tools** | Python, Jupyter/Google Colab, scikit-learn, NumPy, pandas, and visualization libraries (as used in the supplied notebook). |
| **Scope** | Course activity focused on model comparison, regularization, feature scaling, cross-validation, and interpreting classification metrics. |

**View the activity paper:** [Open the PDF](https://chatgpt.com/api/library/files/libfile_1c96af5fd3748191a45d49f07acf6269/download)

## Abstract

This course activity compares Multinomial Logistic Regression and Support Vector Machine models for multiclass classification using the scikit-learn Wine dataset. The supplied workflow scales features, uses a stratified 80/20 train-test split, and searches model hyperparameters with 10-fold cross-validation. The activity paper reports that both models reached 99.29% test accuracy, 0.985 Cohen's kappa, and 0.993 F1-score at C = 0.1. It also reports that SVM retained 99.29% accuracy at C = 100, while MLR declined to 97.90%. Proline, Alcohol, and Color Intensity are identified as prominent features. The professor supplied the notebook and experiment log for instructional use; reported figures are taken from the activity materials and have not been independently validated here.

## 1. Introduction

Multiclass classification assigns an observation to one of three or more categories. This activity uses wine chemical measurements to compare two supervised learning approaches: MLR, which estimates class probabilities, and SVM, which learns decision boundaries. The learning objectives are to follow a model-tuning workflow, understand the role of feature scaling and regularization, compare cross-validation and test-set metrics, and inspect feature importance.

## Materials and attribution

The **professor provided the starter notebook and experiment log workbook** for this assignment. The supplied code is not claimed as independently authored. The learning objective was to follow the guided workflow, understand the concepts, and interpret the analysis.

The notebook loads the Wine dataset from scikit-learn (`sklearn.datasets.load_wine`) rather than from a separate CSV/XLSX dataset file. The attached PDF paper, Excel experiment log, and notebook are available through their supplied attachment links. They are not currently present in this repository folder; copy them into the repository if you want GitHub visitors to access them there. The Wine dataset is bundled with scikit-learn and is retrieved by the notebook code; no separate source data workbook is required for that dataset.

## 2. Methods

### Data and features

The activity uses scikit-learn's Wine recognition dataset, a built-in dataset containing 178 samples, 13 numeric chemical features, and a class label with three categories. The paper discusses chemical profiling and wine producer distinction.

| Data role | Fields / details |
|---|---|
| Predictors (`X`) | 13 chemical measurements, including Alcohol, Magnesium, Proline, and Color Intensity. |
| Target (`y`) | Wine class/cultivar label (`target`), with three classes. |
| Source | scikit-learn built-in Wine dataset, loaded in the notebook; no separate CSV/XLSX dataset file is identified as the model input. |
| Experiment log | Professor-provided `ExerPTF2ExperimentLog_BillonesJermaine(1).xlsx`, documenting tuning configurations/results; not the raw dataset. |

### Preparation and modeling workflow

The supplied notebook/paper describes the following steps:

1. Load the Wine dataset and inspect its features and class labels.
2. Create a stratified 80/20 training and test split.
3. Scale features as part of the model pipelines; the reported best final configurations use `StandardScaler`.
4. Use 10-fold `GridSearchCV` to compare candidate hyperparameters, including regularization strength (`C`) and model-specific settings.
5. Fit Multinomial Logistic Regression and SVM models using the selected configurations.
6. Compare the reported test accuracy, Cohen's kappa, and F1-score, and review feature importance.

### Technologies

- **Python** for data handling and modeling.
- **Jupyter Notebook / Google Colab** for the guided activity.
- **scikit-learn** for the Wine dataset, preprocessing, pipelines, model training, cross-validation, and evaluation.
- **NumPy and pandas** for numerical and tabular data operations.
- **Notebook visualization libraries** for plots, including the feature importance comparison.

## 3. Results

The following values are reported in the activity paper. They are reproduced here as reported and have not been independently verified in this README.

| Model / run | C | Test accuracy | Cohen's kappa | F1-score |
|---|---:|---:|---:|---:|
| MLR, best reported run | 0.1 | 99.29% | 0.985 | 0.993 |
| SVM, best reported run | 0.1 | 99.29% | 0.985 | 0.993 |
| MLR, higher-C run | 100 | 97.90% | 0.957 | 0.979 |
| SVM, higher-C run | 100 | 99.29% | 0.985 | 0.993 |

The report's comparison suggests similar best-run performance at C = 0.1, while the reported SVM results remain stable at C = 100. The feature importance discussion highlights Proline, Alcohol, and Color Intensity. These findings describe this small instructional dataset and should not be generalized to other data without further evaluation.

### Reproducibility note

The paper reports final test metrics alongside 10-fold cross-validation tuning. The notebook and experiment log should be consulted for exact parameter grids and execution details. Because the notebook and workbook are not currently in this repository folder, readers cannot reproduce the supplied run from this repository as-is. The Wine dataset itself is fetched from scikit-learn, so a separate raw dataset workbook is not required. Exact package versions, random seed, and any differences between notebook outputs and paper tables should be checked in the supplied notebook before describing results as reproducible.

## 4. Discussion and limitations

This activity demonstrates how scaling, regularization, and grid search can affect two classifiers on a multiclass dataset, and how several evaluation metrics can be used together. The feature ranking provides a guided example of interpreting model outputs.

This is a **course learning activity**, not a fully fledged research study. The professor supplied the starter code/notebook and experiment log, and the assignment focused on learning the concepts and following the workflow. The results are reported from the submitted activity paper and have not been independently validated. The dataset is small and built into scikit-learn; results from one train-test split may vary with the random seed. The paper and notebook should be checked together for configuration or reporting differences before making stronger conclusions.

## Reproduction

Open [`ExerPTF2ModelFineTuning_BillonesJermaine(1).ipynb`](ExerPTF2ModelFineTuning_BillonesJermaine(1).ipynb) in Jupyter Notebook or Google Colab. The notebook loads the Wine dataset from scikit-learn, so no separate XLSX/CSV data file is needed for the model input. The experiment log workbook is supplemental documentation.

Install the main dependencies with:

```bash
pip install numpy pandas scikit-learn matplotlib seaborn
```

Run the cells in order. If the notebook depends on additional libraries, install the versions or packages indicated by its import cells. To reproduce the paper's exact results, confirm the random seed, package versions, and notebook settings against the saved outputs and experiment log.

## Repository files

| File | Purpose / status |
|---|---|
| [`ExerPTF2ModelFineTuning_BillonesJermaine(1).ipynb`](ExerPTF2ModelFineTuning_BillonesJermaine(1).ipynb) | Professor-provided notebook used for the learning activity — available through the supplied PDF attachment link; not stored in this repository folder. |
| [`ExerPTF2ExperimentLog_BillonesJermaine(1).xlsx`](ExerPTF2ExperimentLog_BillonesJermaine(1).xlsx) | Professor-provided experiment log workbook — available through the supplied PDF attachment link; not stored in this repository folder. This is not the raw Wine dataset. |
| [Open the PDF](https://chatgpt.com/api/library/files/libfile_1c96af5fd3748191a45d49f07acf6269/download) | Activity paper describing the workflow and reported results — available through the supplied PDF attachment link; not stored in this repository folder. |
| `README.md` | Activity overview, methods, reported results, attribution, and limitations. |

## Citation and academic integrity

When reusing this repository, retain the attribution that the professor supplied the starter notebook/code and experiment log workbook. Do not present supplied code or materials as independently authored. The student's work represented here is the completion and interpretation of the course activity and its documentation.

## License

No license is specified. The professor-provided course materials may have reuse or redistribution restrictions. Obtain permission from the instructor before redistributing or reusing them outside the intended academic context.




