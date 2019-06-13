## Preparing data for Ameriflux

* Todo: Pat's R script
* Eric has Python scripts that does processing

## Gap-filling Ameriflux data

* [LTAR_Phenolog_Initiative_EC_Processing](https://github.com/cafltar/LTAR_Phenolog_Initiative_EC_Processing)
  * Using REddyProc from Max Planck Institute to do the gap-filling after the post-processing and AmeriFlux formatting
  * Requires a specific format to input into the R-code basis. 
  * Use script [Reddy_Format.py](https://github.com/cafltar/LTAR_Phenolog_Initiative_EC_Processing/blob/master/Reddy_Format.py)
    1. Function that formats data from the AmeriFlux format into the format needed for REddyProc
    2. Driven by a main driver than also does the QC as noted above.