In order to reliably run the nRF52832 at the lowest rated light level changes to hardware and software must be made to reduce the power usage. The changes made by PowerFilm to Nordic's provided examples are outlined in this section, along with tips to reduce power usage in other projects.

### Hardware 

- Changes from PowerFilm:
  - The DCDC converter is added as specified by Nordic, giving 40% reduction in power usage.
  - Enabled the external 32kHz LFCLK crystal
  - Direct connection to the energy storage device, instead of going through the (possibly lossy) LDOs.
- Possible power saving changes in future designs:
  - If a sensor or attached device requires power, consider adding a p-channel MOSFET controlled by a GPIO output to disconnect its power when it is not in use.
  - Change the antenna design. The meandering antenna was chosen due to its low space requirement. However, its transmitting strength is weaker than other antenna designs.
  - Add more capacitors if no other options are viable

### Software

- Changes from PowerFilm:
  - All minimum and maximum connection intervals, advertising intervals, and connection supervisory time-outs are increased. This reduces the average amount of time the radio is powered on, reducing the average power consumed.
  - Reduced MTU size. This decreases the number of bytes sent in each Bluetooth transaction, which decreases the duration that the radio is powered on.
  - All delay_us and delay_ms functions are switched with app_timers.
  - FIRST_CONN_PARAMS_UPDATE_DELAY decreased to 200 ms. Allows the server and client to set the connection interval to what is defined in the firmware as fast as possible, instead of being set to a low connection interval which requires more power
  - Decrease the transmit power of the radio to -12dB
- Possible power saving implementations for future designs:
  - Enable the DCDC converter right after the soft device has been initialized
  - Disable and uninitialized any peripherals when they are not in use. For example, the ADC will use over 1 mA of power constantly after it is initialized. After taking a sample, deinitialize the ADC in order to keep power consumption low.

#### Testing Current Consumption

Most of the current consumption tests were done using the PCA10040 nRF52832 development board and the PCA63511 power profiler kit (PPK). Ways to test current on the development board and external boards like the REF-IN-BLE-NS are outlined in [this article](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fug_ppk%2FUG%2Fppk%2FPPK_user_guide_Quick_start.html&cp=6_6_3). The PPK is a powerful tool due to it's high sample rate and easy to use interface.

#### Guides from Nordic

Here are some guides from Nordic on how to reduce power usage even further:

- https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/optimizing-power-on-nrf52-designs
- https://devzone.nordicsemi.com/nordic/short-range-guides/b/hardware-and-layout/posts/nrf51-current-consumption-guide
  - Note: This article was wrote for nRF51 designs, but much of the information is still relevant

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