# 🌡️ DHT11 Temperature & Humidity Monitor — ESP32 Web Server

A Wi-Fi-enabled ESP32 project that reads temperature and humidity from a DHT11 sensor and serves a live dashboard from the microcontroller.

## ✨ Features

- Live temperature (°C) and relative humidity (%) readings
- ESP32-hosted web dashboard
- Live line charts using Chart.js
- JSON endpoint for current sensor data
- CSV download endpoint
- Rolling chart history in the browser

## 🧰 Hardware

- ESP32 development board
- DHT11 temperature and humidity sensor
- Jumper wires
- USB power supply

## 🔌 Wiring

| DHT11 | ESP32 |
|---|---|
| VCC | 3.3V |
| GND | GND |
| DATA | GPIO 4 |

Check the pinout of your particular DHT11 module before connecting it.

## 🛠️ Software

- Arduino IDE
- ESP32 board support package
- DHT sensor library
- `WiFi.h`
- `WebServer.h`
- Chart.js (loaded by the dashboard from a CDN)

## 🌐 Dashboard Endpoints

| Endpoint | Purpose |
|---|---|
| `/` | Live dashboard |
| `/data` | Current temperature and humidity as JSON |
| `/download` | CSV data download |

## 🚀 Getting Started

1. Install ESP32 board support in Arduino IDE.
2. Install the DHT sensor library and its required dependencies.
3. Open `DHT11_esp_server_Code.ino`.
4. Set your Wi-Fi SSID and password locally in the sketch.
5. Select the correct ESP32 board and COM port, then upload.
6. Open Serial Monitor at **115200 baud**.
7. Copy the IP address printed after Wi-Fi connects.
8. Open that IP address in a browser on a device connected to the same Wi-Fi network.

> **Credential safety:** Do not commit real Wi-Fi passwords or private keys to a public repository. Keep local credentials out of version control.

## 📝 Implementation Notes

- The web dashboard polls the `/data` endpoint every two seconds.
- Chart history is maintained in the browser and is limited to the most recent 200 points.
- CSV readings are accumulated in ESP32 RAM and are cleared when the board restarts.
- The dashboard loads Chart.js from a CDN, so the viewing device needs internet access for the chart library.

## 🔭 Possible Improvements

- Validate DHT readings before returning JSON
- Add reconnect handling when Wi-Fi is lost
- Store timestamped history more reliably
- Add screenshots of the hardware wiring and dashboard output

## 👨‍💻 Author

**Narasimha Swamy S** · Electronics & Communication Engineering

---

⭐ If this project is useful, consider starring the repository.
