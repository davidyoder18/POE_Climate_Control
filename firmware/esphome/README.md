# ESPHome firmware

Device YAML for the climate controller is `climate-controller.yaml`.

The configuration:

- Runs on an ESP32-S3-WROOM-1-N16R8 with 16 MB flash and octal PSRAM
- Talks to Home Assistant over W5500 Ethernet on the shared SPI bus
- Publishes temperature, humidity, ambient light, battery voltage, charge state, PoE present, both relays, and the setpoints
- Runs local thermostat control so the relays follow setpoints when Home Assistant is down
- Restores mode and setpoints from flash after a power cycle
- Drives the Waveshare ST7796 display and FT6336U touch controller with one portrait LVGL page for temperature, humidity, setpoints, mode, call state, power status, and brightness. The module mounts portrait behind the 80 × 130 mm faceplate

Do not commit API keys or OTA passwords. Keep those in `secrets.yaml`, which is gitignored.
