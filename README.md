# Superstore Sales Analysis

This project explores sales and profit in the Sample Superstore dataset. The analysis is in a Jupyter notebook.

## Files

- `Superstore.csv` is the original dataset.
- `superstore_eda.ipynb` cleans the data, creates charts, and explains the results.
- `Superstore_cleaned.csv` contains the cleaned data and is included in this repository. Running the notebook creates or updates this file.

## Run the notebook

You need Python and Jupyter. Install the libraries used by the notebook:

```bash
python -m pip install pandas matplotlib jupyter
```

Start Jupyter in this folder and open `superstore_eda.ipynb`. Run the notebook cells in order. It reads `Superstore.csv` and creates `Superstore_cleaned.csv`.

## Main findings

- Sales do not always mean high profit. Tables had high sales but lost money.
- Higher discounts were linked to lower average profit. This relationship does not prove that discounts caused the losses.
- Sales and profit increased from 2014 to 2017, and sales were highest near the end of the year.

## Limits

The dataset covers 2014 to 2017. It does not include all costs, so the analysis cannot explain every loss or prove what caused it.
