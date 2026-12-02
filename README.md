# House Price Analysis
 
Predicting house prices with linear regression and random forest models. v1 was the initial draft; v2 is the final project.
 
## The short version
 
In v1, both models scored **below zero on R²**: they did worse than simply guessing the average price for every house. Instead of tuning the models, I checked the data and found that none of the features had any real link to price. In v2, I ran the same pipeline on a real, published dataset and reached an **R² of 0.64** in 5-fold cross-validation.
 
The lesson: check the data before blaming the model.
 
## v1: initial draft
 
A 2,000-row CSV with area, bedrooms, bathrooms and floors as features.
 
| Model | RMSE | R² |
|---|---|---|
| Linear regression | 280,539 | −0.012 |
| Random forest | 313,231 | −0.261 |
| Random forest, 5-fold cross-validation | | −0.22 (average) |
 
**Why it failed:** every feature's correlation with price was between −0.02 and 0.06, which is basically zero. Prices were also spread almost perfectly evenly between 50,000 and 1,000,000, which real house prices never are. The data was most likely randomly generated, so there was no pattern for any model to learn. The random forest did even worse than linear regression because it is flexible enough to memorise random noise in the training data.
 
## v2: final project
 
Same method on a real dataset, plus a baseline (guessing the average training price) so the comparison is fair.
 
| Setup | Linear regression R² |
|---|---|
| Baseline: guess the average price | about 0 |
| Same 4 features as v1 | 0.51 |
| All 11 features | 0.62 |
| All 11 features, 5-fold cross-validation | **0.64** (random forest: 0.59) |
 
The features that added the most to the price were the number of bathrooms (about CAD 14,300 per extra bathroom), gas hot-water heating (about 12,800) and central air conditioning (about 12,600), holding everything else equal.
 
## Data
 
v2 uses **546 houses sold in Windsor, Ontario, Canada, between July and September 1987**, a published dataset from:
 
> Anglin, P. and Gençay, R. (1996). "Semiparametric Estimation of a Hedonic Price Function." *Journal of Applied Econometrics*, 11(6), 633–648.
 
`HousePrices.csv` in this repo is an unchanged copy of the version in the R package AER, as published by Rdatasets:
 
- View as a table: https://github.com/vincentarelbundock/Rdatasets/blob/master/csv/AER/HousePrices.csv
- Column definitions: https://www.rdocumentation.org/packages/AER/versions/1.2-13/topics/HousePrices
The v1 dataset isn't included because it isn't a real dataset; its results are kept in the notebook's outputs.
 
## Files
 
| File | What it is |
|---|---|
| `v1_Mindenious_Python_HousePricePredictionProject.ipynb` | v1: the first dataset, with its results and correlation heatmap |
| `v2_Mindenious_Python_HousePricePredictionProject.ipynb` | v2: the real data, with the baseline, 4 vs 11 features, cross-validation and what drives the price |
| `HousePrices.csv` | The Windsor dataset used in v2 |
 
To run v2, open it in Google Colab and choose Runtime → Run all. It loads the Windsor data from the web, so nothing needs to be uploaded.
 
## Tools
 
Python, pandas, NumPy, scikit-learn, Matplotlib, seaborn, Google Colab. Parts of the code were written with help from AI tools.
 
## Limitations and next steps
 
- Only 546 houses, all from one city and from 1987, so the dollar values aren't current prices.
- Next: try predicting log(price), which is common for house prices and may handle the most expensive houses better.
 
