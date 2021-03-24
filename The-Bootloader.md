PF_secure_bootloader allows for a user to update the application running on the nRF52832 over the air. To get started setting up the code for the bootloader, follow [Nordic's guide](https://infocenter.nordicsemi.com/topic/sdk_nrf5_v17.0.2/ble_sdk_app_dfu_bootloader.html).

#### <a name="Performing"></a>Performing an OTA DFU

We recommend using the nRF Connect desktop application when performing an OTA DFU. Other programs, namely nrfutil, do not perform a connection parameter update request when the device is connected. This causes the average current consumed by the nRF52832 to be much higher than what the LL200-2.4-37 can provide.

Simply scan and connect to the device, then click on the perform OTA DFU button. Select the package to send over and watch as the package is transmitted over.

#### <a name="Changes"></a>Changes in PF_secure_bootloader

Quite a few things are changed versus Nordic's provided secure_bootloader. The changes most beneficial to power usage are:

- Decreased MTU size
- Increased advertising and connection intervals
- Decrease connection parameter update interval
- Decrease NRF_BL_FW_COPY_PROGRESS_STORE_STEP, writes to FLASH more often allowing the DFU to resume closer to where it was powered down. Assists in very low light areas where constant DFU operation can't be guaranteed.

#### Wiki Links:

- [Getting started](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/wiki/Getting-Started)
- [Power saving tips](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/wiki/Power-saving-tips)
- [Hardware configuration](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/wiki/Hardware-Configuration)
- Software configuration
  - [Changes to Nordic's example applications](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/wiki/Changes-to-Nordic's-Example-Applications)
    - [PF_ble_app_blinky](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/wiki/Changes-to-Nordic's-Example-Applications#PF_ble_app_blinky)
    - [PF_ble_app_beacon](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/wiki/Changes-to-Nordic's-Example-Applications#PF_ble_app_beacon)
    - [PF_ble_app_hrs](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/wiki/Changes-to-Nordic's-Example-Applications#PF_ble_app_hrs)
  - [The bootloader](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/wiki/The-Bootloader)
    - [Performing an OTA DFU](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/wiki/The-Bootloader#Performing)
    - [Changes in PF_secure_bootloader](https://github.com/PowerFilm-Solar/REF-IN-BLE-NS_4/wiki/The-Bootloader#Changes)

