A list of all the R functions included in the CHIMBLE code.
CHIMBLE consists of multiple R script files, each of which contains a series of functions. There is also a library called CHIMBLERcpp_1.0 which contains the main program loop written in C++ and reliant upon the Rcpp library.

1. Chimble 2.0.R  
This is a very simple script that simply calls each R or C script/program as required. It contains two functions.
> * LoadVariables - Loads variable found in a file. (e.g. all parameters stored in a preferences file).
> * LoadAllVariables - Uses LoadVariable to load all variables found in all the files loaded during setup.

2. Apply Modifiers.r  
This script simply applies any modifiers specified in the preferences to the entire meteorological file. This script is rarely called, as most modifiers are called as part of a scenario, rather than specified as a default in the preferences.

3. Autocalibration.R  
Autocalibration is a script that is intended to provide a route for auto-calibration of multiple parameters. Most lake models are underdetermined, and CHIMBLE may require calibration of many parameters at once. Autocalibration is an evolution-based methodology to identify the best fitting parameters. It calibrates for a user-specified set of parameters, each with a user-specified range of likely values. 
> * InitialiseFirstGeneration – Creates a population of model candidates, with values for each parameter drawn randomly from the likely range for each parameter.
> * RunGeneration – For each member of the population, runs CHIMBLE with that member's parameters, and records the RMSE for water level, surface temp and water chemistry.
> * Mutator – Modifies a parameter by mutating the parameter by a small percentage (currently < 20%).
> * Evolve – Chooses the best fitting model candidates (half of the population), and mutates them using Mutator to form a new population. This process is performed twice (so each of the best fitting members has two offspring), so the population count remains steady.
> * PlotCal - Plots the RMSE value for a chosen metric (Levels, Chem or Temps) against the generation.
> * RunCalibration - Runs the evolution calibration cycle for a user-specified number of generations.

4. CHIMBLE Setup.r  
This module sets up the file paths, reads the preferences and parameters files and applies any variable modifications.
> * VarCompare – This function compares parameter names against those in a scenario file. If a parameter is found in the scenario file, then its value is used in place of the default parameter values. This is only used in the RebuildPaths function. A variant of this function (VarCompareAll) is used for other parameters.
> * LoadFile – Loads files based on their filepath, and the type of file (Static, Timeseries, Grid).
> * RebuildPaths – This function builds the paths for input files, based on their subfolder and filename stored in the Filepaths preference file. 
> * VarCompareAll – Compares parameter names against those in a scenario file. If a parameter is found in the scenario file, then its value is used in place of the default parameter values.
> * CreateVarList – Makes a complete list of all active parameters so that the user can quickly view them (call with 'VarList'). 
> * CheckNames – Checks for any duplicated parameters.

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



