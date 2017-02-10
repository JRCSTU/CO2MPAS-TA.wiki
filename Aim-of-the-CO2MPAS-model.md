## 1. Aim of the CO<sub>2</sub>MPAS model.    
CO<sub>2</sub>MPAS is a backward-calculation longitudinal-dynamics CO<sub>2</sub> and fuel-consumption simulator for light-duty M1 & N1 vehicles (cars and vans), specially crafted to calculate CO<sub>2</sub> emissions of a vehicle over the NEDC test by using the results of an official WLTP test, according to the [EU legislation](http://ec.europa.eu/transparency/regcomitology/index.cfm?do=search.documentdetail&dos_id=0&ds_id=45835&version=2).  
  
**The CO<sub>2</sub>MPAS model uses as input data measured during a WLTP test of a given vehicle and predicts the CO<sub>2</sub> emission value that the same vehicle would have on a NEDC test.**   
  
Two main scenarios are foreseen in the use of CO<sub>2</sub>MPAS:
- **WLTP interpolation family**: users provide road loads, mass, WLTP bag results and time series for both WLTP-H and WLTP-L, and road loads, masses, and NEDC declared CO<sub>2</sub> for both NEDC-H and NEDC-L. In this case, CO<sub>2</sub>MPAS predicts NEDC-H based on WLTP-H and NEDC-L based on WLTP-L test, respectively.
- **Individual vehicle use**: users provide road loads, masses, WLTP bag results and time series for WLTP-H, and road loads, mass, and NEDC declared CO<sub>2</sub> for NEDC-H. In this case, CO<sub>2</sub>MPAS predicts NEDC-H based on WLTP-H. 
  
Please be aware of the existing [known limitations](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-known-limitations) of the model.

[Back to the Index of the user guidelines](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#index-of-the-user-guidelines)