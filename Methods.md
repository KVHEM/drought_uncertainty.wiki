* the grid-based, spatially explicit mesoscale hydrological model **(mHM)**
* disaggregation of monthly reconstructed climate fields using **k-Nearest Neighbour resampling** - monthly values distributed over individual days according to analogue month
* analogues from **E-OBS dataset 1950-2016** - considering spatial correlation of monthly total precipitation and mean air temperature
* for each month of the climate reconstruction, the E-OBS month is **randomly selected** from the **most similar months**
* results in **10-member ensemble** of daily climate forcings for 1766-2015
* and **10 sets of mHM parameters** resulting in **100 ensambles** of runoff

## **Standardized deficit index (SDI)**
* deficit index - cumulative volume below a pre-selected threshold (prec and runoff) / maximum deviation below this threshold (soil moisture)
* **20th quantile == drought event**
* the index standardized first
* **SDI = (month - mean(all_months)) / SD(all_months)**
* standardization **enables the comparison** across space and time, prevents differences between climate types and removes seasonality

## **Identification of extreme drought events**
* drought events ranked from highest to lowest
* **p = (r - 0.3)/(N + 0.4)**
* to identify the most extreme events, was calculated for each event the area with SDI > 1 = with SDI larger than average
* envelope covering 95% of observed droughts - average drought severity and spatial extent - all variables and regions

## **Trend significance testing**
* the trends were tested in characteristics of precipitation, soil moisture and runoff
* the extent of the trend is specified by the **Theil-Sen slope estimator**
* the **significance level is 0.1** accounting for auto-correlation