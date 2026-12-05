# IRRIGATION-WATER-QUALITY-ASSESMENT-FOR-FARMERS
🌱 AquaSense – Smart Irrigation Water Quality Monitoring System

Affordable IoT-Based Water Quality Monitoring and Crop-Specific Recommendation System

1. Introduction

Water quality plays an important role in agricultural productivity, soil fertility and crop health. Farmers use water from borewells, rivers, canals, ponds and reservoirs without always knowing whether it is suitable for irrigation.

AquaSense is a proposed low-cost IoT-based system designed to monitor irrigation water quality and provide understandable, crop-specific recommendations to farmers.

The system aims to measure important water quality parameters, process the readings and display alerts through a mobile-friendly dashboard.

2. Problem Statement

Farmers often lack access to affordable and timely irrigation water quality testing. Laboratory testing can be expensive, time-consuming and difficult to access in rural areas.

Using unsuitable irrigation water over time may cause:

- Soil salinity.
- Nutrient imbalance.
- Reduced fertilizer efficiency.
- Soil degradation.
- Lower crop productivity.

AquaSense aims to make basic water quality information more accessible.

3. Proposed Solution

AquaSense proposes an IoT-based monitoring system consisting of:

- Water quality sensors.
- ESP32 microcontroller.
- Wireless communication.
- Mobile-friendly monitoring dashboard.
- Crop-specific recommendation system.

The system will measure selected water quality parameters and classify the results into three categories:

- Suitable
- Caution
- Unsuitable

Recommendations will be based on relevant agricultural reference limits and crop requirements.

4. Parameters to Be Monitored

Parameter| Purpose
pH| Measures acidity and alkalinity
Electrical Conductivity (EC)| Indicates dissolved ionic content
TDS| Estimates total dissolved solids
Temperature| Measures water temperature

Future versions may include turbidity monitoring and additional laboratory-supported chemical analysis.

5. Proposed Hardware

Component| Purpose
ESP32| Main controller
pH sensor| pH measurement
TDS sensor| Dissolved solids estimation
Temperature sensor| Temperature measurement
Breadboard| Circuit prototyping
Jumper wires| Connections

6. Working Methodology

1. Collect water from an irrigation source.
2. Measure water quality using the sensors.
3. Send sensor readings to the ESP32.
4. Process and calibrate the readings.
5. Transmit readings through Wi-Fi.
6. Display the measurements on a dashboard.
7. Allow the user to select a crop.
8. Generate a water quality status and recommendation.

7. System Architecture

Water Sample → Sensors → ESP32 → Wi-Fi → Dashboard → Crop Recommendation

8. Software Requirements

- Arduino IDE
- ESP32 development environment
- Embedded C/C++
- HTML, CSS and JavaScript (proposed dashboard)
- IoT communication platform (to be selected)

9. Estimated Budget

The initial prototype is planned within a budget of ₹1,000–₹2,000.

The final component selection and prices will be confirmed before procurement.

10. Innovation

The main innovation of AquaSense is combining affordable water quality sensing with crop-specific interpretation.

Instead of displaying only raw sensor values, the proposed system aims to help farmers understand what those values mean for irrigation.

11. Expected Impact

- Better awareness of irrigation water quality.
- Early identification of potential salinity and pH problems.
- Support for informed irrigation decisions.
- Affordable monitoring for small and marginal farmers.
- Potential reduction in long-term soil degradation risks.

12. Current Development Status

Project Stage: Idea Stage

Currently, the project is in its planning and design phase. Hardware integration, sensor calibration, dashboard development and field validation are planned future activities.

No hardware performance or accuracy results are claimed at this stage.

13. Future Scope

- Add turbidity monitoring.
- Include more water quality parameters.
- Develop a dedicated Android application.
- Introduce SMS alerts.
- Expand the crop recommendation database.
- Add offline data storage.
- Conduct field testing with farmers.

14. Team

Project: AquaSense
Competition: Make for Belagavi

Team Members: [1)SUKANYA YARNAL
2)NANDINI J
3)NIDHI C
4)ARPITA N
5)VAISHNAVI K]
 REFER THE BELOW GIVEN PPT FOR MORE INFORMATION 
 
 

Institution: [KLE TECHNOLOGICAL UNIVERSITY (FORMERLY CALLED AS BVBCET) HUBBALLI]

---

AquaSense – Making Irrigation Water Quality Information Accessible to Every Farmer.

