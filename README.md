# 🌦️ Smart Weather Monitoring System using ESP32

<div align="center">

![Smart Weather Monitoring](https://img.shields.io/badge/IoT-Smart%20Monitoring-00bcd4?style=for-the-badge)
![ESP32](https://img.shields.io/badge/Controller-ESP32-red?style=for-the-badge&logo=espressif)
![Arduino](https://img.shields.io/badge/Platform-Arduino-00979D?style=for-the-badge&logo=arduino)
![Blynk](https://img.shields.io/badge/Cloud-Blynk-23C48E?style=for-the-badge)
![ThingSpeak](https://img.shields.io/badge/Cloud-ThingSpeak-orange?style=for-the-badge)

**An IoT-based environmental monitoring system that collects sensor data and sends it to cloud platforms for real-time monitoring and analysis.**

</div>

---

## 📌 Project Overview

The **Smart Weather Monitoring System** is an IoT-based project developed using the ESP32 microcontroller. It monitors environmental conditions and provides sensor readings through cloud-based platforms.

The system collects temperature, humidity, soil moisture, air quality, and water flow pulse data. The collected information is transmitted to **Blynk IoT** and **ThingSpeak**, allowing users to monitor environmental parameters remotely.

This project demonstrates the integration of embedded systems, sensors, Wi-Fi connectivity, and cloud-based IoT monitoring.

## 🎯 Objectives

- Monitor environmental temperature and humidity.
- Measure soil moisture levels.
- Monitor air quality sensor readings.
- Count water flow pulses.
- Transmit sensor data through Wi-Fi.
- Display real-time readings using Blynk IoT.
- Store and visualize sensor data using ThingSpeak.

## ⚙️ Features

- 🌡️ Temperature monitoring using DHT22.
- 💧 Humidity monitoring.
- 🌱 Soil moisture monitoring.
- 🌫️ Air quality monitoring using MQ135 sensor input.
- 🚰 Water flow pulse monitoring.
- 📡 Wireless communication using ESP32 Wi-Fi.
- ☁️ Cloud monitoring through Blynk IoT.
- 📊 Sensor data logging through ThingSpeak.
- 🔄 Automatic sensor data collection and transmission.

## 🧰 Hardware Requirements

| Component | Purpose |
|---|---|
| ESP32 Development Board | Main microcontroller |
| DHT22 Sensor | Temperature and humidity measurement |
| Soil Moisture Sensor | Soil moisture measurement |
| MQ135 Sensor | Air quality sensing |
| Water Flow Sensor | Water flow pulse detection |
| Connecting Wires | Circuit connections |

**Simulation components:**
- Potentiometer for soil moisture input.
- Potentiometer for air quality input.
- Push button for simulating water flow pulses.

## 💻 Software & Technologies

| Technology | Application |
|---|---|
| Arduino IDE | Programming environment |
| Embedded C/C++ | Firmware development |
| Wokwi | Circuit simulation |
| Blynk IoT | Remote monitoring dashboard |
| ThingSpeak | Cloud data storage and visualization |
| Wi-Fi | Wireless communication |

## 🔌 Pin Configuration

| ESP32 Pin | Component | Function |
|---|---|---|
| GPIO 15 | DHT22 | Temperature and humidity |
| GPIO 32 | Soil Moisture Input | Analog input |
| GPIO 34 | MQ135 Input | Analog input |
| GPIO 14 | Flow Sensor / Button | Digital pulse input |

## 📡 System Architecture

```text
       ENVIRONMENTAL INPUTS
                |
     +----------+----------+
     |          |          |
   DHT22     Soil       MQ135
             Sensor
     |          |          |
     +----------+----------+
                |
         Water Flow Sensor
                |
                v
        +---------------+
        |     ESP32     |
        | Microcontroller|
        +---------------+
                |
          Wi-Fi Connection
                |
        +-------+-------+
        |               |
        v               v
   Blynk IoT        ThingSpeak
   Dashboard        Cloud Storage
        |               |
        v               v
  Live Monitoring  Data Visualization
```

## 📊 Monitored Parameters

| Virtual Pin | Parameter | Description |
|---|---|---|
| V0 | Temperature | Temperature in °C |
| V1 | Humidity | Relative humidity in % |
| V2 | Soil Moisture | Analog sensor reading |
| V3 | Air Quality | Analog sensor reading |
| V4 | Water Flow | Pulse count per measurement interval |

### ThingSpeak Channel Fields

| Field | Data |
|---|---|
| Field 1 | Temperature |
| Field 2 | Humidity |
| Field 3 | Soil Moisture |
| Field 4 | Air Quality |
| Field 5 | Water Flow Pulses |

## 🔄 Working Principle

1. The ESP32 initializes the connected sensors.
2. It establishes a Wi-Fi connection.
3. The DHT22 measures temperature and humidity.
4. Analog inputs collect soil moisture and air quality readings.
5. The flow sensor input counts pulses using an interrupt.
6. Sensor readings are displayed in the Serial Monitor.
7. The collected data is uploaded to ThingSpeak.
8. The same readings are transmitted to Blynk using virtual pins.
9. The process repeats at approximately 20-second intervals.

## ☁️ IoT Cloud Integration

### 1. Blynk IoT

Blynk is used to remotely monitor the sensor readings through a dashboard.

Configured virtual pins:

- V0 – Temperature
- V1 – Humidity
- V2 – Soil Moisture
- V3 – Air Quality
- V4 – Water Flow Pulses

### 2. ThingSpeak

ThingSpeak stores the sensor readings in a cloud channel.

It allows users to visualize and analyze environmental data over time using graphs.

## 🚀 Getting Started

### Step 1: Clone the Repository

```bash
git clone https://github.com/NullShinobiAR/Smart-Weather-Monitoring-System.git
```

### Step 2: Install Required Libraries

Install these libraries in Arduino IDE:

- DHT sensor library
- ThingSpeak library
- Blynk library
- Adafruit Unified Sensor (DHT dependency)

### Step 3: Configure Credentials

Update the following values in your code:

```cpp
#define BLYNK_TEMPLATE_ID "YOUR_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "YOUR_TEMPLATE_NAME"
#define BLYNK_AUTH_TOKEN "YOUR_AUTH_TOKEN"

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

unsigned long channelID = YOUR_CHANNEL_ID;
const char* writeAPIKey = "YOUR_WRITE_API_KEY";
```

Keep your actual authentication tokens and API keys private. Do not upload them to a public repository.

### Step 4: Configure Blynk

1. Create a Blynk IoT template.
2. Configure the required datastreams V0–V4.
3. Create a dashboard.
4. Add widgets for all five monitored parameters.
5. Configure your device authentication token.

### Step 5: Configure ThingSpeak

1. Create a ThingSpeak channel.
2. Enable five fields.
3. Copy the Channel ID and Write API Key.
4. Add the credentials to your firmware.

### Step 6: Upload and Run

- Connect the ESP32 or start the Wokwi simulation.
- Open the Serial Monitor.
- Monitor the sensor readings.
- Check the Blynk dashboard and ThingSpeak channel.

## 🧪 Simulation

The project can be tested using Wokwi.

Simulation inputs:
- DHT22 – Temperature and humidity.
- Potentiometer – Soil moisture.
- Potentiometer – Air quality.
- Push button – Water flow pulses.

Cloud connectivity requires an appropriate internet connection and valid cloud credentials.

## 🔮 Future Improvements

- Add weather forecasting using external weather APIs.
- Implement automatic irrigation based on soil moisture.
- Add SMS or mobile notifications for abnormal conditions.
- Calculate actual water flow rate in litres per minute.
- Add historical data analysis.
- Integrate a GPS module for location-based environmental monitoring.
- Develop a dedicated web-based monitoring dashboard.
- Improve sensor calibration and measurement accuracy.

## 🎓 Skills Demonstrated

- Embedded C/C++ Programming
- ESP32 Microcontroller Programming
- Sensor Interfacing
- Analog and Digital Input Handling
- Interrupt Handling
- Wi-Fi Communication
- IoT Cloud Integration
- Blynk Dashboard Development
- ThingSpeak Data Logging
- Wokwi Circuit Simulation

## 👨‍💻 Developer

**RAM A**

Electronics and Communication Engineering  
Anna University Regional Campus, Tirunelveli

- GitHub: [NullShinobiAR](https://github.com/NullShinobiAR)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/ram-a-6550b3337/)

---

<div align="center">

### 🌱 Connecting Sensors, Embedded Systems & Cloud Technology

**"Sense. Connect. Monitor. Innovate."**

⭐ If you find this project interesting, consider giving it a star!

</div>


project link: https://wokwi.com/projects/455005151995201537
