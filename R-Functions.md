A list of all the R functions included in the CHIMBLE code.
CHIMBLE consists of multiple R script files, most of which contain functions. There is also a library called CHIMBLERcpp_1.0 which contains the main program loop written in C++ and reliant upon the Rcpp library. There is also additional code besides the functions. Functions are intended to be used for code which is called often, whereas each script may also include code that runs only when the script is called. 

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
This module sets up the file paths, reads the preferences and parameters files and applies any variable modifications defined through Scenarios.
> * VarCompare – This function compares parameter names against those in a scenario file. If a parameter is found in the scenario file, then its value is used in place of the default parameter values. This is only used in the RebuildPaths function. A variant of this function (VarCompareAll) is used for other parameters.
> * LoadFile – Loads files based on their filepath, and the type of file (Static, Timeseries, Grid).
> * RebuildPaths – This function builds the paths for input files, based on their subfolder and filename stored in the Filepaths preference file. 
> * VarCompareAll – Compares parameter names against those in a scenario file. If a parameter is found in the scenario file, then its value is used in place of the default parameter values.
> * CreateVarList – Makes a complete list of all active parameters so that the user can quickly view them (call with 'VarList'). 
> * CheckNames – Checks for any duplicated parameters.

5. Clean output file generator.r  
Converts the running matrixes (that record model state for each timestep) and converts it into a nice clean file.
> * func.Sample – Makes sure that samples are taken from the appropriate reservoir, based on the stratification depth

6. Conversions.r  
A series of useful functions that are used to convert between various objects.
> * func.DMS – Converts from degrees, minutes, seconds to radians. Required for calculating solar radiation from latitude.
> * func.Month – Converts month to a number, and adds the current proportion of the month. e.g for 8 timesteps per month, the month of January + 4 timesteps will return 1.5 (halfway through month 1).
> * func.MonthNum – Returns the month number based on the month name. e.g. "Jan" returns 1.
> * func.RaVal – Estimates extraterrestrial radiation. Not used. Instead func.Ra (below) is used, which uses the FAO calculations. Based on: `Valiantzas, J. D. (2006). Simplified versions for the Penman evaporation equation using routine weather data. Journal of Hydrology, 331(3), 690-702. 
`
> * func.Ra – Updated estimation of extraterrestrial radiation, using the FAO calculations. `Allen, R. G., Pereira, L. S., Raes, D., & Smith, M. (1998). Crop evapotranspiration-Guidelines for computing crop water requirements-FAO Irrigation and drainage paper 56. FAO, Rome, 300(9), D05109. 
`
> * func.monthlength – Calculates the days in any given month (not used).
> * DaysInMonth – Improved version that calculates the days in any given month (including leap years).
> * MonthNum – Simplified version of func.MonthNum for use in functions like mapply.
> * ECToTDS – Converts EC values to TDS using a conversion factor.
> * PracToRefSalinity – Converts Reference Salinity to Practical Salinity. `Millero, F. J., & Huang, F. (2009). The density of seawater as a function of salinity (5 to 70 g kg<sup>&minus;1</sup>) and temperature (273.15 to 363.15 K). Ocean Sci., 5(2), 91-100. doi:10.5194/os-5-91-2009
`
> * PracToAbsSalinity – Not currently used.

7. Create running matrixes.r  
Sets up Lake, Chemistry, etc matrices that are filled out as the model runs. 
> * RunningMatrixLength – Calculates the row length required based on the length of the Meteorology input file.
> * FinalLine – This function just generates a final date and timestep for the end of the running matrixes. The running matrixes are always 1 row longer than the Met timeseries file. 
> * IsotopeInitial – Preps the isotope matrix with columns for each isotope, for each reservoir, and an appropriate length.
> * ChemistryInitial – Does the same as IsotopeInitial for chemistry.

