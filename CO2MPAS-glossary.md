## Glossary of terms used in CO<sub>2</sub>MPAS.  

## Generic terms

* **``NEDC``:** New European Driving Cycle
* **``WLTP``:** Worldwide harmonized Light vehicles Test Procedures
* **``reproducibility``:** Note that differences in the output of CO2MPAS between 2 identical runs (same computer, same input file, same flags) may occur due to the rounding of decimals > 12th position.
* **Hash-ID:** A very big number usually expressed in hexadecimal form that can be generated cryptographically from any kind of e-file based exclusively on its contents; even if a single bit of the file changes, its hash-id is guaranteed to be very different.
* **electronic-file (e-file):** any information stored in electronic form that constitute the input or output of some software application.
* **Git:** An an open-source version control system use for software development that organizes files in version folders, stored based on their SHA1 hashes.  It is distributed, in the sense that any git installation can communicate and exchange files and versions with any other installation.
* **Git DB:** The git repository maintained by `dice` command that collects all files and reports generated during the Type Approving process with Co2mpas.  It is created by the TS and must be sent to the TAA.  Any *hash-ids* generated in the mean time are retrieved by this repo.
  Alternative/related names: **Hash DB, Git repo DB, Git repo, Git db**
* **IO:** Input/Output; when referring to a software application, we mean the internal interfaces that read and write files and streams of data from devices, databases or other external resources.
* **OEM:** Original Equipment Manufacturers, i.e. Vehicle manufacturer 
* **SHA1:** A fast and secure hashing algorithm with 160bit numbers (20 bytes, 40 hex digits), used also by *Git*.
  Example:

       SHA1(“Hi VECTO”) = 911907f21baea8215a38a10396403bd7cd81bddf

* **Dice:** The CO2MPAS application responsible for producing a sampling flag that defines whether a Vehicle has to undergo a physical testing under NEDC (in addition to NEDC).
  Alternative/related names: **dice application, sampling application, dice command**

  
## Reports & exchanged files

* **output summary report:** The excel-sheet conveying possibly confidential information to the TAAs whether a co2mpas for a vehicle was successful, and what was the key results.
  Alternative/related names: **output summary sheet, summary sheet, output summary report, summary report**
* **dice report:** The excel-sheet containing non-confidential information to be communicated with a timestamped email to CLIMA, JRC, TAAs to the TAAs, to receive the sampling flag whether to run a real NEDC test.
  Alternative/related names: **dice email, sampling response, sampling flag**


## Input file version
* **``fuel_type``:** diesel, gasoline, LPG, NG or biomethane, ethanol(E85), biodiesel
* **``engine_fuel_lower_heating_value``:** Lower heating value of fuel used in the test
* **``fuel_carbon_content_percentage``:** The amount of carbon produced when a gram of fuel is burned
* **``ignition_type``:** Positive ignition or compression ignition
* **``engine_capacity``:** The total volume of all the cylinders in cubic meters
* **``engine_stroke``:**  A stroke refers to the full travel of the piston along the cylinder, in either direction  
* **``target.engine_max_power``:** Engine nominal power [kW/min]. This is the maximum power of the T1 map 
* **``target.engine_speed_at_max_power``:** Engine nominal speed [RPM]. This is the engine speed at engine nominal power of the T1 map.
* **``engine_max_speed``:** Engine max speed [RPM]. This is the  maximum engine speed allowed by the engine.
* **``target.engine_max_torque``:** Engine nominal torque [Nm/min].  This is the engine torque at engine nominal power of the T1 map.
* **``idle_engine_speed_median``:** Idle engine speed [RPM] at warm conditions.
* **``engine_idle_fuel_consumption``:** Idle fuel consumption of the vehicle in warm conditions. What is the idling fuel consumption of the vehicle when velocity is 0, Start-stop system is disengaged, and battery SOC is at balance conditions?
* **``final_drive_ratio``:** Final drive ratio, if included in the gearbox ratios put 1. If a car has two different final drive ratios please set this variable to 1 and provide the total ratios in gear_box_ratios tab.
* **``tyre_code``:** Tyre code of the tyres used in the WLTP test (_e.g.,P195/55R16 85H_)
* **``gear_box_type``:** Gearbox type: _automatic/manual/CVT_
* **``start_stop_activation_time``:** Start/stop activation time elapsed from test start, how many seconds after the NEDC test the _S/S_ system is expected to be enabled.
* **``alternator_nomimal_voltage``:** Alternator nomimal voltage.
* **``alternator_nomimal_power``:** Alternator maximum power.
* **``battery_capacity``:** Battery capacity.
* **``initial_temperature.WLTP-H``:** Initial temperature of the test cell during WLTP-H test. _Default value = 23 C_
* **``initial_temperature.WLTP-L``:** Initial temperature of the test cell during WLTP-L test. _Default value = 23 C_
* **``alternator_efficiency``:** Average alternator efficiency as declared by the manufacturer, if not provided equal to _default value=0.67_
* **``target.velocity_speed_ratios``:** Optional -Constant velocity speed ratios of the gear box 
* **``gear_box_ratios``:** Gear box ratios [_ratio gear 1, ratio gear 2, ..._] _see relevant sheet(gear_box_ratios)_
* **``full_load_speeds``:** T1 max speed. See relevant sheet (T1_map)
* **``full_load_torques``:** T1 max torque. See relevant sheet (T1_map)
* **``full_load_powers``:** T1 max power. See relevant sheet (T1_map)


