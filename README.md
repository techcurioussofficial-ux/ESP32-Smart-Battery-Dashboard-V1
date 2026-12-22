# 🔋 ESP32 Smart Battery Dashboard V1

A wireless battery monitoring system built using an ESP32. This project monitors battery voltage, estimates battery percentage, detects whether the charger is connected, and displays real-time information on a responsive web dashboard.

The dashboard can be accessed from a smartphone, tablet, or computer connected to the same Wi-Fi network. No separate mobile application is required.

**Project by TechCurious**

🌐 Website: https://www.techcurious.in/

---
---

## 🚀 PCB Design & Manufacturing Partner – JLCPCB

If you're planning to build a similar battery monitoring project and want to bring multiple circuit modules together on a custom PCB, you can consider [JLCPCB](https://jlcpcb.com/?from=techcurious) for PCB layout, fabrication, and assembly services.

Its PCB layout service can also help turn your circuit requirements into a board design ready for manufacturing.

If you're reading this project and would like to try the service, you can use the **$105 PCB Layout Coupon** to get started:

**[Claim Your $105 PCB Layout Coupon](https://jlcpcb.com/promotion/1776849103?from=techcurious_coupon)**

---

## ✨ Features

- 🔋 Real-time battery voltage monitoring
- 📊 Estimated battery percentage
- ⚡ Charger connection detection
- 🌐 Wireless web-based dashboard
- 📱 Mobile, tablet, and desktop compatible
- 🔄 Automatic live data updates
- 🎨 Animated battery level indicator
- 📡 Wi-Fi connectivity
- 💻 No separate mobile application required

## 📸 Project Preview

### Project Setup
![ESP32 Smart Battery Dashboard Project Setup](Project%20Setup.png)

### 🎬 Project Video Demo

Watch the ESP32 Smart Battery Dashboard in action!

**[▶️ Watch the Project Video on Instagram](https://www.instagram.com/reel/Dg_UO_Qu_jP/)**

---

### Circuit Wiring Diagram
![ESP32 Smart Battery Dashboard Wiring Diagram](Wiring-Diagram.png)
---

## 🛠️ Components Required

| Component | Quantity |
|---|---:|
| ESP32 Development Board | 1 |
| TP4056 Charging Module (with battery protection) | 1 |
| 18650 Li-ion Battery | 1 |
| 2KΩ Resistor | 1 |
| 1KΩ Resistor | 3 |
| Breadboard | 1 |
| Jumper Wires | As required |
| USB Cable | 1 |
| 5V Boost Converter (only for battery-powered use) | 1 |

## 🔌 Circuit Connections & Wiring Guide

### 1. Battery to TP4056 Charging Module

| 18650 Battery | TP4056 Module |
|---|---|
| Positive (+) | B+ |
| Negative (-) | B- |

> ⚠️ Connect the battery negative **only to B-**. Do not connect it to the common ground, as this can bypass the module's battery protection.

### 2. Battery Voltage Measurement (GPIO 34)

| From | To |
|---|---|
| TP4056 OUT+ | One end of 2KΩ resistor |
| Other end of 2KΩ resistor | ESP32 GPIO 34 |
| ESP32 GPIO 34 | One end of 1KΩ resistor |
| Other end of 1KΩ resistor | Common GND |

```text
TP4056 OUT+
     |
   [2KΩ]
     |
     +---------- GPIO 34 (ESP32)
     |
   [1KΩ]
     |
    GND
```

At 4.2V battery voltage, GPIO 34 receives about 1.4V. In code:

`Battery Voltage = GPIO 34 Voltage × 3`

### 3. Charger Detection (GPIO 35)

| From | To |
|---|---|
| TP4056 IN+ | One end of first 1KΩ resistor |
| Other end of first 1KΩ resistor | ESP32 GPIO 35 |
| ESP32 GPIO 35 | One end of second 1KΩ resistor |
| Other end of second 1KΩ resistor | Common GND |

```text
TP4056 IN+
     |
   [1KΩ]
     |
     +---------- GPIO 35 (ESP32)
     |
   [1KΩ]
     |
    GND
```

At 5V input, GPIO 35 receives about 2.5V. This is very close to the ESP32 digital HIGH limit, so read it with `analogRead()` and a threshold (for example, above 1.5V means the charger is connected) instead of `digitalRead()`.

> This detects that charger power is connected. It does not tell whether the battery is fully charged.

### 4. Common Ground Connections

| Component | Connection |
|---|---|
| TP4056 OUT- | Common GND |
| ESP32 GND | Common GND |
| Lower 1KΩ resistor of both dividers | Common GND |

### 5. Powering the ESP32

- **For testing and uploading:** power the ESP32 through its USB cable.
- **For battery-powered use:** connect TP4056 OUT+ and OUT- to a 5V boost converter, then connect the converter output to the ESP32 5V/VIN and GND pins.
- Never connect the battery directly to the 3V3 pin.

### 6. ESP32 Pin Mapping

| Function | ESP32 Pin |
|---|---|
| Battery Voltage Measurement | GPIO 34 |
| Charger Detection | GPIO 35 |
| Common Ground | GND |

### ⚡ Important Electrical Notes

- Check all resistor connections and battery polarity before powering the circuit.
- Never apply battery or 5V voltage directly to ESP32 GPIO pins.
- Ensure the voltage at GPIO 34 and GPIO 35 never exceeds 3.3V.
- TP4056 module versions differ. Verify the B+, B-, OUT+ and OUT- terminals on your module.
- Basic TP4056 modules have no load sharing, so a running load can affect charge termination. Switch off the load while charging, or use a load-sharing circuit.
- The voltage divider stays connected to the battery and draws about 1.4mA continuously. Disconnect it during long storage.

---

## 💻 Software Requirements

- Arduino IDE
- ESP32 Board Package by Espressif Systems (includes the `WiFi` and `WebServer` libraries)
- USB Serial Driver (if required)

## ⚙️ Installation & Setup

### Step 1: Install Arduino IDE

Download it from https://www.arduino.cc/en/software

### Step 2: Install ESP32 Board Package

Go to **File → Preferences → Additional Boards Manager URLs** and add:

`https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`

Then:

1. Open Boards Manager.
2. Search for ESP32.
3. Install **esp32 by Espressif Systems**.

### Step 3: Download Project Code

Clone or download this repository and open:

`Code/Smart_Battery_Dashboard/Smart_Battery_Dashboard.ino`

### Step 4: Configure Wi-Fi

```cpp
const char* WIFI_SSID = "YOUR-WIFI-NAME";
const char* WIFI_PASSWORD = "YOUR-WIFI-PASSWORD";
```

Replace the placeholders with your Wi-Fi credentials. The ESP32 supports only **2.4GHz** Wi-Fi.

### Step 5: Select Board and Port

1. Connect the ESP32 using a USB cable.
2. Select board **ESP32 Dev Module**.
3. Select the correct COM port.

### Step 6: Upload the Code

Click **Upload** and wait for it to complete.

### Step 7: Open the Dashboard

1. Open Serial Monitor and set the baud rate to 115200.
2. Wait for the ESP32 to connect to Wi-Fi.
3. Open the printed IP address in your phone or computer browser.
4. Make sure both devices are on the same Wi-Fi network.

---

## 📊 Dashboard Information

| Parameter | Description |
|---|---|
| Battery Voltage | Current measured battery voltage |
| Battery Percentage | Estimated battery charge level |
| Charger Status | Charger connected or disconnected |
| Battery Animation | Visual representation of battery level |

## ⚡ How It Works

1. The voltage divider scales the battery voltage for the ESP32 ADC.
2. The ESP32 reads this voltage on GPIO 34.
3. The charger detection divider sends a signal to GPIO 35.
4. The ESP32 calculates the battery voltage and estimates the percentage.
5. It connects to Wi-Fi and runs a web server.
6. The browser dashboard requests updated data and displays it.

## 🔧 Troubleshooting

| Problem | Possible Solution |
|---|---|
| Battery voltage shows 0V | Check the voltage divider, common ground and GPIO 34. |
| Incorrect voltage reading | Verify resistor values and calibrate the ADC. |
| ESP32 cannot connect to Wi-Fi | Check SSID, password and use 2.4GHz Wi-Fi. |
| Dashboard does not open | Ensure both devices use the same network. |
| Charger status is incorrect | Check GPIO 35, the divider and the threshold in code. |
| Upload error | Verify board and COM port selection. |

**Note:** Battery percentage is an estimate based on voltage and should be calibrated for your battery. It is not a precision fuel gauge.

## 📁 Repository Structure

```text
ESP32-Smart-Battery-Dashboard-V1/
│
├── Code/
│   └── Smart_Battery_Dashboard/
│       └── Smart_Battery_Dashboard.ino
│
├── Images/
│   ├── Project-Setup.png
│   ├── Wiring-Diagram.png
│   └── Dashboard-Preview.png
│
├── README.md
└── LICENSE
```

## 🚀 Applications

- DIY battery monitoring systems
- ESP32 IoT experiments
- Wireless electronics projects
- Embedded systems learning
- Educational engineering projects

## 📜 License

This project is licensed under the MIT License. See the LICENSE file for details.

---

## 👨‍💻 Credits

**Created by TechCurious**

🌐 Website: https://www.techcurious.in/

📺 YouTube: TechCurious

💡 Turning Technology into Curiosity!

If you like this project, don't forget to ⭐ Star this repository and follow TechCurious for more electronics, IoT, Arduino, and ESP32 projects.
