# Requirements

## Purpose

A single wall-mounted climate controller. It senses the room, lets someone adjust heat and cool setpoints on the device, calls for heat or cool through two dry-contact relays, and reports the same state to Home Assistant over the Ethernet cable that also supplies PoE power.

## Decisions

- Separate heat and cool setpoints, with modes off, heat, cool, and auto
- Relay 1 is the heat call. Relay 2 is the cool call
- Both relays are dry contacts on a 24 VAC HVAC control circuit
- On PoE loss, the battery keeps the controller, display, sensors, and relay coils running so an active call continues
- Backup target is about 4 hours with the display dimmed
- Waveshare 3.5 inch Capacitive Touch LCD: 320×480 IPS, ST7796S over SPI, FT6336U touch over I2C
- Display connection is the module's 15-pin GH1.25 connector, a 15-pin GH-to-GH cable, and a JST SM15B-GHS-TB on the board
- Sensirion SHT45 for temperature and humidity, Vishay VEML7700 for ambient light
- Mounts on a US single-gang box. The faceplate is 80 × 130 mm so the 3.5 inch screen fits. The box screws land on a rear bracket behind the display
- PoE module is an SDaPo DP1435-5V: IEEE 802.3af, isolated 5.15 V typical, 12.4 W, bridges on the module, Class 0
- The same cable carries Ethernet data to Home Assistant. Wi-Fi is not the primary link
- Processor is an ESP32-S3-WROOM-1-N16R8. Ethernet controller is a WIZnet W5500
- Heat and cool calls use two Omron G5Q-1A4 DC5 relays: sealed, normally open, 5 V coil at 40 mA, contacts rated 10 A at 125 VAC
- Backup cell is an Adafruit 328 protected 2500 mAh LiPo, 50 × 60 × 7.3 mm, with a JST PHR-2 plug
- Charger and power path is a TI BQ24074, charging at 500 mA
- 3.3 V rail is a TPS63021 buck-boost. 5 V relay-coil rail is a TPS61023 boost
- Ethernet magnetics are a Bourns SM13126PEL. The jack is an Amphenol RJHSE-5381: shielded, right-angle, no magnetics, all 8 contacts, with link LEDs
- W5500 analog parts follow the WIZnet external-transformer schematic, with the PoE taps feeding the DP1435-5V. The crystal is an Abracon ABM8-25.000MHZ-D4Y-T
- DP1435-5V output is decoupled with a Panasonic 16SVP330M 330 µF 16 V polymer capacitor and a Murata GRM21BR61C106KE15 10 µF 16 V ceramic capacitor
- Each relay coil is switched by an AOS AO3400A N-channel MOSFET, with an onsemi 1N4148WS flyback diode across the coil
- HVAC wiring lands on a Phoenix Contact 1952283 push-in plug mated to a 1844236 header: R, C, W, and Y
- BQ24074 charge current is set to 500 mA by a Yageo RC0603FR-071K78L 1.78 kohm 1 percent ISET resistor. Input current limit is about 1.36 A from a Yageo RC0603FR-071K18L 1.18 kohm ILIM resistor
- TPS63021 uses a Coilcraft XFL4020-152MEC 1.5 µH inductor, two 10 µF input capacitors, three 22 µF output capacitors, and a 100 nF VINA capacitor
- TPS61023 uses a Coilcraft XEL4030-102MEC 1 µH inductor, a 10 µF input capacitor, two 22 µF output capacitors, and Yageo RC0603FR-07732KL 732 kohm and RC0603FR-07100KL 100 kohm feedback resistors for 5 V
- SHT45 and VEML7700 each take a 100 nF decoupling capacitor. The shared 3.3 V I2C bus uses one pair of Yageo RC0603FR-074K7L 4.7 kohm pull-up resistors
- ESP32-S3-WROOM-1-N16R8 takes 22 µF and 100 nF at the module 3.3 V pin, a Yageo RC0603FR-0710KL 10 kohm and 1 µF EN delay, and a Yageo RC0603FR-0710KL 10 kohm GPIO0 pull-up
- W5500 digital support uses a Murata GRM188R71H104KA93 0.1 µF at each AVDD and VDD pin, Murata GRM21BR61C106KE15 10 µF 16 V bulk on digital and analog 3.3 V, a Murata BLM18PG121SN1 ferrite bead, a Yageo RC0603FR-074K7L 4.7 kohm RSTn pull-up, and a Yageo RC0603FR-074K7L 4.7 kohm SCSn pull-up
- Native USB uses a GCT USB4085-GF-A Type-C receptacle, Yageo RC0603FR-075K1L 5.1 kohm CC pull-downs, and an ST USBLC6-2SC6 ESD protector. USB VBUS does not power the board
- Display backlight is dimmed by ESP32-S3 PWM on LCD_BL. The Waveshare module already switches the LEDs with an SS8050. A Yageo RC0603FR-0710KL 10 kohm pulldown holds LCD_BL low during reset
- Display control uses LCD_CS, LCD_DC, LCD_RST, TP_INT, and TP_RST. LCD_CS has a Yageo RC0603FR-074K7L 4.7 kohm pull-up. The Waveshare module already pull-ups the reset pins and routes TP_INT through a TXS0108E
- Reset and boot use two T-MEC NTC013-AA1J-A160T tact switches. Reset pulls EN to ground. Boot pulls GPIO0 to ground
- The ESP32-S3 GPIO map uses the FSPI pins for the shared display and W5500 SPI bus, GPIO19 and GPIO20 for USB, and leaves GPIO35, GPIO36, and GPIO37 unused for octal PSRAM
- Remaining ceramic capacitors are Murata GRM parts, except the 22 nF W5500 RX center-tap capacitor, which is a KEMET C0603C223K1RACTU. The jack shield capacitor is a Murata GR431BR7LA102KW66 1 nF 2 kV part
- BQ24074 CHG and PGOOD are open-drain status pins. Each has a Yageo RC0603FR-07100KL 100 kohm pull-up to 3.3 V. CHG goes to GPIO38. PGOOD goes to GPIO39 and reports valid PoE input
- Battery voltage is measured from the BQ24074 BAT pin through a Yageo RC0603FR-07100KL 100 kohm / 100 kohm divider into GPIO1. A 100 nF capacitor sits at the ADC pin
- Remaining resistors are Yageo RC0603 1 percent 0603 parts, except the 0 ohm jumpers, which are Yageo RC0603JR-070RL

