# Video Game Sales — Pearson Correlations

Course project analyzing `NA_Sales`, `EU_Sales`, `JP_Sales`, `Other_Sales`, and `Global_Sales` using Pandas, Matplotlib, and Seaborn.

## Run in GitHub Codespaces or locally

1. Download **video_game_sales.csv** from the Canvas assignment and upload it to the repository root. It is not included here because Canvas requires your course login.
2. Open a Codespace in this repository and run:

```bash
uv lock
uv sync
uv run jupyter notebook
```

3. Open **sales_correlations.ipynb** and choose **Run All**. Check the printed strongest and weakest pairs, annotated heatmap, and generated three-paragraph interpretation.
4. Save the notebook with its executed cell outputs and commit **uv.lock**, **sales_correlations.ipynb**, and optionally **sales_correlation_heatmap.png** to GitHub.

The automated code excludes self-correlations and reverse duplicates. It identifies the strongest absolute Pearson coefficient and the coefficient nearest zero. No result numbers are invented when the course CSV is missing.
