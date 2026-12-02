# House Price Analysis
 
Predicting house prices with linear regression and random forest models, starting with a dataset that turned out to have no usable pattern and ending with a model that works on real data.
 
## The short version
 
On the first dataset, both models scored **below zero on R²**: they did worse than simply guessing the average price for every house. Instead of tuning the models, I checked the data and found that none of the features had any real link to price. I then ran the same pipeline on a real, published dataset and reached an **R² of 0.64** in 5-fold cross-validation.
 
The lesson: check the data before blaming the model.
 
## Part 1: the first dataset
 
A 2,000-row CSV with area, bedrooms, bathrooms and floors as features.
 
| Model | RMSE | R² |
|---|---|---|
| Linear regression | 280,539 | −0.012 |
| Random forest | 313,231 | −0.261 |
| Random forest, 5-fold cross-validation | | −0.22 (average) |
 
**Why it failed:** every feature's correlation with price was between −0.02 and 0.06, which is basically zero. Prices were also spread almost perfectly evenly between 50,000 and 1,000,000, which real house prices never are. The data was most likely randomly generated, so there was no pattern for any model to learn. The random forest did even worse than linear regression because it is flexible enough to memorise random noise in the training data.
 
## Part 2: real data
 
Same method on a real dataset, plus a baseline (guessing the average training price) so the comparison is fair.
 
| Setup | Linear regression R² |
|---|---|
| Baseline: guess the average price | about 0 |
| Same 4 features as Part 1 | 0.51 |
| All 11 features | 0.62 |
| All 11 features, 5-fold cross-validation | **0.64** |
 
The features that added the most to the price were the number of bathrooms, central air conditioning, and gas hot-water heating.
 
## Data
 
Part 2 uses **546 houses sold in Windsor, Ontario, Canada, between July and September 1987**, a published dataset from:
 
> Anglin, P. and Gençay, R. (1996). "Semiparametric Estimation of a Hedonic Price Function." *Journal of Applied Econometrics*, 11(6), 633–648.
 
`HousePrices.csv` in this repo is an unchanged copy of the version in the R package AER, as published by Rdatasets:
 
- View as a table: https://github.com/vincentarelbundock/Rdatasets/blob/master/csv/AER/HousePrices.csv
- Column definitions: https://www.rdocumentation.org/packages/AER/versions/1.2-13/topics/HousePrices
The Part 1 dataset isn't included because it isn't a real dataset; its results are kept in the notebook's outputs.
 
## Files
 
| File | What it is |
|---|---|
| `House_Price_Analysis.ipynb` | The full analysis: Part 1 (first dataset) and Part 2 (real data) |
| `HousePrices.csv` | The Windsor dataset used in Part 2 |
 
To run Part 2, open the notebook in Google Colab and run its cells. It loads the Windsor data from the web, so nothing needs to be uploaded.
 
## Tools
 
Python, pandas, NumPy, scikit-learn, Matplotlib, seaborn, Google Colab. Parts of the code were written with help from AI tools.
 
## Limitations and next steps
 
- Only 546 houses, all from one city and from 1987, so the dollar values aren't current prices.
- Next: try predicting log(price), which is common for house prices and may handle the most expensive houses better.
 
