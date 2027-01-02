# PCB

Schematic and board files live here (KiCad project, libraries, and fabrication outputs).

The board has to cover:

- PoE powered-device input, with a Panasonic 16SVP330M 330 µF 16 V polymer capacitor and a 10 µF 16 V ceramic capacitor on the DP1435-5V output, and the regulator rails the rest of the circuit needs. The TPS63021 3.3 V rail uses a Coilcraft XFL4020-152MEC 1.5 µH inductor, two 10 µF input capacitors, three 22 µF output capacitors, and a 100 nF VINA capacitor. The TPS61023 5 V rail uses a Coilcraft XEL4030-102MEC 1 µH inductor, a 10 µF input capacitor, two 22 µF output capacitors, and 732 kohm and 100 kohm feedback resistors
- LiPo charge and an automatic switchover when PoE drops: BQ24074 with a 1.78 kohm ISET resistor, a 1.18 kohm ILIM resistor, and 1 µF, 4.7 µF, and 4.7 µF ceramics on IN, OUT, and BAT
- Temperature, humidity, and ambient light sensors: SHT45 and VEML7700, each with a 100 nF decoupling capacitor, sharing one 3.3 V I2C bus with 4.7 kohm pull-up resistors on SDA and SCL
- Capacitive touch display connector: JST SM15B-GHS-TB for the 15-pin GH-to-GH cable. LCD_BL is driven by ESP32-S3 PWM, with a 10 kohm pulldown so the backlight stays off during reset. LCD_CS has a 4.7 kohm pull-up. LCD_DC, LCD_RST, TP_INT, and TP_RST go to the ESP32-S3. SD_CS stays unused
- Two relay outputs: each G5Q-1A4 DC5 coil is switched by an AOS AO3400A with a 100 ohm gate resistor, a 10 kohm gate pulldown, and an onsemi 1N4148WS flyback diode. HVAC wires land on a Phoenix Contact 1952283 push-in plug mated to a 1844236 header, labeled R, C, W, and Y
- The ESP32-S3-WROOM-1-N16R8 running ESPHome, with 22 µF and 100 nF at the module 3.3 V pin, a 10 kohm and 1 µF EN delay, a 10 kohm GPIO0 pull-up, T-MEC NTC013-AA1J-A160T reset and boot switches, and USB Serial/JTAG on GPIO19 and GPIO20. Shared SPI uses GPIO12 clock, GPIO11 MOSI, and GPIO13 MISO. LCD_CS is GPIO10, W5500 SCSn is GPIO14, I2C is GPIO8 SDA and GPIO18 SCL, heat is GPIO17, and cool is GPIO21. Native USB lands on a GCT USB4085-GF-A Type-C receptacle, with 5.1 kohm CC pull-downs, an ST USBLC6-2SC6 ESD protector, and a 100 nF capacitor on the protector VBUS pin. USB VBUS does not power the board. The W5500 sits beside it, with 0.1 µF at each AVDD and VDD pin, 10 µF 16 V bulk capacitors on digital and analog 3.3 V, a Murata BLM18PG121SN1 ferrite bead between those rails, 4.7 kohm pull-ups on RSTn and SCSn, the SM13126PEL, the RJHSE-5381, and the WIZnet analog parts

Commit the design files. Local KiCad caches and lock files are gitignored.