## Road loads
* **``vehicle_mass.WLTP-H``:** Dyno applied mass [kg]
* **``f0.WLTP-H``:** F0 road load coefficient WLTP-H. Rolling resistance force [N], when angle_slope==0
* **``f1.WLTP-H``:** F1 road load coefficient WLTP-H. Defined by Dyno procedure [N/(km/h)].
* **``f2.WLTP-H``:** F2 road load coefficient WLTP-H. As used in the Dyno and defined by respective guidelines [N/(km/h) \exp(2)].
* **``vehicle_mass.WLTP-L``:** Dyno applied mass [kg]
* **``f0.WLTP-L``:** F0 road load coefficient WLTP-L. Rolling resistance force [N], when angle_slope==0
* **``f1.WLTP-L``:** F1 road load coefficient WLTP-L. Defined by Dyno procedure [N/(km/h)].
* **``f2.WLTP-L``:** F2 road load coefficient WLTP-L. As used in the Dyno and defined by respective guidelines [N/(km/h)^2].
* **``vehicle_mass.NEDC-H``:** Dyno applied mass [kg].
* **``f0.NEDC-H``:** F0 road load coefficient NEDC-H. Rolling resistance force [N], when angle_slope==0
* **``f1.NEDC-H``:** F1 road load coefficient NEDC-H. Defined by Dyno procedure [N/(km/h)].
* **``f2.NEDC-H``:** F2 road load coefficient NEDC-H. As used in the Dyno and defined by respective guidelines [N/(km/h)^2].
* **``vehicle_mass.NEDC-L``:** Dyno applied mass [kg]
* **``f0.NEDC-L``:** F0 road load coefficient NEDC-L. Rolling resistance force [N], when angle_slope==0
* **``f1.NEDC-L``:** F1 road load coefficient NEDC-L. Defined by Dyno procedure [N/(km/h)].
* **``f2.NEDC-L``:** F2 road load coefficient NEDC-L. As used in the Dyno and defined by respective guidelines [N/(km/h)^2].


## Targets

* **``co2_emissions_low.WLTP-H``:** Phase low, CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded WLTP-H test measurements. 
* **``co2_emissions_medium.WLTP-H``:** Phase medium, CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded WLTP-H test measurements.
* **``co2_emissions_high.WLTP-H``:** Phase high, CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded WLTP-H test measurements.
* **``co2_emissions_extra_high.WLTP-H``:** Phase extra high, CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded WLTP-H test measurements.
* **``co2_emissions_low.WLTP-L``:** Phase low, CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded WLTP-L test measurements.
* **``co2_emissions_medium.WLTP-L``:** Phase medium, CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded WLTP-L test measurements.
* **``co2_emissions_high.WLTP-L``:** Phase high, CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded WLTP-L test measurements.
* **``co2_emissions_extra_high.WLTP-L``:** Phase extra high, CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded WLTP-L test measurements.
* **``target.co2_emission_UDC.NEDC``:** Optional -UDC CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded NEDC-H test measurements.
* **``target.co2_emission_EUDC.NEDC``:** Optional -EUDC CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded NEDC-H test measurements.
* **``target.co2_emission_value.NEDC``:** Optional -NEDC CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded NEDC-H test measurements.
* **``target.co2_emission_UDC.NEDC-L``:** Optional -UDC CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded NEDC-L test measurements.
* **``target.co2_emission_EUDC.NEDC-L``:** Optional -EUDC CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded NEDC-L test measurements.
* **``target.co2_emission_value.NEDC-L``:** Optional -NEDC CO2 emissions bag values [gCO2/km], not corrected for RCB, not rounded NEDC-L test measurements.


