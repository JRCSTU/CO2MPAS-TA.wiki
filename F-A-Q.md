![](https://files.CO<sub>2</sub>MPAS.io/CO<sub>2</sub>MPAS-1.4.1/CO<sub>2</sub>MPAS-doc-1.4.1b0-1-g3491b1e/_images/CO2MPAS_banner.svg)
***

### This page contains the most frequently asked questions about the CO<sub>2</sub>MPAS software. 
### It consists of questions related to the CO<sub>2</sub>MPAS model, input parameters, test procedures and Regulation.   

**This page will be frequently updated. 


# Table of contents
1. [CO<sub>2</sub>MPAS start](#introduction)
2. [CO<sub>2</sub>MPAS regulation related](#regulation)
3. [CO<sub>2</sub>MPAS model related](#model)

## This is the introduction <a name="introduction"></a>
Some introduction text, formatted in heading 2 style

## Some paragraph <a name="paragraph1"></a>
The first paragraph text

### Sub paragraph <a name="subparagraph1"></a>
This is a sub paragraph, formatted in heading 3 style

## Another paragraph <a name="paragraph2"></a>
The second paragraph text


### CO<sub>2</sub>MPAS start <a name="introduction"></a>


#### 1) Demo Files 
Q:  
What vehicles are the Demo files consisted of?  
A:  
Vehicles provided in the Demo files do not correspond to real vehicles. 
The data included in those files are indicative mixes of data from real vehicles but the final result does not correspond to any actual car. 
The intention is to demonstrate the capabilities of CO<sub>2</sub>MPAS.  
CO<sub>2</sub>MPAS library includes two Demo files, while the ALL-In-ONE package includes 10. 
You can also download them from here: [https://github.com/JRCSTU/allinone/tree/master/Archive/Apps/.co2mpas-demos](https://github.com/JRCSTU/allinone/tree/master/Archive/Apps/.co2mpas-demos)


#### 2) Physical background of CO<sub>2</sub>MPAS   
Q:   
Can you provide some information on the physical background. We are interested in the formulas used for the calculations CO<sub>2</sub>MPAS tool.  
A:  
All the formulas are visible to the users if you visit the respective functions' description pages. If you haven't already done so,
we suggest that you get started from here: [https://CO<sub>2</sub>MPAS.io/explanation.html](https://CO<sub>2</sub>MPAS.io/explanation.html). 
Further to the above by visiting [https://CO<sub>2</sub>MPAS.io/py-modindex.html](https://CO<sub>2</sub>MPAS.io/py-modindex.html) 
you will find all the "physical" functions containing the respective equations.  
For example by clicking on the "CO<sub>2</sub>MPAS.model.physical.wheels" you will see a listing of all the functions related to the wheels.  
The new list that will appear will contain the name of the functions and links to further details. 
Take for example one of the functions "calculate_wheel_powers".
You will be prompted with all the characteristics of the function and a link to the sources of the function where you can examine in detail all the formulas and the code itself 
([https://CO<sub>2</sub>MPAS.io/_modules/CO<sub>2</sub>MPAS/model/physical/wheels.html#calculate_wheel_powers](https://CO<sub>2</sub>MPAS.io/_modules/CO<sub>2</sub>MPAS/model/physical/wheels.html#calculate_wheel_powers))


#### 3) Validation of CO<sub>2</sub>MPAS    
Q:  
Can you provide information on the status of the validation, in particular the choices of respective test flexibilities, 
test mass and RL in both tests, and their estimated effect?  
A:  
Detailed validation reports are provided together with every release of CO<sub>2</sub>MPAS. 
The latest reports are contained in these 3 files: [manual](http://jrcstu.github.io/CO<sub>2</sub>MPAS/v2.0.x/validation_manual_cases.html), 
[automatic](http://jrcstu.github.io/CO<sub>2</sub>MPAS/v2.0.x/validation_automatic_cases.html), 
and [real cars](http://jrcstu.github.io/CO<sub>2</sub>MPAS/v2.0.x/validation_real_cases.html), respectively. 
Validations are also performed by independent contractors (LAT) of DG Clima. 
Of course other involved stakeholders are performing independently validation tests on real cars in close collaboration with the JRC. 
The results of which are included in the above-mentioned reports as "real cars".  


#### 4) CO<sub>2</sub>MPAS version - New Releases   
Q:   
Can you please send to me the information how to download the last version of the CO<sub>2</sub>MPAS tool ?
And where can I find the last documents, release notes etc?  
A:  
The starting page for all resources related to using CO<sub>2</sub>MPAS is this one:  
    [https://CO<sub>2</sub>MPAS.io](https://CO<sub>2</sub>MPAS.io)
Please take the time and familiarize your self with the instructions provided within.
For more technical guidelines you may search into the wiki:  
    [https://github.com/JRCSTU/CO<sub>2</sub>MPAS-TA/wiki/CO<sub>2</sub>MPAS-user-guidelines](https://github.com/JRCSTU/CO<sub>2</sub>MPAS-TA/wiki/CO<sub>2</sub>MPAS-user-guidelines)
Finally, you may register into GitHub, [CO<sub>2</sub>MPAS-TA](https://github.com/JRCSTU/CO<sub>2</sub>MPAS-TA) and [open an issue](https://github.com/JRCSTU/CO<sub>2</sub>MPAS-TA/issues)  
and subscribe to the [issue #8](https://github.com/JRCSTU/CO<sub>2</sub>MPAS-TA/issues/8) in order to get notifications for the new CO<sub>2</sub>MPAS releases.

#### 5) Who uses CO<sub>2</sub>MPAS tool? 
Q:  
Is it mandatory for manufacturers of passenger vehicles to use the correlation tool in order to receive a type approval for a specific vehicle?
Background of the question: In the Draft WLTP text it mentions the correlation tool input and output file being part of the data that needs to be provided 
in order to receive type approval for the specific vehicle.
On the other hand, in the Draft implementing measure (D045835/02) it mentions the following: 
“…(4)It is however desirable to limit the testing burden for both manufacturers and type approval 
authorities and the possibility to determine the reference NEDC CO<sub>2</sub>  emission values by way of simulations should therefore be provided. “
The last cited sentence would mean that the manufacturer is able to decide whether they want to use the simulation tool or not. 
A:  
Only in case of hybrids and plug-in hybrids OEMs can skip the use of correlation tool and go directly with double testing (NEDC). For all other technologies correlation tool must be used.


#### 6) CO<sub>2</sub>MPAS License   
Q:  
CO<sub>2</sub>MPAS is and in the future will be for free?  
A:  
CO<sub>2</sub>MPAS is, and will remain, free.  
And we note that for maintaining it free,   
any modifications you or anybody else are making to the program, or a copy of it, they must be also licensed under the same EUPLicense.    
In particular, the EUPL is NOT a "permissive" license[1], but a "copyleft" one[2].  
[1] [https://en.wikipedia.org/wiki/Permissive_software_licence](https://en.wikipedia.org/wiki/Permissive_software_licence)  
[2] [https://en.wikipedia.org/wiki/Copyleft](https://en.wikipedia.org/wiki/Copyleft)  


### CO<sub>2</sub>MPAS related regulation <a name="regulation"></a>


#### 1) Correlation Regulation 
Q:   
Where can we find the correlation regulation? 
A:  
Below some useful links:  
- The correlation regulation for passenger vehicles REGULATION (EU) 2017/1153 [Here the consolidated version with latest updates on 21.12.2018](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:02017R1153-20190201&from=EN)
- The correlation regulation for light commercial vehicles REGULATION (EU) 2017/1152 [Here the consolidated version with latest updates on 21.12.2018](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:02017R1152-20190201&from=EN) 
- Also, in the document [https://ec.europa.eu/clima/sites/clima/files/transport/vehicles/cars/docs/faq_wltp_correlation_en.pdf](https://ec.europa.eu/clima/sites/clima/files/transport/vehicles/cars/docs/faq_wltp_correlation_en.pdf)
the reader will find some frequently asked question regarding the correlation procedure. 

#### 2) Instructions how to proceed in different cases of errors in the DICE procedure   
Q:     
Where can we find instructions how to proceed in cases of errors realized after an Interpolation Family has already DICEd?   
A:   
For cases that errors have occurred, the user either from a Type Approval Authority, or a Technical service need to be adviced by the document in DG CLIMA's website: 
[https://ec.europa.eu/clima/sites/clima/files/transport/vehicles/cars/docs/correlation_implementation_information_en.pdf](https://ec.europa.eu/clima/sites/clima/files/transport/vehicles/cars/docs/correlation_implementation_information_en.pdf).
Except of many useful information, the paragraph 5 describes the steps to be followed in different cases of errors. 
In any case, the user needs to inform DG CLIMA (EC-CO2-LDV-IMPLEMENTATION@ec.europa.eu) and JRC (JRC-CO2MPAS@ec.europa.eu) for all the details before any action is taken. 

#### 3) Family interpolation   
Q:   
Small volume manufacturer working on a small series WVTA of a vehicle which uses the exemptions for emissions as mentioned in the Framework Directive.
So no emission certificate can/will be issued, 
but the small series WVTA will use the emission test report.
Are we required to run CO<sub>2</sub>MPAS for this vehicle (yearly production less than 1000 vehicles)?
For your information an NEDC test was run on the vehicle, so we have NEDC test results.    
A:  
As regards manufacturers responsible for less than 1000 registrations per year, the following applies:
they are exempt from meeting a specific CO<sub>2</sub>  emission target pursuant to Article 2(4) of Regulation (EC) No 443/2009;
According to Article 10(1)(b) their average specific emissions of CO<sub>2</sub>  as well as the average mass in a calendar year shall however be published;
This means that also for these manufacturers an NEDC value needs to be determined in accordance with the correlation procedure set out in Regulation 2017/1152 or 1153. As regards which NEDC value to use, I agree that this is not clearly specified, however, I would recommend that the same option should apply as that applicable for small volume manufacturers – see Article 3(2) of Regulation 2017/1153.  


#### 4) Family interpolation    
Q:    
We run the CO<sub>2</sub>MPAS software for each car, or each family? This becomes a confusion since we have the terms L and H both for cars with min/max options, 
but also L and H cars in family (from different cars).  I think we shouldn’t do this for each car in the family, because we won’t have test results for the medium cars. 
How do we get the NEDC values for these cars?  
A:  
CO<sub>2</sub>MPAS is only used at TA. The OEM chooses the vehicle family and tests Vehicle-H and Vehicle-L. 
Then, uses them as input for CO<sub>2</sub>MPAS and gets as output the NEDC equivalents of vehicle L and H (L' and H'). 
L' and H' are used to define an interpolation line in all similar to the WLTP one, from which the NEDC CO<sub>2</sub>  value for each NEDC Type Approval Value in the middle can be derived. 
This interpolation line is used to derive the value to put in the Certificate of Conformity.  


#### 5) Road loads for Light commercial vehicles (LCV)   
Q:  
Alternative method for Road Load and bench tuning  was sometimes used on NEDC (as authorized by regulation, and especially for some LCV)  
Αs the same, how can it be managed in CO<sub>2</sub>MPAS?
Ex : If WLTP is performed with “usual Road Load” => NEDC Back Translated could be still estimated with alternative method or not? And, if not, if only solution is double test for NEDC,  could it be performed on bench with this option ?  (even if Co2MPAS can’t manage)  
A:  
The correlation regulation will prescribe how the NEDC RLs shall be derived from the WLTP ones both for CO<sub>2</sub>MPAS and double testing. 
Any deviation from what defined in the correlation regulation is therefore not allowed.


#### 6) WLTP and RCB correction
Q:     
When Several WLTP test were performed => CO<sub>2</sub>  WLTP values to be considered for Back translation are well described. 
But RCB values to be considered are the related ones or not?  
So, those of CO<sub>2</sub>MPAS test result in case of 2 tests , and average in case of 3 tests like for CO<sub>2</sub> , right understanding or not ?  
A:  
In case of 2 or 3 tests, WLTP raw results for each test should be RCB corrected and then average of RCB corrected results is calculated (WLTP_avg). 
Highest (in case of 2 tests) or median (in case of 3 tests) test is selected for CO<sub>2</sub>MPAS and CO<sub>2</sub>MPAS result is delta. 
In the next step:
WLTP_avg - delta + RCB (of the test selected for CO<sub>2</sub>MPAS) = NEDC_result that is then compared with declared value and either declared value is accepted or double test is performed. 
In case of double test final result is only Ki corrected in case of diesel vehicles. 


#### 7) Tolerance in CO<sub>2</sub>MPAS results
Q:    
Is there any tolerance that can be applied on top of CO<sub>2</sub>MPAS NEDC CO<sub>2</sub>  results in a similar way that we apply for current NEDC test results (+/-4%)?  
A:  
If CO<sub>2</sub>MPAS result is higher by no more than 4% compared to the declared value, 
the NEDC declared value will be accepted and that is exactly the tolerance that exists in the current NEDC regulation. 


#### 8) Product mix due to market developments  
Q:  
If a manufacturer changes its product mix due to market developments (like higher percentages of SUVs or gasolines v/s diesel), 
would the manufacturer be permitted to compensate for this within derogate target?  
A:  
There is no compensation foreseen in any case. The manufacturer has the targets defined in Regulation 443/2009. 
The correlation regulation sets the conditions to run CO<sub>2</sub>MPAS and the mechanism to define the 2021 WLTP-based targets on the basis of the 2020 WLTP and NEDC monitored data.


#### 9) Physical test   
Q:       
In case that the manufacturer from the beginning wants to do a physical test, 
there’s no need to run CO<sub>2</sub>MPAS, right?   
A:    
Commission will describe cases/technologies where CO<sub>2</sub>MPAS does not need to be used and physical test shall be performed instead. 
In all other situations CO<sub>2</sub>MPAS shall be used and there is no choice left to OEM to choose test without first running CO<sub>2</sub>MPAS.

#### 10) Physical test and vehicle to be tested   
Q:  
Does the exact same vehicle need to be used for the WLTP and physical random NEFZ-testing (DICE), or can a second one be used?  
A:  
It is not necessary that vehicle is exactly the same, the only important is that it belongs to the same interpolation family and that is representative of that family. 
As you probably know, for WLTP testing, if you have CO<sub>2</sub>  interpolation family and vehicles L and H, you don't need to bring 2 physical vehicles to the lab. 
Regulation says to take representative vehicle of that interpolation family and to test it both under L and H conditions (RLs and test mass). 


#### 11) Physical test and emissions    
Q:  
In case of physical test (NEDC), we would like to know if our vehicle’s tailpipe emissions measured at this physical test shall not be above the Euro 6c emission limits.  
A: 
First of all, OEM is not obliged to run physical NEDC tests (if CO<sub>2</sub>MPAS result is 4%>DV). 
OEM can accept CO<sub>2</sub>MPAS result or run physical test (optional). 
In case of hybrid vehicles you can skip the CO2MPASCO<sub>2</sub>MPAS step and go directly for physical NEDC testing. 
In case of physical NEDC tests only CO<sub>2</sub>  results are monitored and recorded in TA documentation, no other pollutants.


#### 12) D/F and Ki     
Q:  
In case of physical test(NEDC), we would like to know if we need to apply the D/F and Ki factor measured by NEDC,
or if manufacturer wants, we use Ki and D/F of WLTP measured by WLTP or carried over?  
A:  
Ki and D/F shall be WLTP based.


#### 13) Interpolation Family Extrapolation   
Q:    
What is the maximum extrapolation for the interpolation family?  
A:     
Max extrapolation  is 3 g/km  


#### 14) NEDC sub phase values  
Q:    
How to calculate the NEDC sub phase values?   
A:  
You should apply Ki-correction also for the phases (this part is not written in the regulation) and then your final values will be:   
NEDC = Declared value (includes Ki-correction)  
UDC = CO<sub>2</sub>MPAS simulated UDC * AF * Ki  
EUDC = CO<sub>2</sub>MPAS simulated EUDC * AF * Ki  
where:   
AF = NEDC / CO<sub>2</sub>MPAS simulated (the one that includes the Ki-correction)


#### 15)  Super credits   
Q:    
When calculating Super-credit [g·CO2/km], can we choose the specific models that shall be calculated for super-credit among vehicles sold in a year?  
A:  
No. It will not be possible to choose specific models for the purpose of calculating super-credits savings.

#### 16)  Super credits    
Q:    
Can the manufacturer control amount of the super-credit that shall be applied to CO<sub>2</sub>  target ?  
A:  
No. The manufacturer cannot control the amount of super-credit savings considered per monitoring year.
An update to Commission Communication COM(2010)657final on monitoring and reporting will be published in due course and will provide further details.

#### 17) Eco-innovation     
Q:  
In case of technologies approved as Eco-innovation(proved in NEDC), 
How can it be converted to WLTP in 2021 ? 
Is it need to be re-proved ?  
A:  
With effect from 1 January 2021, only CO<sub>2</sub>  savings due to eco-innovations that are not covered by WLTP will be taken into account for the calculation of the average specific emissions of a manufacturer. 
For calendar years 2021, 2022, and 2023 the eco-innovation savings will be adjusted using an adjustment factor.   


#### 18)  MROL and MROM    
Q:  
Are there difference between MROL and MROM ?? (RMn,L and RMn,H)  
A:  
If family has only 1 option for body shape and 1 option for tires then RM-n,l = RM-n,h and all vehicles in that family will have only 1 NEDC CO<sub>2</sub>  value. 
If you have different body shape then also MRO’s will be different.   


#### 19)  Optional equipment  
Q:  
Is the optional equipment mass of vehicle H  included in RMn,H ??  
A:  
Optional equipment is not included, only standard.


#### 20) 10% of probabilities to perform NEDC physical tests - procedure to follow.  
Q:   
Do you know that we have the 10% of probabilities to perform NEDC physical tests after running CO<sub>2</sub>MPAS tool, 
but the question is: do we need to include these tests (in case of) in the application?
What should we do after running the NEDC tests? 
All tests must be sent before finishing the certification process or we are allow to send them after certification process?  
A:  
It follows from point 3.2.8 of Annex I to the Correlation Regulations that it is for the type approval authority to ensure that it has the relevant documentation 
which will allow it to calculate and include the Deviation Factor in the type approval certificate at the time of its issue.   
I.e. in the case a vehicle is sampled for a physical NEDC test, 
the test result shall be documented in accordance with Annex VIII to Dir 2007/46/EC. 
Based on the test results, 
the type approval authority shall record any deviation seen between the CO<sub>2</sub>   value declared by the manufacturer and the physical test value in the type approval certificate, 
i.e. the so called deviation factor as calculated in accordance with point 3.2.8 of Annex I to the Correlation Regulation. 
The test results must therefore be submitted to the type approval authority in due time before the type approval certificate is issued.  


#### 21) Vehicle Family   
Q:    
How is the Vehicle Family identified?  
A:    
Vehicle Family is identified as composed of vehicles with identical power-train configuration 
(engine capacity and technology, transmission type and a number of gears, charging system, number of powered axes etc.) 
For a given vehicle family, the vehicle with the highest mass (TMH), highest rolling resistance, 
and worst aerodynamics will be used for the worst case scenario of CO<sub>2</sub>  emissions (WLTP-H) as well as to determine WLTP road load coefficients for the same scenario (RLH), 
while the vehicle with the lowest mass (TML), 
the lowest rolling resistance and best aerodynamics will be tested for the best case CO<sub>2</sub>  emissions (WLTP-L) and to derive road load coefficients (RLL). 
Based on both test results a linear regression for CO<sub>2</sub>  emissions over cycle energy (which is calculated from vehicle inertia and RLs) will be determined. 
This regression line will then be used to determine CO<sub>2</sub>  emissions of all other vehicles within the respective vehicle family without TA certification, 
if their cycle energy is between energy high (TMH and RLH) and energy low (TML and RLL).   


### CO<sub>2</sub>MPAS model <a name="model"></a>


#### 1) SOC balance 
Q:  
How CO<sub>2</sub>MPAS will know how to manage a fully charged battery if the information during WLTP preconditioning is not given?  
A:  
a) WLTP official starts always at 90% SOC and all the electrical system calibration is done using the data of WLTP official test only. 
Essentially this means that CO<sub>2</sub>MPAS calculates a target balance SOC and the electric loads applicable during the test based on WLTP official.
b) NEDC starts at 99% SOC. The target "balance" SOC and the electric loads are inherited from WLTP (point a).
CO<sub>2</sub>MPAS will assume that the electric loads (which are not constant but functions of different operating conditions) between NEDC and WLTP official are the same. 
It will deplete the battery until the balance SOC is reached (minus a couple of percent which is allowed) 
and then will start charging the battery in order to maintain the balance SOC.  
**Example:** If during your official WLTP your vehicle depletes the battery by 2% and then maintains a constant SOC CO<sub>2</sub>MPAS will understand as balance SOC 90-2=88% SOC. 
Over the NEDC it will allow to deplete the battery from 99% down to 88% -if necessary as electric loads are likely to lead to much smaller depletion- 
before engaging the alternator for sustaining a balance SOC around 88%.  


#### 2) State of Charge (SOC)    
Q:   
What does the 'SOC balance' and 'SOC window' mean?   
Could you please give a short explanation of these input values?  
A:   
SOC Balance [%] is the low voltage battery balance SOC. 
CO<sub>2</sub>MPAS software tries to maintain this SOC, so in WLTP SOC will oscillate around this value.
SOC window [%] is the range around the balance point where SOC will oscillate.  
![soc_balance](https://github.com/JRCSTU/jrcstu.github.io/blob/master/co2mpas/co2mpas_faq/soc_balance.PNG)


#### 3) Engine speed out hot  
Q:   
What is meaning of ``engine_speeds_out_hot``?    
A:    
Engine RPM hot is the engine RPMs calculated without the correction for extra RPMs during idling when engine temperature is close to ambient.    


#### 4) Target values     
Q:    
What are the targets in the input-sheet of CO<sub>2</sub>MPAS template?  
A:  
``co2_emission_low WLTP-H``  means that you have to supply the bag value measured over WLTP configuration high during the first (low) phase, 
similarly ``co2_emission_medium WLTP-H`` would correspond to the second bag (phase 2 or medium) etc.


#### 5) ``prediction.WLTP``      
Q:      
How is the prediction influenced by the map ``prediction.WLTP``?  
A:  
If you provide data (times, velocities, and gears if manual) in ``prediction.WLTP`` sheet, 
these are used to predict the WLTP cycles. Otherwise, the program will use those defined in the WLTP-H and WLTP-L. 
Said this, the intention is to provide in this tab the theoretical time series i.e. those produced by the Heinz Steven Tool or your version of it. 
We suppose that WLTP-H and WLTP-L have the same speed profiles. For the "gears" vector we have the option of different (H & L) input.  


#### 6) CVT cars  
Q:    
Is CVT simulation capability of CO<sub>2</sub>MPAS fully functional or still underdevelopment?  
A:    
It is fully functional. For this configuration you do not need to fill the Input file tab **gear_box_ratios**. 
You just need to add the ``final_drive_ratio`` in the **inputs** tab. 


#### 7) co2_emissions  
Q:  
What is the ``identified_co2_emissions``?   
A:  
The ``identified_co2_emissions`` is a vector produced by CO<sub>2</sub>MPAS and it is not an input. 
In fact it is the CO<sub>2</sub>  signal assumed by CO<sub>2</sub>MPAS in order to do further model calibrations. 
It is there for validation purposes only (check the quality of CO<sub>2</sub>MPAS estimation when of course some reference time series are also available). 
So far we don't have a standardized quality check because there was no consensus on the measurement and synchronization of the instantaneous CO<sub>2</sub>  signal 
(ie there is no standardized measured instantaneous CO<sub>2</sub>  signal to compare with). 
In addition, we have found that, at least with our lab's instruments, the measured CO<sub>2</sub>  reference is not necessarily of better quality compared to identified CO<sub>2</sub>  in order to use as reference. 
For a true quality check we would need an ECU, or fuel flow-meter generated signal.


#### 8) ``Dyno axis``   
Q:   
What does the input ``Number of dyno axis WLTP`` mean?   
A:  
Usually NEDC test results measured at single roller dynos (1 axis),  
while the WLTP foresees measurements to be done at 2 roller dynos (2 axis).  


#### 9)  Brake Energy recuperation  
Q:  
a. Does this relate to conventional internal combustion vehicles (i.e. without any electrification)? 
If so, would alternator charging the 12V battery during vehicle overruns be considered to be brake energy recuperation technology?    
b. Can I also infer that this Brake Energy Recuperation technology does not apply to Mild Hybrids as well 
(such as belt integrated starter generator where the electric motor doesn't have enough 
power to drive the vehicle on its own but can only act as a support (torque fill) to the main ICE)?  
A:   
a. The Brake Energy Recuperation technology is about conventional internal engines. 
If the battery charges during coasting conditions/ overrun is considered to be Brake Energy Recuperation.   
b. Any configuration that supplies torque to the engine from the alternator is considered as a hybrid and is not covered by CO<sub>2</sub>MPAS at the moment. 
So what you describe above (torque fill) should be treated as hybrid.    


#### 10) Message log about currents     
Q:   
we get those messages when we run CO<sub>2</sub>MPAS:  
````
Input cannot be parsed, due to:
  ('battery_currents', 'alternator_currents') in input/precondition/wltp_p: Probably 'alternator_currents' have the wrong sign!
  ('battery_currents', 'alternator_currents') in input/calibration/wltp_l: Probably 'alternator_currents' have the wrong sign!
  ('initial_temperature', 'engine_coolant_temperatures', 'engine_speeds_out', 'idle_engine_speed_median') in input/calibration/wltp_l: Initial engine temperature outside permissible limits according to GTR!
````  
A:  
When reading the input file, CO<sub>2</sub>MPAS uses a schema to check that the data provided follows a set of basic criteria. In the case of the alternator currents, those are negative when the alternator is on and charging the battery.  
 It can be bypassed using the soft validation flag for engineering mode, i.e. to investigate results on a given car despite not following all the specifications established in the GTR.  

The check is trying to identify a possible input error. 
1) Since the alternator should not contribute to the vehicle motion, its current have to be <= 0  
```a = co2_utl.reject_outliers(a_c, med=np.mean)[0]```
```a = a <= constants.con_vals.MAX_VALIDATE_POS_CURR```
This code is checking the sign of the alternator current is less or equal to MAX_VALIDATE_POS_CURR. This is set to 1 because of the signal tolerance.
2) The alternator and battery currents are in counter-phase, so the covariance have to be <=0
```c = np.cov(a_c, b_c)[0][1]

if c < 0:
    x = (a, a)
elif c == 0:
    if any(b_c):
        x = (co2_utl.reject_outliers(b_c, med=np.mean)[0] <= 0, a)
    else:
        x = (True, a)
else:
    x = (not a, a)
```
This code is checking if the signals are in counter-phase. The covariance is equal to zero when alternator current is equal to zero. 
This means that the alternator has not charged the battery. 
A guess without checking the data is that you have alternator current equal to zero and battery positive. 
This is not feasible. If the alternator signal is zero, the battery is depleting, so it should be negative.


#### 11) Message log about thermal model   
Q:   
Running a simulation in CO<sub>2</sub>MPAS, I get this warning message:   
````  
Engine coolant temperature model selector warning: Models {'max_engine_coolant_temperature', 'engine_temperature_regression_model'} to predict [none, 'nedc_h', 'wltp_h'] failed the calibration.
````     
A:    
The warning you are referring to, is an internal check of each sub-model of CO<sub>2</sub>MPAS software.
When you enter both High and Low vehicles in the input sheet, 
each sub-model is calibrated independently for High and Low. 
Then, the scores for each of the 2 vehicles in the 'output_report' sheet are calculated taking into account both High and Low in order to check the consistency of the sub-models with different Data.
In the case that you insert only one vehicle (High or Low), 
the scores are calculated only from this car, so that is why you do not get these warnings.
You get this warning when a sub-model (of Vehicle-H or Vehicle-L) can not reproduce effectively the other Vehicle. 
This can happen when one of your input arrays have some problems. 
In any case, the final prediction (for vehicle-H and vehicle-L) is independent from the calculation of the scores and the model warnings. 


#### 12) Message log about Manual vehicles    
Q:   
What does this CO<sub>2</sub>MPAS warning for MT vehicles stand for:  
````
WLTP:WARNING:The WLTP gear-shift profile generation is for engineering purposes and the results are by no means valid according to the legislation.
Actually they are calculated based on a pre phase-1a version of the GTR spec.
 Please provide the gear-shifting profile within `prediction.WLTP` sheet.    
````  
Is this only a warning, that the simulated WLTP gear-shift profile should not be used for a WLTP test or is also the CO<sub>2</sub>MPAS result invalid?
Should gear shift pattern be provided, even if it is not obligatory in implementing regulation?
If it is not provided does CO<sub>2</sub>MPAS use measured data (engine speed and vehicle speed as indicated in previous versions) to determine gear shift or a standard WLTP gear shift pattern (as indicated in the warning)?      
A:  
It is not impacting the NEDC prediction. 
It is only a warning for WLTP prediction and used to assess the performance of the CO<sub>2</sub>MPAS model. 
If user wants to use CO<sub>2</sub>MPAS to predict WLTP CO<sub>2</sub>  emissions then new gear-shift profile can be inserted in **Prediction.WLTP** tab of the input template.   


#### 13) Message log about the number of dyno axes
Q:   
If we calculate 4WD vehicles (tested on a 2 axes dyno)  in Co2mPAS, 
we receive following error:   
```   
:WARNI:CO2MPAS.model.physical.final_drive:WARNING: n_dyno_axes(1) < n_wheel_drive(4) / 2!    
:WARNI:CO2MPAS.model.physical.final_drive:WARNING: n_dyno_axes(1) < n_wheel_drive(4) / 2!    
```   
For 4WD model we set in the input file `n_dyno_axes` =2 and n_wheel_drive =4.
Still, in the output file we see that the NEDC was simulated with `n_dyno_axes` =1.    
A:    
The NEDC can be performed on    
a) one dyno axis or   
b) on two axes but synchronous (i.e., only one is applying the loads).    

Case a): to perform the test the transmission is disconnected, so `n_wheel_drive` for NEDC are 2 (i.e., a 4x4 becomes 4x2).  
Case b): If the transmission is not disconnected your input is correct, so you can ignore the warning. Otherwise,  `n_wheel_drive` for NEDC are 2, because the transmission is disconnected.  

For engineering purposes, you may add the following in the CO<sub>2</sub>MPAS input sheet: 
`n_dyno_axes NEDC-H` set to 2
`n_dyno_axes NEDC-L` set to 2  
and the NEDC will be simulated in 2 dyno axes. 


#### 14) Message log about cold start speed model selector   
Q:       
Engine cold start speed model selector warning
that warning comes from decreasing idle RPM with slope during cold idle on HMC vehicle.   
A:  
The failure should not be taken as proof of real failure but rather a warning that something is not going well with the specific model, 
in your case engine cold start speed model. 
We have introduced these qualitative benchmarks in CO<sub>2</sub>MPAS in order to guide the users in cases where the simulation does not evolve as we would expect it to, 
but this doesn't necessarily mean that the result is wrong. CO<sub>2</sub>MPAS is programmed to identify a declining idle RPM trend. 
So in theory it should be capable of reproducing such a behaviour, if of course this behaviour appears in the calibration data (WLTP data).  
We cannot comment on the exact origin of the problem without looking at the input data you used. 

If you need to see if there is a problem with your input data, for the specific sub-model, 
then, you need to just check the first part of the cycle, 
by comparing the identified cold_start_speeds_delta (calculated in the calibration phase of the WLTP) and the predicted cold_start_speeds_delta (calculated in the prediction of the WLTP).

So in reality, it is a matter of how the scores were calculated and not a failure of the model. 
A calculation of the scores including only the first part of the cycle will show a small error.   
We suggest the following:     
a. make sure that your input data are well synchronized (RPM and vehicle speed in particular). 
For synchronizing you may use the respective CO<sub>2</sub>MPAS function. 
We have seen this error appearing before in cases where the data were not well synchronized or in cases were users had provided a wrong tyre dimension in the inputs.
b. if you trust your input data fully then run the model normally and check in the output file the RPM prediction of CO<sub>2</sub>MPAS. 
If you find no or fairly limited RPM deviations there (compared to the expected RPMs), then the simulation should be ok.  
c. If you find a specific problem with regards to RPM prediction during cold start, 
please let us know what is it precisely by providing us the respective input data (if possible).


#### 15) ``increased electrical power effect on CO2 ``
Q:  
I tried to simulate the effect of an increased electrical power consumption by increasing the alternator and battery current (WLTP input) by a certain percentage (e.g. 20%, 40%, 60%, 80%, 100%), 
without touching other input data. 
First, I used the demo files “0” and “1” for this study and later real measurement data. 
Surprisingly, putting factors on alternator and battery currents lead to lower combined CO<sub>2</sub>  values and I am not able to find the cause. 
Sometimes the difference can be greater than 1 gCO2/km!  
I checked the Python code and got a basic understanding of what the CO<sub>2</sub>MPAS electric model is doing in order to calculate the alternator power demand, etc.. 
Then I compared the WLTP prediction data of the “original” to the “modified” data. 
As I expected, the predicted engine power demand for the “modified” input data increases with higher alternator currents. 
Furthermore, the gear-shifting-profile is identical in both cases (original and modified). 
Now I would assume, that a higher engine power demand lead to higher CO<sub>2</sub>  emissions. 
Now I suspect the answer lies within the CO<sub>2</sub>  prediction model.  
Maybe you have an idea what the cause of this contradictory outcome is.   
A:    
The demo files include fictive data and in no case they correspond to reality. 
We include them in CO<sub>2</sub>MPAS software in order to help you get started and in order to help you fill in the CO<sub>2</sub>MPAS Input Template correctly.
So, you should not count on these for validating and assessing the CO<sub>2</sub>MPAS' sensitivity.  
Considering your study on the electrical demand, we understand that except of increasing the alternator and the buttery loads, you did not modify accordingly the WLTP bag values.
Keeping the WLTP bag values the same as the original, the results you came up with, are reasonable:  
CO<sub>2</sub>MPAS relies on the WLTP bag values and the CO<sub>2</sub>  emissions sub-model is calibrated based on them.
Basically,  what happened in this case is that for the same WLTP bag values and increased electrical load,
CO<sub>2</sub>MPAS model calculated an increased energy efficiency of the engine.
Since in the NEDC electric loads are not relevant (you start with a fully charged battery), the overall  fuel consumption and effectively the final CO<sub>2</sub>  emission for NEDC
are lower than in the original result.  
 

#### 16) ``engine_idle_fuel_consumption``       
Q:       
Engine Idle Speed and Fuel Consumption are difficult to establish from the test data where the vehicle has stop-start, as the engine stops instead of idling. 
Should I enter idle fuel consumption as 0?    
A:    
Regarding engine idle speed median and engine idle fuel consumption try the following approach if the measurements cannot be accurate enough:  
idle_engine_speed_median = engine speed median where engine is on (RPM>100) & vehicle velocity is =0 & Temperature>50. 
Idle speed is calculated when Start Stop System is disengaged and it cannot be 0.  
As stated in the input file, the Idle fuel consumption of the vehicle is for warm conditions. 
If engine_idle_fuel_consumption cannot be measured it could be calculated as median fuel consumption from the the above calculation of idle_engine_speed_median.  


#### 17) RCB Correction    
Q:    
Is there an automatic RCB Correction of the WLTP input tests  in CO<sub>2</sub>MPAS?     
A:     
There is no correction applied within CO<sub>2</sub>MPAS. The tool is just simulating the lab conditions.   


#### 18) Input Technologies    
Q:      
Technology benefits just asks for ``1`` ('yes') or ``0`` ('no') option with no details in it. 
Is it based on a generic benefit for a technology or will it be improved to add specific details for each technology used?  
A:    
As for now CO<sub>2</sub>MPAS is only takes yes/no values for technology options. 
The idea in the implementation is to simulate a general behavior of these technologies that can fit the strategy followed by different OEMs. 
Therefore no specific inputs are requested. However, this is an idea for future developments of CO<sub>2</sub>MPAS. 
You can check the code in CO<sub>2</sub>MPAS to understand what is implemented regarding each of these technologies.
For example, regarding "engine_is_turbo" is used to define the "engine_type", 
and from there establish the Selects initial guess and bounds of CO<sub>2</sub>  emission model parameters through the ``define_initial_co2_emission_model_params_guess`` function.  


#### 19) WLTP prediction   
Q:   
When I run CO<sub>2</sub>MPAS simulation, I am seeing some big difference between WLTP Test data (Calibration) & WLTP Prediction data.     
A:  
In CO<sub>2</sub>MPAS terminology, ``calibration`` is the phase in which the model identifies, 
calibrates and selects the best physical models from the WLTP-H and WLTP-L inputs. 
So, essentially, calibrated data is NOT test or measured data but an intermediate step in the workflow 
that enables the model to learn how the vehicle behaves from the WLTP data that has been provided as input. 
Once the model is properly calibrated it is in condition to reproduce the WLTP and the NEDC cycles and predict the values of CO<sub>2</sub>  emission. 
It is therefore normal to have some differences between the calibration and the prediction, 
especially if the quality of the input data is not good and 1 or several sub-models fail the calibration.   


#### 20) ``Lean burn``  
Q:  
I would like to know what parameter influences active lean burn activation in WLTP prediction.
I have two vehicle data with similar input and WLTP test data.
One vehicle activates active lean burn quite often and the other hardly actives it.
had hence see more fuel consumption and CO<sub>2</sub>  perdition in one which use Active lean burn.
Can you please let us know how Active lean burn strategy works.   
A:   
The technology ``has_lean_burn`` affects the calibration of the engine model. 
So, in general, in order to be consistent, you apply this technology only when you want to simulate a vehicle with lean burn technology, 
so the produced model has a better calibration. 
If your calibration data do not originate from a vehicle with active lean burn then the CO<sub>2</sub>MPAS calibraiton with has_lean_burn=1 is not correct.
In case of 2 different vehicles with ``lean burn``, you should fill the Input-file for each one differently, 
using the signals vectors asked from CO<sub>2</sub>MPAS, 
and the bag phases of the specific WLTP test.  
In this sense, we would like to know what you mean by ``similar input and WLTP test data``. 
There are a lot of parameters that influence the final CO<sub>2</sub>  prediction. 


#### 21) Enable selector  
Q:  
According to your homepage guide, model selector were deactivated since v1.4.1. What does this mean for the model?  
A:   
Yes, deactivating model selector means that WLTP-L is used for predicting NEDC-L and WLTP-H is used for predicting NEDC-H.
We have never encountered the case where, while starting from a WLTP-L which has lower CO<sub>2</sub>  than WLTP-H, we get reversed NEDC results ie NEDC-H < NEDC-L. 
Given the uncertainty of the prediction (+-2.5g/km), it could be the case that such a behavior appears if the expected NEDC H and L results are very close to each other (within 4 g/km).

However please note the following: 
CO<sub>2</sub>MPAS result is not used for interpolation or TA. The NEDC CO<sub>2</sub>  value used officially is the one declared by the OEM (as happens today). 
The value declared by the OEM is validated by CO<sub>2</sub>MPAS (if it falls withing  ±4% of CO<sub>2</sub>MPAS predictions). 
So as long as your NEDC-L value remains within 4% of the CO<sub>2</sub>MPAS prediction, and is lower than your declared NEDC-H, there is no issue.  
**example:**
Declared values by OEM: NEDC-L: 120g/km, NEDC-H: 125g/km
CO<sub>2</sub>MPAS result: NEDC-L: 123g/km, NEDC-H:122.5g/km
Both values are within 4% so for TA purposes the 120g/km and 125g/km values are accepted.  


#### 22) Dyno and OBD velocity    
Q:     
Why is it necessary to provide both ``Dyno Velocity`` and ``OBD Velocity`` ?  
A:  
Both OBD and Dyno velocity are needed to allow the alignment of the other OBD signals with the speed profile during the WLTP test.


#### 23) ``active cylinder ratios``   
Q:      
How is the tab ``active cylinder ratios`` to be filled?    
A:  
Concerning the cylinder ratios, please check the explanation provided in the [CO<sub>2</sub>MPAS glossary](https://docs.CO<sub>2</sub>MPAS.io/en/latest/glossary.html): engine has cylinder deactivation. 
Essentially if the engine is equipped with this technology set to 1 the corresponding variable in the Excel 'Inputs' tab + provide the deactivation ratio(s) in the 'Active cylinder ratios' tab, 
that is if the vehicle has 6 cylinders and it can deactivate 2, 
or 3 depending on the engine operation, the ratios to introduce are: [1, 0.66, 0.5]. 
1 corresponds to 6 active cylinders/6 available cylinders; 
0.66 corresponds to 4 active /6 available; 
0.5 corresponds to 3 active/6 available. 
CO<sub>2</sub>MPAS selects the optimal ratio at each point from the plausible deactivation ratios provided by the user.


#### 24) ``fuel_saving_ta_strategy``
Q:  
For the variable ``fuel_saving_at_strategy``, it is difficult to enter an explicit value for this variable. 
What are the technical conditions or orientation guide to answer this question: Use a higher gear at constant speed or not?
A:  
All AT cases that we have investigated it is quite clear if the gearbox employs such a logic at steady state driving or if it doesn't (in NEDC).  
Our advice on how to test ex-post the validity of the selection is the following. 
Run CO<sub>2</sub>MPAS in both modes (enabled and disabled). 
Compare the CO<sub>2</sub>MPAS predicted NEDC RPMs with those actually measured over NEDC. Isolate the parts of the cycle where velocity should be constant. 
Then calculate the absolute error of CO<sub>2</sub>MPAS [sum(abs(simulated_RPM-measured_RPM))] in the two cases (with and without the technology) at these steady state velocity conditions. 
For official purposes you should select the option with the lowest error, 
ie the CO<sub>2</sub>MPAS set-up that better manages to predict NEDC RPMs at steady state velocity.


#### 25) ``prediction.WLTP``   
Q:    
What is the ``prediction.WLTP`` tab used for?    
A:  
The ``prediction.WLTP`` tab, does not affect the NEDC prediction 
and it is only used to calculate a prediction of the WLTP that is useful to check the CO<sub>2</sub>MPAS calibration/prediction quality. 
In any case, the tab is not to be filled in all cases. 
For normal operation (ie, no particular velocity, gear shifting or bag phases WLTP profile), the tab has to be left empty, 
and the emissions are calculated based on the theoretical WLTP. Only under particular circumstances (capped vehicles, different WLTP velocity profile or GS), 
the ``prediction.WLTP`` tab can be filled with the time, velocity and GS/bag phases so that CO<sub>2</sub>MPAS calculates emissions 
based on the provided velocity profile and/or bag phases and/or gear shifting pattern.   


#### 26) ``OBD Calculated Engine Load  [%]``    
Q:      
What exactly is the Engine Load signal?    
A:  
For engineering purposes you can use the standard engine load signal from the OBD and the instantaneous CO<sub>2</sub> /fuel consumption signal from the measurement. 
The respective function will operate in the same way.
The results you will get will not be the same as the two signals are not the same signal and are not completely proportional (it is computationally impossible to end up with the same result).
For official purposes you cannot use the instantaneous CO<sub>2</sub> /fuel consumption signal as this is not foreseen in the legislation. 
The reason for this is that there is no official standard for a fuel consumption/CO<sub>2</sub>  measurement. 
However the engine load signal is a standardized one and is referenced in regulation so it should exist in all vehicles with OBD.  
The signal refers to the OBD calculated engine load, which in fact is not torque but a normalized indication of the airflow in the engine.
You can find more information about the signal  here (annex 11, page  218, par 2.13):  
http://www.unece.org/fileadmin/DAM/trans/main/wp29/wp29regs/R083r5e.pdf  
Additional information and specifications are also provided in subsequent paragraphs. 


#### 27) ``OBD Calculated Engine Load  [%]``    
Q:      
The formula given for the load is aircharge based, i.e gasoline engines. If the engine is far from  lambda 1 or diesel, then do we have anything more generic to cover all scenarios?  
A:  
1. the R83 does not distinguish between different types of engines so that signal should be available anyway in the OBD.   
2. There could be other signals that might increase the accuracy of CO<sub>2</sub>MPAS, but these are not "standardized" hence couldn't be regulated.  
To our experience, obviously, CO<sub>2</sub>MPAS operates better with a signal that is proportional to fuel consumption, 
however there is no such regulated signal, and CLV is used as a proxy at the moment. 
If you would like to use a signal you already have that might be more relevant, 
please make an official request to us which then we will have to discuss with DG Clima and see if it is legally permissible.


#### 28) Data synchronization   
Q:       
Question concerning Data synchronization to run the CO<sub>2</sub>MPAS tool:  
Our dynamo-meter isn't yet able to synchronize the different data sources, we want to use the synchronization tool within CO<sub>2</sub>MPAS.
The problem is that the measurements of dyno, OBD and the external Ampere-meter for the REESS don't start at the same time.
So we have a time shift of a few seconds between the sources and it is nearly impossible to find the right beginning of each data series to run the sync function in CO<sub>2</sub>MPAS.  
A:  
CO<sub>2</sub>MPAS data sync uses a common signal as a reference. 
What we advise is to use the velocity which is present on the dyno and the obd at the same time. 
In this way you don't need time-aligned signals.   
We understand from what you say that the electric currents are measured in a third logger.   
So the path that we would chose in such a case is the following.
- Can you pass the electric currents signals to a data logger (probably dyno) where velocity is also measured simultaneously? 
If yes then just perform the sync of OBD with dyno using the two velocity signals. This is the best option.
- Can you install a common trigger so that at least the OBD logger and the logger for the currents start logging exactly at the same time? 
If yes then just merge the data of the two logging files in one from the very line and it should be ok. Of course both files should be recorded at the same frequency.
- You can create a fictive signal adding both ``battery_currents`` and ``alternator_currents``. 
Then, you create a step signal out the OBD engine_speeds_out, ``0`` if RPM < idle_engine_speed_median, ``1`` if RPM > idle_engine_speed_median. 
Finally, you try to synchronize the data with reference velocities these two signals. 


#### 29)  Tyre pressure  
Q:      
How to determine Pmax and Pmin for vehicles which have different tyre pressure between front and rear??   
A:   
If min and/or max tire pressure is different for front and rear tires than it shall be calculated as average min and/or average max of front and rear pressures.


#### 30)  Start-Stop activation  
Q:  
Is CO<sub>2</sub>MPAS able to identify Start-Stop activation at speed higher than 0? Input data: In which cycle does Start-stop-activating time is referring to?  
A:  
Model will identify that from WLTP tests. Start-Stop activation time refers to NEDC. 
Find better definitions now in [https://CO<sub>2</sub>MPAS.io/glossary.html#input-file-terminology](https://CO<sub>2</sub>MPAS.io/glossary.html#input-file-terminology)  


#### 31)  Start-Stop activation  
Q:  
The start_stop_activation_time is the time when the Start Stop is available in the point of ECU, 
I mean all the conditions are fulfilled minus the vehicle speed (not equal to 0), 
or it’s when the ISS is active for the first time then engine speed =0 during the NEDC cycle?  
A:  
The start stop activation time declared doesn't have to do with the vehicle speed, 
but with when the SS system is enabled in order to operate the next time the conditions for engine deactivation are met. 
This variable was introduced because some OEMs claimed that their SS system operated already after the first 15km/h plateau of the NEDC 
whereas in most of the cases it was observed that the typical function of the SS took place for the first time only after the first 30km/h plateau of the NEDC.  
Said this, one should be extremely careful about the value declared in this field as it is one of the variables that are subjected to verification in case of random testing.   
If during TA the vehicle is subjected to double testing,  
the authority overlooking the test will control that the SS activation time declared in CO<sub>2</sub>MPAS is not lower than the time elapsed from the start of the NEDC test
 when the engine stops for the first time. 
In case the engine stops for the first time at  t_test > t_declared, 
there might be severe implications on the entire fleet of the specific vehicle manufacturer.


#### 32) ``fuel_type``   
Q:      
I have noticed that in the input file for the CO<sub>2</sub>MPAS  wasn’t been signed for the field “fuel” in the column “comments” any indication for alternative fuel such as LPG.
Am I wrong ? Is the CO<sub>2</sub>MPAS ready for this type of fuel?  
A:  
CO<sub>2</sub>MPAS has no input for "alternative" fuels (CNG,LPG, E85, B100 etc). This is because we have received no test data for actually verifying if the methodology works as expected with these vehicles 
or not.
Theoretically it should work fine if you provide the correct fuel characteristics (heating value, 
grams of CO<sub>2</sub>  per gram of fuel consumed) of the fuel.
You can try the method if you have such data by providing this input and selecting "gasoline" in case your engine is a positive (spark) ignition one, 
or "diesel" if your engine is a compression ignition one.   


#### 33) TA mode / Engineering mode    
Q:  
What is difference between TA mode and normal mode in CO<sub>2</sub>MPAS run    
A:     
In ``TA`` mode CO<sub>2</sub>MPAS simulates the NEDC CO<sub>2</sub>  emission of the given vehicle fully aligned to the WLTP-NEDC correlation Regulation. 
If CO<sub>2</sub>MPAS finds some extra input it will raise a warning and it will not produce any result. 
The same will happen in the case of missing inputs.
The CO<sub>2</sub>MPAS ``engineering mode`` provides the user full control of the tool. 
By using the engineering mode, all the running flags become available for the user. 
Also, the user can provide additional inputs beyond the declaration ones and check their effect on the NEDC CO<sub>2</sub>  prediction. 
The CO<sub>2</sub>MPAS model run in engineering mode, 
is less strict than the type approval mode and therefore it will more likely produce a result/produce error logs that can help understanding why the program is not predicting the NEDC CO<sub>2</sub>  emission.


#### 34)   Applied masses for WLTP  
Q:  
CO<sub>2</sub>MPAS Wiki online: “WLTP test masses in CO<sub>2</sub>MPAS input file (vehicle_mass WLTP-H  and  vehicle_mass WLTP-L) 
correspond to the masses applied on dyno during the test and not to the WLTP theoretical ones…”.
According to the implementing regulation the WLTP test mass is to use.  
A:  
Correct is to use dyno applied inertia (considering also rotational mass in case of 1-axle testing) 
as input for WLTP-H and –L vehicle mass in CO<sub>2</sub>MPAS input template. 
That is now also clarified in regulation Table 1. 


#### 35) Signals for CO<sub>2</sub>MPAS runs.
Q:  
Usage of internal / development signals allowed (if equivalence is shown)?  
A:  
OBD signals are regulated and are the ones to be used. 


#### 36) T1 map 
Q:  
What are the guidelines for T1_map (min RPM, range, official vs. measured, RPM step ...)? 
Full load curve like defined for gear-shifting in GTR? Clear definition / reference necessary.  
A:  
Better description of all input parameters required in the input template is now provided in https://CO<sub>2</sub>MPAS.io/glossary.html. 
Regarding the T1_map only engine speed (RPM) and engine power (kW) are now required parameters. 
The engine maximum speed, the engine speed at maximum power, and the engine maximum power are read from this array. 
In populating this table the same guidelines should be followed as in the case of full load curve defined for gear-shifting in GTR.


#### 37) WLTP class selection     
Q:    
How does CO<sub>2</sub>MPAS select the appropriate WLTP test class? E.g. Would CO<sub>2</sub>MPAS calculate the Power-to-Mass ratio based on the Max Power / Inertia (or similar)?  
A:    
CO<sub>2</sub>MPAS selects the WLTP class to predict by the calculating the power to mass ratio for the vehicle.
The equation used is:   
ratio = 1000.0 * engine_max_power / unladen_mass
where: 
unladen_mass = vehicle_mass - driver_mass
You may see the flow of the calculations here: 
[WLTP_velocities_model](https://CO<sub>2</sub>MPAS.io/_images/dispatcher-fcc114a407f2bc5d83ebb5e51397ffe5838ff37a/calibrate_with_wltp_h/cycle_model/WLTP_cycle_model/WLTP_velocities_model.html)

Then, the boundaries per each class are: 
- class 1: pmr_limits: [0, 22];
- class 2: pmr_limits: [22, 34];
- class 3: pmr_limits: [34, inf].

In case you want to see the prediction of a specific WLTP velocity profile, 
and not the one automatically selected by CO<sub>2</sub>MPAS, 
then, you may use the sheet `prediction.WLTP` in the Input file, 
where you have to insert the specific velocity profile (`velocities`) and the time (`times`) signals.


#### 38) Gear calculation     
Q:  
If WLTP gearing isn’t provided, how does tool calculate gear? From velocity and rpm?  
A:  
Gearing is not an input as it would create a discrepancy between vehicles with A/Ts and M/Ts. 
The model calculates gears automatically from velocity-RPM ratio (from the time series) with a rather complex statistical calculation.
In any case, if you want to predict CO<sub>2</sub>  for the theoretical (reference) WLTP you should provide the gear-shifting as calculated by the Heinz Steven tool (or another implementation of it).


#### 39) Capped cycle    
Q:   
How CO<sub>2</sub>MPAS deals with capped cycle (see slide 7 in the attached file)
- How does the tool react on such cycle?
- To what kind of NEDC should be correlated?  
A:  
In the latest release the CO<sub>2</sub>MPAS input file contains an additional vectorial input for WLTP, which effectively is the ``bag_phases`` 
that is used for emissions sampling at each point in time. 
Providing this input for WLTP cycles together with the other standard vectorial inputs such as speed,engine rpms etc allows CO<sub>2</sub>MPAS to process a "modified" WLTP;  
this happens in the case of capped vehicles where WLTP may last more than 1800 seconds and sub-phases may vary in duration. 
So the model can be calibrated as it would for any normal vehicle.
For the prediction of NEDC we have allowed the possibility to provide as input the respective NEDC velocity profile and gearshifting that applies to the capped vehicle. 
So in this case you as user can provide the velocity profile and gearshifting that is applicable. 
Please note that providing this data for normal vehicles is not allowed.
In theory the above should work fine. However we don't have specific test cases for capped vehicles to assess any possible bugs. 
If you have any such datasets to share with us it would be very helpful for us.  


#### 40) ``final_drive_ratio``      
Q:    
Can I provide ``1`` as the ``final_drive_ratio`` and multiply it instead with the gear ratios? When I try the two methods, I get two different values. Do you know about this issue?   
A:  
Since we have introduced (from v1.5.5) the possibility of having more than 1 final drive for vehicles equipped with dual/variable clutch,
the correct procedure to fill-in the Input file is:
- Vehicles with 1 final drive:
Introduce the appropriate value for the final_drive_ratio in the corresponding cell in the Inputs tab and provide the gear box ratio for each gear in the gear_box_ratios tab.
- Vehicles with more than 1 final drive:
Leave blank the final_drive_ratio cell in the Inputs tab and provide the appropriate final drive ratio and gear ratio for each gear in the gear_box_ratios tab.
Note that the differences you get in CO<sub>2</sub>MPAS prediction on your 2 files are due to a different calibration of the gear box model.
In particular, the different way you input the gear box ratios affect the calculation of the gear box losses/efficiencies which determine different gear box powers and a different prediction of the electrics hence modulating the final CO<sub>2</sub>  prediction.    


#### 41) Current convention   
Q:       
What is the CO<sub>2</sub>MPAS convention regarding current direction?   
A:    
The sign conventions are as follows  
    Alternator:    
        - (+) current that "enters" to the alternator (mainly starting current in our example cases)  
        - (-) current that leaves from the alternator (eg for battery charging)  
     Battery current:     
         - (+) current that "enters" the battery (eg from alternator)  
         - (-) current that "leaves" the battery (to the system)


#### 42) Current convention example    
Q:     
The alternator and Low voltage buttery currents isn’t very clear and can cause wrong results: 
what do you mean for these currents and in particular the correct sign value to be assigned ( positive if depleting ?). 
If the alternator points out 18A in order to maintain state of charge of the low voltage battery and the electric loads are equal to 14A, 
( 4 A are needed for the battery) which is the correct way to fulfill the time history of the currents in the WLTP H/L spreadsheets?  
A:  
The battery and alternator currents should be put as measured during the test and synchronized with the OBD data. 
Current entering has + positive sign, current exiting has  - negative sign. 
The same stands for both alternator and battery. 
So if alternator is charging the battery at 10A its sign should be -10 and the battery current sign should be +10.  


#### 43) Battery behaviour    
Q:    
What is the battery behaviour based on?  
A:   
The battery behaviour is defined based on the input variables (starting SOC of NEDC, WLTP (engineering _mode), 
and the WLTP battery and alternator current signals). 
If you start NEDC from very high SOC ~99% then it is likely that the battery is depleted throughout the cycle until a SOC balance is reached.


#### 44) Current resolution     
Q:  
How does CO<sub>2</sub>MPAS treat the battery current signal?
How about the general signal requirements regarding resolution? Does the precondition information apply to all input signals across all inputs sheets?   
A:  
Battery (and alternator) current signal is very important for CO<sub>2</sub>MPAS function as it is used for proper electrical model calibration, 
calibration of the logic in vehicles featuring BEERS and is linked to specific error messages that will halt the execution of the program under certain circumstances.
For official CO<sub>2</sub>MPAS calculations all variables and their characteristics are defined in the legal text which you can find here (check Annexes):
For the moment CO<sub>2</sub>MPAS accepts also non standard signals (so at different frequencies and resolutions compared to the official ones).  
All signals however must have the same frequency and time-stamp.
Our advice is to prepare your inputs and do your validations according to the official text of the legislation. 

#### 45) Alternator voltage and power   
Q:     
Question regarding the alternator voltage and power. 
There is a range for voltage, which depends on the load (climatic loads, battery charging, HVAC etc.). 
Is there any definition for the nominal value?
A:  
In the information document (Appendix 3 of Annex 1 of EU-WLTP) that you need to provide to TAA/TS before type approval (point 3.2.5.2.2.) information related to nominal output of the alternator (VA). 
These are also values that we ask for.   


#### 46) Battery strategy    
Q:    
What battery strategy is used for CO<sub>2</sub>MPAS NEDC calculation – Battery depletion method or Charge balance method?  
A:    
The initial state of charge is set to 99% for NEDC and 90% for WLTP by default. 
Using the WLTP measured battery and alternator current CO<sub>2</sub>MPAS calculates the a target balance SOC value (eg 88%). 
Battery is depleted in NEDC until the SOC reaches this balance SOC value (eg 88%), 
if it reaches it, and then the CO<sub>2</sub>MPAS enters in charge sustaining mode. 
Of course there are other algorithms that affect the result, 
for example alternator may operate at the initial seconds of the NEDC -alternator initialization-, 
if such a behaviour is identified in the WLTP data.


#### 47) two 12V batteries  
Q:  
Question regarding the WLTP Low-Voltage battery current. 
For specific models we have two 12V batteries, one of them is a normal 12V battery, 
the other one is a back-up battery for the electric parking brake (if the main battery gets flat, this secondary battery can still hold the brake). 
But during normal driving there is also some energy exchange between the two 12V batteries.  
What data to use for input sheet? (e.g. only the primary battery?)  
In WLTP it is possible to measure current for each battery separately, calculate battery energy separately, and then add it up to confirm the overall energy balance. So from WLTP viewpoint it is clearly prescribed in the following regulation formulas how to proceed for type approval.  
<a href="https://www.codecogs.com/eqnedit.php?latex=c&space;=&space;\frac{|\Delta&space;E_{REESS,j}|}{E_{fuel}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c&space;=&space;\frac{|\Delta&space;E_{REESS,j}|}{E_{fuel}}" title="c = \frac{|\Delta E_{REESS,j}|}{E_{fuel}}" /></a>
 
is the electric energy change of REESS i during the considered period j, Wh;  
<a href="https://www.codecogs.com/eqnedit.php?latex=\Delta&space;E_{REESS,j}&space;=&space;\sum_{i=1}^n&space;\Delta&space;E_{REESS,j,i}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\Delta&space;E_{REESS,j}&space;=&space;\sum_{i=1}^n&space;\Delta&space;E_{REESS,j,i}" title="\Delta E_{REESS,j} = \sum_{i=1}^n \Delta E_{REESS,j,i}" /></a>  
<a href="https://www.codecogs.com/eqnedit.php?latex=\Delta&space;E_{REESS,j,i}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\Delta&space;E_{REESS,j,i}" title="\Delta E_{REESS,j,i}" /></a> is the electric energy change of REESS i during the considered period j, Wh;   
For NEDC there is no energy balance for ICEs, but we are not sure of how CO<sub>2</sub>MPAS consider this 12V battery current input and what is expected for us to do.  
A:  
We would suggest that, 
you treat CO<sub>2</sub>MPAS input, in the same spirit as in the WLTP viewpoint. 
If both batteries are connected in parallel, 
so they are under the same voltage, 
you should sum the currents. 
You should keep as battery capacity the primary's one (12V), 
and add in the primary's battery signal, the signal from the second, 
respecting the  sign conventions in regards to the primary: 

CO<sub>2</sub>MPAS Battery Current = Measured primary battery current+Measured Secondary battery current  
sign conventions:  
- (+) current that "enters" the primary battery    
- (-) current that "leaves" the primary battery  


#### 48) two alternators  
Q:  
I am trying to run a 48v system through CO<sub>2</sub>MPAS but there are 2 alternators on the system with 2 different voltages and therefore max powers.  
One is 12v and one is 48v,
The system won’t move the vehicle on its own so cannot be classed as a hybrid.  
The 48v is used for stop start and to charge 48v battery which provides power to the start stop system. It’s simply there to enable stop start to work properly (known as an integrated starter generator)
The other 12v is a standard alternator. 
A:  
In the particular case the advisable way forward would be to record currents of both batteries and alternators. 
Since at the moment CO<sub>2</sub>MPAS does not consider 48 volt systems the alternator and battery currents of the 48 volt system will have to be multiplied by  a factor of 4.  
CO<sub>2</sub>MPAS input current_i = Measured Current 12V system_i + 4* Measured current 48V system _i    
where i —> battery or alternator    
Nominal voltage should remain the voltage of your low-voltage alternator    
CO<sub>2</sub>MPAS battery capacity = capacity battery 13V + 4*capacity battery 48V    