# Immigration Data Cleaning — UN/Canada Immigration Dataset

This repository contains a Jupyter Notebook that reads the raw UN Population
Division immigration dataset (reporting country: Canada, 1980–2013) from
`data/Canada.xlsx` and reshapes it into a tidy DataFrame:

- Drops unneeded metadata columns (`Type`, `Coverage`, `AREA`, `REG`, `DEV`)
- Renames `OdName` → `Country`, `AreaName` → `Continent`, `RegName` → `Region`
- Sets `Country` as the DataFrame index
- Adds a `Total` column summing immigrant counts across 1980–2013

## Files

- `immigration_data_cleaning.ipynb` — the notebook (all cells executed)
- `data/Canada.xlsx` — the raw source data

## Running it yourself

```bash
pip install pandas openpyxl jupyter
jupyter notebook immigration_data_cleaning.ipynb
```
