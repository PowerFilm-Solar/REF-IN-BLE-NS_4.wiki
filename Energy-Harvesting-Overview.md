The vision of the REF-IN-BLE-NS is to show it is entirely possible to run an IoT device using ambient energy from light sources and minimal energy storage. The indoor solar panels enables the device to require little to no maintenance that a device that relies on only batteries would otherwise have. Energy harvesting also allows for portability that is impossible for devices that are required to be plugged in. Installation of devices with indoor solar panels is as easy as facing them towards a light source and waiting for them to store enough energy to run.

The REF-IN-BLE-NS's design is highly optimized to harvest energy using the indoor solar panel and efficiently power the BLE chip, in this case the nRF52832. The LL200-2.4-37 and E-peas AEM10941 work in tandem to maximize energy harvesting power output.

Benefits of the LL200-2.4-37:
- Small overall form factor ( 54 x 36.5 mm )
- Large active area ratio ( 40 x 36.5 mm )
- Guaranteed operation down to 200 Lux
- Light-weight ( < 1 gram )
- Flexible and durable
- 68 uW power output at 200 Lux is greater than the ~30 uW average needed by the nRF52832, allowing extra energy that can be stored or used by external sensors
- 450 uW power output at 1000 Lux
- Maximum open circuit voltage (3.7 V) is less than maximum input voltage (5 V) for the AEM10941

Benefits of the AEM10941:
- Built in max power point tracking (MPPT)
- MPPT algorithm maximizes power output from the panel at all light levels
- Algorithm will adjust values automatically if the light environment changes
- Compatible with multiple storage elements ( LiPo, NiMH, Li-Ion, Super-Capacitors, Capacitors )
- More benefits listed in the Layout and Schematics section of the wiki

