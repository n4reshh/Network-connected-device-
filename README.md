
# Network-Connected Device
## ESP32 Temperature and Humidity Monitoring System

### 1. Introduction
This project is an IoT-based temperature and humidity monitoring system using ESP32 and DHT22 sensors.

The device collects temperature and humidity readings and sends the data to an MQTT server using Wi-Fi.

### 2. Objectives
- Measure temperature and humidity.
- Send sensor readings through Wi-Fi.
- Publish readings using MQTT protocol.
- Automatically reconnect when Wi-Fi disconnects.
- Store readings when the device is offline.
- Upload stored readings after reconnection.

### 3. Components Required
1. ESP32 Development Board
2. DHT22 Temperature and Humidity Sensor
3. 10K Ohm Resistor
4. Breadboard
5. Jumper Wires
6. USB Cable
7. Computer

### 4. Circuit Connections

| DHT22 Sensor | ESP32 |
|---|---|
| VCC | 3.3V |
| DATA | GPIO 4 |
| NC | Not connected |
| GND | GND |

Connect a 10K resistor between DATA and 3.3V.

Refer to circuit_connection.png.

### 5. Software Requirements
- Arduino IDE
- ESP32 Board Package
- DHT Sensor Library
- Adafruit Unified Sensor Library
- PubSubClient MQTT Library

### 6. Working Principle

The DHT22 sensor measures the surrounding temperature and humidity.

The ESP32 reads these values and creates a JSON message.

The message is published to an MQTT broker through Wi-Fi.

When the network is unavailable, the ESP32 stores readings in its internal LittleFS memory.

After the network connection is restored, the ESP32 reconnects to the MQTT broker and sends the buffered readings.

### 7. Network Communication

Protocol: MQTT

Broker: test.mosquitto.org

Port: 1883

Topic:
upstartinterns/YOUR_NAME/room1/readings

Example message:

{
  "temperature_c": 27.4,
  "humidity_percent": 61.2,
  "uptime_ms": 123456
}

### 8. Offline Data Handling

When Wi-Fi or MQTT is disconnected:
- Sensor readings are stored locally.
- The device continues collecting readings.
- The device periodically attempts reconnection.
- Stored readings are published after reconnection.

### 9. Expected Output

Example:

Temperature: 27.4 °C
Humidity: 61.2 %

MQTT Status: Connected
Data Status: Published Successfully

### 10. Conclusion

The project successfully demonstrates an IoT-based network-connected device capable of collecting and transmitting sensor readings using MQTT.

It also demonstrates automatic network reconnection and offline data buffering, ensuring that readings can be retained during temporary network failures.

### 11. Future Improvements
- Add a web-based monitoring dashboard.
- Store readings in a cloud database.
- Add mobile notifications.
- Use a secure MQTT connection.
