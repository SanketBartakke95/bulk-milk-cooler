# Smart BMC Monitor

**Real-time IoT telemetry and local web dashboard for Bulk Milk Cooler (BMC) stations.**

---

## Overview

Maintaining strict cold-chain compliance and milk freshness at dairy collection centers requires continuous visibility into chilling temperatures, acidity levels, agitation cycles, and tank security. Traditional bulk milk coolers lack centralized digital monitoring, leaving operators vulnerable to silent compressor failures, milk spoilage, or unauthorized lid openings.

**Smart BMC Monitor** transforms an ESP32 microcontroller into a standalone Wi-Fi Access Point (`BMC`) and web server. Dairy plant operators, quality assurance technicians, and farm managers can connect directly from any smartphone or browser to monitor live telemetry, calibrate pH probes over the air, and track AC power consumption without requiring an external internet connection.

---

## Screenshots / Interface Preview

![Main Telemetry Dashboard](dashboard.png)
![AC Power Monitor View](power-monitor.png)
![System Settings & pH Calibration](settings.png)
![ESP32 Bulk Milk Cooler Hardware Setup](hardware-setup.jpeg)
---

## Key Features

* **Live Chilling & Temperature Alerts:** Tracks milk temperature via a DS18B20 probe with color-coded status badges—highlighting optimal chilling (`3.0°C – 4.0°C`), active cooling (`5.0°C – 38.0°C`), high-temperature warnings (`≥ 39.0°C`), and disconnected sensor faults.
* **Milk Freshness & Two-Point pH Calibration:** Reads an industrial analog pH sensor with multi-sample smoothing to detect early souring (`pH < 6.5`) and supports one-click browser calibration using `6.86` (neutral) and `4.01` (acidic) buffer solutions.
* **Ultrasonic Tank Volume & Depth Calculation:** Uses a DYP-06 ultrasonic sensor to measure liquid distance, automatically calculating milk depth and volume in liters while triggering low-volume alerts.
* **Agitator & AC Power Diagnostics:** Integrates a PZEM-004T power monitor to track grid voltage, current draw, active power, energy (`kWh`), frequency, and power factor—automatically detecting whether the agitator stirrer is actively running or off.
* **Lid Security & Tamper Counter:** Monitors tank lid state via a debounced magnetic reed switch, logging open events and displaying live security alerts.
* **Offline Access Point & RTC Timekeeping:** Hosts a responsive dark-mode web UI over a local Wi-Fi AP backed by a DS1307 Real-Time Clock with 12/24-hour formatting and browser-based time synchronization.

---

## Tech Stack

* **Microcontroller & Firmware:** ESP32, C++ / Arduino Framework
* **Embedded Web Server & UI:** ESP32 `WebServer`, HTML5, CSS3 (Responsive Grid), Vanilla JavaScript (`Fetch API` JSON polling)
* **Sensors & Hardware Modules:**
  * **Temperature:** DS18B20 
  * **pH & Freshness:** Industrial Analog pH Probe (ESP32 12-bit ADC)
  * **Level & Volume:** DYP-06 Ultrasonic Distance Sensor (`UART2`)
  * **Power & Agitator:** PZEM-004T v3.0 AC Energy Monitor (`UART0`)
  * **Lid Security:** Magnetic Reed Switch (GPIO Input Pull-up)
  * **Timekeeping:** DS1307 I2C Real-Time Clock 

---

## Installation & Usage

### 1. Hardware Wiring
Connect your peripherals to the ESP32 using the following pin assignments:

| Component | Interface / Pin | Notes |
| :--- | :--- | :--- |
| **DS18B20 Temp Sensor** | `GPIO` | Requires pull-up resistor to 3.3V |
| **Magnetic Reed Switch** | `GPIO` | Configured with internal `INPUT_PULLUP` |
| **Analog pH Sensor** | `GPIO` | ADC1 input (`ADC_11db` attenuation) |
| **DYP-06 Ultrasonic** | `RX: GPIO` / `TX: GPIO` | Hardware `Serial2` at `9600 baud` |
| **PZEM-004T Power Meter** | `RX: GPIO` / `TX: GPIO` | Hardware `Serial` (`UART0`) |
| **DS1307 RTC Module** | `SDA: GPIO` / `SCL: GPIO` | Default ESP32 I2C bus |
