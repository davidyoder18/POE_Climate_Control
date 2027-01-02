# PCB

Schematic and board files live here (KiCad project, libraries, and fabrication outputs).

The board has to cover:

- PoE powered-device input, with a Panasonic 16SVP330M 330 µF 16 V polymer capacitor and a 10 µF 16 V ceramic capacitor on the DP1435-5V output, and the regulator rails the rest of the circuit needs
- LiPo charge and an automatic switchover when PoE drops
- Temperature, humidity, and ambient light sensors
- Capacitive touch display connector: JST SM15B-GHS-TB for the 15-pin GH-to-GH cable
- Two relay outputs: each G5Q-1A4 DC5 coil is switched by an AOS AO3400A with a 100 ohm gate resistor, a 10 kohm gate pulldown, and an onsemi 1N4148WS flyback diode. HVAC wires land on a Phoenix Contact 1952283 push-in plug mated to a 1844236 header, labeled R, C, W, and Y
- The ESP module running ESPHome, with the W5500, SM13126PEL, RJHSE-5381, and the WIZnet analog parts

Commit the design files. Local KiCad caches and lock files are gitignored.
