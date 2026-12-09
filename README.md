# Netflix Data Cleaning

This project cleans a list of about 8,800 Netflix titles using Python and pandas.

## What I did

1. **Set up a project** with `uv` and installed `pandas` and `notebook`.
2. **Counted missing data.** `director` is missing the most (about 30%).
3. **Compared two fixes for missing data:**
   - Fill blank directors with "Unknown". No rows are lost.
   - Delete rows missing a director or cast. This loses 3,107 rows (about 35%).
4. **Fixed the dates.** I turned the `date_added` text into real dates, then pulled the day of the month into a new column called `day_added`.

Everything is in the notebook `netflix-cleaning/netflix_cleaning.ipynb`, with comments explaining each step.

## How to run it

You need [uv](https://docs.astral.sh/uv/) installed.

1. Open a terminal in this folder and go into the project:

   ```bash
   cd netflix-cleaning
   ```

2. Install the packages (this reads `pyproject.toml`):

   ```bash
   uv sync
   ```

3. Open the notebook in one of two ways:

   - **VS Code:** open the `netflix-cleaning` folder, open `netflix_cleaning.ipynb`, click the kernel picker in the top right, and choose the `.venv` environment. Then click **Run All**.
   - **Browser:**

     ```bash
     uv run jupyter notebook
     ```

     Open `netflix_cleaning.ipynb`, then choose **Run > Run All Cells**.

The notebook reads `netflix_titles.csv`, which is already in the `netflix-cleaning` folder.