Heat and cool are not called at the same time. Battery sizing assumes the ESP32-S3, the display, the W5500, and one relay coil.

The 4 hour budget uses the published display current of 63 mA at 3.3 V, because a dimmed-backlight current is not published. It also uses about 81 mA for the ESP32-S3 at 160 MHz with peripheral clocks on, 65 mA for the W5500 if the Ethernet link is down, or 132 mA if the link stays up, and 40 mA at 5 V for one relay coil. After regulator loss, 80 percent usable capacity, and cell aging, that is about 1650 mAh with the link down and about 2050 mAh with the link up. The 2500 mAh cell covers the higher case.

UniFi switches source standard 802.3af/at. The DP1435-5V presents Class 0. Its six-pin package has no class pin, so the class stays at that default. Class 0 asks the switch for the same 12.95 W ceiling as Class 3. The module outputs isolated 5.15 V typical, rated 2.4 A and 12.4 W at 25 °C. That rail feeds the BQ24074. The BQ24074 input operating range is 4.35 V to 10.2 V, so 5.15 V is inside it, including the module's 5 percent line and load regulation and 200 mV peak-to-peak ripple. While PoE is present, the BQ24074 powers the system output and charges the LiPo at 500 mA. With that input, the system output is regulated to 4.4 V. When PoE drops, the battery feeds that system output.

The DP1435-5V datasheet calls for one output decoupling capacitor. The typical-application drawings show the Ethernet termination and do not print that capacitor. The optional LC filter on the same sheet places 330 µF 16 V at the module output and 10 µF 16 V after the inductor. The board uses those two capacitors across VOUT and GND, close to the module pins, and leaves the inductor off. The 330 µF part is a Panasonic 16SVP330M: 330 µF, 16 V, polymer, 16 mΩ at 100 kHz, 10 × 12.7 mm. The 10 µF part is a Murata GRM21BR61C106KE15: 10 µF, 16 V, X5R, 0805. The 5.15 V rail stays well under 16 V. The BQ24074 IN pin takes its own input capacitor, separate from the DP1435-5V output capacitors.

The BQ24074 typical application uses 1 µF on IN, 4.7 µF on OUT, and 4.7 µF on BAT. The board uses a Murata GRM188R61C105KA12 1 µF 16 V X5R 0603 on IN, and Murata GRM188R61C475KE11 4.7 µF 16 V X5R 0603 parts on OUT and BAT. Fast-charge current is KISET / RISET, with KISET typically 890 AΩ. For 500 mA, RISET is a Yageo RC0603FR-071K78L 1.78 kohm 1 percent resistor from ISET to ground. The PoE input is an adapter, not a USB port, so EN2 is tied to OUT and EN1 is tied to ground. That selects the ILIM resistor. KILIM is typically 1610 AΩ, so a Yageo RC0603FR-071K18L 1.18 kohm 1 percent resistor from ILIM to ground sets the input limit to about 1.36 A. That covers the system load plus the 500 mA charge current, and it stays under the DP1435-5V 2.4 A rating. ITERM is left open, so termination is the default 10 percent of fast-charge current, 50 mA. TMR is left open, so the default safety timers apply: 30 minutes pre-charge and 5 hours fast-charge. CE is tied to ground so charging stays enabled. The Adafruit 328 pack has no thermistor, so TS is held at a valid level with a Yageo RC0603FR-0710KL 10 kohm resistor to ground. CHG and PGOOD are open-drain outputs. CHG pulls low while the battery is charging on the first charge cycle after power-up, CE going low, or exiting overvoltage. Later refresh charges leave CHG high-impedance. CHG flashes at about 2 Hz on a safety-timer fault. PGOOD pulls low when the input is a valid source: above the battery plus the input detect threshold, and below overvoltage. Each pin can sink 15 mA and is rated to 7 V. TI asks for a 1 kohm to 100 kohm pull-up to the logic rail, and for processor monitoring recommends a pull-up on the order of 100 kohm. The board uses a Yageo RC0603FR-07100KL 100 kohm 1 percent 0603 resistor from each pin to 3.3 V. CHG goes to ESP32-S3 GPIO38. PGOOD goes to GPIO39. ESPHome reads both as inverted GPIO binary sensors, so a low pin reports charging or PoE present. PGOOD is the PoE-present sense, because the BQ24074 input is the DP1435-5V 5.15 V rail. The board does not add status LEDs on these pins.

Battery voltage is read from the BQ24074 BAT pin, not from OUT. OUT is regulated to 4.4 V while PoE is present, so it does not show the cell voltage. A single-cell LiPo reaches 4.2 V, which is above the ESP32-S3 ADC range. Two Yageo RC0603FR-07100KL 100 kohm 1 percent 0603 resistors divide BAT by two. At 4.2 V the ADC pin sees 2.1 V, inside the ESP32-S3 12 dB range of about 0 V to 2.9 V. The divider draws about 21 µA at 4.2 V. GPIO1 is ADC1_CH0. A Murata GRM188R71H104KA93 100 nF capacitor sits from GPIO1 to ground, matching the ESP32-S3 datasheet ADC measurement setup. ESPHome uses the `adc` sensor on GPIO1 with `attenuation: 12db` and a multiply filter of 2.0.

The 4.4 V system rail, and the battery voltage when PoE is absent, both feed a TPS63021. That converter makes the 3.3 V rail for the ESP, display, sensors, and W5500. Its input range is 1.8 V to 5.5 V, and it can supply 2 A at 3.3 V when the input is above 2.5 V. The 3.3 V load is about 280 mA.

The TPS63021 typical application uses a 1.5 µH inductor with three 22 µF output capacitors. The inductor is a Coilcraft XFL4020-152MEC: 1.5 µH, 4.1 A saturation at a 10 percent inductance drop, 14.4 mohm typical DCR, 4.0 × 4.0 × 2.1 mm. That saturation current covers the 280 mA rail and the converter's 2 A rating at 3.3 V. Input capacitance is two Murata GRM188R60J106ME84 10 µF 6.3 V X5R ceramics in 0603, placed at VIN. Output capacitance is three Murata GRM188R60J226MEA0 22 µF 6.3 V X5R ceramics in 0603, placed at VOUT. VINA takes a Murata GRM188R71H104KA93 100 nF 50 V X7R 0603, and that value stays at or below 0.22 µF. FB is tied to VOUT because the TPS63021 is the fixed 3.3 V version. EN is tied to the input so the converter starts with the system rail.

