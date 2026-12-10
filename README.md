# Mental Health in Tech: Who Seeks Treatment?

A CUNY Tech Prep team project exploring the **2014 OSMI Mental Health in Tech Survey**. We investigate which personal and workplace factors are associated with technology workers seeking treatment for a mental health condition, using exploratory data analysis, statistical testing, and machine learning. Findings are presented through an interactive Streamlit dashboard.

## Interactive Dashboard

**[Explore the Interactive Dashboard →](https://ds-fall-project-2026-rrzfptxjqdxajsqpv3z38r.streamlit.app/Exploratory_Data_Analysis)**

![Project Dashboard Preview](images/dashboard.png)

## Project Objectives

## Project Objectives

Our project aims to answer the following questions:

- What proportion of respondents reported seeking mental health treatment?
- How are factors such as family history, workplace attitudes, and perceived support associated with treatment-seeking?
- Which personal and workplace characteristics show the strongest relationships with treatment-seeking behavior?
- Can machine learning models identify meaningful patterns associated with treatment-seeking?

## Team & Contributions

| Stage | Owner | Responsibilities & Deliverables |
|---|---|---|
| 1. Data Acquisition, Cleaning & Quality | Tony | Dataset collection, preprocessing, data quality assessment, data dictionary, and cleaning notebook |
| 2. Exploratory Data Analysis & Statistics | Emma | Descriptive statistics, visualizations, hypothesis testing, effect sizes, and findings summary |
| 3. Feature Engineering, Modeling & Evaluation | Mohammad | Feature selection, machine learning models, evaluation metrics, and model interpretation |
| 4. Visualization, Application & Integration | Malaak | Streamlit dashboard, interactive visualizations, presentation, and project integration |

Each stage builds on the previous one. Team members working on subsequent stages should use `data/processed/survey_clean.csv` rather than the original dataset.

## Repository Structure

```text
├── data/
│   ├── raw/
│   │   └── survey.csv               # Original OSMI dataset
│   └── processed/
│       └── survey_clean.csv         # Cleaned dataset
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb       # Data preprocessing and quality
│   ├── 02_eda.ipynb                 # Exploratory analysis and statistics
│   └── 03_modeling.ipynb            # Model development and evaluation
│
├── models/
│   ├── model_b_logreg.joblib        # Saved logistic regression model
│   └── model_b_logreg.json          # Model configuration and evaluation
│
├── app/                             # Streamlit dashboard
├── docs/                            # Data dictionary and quality report
├── requirements.txt                 # Python dependencies
└── README.md
```

## Dataset

**Source:** [OSMI Mental Health in Tech Survey (2014)](https://www.kaggle.com/datasets/osmi/mental-health-in-tech-survey)

Collected by [Open Sourcing Mental Illness (OSMI)](https://osmihelp.org/research), a nonprofit focused on mental health awareness and support in the technology industry.

**License:** [Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

| Dataset characteristic | Description |
|---|---|
| Responses | 1,259 |
| Original columns | 27 |
| Cleaned columns | 28 |
| Unit of observation | Individual survey respondent |
| Target variable | `treatment` |
| Target distribution | 637 Yes (50.6%), 622 No (49.4%) |

The survey includes demographic information, employment characteristics, workplace benefits, mental health history, and attitudes toward discussing mental health at work.

**Outcome of interest:** The `treatment` variable answers: "Have you sought treatment for a mental health condition?"

## Methodology

### 1. Data Acquisition, Cleaning & Quality

The original dataset was inspected for missing values, duplicates, inconsistent responses, and invalid entries. Cleaning decisions were made to preserve usable responses without unnecessarily discarding observations.

| Column | Issue | Cleaning decision |
|---|---|---|
| `Age` | 8 invalid values, including negative ages, ages 5–11, 329, and 99999999999 | Replaced with median age (31) |
| `Gender` | Free-text responses with approximately 40 variations and typos | Standardized into Male, Female, Non-binary/Other, and Unknown; original responses retained in `Gender_raw` |
| `state` | Missing values for non-US respondents and 4 inconsistent non-US entries | Standardized non-US entries to "Non-US"; 11 US blanks labeled "Unknown" |
| `Country` | Many countries represented by very few respondents | Original values retained; added `Country_grouped`, grouping countries with fewer than 20 respondents into "Other" |
| `self_employed` | 18 blanks because the question was introduced after survey launch | Labeled "Unknown" |
| `work_interfere` | 264 blanks; question only applies to respondents with a mental health condition | Labeled "Unknown" |
| `comments` | Approximately 87% empty optional free-text responses | Dropped from cleaned dataset; retained in original |
| `Timestamp` | Stored as text; 69 responses dated 2015–2016 | Converted to datetime; late responses retained |

**Cleaning results:**
- All 1,259 respondents retained.
- Final dataset contains 28 columns.
- No missing values after preprocessing.
- No exact duplicate rows.
- Four pairs of responses differing only by timestamp were flagged and retained.

Full preprocessing decisions and documentation are available in [`notebooks/01_data_cleaning.ipynb`](notebooks/01_data_cleaning.ipynb).

### 2. Exploratory Data Analysis & Statistical Research

Exploratory analysis examines the distribution of treatment-seeking behavior and its relationships with personal and workplace characteristics.

Areas of investigation include:

- Treatment-seeking distribution and descriptive statistics.
- Family history of mental illness.
- Workplace attitudes toward mental health.
- Employer-provided benefits and care options.
- Perceived workplace support.
- Differences across demographic and employment characteristics.

Statistical tests and effect sizes are used to assess the strength of observed relationships and identify promising features for predictive modeling.

Full analysis: [`notebooks/02_eda.ipynb`](notebooks/02_eda.ipynb).

### 3. Feature Engineering, Modeling & Evaluation

Treatment-seeking (`treatment`) was defined as the binary target variable.

The modeling process included:

- Feature selection and categorical variable encoding.
- A majority-class baseline for comparison.
- Logistic regression, random forest, and gradient boosting.
- Stratified 80/20 train-test splitting (random seed 42).
- Repeated 5-fold cross-validation (10 repetitions) on the training data.
- Evaluation using ROC-AUC, accuracy, precision, recall, F1 score, and confusion matrices.
- Examination of model coefficients and feature importance.

Two modeling approaches were investigated to address potential data leakage from `work_interfere`.

**Model A:** Includes `work_interfere`, using the 995 respondents who provided an answer.

**Model B:** Excludes `work_interfere`, retaining all 1,259 respondents. This is the headline model because `work_interfere` describes how a mental health condition affects someone's work and may indirectly reveal information related to treatment-seeking.

#### Model Performance

| Metric | Model B: Without `work_interfere` | Model A: With `work_interfere` |
|---|---:|---:|
| Respondents | 1,259 | 995 |
| Majority-class baseline accuracy | 50.5% | 63.6% |
| Cross-validated ROC-AUC | ~0.78 | ~0.83 |
| Best test ROC-AUC | 0.76 | 0.82 |
| Best test accuracy | 71% | 77% |
| Best-performing model | Logistic Regression | Gradient Boosting |

*Test metrics are based on held-out test sets. The two models use different respondent populations and feature sets, so their performance should not be interpreted as a direct comparison.*

#### Model Interpretation

- Logistic regression, random forest, and gradient boosting produced relatively similar results for Model B.
- Family history was the strongest predictor identified, followed by care options, gender, and employer-provided benefits.
- Model B's predicted probabilities were well calibrated.
- A classification threshold of 0.5 was retained.

The full modeling process, evaluation metrics, and model interpretation are documented in [`notebooks/03_modeling.ipynb`](notebooks/03_modeling.ipynb).

### 4. Visualization & Application Development

An interactive Streamlit dashboard brings together the project's analysis and modeling results.

The application is designed to present:

- Treatment-seeking distributions.
- Relationships between survey responses and treatment-seeking.
- Key statistical findings.
- Model performance and evaluation metrics.
- Relevant context and limitations to help interpret the results.

## Important Considerations

### Potential Data Leakage

The `work_interfere` variable describes how a mental health condition interferes with an individual's work. Because it is closely related to mental health status, including it may introduce information that makes treatment-seeking easier to predict without providing a meaningful comparison of the other factors.

For this reason, Model B excludes the variable and serves as the headline model. Model A is retained as a comparison.

### Small Sample Sizes

Some demographic categories have very few respondents. In particular, the combined Non-binary/Other and Unknown gender category contains only 18 respondents. Subgroup comparisons and statistical tests involving small groups should therefore be interpreted cautiously.

For country-level analysis and modeling, `Country_grouped` is used to reduce the impact of countries with very small sample sizes.

### Ordered Categorical Variables

Some survey variables have a natural order but may sort alphabetically when loaded from a CSV. These include `no_employees`, `leave`, and `work_interfere`.

For example:

```python
size_order = [
    "1-5",
    "6-25",
    "26-100",
    "100-500",
    "500-1000",
    "More than 1000"
]

df["no_employees"] = pd.Categorical(
    df["no_employees"],
    categories=size_order,
    ordered=True
)
```

### Limitations & Ethical Considerations

- **Self-reported responses:** Survey data may be affected by recall bias, reporting bias, and individual interpretations of questions.
- **Sampling limitations:** The respondents may not represent the broader technology workforce.
- **Historical context:** Data collected in 2014 may not reflect current workplace attitudes or mental health practices.
- **Correlation vs. causation:** Statistical associations do not establish causal relationships.
- **Predictive limitations:** Model predictions reflect patterns in this particular survey sample. They are not clinical assessments, diagnoses, or recommendations for treatment.
- **Privacy:** Mental health information is sensitive. Individual respondents should not be identifiable through analysis or reporting.

## Installation & Usage

### Requirements

- Python 3.10+
- pip

### Setup

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Running the Notebooks

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebooks in order:

1. `01_data_cleaning.ipynb`
2. `02_eda.ipynb`
3. `03_modeling.ipynb`

### Running the Streamlit Dashboard

Once the application is integrated:

```bash
streamlit run app/streamlit_app.py
```

## Acknowledgments

We thank [Open Sourcing Mental Illness (OSMI)](https://osmihelp.org/) for collecting and making the Mental Health in Tech Survey available for research.

This project was developed collaboratively as part of the **IBM/CUNY Tech Prep Data Science Fellowship**.

---

**Disclaimer:** This project is for educational and research purposes. Its findings describe associations within a historical survey sample and should not be used to make individual clinical or employment decisions.
