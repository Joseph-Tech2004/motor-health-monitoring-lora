# Smart Motor Health Monitoring System (IoT + LoRa)

**Long-range wireless condition monitoring for three-phase industrial induction motors.** Three power sensors and a temperature probe measure every phase of a running motor; an ESP32 node sends the readings over a 433 MHz LoRa link to a gateway that raises email alerts and shows a live dashboard.

> 🥈 **Silver Medal** — 2nd Bridging Minds Innovation E-Challenge (**BMIE-Challenge 2026**), Tertiary category, organised by the Faculty of Electrical Engineering, Universiti Teknologi Malaysia (UTM), with the IEEE Education Society Malaysia Chapter.
> Project title at the competition: *Smart Predictive Motor Health Monitoring System Using IoT and LoRa for Industrial Applications*.

![Test rig: three-phase motor with live dashboard](media/test_rig_dashboard.jpg)

▶️ **[Watch the project video](media/motor_monitoring_demo.mp4)**

---

## The problem

Unplanned downtime costs the world's 500 largest companies about **$1.4 trillion a year** (Siemens, *True Cost of Downtime 2024*). In many plants — especially in Iraq — motors are still checked manually and faults are found only after the line stops. Wi-Fi does not reliably cross factory walls and distances, so we used **LoRa**.

![Why LoRa, not Wi-Fi](media/why_lora.jpg)

## How it works

```
 Motor (3-phase, delta)                                     Plant manager
   │  L1  L2  L3   + motor body                                 ▲  email alert
   ▼   ▼   ▼          ▼                                         │
 PZEM-004T ×3     DS18B20                                       │
   │ UART ×2 + SoftSerial │ 1-Wire                              │
   ▼                      ▼                                     │
┌──────────────────────────────┐   433 MHz LoRa   ┌──────────────────────────────┐
│ TX sensor node               │ ───────────────► │ RX gateway node              │
│ LILYGO T3 (ESP32 + SX1276)   │  CSV packet +    │ LILYGO T3 (ESP32 + SX1276)   │
│ samples every 2 s            │  XOR checksum    │ checksum + packet-loss check │
└──────────────────────────────┘                  │ thresholds, debounce,        │
                                                  │ cooldown, offline detection  │
                                                  │ Wi-Fi web dashboard + OLED   │
                                                  └──────────────────────────────┘
```

1. **Acquisition** — the TX node reads voltage, current, active power and power factor on each of the three phases plus motor temperature every 2 seconds, packs them with a packet ID into one CSV packet with an XOR checksum, and transmits over LoRa.
2. **Evaluation** — the RX node drops corrupted packets, tracks lost packet IDs, and checks each value against configurable per-phase thresholds. A fault is confirmed only after **5 consecutive** abnormal samples (debounce).
3. **Notification** — a confirmed fault sends an HTML email with the full reading table and link diagnostics (packet ID, lost packets, error rate, RSSI). The same fault is not re-sent for **10 minutes** (cooldown). A separate timer flags the sensor node as offline if no valid packet arrives.

## Field-tested wireless range

The LoRa link was measured in real conditions before deployment, rather than assumed from the datasheet:

| Scenario | Distance | RSSI | Result |
|---|---|---|---|
| Ground level, obstructed | 70 m | −95 dBm | Good |
| | 155 m | −112 to −114 dBm | Weak |
| | 300 m | — | Signal lost |
| Elevated line of sight (rooftop) | 100 m | −88 dBm | Excellent, 0% errors |
| | 500 m | −116 dBm | Weak, 0.5% errors |
| | 620 m | −121 to −122 dBm | Limit, 4% errors |
| Extended urban route, Baghdad | ~4.5 km | −114 dBm | Reachable, 40% packet errors (needs a repeater) |

![Elevated line-of-sight field test](media/field_test_line_of_sight.jpg)

## Hardware

| Component | Qty | Role |
|---|---|---|
| LILYGO T3 V1.6.1 (ESP32 + SX1276, 433 MHz) | 2 | Sensor node (TX) and gateway (RX) |
| PZEM-004T V4.0 (100 A) + CT clamp | 3 | Voltage, current, power, power factor per phase |
| DS18B20 waterproof probe | 1 | Motor body temperature |
| SSD1306 OLED (on board) | 2 | Local status display |

Test motor: 415 V, 3.7 kW (5 HP), 1440 RPM three-phase induction motor. Full wiring and pin details: [`docs/hardware_wiring_handoff.pdf`](docs/hardware_wiring_handoff.pdf).

**Libraries:** LoRa (Sandeep Mistry) · PZEM004Tv30 · OneWire / DallasTemperature · ESP_Mail_Client · Adafruit SSD1306 / GFX · Preferences (ESP32 NVS)

## 3D factory visualization

A Blender model of a production line was built to show where the sensor node sits in a real plant.

![3D visualization](media/factory_3d_visualization.jpg)

## Repository layout

```
firmware/                   ESP32 firmware for the sensor node (TX) and gateway (RX)
docs/                       Hardware & wiring documentation
media/                      Photos, field-test figures, video, certificate
```

## Limitations and next steps

- The current alarm logic is threshold-based **condition monitoring**. The next step toward true prediction is trend analysis and anomaly detection on the logged readings (e.g. rising temperature or current imbalance over days).
- Controlled fault experiments (phase loss, overload, overheating) to measure detection time, alert latency and false-alarm rate.
- A LoRa repeater for reliable multi-kilometre coverage.

## Team

Developed at the Department of Computer Technology Engineering, Al-Bayan University, Baghdad, by **Yousif Ezzat Salih** (lead author), Amro Mahmoud Abdulrazzaq, Ali Muhannad Abdul Redha and Ahmed Salim Farooq.

![Silver medal certificate](media/silver_medal_certificate.jpg)
