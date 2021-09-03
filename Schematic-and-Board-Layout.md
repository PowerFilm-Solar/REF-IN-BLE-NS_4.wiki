The REF-IN-BLE-NS has three main building blocks to its design: the E-peas AEM10941, the LDO bypass circuit, and the Nordic nRF52832. Most of the changes the user would make to the hardware are to the E-peas configuration. The default configurations of each chip are stated here, along with its datasheets (if applicable):

## Links to schematics and layouts:

| Board Revision | Schematic | Layout |
| -------------- | --------- | ------ |
| Rigid          | [Rigid Schematic](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Boards/Rigid/schematic.pdf) | [Rigid Layout](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Boards/Rigid/layout.pdf) |
| Flex           | [Flex Schematic](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Boards/Flex/schematic.pdf) | [Flex Layout](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Boards/Flex/layout.pdf) |
| Mini           | [Mini Schematic](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Boards/Mini/REF-BLE-MINI_Schematic.pdf) | [Mini Layout](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Boards/Mini/REF-BLE-MINI_Layout.pdf) |

### Notes on the default configuration of the REF-IN-BLE-NS Rigid and Flex designs

#### [LL200-2.4-37](https://www.powerfilmsolar.com/markets/ll200-24-37)

* 54 x 36.5 mm indoor solar panel.
* Produces 43 uA, 1.6 V at 200 Lux, 214 uA, 2.1 V at 1000 Lux
* Laser ablated backside contacts to provide a mounting point to PCB using conductive epoxy
* Recommended landing footprint:

<p align="center">
   <img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Hardware%20Configuration/Recommended_Footprint.PNG"
     alt="Recommended footprint" />
</p>

#### [E-peas AEM10941](https://e-peas.com/wp-content/uploads/2020/04/DS_AEM10941.pdf)

* Low power solar energy harvester. Uses power point tracking to maximize power output of the solar cell. Stores energy into the attached energy storage component.
* CFG[0:2] are all tied to ground, allowing for custom threshold voltages on the energy storage component.

* R1-R4 are populated so V_OVDIS = 2.15V, V_CHRDY = 3.28V, and V_OVCH = 3.68V. V_OVDIS and V_OVCH correspond to the minimum and maximum operating voltages of the nRF52832.
* ENLV and ENHV are both held low, disabling HVOUT and LVOUT.
* R5 and R6 are populated to allow the custom configuration to work properly.

#### LDO Bypass Circuit

* Allows for direct powering of nRF52832 from the storage element resulting in higher system efficiency and up to 80% longer runtime without light compared to using LDO outputs.
* STAT[0] status signal is used to drive the switch connecting the nRF device power to the storage element. The switch turns ON once the storage element is charged to V_CHRDY and OFF after discharging to V_OVDIS. 
* Made up of only 3 components: one n-channel MOSFET, one p-channel MOSFET, and one resistor.

<p align="center">
   <img src="https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Wiki%20Photos/Hardware%20Configuration/LDO_Bypass_Circuit_Block.PNG"
     alt="Programming wire diagram"
     width= 500px />
</p>

#### [Nordic nRF52832 (all designs)](https://infocenter.nordicsemi.com/pdf/nRF52832_PS_v1.4.pdf) 

* Low power BLE device with built in ARM Cortex M4 CPU
* Attached LED (PIN17) and button (PIN13), along with additional I/O breakouts (14 on rigid design, 4 on flex/Mini design)
* DCDC converter for 40% power usage reduction
* Meandering antenna for small board footprint -- Rigid and Flex desgins. 
* Standard Nordic reference antenna -- Mini design.
* 0603 external components
* Resistor attached to ADC to provide a way to measure VDD

### Notes on Mini design
* INQ3.6-24x44T module mounts to Molex 5034800600 FPC connectors. 
* Mini design will operate Blinky, Beacon, and HRM examples in a 200 lux indoor environment. 
* Dual sided tape or glue dots can be used to mount PV. **Laser scribed fold lines are required for folding tabs and mounting PV on the backside of the PCB. 

### Notes on C-Charger circuit (Mini design only)

* C-Charger manages power delivered to the storage capacitors and the load (nRF module) using comparator logic and switching FETs. 
* 1.2uA quiescent current and >90% overall power PV to load power efficiency.
* Solar energy charges storage element directly through diode D1 and pulled down through Q1 to terminate charging. 
* The load (nRF module) is power directly from the storage caps through Q2 and is disconnected when system energy is depleted. 
* By default, from cold start the load is not connected until the storage capacitors are charged to 2.4V. 
* By default, the load is disconnected when storage capacitor voltage drops to 1.8V. 
* Passive components are selected for uW range operation. When using C-Charging circuit in the mA range or higher, reduce resistor values and implement noise reduction to prevent erratic behavior. 
* R1-R4 resistor values can be modified to change charge and control configuration based on the system of equations below. R1 = x, R2 = a, R3 = b, R4 = z
  * 1.65 = H * ((1/y+1/z)^(-1)/((1/y+1/z)^(-1) +x));
  * 1.65 = L * (y/(y +x));
  * 1.65 = T*b/(a+b+x);
  * L -- When storage capacitors are discharging, voltage where Q2 is turned OFF and the load is disconnected. (1.8V default)
  * H -- When storage capacitors are charging, voltage where Q2 is turned ON and the load is connected. (2.4V default)
  * T -- Storage capacitor voltage where Q1 is turned ON and solar charging is terminated. 
  * WolframAlpha link to default configuration solution -- (https://www.wolframalpha.com/input/?i=1.65+%3D+H+*+%28%281%2Fy%2B1%2Fz%29%5E%28-1%29%2F%28%281%2Fy%2B1%2Fz%29%5E%28-1%29+%2Bx%29%29%3B++1.65+%3D+L+*+%28y%2F%28y+%2Bx%29%29%3B+x%3D+.715%3B+z%3D+2%3B+a%3D4.02%3B+b%3D3.9%3B+y+%3D+a+%2B+b%3B+1.65+%3D+T*b%2F%28a%2Bb%2Bx%29%3B)


## Changing the default configuration (Rigid board only)

The rigid board design comes with many solder bridges that the user can change in order to disable or enable features of the AEM10941. The way to change these features are outlined here:

* CFG[0:2]: Switching the solder bridges on these will allow the user to use one of the predefined configurations found in the AEM10941 datasheet. It is recommended to remove R1-R6, enable HVOUT, and change PWRSRC to 0 before switching to a predefined configuration. Failure to do so could result in exceeding the maximum operating voltage on the nRF52832.
* ENHV and ENLV: Outputs power from the internal LDOs in the AEM10941.
* PWRSRC: Selects the power source. Uses either the LDO bypass circuit (direct energy storage connection) or HVOUT (AEM10941 LDO output)
* R1-R4: Used to set V_OVDIS, V_CHRDY, and V_OVCH. It is recommended to keep V_OVDIS to 2.2 V and V_OVCH to 3.7 V. V_CHRDY can be set anywhere between these, but keep in mind that the initial boot of the nRF52832 uses a good portion of current.
* R5-R6: Used to set a custom output voltage on HVOUT in the custom configuration mode. Remove these if not using the custom configuration mode.
* ENBAL: Should be bridged if not using a capacitor which requires balancing. This ties balance to ground, required by the AEM10941 when not in use.
