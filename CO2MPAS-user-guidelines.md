![](https://github.com/VictorValverde/CO2MPASreporting/blob/master/compas2.jpg)
***

### This page contains user guidelines intended for first users of CO<sub>2</sub>MPAS. It contains the explanations and definitions required to understand how to use the model, understand its needs, and analyse its outputs. These guidelines are particularly written for users without specific IT knowledge.   
  
### Furthermore, the document contains a [glossary](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#12-glossary-of-terms-used-in-co2mpas) with the definitions of the variables used in CO<sub>2</sub>MPAS.    

***

## Outline of the user guidelines
  
[1. Aim of the CO<sub>2</sub>MPAS model.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#1-aim-of-the-co2mpas-model)     
[2. Downloading and installing the software.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#2-downloading-and-installing-the-software)   
[3. My first CO<sub>2</sub>MPAS run.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#3-my-first-co2mpas-run)     
  1. Getting the demo files.  
  2. Running the CO<sub>2</sub>MPAS model.
  
[4. Exploring the output of the model.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#4-exploring-the-output-of-the-model)   
  1. The output file.  
  2. The summary file.  
  3. The declaration file.  
    
[5. Introducing a new vehicle.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#5-introducing-a-new-vehicle)   
  1. Creating an empty input file.  
  2. Filling in the template.  
     1. Inputs tab.  
     2. Vehicle signals: the time series.  
     3. Gearbox ratios and velocity speed ratios.  
     4. T1 map.  
   
[6. CO<sub>2</sub>MPAS execution options.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#6-co2mpas-execution-options)     
  1. Getting only the summary file.  
  2. The schema. What it is and how to by-pass it.    
  3. The CO<sub>2</sub>MPAS cache. What is it and how to avoid it.  
  4. The workflow. How to print and explore it.    
  5. Crafting a personalised output file.    
  6. Getting additional information regarding the CO<sub>2</sub>MPAS run.   
     
[7. Untangling CO<sub>2</sub>MPAS error messages.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#7-untangling-co2mpas-error-messages)   
[8. Aligning time series, the datasync tool.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#8-aligning-time-series-the-datasync-tool)  
[9. Updating CO<sub>2</sub>MPAS.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#9-updating-co2mpas)  
[10. Reporting bugs/errors, asking questions to the CO<sub>2</sub>MPAS-Team.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#10-reporting-bugserrors-asking-questions-to-the-co2mpas-team)  
[11. How to assess CO<sub>2</sub>MPAS results.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#11-how-to-assess-co2mpas-results)  
[12. Glossary of terms used in CO<sub>2</sub>MPAS.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#12-glossary-of-terms-used-in-co2mpas)   

***

## 1. Aim of the CO<sub>2</sub>MPAS model.    
CO<sub>2</sub>MPAS is a CO<sub>2</sub> simulator for light-duty vehicles (cars and vans), specifically developed to back-translate CO<sub>2</sub> emissions [gCO<sub>2</sub>/km] from WLTP cycles into NEDC ones, according to the EU legislation.  
  
Essentially, the CO<sub>2</sub>MPAS model reads data measured during a WLTP test of a given vehicle and predicts the CO<sub>2</sub> emission value that this same vehicle would have on a NEDC test.   
  
## 2. Downloading and installing the software.  
CO<sub>2</sub>MPAS is fully developed in the [Python](https://en.wikipedia.org/wiki/Python_%28programming_language%29) programming language. The CO<sub>2</sub>MPAS _All-in-One_ is a utility developed by the CO<sub>2</sub>MPAS-Team to provide users a fully functional Python environment to be able to run the CO<sub>2</sub>MPAS tool. It is important to be aware that CO<sub>2</sub>MPAS results depend on the version of the Python libraries installed in the computer. Therefore slightly different CO<sub>2</sub> predictions may ocurr for different combinations of Python libraries. The _All-in-One_ contains all the Python libraries (updated to their last version at the time of the release) needed to run CO<sub>2</sub>MPAS in computers running Windows or Mac OS. For type-approval declaration purposes it is mandatory to run CO<sub>2</sub>MPAS through the _All-in-One_ utility since this is the only way to guarantee that the CO<sub>2</sub>MPAS results are reproducible (same result when run in different computers) and replicable (same result for different runs in the same computer).

To download CO<sub>2</sub>MPAS an install it in your computer follow the following steps. 
  
* Download the _All-in-One_ from this [link](https://files.co2mpas.io/LATEST/co2mpas_ALLINONE-64bit-v1.3.0.7z). Note that it is a compressed file weighting 423 MB file.  
* Uncompress the _All-in-One_ file that has a .7z extension with the 7-zip software. This software is similar to winzip and winrar but unlike those, 7-zip avoids out-of-memory errors when expanding long directories. 7-zip software can be downloaded for free from [here](http://portableapps.com/apps/utilities/7-zip_portable).   
![](https://co2mpas.io/_images/Co2mpasALLINONE-Extract.gif)    
* Double-click on the INSTALL.bat file which will add CO<sub>2</sub>MPAS in the Windows Start-Menu.  
* It is possible now to use CO<sub>2</sub>MPAS utilities from the Windows Start-Menu.  
       
Linux users with a Python-3 installation with the scientific Python libraries updated to the correspondent _All-in-One_ versions ([list of libraries](https://github.com/JRCSTU/CO2MPAS-TA/wiki/Python_libraries_version)), can install the CO<sub>2</sub>MPAS package through the command console (_pip install co2mpas_).   
   
## 3. My first CO<sub>2</sub>MPAS run.        
The CO<sub>2</sub>MPAS tool can be used either through a [Graphical User Interface](https://en.wikipedia.org/wiki/Graphical_user_interface) (GUI) or trough a [console](https://en.wikipedia.org/wiki/Command-line_interface).   
The GUI is designed to help users to easily run CO<sub>2</sub>MPAS with a few clicks. This section explains the steps needed to make a simple CO<sub>2</sub>MPAS run using the GUI.     
  
### 3.1 Getting  the demo files.  
The input to CO<sub>2</sub>MPAS is provided my means of a Microsoft Excel file. The CO<sub>2</sub>MPAS tool is accompanied by a set of demo files which are pre-populated Excel files contaning realistic but fictitious data of vehicles.      
In order to get the demo files click on the Windows Start-Menu --> All Programs --> CO2MPAS --> New CO2MPAS demos --> when the pop-up menu appears, select the folder that will contain the demo files --> The demo files (.xlsx) have been created in the designated folder.

![](https://github.com/VictorValverde/CO2MPASreporting/blob/master/CreateDemos.gif)

### 3.2 Running the CO<sub>2</sub>MPAS model.  
![](https://github.com/VictorValverde/CO2MPASreporting/blob/master/win-co2mpas.png) 	
Follow these steps to run CO<sub>2</sub>MPAS using the demo files as input:  
- click "Run CO2MPAS" from the Windows Start-Menu.  
- select the folder that contains the input files you want to run (the demos in this case). Note that all the Excel files contained in the folder will be run.   
- it is possible to set different CO<sub>2</sub>MPAS [running options](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#6-co2mpas-execution-options) from the pop-up menu. For the moment you can just click the "OK" button at the bottom and run CO<sub>2</sub>MPAS with the default running-options (NO out-template, overwrite-cache NO, force NO, only summary NO, plot-workflow NO, soft-validation NO).    
![](https://github.com/VictorValverde/CO2MPASreporting/blob/master/batchrunoptions.PNG)
- the outputs of the model are generated in the co2mpas_ALLINONE-64bit-vx.x.x folder.  
   
## 4. Exploring the output of the model.  
CO<sub>2</sub>MPAS produces by default 1 output file per each input file plus an additional summary file that contains a set of results from each input file. CO<sub>2</sub>MPAS is built in such a way that the nomenclature of the output and summar files is as follows: 
- output file: YYYYMMDD_HHMMSS-inputfilename.xlsx
- summary file: YYYYMMDD_HHMMSS-summary.xlsx
- declaration file: YYYYMMDD_HHMMSS-declaration.pdf

### 4.1 The output file

### 4.2 The summary file

### 4.3 The declaration file

## 5. Introducing a new vehicle.  
Here follows an overview of the contents of the CO2MPAS input file.  
- The ```Outline``` tab Welcome to the CO2MPAS declaration file.

All the inputs required to run simulations with the CO2MPAS model are provided through this file.
Tabs marked in red are required for the model to run in declaration mode.

The Inputs tab has to be necessarily filled in to run simulations. This tab contains information regarding the simulated vehicle: characteristics of the engine, fuel, gearbox, tyres, and battery; road loads; CO2 emission targets; drive modes; and further optional installed technologies. Compulsary cells are marked in yellow. Green cells are optional, and they are not used by the model. They are used for reporting purposes.

The NEDC-H and NEDC-L tabs are optional. These tabs are intended to be populated with the time series measured during the NEDC-H and NEDC-L tests, respectively: time, velocity, gear, engine speed, engine coolant temperature, engine load, engine power, alternator and battery currents, fuel consumption, CO2 emission. These time series are considered as targets by the model. Columns must have the same length.

The WLTP-H and WLTP-L tabs are intended to be populated with the time series measured during the WLTP-H and WLTP-L tests, respectively. The time series are used to calibrate the CO2MPAS model. At least one of the two tabs has to filled in to enable CO2MPAS model to run. The tabs contain the following time series: time, velocity, gear, engine speed, engine coolant temperature, engine load, engine power, alternator and battery currents. Optionally, the fuel consumption, CO2 emission. Columns must have the same length.

The WLTP-Precon tab is required. By providing velocity, alternator current, and battery current time series from a preconditioning WLTP cycle, the model identifies the initial state of the vehicle.  In case an input needed to calibrate the model is not provided, the model selects it from the preconditioning’s outputs. Columns must have the same length.

The prediction.WLTP is an optional tab. It aims at calculating reference Delta values (WLTP - NEDC emission values) according to WLTP velocity and gear shifting time series as calculated by specific tools. If the tab is left empty, the Delta values are calculated based on the theoretical WLTP velocities and gear shifts.

The model requires the ratio of each gear to run. The data have to be provided in the gear_box_ratios tab.

The T1_map tab is required. The T1 map (array of speed, torque, and power) of the tested vehicle has be provided here as a way to establish the full load curve.

By default, CO<sub>2</sub>MPAS model makes use of the theoretical WLTP and NEDC cycles. It is possible however overwrite the theoretical cycles with driven ones by using the ad-hoc tabs in the CO<sub>2</sub>MPAS input file.   
  
The prediction.WLTP tab can be fed with times, velocities and gearshifting as measured during the WLTP test.  
  
The prediction.NEDC tab can be fed with times, velocities and gearshifting as measured during the NEDC test. This is a utility that can be used to run capped NEDC cycles, NEDC cycles that use a particular gearshifting (starting from 2nd gear) or for class 2 NEDC cycles.  
## 6. CO<sub>2</sub>MPAS execution options.    

*     out-template: it is useful to store CO2MPAS outputs in a pre-populated Excel file whose path has to be indicated to either the GUI or the console.
*     plot-workflow: this flag opens the workflow-plot in a browser after the CO2MPAS run is finished. The plot is a tool useful to investigate how CO2MPAS works and it enables to access in an easy way to all the intermediate calculations that the model computes for a single run.
*     overwrite-cache: when CO2MPAS runs a file for the 1st time, it creates automatically a cache folder that enables faster simulations the next time the same file is run. This functionality was developed initially for internal validation of large number of input files on slightly different CO2MPAS versions. However, for normal CO2MPAS users, the recommendation is to over-write the cache each time the file is run to be sure that changes done in the input file are applied to the run. Therefore set it to yes in the GUI and use --overwrite-cache in the console.
*     soft-validation: CO2MPAS uses a schema to assess the quality of the input file. This schema checks for example not having negative battery capacity and it sets limits for some parameters (for example initial SOC). If you are confident with the input provided, the schema can be by-passed using the --soft-validation flag when launching a simulation i.e >> co2mpas batch input -O output --soft-validation
*     only-summary: used to get only the summary and not individual vehicle outputs. It is useful when running large number of vehicles to overload the computer with files that are not gonna be checked afterwards since the info of interest is already in the summary.
*     force: when used (or set to yes in the GUI) it makes CO2MPAS to overwrite existing files with the same name. Usually it is not needed since CO2MPAS outputs have the date and our of the simulation launch but it can be useful if it is used combined with out-template.
  
In a default CO2MPAS run from the console (co2mpas batch input_folder -O output_folder) all the flags are set no. Therefore to make the same run from the GUI set them all to n.

## 7. Untangling CO<sub>2</sub>MPAS error messages.  
## 8. Aligning time series, the datasync tool.  
## 9. Updating CO<sub>2</sub>MPAS.  
## 10. Reporting bugs/errors, asking questions to the CO<sub>2</sub>MPAS-Team.  
## 11. How to assess CO<sub>2</sub>MPAS results
This section provides instructions on CO<sub>2</sub>MPAS usage so that one can be confident that the tool is used as it is originally planed and with all its potential.  

- make sure that the version is the correct one and the code is coming from the original source.
- the CO2MPAS input file has _all the data and only the data_ required for its use.
- check that the installed libraries of python are the ones distributed with the All-in-One and not updates have been manually done.
- download your version of the official co2mpas and run the output file (it also works as an input).
- check that electric currents for alternator are: a. not greater than zero (with the exception of engine start events), b. zero (+-0.3A) when the engine is switched off
- check that all necessary input data have been provided as should. this covers also time series (velocity, engine rpm, engine load, alternator current, battery current etc)
- Check that no NEDC input data (time, velocity, gears) are provided without being necessary. Such data should be provided only in cases where the vehicle cannot perform the full NEDC (speed limiter) or in case alternative gearshiftings are allowed (eg starting directly from second gear).
- Check that the expected Start Stop function actually occurs at the same second or after the second that has been declared in the input (eg if declared 30sec first engine stop in the measurement data should occur at time>=30)
- In case of automatic vehicles check that predicted engine RPMs during UDC and EUDC plateaus are not lower than those actually measured. If lower than those actually measured repeat the simulation with the input variable ("fuel saving A/T strategy") set to 0 and compared which of the two RPM predictions returns the lowest error compared to the measured RPM signal.

## 12. Glossary of terms used in CO<sub>2</sub>MPAS.  
* NEDC: New European Driving Cycle
* WLTP: Worldwide harmonized Light vehicles Test Procedures
* engine_idle_fuel_consumption: Idle fuel consumption of the vehicle in warm conditions. What is the idling fuel consumption of the vehicle when velocity is 0, Start-stop system is disengaged, and battery SOC is at balance conditions?
* fuel_type: diesel, gasoline, LPG, NG or biomethane, ethanol(E85), biodiesel
* engine_fuel_lower_heating_value: Lower heating value of fuel used in the test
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
* alternator current: alternator current is considered negative when the current flows from the alternator to the electrical system of the vehicle.
* battery_capacity
* battey current: Battery current is assumed positive when charging the battery and negative when battery is depleted.  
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
* repeatability
* reproducibility: Note that differences in the output of CO2MPAS between 2 identical runs (same computer, same input file, same flags) may occur due to the rounding of decimals > 12th position.