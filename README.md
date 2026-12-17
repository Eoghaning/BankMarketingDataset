# Bank Marketing Dataset

This project analyses customer data from a Portuguese bank marketing campaign and explores the factors associated with whether a customer subscribes to a term deposit.

## Project contents

- `bank_central_tendancy.py` - descriptive analysis and distribution plots for the selected numerical and categorical features.
- `Report.md` - the group report covering the dataset, preparation, decision tree results, and conclusions.
- `dataset.md` - dataset source links, fields, and a note about available dataset variants.
- `graphs/` - supplied mean, median, and mode plots, with notes in `graphs/description.md`.

## Dataset

See [dataset.md](dataset.md) for the source links, dataset variant note, and the relevant columns:

- Target: `deposit`
- Numerical features: `age`, `balance`, `campaign`
- Categorical features: `poutcome`, `job`, `marital`, `housing`

The dataset is not included in this repository. Point `BANK_MARKETING_CSV` to the downloaded CSV before running the script.

## Running the analysis

Install the required packages:

```powershell
py -m pip install pandas matplotlib
```

Run the script:

```powershell
$env:BANK_MARKETING_CSV = "C:\path\to\bank.csv"
py bank_central_tendancy.py
```

Set `BANK_MARKETING_CSV` to the location of your dataset first. The script prints summary statistics, opens Matplotlib figures, and saves subscription outcome, category subscription-rate, and numerical-by-outcome plots under `graphs/subscription/`.