A TPS61023 boosts the same system rail to 5 V for the relay coils. One coil draws 40 mA.

The TPS61023 typical 5 V application uses a 1 µH inductor, a 10 µF input capacitor, and two 22 µF output capacitors. The inductor is a Coilcraft XEL4030-102MEC: 1.0 µH, 9.0 A saturation at a 30 percent inductance drop, 8.89 mohm typical DCR, 4.0 × 4.0 × 3.1 mm. That saturation current covers the 40 mA coil load. Input capacitance is a Murata GRM188R61A106MAAL 10 µF 10 V X5R ceramic in 0603, placed at VIN, with a Murata GRM188R71H104KA93 100 nF beside it. Output capacitance is two Murata GRM188R61A226ME15 22 µF 10 V X5R ceramics in 0603, placed at VOUT. The 10 V rating leaves margin above the 5 V rail. Output voltage is set by a Yageo RC0603FR-07732KL 732 kohm 1 percent resistor from VOUT to FB and a Yageo RC0603FR-07100KL 100 kohm 1 percent resistor from FB to ground. A Murata GRM1885C1H221JA01 220 pF 50 V C0G 0603 feedforward capacitor sits across the 732 kohm resistor, which sets the datasheet 1 kHz zero for output capacitance above 40 µF. EN is tied to the input so the 5 V rail starts with the system rail.

Each G5Q-1A4 DC5 coil is 125 ohm and draws 40 mA at 5 V. Must-operate voltage is 75 percent of rated voltage, 3.75 V. Each coil is switched on the low side by an AOS AO3400A: N-channel, SOT-23, 30 V, 5.7 A, gate threshold 1.45 V maximum, and 48 mohm maximum on-resistance at 2.5 V. The ESP32-S3 GPIO drives the gate through a Yageo RC0603FR-07100RL 100 ohm resistor, and a Yageo RC0603FR-0710KL 10 kohm resistor from gate to ground holds the MOSFET off while the pin floats during reset. An onsemi 1N4148WS sits across each coil, cathode to the 5 V coil rail. That diode is SOD-323, 75 V, and 150 mA continuous, which covers the 40 mA coil current.

The DP1435-5V extracts power only. Data uses the same RJ45. A Bourns SM13126PEL sits between the W5500 and the jack. It is a 10/100 transformer rated for 350 mA PoE, with center taps on both the W5500 side and the cable side. The cable-side taps feed the DP1435-5V pins VA1 and VA2 for Alternative A. The jack's spare pairs feed pins VB1 and VB2 for Alternative B. Those four PoE nodes carry the 48 V pairs, so they do not use the WIZnet 75 ohm Bob Smith termination. The jack is an Amphenol RJHSE-5381. It has no magnetics and no termination resistors on the spare pairs, and each contact is rated 1.5 A. The shield returns to board ground through a Murata GR431BR7LA102KW66: 1 nF, 2 kV, X7R, 1206. That series is made for Ethernet LAN isolation and has a surface coating to limit arcing.

The W5500 analog network follows the WIZnet external-transformer schematic. Each TX and RX line has a Yageo RC0603FR-0749R9L 49.9 ohm 1 percent resistor to its device-side center tap. The TX center tap is biased from 3.3 V through a Yageo RC0603FR-0710RL 10 ohm resistor. Each RX line has a Yageo RC0603FR-0782RL 82 ohm series resistor and a Murata GRM188R71H682KA01 6.8 nF 50 V X7R 0603 DC-blocking capacitor, and the RX center tap goes to ground through a KEMET C0603C223K1RACTU: 22 nF, 100 V, X7R, 0603. The older Murata 22 nF 0603 part is discontinued, so the KEMET part is used. TX series damping resistors are Yageo RC0603JR-070RL 0 ohm jumpers. EXRES1 uses a Yageo RC0603FR-0712K4L 12.4 kohm 1 percent resistor to analog ground. TOCAP uses a Murata GRM188R61C475KE11 4.7 µF 16 V X5R 0603. The 1V2O pin uses a Murata GRM188R71H103KA01 10 nF 50 V X7R 0603.

The W5500 digital and power pins follow the same WIZnet external-transformer schematic. Each of the six AVDD pins and the digital VDD pin takes a Murata GRM188R71H104KA93 0.1 µF 50 V X7R 0603 capacitor to ground, placed at the pin. Analog 3.3 V and digital 3.3 V each take a Murata GRM21BR61C106KE15 10 µF 16 V X5R 0805 bulk capacitor. WIZnet asks for a ferrite bead of 100 ohm to 2000 ohm at 100 MHz between digital and analog 3.3 V. The reference schematic uses a 120 ohm 0603 bead. The board uses a Murata BLM18PG121SN1: 120 ohm at 100 MHz, 2 A at 85 °C, 50 mohm maximum DCR, 1.6 × 0.8 × 0.8 mm. That current rating covers the W5500 supply current of about 132 mA. RSTn has an internal pull-up and must stay low for at least 500 µs. A Yageo RC0603FR-074K7L 4.7 kohm resistor pulls RSTn to 3.3 V, matching the WIZ850io module, and the ESP32-S3 can still drive the pin low. SCSn has a Yageo RC0603FR-074K7L 4.7 kohm pull-up so the W5500 stays deselected while the ESP32-S3 pins float during reset. PMODE2, PMODE1, and PMODE0 stay unconnected. Their internal pull-ups select all-capable auto-negotiation. The RSVD pins stay unconnected. VBG stays floating. DNC stays unconnected. INTn is an active-low output to the ESP32-S3. SPI uses mode 0 or mode 3, with SCSn driven by the host so the bus can be shared with the display.

The crystal is an Abracon ABM8-25.000MHZ-D4Y-T: 25 MHz, 18 pF load, ±30 ppm, 3.2 × 2.5 mm, −40 °C to +85 °C. Shunt capacitance is 3 pF maximum. Each crystal pin has a Murata GRM1885C1H180JA01 18 pF 50 V C0G 0603 capacitor to ground, with a Yageo RC0603FR-071ML 1 Mohm feedback resistor and a Yageo RC0603JR-070RL 0 ohm series jumper.

The RJHSE-5381 LEDs are green on the right and yellow on the left. The right LED is LED 1: anode on pin 10, cathode on pin 9. The left LED is LED 2: anode on pin 11, cathode on pin 12. LINKLED drives the green LED and ACTLED drives the yellow LED. Each LED has a Yageo RC0603FR-07330RL 330 ohm resistor from 3.3 V. The W5500 LED pins are active low, so the LED lights when the pin pulls the cathode down.

