Data were [imported](https://github.com/KVHEM/drought_uncertainty/blob/master/database/bin/import_data.R) and [stored](https://github.com/KVHEM/drought_uncertainty/blob/master/database/bin/db_prep.R) in an sqlite database.

***

## Data tables
### Spatial
* lat - latitude
* lon - longitude
* CCM_LAB - regionalization (catchment areas)
* REG - central europe / mediterranean
* **sp_id** 

### Temporal
* dtm - date in _year-month-day_ format
* year
* month
* **temp_id**

### Ensemble
* met - meteorological subset
* par - parametrical subset
* **ens_id**

### Vars
* p - precipitation
* pet - potential evapotranspiration
* q - runoff
* s - soil moisture
* t - temperature
* **vars_id**
* **sp_id**
* **temp_id**
* **ens_id**


