# Welcome to the REF-IN-BLE-NS_4 wiki!

Here's a few guides on how to get started using the REF-IN-BLE-NS 4 **_Maybe have this link to the powerfilm product page once it's launched_**
* [Setting up the programming environment and flashing](#SettingUp)
* [Schematics, board layouts, and pinout](#Schematics)
* [Custom configuration how to](#CustomConfs)
* [Power saving tips](#PowerSavers)

### Examples: _These will link to the examples once they are tested, working, and all merged into one repository_
* PF_ble_app_blinky
* PF_ble_app_blinky_w_buttonless_dfu
* PF_ble_app_hrs
* PF_ble_beacon
* PF_secure_bootloader

## <a name="SettingUp"></a> Setting up the programming environment and flashing

In order to program the device, you will need:
* A [6 pin tag connect](https://www.tag-connect.com/product/tc2030-ctx-nl-6-pin-no-legs-cable-with-10-pin-micro-connector-for-cortex-processors)
* A J-Link programmer, similar to [this](https://www.adafruit.com/product/3571?gclid=Cj0KCQiA4feBBhC9ARIsABp_nbXGw-bwdfDNMtax0Ea-WkhWG3QrA1qfgSgDZ-TN8hdPZkDtw3Jp9oMaAltIEALw_wcB) 
  * **Note:** If you plan on doing development, we recommend using the [PCA10040 development board](https://docs.zephyrproject.org/1.13.0/boards/arm/nrf52_pca10040/doc/nrf52_pca10040.html) which comes with a built in J-Link programmer
* An external power source that can provide between 2.5 and 3.7 Volts
  * Two double-A batteries, a lithium ion battery or coin cell should be able to provide this

**Setting up the programming environment**
  1. Download and install [SEGGER Embedded Studio (SES)](https://www.segger.com/downloads/embedded-studio). SEGGER Embedded Studio is free to use if it is being used to develop for Nordic boards
  2. Download and install the [J-Link Software](https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack)
  3. Download the [nRF5 SDK](https://www.nordicsemi.com/Software-and-tools/Software/nRF5-SDK/Download#infotabs), being sure to download version 17.0.2 and that SoftDevice S132 is selected
  4. Extract the SDK to the C: Drive. The C: Drive is recommended because file names will approach the Window's path character limit if placed elsewhere
  5. Either download and unzip the PF_Examples repository into the %SDK%\examples folder or enter the %SDK%\examples directory in a terminal and type `git clone REPO NAME TODO` to access all of PowerFilm's nRF52832 examples
     * **Note:** Placing PF_examples in a folder besides the %SDK%\examples folder will cause linking issues when attempting to compile projects

**Flashing the PF_ble_app_blinky example firmware to the REF-IN-BLE-NS**
  1. Navigate to PF_Examples/PF_ble_app_blinky/pca10040/s132/ses and open ble_app_blinky_pca10040_s132
     * This should open a project in SEGGER Studio
  2. Connect the J-Link to the computer and the tag connect to the REF-IN-BLE-NS and connect the 2.5 to 3.7 Volt external power supply to the battery and ground terminals (See figure below)
  3. In SEGGER, click the "Build->Build and Run" button to program the device
  4. Disconnect the battery and tag connect from the REF-IN-BLE-NS and it will run the blinky app! Connect to it with the [NRF Connect desktop application](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-desktop) or use the nRF Blinky phone app to interact with the firmware

**_ADD FIGURE OF HOW TO CONNECT BOARD TO COMPUTER/POWER_**

## <a name="Schematics"></a> Schematics, board layouts, and pinout
|              | Rigid Board | Flex Board |
| ------------ | ----------- | ---------- |
| Schematic    | [Rigid Schematic](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/v4-2%20-%20Rigid/schematic.pdf) | [Flex Schematic](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/v4-2%20-%20Flex/schematic.pdf) |
| Board Layout | [Rigid Layout](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/v4-2%20-%20Rigid/layout.pdf)    | [Flex Layout](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/v4-2%20-%20Flex/layout.pdf) |
| Pinout       | ![](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Wiki%20Images/REF-IN-BLE-NS%20Rigid%20Pinout.png) | **_no picture yet_** |

## <a name="CustomConfs"></a> Custom configurations and how to change them.

A few changes have been made to the default AEM10941 configuration:
  * CFG[2:0] are all set LOW which allows for setting custom threshold voltages.
  * R1-R6 are populated and set to allow for threshold voltages of V_OVDIS = 2.2V, V_CHRDY = 3V, and V_OVCH = 3.7V.
  * External circuitry has been added to provide direct power from the storage element (instead of through the LDOs) while allowing for over discharge protection with hysteresis

Direct power is able to be connected because the nRF52832 has a built in DCDC converter and does not require a constant DC voltage. The changes allow for the nRF52832 to run for almost double the time depending on the firmware running. (See data chart for comparison)

Solder bridges have been added onto the board for the user to easily switch configurations. These are labeled in the figure below.

| Bridge name | Mode 0                      | Mode 1                                      |
| ----------- | --------------------------- | ------------------------------------------- |
| CFG[0]      | Sets AEM10941 CFG[0] Low    | Sets AEM10941 CFG[0] High*                  |
| CFG[1]      | Sets AEM10941 CFG[1] Low    | Sets AEM10941 CFG[1] High*                  |
| CFG[2]      | Sets AEM10941 CFG[2] Low    | Sets AEM10941 CFG[2] High*                  |
| ENHV        | Disables High Voltage LDO   | Enables High Voltage LDO                    |
| ENLV        | Disables Low Voltage LDO    | Enables Low Voltage LDO                     |
| PWRSRC      | Powers nRF52832 from HV LDO | Powers nRF52832 direct from Storage Element |
  * **Note:** R1-R6 should be removed if CFG[2:0] is not {0,0,0}, as stated in the [AEM10941 datasheet](https://e-peas.com/wp-content/uploads/2020/04/DS_AEM10941.pdf#section.8)

Flex Configuration Bridges:



| Flex Configuration Bridges: | Rigid Configuration Bridges: |
| --------------------------- | ---------------------------- |
| ![Flex Configuration Bridges](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Wiki%20Images/Flex%20Configuration%20Bridges.png) | ![Rigid Configuration Bridges](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Wiki%20Images/Rigid%20Configuration%20Bridges.png) |

## <a name="PowerSavers"></a> Power saving tips

Nordic has a many guides to reducing the power used by the nRF52832. Here's two of them:
* [Optimizing Power on nRF52 Designs](https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/optimizing-power-on-nrf52-designs)
* [nRF51 Current Consumption Guide](https://devzone.nordicsemi.com/nordic/short-range-guides/b/hardware-and-layout/posts/nrf51-current-consumption-guide)  
  * **Note:** This article was wrote for nRF51, not nRF52, designs. However most of the information is still relevant

All of the PF Examples have these modifications:
  * DCDC Converter is enabled 
  * Minimum and maximum connection interval are increased
  * MTU is decreased
  * Intervals in which LEDs are on are reduced to blinks
  * Advertising interval is increased
  * FIRST_CONN_PARAMS_UPDATE_DELAY is set to 200 ms. Reduces amount of time radio is set to a low connection interval.
  * Connection supervisory time-out is increased 
  * TX power is reduced to -12dB

All of these changes allow our example applications to consume a low 12 uA of current on average while being able to connect to other devices.