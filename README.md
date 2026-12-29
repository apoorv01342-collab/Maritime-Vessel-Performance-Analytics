

# Maritime-Vessel-Performance-Analytics
Power BI maritime analytics portfolio analyzing fleet fuel efficiency, vessel performance, carbon intensity, and slow-steaming scenarios using DAX and interactive dashboards.
Maritime Vessel Performance Analytics
Power BI | DAX | Maritime Operations | Fuel Efficiency | Carbon Intensity
1. Project Overview

Maritime Vessel Performance Analytics is an interactive Power BI portfolio project designed to analyze vessel fuel consumption, operational efficiency, carbon intensity, and potential bunker savings through speed optimization.

The project combines maritime engineering principles with business intelligence techniques to support data-driven fleet performance monitoring.

It consists of three interactive dashboards:

Fleet Executive Overview
Hull Fouling & Weather Analysis
Slow-Steaming Simulator

The analysis demonstrates how operational noon-report data can be transformed into actionable performance indicators using Power BI, DAX, and dimensional data modelling.

2. Business Objectives

The project addresses five maritime operational questions:

How does actual main-engine fuel consumption compare with vessel-specific reference consumption?
Which vessels exhibit higher fuel consumption relative to their expected baseline?
How do vessel speed and weather conditions relate to fuel-consumption rates?
Can increasing propeller slip indicate potential vessel-performance deterioration?
What potential bunker savings could result from reduced operating speeds?

The project also monitors carbon intensity using a DWT-based capacity-distance indicator.

3. Dataset Description

The Power BI model contains 7,538 noon-report records and a vessel dimension containing 12 vessels.

Main Data Tables
Table	Description
Fact_NoonReports	Vessel operational and fuel-consumption records
Dim_Vessel	Vessel particulars and performance baselines
Dim_Voyage	Voyage-related attributes
Dim_Date	Calendar attributes for time-based analysis
Speed Reduction Knots	What-if parameter for speed simulation
_Measures	DAX calculations and performance indicators
Key Dataset Fields

Operational data

Vessel IMO number
Voyage ID
Report date
Distance travelled (NM)
Average speed (knots)
Steaming hours
Main-engine fuel consumption (MT)
Auxiliary-engine MGO consumption (MT)
Beaufort Scale
Propeller slip (%)

Vessel particulars

Vessel name and type
Deadweight tonnage (DWT)
Design speed
Baseline fuel consumption (MT/day)
Last dry-dock date

The dataset supports analysis across multiple vessel categories, including bulk carriers, Capesize bulk carriers, MR tankers, and Aframax tankers.

4. Dashboard Architecture
Dashboard 1: Fleet Executive Overview

Provides a consolidated view of fleet performance.

Key performance indicators:

Total Fuel Consumption (MT)
Fuel Variance (MT)
Net Fuel Variance Value ($)
Attained Carbon Intensity Indicator
Illustrative CII Rating Band

Features:

Year filtering
Vessel-type filtering
Cargo-condition filtering
Fuel variance by vessel
Carbon-intensity trends
Detailed vessel performance tables
Fixed and speed-adjusted expected-fuel comparisons

Business value:

Supports identification of vessels with fuel consumption above or below reference baselines.

Dashboard 2: Hull Fouling & Weather Analysis

Examines operational performance indicators potentially associated with weather conditions and vessel deterioration.

Key features:

Main-engine fuel consumption rate (MT/day)
Vessel speed versus fuel-rate scatter chart
Beaufort Scale comparisons
Calm-weather propeller slip trends
Monthly observation counts
Vessel-level filtering

Calm-weather slip analysis uses records with Beaufort Scale ≤ 4.

Important limitation:

Increasing propeller slip may indicate potential performance deterioration, but it does not independently establish hull fouling.

Further analysis would require controlling for vessel loading, engine RPM, currents, propeller condition, and other operating factors.

Dashboard 3: Slow-Steaming Simulator

An interactive what-if simulation designed to estimate the effects of reduced vessel speed on main-engine fuel consumption.

Interactive features:

Speed-reduction slider
Simulated average speed
Simulated main-engine fuel consumption
Projected bunker savings
Actual versus simulated fuel comparisons by vessel

The simulator uses a simplified fixed-distance fuel model:

F_{simulated}=F_{actual}\left(\frac{V_{simulated}}{V_{actual}}\right)^{1.8}

The exponent of 1.8 is an illustrative modelling assumption.

The simulation also applies an 8-knot minimum-speed constraint without increasing speeds already below that threshold.

Illustrative Simulation Results

At a speed reduction of 0.60 knots, the dashboard displayed:

Metric	Result
Original Average Speed	13.46 knots
Simulated Average Speed	12.86 knots
Original ME Fuel	226.56K MT
Simulated ME Fuel	208.77K MT
Projected Bunker Savings	$11.03M

These are scenario-based estimates calculated using an assumed bunker price of $620/MT.

They should not be interpreted as verified realized savings or a complete voyage-cost optimization.