## Power

- Primary power is 802.3af Class 0 PoE from a UniFi switch, through an SDaPo DP1435-5V. The module is 35.6 × 14.0 × 16.2 mm, through-hole, and the board takes its isolated 5.15 V output.
- The DP1435-5V output is decoupled with a Panasonic 16SVP330M 330 µF 16 V polymer capacitor and a Murata GRM21BR61C106KE15 10 µF 16 V ceramic capacitor, placed across VOUT and GND.
- An Adafruit 328 protected 2500 mAh single-cell LiPo charges from the PoE supply while PoE is present.
- A BQ24074 charges the cell at 500 mA and switches the system output to the battery when PoE drops, without resetting the controller. Charge current is set by a Yageo RC0603FR-071K78L 1.78 kohm 1 percent resistor. Input, output, and battery pins use 1 µF, 4.7 µF, and 4.7 µF ceramics.
- The BQ24074 system output is 4.4 V while the 5.15 V PoE rail is present.
- A TPS63021 makes 3.3 V from the system rail. It uses a Coilcraft XFL4020-152MEC 1.5 µH inductor, two 10 µF input capacitors, and three 22 µF output capacitors. A TPS61023 makes 5 V for the relay coils. It uses a Coilcraft XEL4030-102MEC 1 µH inductor, a 10 µF input capacitor, two 22 µF output capacitors, and Yageo RC0603FR-07732KL 732 kohm and RC0603FR-07100KL 100 kohm feedback resistors.
- Battery power includes the relay coils, not only the logic and the display.
- The 2500 mAh cell is sized for about 4 hours. The display draws about 63 mA at 3.3 V with the backlight up, and the backlight pin can dim it. The W5500 draws about 65 mA with no link and about 132 mA typical at 3.3 V while transmitting on a 100 M link.

## Sensing

- Temperature and relative humidity from an SHT45
- Ambient light from a VEML7700

Light is available for display brightness and as a Home Assistant sensor. Temperature and humidity feed the on-device control and Home Assistant.

The SHT45 is an SHT45-AD1B on the 3.3 V rail. Its typical application places a Murata GRM188R71H104KA93 100 nF capacitor from VDD to ground, close to the sensor. The I2C address is 0x44. The center die pad stays unsoldered, as Sensirion recommends. The VEML7700 also runs from 3.3 V and takes a Murata GRM188R71H104KA93 100 nF capacitor at VDD. Vishay marks the 10 ohm series resistor and 10 µF capacitor as optional for a disturbed supply, so those stay off. The VEML7700 I2C address is 0x10. The display touch controller is at 0x38, so the three devices share one I2C bus. One pair of Yageo RC0603FR-074K7L 4.7 kohm pull-up resistors from SDA and SCL to 3.3 V serves that bus. That value is inside the VEML7700 range of 2.2 kohm to 4.7 kohm and above the SHT45 minimum of 390 ohm. The Waveshare module routes touch I2C through a TXS0108E, which already has internal pull-ups on the cable side.

## Display

- Waveshare 3.5 inch Capacitive Touch LCD (ST7796S + FT6336U)
- ESPHome drives it with `mipi_spi` model `ST7796` and touchscreen platform `ft63x6`
- Module outline is 61.00 × 92.44 mm. Active area is 48.96 × 73.44 mm. Supply is 3.3 V. The Waveshare outline drawing shows a 83.44 × 55.16 mm PCB, four 3.00 mm mounting holes 4.80 mm in from the PCB edges, 6.33 mm from the glass face to the PCB, and 10.31 mm overall thickness
- The board connects through the 15-pin GH1.25 connector. That connector carries VCC, GND, SPI, LCD chip select, data/command, reset, backlight, and the touch I2C, interrupt, and reset pins. The 3V3 pin stays unused. SD_CS stays unused. The 18-pin FPC is unused
- The board header is a JST SM15B-GHS-TB: 15 circuits, 1.25 mm pitch, side entry, surface mount, locking, 1 A and 50 V per contact. It stands 4.25 mm above the board and is 22.00 mm long. The cable mates with a GHR-15V-S housing on each end
- The cable is a 100 mm 15-pin GH-to-GH cable, wired pin 1 to pin 1. The GH1.25 cable shipped with the display is GH-to-Dupont and is not used
- VCC is fed from the 3.3 V rail so the display logic matches the ESP32-S3
- LCD_BL is pin 11 on the 15-pin connector. On the Waveshare module that pin drives an SS8050 NPN through 1 kohm. The transistor emitter is ground, and the collector switches LEDK. LEDA is fed from the module 3.3 V rail, and LEDK has a 10 ohm resistor at the panel. The SS8050 is SOT-23, 1.5 A, and 25 V, which covers the backlight current. The ESP32-S3 GPIO only drives the transistor base, about 2.6 mA at 3.3 V
- The board drives LCD_BL from an ESP32-S3 GPIO with LEDC PWM. A Yageo RC0603FR-0710KL 10 kohm resistor from LCD_BL to ground holds the backlight off while that pin floats during reset. ESPHome uses a `ledc` output at 1000 Hz and a `monochromatic` light, active high. Full brightness is the published 63 mA module current. A dimmed-backlight current is still unpublished
- LCD_CS is pin 8, LCD_DC is pin 9, LCD_RST is pin 10, TP_INT is pin 14, and TP_RST is pin 15. SD_CS stays unused. Each of those control pins is driven or read by an ESP32-S3 GPIO
- LCD_CS is active low. A Yageo RC0603FR-074K7L 4.7 kohm resistor pulls LCD_CS to 3.3 V so the display stays deselected while the ESP32-S3 pins float during reset. LCD_DC is driven by the ESP32-S3 with no extra resistor
- LCD_RST is active low. The Waveshare module already places 4.7 kohm pull-ups on the reset path and level-shifts it with an NDC7002N. The ST7796S needs a hardware reset pulse of at least 10 µs. ESPHome uses `reset_pin` on the `mipi_spi` display
- TP_RST is active low. The FT6336U needs reset held low for at least 5 ms, then about 300 ms before it reports touch. The Waveshare module already pull-ups TP_RST with 4.7 kohm. ESPHome uses `reset_pin` on the `ft63x6` touchscreen
- TP_INT is an active-low interrupt from the FT6336U. The Waveshare module routes it through the TXS0108E, which already has internal pull-ups of 4 kohm when driving high and 40 kohm when driving low. The board does not add another pull-up on TP_INT. ESPHome uses `interrupt_pin` on the `ft63x6` touchscreen
- Local view of measured temperature and humidity
- Local adjustment of the heat and cool setpoints
- Local selection of off, heat, cool, and auto
- Indication of which call is active
- The Waveshare panel is used in its native 320×480 portrait orientation. LVGL draws one dark page: current temperature and humidity at the top, the active call under them, heat and cool spinboxes with plus and minus buttons, Off / Heat / Cool / Auto buttons, PoE or battery status, charge state, battery voltage, and a brightness slider from 10 percent to 100 percent. Auto maps to ESPHome `HEAT_COOL`. The thermostat uses `heat_cool_mode: true` so both setpoints stay user-adjustable

