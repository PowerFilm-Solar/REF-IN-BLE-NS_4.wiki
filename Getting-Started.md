This guide will teach you how to install the programming environment, J-Link drivers, and the nRF5 SDK, along with how to flash a program onto the REF-IN-BLE-NS board.

What you will need:

- A computer with a modern operating system. This guide targets Windows users, but there are plenty of other guides for Mac and Linux users.
- A [6 pin tag connect](https://www.tag-connect.com/product/tc2030-ctx-nl-6-pin-no-legs-cable-with-10-pin-micro-connector-for-cortex-processors) (rigid and flex designs) or EC06-CTX 6-pin Castellated Board-Edge cable (mini design) 
- A J-Link programmer. We recommend purchasing the [PCA10040 development board](https://docs.zephyrproject.org/1.13.0/boards/arm/nrf52_pca10040/doc/nrf52_pca10040.html) as it has a built in J-Link programmer and it is very useful to debug firmware before flashing it to the REF-IN-BLE-NS
- An external power supply between 2.5 and 3.7 volts. Two double A batteries, a coin cell, or a DC power supply will all work. Just use whatever is accessible.

#### Wiring the device to be programmed
<p align="center">
   <img src="https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Wiki%20Photos/Getting%20Started/Real_Programming_Wire_Diagram.jpg"
     alt="Programming wire diagram"
     width= 40% />
<img src="https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Wiki%20Photos/Getting%20Started/top_vdd_ground.png"
     alt="Programming wire diagram"
     width= 40% />
</p>
<p align="center">
   Figure 1: Rigid (left) and Mini (right) designs being programmed using a PCA10040 as a JLINK programmer and two AA batteries as a power source.
</p>

The REF-IN-BLE-NS requires an external power source when being programmed. This is because writing firmware takes more power than what the 440uF capacitor bank can provide. Wiring is straight forward. Simply wire the positive side of your external supply to the "BATT", VDD, or PV+ terminals (circled in red), connect the negative side of the supply to ground (circled in green), and connect your tag connect cable to your preferred JTAG programmer. 
<p align="center">
<img src="https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/blob/main/Wiki%20Photos/Getting%20Started/Programming_Wiring_Diagram.png"
     alt="Programming wire diagram"
     width= 500px />
</p>
<p align="center">
   Figure 2: Diagram of the REF-IN-BLE-NS with pins labeled for programming
</p>

#### Quick Installation

1. Download and install the [J-Link Software](https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack)
2. Download this repository and navigate to the folder "PF_Examples/Hex_files/generated/"
<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/Hex_Files_Folder.PNG"
     alt="Hex_Files Folder and Contents" />
</p>
<p align="center">
   Figure 3: The Hex_files folder and its contents.
</p>

3. Connect the REF-IN-BLE-NS with your chosen J-Link programmer to the computer. It should appear as a new drive in the file explorer.
<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/JLink_As_drive.PNG"
     alt="Jlink as drive" />
</p>
<p align="center">
   Figure 4: The JLINK hardware interface appearing as a new drive.
</p>

4. Remove the jumper labeled "nRF current measurement" located next to the tag connect header on the PCA10040 
5. Drag the file "PF_ble_app_blinky_WITH_SDBL.hex" and drop it onto the new JLINK drive. This will reprogram the flash on the NRF chip.
6. If the onboard LED is not blinking after a minute, disconnect the battery and cover the solar panel for one minute, then uncover the solar panel. This will reset the NRF chip.

#### Setting up the programming environment

1. Download and install [SEGGER Embedded Studio (SES)](https://www.segger.com/downloads/embedded-studio). SEGGER Embedded Studio is free to use if it is being used to develop firmware for Nordic ICs
2. Download and install the [J-Link Software](https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack)
3. Download the [nRF5 SDK](https://www.nordicsemi.com/Software-and-tools/Software/nRF5-SDK/Download#infotabs), being sure to download version 17.0.2 and that SoftDevice S132 is selected
<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/SDK_17-0-2.PNG"
     alt="SDK_17-0-2" />
</p>
<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/SD_S132_Selected.PNG"
     alt="SD_S132" />
</p>
<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/Ensure_These_Are_Selected.PNG"
     alt="Ensure These Are Selected" />
</p>
<p align="center">
   Figure 5: Ensure that SDK 17.0.2 and Soft Device S132 are selected.
</p>

4. Extract the SDK to the C: Drive. The C: Drive is recommended because file names can approach the Window's path character limit if placed elsewhere
5. Copy the "PF_Examples" folder from this repository into the %SDK_LOCATION%/examples folder. This will allow you to build and flash the examples provided by PowerFilm
   * **Note:** Placing PF_Examples in a folder besides the %SDK_LOCATION%/examples folder will cause linking issues when attempting to compile projects
<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/PF_Examples_Location.PNG"
     alt="PF_Examples_Location" />
</p>
<p align="center">
   Figure 6: The location of PF_Examples if the SDK was installed directly on C:\.
</p>

#### Flashing the PF_ble_app_hrs example firmware to the REF-IN-BLE-NS

1. Navigate to %SDK_LOCATION%/examples/PF_Firmware_Examples/PF_ble_app_hrs/pca10040/s132/ses and open PF_ble_app_hrs. This should open a project in SEGGER Studio
<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/PF_ble_hrs_location.PNG"
     alt="PF_ble_hrs location" />
</p>
<p align="center">
   Figure 7: The location of PF_ble_app_hrs if the SDK was installed directly on C:\.
</p>

2. Connect the J-Link to the computer and the tag connect to the REF-IN-BLE-NS and connect the 2.5 to 3.7 Volt external power supply to the battery and ground terminals (See figure 2)
3. In SEGGER, click the "Build->Build and Run" button to program the device
4. Disconnect the battery and tag connect from the REF-IN-BLE-NS and put it into a well lit indoor environment of at least 200 lux. If the device was programmed properly, the onboard LED should be blinking every 3 seconds.

#### Using the NRF Connect Desktop Application

The easiest way to connect, test, and debug the nRF52832 is using the the NRF Connect desktop application.

1. Download and install the [NRF Connect desktop application](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-desktop)
2. Launch the desktop application and install the "Bluetooth Low Energy" app
<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/BLE_Install.PNG"
     alt="BLE_Install" />
</p>
<p align="center">
   Figure 8: Installing BT Low Energy
</p>

3. Attach the nRF current measurement jumper on the PCA10040 and select it using the "Select device" menu in the top right. Program the device if the app prompts you to.
<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/Select_Dev.PNG"
     alt="Select Dev" />
</p>
<p align="center">
   Figure 9: Select PCA10040
</p>

4. Configure the connection parameters of the central device. A connection interval of 1000 ms and a supervision timeout value of 30000 ms works best.
<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/Select_Conn_Params.png"
     alt="Select_Conn_Params" />
</p>
<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/Preferred_Conn_Params.png"
     alt="Preferred_Conn_Params" />
</p>
<p align="center">
   Figure 10: Setting the connection parameters on the central device
</p>

5. Click scan on the right side of program to scan for devices. The device you want to connect to should appear once scanning has been started.
6. Click "Connect" to connect to your specified device and see its services and characteristics.

<p align="center">
<img src="https://raw.githubusercontent.com/PowerFilm-Solar/REF-IN-BLE-NS_4/main/Wiki%20Photos/Getting%20Started/Connection_To_HRM_Desktop_App.PNG"
     alt="PF_ble_hrs location" />
</p>
<p align="center">
   Figure 11: The NRF Connect Desktop Application connected to the REF-IN-BLE-NS running the HRM firmware.
</p>

   - **Note:** There is currently a bug with HRM where the central device will not update the connection parameters automatically. If using NRF Connect, set the connection interval to at lest 1000 ms.


Congratulations! You have flashed your first firmware to the REF-IN-BLE-NS! For advanced flashing instructions, follow [this link to the bootloader section of the wiki.](#bootloader)