5. Key DAX Calculations
   
Total Fuel Consumption:

Total Fuel (MT) =
SUM(Fact_NoonReports[ME_FO_MT])
+
SUM(Fact_NoonReports[AE_MGO_MT])

Main-Engine Fuel Rate:

ME Fuel Consumption (MT/Day) =
DIVIDE(
    SUM(Fact_NoonReports[ME_FO_MT]) * 24,
    SUM(Fact_NoonReports[Steaming_Hours])
)

Expected Main-Engine Fuel Consumption:
Expected ME Fuel (MT) =
SUMX(
    Fact_NoonReports,
    RELATED(Dim_Vessel[Baseline_FO_Per_Day])
        * (Fact_NoonReports[Steaming_Hours] / 24)
)


Fuel Variance (MT) = 
SUM(Fact_NoonReports[ME_FO_MT] -[Expected ME Fuel(MT)]


Carbon Dioxide Emissions
CO2 Emissions (MT) =
SUM(Fact_NoonReports[ME_FO_MT]) * 3.114
+
SUM(Fact_NoonReports[AE_MGO_MT]) * 3.206

Carbon Intensity Indicator
Attained CII =
DIVIDE(
    [CO2 Emissions (MT)] * 1000000,
    [Total Transport Work (DWT-NM)]
)

This produces a DWT-based carbon-intensity indicator expressed in g CO₂/(DWT × NM).

The dashboard uses illustrative rating thresholds rather than claiming official IMO compliance ratings.


6. Technical Skills Demonstrated

Power BI

1 Interactive dashboard development
2 Data modelling and relationships
3 Slicer configuration
4 Cross-filtering
5 KPI visualizations
6 Time-series analysis
7 Scenario simulation

DAX

1 CALCULATE
2 SUMX
3 RELATED
4 DIVIDE
5 SWITCH
6 SELECTEDVALUE
7 POWER
8 Filter-context calculations

Maritime Domain Knowledge

1 Main-engine and auxiliary-engine fuel consumption
2 Vessel speed-performance relationships
3 Fuel-consumption normalization
4 Propeller slip analysis
5 Weather-related performance monitoring
6 Carbon-intensity calculations
7 Slow-steaming scenario modelling


7. Key Analytical Findings

The project demonstrates that:

Vessel-specific reference baselines provide a useful starting point for fuel-performance monitoring.
Speed-adjusted expected-fuel calculations can produce materially different variance estimates from fixed daily baselines.
Fuel consumption should be normalized by operating duration when comparing performance across reporting periods.
Calm-weather propeller slip can provide a potential deterioration signal, subject to further operational validation.
Reduced operating speeds can produce modelled main-engine fuel savings under the selected assumptions.
Carbon-intensity indicators require careful interpretation, particularly when applying illustrative fleet benchmarks.
8. Limitations and Assumptions

The following limitations apply:

The simulator uses a simplified speed-fuel relationship.
Bunker prices are assumed rather than linked to actual procurement records.
Vessel-specific fuel baselines are treated as reference values.
Fuel-rate comparisons do not fully normalize weather and loading effects.
Propeller slip trends are not conclusive evidence of hull fouling.
CII rating bands are illustrative and are not official IMO ratings.
Simulation outputs exclude several operational and commercial factors, including the financial effects of longer voyage durations.


9. Project Structure

Recommended GitHub repository structure:

Maritime-Vessel-Performance-Analytics/
│
├── README.md
│
├── PowerBI/
│   └── Maritime_Vessel_Performance_Analytics.pbix
│
├── Screenshots/
│   ├── Fleet_Executive_Overview.png
│   ├── Hull_Fouling_Weather_Analysis.png
│   └── Slow_Steaming_Simulator.png
│
└── Documentation/
    └── Methodology_and_Assumptions.md

    
10. Future Enhancements

Potential improvements include:

Vessel-specific speed-power performance curves
Weather-normalized fuel-consumption analysis
Hull-performance deterioration monitoring
Voyage-level fuel-efficiency comparisons
More detailed carbon-intensity calculations
Official IMO CII rating methodology
Dynamic bunker-price scenario analysis
Commercial assessment of slow-steaming impacts
11. Project Applications

This project demonstrates skills relevant to:

Vessel Performance Engineer
Fleet Performance Analyst
Maritime Data Analyst
Marine Operations Analyst
Power BI Analyst
Maritime Sustainability Analyst

It combines practical marine engineering knowledge with data analytics to support operational performance monitoring and decision-making.

---

## 📊 Dashboard Screenshots

### 1. Fleet Executive Overview

![Fleet Executive Overview](Analytics%20screenshots%20folder/Fleet_executive_overview.png)

### 2. Hull Fouling & Weather Analysis

![Hull Fouling and Weather Analysis](Analytics%20screenshots%20folder/Hull%20fouling%20%26%20weather%20analysis.png)

### 3. Slow-Steaming Simulator

![Slow-Steaming Simulator](Analytics%20screenshots%20folder/Slow%20steaming%20simulator.png)
