CHIMBLE is a holistic lake model. It is designed for palaeoclimate research, but is also likely to be useful for other lake research.

A key focus in the development of CHIMBLE is the use of additional modelling routines to minimise the requirements for input data that is problematic, especially across long time frames, and for lake conditions outside of the range of observations. For example, CHIMBLE includes a complete groundwater module. This is intended to move the parameters required from groundwater fluxes (which are difficult to determine), to hydrogeological parameters such as hydraulic conductivity and storativity. 

CHIMBLE runs in R, and uses the RCPP package. The interface aspects of CHIMBLE (e.g. plotting, input, statistical assessments, etc) are mostly R code, whereas the main loops are programmed in C++. 

CHIMBLE is built around a mass balance routine, coupled to:
* A finite difference based, single layer, groundwater module, 
* A multi-layer energy balance based on Hostetler 1990 (updated by Dee 2018),
* A dual layer soil system,
* A complete chemistry mass balance, which couples lake water chemistry to water activity (for evaporation and isotopic fractionation),
* A complete 18O and 2H mass balance with evaporative isotopic fractionation as per the Craig and Gordon model (1965), and including atmospheric feedback.

In addition, CHIMBLE includes:
* Scenarios, so that you can apply custom parameters without changing a default set of parameters.
* Likewise, "Events" allow the user to apply specific modifications such as a shift in precipitation at a specific time.
* An automated parameter search routine that uses an algorithm based on evolutionary processes to attempt to identify multiple undetermined parameters for the best model fit. 