## Enclosure

- The controller mounts on a US single-gang device box. NEMA WD 6 box-mount plates use two #6-32 screws 83.3 mm apart on the vertical centerline. A standard single-gang wallplate is 69.8 × 114.3 mm
- The Waveshare module is mounted portrait, 61.00 mm wide and 92.44 mm tall. That height is greater than the 83.3 mm box-screw spacing, so the box screws cannot pass through a faceplate that also covers the display
- The faceplate is 80 × 130 mm. It covers the single-gang opening and leaves a margin around the 61.00 × 92.44 mm module. The display window is the 48.96 × 73.44 mm active area
- A rear bracket takes the two #6-32 box screws on the 83.3 mm spacing. Those screws sit behind the display, because 83.3 mm is less than the 92.44 mm portrait height. The faceplate screws to the bracket outside the display outline. The display is retained by its four 3.00 mm holes
- Openings for the SHT45 and VEML7700 sit in the lower faceplate margin, below the display window
- Enclosure depth behind the faceplate is 45 mm. That stack is the 10.31 mm display, the PCB, the 15.8 mm G5Q-1A4 relays, and the 7.9 mm battery pouch, plus clearance. A 2.5 inch deep single-gang box still has room behind that stack for the HVAC wires
- The display cable is 100 mm, long enough to fold between the Waveshare module and the board header with a service loop
- The backup cell is an Adafruit 328: protected 2500 mAh LiPo, 3.7 V nominal, 50 × 60 × 7.3 mm, about 50 g, JST PHR-2 plug, no thermistor. The cell datasheet lists a 785060 pack at 7.9 × 50.5 × 60.5 mm maximum with the protection board. The board header is a JST B2B-PH-K-S: 2 circuits, 2.0 mm pitch, top entry, through-hole, 2 A, 8 mm mated height. Red is positive and black is negative. Confirm polarity with a meter before the first connection. Charge current stays at 500 mA. TS stays held with the 10 kohm resistor because the pack has no thermistor

## PCB outline

- The board is 74 × 124 mm, 1.6 mm thick, four layers. That outline sits 3 mm inside the 80 × 130 mm faceplate
- Four M3 holes, 3.2 mm diameter, sit 4 mm in from each corner. Hole centers are 4 mm and 70 mm across, and 4 mm and 120 mm up
- The SHT45 and VEML7700 sit on the bottom edge, behind the faceplate sensor openings
- The RJHSE-5381 and the Phoenix Contact 1844236 header sit on the lower edge, toward the single-gang box
- The GCT USB4085-GF-A sits on a side edge
- The ESP32-S3-WROOM-1 sits on an edge with the PCB antenna keepout clear of copper
- The JST SM15B-GHS-TB sits near the display cable
- The Adafruit 328 pouch sits in the enclosure beside the board, inside the 45 mm depth

## Schematic

