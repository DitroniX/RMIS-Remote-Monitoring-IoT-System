# RMIS (Remote Monitoring IoT System - 4 Channel) SDK

<!-- ditronix-project-overview -->
RMIS is a retained bidirectional DC current and voltage-monitoring evaluation project for battery and renewable-energy systems.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/rmis/) · [Code docs](https://docs.ditronix.net/code/RMIS-Remote-Monitoring-IoT-System/) · [GitHub Wiki](https://github.com/DitroniX/RMIS-Remote-Monitoring-IoT-System/wiki) · [Board updates (GitHub Wiki)](https://github.com/DitroniX/RMIS-Remote-Monitoring-IoT-System/wiki/Updates) · [Discussions](https://github.com/DitroniX/RMIS-Remote-Monitoring-IoT-System/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Status | Evaluation board; no longer supported. |
| Measurements | DC voltage and bidirectional current for charging/discharging monitoring. |
| Controller | ESP8266-based platform. |
| Additional sensing | Board temperature and supply monitoring. |
| Resources | Original hardware and firmware documentation. |
<!-- /ditronix-project-at-a-glance -->

UPDATE: 20th April 2026.  This evaluation board is no longer supported.



RMIS (Remote Monitoring IoT System)  Max 60V @ 30A 4 Channel)

Ideal for remote monitoring DC Voltage and Current of:

- Green Energy Systems
- Renewable Energy Systems
- Batteries (12/24/48V)
- Solar Panels
- Wind Generators (12/24/48V)
- Hydro Power Generators
- Rain Gutter Power Generators
- Thermoelectric Power Generator
- Water Tower Power Generators
- Turbines


![Display-Type-B](https://ditronix.net/wp-content/uploads/2022/04/RMIS-12S-SDK-2204-106-PCB-Connections.jpg?raw=true)


- The board will monitor 4 x channels
	- Each +/- 30A current and voltage up to 60V DC. (30V Version also available)
		- 8 x channels in total.
		- Allow monitoring of charge and discharging of current sources.
		- Voltage monitoring, on each channel, can be isolated from current, if needed.
		- Ideal maximum continuous current 15A, per channel.
- Each of these channels are isolated.
- Common ground for voltage monitoring.
- The current measured is also positive and negative, so RMIS can monitor both charging and discharging DC currents in each channel.  This makes it ideal for battery monitoring, solar and wind charging etc.
- In addition, the board has a digital temperature sensor included.
-	 Provides feedback on the PCB and ambient temperature.
- On board 5V and 3V3 regulators.
	- 	Maximum of 15V DC input to the PCB  power.
	- 	DC Input Voltage monitored by separate input to ESP8266 ADC.
- Compact Board
- Easy to install and setup

Tags: Charging, Current Monitoring, Discharging, ESP-12S, ESP8266, GB3FW, GB3JT, Home Automation, IoT, Power Consumption, Remote Monitoring, SDK, Solar, STEM, ThingSpeak, Voltage Monitoring, Wind


## Purchase

Check the DitroniX website for RMIS boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/RMIS-Remote-Monitoring-IoT-System/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/RMIS-Remote-Monitoring-IoT-System/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://github.com/DitroniX/RMIS-Remote-Monitoring-IoT-System/wiki) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>
