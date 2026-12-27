# PoE Climate Controller

Wall controller that measures the room, shows status on a capacitive touch display, and drives two relay outputs. It is powered by PoE, keeps running from a LiPo when PoE drops, and appears in Home Assistant through ESPHome. Setpoints are stored in non-volatile memory so they survive a full power loss.

## Features

- PoE power, with a LiPo backup supply when PoE fails
- Temperature, humidity, and ambient light sensing
- Capacitive touch display
- Two relay outputs
- Home Assistant integration via ESPHome
- Setpoints retained across power cycles

## Repository layout

| Path | Contents |
| --- | --- |
| `docs/` | Requirements and design notes |
| `firmware/esphome/` | ESPHome device configuration |
| `hardware/pcb/` | Schematic and PCB design files |
| `hardware/cad/` | Enclosure and other 3D CAD, plus STEP/STL exports |

Part numbers, display size, relay loads, and battery runtime are not chosen yet. See [docs/requirements.md](docs/requirements.md).
