In order to be able to efficiently process the SSP data, first run [PrepareSSPs.py](https://github.com/CARSILab/CISC/blob/master/PrepareSSPs.py). 

The script will automatically also call [AddMissingCountries.py](https://github.com/CARSILab/CISC/blob/master/AddMissingCountries.py), which copies over the numbers for the following four major countries from the DESA numbers, since they are not covered by the SSPs:

- Taiwan (158)
- Montenegro (499)
- South Sudan (728)
- Western Sahara (732)

The numbers for the parent countries that contain them in the SSPs (China, Serbia, Sudan, and Morocco) are updated accordingly.

The numbers for 2010 for those 8 countries are then updated manually with the data from https://esa.un.org/unpd/wup/DataQuery/ (total and urban population for these countries in 2010).