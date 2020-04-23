A list of all the R functions included in the CHIMBLE code.
CHIMBLE consists of multiple R script files, each of which contains a series of functions. There is also a library called CHIMBLERcpp_1.0 which contains the main program loop written in C++ and reliant upon the Rcpp library.

1. Chimble 2.0.R  
This is a very simple script that simply calls each R or C script/program as required. It contains two functions.
> * LoadVariables - Loads variable found in a file. (e.g. all parameters stored in a preferences file).
> * LoadAllVariables - Uses LoadVariable to load all variables found in all the files loaded during setup.

2. Apply Modifiers.r  
This script simply applies any modifiers specified in the preferences to the entire meteorological file. This script is rarely called, as most modifiers are called as part of a scenario, rather than specified as a default in the preferences.

3. Autocalibration.R  
Autocalibration is a script that is intended to provide a route for auto-calibration of multiple parameters. Most lake models are underdetermined, and CHIMBLE may require calibration of many parameters at once. 
> * InitialiseFirstGeneration
> *
> *
> *

4. CHIMBLE Setup.r
5. Clean output file generator.r
6. Conversions.r
7. Create running matrixes.r
8. Event manager.r
9. Groundwater Module Initialisation.r
10. Groundwater Placeholder.r
11. Hydrology functions.r
12. Hypsographic Calcs.r
13. Isotope functions.r
14. Lake Sediment Estimator.R
15. Lake temperature validation.r
16. Load historical data.r
17. MapPlotter.r
18. MassBal Checks.r
19. Output datasets.r
20. Plotter for paper
21. Plotting routines.r
22. Potentially Useful Code Snippets.txt
23. Read timeseries.r
24. RMSE Estimates.r
25. Salinity_prep.r
1. Stratification Initialisation.r
1. Stratification Smoother.r



