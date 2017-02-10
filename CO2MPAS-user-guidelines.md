![](https://files.co2mpas.io/CO2MPAS-1.4.1/co2mpas-doc-1.4.1b0-1-g3491b1e/_images/CO2MPAS_banner.svg)
***

### This page contains user guidelines intended for first users of CO<sub>2</sub>MPAS. It contains the explanations and definitions required to understand how to use the model, understand its needs, and analyse its outputs. These guidelines are particularly written for users without specific IT knowledge. For a comprehensive explanation of the model refer to the [CO<sub>2</sub>MPAS site](https://co2mpas.io).   
  
### Furthermore, the document contains a [glossary](https://co2mpas.io/glossary.html) with the definitions of the variables used in CO<sub>2</sub>MPAS.    

***

## Index of the user guidelines
  
[1. Aim of the CO<sub>2</sub>MPAS model.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/1.-Aim-of-the-CO2MPAS-model.)     
[2. Downloading and installing the software.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/2.-Downloading-and-installing-the-software.)   
[3. My first CO<sub>2</sub>MPAS run.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/3.-My-first-CO2MPAS-run.)     
  1. [Getting the demo files](https://github.com/JRCSTU/CO2MPAS-TA/wiki/3.-My-first-CO2MPAS-run.#31-getting--the-demo-files).  
  2. [CO<sub>2</sub>MPAS running modes: type approval and engineering](https://github.com/JRCSTU/CO2MPAS-TA/wiki/3.-My-first-CO2MPAS-run.#32-co2mpas-running-modes-type-approval-and-engineering).  
  3. [Running the CO<sub>2</sub>MPAS model](https://github.com/JRCSTU/CO2MPAS-TA/wiki/3.-My-first-CO2MPAS-run.#33-running-the-co2mpas-model).
  
[4. Exploring the output of the model.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/4.-Exploring-the-output-of-the-model.)   
  1. [The output file](https://github.com/JRCSTU/CO2MPAS-TA/wiki/4.-Exploring-the-output-of-the-model.#41-the-output-file).  
  2. [The batch summary file](https://github.com/JRCSTU/CO2MPAS-TA/wiki/4.-Exploring-the-output-of-the-model.#42-the-batch-summary-file).  
    
[5. Introducing a new vehicle.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#5-introducing-a-new-vehicle)   
  1. Creating an empty input file.  
  2. Filling in the template.  
     1. Inputs tab.  
     2. Vehicle signals: the time series.  
     3. Active cylinder rations.   
     4. Gearbox ratios.  
     5. T1 map.  
     6. Technologies

[6. CO<sub>2</sub>MPAS model flags.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#6-co2mpas-model-flags)     
  1. Getting only the summary file.  
  2. The schema. What it is and how to by-pass it.    
  3. The workflow. How to print and explore it.    
  4. Crafting a personalised output file.    
  5. Getting additional information regarding the CO<sub>2</sub>MPAS run.        
  
[7. Aligning time series, the datasync tool.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#7-aligning-time-series-the-datasync-tool)  
[8. The DICE.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#8-the-dice)  
[9. Updating CO<sub>2</sub>MPAS.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#9-updating-co2mpas)  
[10. Reporting bugs/errors, asking questions to the CO<sub>2</sub>MPAS-Team.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#10-reporting-bugserrors-asking-questions-to-the-co2mpas-team)  
[11. How to assess CO<sub>2</sub>MPAS results.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#11-how-to-assessevaluate-co2mpas-results--accuracy)  
[12. Glossary of terms used in CO<sub>2</sub>MPAS.](https://co2mpas.io/glossary.html)   

***






## 5. Introducing a new vehicle.  
Here follows an overview of the contents of the CO<sub>2</sub>MPAS input file. The section provides information on the inputs that are expected to be filled in in the input file for CO<sub>2</sub>MPAS to work. Please, be sure to check the [glossary](https://co2mpas.io/glossary.html) for the definitions used in the input file.   
    
- The ```About``` tab Welcomes the user to the CO<sub>2</sub>MPAS declaration file and provides indications on how to fill the file.

All the inputs required to run simulations with the CO<sub>2</sub>MPAS model are provided through the input Excel file. Note that the tabs marked in **red** are required for the model to run in type approval mode. 

- The ```Inputs``` tab has to be necessarily filled in to run simulations. This tab contains information regarding the simulated vehicle: characteristics of the engine, fuel, gearbox, tyres, and battery; road loads; CO<sub>2</sub> emission declared; drive modes; and further optional installed technologies. All the yellow cells are compulsory. Note that from input file version *2.2.6*, the vehicle-family-id is a compulsory item that is automatically generated when filling in the items in cells ``C4`` to ``C8``. Some of the inputs have to be set by means of the dedicated drop-down menus.

- The ```NEDC-H``` and ```NEDC-L``` tabs are optional. These tabs are intended to be populated with the time series measured during the NEDC-H and NEDC-L tests, respectively in case that the theoretical NEDC cycle was not followed. Introduce time & velocity time-series, and/or gear, and/or bag phases. The provided time-series have to have the same length. If the NEDC gearshifting is provided it will override the default NEDC gearshifting. This is of use for vehicles with particular gearshifting as **vehicles starting from 2nd gear in NEDC**: _"If the maximum speed which can be attained in first gear is below 15 km/h, the second, third and fourth gears shall be used for the urban cycle (Part One) and the second, third, fourth and fifth gears for the extra-urban cycle (Part Two). The second, third and fourth gears may also be used for the urban cycle (Part One) and the second, third, fourth and fifth gears for the extra-urban cycle (Part Two) when the manufacturer's instructions recommend starting in second gear on level ground, or when first gear is therein defined as a gear reserved for cross-country driving, crawling or towing."_.      
For [**capped vehicles**](https://co2mpas.io/glossary.html#term-capped-cycles), the gearshifting and bag phases have to be provided together with the velocity profile in the respective columns.       
   
- The ```WLTP-H``` and ```WLTP-L```  tabs are intended to be populated with the time series measured during the WLTP-H and WLTP-L tests, respectively. The time series are used to calibrate the CO<sub>2</sub>MPAS model. At least one of the two tabs has to filled in to enable CO<sub>2</sub>MPAS model to run. The tabs contain the following time series: time, dyno velocity, obd velocity, engine speed, engine coolant temperature, engine load, alternator and battery currents. The _bag_phases_ column is to be filled only for non-standard WLTC such as for [**capped vehicles**](https://co2mpas.io/glossary.html#term-capped-cycles) and it used to properly calibrate the model. The columns must have the same length.

- The ```prediction.WLTP`` is an optional tab. It aims at calculating emission with specific velocity profile and/or bag phases and/or gearshifting pattern. If the tab is left empty, emissions are calculated based on the theoretical WLTP velocities and gear shifts. For capped vehicles, the WLTP bag_phases time series has to be provided in the appropiate column. The contents of this tab do not affect the NEDC prediction and thus the calculation of the CO<sub>2</sub>MPAS deviation.      

- The ```gear_box_ratios`` tab is compulsory. The model requires the ratio of each gear to run unless it is a vehicle with a CVT transmission. For vehicles with more than 1 final drive, the parameter _final drive ratio_ in the ``Inputs has to be left empty and the _final drive ratios_ array in the ``gear_box_ratios`` tab has to be filled in with the final drive applied to each gear.   
    
- The ```active_cylinder ratios``` is only required when the vehicle's engine is equipped with [cylinder deactivation](https://co2mpas.io/glossary.html#term-engine-has-cylinder-deactivation) technology. Set the ratios of deactivation of cylinders of the engine in this tab (i.e. a vehicle with 4 cylinders that deactivates 2 cylinders has a ratio of 0.5).     
    
- The ```T1_map tab``` is required. The T1 map (array of speed, and power) of the tested vehicle has to be provided as a way to establish the full load curve (the information regarding the max engine power, the engine max speed at max power, and the max torque is taken by CO<sub>2</sub>MPAS from this tab).     
    
#### Technologies:
Since *v1.4.1("Rally")*, it is possible to declare a series of **technologies** for the vehicle, though some are marked as "untested" due to the lack of sufficient experimental data for their validation: 
    
|                                        	| positive ignition   	| compression ignition   	|
|---------------------------------------:	|:---------:|:---------:|
|      *Variable Valve Actuation (VVA):* 	| Declare if present        	|     Not enabled     	|
|                           *Lean Burn:* 	| Declare if present       	|  Not relevant        	|
|               *Cylinder Deactivation:* 	| Declaration Optional in V1.4.X (not validated)        |Declaration Optional in V1.4.X (not validated)        |
|     *Exhaust Gas Re-circulation (EGR):* 	| Declaration Optional in V1.4.X (not validated) | Declare if present 	|
| *Selective Catalytic Reduction (SCR):* 	|    Not Enabled      	| Declaration Optional in V1.4.X (not validated)|
|          *Gearbox Thermal Management:* 	| Declaration Optional in V1.4.X (not validated) 	|Declaration Optional in V1.4.X (not validated)        |
  
## 6. CO<sub>2</sub>MPAS model flags.    
CO<sub>2</sub>MPAS has several model flags that modulate the execution behaviour of the model when run in **engineering mode**. In order to make use of the flags set them to TRUE (green color) in the Advanced section of the GUI or from within the Excel input file. Alternatively, it is possible to set them to True through the command console by using the following commands: ```co2mpas batch input -O output -D flag.engineering_mode=True -D flag.soft_validation=True -D flag.out_template=D:\my_pre-populated_files\file1.xlsx -D flag.plot_workflow=True -D flag.only_summary=True```   
  
This section provides a description of all the options available within CO<sub>2</sub>MPAS:  

*     ```-D flag.engineering_mode=True```: When enabled, the model uses of all available input data (not only the declaration inputs), and it is possible to override various model parameters.
Incompatible with DECLARATION mode (RUN TA button).  
* ```-D flag.out_template```: A filepath of a pre-populated Excel file to store CO<sub>2</sub>MPAS outputs in. The output of CO<sub>2</sub>MPAS will clone the given Excel file and will append the results to it.   
*     ```-D flag.plot_workflow=True```: this flag opens the workflow-plot in a browser after the CO<sub>2</sub>MPAS run is finished. The plot is a tool useful to investigate how CO<sub>2</sub>MPAS works and it enables to access in an easy way to all the intermediate calculations that the model computes for a single run.
*     ```-D flag.soft_validation=True```: CO<sub>2</sub>MPAS uses a schema to assess the quality of the input file. This schema checks for example not having negative battery capacity and it sets limits for some parameters (for example initial SOC). If you are confident with the input provided, the schema can be by-passed using the soft_validation flag.  
*     ```-D flag.only_summary=True```: used to get only the summary and not individual vehicle outputs. It is useful when running large number of vehicles to avoid overloading the computer with files that are not gonna be checked afterwards since the info of interest is already in the summary.
*     ```-D flag.run_plan=True```: When set to True, CO<sub>2</sub>MPAS is able to run a simulation plan. A simulation plan reads a normal input file with an additional tab named ``Plan``. CO<sub>2</sub>MPAS will produce NEDC CO<sub>2</sub> prediction for the original file and for variations of the input file included in the plan (for example setting several NEDC mass values). Check the provided demo file to get used to input a simulation plan in CO<sub>2</sub>MPAS.     
    
## 7. Aligning time series, the datasync tool.  
The CO<sub>2</sub>MPAS auto-calibrates based on the provided WLTP time series before predicting NEDC. The calibration of the model requires that the time series taken from the dyno and from the OBD are aligned. The time alignment of the time series is essential for an adequate functioning of the CO<sub>2</sub>MPAS model. The model might fail in case the time series are time-shifted and/or with different sampling rates. Even if a CO<sub>2</sub>MPAS run succeeds, the results may not be accurate enough if the signals are misaligned.  
  
As an aid tool for CO<sub>2</sub>MPAS, the datasync tool, available from the _Synchronize_ tab of the GUI, has been provided together with the main program to help synchronizing the time series. This command reads one or more tables from excel-files and synchronizes their columns. 

The necessary steps that the user needs to perform in order to synchronize time-series signals are the following:
- create a datasync template that will contain the reference theoretical speed profile.   
   
![](https://github.com/vinci1it2000/co2mpas/blob/534a80a2ca4cfc3d69a41b9db3653ef24b21bebd/doc/_static/Co2mpasALLINONE-Datasync_Template.gif)
   
- in the created file, the tab ``ref`` is now populated with times and velocities of theoretical speed profile. The second and third tabs (``dyno`` and ``obd``) need to be populated by the user. In ``dyno`` and ``obd`` tabs the user provides always times and velocities signals in order to synchronize other time-series signals from that time series.  
- after ``dyno’ tab and/or ``obd`` tabs are filled with inputs that need to be synchronized click on the _run sychronization_ button to synchronize and re-sample data.  
- the synchronized data will appear in the first ``ref`` tab. Copy the synchronized time-series to your input file and run CO<sub>2</sub>MPAS.        
    
![](https://github.com/vinci1it2000/co2mpas/blob/534a80a2ca4cfc3d69a41b9db3653ef24b21bebd/doc/_static/Co2mpasALLINONE-Datasync_Run.gif)  
   
## 8. The Dice
   
For each WLTP interpolation family following a completed test run of the CO<sub>2</sub>MPAS, the type approval authority or the designated technical service shall use the [relevant commands](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#steps-to-use-the-dice-from-the-command-console) in the correlation tool to send the signed dice report to a time-stamp-server and then to a functional mailbox in DG CLIMA. Prior to your first use of Dice, please send an e-mail to CO2MPAS@jrc.ec.europa.eu to appropriately configure your e-mail settings for the use of the sampling feature.

### Steps to use the Dice from the command console
- Make sure to properly fill in the input file (in particular, the [``vehicle_family_id``](https://co2mpas.io/glossary.html#term-vehicle-family-id) since all the sampling procedure will use this ID as identifier.   
- Run CO<sub>2</sub>MPAS in [Type Approval mode](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#type-approval-ta).      
- Once the simulation has finished and the output file is generated, open the CO<sub>2</sub>MPAS console by clicking the _"launch console"_ button. 
- By typing ``co2dice project ls`` it is possible to get information on the state of the workflow. If you have not configured your e-mail client you will be prompted the following message. Please, send an e-mail to the CO<sub>2</sub>MPAS-Team to start dicing.
```
co2dice project ls
2017-02-09 16:21:16,474: INFO:LsCmd:Listing all projects...
2017-02-09 16:21:17,038: INFO:traitlets:...failed opening repo 'D:\Apps\co2mpas_AIO-v1.5.4\CO2MPAS\.co2dice\repo',
  initializing a new repo 'D:\\Apps\\co2mpas_AIO-v1.5.4\\CO2MPAS\\.co2dice\\repo' instead...
The 'user_email' trait of a ProjectsDB instance must be a unicode string, but a value of None <class 'NoneType'> was specified.
```
If the e-mail config file is properly set when typing ``co2dice project ls``, a list of all dice projects (if any) in the repository will appear together with their status. The following capture shows an empty dice repository. If several Dice projects exist, the one marked with a * is the active Dice project. In order to change the active project type ``co2dice project open name-of-the-project``.    
  
![](https://github.com/VictorValverde/CO2MPASreporting/blob/SummaryMultipleVehicles/01_status_no_project.PNG)  
   
 - type ``co2dice project init vehicle_family_id`` to start working with the Dice on the file that has just been generated by CO<sub>2</sub>MPAS (eg ``co2dice project init IP-10-AAA-2017-1009`` that corresponds to demo-9). This action will generate a "folder" that will contain all the files needed to run the dice. Now, by typing ``co2dice project ls`` the project appears in the list and its state is ``empty``. 

![](https://github.com/VictorValverde/CO2MPASreporting/blob/SummaryMultipleVehicles/02_create_project.PNG)  

- type:

  ```
  co2dice project append  -i C:/MyInputfile.xlsx  -o C:/MyOutputfile.xlsx  C:/MySummaryfile.xlsx
  ```

  to add the Input, Output and Summary files from CO<sub>2</sub>MPAS into the DICE-project. 
  Now the state of the project is ``wltp_iof`` meaning that input and output file have been added to the project.

![](https://github.com/VictorValverde/CO2MPASreporting/blob/SummaryMultipleVehicles/03_append_documents.PNG)  

- type ``co2dice project report`` to generate the contents of the [Dice email](https://co2mpas.io/glossary.html#term-dice-email) that contains a [Hash](https://co2mpas.io/glossary.html#term-hash) coding the Input and Output file + the [Dice report](https://co2mpas.io/glossary.html#term-dice-report). You will be prompted with the generated report, and the state of the project is now ``tagged``

![](https://github.com/VictorValverde/CO2MPASreporting/blob/SummaryMultipleVehicles/04_reported.PNG)  

- type ``co2dice project tstamp`` to send the [Dice email](https://co2mpas.io/glossary.html#term-dice-email) to the time-stamp server. The [Dice email](https://co2mpas.io/glossary.html#term-dice-email) will be sent and the state of the project is ``mailed`` 

![](https://github.com/VictorValverde/CO2MPASreporting/blob/SummaryMultipleVehicles/05_mailed.PNG)  

- After 10-15 minutes you will receive in your provided e-mail address the [dice stamp](https://co2mpas.io/glossary.html#term-dice-stamp) that has to be decoded by typing in the console ``co2dice project tparse``. Copy the e-mail received (from ``-----BEGIN PGP SIGNED MESSAGE-----`` to the end) and paste it in the console by pressing `[Shift+INSERT]`, and send the *end-stream* character after a new-line, that is to say: press `[Enter], [Ctrl+Z], [Enter]`, in a row. The dice stamp will be decoded showing at the end of the message the random sampling number [0 to 99], and the OK/SAMPLE decision-flag. In the case of the example, it is an OK code, and the state of the project become ``nosample``.

![](https://github.com/VictorValverde/CO2MPASreporting/blob/SummaryMultipleVehicles/06_diced.PNG)  
       
- Finally, type ``codice project export project_number`` for example(``codice project export IP-10-AAA-2017-1009``) in order to store (in a compressed .zip file) all the files used un the Dice workflow (ie, the input file to CO2MPAS, the CO2MPAS-TA output file, and the Dice decision). This file has to be sent to the Type Approval authority that will keep it as part of the TA of the vehicle.     

### Dice scenarios   
A time-stamped reply shall be sent in return including a randomly generated integer number in the range 0 to 99 which is automatically tranlated into the [dice decision](https://co2mpas.io/glossary.html#term-dice-decision-flag). Where the number is in the range of 90 to 99 (**SAMPLE**) the vehicle shall be selected for one physical NEDC measurement taking into account the precisions specified in section 3.3. of Annexes to the correlation regulation.
The test results shall be documented in accordance with Annex VIII to Directive 2007/46/EC. 
With random number four scenarios are possible.	
- Scenario 1: In the case that for both vehicles H and L the CO<sub>2</sub>MPAS deviation did not exceed 4 percent and for both vehicles (L and H) the manufacturer declared value is accepted, the vehicle configuration selected for physical measurement shall be the vehicle L, if the random number is in the range from 90 to 94, and vehicle H, if the random number is in the range from 95 to 99.
- Scenario 2: For one vehicle configuration CO<sub>2</sub>MPAS deviation did exceed 4 percent and that vehicle is physically tested. For another configuration CO<sub>2</sub>MPAS deviation did not exceed 4 percent and for that vehicle the manufacturer declared value is accepted. If the random number received is in the range from 90 to 99 physical measurement should be performed for the vehicle configuration where declared value is accepted and where CO<sub>2</sub>MPAS deviation did not exceed 4 percent.
- Scenario 3: For one vehicle configuration CO<sub>2</sub>MPAS deviation did exceed 4 percent but the vehicle is not physically tested and CO<sub>2</sub>MPAS result is accepted. For another configuration CO<sub>2</sub>MPAS deviation did not exceed 4 percent and for that vehicle the manufacturer declared value is accepted. If the random number received is in the range from 90 to 94 vehicle L shall be tested and if the random number received is in the range from 95 to 99 vehicle H shall be tested.
- Scenario 4: If the CO<sub>2</sub>MPAS deviation did exceed 4 percent for both vehicle configurations (vehicle H and L) and both vehicles are physically tested, the reply from the time-stamped server in terms of generated random number should be ignored.
       
## 9. Updating CO<sub>2</sub>MPAS.  
The CO<sub>2</sub>MPAS tool is subject to future updates which aim to improve its capabilities and/or correct bugs detected in the code. In the case that an update of CO<sub>2</sub>MPAS is available there are 2 possible scenarios:
- That CO<sub>2</sub>MPAS is released **with** a new version of the _All-in-One_. In this case, delete the old _All-in-One_ folder from your computer, delete the CO2MPAS shortcut from the Windows Start-Menu, and proceed to a new installation of the updated _All-in-One_ described in [Section 2.](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#2-downloading-and-installing-the-software)  
  
![](https://github.com/VictorValverde/CO2MPASreporting/blob/co2mpas/delete.png)  
  
- That CO<sub>2</sub>MPAS is released **without** a new version of the All-in-One. In this case, it is possible to update the version of the model following these steps: i) From the Windows Start-Menu launch the CO2MPAS console, ii) Uninstall the software by typying ``pip uninstall co2mpas`` and typing ``y``when the tool asks for confirmation, iii) Install the new CO<sub>2</sub>MPAS version by typing ``pip install co2mpas``  
  
![](https://github.com/VictorValverde/CO2MPASreporting/blob/co2mpas/updateCO2MPAS2.gif)
  
## 10. Reporting bugs/errors, asking questions to the CO<sub>2</sub>MPAS-Team.  
It is possible to contact the CO<sub>2</sub>MPAS-Team to notify bugs/errors in the software or to ask guidance regarging the use of the tool. To raise issues to the development team that could be beneficial for other users to check, you can create an issue in the Github page of CO<sub>2</sub>MPAS. Give as much information as possible regarding the problem faced and, if possible, provide files to the CO<sub>2</sub>MPAS-Team to be able to replicate the problem. Visit https://github.com/JRCSTU/CO2MPAS-TA/issues and creae a new issue. An automatic notification will be sent to the developers and you will receive notifications when an answer is provided. Make sure that your question has not yet been asked before by using the search box.  
  
![](https://github.com/VictorValverde/CO2MPASreporting/blob/co2mpas/newissueinGH.gif)
  
Alternatively, you can send an e-mail to the CO<sub>2</sub>MPAS functional mailbox: [CO2MPAS@jrc.ec.europa.eu](mailto:CO2MPAS@jrc.ec.europa.eu)  

## 11. How to assess/evaluate CO<sub>2</sub>MPAS results & accuracy
This section provides instructions on CO<sub>2</sub>MPAS usage so that one can be confident that the tool is used as it is originally planed and with all its potential. 

- Make sure that the versions of CO<sub>2</sub>MPAS tool and input file are the most recent ones and that the code is coming from the original [source](hhttps://github.com/JRCSTU/CO2MPAS-TA/releases/download/v1.5.2/co2mpas_AIO-v1.5.2.7z).

- Check that the [installed libraries of python](https://github.com/JRCSTU/CO2MPAS-TA/wiki/Python_libraries_version) are the ones distributed with the All-in-One and not updates have been manually done. In order to get a list of the installed libraries and their versions in your Python environment, open a console (Windows Start Menu --> CO2MPAS --> open bash console) and type ``pip ls > libraries.txt``. This command will create a text file containing all the Python installed libraries and versions.

- The CO<sub>2</sub>MPAS input file has _[only the data](https://github.com/JRCSTU/CO2MPAS-TA/wiki/TA_compulsory_inputs)_ required for its use.

- Check that all necessary input data have been provided as should. This covers also time series (velocity, engine rpm, engine load, alternator current, battery current, etc.). The CO<sub>2</sub>MPAS output report provides indications on the  behaviour of the model and potential issues with the input data.

- **All input time series must originate from the same measurement (or simulation)**. Mixing time series between different measurements (eg RPMs from test A with engine temperatures from test B) will most likely lead to failures in the calibration of certain submodels and eventually to inaccurate results. CO<sub>2</sub>MPAS calibration is based on a series of methods that correlate the instantaneous performance of different modules. **Mixing up of input from different sources should be strictly avoided in case of official (Type Approval related) runs**.

- Check that all necessary time series input data are properly aligned (OBD data against dyno data and data measured by other data-loggers). Misalignments of more than 1 second are known to produce inaccuracies particularly in the case of vehicles with automatic transmissions.

- **WLTP test masses in CO<sub>2</sub>MPAS input file (```vehicle_mass WLTP-H``` and ```vehicle_mass WLTP-L```) correspond to the masses applied on dyno during the test and not to the WLTP theoretical ones.** For NEDC vehicle inertia (eg. ```vehicle_mass NEDC-H```) the corresponding inertia class should be used as input.

- Engine idle fuel consumption cannot be 0 even for vehicles equipped with Start/Stop technology. The idle engine fuel consumption corresponds to the idle fuel consumption of the vehicle (engine coupled with clutch/torque converter and gearbox) at warm conditions (eg. after one WLTP cycle) when the battery state of charge is at balance conditions and the engine start-stop function is disactivated. [Check](https://co2mpas.io/glossary.html#term-engine-idle-fuel-consumption) a tip on how to measure this parameter in the lab.      

- Check that the electric currents of the **alternator** are: 
      a. not greater than zero (with the exception of engine start events), 
      b. zero (+-0.3A) when the engine is switched off
      c. aligned approprately with the rest of the signals (eg. current is zeroed at the second an engine stop event takes place)

- Check that no **NEDC** input data (time, velocity, gears) are provided without being necessary. Such data should be provided only in cases where the vehicle cannot perform the full official NEDC (speed limiter) or in case alternative gearshiftings are allowed (eg starting directly from second gear). 

- Check that the first Start Stop event during WLTP occurs as expected. For example if the Start Stop activation time is set to 50sec in the input file and in WLTP the engine is still switched on during idling phases after 50sec, this will most likely cause errors in the calibration of the model.

- In case of automatic vehicles check that predicted engine RPMs during UDC and EUDC plateaus are not lower than those actually measured. If lower than those actually measured repeat the simulation with the input variable ("fuel saving A/T strategy") set to 0 and compare which of the two RPM predictions returns the lowest error (as reported in the dice report) compared to the measured RPM signal.

- A series of [technology options](https://github.com/JRCSTU/CO2MPAS-TA/wiki/CO2MPAS-user-guidelines#technologies) are enabled in CO<sub>2</sub>MPAS. Some of them are at the moment -Feb. 2017- not fully validated due to the lack of necessary test data. They can be used for improving CO<sub>2</sub>MPAS accuracy. It is advisable that simulations are run both with and without these technologies and that the configuration that gives the best accuracy is used. In cases of random-testing however it should be verified that the configuration that has been actually used led to more accurate CO<sub>2</sub>MPAS results and not to lower CO<sub>2</sub> values.   
***

***

***