8. Event manager.r  
This function is used to maintain events and scenarios.
> * EventFlagger - This function parses through the ScenarioEvents dataframe and places a flag in the Met file for each event.
> * EventCompare – This function works with FindEvents. FindEvents finds the event date, and this function builds the correct dataset for that date. These datasets are then compiled in a list that is accessible during the C++ based model run.
> * FindEvents – Because we cannot step out from the C++ part of CHIMBLE to switch in new events, they have to be catered for prior to the model run. This function builds a list with each event stored in it (e.g. the list may contain a couple of Meteorology datasets and a few different grid files). By storing them in a list a priori, the C++ routines can access them during the model run.  

9. Groundwater Module Initialisation.r  
The groundwater module preps all the grids required for the groundwater module. Most of this module is setup as code that runs once when called and is not included in the functions. Many of these modules are duplicated in the groundwater C++ code.
> * func.Lakedepths – This function is run as a check to make sure lakes can't go below their minimum depth. 
> * func.GWrecharge – This function is used to convert recharge values from the catchment soil (which is part of the 1D  lake model) to recharge across the entire groundwater area (which is a 2D finite difference model).
> * func.GWETgrid – This does the same as func.GWrecharge but for evapotranspiration.
> * func.class – Fills out the Classgrid matrix with numeric codes defining catchments, lakes and area outdside of the lake catchments. The classes assigned are dependant upon the lake depths. 
> * func.Lakeconductance – Defines lake floor conductance based on LakeKgrid (hydraulic conductivity) and lake sediment thickness.
> * func.Lakeflow – Runs the groundwater module.

10. Groundwater Placeholder.r  
This module is used to create empty matrixes for the various grids required for the groundwater module. This means that even though the grids aren't used in the C++ model run (when the groundwater module is inactive), they can still be called in the c++ arguments. This simplifies the C++ coding.

11. Hydrology functions.r  
These functions are generally legacy functions. Many originated from the work of 'Steinman, B. A., Rosenmeier, M. F., Abbott, M. B., & Bain, D. J. (2010). The isotopic and hydrologic response of small, closed-basin lakes to climate forcing from predictive models: Application to paleoclimate studies in the upper Columbia River basin. Limnology and Oceanography, 55(6), 2231–2245.'. Most have been superseded by C++ functions. 

> * func.CAe – Calculates the lake catchment area based on the lake depth
> * func.Fsm – Calculates the rate of snowmelt as a function of air temp.
> * func.Fgw – Calculates groundwater flux based on parameterised groundwater flux in the Meteorology file.
> * func.Soil – Partitions infiltration and evapotranspiration for the soil layers. Used to determine recharge to the groundwater system or the inflow reservoir (RESin).
> * func.Evap – Calculates evapotranspiration from the soil layers.
> * func.Fr – Calculates rainfall over the catchment. (Air temp > 0ºC)
> * func.Fsf – Calculates snowfall over the catchment. (Air temp < 0ºC)
> * func.Fin – Calculates flow from the inflow reservoir (RESin) into the lake.
> * func.SVC – Calculates the volume of the epilimnion based on the stratification depth.
> * #func.Fslm – No longer used. Functionality now incorporated in func.Fdlm.
> * func.Fdlm – Uses the SVC volume from func.SVC to calculate the flux between the hypolimnion and epilimnion due to changes in the stratification depth.
> * func.Fsos – Calculates outseepage from the epilimnion
> * func.Fdos – Calculates outseepage from the hypolimnion
> * func.E – Calculates evaporation rate based on the simplified Penman equations from 'Valiantzas, J. D. (2006). Simplified versions for the Penman evaporation equation using routine weather data. Journal of Hydrology, 331(3), 690-702.'
> * func.PET – As for func.E, but for PET.
> * func.Fp – Calculates precipitation over the lake. 
> * func.KcLake – This function sets a seasonal variable Kc, based on month, with a slight offset to account for the lag in average lake and air temperatures. 
> * func.Fe – Calculates evaporation flux from the lake.
12. Hypsographic Calcs.r  
This routine calculates various lake morphological features based on either line segments or loess smoothing of the hypsographic curves and the lake volume.
> * func.Lakearea – Calculates surface area based on lake volume.
> * func.Lakedepth – Calculates lake depth based on lake volume.
> * func.Lakevolume – Calculates volume based on lake depth.
> * ShowHypsoCurves – Plots the hypsographic curve and the fitting method.

