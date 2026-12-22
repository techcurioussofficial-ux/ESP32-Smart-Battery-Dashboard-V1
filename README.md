# 🔋 ESP32 Smart Battery Dashboard V1

A wireless smart battery monitoring system built using an ESP32. This project monitors battery voltage, estimates battery percentage, detects charging status, and displays real-time information through a responsive web-based dashboard.

The dashboard can be accessed using a smartphone, tablet, or computer connected to the same Wi-Fi network. No separate mobile application is required.

**Project by TechCurious**

🌐 Website: https://www.techcurious.in/

---

## ✨ Features

- 🔋 Real-time battery voltage monitoring
- 📊 Estimated battery percentage
- ⚡ Charging status detection
- 🌐 Wireless web-based dashboard
- 📱 Mobile, tablet, and desktop compatible
- 🔄 Automatic live data updates
- 🎨 Animated battery level indicator
- 📡 Wi-Fi connectivity
- 💻 No separate mobile application required

## 📸 Project Preview

### Project Setup
![Project Setup](Images/Project-Setup.png)

### Circuit Wiring Diagram
![Wiring Diagram](Images/Wiring-Diagram.png)

### Web Dashboard
![Dashboard Preview](Images/Dashboard-Preview.png)

---

## 🛠️ Components Required

| Component | Quantity |
|---|---:|
| ESP32 Development Board | 1 |
| Battery / Power Supply | 1 |
| 2KΩ Resistor | 1 |
| 1KΩ Resistors | As required |
| Charger Detection Circuit | 1 |
| Breadboard | 1 |
| Jumper Wires | As required |
| USB Cable | 1 |

## 🔌 Circuit Connections & Wiring Guide

Follow the connections carefully to build the ESP32 Smart Battery Dashboard.

### 🧰 Components Required

| Component | Quantity |
|---|---:|
| ESP32 Development Board | 1 |
| TP4056 Charging Module | 1 |
| 18650 Li-ion Battery | 1 |
| 2KΩ Resistor | 1 |
| 1KΩ Resistor | 3 |
| Jumper Wires | As required |

### 1. Battery to TP4056 Charging Module

Connect the 18650 Li-ion battery to the TP4056 module as follows:

| 18650 Battery | TP4056 Module |
|---|---|
| Positive (+) | B+ |
| Negative (-) | B- |

The TP4056 module is used to charge the 18650 battery.

### 2. Battery Voltage Measurement (GPIO 34)

A resistor voltage divider is used to measure the battery voltage safely through the ESP32 ADC pin.

**Connections:**

| From | To |
|---|---|
| TP4056 OUT+ | One end of 2KΩ resistor |
| Other end of 2KΩ resistor | ESP32 GPIO 34 |
| ESP32 GPIO 34 | One end of 1KΩ resistor |
| Other end of 1KΩ resistor | GND |

**Voltage Divider Diagram:**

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

### 3. Charger Detection (GPIO 35)

The charger detection circuit uses two 1KΩ resistors to provide a divided voltage signal to ESP32 GPIO 35.

**Connections:**

| From | To |
|---|---|
| TP4056 IN+ | One end of first 1KΩ resistor |
| Other end of first 1KΩ resistor | ESP32 GPIO 35 |
| ESP32 GPIO 35 | One end of second 1KΩ resistor |
| Other end of second 1KΩ resistor | GND |

**Charger Detection Diagram:**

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

### 4. Common Ground Connections

Connect all ground points together to establish a common reference.

| Component | Connection |
|---|---|
| TP4056 GND | Common GND |
| Battery Negative (-) | Common GND |
| ESP32 GND | Common GND |

### 5. ESP32 Pin Mapping

| Function | ESP32 Pin |
|---|---|
| Battery Voltage Measurement | GPIO 34 |
| Charger Detection | GPIO 35 |
| Common Ground | GND |

### ⚡ Important Electrical Notes

- Always check the resistor connections before powering the circuit.
- Never apply battery voltage directly to ESP32 GPIO pins.
- Use the resistor voltage dividers for ADC measurements.
- Ensure the voltage at GPIO 34 and GPIO 35 remains within the ESP32 ADC input limits (maximum 3.3V).
- Use a protected 18650 battery and a suitable charging arrangement.
- Verify the TP4056 module's OUT+, OUT-, B+ and B- terminals before connecting the circuit.