## Drive mode

* **``n_wheel_drive.WLTP-H``:** Specify 2-wheel driving or 4-wheel driving WLTP-H test (_default:2_)
* **``n_wheel_drive.WLTP-L``:** Specify 2-wheel driving or 4-wheel driving WLTP-L test (_default:2_)
* **``n_wheel_drive.NEDC-H``:** Specify 2-wheel driving or 4-wheel driving NEDC-H test (_default:2_)
* **``n_wheel_drive.NEDC-L``:** Specify 2-wheel driving or 4-wheel driving NEDC-L test (_default:2_)


## Technologies   

* **``engine_is_turbo``:** Is the engine equipped with any kind of charging system? _0=No | 1=Yes (default:1)_   
* **``has_start_stop``:** Does the vehicle has start-stop system? _0=No | 1=Yes (default:1)_
* **``has_energy_recuperation``:** Does the vehicle have energy recuperation technologies? _0=No | 1=Yes (default:1)_
* **``has_torque_converter``:** Does the vehicle use torque converter? _(default:0 if gear_box_type=='manual', else 1)_
* **``fuel_saving_at_strategy``:** Setting this value to _1_ will allow the correlation tool to use a higher gear at constant speed driving than in case of transient conditions. _0=No | 1=Yes (default:1)_
* **``engine_has_variable_valve_actuation``:** Does the engine feature variable valve actuation? Variable Valve Actuation (VVA) includes a range of technologies which are used to enable variable valve event timing, duration and/or lift. The term as set includes Valve Timing Control (VTC)—also referred to as Variable Valve Timing (VVT) systems and Variable Valve Lift (VVL) or a combination of these systems (phasing, timing and lift variation). _0=No | 1=Yes_
* **``has_gear_box_thermal_management``:**  The specific technology option applies only to vehicles in which the temperature of the gearbox is regulated from the vehicle's cooling circuit using a heat-exchanger, heating storage system or other methods for directing engine waste-heat to the gearbox. Gearbox mounting and other passive systems (encapsulation) should not be considered. Default:0.  
* **``has_lean_burn``:** Does the engine use lean burn? _0=No | 1=Yes_
* **``engine_has_cylinder_deactivation``:** Does the engine feature a cylinder deactivation system? This technology allows the deactivation of one or more cylinders under specific conditions predefined in CO2MPAS code. The implementation in CO2MPAS allows to use different deactivation ratios. So in the case of an 8-cylinder engine a 50% deactivation (4 cylinders off) or a 25% deactivation ratio (2 cylinders off) are plausible. CO2MPAS selects the optimal ratio at each point from the plausible deactivation ratios provided by the user.. The user cannot alter the deactivation strategy. _0=No | 1=Yes_
* **``has_exhausted_gas_recirculation``:** Does the vehicle have an external EGR system? _0=No | 1=Yes_
* **``has_particle_filter``:** Does the vehicle have a particle filter? _0=No | 1=Yes_
* **``has_selective_catalytic_reduction``:** Does the vehicle have a SCR system? _0=No | 1=Yes_
* **``has_nox_storage_catalyst``:** Does the vehicle have a NOx storage catalyst? _0=No | 1=Yes_


## Dyno - Vehicle configuration

* **``n_dyno_axes.WLTP-H``:** Number of rotating axis of the dyno, _Default:2_
* **``n_dyno_axes.WLTP-L``:** Number of rotating axis of the dyno, _Default:2_