- Schematic capture and PCB layout use EasyEDA. The project lives in `hardware/pcb/` as `climate-controller`. Schematic pages are Power, MCU, Ethernet, Display, Relays, and Sensors. The PCB is the 74 × 124 mm four-layer 1.6 mm board
- EasyEDA net classes are Power, Signal, USB, and Ethernet. Power covers 5V_POE, BAT, SYS, 3V3, 5V_COIL, and GND. USB covers the 90 ohm differential pair. Ethernet covers the W5500 differential pairs and the PoE pairs. Signal covers the remaining nets
- EasyEDA design rules follow a four-layer JLCPCB-style stack: top signal, inner ground, inner power, bottom signal. USB and Ethernet pairs stay length-matched over continuous ground
- Nets that cross pages are POE_VA1, POE_VA2, POE_VB1, POE_VB2, 5V_POE, BAT, SYS, 3V3, 5V_COIL, and GND. USB VBUS stays on the MCU page and does not join those rails
- The Power page holds the DP1435-5V, BQ24074, TPS63021, TPS61023, battery header, and their passives
- DP1435-5V pins: 1 VA1, 2 VA2, 3 VB1, 4 VB2, 5 GND, 6 VOUT. VOUT is 5V_POE. The Panasonic 16SVP330M and Murata GRM21BR61C106KE15 sit across VOUT and GND. VA1 and VA2 come from the Ethernet page cable-side center taps. VB1 and VB2 come from jack pins 4/5 and 7/8
- BQ24074 is the RGT VQFN-16. IN is 5V_POE with the 1 µF capacitor. OUT is SYS with the 4.7 µF capacitor. BAT is the cell positive with the 4.7 µF capacitor. ISET is the 1.78 kohm resistor to ground. ILIM is the 1.18 kohm resistor to ground. EN2 is tied to OUT. EN1, CE, and VSS go to ground. TS takes the 10 kohm resistor to ground. ITERM and TMR stay open. CHG and PGOOD each take a 100 kohm pull-up to 3V3. The thermal pad goes to ground
- The battery header is a JST B2B-PH-K-S. Pin 1 is GND. Pin 2 is BAT. That matches Adafruit PH polarity: looking at the plug from the wire side with the key ridge on top, red is on the left
- TPS63021 VIN and EN are SYS. VOUT and FB are 3V3. VINA takes the 100 nF capacitor. The XFL4020-152MEC sits between L1 and L2. Two 10 µF capacitors sit at VIN. Three 22 µF capacitors sit at VOUT
- TPS61023 VIN and EN are SYS. VOUT is 5V_COIL. The XEL4030-102MEC sits between SW and VIN. The 10 µF and 100 nF capacitors sit at VIN. Two 22 µF capacitors sit at VOUT. FB takes the 732 kohm resistor from VOUT and the 100 kohm resistor to ground, with the 220 pF capacitor across the 732 kohm resistor
- Battery voltage is divided from BAT by two 100 kohm resistors into GPIO1, with 100 nF at the ADC pin
- BQ24074 RGT pins: 1 TS, 2 and 3 BAT, 4 CE, 5 EN2, 6 EN1, 7 PGOOD, 8 VSS, 9 CHG, 10 and 11 OUT, 12 ILIM, 13 IN, 14 TMR, 15 ITERM, 16 ISET. The thermal pad goes to GND with VSS
- TPS63021 DSJ pins: 1 VINA, 2 GND, 3 FB, 4 and 5 VOUT, 6 and 7 L2, 8 and 9 L1, 10 and 11 VIN, 12 EN, 13 PS/SYNC, 14 PG. FB is tied to VOUT. EN is tied to VIN. PS/SYNC is tied to GND so power-save stays enabled. PG stays open. The thermal pad is PGND. GND and PGND meet at one point near pin 2
- TPS61023 DRL pins: 1 FB, 2 EN, 3 VIN, 4 GND, 5 SW, 6 VOUT. EN is tied to VIN. The XEL4030-102MEC sits between VIN and SW
- The 16SVP330M negative stripe marks GND. The positive terminal is 5V_POE
- The MCU page holds the ESP32-S3-WROOM-1-N16R8, reset and boot switches, native USB, and the GPIO map already recorded
- ESP32-S3-WROOM-1 pins: 1 GND, 2 3V3, 3 EN, 4 GPIO4, 5 GPIO5, 6 GPIO6, 7 GPIO7, 8 GPIO15, 9 GPIO16, 10 GPIO17, 11 GPIO18, 12 GPIO8, 13 GPIO19, 14 GPIO20, 15 GPIO3, 16 GPIO46, 17 GPIO9, 18 GPIO10, 19 GPIO11, 20 GPIO12, 21 GPIO13, 22 GPIO14, 23 GPIO21, 24 GPIO47, 25 GPIO48, 26 GPIO45, 27 GPIO0, 28 GPIO35, 29 GPIO36, 30 GPIO37, 31 GPIO38, 32 GPIO39, 33 GPIO40, 34 GPIO41, 35 GPIO42, 36 GPIO44, 37 GPIO43, 38 GPIO2, 39 GPIO1, 40 GND, 41 EPAD GND. Pins 1, 40, and 41 go to GND. Pin 2 is 3V3, with the 22 µF and 100 nF capacitors at the pin
- EN has the 10 kohm pull-up to 3V3, the 1 µF capacitor to GND, and the reset switch to GND. GPIO0 has the 10 kohm pull-up to 3V3 and the boot switch to GND. Each NTC013-AA1J-A160T is SPST normally open: terminals 1 and 2 are common, terminals 3 and 4 are common, and a press joins those two pairs
- GPIO map on the MCU page: GPIO1 battery ADC, GPIO4 LCD_RST, GPIO5 LCD_BL, GPIO6 TP_INT, GPIO7 TP_RST, GPIO8 I2C SDA, GPIO9 LCD_DC, GPIO10 LCD_CS, GPIO11 SPI MOSI, GPIO12 SPI clock, GPIO13 SPI MISO, GPIO14 W5500 SCSn, GPIO15 W5500 RSTn, GPIO16 W5500 INTn, GPIO17 heat relay gate, GPIO18 I2C SCL, GPIO19 USB_D−, GPIO20 USB_D+, GPIO21 cool relay gate, GPIO38 BQ24074 CHG, GPIO39 BQ24074 PGOOD. GPIO2, GPIO40 through GPIO44, GPIO47, and GPIO48 stay spare. GPIO3, GPIO35, GPIO36, GPIO37, GPIO45, and GPIO46 stay unused
- USB4085-GF-A: A1, A12, B1, B12, and the shell go to GND. A4, A9, B4, and B9 are VBUS and go only to the USBLC6-2SC6 VBUS pin. A5 CC1 and B5 CC2 each take a 5.1 kohm pull-down to GND. A6 and B6 are D+. A7 and B7 are D−. A8 and B8 stay unused. Each USB data line has a 22 ohm series resistor to GPIO20 for D+ and GPIO19 for D−
- USBLC6-2SC6: pins 1 and 6 are I/O1 on D+, pins 3 and 4 are I/O2 on D−, pin 2 is GND, and pin 5 is VBUS with the 100 nF capacitor to GND. USB VBUS does not feed 5V_POE, BAT, SYS, 3V3, or 5V_COIL
- The Ethernet page holds the W5500, SM13126PEL, RJHSE-5381, crystal, and the WIZnet analog and digital parts. Cable-side center taps leave that page as POE_VA1 and POE_VA2
- W5500 pins: 1 TXN, 2 TXP, 5 RXN, 6 RXP, 10 EXRES1, 20 TOCAP, 22 1V2O, 23 RSVD to GND, 25 LINKLED, 27 ACTLED, 28 VDD, 29 GND, 30 XI, 31 XO, 32 SCSn, 33 SCLK, 34 MISO, 35 MOSI, 36 INTn, 37 RSTn. AVDD pins 4, 8, 11, 15, 17, and 21 take 0.1 µF to AGND. VDD takes 0.1 µF to GND. AGND pins 3, 9, 14, 16, 19, and 48 go to analog ground. Analog 3.3 V is 3V3 through the BLM18PG121SN1 ferrite bead. Digital 3.3 V is 3V3. Each rail has a 10 µF bulk capacitor. EXRES1 takes the 12.4 kohm resistor to AGND. TOCAP takes the 4.7 µF capacitor. 1V2O takes the 10 nF capacitor. VBG, DNC, PMODE, SPDLED, DUPLED, NC, and RSVD pins 38 through 42 stay unconnected
- SPI on the Ethernet page: SCSn is GPIO14 with the 4.7 kohm pull-up, SCLK is GPIO12, MISO is GPIO13, MOSI is GPIO11, RSTn is GPIO15 with the 4.7 kohm pull-up, and INTn is GPIO16
- The ABM8 crystal sits between XI and XO, with 18 pF to GND on each pin, the 1 Mohm feedback resistor, and the 0 ohm series jumper
- SM13126PEL: pin 1 TD1+ and pin 3 TD1− are the W5500 TX pair through 0 ohm jumpers. Pin 2 CT1 is the TX center tap, biased from 3.3 V through 10 ohm, with 49.9 ohm from TXP and TXN. Pin 6 TD2+ and pin 8 TD2− are the W5500 RX pair through 82 ohm and 6.8 nF. Pin 7 CT2 is the RX center tap to GND through 22 nF, with 49.9 ohm from RXP and RXN. Cable side: pin 16 TX1+ to jack pin 1, pin 14 TX1− to jack pin 2, pin 15 CT1 as POE_VA2, pin 11 TX2+ to jack pin 3, pin 9 TX2− to jack pin 6, pin 10 CT2 as POE_VA1. Pins 4, 5, 12, and 13 stay unused
- RJHSE-5381: pins 1, 2, 3, and 6 carry 10/100 data. Pins 4 and 5 are tied as POE_VB1. Pins 7 and 8 are tied as POE_VB2. The shield returns through the 1 nF 2 kV capacitor. Green LED anode pin 10 and cathode pin 9 take LINKLED. Yellow LED anode pin 11 and cathode pin 12 take ACTLED. Each LED has a 330 ohm resistor from 3.3 V
- The Display page holds the JST SM15B-GHS-TB. Pin 1 VCC is 3V3. Pin 2 3V3 stays unused. Pin 3 is GND. Pin 4 MISO is GPIO13. Pin 5 MOSI is GPIO11. Pin 6 SCLK is GPIO12. Pin 7 SD_CS stays unused. Pin 8 LCD_CS is GPIO10 with the 4.7 kohm pull-up. Pin 9 LCD_DC is GPIO9. Pin 10 LCD_RST is GPIO4. Pin 11 LCD_BL is GPIO5 with the 10 kohm pulldown. Pin 12 TP_SDA is GPIO8. Pin 13 TP_SCL is GPIO18. Pin 14 TP_INT is GPIO6. Pin 15 TP_RST is GPIO7
- SM15B-GHS-TB circuit 1 is the JST-marked pin 1 on the side-entry header. The 100 mm cable uses a GHR-15V-S housing on each end and is wired pin 1 to pin 1. Waveshare pin 1 is VCC. The two header reinforcement tabs are mechanical solder tabs
- Display SPI shares GPIO11 MOSI, GPIO12 clock, and GPIO13 MISO with the W5500. LCD_CS stays high through the 4.7 kohm pull-up while the W5500 is selected. Touch I2C shares GPIO8 SDA and GPIO18 SCL with the Sensors page. The Waveshare TXS0108E already pull-ups the cable-side I2C lines
- The Relays page holds the two G5Q-1A4 DC5 coils, AO3400A drivers, 1N4148WS diodes, and the 1844236 header. R feeds both commons. W is heat normally-open. Y is cool normally-open. C stays isolated from GND
- Each G5Q-1A4 DC5, bottom view: coil terminals 1 and 5 have no polarity, terminal 2 is COM, terminal 3 is NO, and there is no terminal 4. Heat relay COM and cool relay COM both take R. Heat NO is W. Cool NO is Y
- Heat coil: terminal 1 is 5V_COIL. Terminal 5 goes to the heat AO3400A drain. Cool coil: terminal 1 is 5V_COIL. Terminal 5 goes to the cool AO3400A drain. Each 1N4148WS cathode is 5V_COIL and anode is the MOSFET drain. SOD-323 pin 1 is the cathode, marked by the band
- AO3400A SOT-23: pin 1 gate, pin 2 source to GND, pin 3 drain. Heat gate is GPIO17 through the 100 ohm resistor, with the 10 kohm pulldown to GND. Cool gate is GPIO21 through the 100 ohm resistor, with the 10 kohm pulldown to GND
- 1844236 header pins, left to right: 1 R, 2 C, 3 W, 4 Y. C lands on pin 2 and stays isolated from GND
- The Sensors page holds the SHT45-AD1B, VEML7700, their 100 nF capacitors, and the 4.7 kohm I2C pull-ups
- SHT45-AD1B DFN, top view: pin 1 SDA, pin 2 SCL, pin 3 VDD, pin 4 VSS. Pin 1 is marked by the filled circle beside SH4. VDD is 3V3 with the 100 nF capacitor to GND. VSS is GND. The center die pad stays unsoldered. I2C address is 0x44
- VEML7700: pin 1 SCL, pin 2 VDD, pin 3 GND, pin 4 SDA. VDD is 3V3 with the 100 nF capacitor to GND. The optional 10 ohm series resistor and 10 µF capacitor stay off. I2C address is 0x10
- Shared I2C: SDA is GPIO8 and SCL is GPIO18. One 4.7 kohm pull-up from SDA to 3V3 and one 4.7 kohm pull-up from SCL to 3V3 serve the SHT45, VEML7700, and the display touch bus

