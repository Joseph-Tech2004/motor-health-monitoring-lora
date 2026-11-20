# Firmware

The Arduino (ESP32) source for the two nodes is being cleaned up (Wi-Fi and email credentials removed) and will be added here:

- `tx_sensor_node/` — reads the three PZEM-004T sensors and the DS18B20, builds the checksummed packet, transmits over LoRa.
- `rx_gateway_node/` — validates packets, applies thresholds with debounce and cooldown, sends email alerts and serves the web dashboard.
