# Dataset

The project report identifies its source as the [Bank Marketing Dataset on Kaggle](https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset), a dataset about predicting term-deposit subscriptions.

The original dataset is also published by the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/222/bank+marketing). UCI provides multiple variants; its `bank-full.csv` contains 45,211 records, while `bank.csv` is a smaller sample. The report describes 11,162 records, so check the downloaded file and its row count before treating a UCI variant as the exact data used for the report.

## Fields used in this project

- Target: `deposit`
- Numerical features: `age`, `balance`, `campaign`
- Categorical features: `poutcome`, `job`, `marital`, `housing`

The dataset itself is not included in this repository. Set the `BANK_MARKETING_CSV` environment variable to the downloaded CSV path before running the script. See the project README for the PowerShell command.
