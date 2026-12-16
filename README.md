# Predicting Psuedo Nitzschia Seriata Bloom in Monterey Bay Using Kelp Canopy

## Abstract

Blooms of the diatom Pseudo-nitzschia produce domoic acid and threaten fisheries and wildlife in Monterey Bay, and warm ocean anomalies such as marine heatwaves and El Niño have been linked to unusually toxic events. The same conditions reduce giant and bull kelp canopy. Because kelp canopy may track the ocean conditions that favor blooms, and seaweeds have suppressed Pseudo-nitzschia growth in experiments elsewhere, we tested whether lagged, satellite-derived kelp canopy information improves forecasts of Pseudo-nitzschia seriata-class blooms ( 10,000 cells/L) in Monterey Bay. Using weekly 2011-2026 samples from the Monterey and Santa Cruz wharves, M1 mooring temperature and salinity, CUTI/BEUTI upwelling indices, and quarterly Landsat kelp canopy, we compared a multilayer perceptron (MLP) baseline with a model adding kelp as summary features and as image patches (convolutional neural network, CNN). Kelp information did not improve accuracy (0.789 vs. 0.789), roc-auc (0.892 vs. 0.896), or prevalence-adjusted precision (0.678 vs. 0.693). Quarterly kelp resolution, weekly wharf station data,  and the skewed bloom events across years limit these conclusions; finer-resolution imagery and additional stations may be needed to detect any effect if one exists.

More information about this project can be viewed in `report.pdf`

## Data and Licences

In-depth information on the data and the licenses can be found in the README file in the `Final_Proj_Data` folder. The `README` includes links to the datasets used with the download parameters configured. Information describing what information was downloaded was also provided to ensure reproducibility. The `./Final_Proj_Data/processed/` folder contains all the data produced by the preprocessing.

## Data Preprocessing

Run order:

1. `Preprocessing_temp_salinity.ipynb` and `Preprocessing_Upwelling_Indices.ipynb` can be run in any order.
2. `Preprocessing_Station_Data.ipynb` must be run after both of those files.
3. `Preprocessing_LandSat.ipynb` must be run after `Preprocessing_Station_Data.ipynb`

## Experiments

`Experiments_baseline_1week.ipynb` and `Experiments_kelp_1week.ipynb` run the experiments first. MLflow's GUI was used after experiments were run to export a csv of all experiments that had a mean prevalence-adjusted precision score >0.3 before the evaluation portion of the Jupyter notebook is run. Experiments have been left commented out.

After exporting that dataset, the metrics graphs are printed. The final parameters are set manually after review of the metrics graphs.

Logged metrics and performance of the top performing models are stored in `./Test_Logs/`.

Both files do build and save the model, as well as the final model's metrics. All these files are saved in `./Models/`.

Finally, `Forecast_test.ipynb` handles testing performance of both models on just 2026, as well as creating the consolidated csvs that appear in the report. These are all saved in `./Models/` as well.
