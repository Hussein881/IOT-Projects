# LongRange Radio

 *This product is a radio transmitter and reciever that has a long range.*

---

## 🔹 Overview
- **Objective**: This product can be used as a means of communication in the absence of a cellular network. Best used in camping sites and hicking grounds 
- **Key Features**:  
  - 1 button controll for transmit and recieve  
  - Very intuitive design   
  - Long battry life  
- **Tech Stack**: Hardware + software used.  

---

## 🔹 System Architecture
*(Insert a diagram if possible)*  

- **Hardware Components**:  
  - Speed studio XIAO
  ![alt text](image-1.png)  
  - NRF24 longrange
  ![alt text](image.png) 
  - Actuators (e.g., relays, motors, LEDs)  
- **Connectivity**: Wi-Fi, Bluetooth, LoRa, etc.  
- **Software**: Arduino IDE, Python, Node-RED, Cloud services (AWS IoT, Firebase, MQTT broker).  

---

## 🔹 Hardware Setup
1. List components needed with specifications.  
2. Provide wiring diagram or schematic.  
3. Add images/photos if available.  

**Example Bill of Materials (BOM):**

| Component         | Quantity | Notes                  |
|-------------------|----------|------------------------|
| ESP32             | 1        | Wi-Fi enabled board    |
| DHT22 Sensor      | 1        | For temp/humidity      |
| 10kΩ Resistor     | 1        | For pull-up on data pin |

---

## 🔹 Software Setup
### Prerequisites
- Arduino IDE / PlatformIO / Python version  
- Libraries required:  
  ```bash
  Adafruit_Sensor
  DHT sensor library
  PubSubClient
