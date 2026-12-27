# Requirements

## Purpose

A single wall-mounted climate controller. It senses the room, lets someone adjust setpoints on the device, switches two loads through relays, and reports the same state to Home Assistant.

## Power

- Primary power is PoE.
- A LiPo battery supplies the controller when PoE is absent.
- Charging happens from the PoE supply while PoE is present.
- The power path switches to the battery without resetting the controller.
- The design must state whether the relays stay energized on battery, or whether battery power is only for the controller, display, and sensors.

## Sensing

- Temperature
- Relative humidity
- Ambient light

Light is available for display brightness and as a Home Assistant sensor. Temperature and humidity feed the on-device control and Home Assistant.

## Display

- Capacitive touch screen
- Local view of measured temperature and humidity
- Local adjustment of setpoints
- Indication of output state (which relays are on)

## Outputs

- Two relay outputs
- Each relay is exposed to Home Assistant
- The on-device logic can drive the relays from setpoints and measured temperature

What each relay switches (heat, cool, fan, or a dry contact into existing equipment) is still an open choice. Contact ratings follow that load.

## Home Assistant

- Firmware is ESPHome
- Sensors, setpoints, and both relays are entities in Home Assistant
- Home Assistant can read measurements and change setpoints
- The device still enforces setpoints if Home Assistant is unreachable

## Setpoint retention

Setpoints survive a complete power loss, including a dead or removed battery. Storage is on-device non-volatile memory (ESPHome preferences in flash), not only RAM kept alive by the battery.

Retained values include:

- Heat and cool setpoints, or the single setpoint plus mode, once the control model is chosen
- Operating mode, if the UI has one (off, heat, cool, auto)
- Display brightness preference, if the user can set it

## Repository contents

This repository is the home for the whole design:

- ESPHome YAML and any supporting firmware files
- Schematic and PCB files
- 3D CAD for the enclosure and mechanical parts, with portable STEP or STL exports

## Open decisions

- Control model: single setpoint with mode, or separate heat and cool setpoints
- What the two relays connect to, and their voltage and current
- Whether relays must operate from the battery
- Target backup runtime and LiPo capacity
- Display size and module
- Sensor parts (combined temperature/humidity versus separate sensors)
- Enclosure size and wall-box mounting
- PoE powered-device class and the voltage the board expects from the PoE module
