# Hybrid Modeling of the Oulu Borehole Heat Exchanger and Ground-Source Heat Pump in Simulink

A hybrid MATLAB/Simulink model integrating a data-driven borehole heat exchanger (BHE) surrogate with a physics-based ground-source heat pump (GSHP) model and a temperature-dependent coefficient of performance (COP).

**Author:** Pouya Zahadat  
**Affiliation:** University of Oulu, Finland  
**Project status:** Research prototype under development

## Overview

This project develops a predictive simulation component for the digital twin of the Oulu geothermal heating system. The model couples the transient thermal response of a BHE with the operation of a demand-driven heat pump to estimate source-side temperatures, geothermal heat extraction, electrical power consumption, and heat pump efficiency under varying operating conditions.

The hybrid architecture combines a recursive autoregressive feedforward neural network (ARX–FFNN), trained using experimental operational data, with thermodynamic energy balances and a Carnot-inspired variable-COP model. The coupled model is intended to support scenario analysis, energy management, and future model predictive control (MPC) applications.

## System architecture

![Hybrid BHE–GSHP system architecture](system_schematic.png)

The Simulink model consists of five main components:

| Component | Function |
| --- | --- |
| Recursive BHE surrogate | Predicts the BHE outlet temperature using a 15–3–1 ARX–FFNN and four preceding samples of flow, inlet temperature, and outlet temperature. |
| Heating demand model | Calculates the required heating power from demand-side volumetric flow and temperature difference. |
| Variable COP model | Estimates heating COP using the predicted BHE outlet temperature and heating supply temperature. |
| Heat pump model | Calculates electrical power, evaporator heat extraction, and the next BHE inlet temperature using energy balances. |
| Unit Delay | Feeds the calculated inlet temperature back to the BHE at the next 600-second simulation step and prevents an algebraic loop. |

The original experimental operational data have a temporal resolution of 10 minutes. The same resolution is adopted by the neural network and the discrete Simulink model. The first four measured BHE outlet temperatures initialize the recursive model; autonomous prediction begins at sample index 4 (2400 s).

## Model inputs and outputs

### External inputs

| Input | Symbol | Unit |
| --- | --- | --- |
| BHE-side volumetric flow rate | V_BHE | L/s |
| Heating supply temperature | T_supply | °C |
| Demand-side temperature difference | ΔT_d | K |
| Demand-side volumetric flow rate | V_d | L/s |

### Outputs and monitored variables

| Variable | Symbol | Unit |
| --- | --- | --- |
| Electrical power consumption | P_el | kW |
| Evaporator heat extraction rate | Q_evap | kW |
| Heating demand | Q_demand | kW |
| BHE inlet temperature | T_in | °C |
| BHE outlet temperature | T_out | °C |
| Coefficient of performance | COP | — |

Electrical power and evaporator heat extraction are the two root-level Simulink outputs. The remaining variables are available through monitoring scopes.

## Mathematical formulation

The heating demand is calculated from the demand-side water energy balance:

$$\dot Q_d=\max(0,\rho_w c_{p,w}\dot V_d\Delta T_d)$$

The heat pump COP is estimated using a Carnot-inspired correlation:

$$\mathrm{COP}_k=\eta\frac{T_{\mathrm{supply},k}+273.15}{T_{\mathrm{supply},k}-\widehat T_{\mathrm{out},k}}$$

The effective efficiency factor is approximately 0.494, selected to reproduce an assumed reference COP of 4 at a supply temperature of 45 °C and BHE outlet temperature of 5.74 °C.

The heat pump energy balances are:

$$P_{\mathrm{el},k}=\frac{\dot Q_{d,k}}{\mathrm{COP}_k}$$

$$\dot Q_{\mathrm{evap},k}=\dot Q_{d,k}-P_{\mathrm{el},k}$$

$$T_{\mathrm{in},k+1}=\widehat T_{\mathrm{out},k}-\frac{\dot Q_{\mathrm{evap},k}}{\rho_s c_{p,s}\dot V_{s,k}}$$

Here, the source-side fluid is represented by constant brine properties, while the demand-side fluid is represented by constant water properties. The complete neural network formulation and modeling assumptions are documented in the accompanying manuscript.

## Repository contents

The following layout is recommended. Keep the simulation dependencies in the model directory or on the MATLAB path. The diagram and README should be in the same directory for the image link above to work.

```text
Oulu-BHE-GSHP-Simulink/
├── README.md
├── Oulu_digital_twin_Carnot_based_COP_1.slx
├── ARX_Delta_FFNN_15_3_1_for_MATLAB.mat
├── Oulu_all_sets.xlsx
├── system_schematic.png
└── Oulu_BHE_Manuscript_12pt_Affiliation.pdf
```

