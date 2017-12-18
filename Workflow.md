### Database 
The following scripts are used in the database development (with this order) and can be found in the [bin](https://github.com/KVHEM/drought_uncertainty/tree/master/database/bin) directory:

1. [**import_data.R**](https://github.com/KVHEM/drought_uncertainty/blob/master/database/bin/import_data.R): Imports input, spatial and temporal data from the data repository.

2. [**import_data_ensemble.R**](https://github.com/KVHEM/drought_uncertainty/blob/master/database/bin/import_data.R): Imports ensemble simulations from the data repository (soil moisture and runoff).

3. [**prepare_dbase.R**](https://github.com/KVHEM/drought_uncertainty/blob/master/database/bin/prepare_dbase.R): Copies imported data to the database (creates database).

4. [**explore_dbase.R**](https://github.com/KVHEM/drought_uncertainty/blob/master/database/bin/explore_dbase.R): Simple commands to assess and examine database content.