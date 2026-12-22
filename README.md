# DATA 601 Project — Bank Customer Churn Analysis

Group coursework project for **DATA 601 (Working with Data and Visualization)**, Master of Data Science and Analytics, University of Calgary, Fall 2026.

The project analyzes a bank customer dataset (imported from Kaggle) across three phases, from data understanding and summary statistics to prediction and answering questions about customer churn (`Exited`).

## Contents

- `notebooks/01-data-601-project.ipynb` — Phase 1: importing the dataset, data types, and summary statistics.
- `notebooks/02-data-601-project-part-2.ipynb` — Phase 2: data understanding and making predictions.
- `notebooks/03-data-601-project-part-3.ipynb` — Phase 3: asking a question, exploration and visualization (balance, complaints, active membership, number of products, age, churn), and answering questions.

## Tools

Python (Jupyter / Google Colab), pandas, data visualization.

*Group project — shared here as part of Kimia Rad's coursework portfolio.*

## Key Findings

- The final Random Forest model reached **86.03% test accuracy**, compared with a 79.62% baseline.
- An earlier presentation figure of 99.87% was obtained before removing the `Complain` leakage variable; the 86.03% result is the corrected, leakage-free estimate.

## Data Source

[Bank Customer Churn dataset on Kaggle](https://www.kaggle.com/datasets/radheshyamkollipara/bank-customer-churn) (`Customer-Churn-Records.csv`).

## How to Run

1. Download `Customer-Churn-Records.csv` from the Kaggle dataset linked under Data Source (or let the notebooks fetch it with `kagglehub`) and place it beside the notebooks.
2. Install dependencies: `pip install pandas matplotlib seaborn scikit-learn kagglehub dtreeviz`.
3. Run the notebooks in order: `01-data-601-project.ipynb`, then `02-data-601-project-part-2.ipynb`, then `03-data-601-project-part-3.ipynb`.

## Documentation

- [Project report](docs/Data-601-Project-Report.docx)
- [Project presentation](docs/Data-601-Project-Presentation.pptx)

## My Contribution

This was a collaborative group project. My direct contribution included the Phase 3 plots and interpretations; I also contributed to the shared coding, analysis, and reporting across the project.

Final model performance: Accuracy 86.03%, Precision 74.54%, Recall 46.52%. The lower recall is a known limitation.