## Outputs

- Two Omron G5Q-1A4 DC5 relays, exposed individually to Home Assistant
- Heat call and cool call, as dry contacts on the normally-open terminals
- Contacts rated 10 A at 125 VAC, used on a 24 VAC class 2 HVAC circuit
- Each 5 V coil draws 40 mA. The ESP32-S3 drives each coil through an AOS AO3400A, with an onsemi 1N4148WS flyback diode across the coil
- HVAC wires land on a Phoenix Contact 1952283 (FMC 1,5/ 4-ST-3,5) plug that mates with a 1844236 (MC 1,5/ 4-G-3,5) header: 4 positions, 3.5 mm pitch, side entry, push-in spring clamp, COMBICON FMC 1,5. The header is horizontal, through-hole, wave solder. The plug is rated 8 A at 160 V IEC, 8 A at 150 V UL in use group B for field wiring, and 8 A at 50 V UL in use group C for factory wiring. The header is rated 8 A at 160 V IEC and 8 A at 300 V UL in use groups B and D. Plug wire range is 24 AWG to 16 AWG, so 18 AWG thermostat wire fits. Strip length is 10 mm. The terminals are R, C, W, and Y. R feeds both relay commons. W is the heat normally-open contact. Y is the cool normally-open contact. C is a landing for the transformer common and stays isolated from board ground
- On-device logic drives the relays from mode, setpoints, and measured temperature
- Home Assistant can change mode and setpoints. It does not have to turn the relays on itself for normal operation

## Home Assistant