| File | Description |
| --- | --- |
| `Oulu_digital_twin_Carnot_based_COP_1.slx` | Integrated Simulink model with variable COP. |
| `ARX_Delta_FFNN_15_3_1_for_MATLAB.mat` | Required trained network parameters and normalization coefficients. |
| `Oulu_all_sets.xlsx` | Experimental data used by the current model for measured outlet-temperature initialization. |
| `system_schematic.png` | System architecture diagram. |
| `Oulu_BHE_Manuscript_12pt_Affiliation.pdf` | Technical manuscript describing methodology, simulation settings, results, and limitations. |

The MAT file and initialization data must be supplied before running the model. If the experimental dataset cannot be distributed, use an authorized initialization dataset and update the From Spreadsheet block accordingly.

## Requirements

- MATLAB and Simulink. The supplied SLX model was saved in MATLAB R2025a; use R2025a or a compatible later release.
- The trained ARX–FFNN MAT file required by the MATLAB Function block.
- The experimental initialization spreadsheet or an appropriately configured replacement.

## Running the model

1. Download or clone the repository.
2. Open MATLAB and set the current folder to the repository directory.
3. Make sure the required MAT file and spreadsheet are available to the model.
4. Run the following initialization code to create the prescribed external input matrix in the MATLAB workspace.

```matlab
%% Simulation settings
Ts = 600;
Tsim = 86400;
t = (0:Ts:Tsim)';
N = length(t);

%% BHE-side flow rate [L/s]
Q_BHE = 1.25 * ones(N,1);

%% Heating supply temperature [deg C]
T_supply = 40 * ones(N,1);
T_supply(t >= 4*3600)  = 45;
T_supply(t >= 10*3600) = 40;
T_supply(t >= 16*3600) = 45;
T_supply(t >= 22*3600) = 40;

%% Demand-side flow rate [L/s]
Q_demand_flow = 0.8 * ones(N,1);
Q_demand_flow(t >= 5*3600)  = 1.0;
Q_demand_flow(t >= 13*3600) = 0.6;
Q_demand_flow(t >= 21*3600) = 0.9;

%% Demand-side temperature difference [K]
Delta_T = 8 * ones(N,1);
Delta_T(t >= 6*3600)  = 10;
Delta_T(t >= 12*3600) = 6;
Delta_T(t >= 18*3600) = 9;

%% External input matrix: time + four input signals
InputData = [t, Q_BHE, T_supply, Delta_T, Q_demand_flow];

%% Open the Simulink model
open_system('Oulu_digital_twin_Carnot_based_COP_1');
```

5. In **Model Settings > Solver**, use a fixed-step discrete solver, a step size of `600` s, and a stop time of `86400` s.
6. In **Model Settings > Data Import/Export**, enable external input and specify `InputData` as the input matrix. Keep the column order shown above to match the four root inports.
7. Run the simulation and inspect the output signals and monitoring scopes.

Alternatively, after configuring the model, launch the simulation from MATLAB:

```matlab
simOut = sim('Oulu_digital_twin_Carnot_based_COP_1');
```

## Example case study: 24-hour transient operation

The example evaluates the coupled model under changing demand-side operating conditions and heating supply temperature, while keeping the BHE flow constant.

| Parameter | Value |
| --- | --- |
| Simulation duration | 24 h |
| Sampling interval | 600 s (10 min) |
| BHE volumetric flow rate | 1.25 L/s |
| Heating supply temperature | 40–45 °C |
| Demand-side flow rate | 0.6–1.0 L/s |
| Demand-side temperature difference | 6–10 K |
| Peak prescribed heating demand | 41.8 kW |

The final variable-COP simulation produced an approximate COP range of 3.63–4.51, based on the available Scope plot. This illustrates the response of the modeled heat pump to changing source and supply temperatures. The transient inputs are synthetic operating profiles, not measured building demand. These results demonstrate model functionality rather than independent experimental validation.

## Current limitations and future development

- Calibrate the COP correlation against measured heat pump performance or manufacturer data.
- Include heat pump capacity, source-flow and brine-temperature limits, and unmet heating demand.
- Account for circulation-pump power, standby consumption, and part-load behavior.
- Improve initialization using fully measured input and output histories.
- Validate recursive predictions and energy consumption against independent experimental data.
- Integrate the model into a broader digital twin framework for energy management and MPC.

The current version is a research simulation model, not a fully validated real-time digital twin or an operational control system.

## Author and affiliation

**Pouya Zahadat**  
University of Oulu, Finland

## Citation

If you use this work, please cite the repository and the accompanying manuscript:

Zahadat, P. (2026). *Hybrid modeling of a borehole heat exchanger and ground-source heat pump in Simulink*. University of Oulu, Finland. Research manuscript and associated MATLAB/Simulink model.

## License and data availability

No license is specified here. Reuse and redistribution of the code, model parameters, manuscript, and experimental data are subject to the applicable permissions and any license subsequently adopted by the repository owner.
