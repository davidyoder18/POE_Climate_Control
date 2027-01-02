# PoE Climate Controller

Wall controller that measures the room, shows status on a capacitive touch display, and drives two relay outputs. It is powered by PoE, keeps running from a LiPo when PoE drops, and appears in Home Assistant through ESPHome. Setpoints are stored in non-volatile memory so they survive a full power loss.

## Features

- SDaPo DP1435-5V 802.3af PoE for power and Ethernet data from a UniFi switch, with a Panasonic 16SVP330M 330 µF output capacitor and a Murata GRM21BR61C106KE15 10 µF 16 V ceramic, a BQ24074 charging at 500 mA with CHG and PGOOD pulled up to 3.3 V and read by the ESP32-S3, battery voltage measured on GPIO1 through a 100 kohm divider, and a 2500 mAh LiPo for about 4 hours of backup
- SHT45 temperature and humidity, VEML7700 ambient light, each with a 100 nF decoupling capacitor, on one I2C bus with 4.7 kohm pull-ups
- Waveshare 3.5 inch capacitive touch display (ST7796S and FT6336U, ESPHome), connected by a 100 mm 15-pin GH-to-GH cable to a JST SM15B-GHS-TB, with LCD_BL dimmed by ESP32-S3 PWM and a 10 kohm pulldown, a 4.7 kohm LCD_CS pull-up, and LCD_RST, TP_RST, and TP_INT wired to the ESP32-S3
- 80 × 130 mm faceplate on a US single-gang box, with the display in portrait and the box screws on a rear bracket behind the screen. Enclosure depth behind the faceplate is 45 mm
- Adafruit 328 protected 2500 mAh LiPo, 50 × 60 × 7.3 mm, plugged into a JST B2B-PH-K-S header
- 74 × 124 mm four-layer PCB with four M3 mounting holes, inset 3 mm from the faceplate
- EasyEDA schematic and four-layer PCB: Power, MCU, Ethernet, Display, Relays, and Sensors pages. The MCU page maps the ESP32-S3-WROOM-1 pins, reset and boot switches, and native USB. The Ethernet page maps the W5500, SM13126PEL, and RJHSE-5381. The Relays page maps the G5Q contacts, AO3400A drivers, and R/C/W/Y header. The Sensors page maps the SHT45 and VEML7700 I2C pins. The Display page maps the SM15B-GHS-TB header, shared SPI, and touch I2C. The Power page maps the BQ24074, TPS63021, and TPS61023 pins
- Heat and cool calls on two Omron G5Q-1A4 DC5 dry-contact relays, driven by AO3400A MOSFETs with 1N4148WS flyback diodes, landed on a Phoenix Contact 1952283 push-in plug and 1844236 header for R/C/W/Y, with off / heat / cool / auto
- ESP32-S3-WROOM-1-N16R8 with 22 µF and 100 nF module decoupling, a 10 kohm and 1 µF EN delay, a 10 kohm GPIO0 pull-up, T-MEC NTC013-AA1J-A160T reset and boot switches, and a GPIO map that shares FSPI between the display and the W5500, plus a WIZnet W5500 with 0.1 µF pin decoupling, 10 µF bulk capacitors, a Murata BLM18PG121SN1 ferrite bead, 4.7 kohm RSTn and SCSn pull-ups, an Abracon ABM8 25 MHz crystal, Bourns SM13126PEL magnetics, and an Amphenol RJHSE-5381 jack, Home Assistant via ESPHome over Ethernet
- Native USB download and logs on a GCT USB4085-GF-A Type-C receptacle, with 5.1 kohm CC pull-downs and an ST USBLC6-2SC6 ESD protector. USB VBUS does not power the board
- 3.3 V from a TPS63021 with a Coilcraft XFL4020-152MEC 1.5 µH inductor, two 10 µF input capacitors, and three 22 µF output capacitors
- 5 V relay-coil rail from a TPS61023 with a Coilcraft XEL4030-102MEC 1 µH inductor, a 10 µF input capacitor, two 22 µF output capacitors, and 732 kohm and 100 kohm feedback resistors
- Remaining resistors are Yageo RC0603 1 percent 0603 parts, with Yageo RC0603JR-070RL 0 ohm jumpers
- ESPHome firmware in `firmware/esphome/climate-controller.yaml` maps the GPIO pins, sensors, relays, display, dual-setpoint thermostat, and a portrait LVGL page for local control
- Setpoints retained across power cycles

## Repository layout

| Path | Contents |
| --- | --- |
| `docs/` | Requirements and design notes |
| `firmware/esphome/` | ESPHome device configuration |
| `hardware/pcb/` | Schematic and PCB design files |
| `hardware/cad/` | Enclosure and other 3D CAD, plus STEP/STL exports |

Product choices are recorded in [docs/requirements.md](docs/requirements.md). EasyEDA schematic pages and PCB layout are still open.