13. Isotope functions.r  
These functions are also superseded by the C++ functions.
> * func.dE – Calculates the isotopic composition of evaporative flux from the lake, based on the Craig and Gordon model. It uses the same method as in Steinman 2010.
> * func.df – Switches between 18O and 2H so that we can minimise code duplication. Used in the calculation to estimate the isotopic composition of atmospheric vapour.

14. Lake Sediment Estimator.R  
This routine is intended to establish the lake sediment thickness based on the maximum height, and the maximum thickness and an exponent to bias lake sediment thickness from a linear trend to a bottom bias. At maximum height the thickness will be 0, increasing to the maximum thickness at the lowest lake depth. It requires the catchment number, the max lake height, and the maximum sediment depth. In addition, an exponent term is used to vary the degree of change of the sediment thickness, with a higher exponent biasing the lake sediment towards the bottom of the lake. 

15. Lake temperature validation.r
> * func.Toff – This function limits the lake temperature to a minimum of 4ºC, regardless of the air temperature. Lake surface temperature and air temperature are usually linearly correlated. However, CHIMBLE can't (yet) deal with lake surface freezing. 

16. Load historical data.r  
This script checks if a particular historical dataset is expected (set in preferences), and then loads that file into a dataframe.

17. MapPlotter.r  
This is a plotting routine that is designed the plot the grids used, mostly for the groundwater module, on a map. 
> * func.rotatemat – transforms each grid file into the expected format.
> * func.plan – Plots the grid. Has user definable max and min heights. 

18. MassBal Checks.r  
MassBal Checks simply sums up the hydrologic and isotopic fluxes in and out of the system and checks that there are no unexplained losses or gains.
> * Func.LakeOnlyMassBalCheck – A basic hydrologic and isotopic mass balance that is used when the lake only model is run.
> * Func.GWLakeMassBalCheck – An expanded hydrologic and isotopic mass balance that is used when the lake and groundwater model is run.

19. Output datasets.r
A small function that outputs the Meteorological, Lake, Clean (a cleaned simplified dataset for easy analysis), Isotopes, Chemistry and Flux datasets to CSV files.
> * Output - Outputs CSV files

20. Plotting routines.r
Various plotting routines
> * LoadGraphs - Plots basic graphs: hydrology and lake temps, based on which lake models have been run and which historical datasets are available.
> * HistPlots - Plots model vs historical graphs for temps, isotopes and chemistry, based on which lake models have been run and which historical datasets are available.
> * SyncDates - Identifies records that match the first day of each month to simplify the plotted data.
> * LoadBasicGraphs - Used by LoadGraphs to plot a range of hydrological graphs: lake levels, modelled isotopic results, etc.
> * Calcheck - Compares modelled vs historical data for lake levels.
> * HistoricalModelPrep - Identifies synchronous records in the modelled and historical data (date matching) and adds the modelled lake water levels values to the lake levels historical data matrix for comparison.
> * Histplot - Plots modelled vs historical lake levels
> * HistoricalTempsPrep - Same as HistoricalModelPrep but for temps
> * Tempsplot - Plots modelled vs historical lake temps
> * HistoricalChemPrep - Same as HistoricalModelPrep but for chemistry
> * HistChemplot - Plots modelled vs historical lake chemistry
> * HistoricalIsoPrep - Same as HistoricalModelPrep but for isotopes
> * HistIsoplot - Plots modelled vs historical lake isotopes
> * profplot(columnoffset, rowoffset) - Plots long section profiles of the groundwater water table and lake water level against topography. 
> * func.rotatemat - Preps the groundwater matrixes for display with func.profplan
> * func.profplan(gridname) - Generates a map view with shaded contours for groundwater or topo matrixes.

21. Read timeseries.r
A small module that converts the meteorological data into a matrix suitable for the model run. If stratification, or groundwater inflow/outflow is parameterised instead of modelled, then it includes those parameterisations in the meteorological matrix. 

22. RMSE Estimates.r
23. Salinity_prep.r
24. Stratification Initialisation.r
25. Stratification Smoother.r



