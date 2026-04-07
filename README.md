# Smart Microgrid Energy Management using Machine Learning

## Overview

This project focuses on building a **smart microgrid energy management system** using machine learning and data analysis techniques.  
The goal is to simulate how a local microgrid can intelligently manage **load demand, solar generation, battery storage, and grid interaction** to optimize energy usage and reduce dependence on the main grid.

The project combines **Electrical Engineering concepts (power systems, microgrids, energy flow)** with **Data Science and Machine Learning (forecasting, simulation, decision systems)**.

This project demonstrates how AI and data-driven methods can be applied to **modern smart grids and renewable energy systems**.

---

## Problem Statement

Traditional power systems rely heavily on centralized grids and lack intelligent decision-making for renewable integration.

Key challenges:

- Load demand varies throughout the day
- Solar generation is intermittent
- Battery storage must be managed efficiently
- Grid import/export decisions must be optimized
- Energy planning requires predictive insights

The objective of this project is to build a **data-driven smart microgrid system** that:

- forecasts electricity demand
- predicts solar generation
- simulates battery and grid behavior
- makes intelligent energy decisions
- provides insights for microgrid planning

---

## Project Objectives

- Perform data analysis on energy consumption patterns
- Forecast electricity load using time series modeling
- Simulate solar power generation
- Build a microgrid energy simulation
- Implement battery charge/discharge logic
- Design a smart decision system for grid interaction
- Generate energy planning insights

---

## Project Structure
smart-microgrid-ml/

data/
processed/

notebooks/
- 01_data_collection.ipynb
- 02_load_forecasting.ipynb
- 03_weather_integration.ipynb
- 04_weather_forecasting.ipynb
- 05_Smart_Microgrid_insights.ipynb
- 06_solar_Forecasting.ipynb
- 07_microgrid_simulation.ipynb
- 08_microgrid_decision_system.ipynb
- 09_final_microgrid_analysis.ipynb

outputs/
graphs/

README.md

requirements.txt

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Statsmodels
- Jupyter Notebook

---

## Methodology

### 1. Data Loading and Cleaning
- Energy consumption data was processed
- Time-based features were extracted
- Missing values and inconsistencies handled

### 2. Exploratory Data Analysis
- Load demand patterns analyzed
- Temperature correlation studied
- Seasonal behavior observed
- Peak hour demand identified

### 3. Load Forecasting
- Time series forecasting model built
- Predicted future electricity demand
- Generated `final_predictions.csv`

### 4. Solar Generation Simulation
- Simulated solar power generation
- Modeled day-night production cycles
- Generated `solar_predictions.csv`

### 5. Microgrid Simulation
- Combined load and solar data
- Modeled energy flow inside microgrid
- Grid interaction simulated
- Generated `microgrid_simulation.csv`

### 6. Smart Decision System
Energy decisions made based on:

- solar supply
- load demand
- battery level
- grid availability

Decision outputs:

- Import from Grid
- Export to Grid
- Charge Battery
- Discharge Battery

Generated `microgrid_decision_system.csv`


### 7. Final Analysis
- Solar vs Load comparison
- Battery behavior
- Grid usage
- Microgrid energy planning insights

---

## Results

### Solar vs Load

![Solar vs Load](outputs/plots/Solar_v_Load.png)

### Energy Balance

![Energy Balance](outputs/plots/energy_balance.png)

### Battery Level

![Battery](outputs/plots/battery_level.png)

### Solar Supply vs Load Demand

The system shows how solar generation varies compared to electricity demand and highlights the need for battery and grid balancing.

### Smart Microgrid Decisions

Energy decisions include:

- Importing power when demand exceeds supply
- Exporting power when solar is high
- Charging battery during surplus
- Discharging battery during peak demand

This demonstrates intelligent microgrid behavior.

---

## Key Insights

- Solar alone cannot meet continuous demand
- Battery helps stabilize energy supply
- Grid import is required during peak hours
- Solar surplus can be exported
- Smart decision systems improve energy efficiency

This shows the importance of **AI-driven microgrid management**.

---

## Future Improvements

- Real solar and load datasets
- Weather-based solar prediction
- SARIMA or LSTM forecasting
- Reinforcement learning for grid decisions
- Real-time smart grid simulation
- Electricity price optimization

---

## Applications

- Smart grids
- Renewable energy systems
- Energy analytics
- Power system planning
- Microgrid optimization
- Energy AI research

---

## Author

Ayush  
Electrical Engineering Student  
NIT Hamirpur  

Interested in:

- Energy AI
- Smart Grids
- Power Systems
- Machine Learning in Energy

---

## How to Run

Install dependencies:
pip install -r requirements.txt


Run notebooks in order:


notebook 1 → notebook 9


All outputs will be generated in:


data/processed

outputs/graphs


---

## Research Objective

To develop an intelligent smart microgrid energy management system 
that integrates load forecasting, solar generation prediction, 
battery storage simulation, and grid interaction for efficient 
renewable energy utilization and energy planning.


## Conclusion

This project demonstrates how **machine learning and data analysis can be integrated with power systems to build intelligent microgrid solutions**.

It showcases practical implementation of **Energy AI concepts** and provides a foundation for future smart grid and renewable energy research.
