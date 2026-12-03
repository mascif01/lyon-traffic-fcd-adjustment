# lyon-traffic-fcd-adjustment
Group project for the EMOS programme at ENSAI (2026), done with Marta Mandato, Federica Pino
and Sara Pieruz. The goal is to adjust Floating Car Data (FCD), GPS traces that cover the road
network widely, so that they approximate traffic counts, including on roads without a counter.

## Question
FCD cover many roads but only a sample of vehicles, while permanent counters measure the
real flow at few locations. Can counters and FCD be combined to estimate flow on roads with
no counter?

## Pipeline
1. **Data and preprocessing**: hourly counts from permanent counters in the Part-Dieu area
   (2023) matched with FCD, with one station excluded from all analyses.
2. **Spatial analysis**: road network as a directed graph, spatial weights matrix and Moran's I
   to test whether neighbouring stations behave similarly.
3. **Time series**: naive weekly baseline, SARIMA per station, SARIMAX by road category
   (with and without FCD as exogenous regressor) and leave-location-out validation.
4. **Machine learning**: Random Forest and XGBoost, with and without spatial lag features,
   compared under random and leave-location-out cross-validation.
5. **Calibration and expansion factors**: per-station models and the ratio between counts
   and FCD, for use on unmonitored roads.

## Main findings
- Moran's I does not show spatial autocorrelation, so spatially aware models do not help.
- A model fitted on each station predicts well (R² around 0.85), but a single model for all
  stations fails on unseen stations under leave-location-out validation (R² around 0.16,
  compared with 0.95 under random cross-validation).
- Adding a rolling average of each station's own history raises the pooled model to about 0.7.
  This is an upper bound, because it needs some history at the target location.
- The expansion factor between counts and FCD varies widely across stations.

## Files
- `fcd_traffic_adjustment.ipynb`: full analysis (single notebook, sections follow the report)
- `EMOS_EndOfStudy(4).pdf`: project report

## Requirements
Python with `pandas`, `numpy`, `scipy`, `scikit-learn`, `xgboost`, `statsmodels`, `pmdarima`,
`networkx` and `matplotlib`. The notebook was run on Google Colab.

## Data
The traffic counts, the FCD and the road network files are not included, because they come
from third parties. Paths at the top of the notebook (`/content/...`) must be adapted.

## Notes
This is a learning project. I wrote the code with AI and teaching material support and then studied each part to understand it.
