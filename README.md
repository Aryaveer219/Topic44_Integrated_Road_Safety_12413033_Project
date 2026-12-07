# Topic 44 - Integrated Road Safety Analytics

**Roll number / random seed:** `12413033`  
**Course:** Experiments for Data Analytics and Visualization  
**Study window:** January 2022 - December 2025

## Contents

- `Topic44_Integrated_Road_Safety_12413033.ipynb` - complete, executed Jupyter notebook. It regenerates the synthetic source data, integrates the feeds, performs preprocessing/statistical analysis, creates OLAP summaries, fits a leakage-aware predictive pipeline, and saves three high-resolution figures.
- `Topic44_Integrated_Road_Safety_Report_12413033.pdf` - compact four-page report.
- `requirements.txt` - Python packages required to run the notebook.
- `topic44_outputs/` - generated source CSVs, integrated panel, data dictionary, result summaries, site clusters, OLAP outputs and PNG figures.

## Run the notebook

1. Create/activate a Python environment.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook in JupyterLab, Jupyter Notebook or VS Code.
4. Run all cells from top to bottom. The notebook writes generated files to `topic44_outputs/` relative to the notebook's working directory.

The notebook explicitly seeds NumPy with `np.random.seed(12413033)` and uses a local NumPy generator with the same seed for reproducibility.

## Synthetic-data and interpretation notice

All records are artificially generated for coursework. The five city labels and 40 zones are fictional. No real Indian road-crash, police, enforcement, infrastructure, ambulance or hospital data is used. The generator encodes an illustrative integrated-safety programme beginning in January 2024; therefore, any estimated programme effect is a property of the simulation assumptions and is not evidence that a real intervention caused a reduction in fatalities.

## Selected executed results

- Panel: 40 zones x 48 months = 1,920 zone-month observations.
- Combined severe casualties: 2,770 (345 fatalities and 2,425 serious injuries).
- Poisson DiD interaction: IRR 0.791; estimated change -20.9%; 95% CI 0.683-0.917; p = 0.0018.
- One-way ANOVA by area type: F = 0.367; p = 0.7776.
- Random-forest chronological holdout: MAE = 0.907; R2 = 0.231.

These values are from the fixed-seed synthetic run and should always be described as simulation outputs.

## Before printing / GitHub submission

Upload the project folder to your own GitHub repository, copy its final URL into the assignment report's repository field, and verify that the repository contains the notebook, data, figures, README and requirements file.
