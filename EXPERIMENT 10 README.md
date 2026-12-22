## EXPERIMENT - 10 Web-based HMI for smart automation	HTML / Web dashboard
## Aim
To develop a web-based Human Machine Interface (HMI) using HTML to monitor real-time obstacle detection data from an ESP32-based SmartNav walking stick using three ultrasonic sensors.
## Components Required

1	ESP32 DevKit V1	
2	HC-SR04 Ultrasonic Sensor	
3	Breadboard	
4	Resistors (1 kΩ)	3
## Procedure
1. Connect three HC-SR04 ultrasonic sensors to the ESP32.
2. Connect the ESP32 to the laptop using a USB cable.
3. Upload the SmartNav program to the ESP32 using Arduino IDE.
4. Configure the ESP32 as a Wi-Fi access point.
5. Connect the mobile or laptop to the ESP32 Wi-Fi network.
6. Open the web browser and enter the ESP32 dashboard address.
7. The dashboard displays the distance readings from the Left, Front and Right sensors.
8. Place an obstacle near each sensor and observe the changes in the dashboard.
9. Verify the obstacle detection and safe-direction indication.
## Program (ESP32)
This program uses your existing SmartNav ESP32 pin configuration and provides sensor readings through a web page.
```
#include <WiFi.h>
#include <WebServer.h>

const char* ssid = "SmartNav";
const char* password = "12345678";

WebServer server(80);

// Ultrasonic sensor pins
#define LT 13
#define LE 18

#define FT 12
#define FE 19

#define RT 14
#define RE 21

long getDistance(int trig, int echo) {
  digitalWrite(trig, LOW);
  delayMicroseconds(2);
  ```
  ## Expected Output
  Sensor	Expected reading
```
Left	Live distance in 50 cm
Front	Live distance in 20 cm
Right	Live distance in 60 cm
```
<img width="940" height="536" alt="image" src="https://github.com/user-attachments/assets/acd052ab-b1df-406f-8eb7-3a9d3593bded" />

## Expected observations:
- When an obstacle approaches a sensor, its distance reading decreases.
- When an obstacle moves away, its distance reading increases.
- The dashboard displays all three sensor readings.
- The user can identify the safer direction using the readings.
## Result
Thus, a web-based Human Machine Interface (HMI) was successfully developed using HTML and ESP32 to monitor real-time distance measurements from three ultrasonic sensors in the SmartNav obstacle detection system.
