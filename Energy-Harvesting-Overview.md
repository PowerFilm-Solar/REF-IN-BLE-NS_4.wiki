The purpose of the REF-IN-BLE-NS is to show it is entirely possible to run an IoT device using ambient energy from indoor light sources and minimal energy storage. The indoor solar panels enables the device to require little to no maintenance that a device that relies on only batteries would otherwise have. Energy harvesting also allows for portability that is impossible for devices that are required to be plugged in.

The REF-IN-BLE-NS's design is highly optimized to harvest energy using PowerFilm's indoor solar panels and efficiently provide power the nRF53832 BLE SoC. Used on the Rigid and Flex designs, the LL200-2.4-37 PV module and E-peas AEM10941 PMIC work in tandem to maximize energy harvesting power output. The Mini design utilizes an INQ3.6-24x44T and the "C-Charger" comparator based circuit configured to charge the storage capacitors directly while managing power to the nRF module. 

Benefits of the LL200-2.4-37 and INQ3.6-24x44T:
- Small overall form factor ( 54 x 36.5 mm and 24 x 44 mm).
- Large active area ratio ( 40 x 36.5 mm and 24 x 34 mm).
- Guaranteed operation down to 200 Lux.
- Light-weight ( < 1 gram ).
- Flexible and durable.
- Both designs produce more power at 200 Lux than the ~30 uW average needed by the nRF52832, allowing extra energy that can be stored or used by external sensors.
- More than 6x increase in power output at 1000 Lux.
- LL200-2.4-37 Maximum open circuit voltage (3.7 V) is less than maximum input voltage (5 V) for the AEM10941.
- FPC connector tabs for simple connection/installation (INQ3.6-24x44T).

Benefits of the AEM10941:
- Dynamic fast MPPT input with low voltage boost converter with up to 95% efficiency.
- High efficient cold start functionality. 
- LDO Bypass circuit for powering devices directly from the storage element.
- Regulated LDO power output between 1.2 and 3.3V (selectable/adjustable).
- Dual cell supercapacitor balancing circuit.
- Primary battery backup.
- Configurable presets for charge configuration and features.  
- Small footprint with few external components required. 
- Compatible with multiple storage elements ( LiPo, NiMH, Li-Ion, Super-Capacitors, Capacitors, Solid State ).
- More benefits listed in the Layout and Schematics section of the wiki.

C-Charger
- Uses only low cost discrete and passive components (16 parts total).
- Overvoltage charge termination (3.6V default).
- Undervoltage load disconnect with hysteresis (Default 1.8V, 2.4V hysteresis).
- 1.2uA quiescent current.
- Greater than 90% power efficiency using low voltage drop input diode. 

Rigid and Flex Designs

The energy storage configuration of the REF-IN-BLE-NS is two 220 uF capacitors (or 4x 100uF) that directly power the nRF52832. The two 220 uF capacitors take 70 seconds at 200 lux to charge from 0 V to 3.28 V which enables the power output to the BLE chip. It takes only 10 seconds at 1000 lux. The BLE chip operates from 2.15 V to 3.68 V, giving an effective working range of 1.53 V. In total, that gives 673 uC of storable charge.

Super-capacitors can be added to the REF-IN-BLE-NS rigid board using the pin breakouts in addition to the pads for AVX and CAP-XX brand super-capacitors. Charge times can be calculated by using the formula (3.28 V)^2*(# of Fahrads)/(# of W), where (# of W) is 68 uW for 200 Lux settings and 450 uW for 1000 Lux settings. 

If the power produced or charge times are unacceptable, please feel free to contact Powerfilm to create a solution that meets your needs and requirements.