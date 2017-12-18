## Database tables
### spat (_spatial features_)
* lat - latitude
* lon - longitude
* CCM_LAB - regionalization (catchment areas)
* REG - central europe / mediterranean
* **sp_id** 

### temp (_temporal features_)
* dtm - date in _year-month-day_ format
* year
* month
* **temp_id**

### ensemble 
* met - meteorological subset
* par - parametrical subset
* **ens_id**

### vars (_inputs and outputs_)
* p - precipitation 
* t - temperature
* pet - potential evapotranspiration
* q - runoff
* s - soil moisture
* **vars_id**
* **sp_id**
* **temp_id**
* **ens_id**


