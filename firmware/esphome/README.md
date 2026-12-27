# ESPHome firmware

Device YAML for the climate controller goes here.

The configuration should:

- Publish temperature, humidity, ambient light, both relays, and the setpoints to Home Assistant
- Run local control so the relays follow setpoints when Home Assistant is down
- Restore setpoints from flash after a power cycle (`restore_value` / preferences)

Do not commit Wi-Fi credentials or API keys. Keep those in `secrets.yaml`, which is gitignored.