- Firmware is ESPHome on an ESP32-S3-WROOM-1-N16R8, with PSRAM enabled for LVGL
- Home Assistant is reached over Ethernet on the PoE cable, through a W5500
- GPIO35, GPIO36, and GPIO37 stay unused. The N16R8 module uses them for octal PSRAM
- The display and the W5500 share one hardware SPI bus on the FSPI pins: GPIO12 clock, GPIO11 MOSI, and GPIO13 MISO. Each device has its own chip select. The W5500 uses SPI mode 0 or mode 3
- GPIO map:
  - GPIO0: boot strap, Yageo RC0603FR-0710KL 10 kohm pull-up, boot switch to ground
  - GPIO1: battery voltage ADC
  - GPIO4: LCD_RST
  - GPIO5: LCD_BL PWM
  - GPIO6: TP_INT
  - GPIO7: TP_RST
  - GPIO8: I2C SDA
  - GPIO9: LCD_DC
  - GPIO10: LCD_CS
  - GPIO11: SPI MOSI
  - GPIO12: SPI clock
  - GPIO13: SPI MISO
  - GPIO14: W5500 SCSn
  - GPIO15: W5500 RSTn
  - GPIO16: W5500 INTn
  - GPIO17: heat relay gate
  - GPIO18: I2C SCL
  - GPIO19: USB_D−
  - GPIO20: USB_D+
  - GPIO21: cool relay gate
  - GPIO38: BQ24074 CHG
  - GPIO39: BQ24074 PGOOD
- GPIO3, GPIO45, and GPIO46 stay unused so the strapping pins keep their default levels. GPIO2, GPIO40 through GPIO44, GPIO47, and GPIO48 stay spare. GPIO43 and GPIO44 are UART0
- The W5500 takes a Murata GRM188R71H104KA93 0.1 µF capacitor at each AVDD and VDD pin, a Murata GRM21BR61C106KE15 10 µF 16 V bulk capacitor on digital 3.3 V and on analog 3.3 V, and a Murata BLM18PG121SN1 ferrite bead between those rails. RSTn and SCSn each have a Yageo RC0603FR-074K7L 4.7 kohm pull-up to 3.3 V. PMODE pins stay unconnected for auto-negotiation
- The module runs from the 3.3 V rail. Espressif requires that rail to supply at least 500 mA. The TPS63021 can supply 2 A at 3.3 V
- The module peripheral schematic places a Murata GRM188R60J226MEA0 22 µF 6.3 V X5R 0603 and a Murata GRM188R71H104KA93 100 nF from the module 3.3 V pin to ground, close to the module
- EN must not float. A Yageo RC0603FR-0710KL 10 kohm resistor pulls EN to 3.3 V, and a Murata GRM188R61C105KA12 1 µF 16 V X5R 0603 from EN to ground delays enable until the rail is stable
- GPIO0 has a Yageo RC0603FR-0710KL 10 kohm pull-up to 3.3 V so the module boots from flash. GPIO0 has no large capacitor
- Reset and boot each use a T-MEC NTC013-AA1J-A160T: SMT, vertical, normally open, 4.20 × 3.20 × 2.50 mm, 160 gf, 0.20 mm travel, J terminals, 100,000 cycles. The NTC013 series is rated 16 V and 50 mA. The reset switch pulls EN to ground and must stay closed at least 50 µs. The boot switch pulls GPIO0 to ground. Joint download boot is GPIO0 low and GPIO46 low: hold boot, press and release reset, then release boot. Native USB Serial/JTAG can also download without those buttons
- GPIO45 and GPIO46 keep their default strapping levels. The N16R8 module fixes VDD_SPI in eFuse, so GPIO45 does not set the PSRAM voltage
- Firmware download and logs use the native USB Serial/JTAG pins, GPIO19 for USB_D− and GPIO20 for USB_D+. Each USB line has a Yageo RC0603FR-0722RL 22 ohm series resistor
- The USB connector is a GCT USB4085-GF-A: USB 2.0 Type-C receptacle, 16 contacts, through-hole, top mount, horizontal, side entry, 3.46 mm profile, 9.17 mm body length, 48 V, 5 A, 20,000 mating cycles. A6 is tied to B6 as D+, and A7 is tied to B7 as D−. SBU1 and SBU2 stay unused. The shell goes to board ground
- CC1 and CC2 each take a Yageo RC0603FR-075K1L 5.1 kohm pull-down to ground so a USB-C host sees a sink and a C-to-C cable can carry data
- An ST USBLC6-2SC6 sits at the connector. It is SOT23-6, protects D+, D−, and VBUS, 3.5 pF maximum I/O-to-ground capacitance, and IEC 61000-4-2 level 4. A Murata GRM188R71H104KA93 100 nF capacitor sits from the protector VBUS pin to ground
- USB VBUS does not feed the PoE, battery, or 3.3 V rails. The board stays powered from PoE or the LiPo while a cable is plugged in for download and logs
- The USB pair is routed as a 90 ohm differential pair, equal length, over continuous ground, with the series resistors and optional unpopulated capacitors close to the module
- Sensors, mode, both setpoints, and both relays are entities in Home Assistant
- The device still enforces setpoints if Home Assistant or the Ethernet link is unreachable
- Firmware lives in `firmware/esphome/climate-controller.yaml`. It uses `esp32-s3-devkitc-1`, 16 MB flash, octal PSRAM, native USB Serial/JTAG logs, W5500 Ethernet on the shared SPI bus, SHT45 at 0x44, VEML7700 at 0x10, ST7796 `mipi_spi`, FT6336U `ft63x6`, GPIO1 battery ADC, inverted CHG and PGOOD sensors, interlocked heat and cool switches, 1000 Hz backlight PWM, and a dual-setpoint thermostat. API and OTA secrets stay in gitignored `secrets.yaml`. LVGL renders the portrait thermostat page described in the Display section

## Setpoint retention

Setpoints survive a complete power loss, including a dead or removed battery. Storage is on-device non-volatile memory (ESPHome preferences in flash). The thermostat uses `restore_mode: RESTORE_DEFAULT_OFF`. The heat and cool switches use `restore_mode: ALWAYS_OFF` so a reboot does not leave a call latched on.

Retained values:

- Heat setpoint
- Cool setpoint
- Operating mode (off, heat, cool, auto)
- Display brightness preference, set from the LVGL brightness slider

## Repository contents

This repository is the home for the whole design:

- ESPHome YAML and any supporting firmware files
- Schematic and PCB files
- 3D CAD for the enclosure and mechanical parts, with portable STEP or STL exports

## Selected during design

These follow from the decisions above. They are not product choices anymore, but they are not fixed parts yet.

- EasyEDA schematic files for the Power, MCU, Ethernet, Display, Relays, and Sensors pages
- EasyEDA PCB layout on the 74 × 124 mm four-layer outline
