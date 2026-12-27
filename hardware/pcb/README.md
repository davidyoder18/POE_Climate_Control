# PCB

Schematic and board files live here (KiCad project, libraries, and fabrication outputs).

The board has to cover:

- PoE powered-device input and the regulator rails the rest of the circuit needs
- LiPo charge and an automatic switchover when PoE drops
- Temperature, humidity, and ambient light sensors
- Capacitive touch display connector: JST SM15B-GHS-TB for the 15-pin GH-to-GH cable
- Two relay outputs, with coil drive and isolation appropriate to the load
- The ESP module running ESPHome

Commit the design files. Local KiCad caches and lock files are gitignored.
