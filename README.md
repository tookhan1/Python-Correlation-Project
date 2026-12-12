# Movie Industry Box Office Correlation Analysis

An exploratory data analysis (EDA) project using Python to evaluate which production and audience factors—such as production budget, IMDb user votes, critic scores, and runtime—correlate most strongly with theatrical gross earnings across 7,668 films released between 1980 and 2020.

## Key Findings
* **Production Budget is the strongest financial driver:** Budget exhibits a strong positive linear correlation with gross box office revenue ($r \approx 0.74$), confirming that higher studio investment generally scales with wider theatrical returns.
* **Audience Engagement tracks closely with revenue:** IMDb user vote count shows a strong positive correlation with gross earnings ($r \approx 0.61$), acting as a reliable proxy for mainstream audience reach.
* **Critical Score has minimal impact on box office:** IMDb rating (`score`) shows a weak correlation with gross revenue ($r \approx 0.22$), indicating that critical acclaim alone does not drive commercial box office performance.
* * **Scale vs. Efficiency diverges across genres:** While Action and Animation lead in median gross revenue due to larger production budgets, Horror consistently delivers the highest median percentage return on investment (ROI) relative to production cost.

## Data Cleaning & Methodology
* **Missing Value Handling:** Rather than imputing missing financial fields with `$0` (which artificially distorts linear correlation), rows missing `budget` or `gross` were excluded from financial correlation calculations while preserving the full dataset for non-financial distributions.
* **Feature Standardization:** Extracted standardized release years from inconsistent date strings (`released`) and cast financial and vote metrics to appropriate integer types.
* **Statistical & Visual Analysis:** Built a Pearson correlation matrix, Seaborn heatmap, and linear regression plots to validate relationships and identify outliers.

## Tech Stack
* **Language:** Python 3
* **Libraries:** Pandas, NumPy, Seaborn, Matplotlib
* **Environment:** Jupyter Notebook

## Repository Structure
* `Movie_Correlation_Project.ipynb` — Full data cleaning, statistical correlation analysis, and visualizations.
* `data/movies.csv` — Source dataset (1980–2020 film metadata and financials).
