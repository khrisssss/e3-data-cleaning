# Café sales data cleaning with pandas

Each row in the original CSV represents a café sale. This notebook checks the sales for missing or invalid values, recovers amounts where possible, and saves the cleaned transactions in a separate folder.

## Folder structure

Open the project folder (`data_cleaning` on my computer) to find these files.

| Path from the project folder | What it contains |
| --- | --- |
| [data/dirty_cafe_sales.csv](data/dirty_cafe_sales.csv) | The original transactions. The notebook reads this file into a pandas table called `df`. |
| [cleaning.ipynb](cleaning.ipynb) | The step-by-step cleaning notebook. For example, if a sale has 3 items at 2 each and its total is missing, the notebook fills in 6. |
| [clean_data/clean_cafe_sales.csv](clean_data/clean_cafe_sales.csv) | The cleaned transactions that the notebook writes in its final step. |
| `README.md` | This guide. |

In VS Code, the local folder also contains `.venv/`, the Python environment used to run the notebook.

## Run the notebook in VS Code

1. Open the project folder, then open `cleaning.ipynb`.
2. Select your Python kernel. If it needs pandas, run `%pip install pandas` in a notebook cell.
3. Click **Run All**. The first step previews the original sales. The last step previews the cleaned rows and saves them to `clean_data/clean_cafe_sales.csv`.
