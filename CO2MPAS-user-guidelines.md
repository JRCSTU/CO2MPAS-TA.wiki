![](https://github.com/VictorValverde/CO2MPASreporting/blob/master/compas2.jpg)
***

### This page contains user guidelines intended for first users of CO<sub>2</sub>MPAS. It contains the explanations and definitions required to understand how to use the model, understand its needs, and analyse its outputs. These guidelines are particularly written for users without specific IT knowledge.   
  
### Furthermore, the document contains a [glossary](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#12-glossary-of-terms-used-in-co2mpas) with the definitions of the variables used in CO<sub>2</sub>MPAS.    

***

## Outline of the user guidelines
  
[1. Aim of the CO<sub>2</sub>MPAS model.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#1-aim-of-the-co2mpas-model)     
[2. Downloading and installing the software.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#2-downloading-and-installing-the-software)   
[3. My first CO<sub>2</sub>MPAS run.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#3-my-first-co2mpas-run)     
[4. Exploring the output of the model.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#4-exploring-the-output-of-the-model)   
  1. The summary file.  
  2. The complete output file.  
  
[5.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#5-introducing-a-new-vehicle) Introducing a new vehicle.  
  1. Creating an empty input file.  
  2. Filling in the template.  
     1. Inputs tab.  
     2. Vehicle signals: the time series.  
     3. Gearbox ratios and velocity speed ratios.  
     4. T1 map.  
   
[6.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#6-co2mpas-execution-options) CO<sub>2</sub>MPAS execution options.    
  1. Getting only the summary file.  
  2. The schema. What it is and how to by-pass it.    
  3. The CO<sub>2</sub>MPAS cache. What is it and how to avoid it.  
  4. The workflow. How to print and explore it.    
  5. Crafting a personalised output file.    
  6. Getting additional information regarding the CO<sub>2</sub>MPAS run.   
     
[7.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#7-untangling-co2mpas-error-messages) Untangling CO<sub>2</sub>MPAS error messages.  
8. Aligning time series, the datasync tool.  
9. Updating CO<sub>2</sub>MPAS.  
10. Reporting bugs/errors, asking questions to the CO<sub>2</sub>MPAS-Team.  
[11. How to assess CO<sub>2</sub>MPAS results.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#11-how-to-assess-co2mpas-results)  
[12. Glossary of terms used in CO<sub>2</sub>MPAS.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#12-glossary-of-terms-used-in-co2mpas)   

***

## 1. Aim of the CO<sub>2</sub>MPAS model.    
CO<sub>2</sub>MPAS is a CO<sub>2</sub> and fuel consumption simulator for light-duty vehicles (cars and vans), specifically developed to back-translate CO<sub>2</sub> emissions [gCO<sub>2</sub>/km] from WLTP cycles into NEDC ones, according to the EU legislation.  
  
Essentially, the CO<sub>2</sub>MPAS model reads data measured during a WLTP test of a given vehicle and predicts the CO<sub>2</sub> emission value that this same vehicle would have on a NEDC test.   
  
## 2. Downloading and installing the software.  
CO<sub>2</sub>MPAS is fully developed in the [Python](https://en.wikipedia.org/wiki/Python_%28programming_language%29) programming language which is a "platform independent software" meaning that it can run on Microsoft Windows, Linux and Mac OS X computers. The CO<sub>2</sub>MPAS-Team has crafted an installation file (called _All-in-One_) that contains all the utilities needed to run CO<sub>2</sub>MPAS in computers running Windows or Mac OS. To download CO<sub>2</sub>MPAS an install it in your computer follow the following steps. Linux users with a Python-3 installation with all scientific packages updated to their latest versions, can install the CO<sub>2</sub>MPAS package through the command console (_pip install co2mpas_).   
     
* Download the _All-in-One_ from this [link](https://files.co2mpas.io/LATEST/co2mpas_ALLINONE-64bit-v1.3.0.7z). Note that it is a compressed file weighting 423 MB file.  
* Uncompress the _All-in-One_ file that has a .7z extension with the 7-zip software. This software is similar to winzip and winrar but unlike those 7-zip avoids out-of-memory errors when expanding long directories. 7-zip software can be downloaded for free from [here](http://portableapps.com/apps/utilities/7-zip_portable).   
![](https://co2mpas.io/_images/Co2mpasALLINONE-Extract.gif)    
* Double-click on the INSTALL.bat file which will add CO<sub>2</sub>MPAS in the Windows Start-Menu.  
* It is possible now to use CO<sub>2</sub>MPAS utilities from the Windows Start-Menu.  
![](https://github.com/VictorValverde/CO2MPASreporting/blob/master/win-co2mpas.png)
   
## 3. My first CO<sub>2</sub>MPAS run.        
## 4. Exploring the output of the model.  
## 5. Introducing a new vehicle.  
By default, CO<sub>2</sub>MPAS model makes use of the theoretical WLTP and NEDC cycles. It is possible however overwrite the theoretical cycles with driven ones by using the ad-hoc tabs in the CO<sub>2</sub>MPAS input file.   
  
The prediction.WLTP tab can be fed with times, velocities and gearshifting as measured during the WLTP test.  
  
The prediction.NEDC tab can be fed with times, velocities and gearshifting as measured during the NEDC test. This is a utility that can be used to run capped NEDC cycles, NEDC cycles that use a particular gearshifting (starting from 2nd gear) or for class 2 NEDC cycles.  
## 6. CO<sub>2</sub>MPAS execution options.    
## 7. Untangling CO<sub>2</sub>MPAS error messages.  
## 8. Aligning time series, the datasync tool.  
## 9. Updating CO<sub>2</sub>MPAS.  
## 10. Reporting bugs/errors, asking questions to the CO<sub>2</sub>MPAS-Team.  
## 11. How to assess CO<sub>2</sub>MPAS results
## 12. Glossary of terms used in CO<sub>2</sub>MPAS.  
* NEDC
* WLTP
* engine_idle_fuel_consumption
* fuel_type
* engine_fuel_lower_heating_value
* fuel_carbon_content
* engine_capacity
* engine_stroke
* engine_max_power
* engine_max_speed_at_max_power
* engine_max_speed
* engine_max_torque
* idle_engine_speed_median
* engine_idle_fuel_consumption
* final_drive_ratio
* r_dynamic
* gear_box_type
* start_stop_activation_time
* alternator_nominal_voltage
* battery_capacity
* initial_state_of_charge NEDC
* initial_temperature NEDC
* initial_state_of_charge WLTP-H
* initial_temperature WLTP-H
* initial_state_of_charge WLTP-L
* initial_temperature WLTP-L
* alternator_efficiency
* velocity_speed_ratios
* co2_params
* gear_box_ratios
* full_load_speeds
* full_load_torques
* full_load_powers
* vehicle_mass
* f0
* f1
* f2
* target co2_emission_low WLTP
* target co2_emission_medium WLTP
* target co2_emission_high WLTP
* target co2_emission_extra_high WLTP
* target co2_emission_UDC NEDC
* target co2_emission_EUDC NEDC
* target co2_emission_value NEDC
* n_dyno_axes NEDC
* n_wheel_drive NEDC
* engine_is_turbo
* has_start_stop
* has_energy_recuperation
* engine_has_variable_valve_actuation
* has_thermal_management
* engine_has_direct_injection
* has_lean_burn
* engine_has_cylinder_deactivation
* has_exhausted_gas_recirculation
* has_particle_filter
* has_selective_catalytic_reduction 
* has_nox_storage_catalyst
* has_torque_converter