**Note:** The TP4056 charging module and battery protection arrangement can vary between module versions. Verify the actual module terminals and circuit before powering the ESP32.

### 3 Common Ground

Connect the grounds of the ESP32, battery circuit, and charger detection circuit together.

---

## 💻 Software Requirements

- Arduino IDE
- ESP32 Board Package
- ESP32 Wi-Fi Library
- ESP32 WebServer Library
- USB Serial Driver (if required)

## ⚙️ Installation & Setup

### Step 1: Install Arduino IDE

Download Arduino IDE:

https://www.arduino.cc/en/software

### Step 2: Install ESP32 Board Package

Open Arduino IDE.

Go to:

File → Preferences → Additional Boards Manager URLs

Add the following URL:

`https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`

Then:

1. Open Boards Manager.
2. Search for ESP32.
3. Install ESP32 by Espressif Systems.
4. Select ESP32 Dev Module.

### Step 3: Download Project Code

Clone or download this repository.

Open:

`Code/Smart_Battery_Dashboard.ino`

### Step 4: Configure Wi-Fi

Update your Wi-Fi credentials in the Arduino sketch:

```cpp
const char* WIFI_SSID = "YOUR-WIFI-NAME";
const char* WIFI_PASSWORD = "YOUR-WIFI-PASSWORD";
```

Replace the placeholder values with your actual Wi-Fi credentials.

### Step 5: Select Board and Port

- Board: ESP32 Dev Module
- Select the correct COM Port.
- Connect ESP32 using a USB cable.

### Step 6: Upload the Code

Click Upload in Arduino IDE and wait for the upload to complete.

### Step 7: Open the Dashboard

1. Open Serial Monitor.
2. Set baud rate to 115200.
3. Wait for the ESP32 to connect to Wi-Fi.
4. Find the IP address printed in Serial Monitor.
5. Open that IP address in your phone or computer browser.
6. Make sure both devices are connected to the same Wi-Fi network.

Your Smart Battery Dashboard is now ready!

---

## 📊 Dashboard Information

The web dashboard displays:

| Parameter | Description |
|---|---|
| Battery Voltage | Current measured battery voltage |
| Battery Percentage | Estimated battery charge level |
| Charging Status | Indicates charging condition |
| Battery Animation | Visual representation of battery level |

## ⚡ How It Works

1. The battery supplies voltage to the resistor divider circuit.
2. The voltage divider scales the battery voltage for the ESP32 ADC.
3. ESP32 reads the analog voltage through GPIO34.
4. The charging detection circuit provides a status signal to GPIO35.
5. ESP32 processes the readings and estimates battery percentage.
6. The ESP32 connects to Wi-Fi and starts a web server.
7. The browser dashboard requests updated data and displays the readings.

## 🔧 Troubleshooting

| Problem | Possible Solution |
|---|---|
| Battery voltage shows 0V | Check the voltage divider and GPIO34 connection. |
| Incorrect voltage reading | Verify resistor values and ADC calibration. |
| ESP32 cannot connect to Wi-Fi | Check SSID and password. |
| Dashboard does not open | Ensure both devices use the same network. |
| Charging status is incorrect | Check GPIO35 and the detection circuit. |
| Upload error | Verify board selection and COM port. |

## ⚠️ Safety Precautions

- Never connect a battery directly to an ESP32 ADC pin.
- Always use an appropriate resistor voltage divider.
- Ensure ADC input voltage remains below 3.3V.
- Verify resistor connections before powering the circuit.
- Use a suitable battery charging and protection circuit.
- Double-check polarity before connecting the battery.

**Note:** Battery percentage is an estimated value based on voltage and should be calibrated according to the battery chemistry. It is not a precision fuel gauge.

## 📁 Repository Structure

```text
ESP32-Smart-Battery-Dashboard-V1/
│
├── Code/
│   └── Smart_Battery_Dashboard.ino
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
- Battery voltage monitoring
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
